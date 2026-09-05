# ramananandro-everparse-2023

## What it is

Tahina Ramananandro's LangSec 2023 keynote, "EverParse: Secure Binary Data Parsers for
Everyone" (Microsoft Research Redmond, part of Project Everest), roughly sixty slides. The
subject is a toolchain that takes a binary message-format description and emits C
validation code together with a machine-checked proof of its properties. The pipeline has
three steps: a human distills an external source of truth — an RFC, or a proprietary
specification — into a description in **3D**, a specification language whose syntax
deliberately follows C data declarations; the description is translated automatically into
F* against the EverParse libraries; F* verifies it and the KaRaMeL compiler extracts C.
The talk covers the guarantees proved, the 3D language by worked example on a TCP header,
the Hyper-V vSwitch deployment as the case study, ASN.1* (a formalization of ASN.1 DER), a
list of what the approach does not yet cover, and a closing discussion of LLM-assisted
specification authoring. It is a talk, not a paper; the underlying results are in cited
publications.

## Claims and figures

- The stated guarantees of the generated validator: **memory safety** (no buffer overrun),
  **arithmetic safety** (no integer overflow), **functional correctness in both
  directions** ("All ill-formed packets are rejected. Every valid packet is accepted"),
  and **double-fetch freedom**.
- Double-fetch freedom is defined operationally rather than as a slogan. The validator has
  no exclusive read access to the input buffer, so a concurrent writer can change bytes
  under it; the solution is to "read each byte at most once," making validation a decision
  about "a logical snapshot of the input data."
- The theorems stated for the Hyper-V entry point, verbatim in structure: `CheckPacket`
  "returns true if and only if the bytes in `*base` contains a valid representation of the
  format specification for a Packet"; it "reads no byte of `*base` more than once"; and it
  "mutates at most the out parameters, `dataOffset` … `perPacketInfoLength` in a
  type-correct manner." Integration is a single call inserted on the attack surface,
  taking the buffer, its length and a set of out parameters for offsets and lengths.
- 3D's constructs, built up over four slides on a TCP header description: C-style structs
  and bitfields; value constraints attached to a field (`URGENT_PTR UrgentPointer
  {UrgentPointer == 0 || URG == 1}`); parameterised structs for variable-length data
  (`typedef struct _TCP_HEADER(UINT32 SegmentLength)`, with `Options [:byte-size
  (DataOffset * 4) - sizeof(this)]` and `Data [SegmentLength - (DataOffset * 4)]`);
  value-dependent unions as a `casetype` switching on a parameter
  (`OPTION_PAYLOAD(OptionKind, MaxSegSize)`); and **actions**, side effects that run on
  the successful parse of a field (`{:on-success *Dst = UrgentPointer; }`).
- The supported-construct list given in the discussion: various integer formats,
  byte-size- prefixed data and lists, element-count-prefixed lists, zero-terminated
  strings, unions with a read or a computed tag, and bit fields with dependencies.
- **The unsupported list, which is the more useful half**: recursive formats beyond lists
  (CBOR in progress, with stack consumption flagged as a concern); **offsets within data —
  "table of contents" — naming PDF and VHDX**; and text formats, where the talk points at
  the verified context-free parsing literature (CoStar, Lasser et al., PLDI 2021) rather
  than claiming coverage.
- Hyper-V vSwitch deployment. Every network packet passing through Hyper-V in Windows 10,
  Windows 11 and Azure is validated by EverParse-generated code. The formats covered are
  NVSP, RNDIS, OIDs and NDIS, some of them proprietary; TCP and others are in progress.
  **6K lines of 3D specification — 137 structs, 22 unions, 30 enum types — generating 30K
  lines of C, verified in 82 s.** In Windows and Azure since 2019; the collaboration is
  described as running three years at the time of the talk.
- The attack surface is stated concretely: guests reach the vSwitch through VMBUS, a
  guest-side optimization giving direct hardware access and bypassing the hypercall, so
  the threat is "malicious guests crafting ill-formed packets to break isolation / gain
  host access." That is why the input buffer is concurrently writable and why double-fetch
  freedom was a product requirement rather than a research nicety.
- Requirements gathered from the product team before the work began: parsing actions,
  double-fetch freedom, under 2% performance overhead, and generated C meeting the team's
  code quality guidelines. The generated C is intended to be human-readable and
  human-patchable, propagates comments from the 3D source, uses predictable descriptive
  names, and is checked into the product repository so other teams can read it.
- **Performance: the generated code "passed internal performance regression testing,
  imposing less than 2% cycles/byte overhead," and "in some cases, our code is more
  efficient by virtue of eliminating unneeded copies."** Three reasons given: validators
  operate in place; validators read data at most once, so "client code no longer needs to
  copy data before validating it"; and layered specifications with a single pass fail
  early.
