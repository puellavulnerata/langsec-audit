# ASN.1 and its encoding rules

Read this during Step 2 whenever X.509, PKCS, LDAP, SNMP, Kerberos, TLS certificates,
CMS, or any telecom protocol crosses a trust boundary. ASN.1 is the format the langsec
literature returns to most often, because it is the case where the *specification's form*
demonstrably caused the vulnerability class.

## Separate the notation from the encoding

ASN.1 is a schema notation. BER, CER, DER, PER, OER, XER, and JER are encoding rules for
it. An audit that says "the ASN.1 parser" has not said enough; name the encoding rules,
because the accepted language differs enormously between them.

The module itself is part of the grammar in a way that is easy to miss: whether tagging is
implicit or explicit is declared in the module header, and it changes the bytes on the
wire. A reader implemented against one module and a writer against another produce
mutually unintelligible encodings of the same abstract value.

## Why the parsers are hand-written, and why that matters

The causal chain, from the Kaminsky–Patterson–Sassaman work, is worth stating in a report
because it explains the vulnerability *class* rather than an instance:

ASN.1 requires a context-sensitive parser. The specification is not written in a form
conducive to generating one. So implementations hand-write their parsers. Hand-written
parsers of a context-sensitive format produce different parse trees for the same input.
Those divergences are exploitable, and there are many of them — the PKI Layer Cake work
found over twenty distinct ways that SSL/TLS implementations could interpret the same
certificate, including the Common Name, which is the field the whole system's identity
decision rests on.

The recommendation that follows is in `grammar-classification.md`: compile the module with
a real ASN.1 compiler rather than hand-rolling a reader. Where that is refused, the
audit's job is to say what is being accepted in exchange.

## BER is ambiguous by design; DER is a subset nobody enforces

BER permits multiple valid encodings of the same abstract value. That is not a defect in
BER — it is a design goal, for streaming encoders — but it means byte-level comparison,
hashing, and signing are meaningless over BER.

The constructs that vary:

- **Indefinite-length encoding**, terminated by an end-of-contents marker, so length is
  not known in advance and nesting is delimited rather than counted.
- **Non-minimal length encoding**: the long form with more length octets than necessary,
  including a length of 0 written in several bytes.
- **Constructed strings**: an OCTET STRING or a character string split into an arbitrary
  number of chunks. A parser that reassembles them and one that rejects them accept
  different languages, and a filter looking for a substring can be evaded by splitting it
  across chunks.
- **BOOLEAN**: any non-zero content octet is true in BER; DER requires `0xFF`. So a value
  of `0x01` is true to one reader and non-DER to another.
- **INTEGER**: non-minimal encodings with redundant leading zero or `0xFF` octets.
- **SET OF ordering**, unconstrained in BER and required to be sorted in DER, which
  matters because signatures are computed over the encoded form.
- **DEFAULT values**, which DER requires be omitted when equal to the default. A decoder
  must supply them, and two decoders can supply different ones if the module they compiled
  differs.

CER is a third profile, using indefinite length where DER uses definite — so "canonical"
is itself ambiguous unless the profile is named.

**The recurring finding is a reader that claims DER and accepts BER.** It accepts a
strictly larger language than the specification it cites, and it is a differential with
every stricter peer. Where the encoding is authenticated, it is worse than a differential:
see the signed-versus-re-encoded case in `second-parsers.md`.

## Length, depth, and arithmetic

TLV nests, so every ASN.1 document is a tree with unbounded depth and every element
carries an attacker-controlled length. This is the archetype of the pattern
`context-sensitivity.md` describes, and the implementation consequences are the ones in
`c-idioms.md`:

- A length field drives an allocation. Bound it against the remaining input *before*
  allocating, not after.
- Length arithmetic overflows. The classic instance is a length near the integer maximum
  producing a small value after an addition, passing a bounds check, and then being used
  as a large copy count.
- Nesting depth is unbounded, so a recursive descent decoder stack-overflows on a document
  of nothing but nested constructed tags.
- High-tag-number form encodes tags of 31 and above across multiple octets, with the same
  non-minimal-encoding question as lengths.
- OID arcs are base-128 with no length bound, and non-minimal arc encodings exist.
- BIT STRING carries an initial octet giving the number of unused trailing bits. It must
  be 0–7, and in DER the unused bits must be zero. A decoder that ignores it reads a
  different bit string than one that honours it.

## INTEGER is the canonical wrong-type bug

ASN.1 INTEGER is arbitrary precision and signed two's complement. Implementations map it
onto a platform integer, and the mismatch is the second flavour of parser bug from Step 3:
the parse succeeds on a well-formed input and constructs an object of the wrong type.

