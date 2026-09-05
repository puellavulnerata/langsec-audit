# pona-verified-asn1-2020

## What it is
Pona and Zaliva's research report (Digamma.ai and CMU, LangSec / IEEE SPW 2020) on an
in-progress effort to formally verify the C code of ASN1C — the mature open-source ASN.1
compiler at `github.com/vlm/asn1c` — in Coq, rather than build a new verified stack. Two
things make the report worth reading independently of whether the verification finishes.
The first is a classification of four years of ASN.1 CVEs into the properties whose
absence caused them, which turns "ASN.1 parsers are buggy" into a short list of things to
prove or test for. The second is what happened when they verified one small,
fifteen-year-old, heavily used function: three previously unreported defects, one of which
was a defect in the specification rather than the code. The verification architecture is a
refinement stack — a hand-written high-level Coq specification of the ITU-T text, an
executable specification proved equivalent to it, a Verified Software Toolchain
specification in separation logic, and Clight ASTs produced from the real C by CompCert's
`clightgen` — with the proof obligation being that the Clight semantics of each function
meets its VST specification. Scope for the first stage is DER, because that is what X.509
uses.

## Claims and figures
- **The CVE study** (§I-B, table in Appendix B). Fifty-two ASN.1-related problems from
  four years of CVEs across Apple, axTLS, Botan, Bouncy Castle, libcrypto++, libtasn1,
  LibTomCrypt, the Linux kernel, MatrixSSL, Mozilla NSS, Objective Systems, OpenSSL,
  PolarSSL, RSA BSAFE, Samba, Samsung, Snapdragon, strongSwan and Wireshark. Of the 52, 39
  are memory safety, 6 are stack and heap bounds checking, and 3 are "issues caused by
  applications accepting poorly formed ASN.1 input."
- **Six properties would have prevented 49 of the 52, over 90%** (§I-B): absence of read
  memory access violations; absence of write memory access violations; strict standard
  compliance, meaning detecting not-well-formed input; guaranteed parser termination;
  guaranteed bounds on stack size; guaranteed bounds on heap size.
- **The per-CVE column in Appendix B is a usable taxonomy**, and several rows name the
  mechanism directly: axTLS CVE-2018-16149 "blindly trusts the declared lengths in the
  ASN.1 structure"; Bouncy Castle CVE-2016-1000338 and CVE-2016-1000342, "introduction of
  'invisible' data into a signed structure"; Linux kernel CVE-2016-2053, "skipping
  non-optional fields after optional"; strongSwan CVE-2017-9023, classified under
  *Termination*, an infinite loop in CHOICE parsing; OpenSSL CVE-2018-0739 and Wireshark
  CVE-2016-4421, both stack exhaustion by excessive recursion / deeply nested data;
  Wireshark CVE-2018-14343, integer overflow in BER lengths; LibTomCrypt CVE-2016-6129,
  "does not validate that the message length is equal to the ASN.1 encoded data length";
  libcrypto++ CVE-2016-9939, a heap-bounds case where a failure path zeroes a large
  allocation and the wipe itself is the denial of service; RSA BSAFE CVE-2018-11054,
  classified as *Native integer overflows*.
- **Three defects found in `asn_strtoimax_lim`** (§II-B-1), a function whose lineage
  traces back fifteen years, which is part of a mature well-tested compiler in production
  use, and which had "passed all human code reviews as well as unit and fuzzying tests."
  XER decoding of INTEGER, OBJECT IDENTIFIER and RELATIVE-OID depends on it, and so
  therefore does every constructed type built from those.
  - *Negative range bug.* Parsing a string representing a number smaller than `MIN_INT`
    succeeds instead of returning a range error, because the absolute value exceeds
    `MAX_INT` and the negative number cannot be represented as value × sign while the
    value is held in a signed integer. The paper's illustration is an 8-bit system with
    `MAX_INT` 127, where `"-1281"` parses successfully and yields −127. Reported and
    fixed.
  - *Pointer aliasing.* The `end` out-parameter can overlap the input; under some
    circumstances the value of the `end` pointer is treated as part of the input data and
    the resulting error value is wrong. The condition never arises with non-overlapping
    arguments, which the authors describe as an implicit precondition that should have
    been part of the function's specification.
  - *Specification ambiguity.* After fixing the first two, they proved the function meets
    the specification they had written — and then noticed that for input `"a"` it records
    the value 0, the same as for `"0"`, and returns `EXTRA_DATA`, the same as for `"0a"`.
    Probably unintended, and missed by the first proof because that proof entangled the
    functional and memory specifications, making the specification hard to read.