- Engineering-cost claim, quoted from Omar Cardona, engineering lead of the Network
  Virtualization team: "EverParse was instrumental in our ability to implement the
  product. The scope and complexity of protocols/messages involved could not have been
  addressed manually to meet the project's timelines."
- Security team evaluation: the specification was audited and unit tests written; "vSwitch
  code fuzzers stopped finding bugs: malformed packets properly rejected by our parsers,"
  which let the fuzzing effort be refocused on functionality.
- Verification-plus-extraction for the whole Hyper-V specification took 5 minutes.
  Restructuring the generator as an interpreter over a 3D AST in F*, interpreted three
  times — once for the type, once for the parser specification, once for the validator —
  with the interpreters proven correct once and for all and the validator interpreter
  partially evaluated (the first Futamura projection), dropped it to 1 min 20 s.
- **ASN.1***: "the first formalization of ASN.1 DER." Main theorem: "all well-formed ASN.1
  declarations induce non-malleable parsers." Empirical evaluation of the extracted
  parsers on "the EFF Corpus of 11M X.509 v3 certificates and Certificate Revocation
  Lists." The effort was "a significant effort in understanding 400-page ITU spec and
  distilling it as ~2000 lines of F* (8 person-months)." It generates an OCaml reference
  implementation; low-level C for serialization exists only for the X.509 subset used in
  DICE*, with coverage extension in progress.
- The security rationale for DER, as the talk states it: DER is designed to be unambiguous
  and non-malleable — "any binary string represents a single value or none" — with
  Bleichenbacher's PKCS#1 signature forgery and a Bitcoin consensus bug avoided by BIP
  66's adoption of DER as the two motivating cases.
- Other verified applications built on EverParse: TLS handshake message formats, proven
  non-malleable (unique binary representation) for signature-based authentication (USENIX
  Security 2019); the QUIC record layer with parsing and serialization proven
  constant-time for side-channel resistance (IEEE S&P 2021); DICE measured boot, using
  right-to-left serialization for length-prefixed data (USENIX Security 2021); ASN.1* (ACM
  CPP 2023).
- On LLM-authored specifications. The direct pipeline — a bot writes the 3D, the toolchain
  proves and emits C — is labelled on the slide "ALAS, THIS IS A PIPE DREAM," because "the
  AI Bot cannot tell whether the spec is valid (do we really want to trust it?)". The
  realistic picture puts the corpus of standards, test suites and analyses on the
  **trusted** side and the generated 3D specification on the **untrusted** side; positive
  and negative test cases are generated from the same corpus and the test/result pairs
  classified by "manual expert review? other implementations?", with **faithfulness** and
  **completeness** of the generated specification named as the two open questions.
- Motivating framing: improper input validation was MITRE's #3 most dangerous software
  weakness in 2020 and #4 in 2021/22; Windows 10's "Bad Neighbor" ICMPv6 Router
  Advertisement RCE (2020) and a 2019 Linux TCP parsing fix are given as evidence that the
  problem persists in formats over thirty years old. Legacy formats are designed for
  compactness, ABI compatibility and mmap-ability, so "serialization: memcpy" and
  "parsing: `reinterpret_cast<T> . validate`."
- Quoted from Bratus et al.: "'Roll your own crypto' considered harmful; 'roll your own
  parsers' also should be." With the observation that ProtocolBuffers, FlatBuffers and
  Cap'n Proto choose the data format themselves, which is no help "for formats dictated by
  external constraints (TCP, ICMP…)."

## Generalizes

**Double-fetch freedom is a per-byte property of a validator, and it is required exactly
where the input buffer stays writable by the attacker.** The corpus's existing form of
this is parse-twice: the buffer must be immutable between passes and both passes must use
the same reader. The sharper question is not "is the buffer parsed twice?" but "how many
times is each byte read, and can the attacker write between the reads?" One pass that
reads a length field twice — once to bounds-check and once to use — is a double fetch, and
in shared memory it is a recognizer that validated a message nobody sent. Everywhere the
input lives in memory the attacker can still reach — a guest's shared ring buffer, an
`mmap`ed file, a buffer another thread owns, DMA memory — count reads per byte on the
input path. The corollary is the reason the property is worth having: a validator that
provably reads each byte once removes the caller's need to make a defensive copy, so this
is a performance argument as well as a safety one.

**A validator's contract should be a biconditional plus a frame condition, and any
codebase's validator can be held to it with no proof in sight.** Three questions, from the
three theorems: does it accept exactly the conforming inputs — both directions, since
"rejects malformed input" alone permits a validator that also rejects valid input, which
is a different finding with a different owner; how many times does it read each byte; and
what does it write. The third is the one nobody asks. Note that the stated frame condition
here bounds *which* locations may be mutated and says nothing about their contents when
validation fails, so "what do the out parameters hold on the reject path, and does any
caller read them there?" is a live question even against a verified validator.

