# tullsen-safe-asn1-2018

## What it is
Mark Tullsen's LangSec 2018 talk (45 slides, 32 numbered), explicitly a position paper on
how one would get safe and secure ASN.1 encoders and decoders. It argues that ASN.1's
useful properties are the direct cause of its implementation complexity, separates
essential from accidental obstacles, then walks the routes to trustworthy
encoder/decoder code — generate it, test it, build a verified compiler, stage the problem
through a simpler intermediate language, verify a given encoder/decoder pair after the
fact, or test several implementations against each other for consensus — and reports which
of them Galois had actually done. The technical detail of the completed work
is in the CAV 2018 paper on formal verification of a vehicle-to-vehicle messaging system.

## Claims and figures
- The framing claim: **ASN.1 is not a format, not a single specification, and not a
  library anyone can implement once — it is a language in which hundreds of protocols and
  data formats are defined.** Decoding ASN.1-defined messages is "definitely on the attack
  surface."
- Five properties on the credit side, each named as a cause of complexity on the debit
  side. *Abstract*: ASN.1 fixes neither an implementation language nor a concrete
  representation, so `T ::= SEQUENCE (SIZE(1..4)) OF INTEGER` may become `int T[4]`, `int
  *T`, or a linked list. *Expressive*: the constraint language exceeds what typical
  programming languages offer, with worked examples — `VisibleString (SIZE(5..50))
  OPTIONAL`, `VisibleString (SIZE(2) ^ FROM ("A".."Z"))`, `NumericString (SIZE(5 | 9))`,
  `INTEGER (1..99999)`, `INTEGER (110 | 220)`, `INTEGER (8..12 | 14..19)`, `SEQUENCE
  (SIZE(1..100)) OF Item`. *Compositional*: a real module system, references to external
  modules, and Information Objects for embedding data of undetermined type. *Versatile*:
  BER, DER, XER, CXER, PER/UPER/CPER/CUPER, OER/COER, with "canonical" meaning a value has
  exactly one valid encoding, and self-describing (BER, DER) distinguished from bit-
  efficient (PER, OER) which cannot be decoded without knowing the ASN.1 type.
  *Extensible*: the extension marker with an exception marker, `...!1`, and versioned
  extension blocks `[[ ... ]]`, where the bits on the wire say whether the data is base or
  extension, so version-1 encoders and decoders work on version-2 data.