- **The only specification that existed** for that function was a source comment saying it
  parses until `*end`, returns the position after the last parsed character through the
  same pointer, and warns that this behaviour differs from `strtol`/`strtoimax(3)`.
  Everything else "must be inferred from the source code and usage examples."
- **BOOLEAN did not match DER** (§IV): even for the simplest type, "we find that the
  decoder was not behaving according to the standard; in particular, several encodings for
  boolean values were possible, which clearly violates the ASN.1 standard for DER." The
  companion deck supplies the mechanism: BER §8.2.1 says the contents octets shall be a
  single octet and §8.2.2 says FALSE is zero and TRUE "shall have any non-zero value, as a
  sender's option", while DER clause 11.1 pins TRUE to all-ones; the ASN1C
  `BOOLEAN_decode_ber` listing checks `length != 1` and then stores the raw octet.
- **The DER formalization records exactly which clauses become constraints** (§IV): for
  long-form INTEGER, definite length (10.1), `1 < length`, and the two minimal-form
  conditions from 8.3.2 (a) and (b) — the second octet must not be all-ones and its high
  bit must be set. This is a worked example of translating canonical-encoding prose into
  checkable predicates.
- **Cost of verification** (§III): ASN1C's backend is around 21,000 lines of C, of which
  the X.509-relevant part is estimated at 3,000. seL4 took 18 person-years for 8,700
  lines. The authors' conservative estimate for this project is 6 person-years, discounted
  because the C semantics, machine-arithmetic automation and separation-logic tooling
  already exist.
- **Extraction is not a substitute** (§II-A): code extracted from Coq is not itself
  formally verified, may be incompatible with surrounding code, and in their
  floating-point experiment "performed 15 times slower than the ASN1C" (footnote 2). This
  is the stated reason for verifying the existing C rather than deploying extracted OCaml.
- **VST versus direct operational-semantics proof** (§II-B-2, II-B-3): the direct proof
  was shorter and more straightforward for memory safety, but entangled functional and
  memory specifications; VST separates them and gives a uniform way to state functional
  correctness and memory safety, "which reduces the chances of having the wrong
  specification." The authors chose VST for the large project despite the tactics not
  reducing overall proof effort much.
- **The roundtrip property is proved in one direction only** (deck): the theorem states
  that if the encoder produces `ls` from `b`, the decoder recovers `b` from `ls`. Decode
  after encode, not encode after decode — the only direction available for a non-canonical
  encoding.
- **The standard's size** (§I-B): twelve sub-standards spanning 862 pages plus corrigenda;
  the unabridged X.509 ASN.1 module is about 1,000 lines of ASN.1.
- ASN1C supports BER, DER, CER, XER, PER and OER (§III); a compiled type becomes a
  `TYPE_descriptor` tree of tags and decoder types, and the decoder that walks it
  "corresponds to a transition system" and can equally be read as a sequence of parser
  combinators (§IV).
- Related work (§V): EverParse builds its own verified stack rather than verifying an
  existing one; Narcissus generates only functional parsers; Galois abandoned full ASN.1
  verification and now targets a limited V2V subset.

