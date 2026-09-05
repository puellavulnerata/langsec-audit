# Parser differentials

Read this during Step 5. A differential exists when two components derive different
meanings from the same byte string. The security consequence follows whenever one of
those components is the one making a decision and the other is the one acting on it:
the validator says "safe" about a document the consumer never sees.

## Compare parse trees, not verdicts

The sharp version of this is the **parse tree differential**, formalized by Sassaman,
Patterson, Bratus, Locasto, and Shubina in "Security Applications of Formal Language
Theory" (Dartmouth TR2011-709, later IEEE Systems Journal 2013). Two implementations
agreeing that an input is valid tells you almost nothing. What matters is whether they
build the *same tree* from it: the same fields bound to the same spans, nested the same
way. An input that both accept but parse into different structures is the exploit
primitive, because each component then acts correctly on its own reading.

This is why "both parsers returned success" and "both produced a certificate" are not
tests. The X.509 collision work against the global PKI is the canonical demonstration:
implementations that all accepted a certificate while disagreeing about which bytes
constituted the name.

Two consequences for the audit:

- When looking for a second parser, compare what each one *builds*, not whether each
  one succeeds. Two functions that both return a boolean over the same bytes are a
  differential you cannot see until you make them return structure.
- When recommending a test oracle, require structural comparison. Equality on a
  serialized form is weaker and will pass on inputs that differ in tree shape but
  re-serialize identically.

## Differentials have an order

TR2011-709 gives the construction a hierarchy, and it tells you where else to look:

- **Zeroth order**: two implementations of the same protocol. Two steps — encode, decode.
  This is the case everyone thinks of.
- **First order**: two implementations of two *different* protocols with a transformation
  between them, say ASN.1 into HTTP. Three steps — encode, transform, decode. The
  transformation is the new attack surface: can input that is malformed with respect to
  the transform be built so the far end computes something unintended?
- The construction extends recursively for longer chains.

Most systems are full of first-order and higher cases and nobody audits them, because
each hop looks correct in isolation. Enumerate the transformation points — protocol
gateways, serialization format changes, encoding conversions, anything that reads one
language and emits another — and treat each as a differential site in its own right.

Clayton's attack on a national content-filtering system is the illustration: TCP packets
with a chosen TTL played the filter's redirection behavior against ordinary traffic to
reveal exactly which addresses were being blocked, using three protocols across three
parties. Composed systems acquire behaviors that are not present in any component, which
is the content of the hacker maxim that composition kills.

## Do not fix a differential with a monitor

A recurring proposal when two implementations disagree is to put something in front that
watches for the bad case. Understand what that costs before recommending it: for the
monitor to catch what the target will do, it must model the target's input processing —
which means the two must compute equivalently, and equivalence is undecidable above
deterministic context-free. The proposal trades an undecidable input-validation problem
for an undecidable equivalence problem, and adds the monitor's own parser bugs as new
attack surface.

This is why network intrusion detection has the evasion history it does, and why the only
approaches that made progress were the ones that matched the target's reassembly and
normalization semantics exactly rather than pattern-matching its traffic. A front end
that *recognizes the language and rejects* is a different proposition and a sound one;
see the constraints in `shotgun-parsers.md`.

## Postel's law is the generator

Being liberal in what you accept means each implementation accepts a slightly different
superset of the specification, which is the definition of a differential-rich ecosystem.
The principle maximized interoperability at the direct expense of consistent parser
behavior. When a codebase cites robustness as the reason it tolerates something
malformed, that is a finding, and the correct reading of the principle is that ambiguity
and computational complexity in protocols should be discouraged rather than absorbed.

## Deciding which language it is

Before any grammar applies, something decided which grammar. That decision is part of the
recognizer and is almost never audited as one, because it is usually not a decision at all
but a search: a battery of cheap detectors for magic values and synchronization patterns,
run in an order no specification fixes, terminating at the first hit. Two readers with
different detector sets, or the same set in a different order, extract different documents
from one byte string without either containing a parser bug.

This is `file(1)` and libmagic, MIME sniffing, container demuxing, archive readers that
accept several compression formats, and every antivirus scanner. The cleanest
demonstration is Dabrowski, Echizen and Weippl's barcode work: symbols containing two
valid codes at once, run past thirteen commercial readers, where some consistently
returned the inner code, some the outer, and several varied between scans of the same
symbol.