**The performance objection to generated recognizers now has a number attached.** Under 2%
cycles/byte in the packet path of a production hypervisor, sometimes faster than the code
it replaced, from a 6K-line description that generated 30K lines of C. That, the
engineering lead's statement that the product could not have been built manually on
schedule, and the fuzzers ceasing to find bugs, are the three things to cite when a report
recommends generating a recognizer and meets "we hand-wrote it for performance." Cite the
mechanism with the number: validation in place, one read per byte, and therefore no
defensive copy by the caller.

**Verified format tooling does not yet reach offset-based formats, and the exclusion is
quotable.** Recursion beyond lists, tables of contents (PDF, VHDX named), and text are
outside what this line of work covers. So for a format whose parser is told where to look
next by the data, "generate a verified recognizer" is not an available recommendation, and
the reason is the property `trust-chains.md` is about: the stages form a chain rather than
a stack, and every later stage inherits every earlier error. An audit that wants to say
"the state of the art cannot verify a recognizer for this format" now has a source for the
claim.

**A description language's escape hatches are where Rule 2 gets tested.** A 3D action runs
on the successful parse of one field, which is before the rest of the message has been
recognized. The point transfers to any generated recognizer whose description language
admits semantic actions, hooks or callbacks: find them, and ask what they touch and what
they leave behind when a later field fails. Note also that actions were a *product
requirement* here — the team needed them — which is the honest form of the observation
that a pure recognizer is not what applications ask for.

**Non-malleability is the property a signed format needs, and it can be a property of the
description language rather than of one message.** ASN.1*'s theorem is that well-formed
declarations *induce* non-malleable parsers, so uniqueness of representation is
established once for a family of formats rather than argued per message. The audit form:
where a format is signed or hashed, ask whether its encoding rules give each value exactly
one representation, whether that is a property of the format or of one implementation's
habits, and whether signer and verifier both enforce it.

**Distilling a specification has a measurable cost, and it is the real cost of the
recommendation "write the grammar down."** 400 pages of ITU text into ~2000 lines of F*
took 8 person-months; the Hyper-V description is 6K lines of 3D covering four protocol
families. Those are the order-of-magnitude figures to put beside such a recommendation so
it reads as an estimate rather than an exhortation.

**A machine-generated specification is untrusted input.** The talk's own diagram puts the
LLM-authored 3D on the untrusted side of the boundary and keeps the standards, test suites
and analyses on the trusted side, with faithfulness and completeness as the questions to
answer against a corpus and against other implementations. Any audit that meets a grammar
someone generated rather than derived — from a model, or from inference — should treat it
the same way: it is a hypothesis about the format, and the corpus is the oracle.

## Specific

- F*, Low*, KaRaMeL, and the Futamura-projection restructuring with its 5 min → 1 min 20 s
  figure. That is a fact about this compiler's architecture.
- The 3D syntax itself and the TCP-header worked example.
- The Hyper-V architecture — VMBUS as the guest-side optimization that bypasses the
  hypercall, and the attack surface that follows.
- The project record: 6K / 137 / 22 / 30 / 30K / 82 s, in Windows and Azure since 2019.
- That the generated C is human-patchable and checked into the product repository. That is
  an integration practice the team chose, not a property of verified parsing.
- ASN.1*'s coverage split: an OCaml reference implementation for the whole formalization,
  C serialization only for the DICE X.509 subset.

## Audit actions

- Wherever the input buffer stays writable by the attacker after validation begins — guest
  shared memory, `mmap`, another thread, DMA — count reads per byte on the input path, not
  passes over the buffer. Two reads of one field is the finding, whether or not there are
  two passes.
- Ask what a validator's contract claims in both directions. "Rejects malformed input" is
  half a contract; the other half is that it accepts everything the specification permits,
  and which half is missing decides who owns the resulting bug (SKILL.md's
  validator-versus-parser distinction).
- Ask what a rejecting validator leaves in its output parameters, and whether any caller
  reads them on the failure path.
- In any generated recognizer, locate the description language's escape hatches — actions,
  semantic hooks, callbacks — and establish what they run before the whole message has
  been recognized and what state they leave when a later field fails.
- Where a format has offsets or a table of contents, do not recommend generating a
  verified recognizer for it. That class is outside what this tooling covers; the
  recommendations to make instead are in `trust-chains.md`.
- Where a format is signed or hashed, ask whether the encoding rules make each value's
  representation unique and whether both signer and verifier enforce them.
- Where a grammar or specification was produced by a model rather than derived, treat it
  as untrusted: check faithfulness and completeness against a corpus and against other
  implementations before anything is generated from it.
- When the objection to a generated recognizer is performance, cite the under-2%
  cycles/byte figure and its mechanism.

