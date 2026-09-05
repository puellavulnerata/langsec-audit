# delaware-narcissus-2018

## What it is

Slide deck by Benjamin Delaware (Purdue), LangSec / IEEE SPW 2018. Two halves. The first
presents Narcissus, a Coq framework for deriving encoders and decoders from binary format
specifications together with machine-checked proofs that they are correct with respect to
the specification; the deck reproduces several figures and passages from the Narcissus
paper. The second is a proposal, offered as a hypothesis rather than a result: the side
conditions that accumulate while deriving a decoder are exactly the format's implicit
cross-field dependencies, and they can be used to build format-aware fuzzers for the
unverified code nobody is going to rewrite in Coq. The motivating observation is that
verified systems — CompCert, seL4, FSCQ — put deserializers in their trusted base, and a
bug there breaks the assurance case; the deck cites Fonseca et al.'s empirical study of
the correctness of formally verified distributed systems for the point.

## Claims and figures

- **Formats are relations, not functions.** Many formats have no single canonical encoding
  of a source value, so a format maps a source value to a possibly empty *set* of byte
  strings. The two named reasons are DNS packet compression and unspecified or don't-care
  fields. In Coq these are propositions in the logic, written as programs in a
  non-determinism monad, so users can add their own formats; constraints on source values
  are expressed as set intersection — `format'(s) = format(s) ∩ {(s,t) | |s| ≤ 2^17}`.
- **The two correctness conditions.** `EncoderOK(Format, e) ≡ ∀s. Format ∋ (s, e(s))` —
  the encoder is a function wholly contained in the relation. `DecoderOK(Format, d) ≡ ∀t.
  Format ∋ (d(t), t) ∧ (d(t) = ⊥ → ∀v. Format ∌ (v, t))` — the decoder returns a source
  value the format relates to those bytes, *and* returns failure only when no source value
  does.
- **Derivation is refinement.** Both are posed as user-guided searches in the proof
  assistant, decomposed along the format's structure, one rewrite at a time; users can add
  rewrite rules and package them into a tactic. The deck walks a small packet format
  through the encoder and decoder derivations step by step.
- **Dependencies are the hard part, and the interesting result.** A sub-decoder's
  correctness depends on other parts of the encoded value, so the decomposition rule has
  to carry dependency information forward. The deck's list of formats where this bites:
  DNS compressed domains are pointers; a DNS resource-record tag determines how the
  payload is parsed; in SDN the version affects which options are available; in ZIP the
  position of the start of the central directory depends on the end-of-central-directory
  record. The stated conclusion is that **verification exposes latent dependencies in
  formats** — the final synthesis step's residual obligation is a conjunction of
  everything the format implicitly required: invariants on the source data, invariants on
  the shape of the target, and dependencies between bytes of the target.
- **Format-aware fuzzing, as a hypothesis.** Violating any one of those accumulated
  dependencies yields an input outside the format, so they can be broken selectively to
  fuzz "in a smart way", and the deck also asks whether they can generate predicates for
  behavioural property testing. **Gradual fuzzing**: you do not need to formalize the full
  format — specify only some fields and leave the rest as `{n | true}` don't-care bits,
  and you exercise the dependencies among the fields you did specify, hitting low-hanging
  bits first. The deck lists "Evaluation?" as a next step; no fuzzing results are
  reported.
- **Case studies** (paper figure reproduced): Ethernet 150 LoC, with multiple format
  versions; ARP 41; IP 141, with the IP checksum and underspecified fields; UDP 115,
  checksum with pseudoheader; TCP 181, checksum with pseudoheader and underspecified
  fields; DNS 474, with compression and variant types. The DNS decoder for RFC 1035
  packets is described elsewhere in the deck as a specification of no more than 110 lines
  accepting both compressed and uncompressed packets, with data-dependent behaviour for
  response sections and variable-type resource records.
- **Component library, lines of code against lines of proof**: Sequencing 7/164,
  Termination 1/28, Conditionals 25/204, Booleans 4/24, Fixed-length Words 65/130,
  Unspecified Field 30/60, List with encoded length 40/90, String with encoded length
  31/47, Option 5/79, Ascii 10/53, Enumerated types 35/82, Variant types 43/87, Domain
  Names 86/671, **IP Checksums 15/1064**. The checksum's ratio of roughly seventy lines of
  proof per line of specification, against single digits for the local combinators, is the
  price of a constraint that spans the whole message.