Two properties make this worse than an ordinary differential:

- **Identification often runs on a prefix.** Sniffing the first N bytes is a different
  function from identifying the whole artifact, and the consumer will have the whole
  artifact. Anything deciding on less input than the consumer sees is a second parser with
  a smaller domain.
- **It can be non-deterministic.** In the barcode case the outcome depends on framing and
  distance; in software it depends on how much of a stream had arrived when the sniff ran,
  on buffer sizes, on scan order. A differential that reproduces only sometimes is still a
  differential, and it is far easier to argue away.

What to recommend: fix the detection order and write it down; decode only the formats the
application actually needs, since every additional supported format is another way to be
read; and where more than one detector fires on the same artifact, treat that as grounds
for rejection rather than as a preference to resolve. Stopping at the first match is the
choice that hides the ambiguity.

**Redundancy is carrying capacity.** The barcode result rests on a mechanism that
generalizes past format identification. Forward error correction exists to repair
corrupted codewords transparently, so an attacker may overwrite up to the correction
margin with an entirely different message and the host message still decodes bit-for-bit.
Nothing above the decoder sees corruption, because there is none left by the time the
bytes arrive there — a QR symbol at its 30% correction level hosts a complete second
symbol. This is unlike the packet-in-packet family, where the host frame has to be damaged
for the interior one to surface; here the host is intact and both messages are valid. The
reasoning applies wherever error correction sits in the stack, including DVB, storage and
ECC memory, and to non-correcting ignorable space generally, for which see
`format-design.md`.

## A stage that cannot reject is not a recognizer

Some stages on an input path are total functions: every input yields an output and there
is no failure mode. Forward error correction is the pure case. A block decoder matches the
received window against the code points and emits the nearest one; it has no
invalid-symbol output, because producing one would defeat its purpose. Its accepted
language is therefore everything, which puts it at the top of the ladder by a route nobody
notices, and every layer above receives well-formed symbols because the decoder supplies
them — not because the sender did.

Goodspeed's 802.15.4 result is what that permits. Symmetries of this kind are expected of
optimal error-correcting codes, which place their points as far apart in Hamming distance
as they can precisely to survive random chip flips — Goodspeed argues from that general
property rather than computing this code's minimum distance. The symmetry it gives the
code set is the problem: rotating any code by an eighth of its length yields another valid
code, and the sixteen fall into two orbits under repeated rotation. Chips arrive as a
stream with no enforced word boundaries, so an attacker who shifts the transmission by an
eighth of a symbol produces a sequence the receiver decodes — correctly, with no error
indication, at Hamming distance 4 or less throughout, well inside the margin the code was
chosen for — as a *different* frame, preamble and Start of Frame Delimiter included. The
received frame can share no symbols at all with the transmitted one. The property that
makes the code optimal against nature is the property that makes it steerable by an
adversary.

This is the differential nobody looks for, because it is not between two implementations:
it is between the sender and the receiver of one protocol, possibly running identical
code. The assumption that the objects the receiving stack constructs are the objects the
sending stack transmitted is so basic that it hardly ever gets explicitly specified as a
security requirement, so almost nothing tests it. Every technique in this file otherwise
takes for granted that both sides parsed the same bytes.

Two generalisations past radio:

- **Element boundaries are constructed by the receiver, not carried by the stream.**
  Deciding where one element ends is itself a recognition decision, made by an automaton
  one layer below wherever the design document starts. If nothing in the audit covers that
  automaton, the boundaries every higher layer reasons about have no owner.
- **Every coercing transform on the input path is a candidate.** Unicode normalisation and
  case folding, charset transcoding with replacement characters, lenient numeric parsing,
  HTML tag-soup recovery, unknown-field skipping, anything that "repairs". Each maps
  inputs the sender never produced onto outputs the receiver acts on. In Step 1, when
  recording what has already happened to the bytes, mark which stages can fail and which
  cannot; the ones that cannot are where the accepted language is wider than anyone's
  model of it.

## Where a second parser hides