## Generalizes
**The six-property list is a checklist for any binary parser, not just ASN.1.** No
out-of-bounds read, no out-of-bounds write, rejection of not-well-formed input, guaranteed
termination, bounded stack, bounded heap. Its value is that it is short, that each item is
independently testable without a proof assistant, and that a measured 90%+ of a real CVE
population falls under it. An audit can ask which of the six the code can currently
demonstrate and by what means, and the answer is usually "none, and nobody asked."

**Termination and resource bounds are first-class parser properties, not hygiene.** The
population contains an infinite loop in CHOICE parsing and several stack exhaustions from
nesting; treating those as the same class as an out-of-bounds read, rather than as
availability nuisances, is the right framing for a report.

**A function with no specification cannot be wrong, and that is the finding.** The only
description of `asn_strtoimax_lim` was a comment warning that it differs from the standard
function it resembles. Every implicit precondition — here, non-overlapping pointer
arguments — is a term in a contract nobody wrote, and callers satisfy it by luck.

**Proving a function against a specification finds specification bugs, not only code
bugs.** The third defect was invisible until the specification was written down in a form
where its consequences could be read off. The generalizable, tool-free version: write the
input-output relation for the recognizer as a table over classes of input, and look for
two distinct inputs mapped to the same output that should not be, and for outputs that are
reachable in more than one way.

**Fuzzing, unit tests and code review did not find these.** All three defects survived
fifteen years of a widely deployed function under all three. That is a calibration fact
for a report arguing that testing does not establish an accept-set.

**"Verified" is scoped, and the scope here is small and explicit.** The stage-one target
is DER only, of six supported encoding rules, and X.509-relevant code only, roughly 3,000
of 21,000 lines. A claim that "the ASN.1 stack is verified" would be wrong in both
dimensions.

**Extraction from a proof assistant is not free.** A 15× slowdown and an unverified
extraction step are the honest costs of the correct-by-construction route, and they are
the reason this project verifies C instead.

## Specific
The Coq, VST, CompCert, Clight and `clightgen` mechanics; the `data_at` and separating-
conjunction predicates; the relational-versus-executable specification split; the
`Z_of_string` / `Z_of_string_C` intermediate specifications and the reason for having two;
the CIC certificate and the trust reduction to the Coq kernel; the QuickChick and OCaml
extraction branches of Figure 1 that the authors say they may not pursue. The person-year
estimates are specific to this codebase and this toolchain. `asn_strtoimax_lim`'s three
defects are specific to ASN1C, though the shapes they exemplify are not.

## Audit actions
- Ask, of any binary parser, which of the six properties can be demonstrated and how:
  out-of-bounds reads, out-of-bounds writes, rejection of not-well-formed input,
  termination, stack bound, heap bound. Report the ones with no evidence as findings, and
  say what would supply evidence for each — a sanitizer run, a depth cap that is a
  documented property of the format, a decreasing measure per loop.
- Grep for the string-to-integer conversions on the parse path and check the
  negative-range case specifically: a value below the minimum whose absolute value exceeds
  the maximum. Feeding `MIN_INT − 1` and `MIN_INT` as decimal strings to any hand-written
  `strtol`-alike is a two-minute test with fifteen years of precedent.
- For any function taking both an input pointer and an out-parameter pointer, ask whether
  they may alias, and whether that precondition is written anywhere. If it is not, it is
  not a precondition; it is an assumption.
- Where the code claims DER, test BOOLEAN with `0x01`, and INTEGER with a redundant
  leading zero or `0xFF` octet. The ASN1C BER boolean decoder stores whatever single octet
  it is given, which is correct for BER and wrong for DER; the same shape appears wherever
  a "DER" reader is a BER reader with a label.
- Where a roundtrip property is claimed, ask which direction. Decode-after-encode is
  provable for BER; encode-after-decode is not, and code that relies on it — re-encoding
  to compare, to hash, or to verify a signature — is relying on the direction that does
  not hold.
- Where a component is described as verified, get the scope in two dimensions before
  repeating the claim: which subset of the format, and which fraction of the code.