- **Evaluation.** The synthesized decoders were extracted to OCaml and patched into
  MirageOS's `mirage-tcpip`, replacing its packet deserializers; the deck says this "found
  one problem in the test suite". Average page load time for `mirage-www` rose by 0.1%
  with Ethernet replaced, 3.6% with IP, and 7.1% with TCP.
- **Acknowledged limits, in the deck's own words.** Extracted code is OCaml, with verified
  C described as work in progress; the approach "assumes clean interface between
  communication and processing code"; and it is "probably unreasonable to incorporate
  synthesized decoders and decoders into every existing codebase", which is what motivates
  the fuzzing direction.
- **Related systems named.** Interface generators (ASN.1, protobuf, Avro), where the data
  format is defined by the system; format specification languages (binpac, PADS, Packet
  Types), where a new format still requires modifying the code generator; and Nail, which
  is user-extensible but offers no formal guarantees.

## Generalizes

**Encoding as a relation is the right default question for any format**: how many byte
strings encode this value, and what creates the freedom? Where the answer is more than
one, canonicalization gaps, signature-coverage mismatches and round-trip differentials all
follow. This is the general statement behind the DER-over-BER recommendation the corpus
already makes.

**The two-part decoder condition is testable without a proof assistant.** Every accepted
byte string must decode to a value the format relates to those bytes, and failure must be
returned exactly when no value does. The second half is the one implementations get wrong
and the one positive testing never exercises, and it is a usable phrasing for a report:
"this decoder returns a value for byte strings the format excludes" is a precise finding.

**Writing a format down formally enumerates its cross-field dependencies, and that
enumeration is the artifact Step 2 wants.** If a formal or DDL specification exists, its
residual side conditions are the context-sensitivity inventory. If none exists, the
attempt to write one produces the list, and the constraints that resist expression are
themselves the finding.

**The fuzzing move is a test-design recommendation independent of Coq.** A negative corpus
built by violating one enumerated cross-field constraint per input tests exactly the
checks a shotgun parser omits, and because each input violates a named constraint, each
unexpected acceptance names the missing check rather than producing an unexplained crash.

**Partial specification is useful.** Specifying only the fields under review and treating
the rest as don't-care still tests the dependencies among the specified fields. That makes
the technique available on a format nobody is going to specify completely.

**The proof-cost table makes a general point cheaply**: locally checkable, self-delimiting
constructs are inexpensive to reason about, and constraints that span the whole message —
checksums are the extreme — are not, by roughly an order of magnitude in this measurement.
That is the same ordering `context-sensitivity.md` gives informally, with a number
attached.

## Specific

The Coq machinery is Narcissus's: the non-determinism monad, the refinement preorder and
its sequencing rules, the derivation tactics, and the Fiat / Facade / Cito / Bedrock
pipeline sketched for generating performant code. The numbers are for these formats in
this system — Ethernet, ARP, IP, UDP, TCP, DNS; OCaml extraction; MirageOS; `mirage-www`
page loads. "Found one problem in the test suite" is unelaborated in the deck and cannot
be cited as a vulnerability finding.

## Audit actions

- Ask of every format in the Step 1 inventory whether one source value has more than one
  valid encoding, and name the constructs that create the freedom: compression pointers,
  don't-care and reserved fields, padding, permitted reordering, alternative integer
  widths. Those are the sites where a validator and a processor can disagree about the
  same bytes.
- Check the decoder's **rejection** half explicitly. Find an input the specification
  excludes and establish that the code returns failure rather than a value. Accepting
  outside the format is a distinct finding from mis-decoding inside it, and neither
  positive testing nor a crash-oriented fuzzer looks for it.
- Build the cross-field dependency list before reading the parser, and then find the site
  enforcing each entry. Delaware's four shapes are a good starter set: a pointer into
  earlier bytes, a tag that selects how a later field is parsed, a version that changes
  which fields exist, and a trailing record that says where an earlier structure begins.