**Two implementations in one tree.** A C fast path and a scripting-language slow path.
A kernel-side and a userspace-side reader. A parser and its serializer, which encodes
an implicit second model of the format. A validator run at ingest and a processor run
later, each with its own idea of the layout.

**Across a network boundary.** Proxy versus origin is the canonical case. HTTP request
smuggling comes entirely from this: `Content-Length` versus `Transfer-Encoding`,
duplicated headers, whitespace before the colon, obsolete line folding, bare CR. Any
place where one party frames messages for another is a candidate.

**Canonicalization gaps.** Validation performed on a decoded form and processing on the
raw form, or the reverse. Percent-encoding, Unicode normalization and case folding,
path separators and `..` segments, IDN and homoglyphs, overlong UTF-8. The check and
the use must operate on the same representation, and the safe direction is: decode
once, canonically, reject anything non-canonical, then never re-decode.

**Signature or checksum coverage mismatch.** X.509 signed-versus-reencoded TBS
structures. JWT algorithm confusion and unverified header fields. DER's canonical rules
versus a BER-tolerant reader accepting non-minimal integers, indefinite lengths, or
redundant leading zeros. ZIP central directory versus local headers. In each case the
authenticated bytes and the interpreted bytes are not the same bytes.

**Trust chains are chains of parsers.** Generalizing the previous case: wherever a
signature and the object it signs both live inside a package with a nontrivial container
format, their locations are computed *from the package metadata*, so the correctness of
signature verification depends on every component in the chain interpreting that metadata
identically. The Android Master Key bugs are the clean instance — a Java library verified
the signature over an archive and a C++ installer extracted it, and the two disagreed
about the archive's contents, so unsigned content installed. Enumerate the components
that read the container: verifier, extractor, installer, indexer, scanner. Each is a
parser, and one disagreement anywhere in the chain voids the signature for the whole
chain. A signature only attests to what a parser said the bytes were.

**Terminator versus length confusion.** A field carried with an explicit length by one
layer and read as NUL-terminated by another. The classic instance is the X.509
null-prefix attack, where a CN of `bank.example\0.attacker.example` validates as one
name and displays as another. Look for any string that crosses between a
length-prefixed representation and a C string.

**Specification ambiguity.** "Implementations SHOULD ignore unknown fields."
"Implementations MAY reject." Every such clause licenses two conforming
implementations to disagree, and the audit should list them as findings against the
format, not the code.

**Duplicate fields.** First-wins, last-wins, merge, or reject — pick one and check that
every consumer picks the same one. JSON objects with repeated keys, HTTP headers,
query-string parameters, protobuf repeated scalars.

**Numeric edges.** Leading zeros, explicit `+`, `NaN` and infinities, integers past
2⁵³ in JSON, non-ASCII digits, locale-dependent separators. Two readers rarely agree
on all of these and almost never document which they accept.

**Bug compatibility.** An implementation that accommodates a known-broken peer adopts
that peer's accept-set as part of its own, and then propagates it to everyone who has to
interoperate with *it*. Several Web servers implemented TLS/SSL 3.0 incorrectly on
purpose so as to work with Internet Explorer; the deviation outlived the reason for it.
This is grep-able in a way most differentials are not: look for comments and flags naming
another product, `compat`, `quirks`, `legacy`, `workaround`, or a specific version, on
the input path. Each one is an undocumented addition to the accepted language, and the
audit should ask whether the peer it accommodates still exists.

**Version negotiation and downgrade.** The union of all versions the code will parse is
the real input language; the version the developer had in mind is not.

**Recovery paths.** A reader that repairs rather than rejects has a second accept-set,
reached only on inputs that already failed the first one — which is to say, on inputs an
attacker chose. PDF's cross-reference reconstruction is the standard example and is not
defined by the standard at all, so every implementation's recovery is its own dialect
(`trust-chains.md`). The finding is not that recovery exists but that recovery and
verification are reached by different inputs: a scanner that gives up where a renderer
repairs is a filter with a documented bypass.

## Finding them in a specific codebase

- Grep the format's magic bytes, tag constants, and field-name string literals across
  the whole tree. Each additional hit is a candidate second parser.
- Count call sites of the low-level readers (`ntohs`, `read_u32`, cursor helpers). A
  format with one recognizer has few, in one file.