- **Essential obstacles** (Brooks's sense): each of the five likeable properties costs
  complexity in the definition language, a non-trivial learning curve, complexity in the
  compiler, and complexity and multiplicity in the encode/decode routines. Consequence
  stated flatly: fully compliant compilers are expensive and proprietary. And: there will
  be a loss of abstraction in the concrete types, leaving room for errors in the
  interfacing code — named as the cost of abstractness, expressiveness and extensibility.
  With the bit-efficient encodings, simpler library-based solutions are inadequate and a
  compiler using global knowledge and constraint solving is recommended.
- **Accidental obstacles**: evolutionary artifacts that force support for old features and
  old specifications (explicit TAGS versus AUTOMATIC TAGS, newer encoding schemes that fix
  older ones, methods to encode unknowns or parameters); over-complexity (Information
  Objects, encoding details such as long tags versus long lengths versus long values, many
  closely related encoding schemes where whether a canonical encoding exists differs); and
  the ASN.1 language itself, which takes **literally thousands of grammar rules to
  parse**.
- On generating good code: rolling your own is possible ("isn't ASN.1 simple stuff: just
  serializing/deserializing?"); open-source compilers are limited in features and support
  and their output is not written for clarity or verification; commercial compilers and
  libraries have shipped flaws, with the Objective Systems compiler's "bad memory bug" and
  an exploitable flaw in a Microsoft Windows library that persisted for years given as
  instances. **None of these can guarantee security.**
- On testing: extensive testing is incomplete, expert human testing is a good idea,
  Dijkstra on presence versus absence of bugs, and an exhaustive-testing calculation — a
  `bool decode(uint64_t x, uint64_t y, uint64_t z)` at 1ms per call would take **2 × 10⁴⁷
  years** to test exhaustively.
- Route "secure code by construction": a fully compliant open-source ASN.1 compiler, made
  verified, with its libraries verified too, and made certifying so it emits a proof of
  correctness or safety. Assessment: **immensely large effort.**
- Route "divide and conquer", two forms. A full-ASN.1 to **ASN.1-lite** transformation
  tool that could **possibly remove 80% of the complexity of ASN.1**, letting simpler
  open-source tools handle the rest, on the observation that much of ASN.1's complexity
  goes away in compilation. And an **Intermediate Language for Serialization (ILS)**,
  "just powerful enough to describe BER, DER, UPER, OER", giving a pipeline `spec.asn` →
  `spec(uper).ils` → `spec.c` with the stages VALUES and BITS, so the parts can be
  verified separately. What primitives and combinators such a language needs is marked
  TODO.
- Route "post-hoc verification": for a given encode/decode pair on a given specification,
  verify the code. The costs named are expertise, effort, and redoing the verification on
  every specification or code update. **What to verify matters: full verification with
  respect to ASN.1 semantics is "highly infeasible"; verifying encode/decode consistency —
  the round-trip property — is feasible, and a proof of memory safety comes as a
  consequence.** Galois did this for 1,000+ lines of C implementing the Basic Safety
  Message in V2V (J2735.asn), one part and a subset of ASN.1; the automatic verification
  needed expert assistance in the form of lemmas to get SAW to terminate, and it does not
  support all ASN.1 constructs. The stated next step is to generate the lemmas and hints
  alongside the C so that SAW terminates for any specification.
- Route "intelligent consensus testing", funded by the DOT and in progress at the time:
  ask whether implementations A, B and C are equivalent, by generating tests (legal and
  illegal values, QuickCheck/SmallCheck-style rather than enumerating every number in
  `INTEGER(1..1000000)`), writing glue code per implementation, and checking all
  implementations match. The glue is called out as **non-trivial: every compiler or
  library has a different API for creating values, encoding, and decoding.** The goal
  stated is consensus among two or three implementations, using something like ILS so
  results apply across encoding schemes.
- Backup slides on abandoning ASN.1 for protobuf, JSON, Avro or XML: it could reduce the
  complexity, and is relevant for a new format not needing to interoperate — but those
  generally lack the five likeable properties, **have no separable specification of the
  data, are not primarily data-description languages, and are tied to implementations**,
  with the open question of whether a specification for the encoding exists at all. The
  verification effort remains either way.

## Generalizes
The essential-versus-accidental split is a reporting tool that works on any format. An
audit that lists a format's problems as a flat list invites the reply that they are all
fixable; separating the complexity that pays for a property the deployment needs from the
complexity that is only historical tells a maintainer which items to argue about. The
specific pairing Tullsen makes — every property on the credit side has a named cost on the
debit side — is the version worth copying.

Four claims transfer past ASN.1 directly:

**A schema notation with a rich constraint language declares bounds the code may not
enforce.** The `SIZE`, range, union-of-ranges and alphabet constraints in the examples are
machine-readable statements of exactly the bounds Step 7 asks for as "a documented
property of the format". Where a project has a schema and a hand-written reader, the
constraints in the schema and the checks in the code are two lists that can be diffed, and
everything in the first and not the second is a finding with the specification on its
side.

**Loss of abstraction in the concrete types is where the interfacing bugs live.** The
notation names an abstract value; the generated or hand-written code names a C
representation; nothing forces those to correspond, and one abstract type has several
plausible representations. That is a general property of any schema-to-code mapping —
protobuf, Thrift, Kaitai, an IDL — and it locates the bug class between the generated code
and its callers rather than inside the parser.

**The choice of what to verify is a scoping decision that should be recorded.** Tullsen's
ranking — full semantic conformance infeasible, round-trip consistency feasible and
yielding memory safety as a by-product — is a useful calibration when an audit meets a
verification claim, because it says what the cheap achievable property is and therefore
what a project probably has. Round-trip consistency is not conformance to the
specification, and a verified round trip is compatible with both parties being wrong about
the format in the same way.

**Bit-efficient encodings remove self-description, and that changes the audit.** BER and
DER are self-describing; PER and OER cannot be decoded without knowing the abstract type,
so the schema is not documentation but a required input to decoding. Any format with that
property — protobuf without its `.proto`, PER, a packed struct — means a schema mismatch
between two peers is not a parse error but a silent misparse. That reasoning is
format-independent.

The staging idea — compile a big language into a small intermediate one and verify the
pieces — recurs across the corpus and this is another instance of it.

## Specific
The 80% complexity-reduction estimate for ASN.1-lite, the ILS design, the thousands of
grammar rules, the specific evolutionary artifacts (TAGS, Information Objects, long tags
versus long lengths), and the extension-marker syntax are all facts about ASN.1. The V2V
verification result is about one message in one profile of one standard. The compiler
landscape claim — fully compliant compilers are expensive and proprietary — is ASN.1's
situation and does not describe schema languages generally.

## Audit actions
- Get the ASN.1 module and extract its constraints — every `SIZE`, every value range,
  every `FROM` alphabet, every union of ranges. Then find each one in the code. The
  unchecked ones are findings, and they come pre-justified by the specification.
- Name the encoding rules before anything else, and specifically ask whether they are
  self-describing or type-directed. For PER, UPER, OER and their canonical variants,
  establish that both peers compile the same module version, since there is no framing to
  catch a mismatch.
- Where a schema is compiled, look at the boundary between generated code and hand-written
  callers rather than at the generated decoder. Tullsen locates the errors in the
  interfacing code, and that is where an over-wide or under-wide C representation of an
  abstract type shows up.
- When told an encoder/decoder pair is verified, ask which property. Round-trip
  consistency is the affordable one and is not conformance; ask separately what connects
  the code to the module, and which ASN.1 constructs the verification does not support.
- Where several ASN.1 implementations exist in one system — a library on one side, a
  compiler's output on the other, a hand-rolled reader in a gateway — differential-test
  them on generated legal *and illegal* values rather than a corpus, and budget for the
  glue code, which Tullsen reports as the non-trivial part because every implementation
  exposes a different API for value construction, encoding and decoding.
- Treat "we should drop ASN.1 for protobuf/JSON" as a proposal that must answer whether
  the replacement has a separable specification of the data and a specification of the
  encoding. Tullsen's answer for the common alternatives is that they do not.
- Use the exhaustive-testing figure when a project claims coverage by testing: three
  64-bit arguments at 1ms each is 2 × 10⁴⁷ years.

## Rules
Rule 1 throughout: the argument is that ASN.1's expressive power is real privilege granted
to whoever writes the module, and that the route to safety is to weaken the language being
implemented (ASN.1-lite, ILS) rather than to harden implementations of the full one. Rule
3 in the consensus-testing route, which is the undecidability of component agreement met
with the only available response — testing.

## Limits
A position paper, and it says so. The only completed result is the V2V verification:
1,000+ lines of C for one message type, a subset of ASN.1, needing hand-supplied lemmas,
with no support for all constructs and no defect count reported. ASN.1-lite and ILS are
proposals — the 80% figure is an estimate with no method behind it, and ILS's primitives
are an explicit TODO. Consensus testing was in progress with no results. There is no
measurement anywhere in the deck: no bug counts, no verification effort in person-months,
no performance figures, no survey of how often the named library flaws occur. The claim
that fully compliant compilers are expensive and proprietary is asserted, not surveyed.
The "exploitable flaw in MS Windows library for years" and the Objective Systems "bad
memory bug" are named without CVEs or dates.

## Existing coverage
`asn1-format.md` already covers the notation-versus-encoding separation, the module header
and implicit/explicit tagging, why the parsers are hand-written (via the
Kaminsky–Patterson–Sassaman chain), BER's ambiguity and the reader-claims-DER-accepts-BER
finding, length and depth arithmetic, INTEGER as the wrong-type bug, string types and
identity, and `ANY DEFINED BY` as declared context-sensitivity. It does **not** cover: the
constraint sublanguage as a source of enforceable bounds (its "what to check" list says
"compile the module. Bound depth, total length, element count, and OID arc count" without
noting the module usually states those bounds already); extension markers and version
compatibility; the self-describing versus type-directed distinction between BER/DER and
PER/OER; or the essential/accidental framing. `parser-combinators.md` has the "'Verified'
is a scoped claim" section that the post-hoc-verification material extends, and already
cites Tullsen's later PDF work; `differentials.md` has round-trip idempotence as a test
but not as the affordable verification target. The ILS staging idea is the same shape as
Tullsen, Harris and Wyatt's pre-DOM staging already carried in `pdf-format.md` and
`trust-chains.md`.