## Rules
Rule 2 principally: strict standard compliance, termination and resource bounds are all
statements that recognition completes, and completes as a decision, before anything acts
on the input. Rule 3 secondarily: the DER-versus-BER boolean divergence and the "invisible
data in a signed structure" CVEs are component-disagreement findings, and the
one-directional roundtrip theorem is a precise statement of how far agreement can be
established for a non-canonical encoding. Rule 1 in the background — the paper's implicit
argument for restricting to DER is that the weaker, canonical sublanguage is the one that
can be recognized exactly.

## Limits
This is a status report on unfinished work. Nothing in ASN1C is verified as of the paper:
the completed artifacts are a floating-point encoder/decoder pair in Coq (an exploratory
exercise the authors then set aside), a proof of `asn_strtoimax_lim`, and partial BER/DER
formalizations of BOOLEAN and INTEGER. The 6-person-year estimate is an estimate, and
described as conservative by comparison with seL4 rather than derived from measurement.

The CVE study's boundaries matter. It is 52 items from a keyword-driven search of four
years of the CVE database, so it measures reported ASN.1 CVEs in that window, not the
population of ASN.1 bugs; the vendor list is skewed toward widely audited open-source
crypto libraries. Two of the 52 rows have no property assigned at all. The claim is that
proving the six properties "can prevent" 49 of 52, which is an argument about the class
each bug falls into, not a demonstration that any proof would have caught any particular
one. Memory safety dominates the count (39 of 52) largely because these are C
implementations; the ratio should not be quoted for a memory-safe stack.

The verification architecture's own gaps are stated: extraction from Coq is unverified,
the high-level specification is a manual translation of ITU-T prose and is therefore the
trusted base, VST supports "a realistic subset of C" and the authors expect ASN1C to need
refactoring to fit it (§III lists which C features to avoid and which manual optimizations
to remove as open questions). Verification covers what the specification says; the third
defect they found is direct evidence that a specification can be both proved and wrong.

## Existing coverage
`asn1-format.md` already covers most of the format material: BER's ambiguity by design and
the list of constructs that vary, including BOOLEAN — "any non-zero content octet is true
in BER; DER requires `0xFF`" — non-minimal INTEGER encodings, indefinite length,
constructed strings, SET OF ordering and DEFAULT omission; the recurring finding of "a
reader that claims DER and accepts BER"; the length/depth/arithmetic section covering
allocation from a length field, length-arithmetic overflow, unbounded nesting depth, and
high-tag-number and OID arc encodings; INTEGER as the canonical wrong-type bug; open types
as declared context-sensitivity; and the five-minute BER-constructs test against a
self-described DER reader. It also already says "never re-encode for verification." The
Kaminsky–Patterson–Sassaman causal chain — context-sensitive format, specification
unsuited to generating a parser, hand-written parsers, divergent parse trees — is the
frame this paper's CVE table populates with instances.

`parser-combinators.md` has "'Verified' is a scoped claim; find the scope," with the four
questions to ask, and its termination-as-a-type-obligation section covering Bogk and
Schöpl's dependent-pair result type and the step-indexing anti-pattern; it names EverParse
and Narcissus in passing. `weird-machines.md` §"Verification is not immunity" has the
program-proof-aliasing argument and the CompCert memory-model gap. `reporting.md` requires
recording which property a verification claim covers and over what abstraction.
`shotgun-parsers.md` has the taxonomy-rather-than-a-list instruction that the six-property
list instantiates. `context-sensitivity.md` covers cross-element length relationships.

Not in the tree: the six-property list itself, any quantified CVE population for a format,
the specific finding that a function surviving fifteen years of review, unit tests and
fuzzing still held three defects, the one-directional roundtrip theorem as the honest form
of a roundtrip claim, the aliasing-as-unwritten-precondition shape, and the cost figures
(person-years, 15× extraction slowdown) that make a verification recommendation honest.