- Look for the same length being computed twice by different expressions.
- Look for a "quick check" function used for early rejection or routing. It is a second
  parser with a lower standard, and routing decisions made from it are decisions made
  outside the recognizer.
- Look for re-serialization anywhere in the path. If bytes are parsed, modified, and
  written back, the writer is a second model of the format.
- Grep the repair vocabulary — `recover`, `repair`, `rebuild`, `salvage`, `resync`,
  `fallback`, `lenient`, `tolerant` — and, for each hit, ask which components take that
  path and which do not.

## Testing for disagreement

Structural findings are stronger than tests, but tests are what convince people:

- **Round-trip idempotence.** `parse(serialize(parse(x)))` must equal `parse(x)` for
  every `x` the parser accepts. Failures are exactly the inputs where the two models
  differ.
- **Byte-level canonicality.** For formats that claim a canonical encoding, check
  `serialize(parse(x)) == x` for accepted `x`, and treat mismatch as "should have been
  rejected."
- **Differential fuzzing.** Run both paths over the same corpus and compare parsed
  results, not just crash behavior. If a second implementation of the format exists
  anywhere — a Kaitai-generated reader, another language's library, a spec-derived
  reference — use it as the oracle.
- **Accept-set diffing.** Generate inputs from the declared grammar and confirm the code
  accepts them; mutate them and confirm it rejects. The interesting bugs are in the
  gap between the declared language and the implemented one, in both directions.

## Disagreement is also identity

Not every differential is an exploit, and the ones that are not still belong in the
report. Implementations differ in how they answer inputs the specification does not cover,
and those differences identify them. Analysis of electronic passports from ten countries
recovered the issuing nationality from the error responses returned in abnormal sessions —
in a protocol designed specifically not to leak that, where the replies to inputs nobody
specified turned out to be more distinctive than the data the design was protecting.
`nmap`'s OS detection is the same technique aimed at TCP stacks, and state machine
inference has since reproduced the distinguishers independently.

So when the report answers "what does the attacker get," implementation and version
identification is an available answer, and it is the one to give when the disagreement is
real but no bypass follows from it.

## The structural fix

One recognizer, producing one canonical in-memory type, from which every other
representation is derived. Routing decisions, authentication, logging and dispatch all
read from that type and never from the wire bytes. Where a second implementation is
unavoidable — a proxy that must forward, a reader in another language — the two must be
generated from a single grammar, or one must be treated as untrusted and its output
re-validated by the other.

## Sources

- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 (later IEEE Systems
  Journal 7(3), 2013) — the parse tree differential itself, the zeroth- and first-order
  hierarchy that says where else to look, Clayton's content-filter attack as the
  higher-order illustration, and why a monitor trades input validation for an undecidable
  equivalence problem.
- A. Dabrowski, I. Echizen, E. R. Weippl. Error-Correcting Codes as Source for Decoding
  Ambiguity. LangSec / IEEE SPW 2015 — the barcode symbols carrying two valid codes at
  once across thirteen commercial readers, the non-determinism of the outcome, and error
  correction as carrying capacity.
- T. Goodspeed. Phantom Boundaries and Cross-Layer Illusions in 802.15.4 Digital Radio.
  LangSec / IEEE SPW 2014 — a total decoder as a stage that cannot reject, the chip-code
  rotation that steers the receiver into decoding a different frame, and the unstated
  assumption that received objects are the transmitted ones.
- L. Sassaman, M. L. Patterson, S. Bratus. A Patch for Postel's Robustness Principle.
  IEEE Security & Privacy, March/April 2012 — ambiguity as a property of the protocol
  rather than of a message, and why robustness cited as a reason to tolerate malformation
  is a finding.
- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — the parse-tree
  differential argument behind liberal acceptance generating a differential-rich
  ecosystem, and CleanFeed, which that report attributes to British Telecom.
- E. Poll, J. de Ruiter, A. Schubert. Protocol State Machines and Session Languages:
  Specification, Implementation, and Security Flaws. LangSec / IEEE SPW 2015 —
  disagreement as identity: e-passport nationality recovered from abnormal-session
  responses, and state machine inference reproducing the distinguishers.