- Recommend a negative test corpus generated by violating exactly one enumerated
  dependency per input, and require that each rejection name the constraint that failed.
  Where a formal or DDL specification exists the corpus can be generated from it; where
  none does, a partial specification of the fields under review is enough to test the
  dependencies among them.
- When a project claims verified deserialization, ask what was extracted and what is
  deployed, whether the interface between recognition and processing is actually as clean
  as the framework assumes, and what the specification left as don't-care — don't-care
  fields are unrecognized bytes by construction and belong in the report as such.
- The overhead figures are usable when performance is raised as the objection to a
  generated or verified recognizer: 0.1%, 3.6% and 7.1% of page load time for Ethernet, IP
  and TCP respectively, with the caveat that this is one application on one stack.

## Rules

**Rule 2** primarily: the decoder condition is full recognition stated as a proof
obligation, and its rejection half is the part implementations skip. **Rule 1**: writing
formats as relations makes the size of the accepted set explicit, and the proof-cost table
prices the constructs that push a format upward. **Rule 3**: an encoder and a decoder
derived from one relation cannot disagree by construction, which closes the
parser-versus-serializer differential the corpus already flags — for the pair that were
derived, and only for them.

## Limits

- A slide deck for work published elsewhere. The fuzzing contribution, which is the part
  with the most audit relevance, is a hypothesis with "Evaluation?" listed as a next step
  and no results at all.
- The verification relates the derived decoder to the Coq format relation. It says nothing
  about whether that relation matches the RFC. The deck does not claim otherwise, but it
  does not address the specification-fidelity gap either, and that gap is where a format's
  real disagreements live.
- Extracted code is OCaml; verified C is stated as in progress. The artifact is not
  deployable where the parser must be C, which is most of the code an audit meets.
- The approach assumes a clean split between communication and processing code — that is,
  it presumes the property Step 3 exists to check, so it cannot be offered as a way of
  establishing it.
- "Found one problem in the test suite" is not characterized: not called a vulnerability,
  no severity, no description.
- All case studies are internet packet formats. Nothing was applied to a document or
  archive format, though ZIP is named as an example of a dependency shape.
- The LoC/LoP figures price these formats in this framework by this team. They are
  evidence for the relative ordering — local constructs cheap, message-spanning
  constraints expensive — and not a general cost model for verified parsing.

## Existing coverage

- `parser-combinators.md` "Data-definition languages: the grammar as a separate artifact"
  and its `"Verified" is a scoped claim; find the scope` section carry most of the framing
  already — which artifact is deployed, what the equivalence between the proved and the
  deployed one rests on, and what the specification excluded. Narcissus is the variant
  that section does not have: the proved artifact *is* the deployed one, after extraction,
  so the equivalence question collapses and the specification-fidelity question does not.
- `parser-combinators.md` also covers Bogk and Schöpl's Coq PDF parser and termination as
  a type obligation, so the corpus already has a Coq parser-verification data point.
- `weird-machines.md` "Verification is not immunity" and its program-proof-aliasing
  argument is the calibration to keep alongside any Narcissus claim.
- `context-sensitivity.md` is where the cross-field dependency inventory belongs — it
  already covers non-local length-value fields, reference cycles, and the several meanings
  of "offset". `grammar-classification.md`'s red flags cover offsets and tag-selected
  parsing.
- `differentials.md` "Testing for disagreement" already has round-trip idempotence
  (`parse(serialize(parse(x))) == parse(x)`) and byte-level canonicality
  (`serialize(parse(x)) == x`); formats-as-relations is the design-level statement of why
  those tests exist and when the second one is not expected to hold.
- `trust-chains.md` covers the ZIP end-of-central-directory shape and the coverage
  measurement for bytes nobody parses, which is the same object as Narcissus's don't-care
  fields seen from the audit side.
- `grammar-inference.md` covers what a fuzzing corpus can and cannot support as a claim,
  which is the counterpart to the format-aware fuzzing proposal.
- Nothing in the tree states the encoder/decoder correctness pair, the observation that
  formalizing a format enumerates its implicit dependencies, or gradual/partial format
  specification as a test strategy.