Two consequences worth checking by name. A certificate serial number with the high bit set
is negative as an INTEGER; implementations that treat it as unsigned disagree about the
serial, which is the field used for revocation. And a value larger than the platform width
either truncates, wraps, or raises depending on the language — the Bignum-to-Fixnum case
Bratus, Patterson and Shubina name, and which the SPW'15 organizers give in its X.509
form: a value correctly recognized as a string, then emitted into a narrow integer. See
Step 3.

## Strings and identity

X.509 puts identity in string fields, and ASN.1 has many string types with different
character sets: PrintableString, IA5String, UTF8String, BMPString, UniversalString, and
TeletexString, whose character set is famously under-specified in practice. The questions
for an audit:

- Do comparisons happen across types? A name encoded as BMPString and one as UTF8String
  can denote the same characters and compare unequal, or the reverse after normalization.
- Is normalization applied, once, before comparison? See the canonicalization notes in
  `differentials.md`.
- Are embedded NULs handled? The null-prefix attack — a CN of
  `bank.example\0.attacker.example` validating as one name and displaying as another — is
  exactly terminator-versus-length confusion between a length-prefixed ASN.1 string and a
  C string, and it is in `second-parsers.md` for that reason.

## Open types are declared context-sensitivity

`ANY DEFINED BY` and the newer open-type notation say outright that the type of one field
is determined by the value of another — usually an algorithm OID. This is the textbook
non-local dependency, and it is where implementations diverge most, because each must
maintain its own table mapping OIDs to types and those tables differ. An unknown OID's
handling — skip, reject, treat the value as opaque — is an accept-set decision that the
module does not make for you.

PKCS#1 signature padding is the worked example the literature uses: it was proved
context-sensitive and given an attribute grammar, and the Bleichenbacher forgery is what
an ad hoc padding check gets instead. `grammar-classification.md` has that thread.

## What verification buys here, and what it costs

ASN.1 is the format with the strongest evidence that proving things about a parser pays.
Pona and Zaliva's six properties — no out-of-bounds read, no out-of-bounds write,
rejection of every not-well-formed input, termination, a stack bound and a heap bound —
cover **49 of 52 ASN.1 CVEs**. That is a better argument for the recommendation than any
general appeal to rigour, and it is worth quoting when a team asks why this format in
particular.

Their calibration is worth as much: a fifteen-year-old ASN1C function that had survived
code review, unit tests and fuzzing still held three defects when someone proved things
about it, **one of them a bug in the specification rather than the code**. Fuzzing had not
found them because they were not crashes.

The cost is real and belongs in the same paragraph: roughly six person-years estimated,
DER only, and about fifteen times slower through extraction. `verified-parsers.md` has the
general treatment of what such a claim covers.

EverParse's ASN.1* formalises DER and has been evaluated over eleven million certificates,
which is the largest such evaluation in this corpus.

## What to check, and what to recommend

- Name the encoding rules, and test whether the reader enforces them. A short corpus of
  BER-only constructs — indefinite length, constructed string, non-minimal integer,
  `0x01` boolean, unsorted SET OF — fed to a reader that claims DER is a five-minute test
  with a high hit rate.
- Where two components see the same structure, differential-test them against each other;
  X.509 is where the langsec authors first applied parse-tree differential analysis, and
  the technique still fits this format better than most.
- Compile the module. Bound depth, total length, element count, and OID arc count.
- Never re-encode for verification. Verify over the received octets and carry those octets
  forward if they are needed again.

## Sources

- N. Pona, V. Zaliva. Research Report: Formally-Verified ASN.1 Protocol C-language Stack.
  LangSec / IEEE SPW 2020 — the six properties covering 49 of 52 ASN.1 CVEs, the
  fifteen-year-old function holding three defects including a specification bug, and the
  cost and DER-only scope.
- T. Ramananandro. EverParse: Secure Binary Data Parsers for Everyone. LangSec / IEEE SPW
  2023 (keynote) — ASN.1*'s DER formalisation and its eleven-million-certificate
  evaluation.

- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — PKCS#1 padding
  proved context-sensitive and given an attribute grammar, and X.509 as the format the
  authors applied parse-tree differential analysis to. The report does not claim the
  technique was invented for it.
- L. Sassaman, M. L. Patterson, S. Bratus, A. Shubina. The Halting Problems of Network
  Stack Insecurity. ;login: 36(6), 2011 — the causal chain from the Kaminsky-Patterson-
  Sassaman work: a context-sensitive format, a specification unsuited to generating a
  parser, hand-written parsers, and divergent parse trees over X.509 Common Names. It
  gives examples rather than a count.
- S. Bratus, M. L. Patterson, A. Shubina. The Bugs We Have to Kill. USENIX ;login: 40(4),
  2015 — the "over 20 ways different SSL/TLS implementations could interpret the same data
  in the certificate, including the Common Name" figure, reporting Kaminsky, Patterson and
  Sassaman's PKI Layer Cake; and the bignum-into-a-narrow-integer case.