## Rules

Rule 2 predominantly. The biconditional contract is Rule 2 stated as a theorem; the single
call inserted on the attack surface is the recognizer boundary made physical; and
double-fetch freedom is the observation that "recognition completed" means nothing if the
bytes recognized are not the bytes processed. Rule 3 for the non-malleability material:
DER exists so that two components cannot disagree about which value a byte string denotes,
and the ASN.1* theorem lifts that from a property of a message to a property of the
description language. Rule 1 shows up in the unsupported list — the constructs that resist
verification, recursion and offsets and text, are the ones that raise a format's class.

## Limits

- A keynote deck. Every figure is asserted without a table or a method, and the results
  behind them live in the cited papers rather than here.
- **The guarantees are about the validator relative to the 3D description.** Whether the
  3D description faithfully renders the RFC or the proprietary specification is a human
  distillation step and is explicitly outside every proof — the talk's own "faithfulness"
  question, raised only in the LLM section but applying equally to the human authors. A
  verified validator for the wrong language is a verified validator.
- "Every valid packet is accepted" is with respect to the description as written, so a
  description that is too narrow rejects conforming traffic and nothing in the toolchain
  catches it.
- The <2% overhead is Microsoft's internal regression testing on the Hyper-V path. No
  benchmark, no absolute cost, no comparison against the hand-written code it replaced, no
  other workload.
- "Fuzzers stopped finding bugs" is a statement about one fuzzing campaign against the
  vSwitch, not a claim of absence, and says nothing about bugs downstream of the validator
  in the code that consumes its out parameters.
- **The deck states double-fetch freedom for the validator and does not say what prevents
  the guest from rewriting the buffer between validation and use.** Validation is over a
  logical snapshot; the application's later reads through the returned offsets are a
  separate matter, and the talk does not address them. Do not read the guarantee as
  covering the consumer.
- The deployment shape shown is a validator plus out parameters, with the application
  reading fields out of the same buffer afterwards. The manifesto slide lists "reading"
  among the generated code kinds but the talk shows none, so nothing here demonstrates the
  application receiving a validated *type* in the sense SKILL.md Step 3 asks for.
- ASN.1* covers DER; the C code covers only an X.509 subset; and the 11M-certificate
  evaluation is of the extracted OCaml parsers, not of deployed C.
- The LLM section is a proposal with no implementation, no results and no evaluation.
- Everything here is message formats. Nothing addresses session languages, state machines,
  or anything above a single message.

## Existing coverage

- `c-idioms.md`, "Parse-twice hazards," is the nearest existing material: the buffer must
  be immutable between passes and both passes must use the same reader, with shared
  memory, `mmap`ed files and other threads named as what breaks the first. Double-fetch
  freedom is the stronger per-byte form of that requirement, and nothing in `references/`
  currently names double fetch or TOCTOU, says "count reads per byte," or carries a
  deployed instance.
- `parser-combinators.md`, "'Verified' is a scoped claim; find the scope," is the right
  frame for this material and its three questions apply — but note that this is the
  unusual case where the *deployed* artifact is the verified one, which is the answer that
  file's first question expects not to get. Its DDL list (Parsley, DaeDaLus, Nail, PADS,
  DFDL, Kaitai) does not include 3D or EverParse, and its "Honest costs" and "Recommending
  a rewrite" sections have no performance number for generated code.
- SKILL.md's scoping section already distinguishes a validator from a parser; the
  biconditional contract is that distinction stated precisely, and the frame condition is
  a third question neither the skill nor `reporting.md` currently asks.
- `asn1-format.md` covers DER versus BER as the canonicalization move, CER as a third
  profile, INTEGER as the wrong-type bug, and X.509 string identity. It does not mention
  any formalization of DER; ASN.1*'s theorem, the 11M-certificate corpus, the OCaml
  reference implementation as a potential differential oracle, and the 8-person-month
  distillation cost are all new material for it. `grammar-classification.md` and
  `asn1-format.md` both already cite the Bleichenbacher forgery; the BIP 66 Bitcoin case
  appears nowhere in the tree.
- `trust-chains.md` is the file the unsupported-formats list bears on, and `pdf-format.md`
  is the format it names.
- `format-design.md`'s recommendation list already contains "Fix one canonical encoding
  per value and reject the others — the DER-over-BER move"; the non-malleability framing
  is the property that move is buying, stated as a theorem over a description language.
- `grammar-inference.md` treats sequence models as corpus mining and warns that the
  accept-set cannot be read off the model; it does not cover a model *authoring a
  specification*, which is a different failure mode with the trusted/untrusted split this
  talk draws.
- Grepping `references/` and SKILL.md finds no mention of EverParse, 3D, F*, Hyper-V, or
  any verified parsing toolchain in production.
