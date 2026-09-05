# Verified and generated recognizers

Read this whenever the code under audit was produced from a grammar rather than written by
hand, and whenever anyone in the room says a parser is verified. Read it before
recommending either. `parser-combinators.md` covers the engineering of combinator
libraries and `peg-packrat.md` the formalism underneath; this file is about what a
verification claim actually asserts, which is narrower than the word suggests and moves
between releases.

The point is not scepticism. Verified recognizers ship: every Hyper-V network packet in
Windows 10 and 11 and in Azure has been validated by generated, proof-carrying code since
2019, at under 2% of cycles per byte. "Nobody ships this" is not a defensible objection
and an auditor should stop making it. The point is that **"verified" names a perimeter**,
and your job is to find the perimeter's edge, because that is where the bugs live and
where the next release will move it.

## The four questions

Ask these of any verification claim, in order. Each has produced a real finding in the
literature this file is built on.

1. **What property was proved?** Memory safety, arithmetic safety, termination, functional
   correctness in one direction, functional correctness in both, double-fetch freedom — 
   these are separate claims and a system can have any subset.
2. **Over what artifact?** The specification, the generated code, the extracted code, or
   the binary that shipped. These differ, and the gaps between them are not proved.
3. **Under what preconditions?** Some are about the input; some are about the
   *configuration*, which is a species most readers do not expect.
4. **Which version?** The perimeter moves, and papers by the same authors about the same
   toolkit use the same word for different things.

## The perimeter moves, and nobody announces it

This is the finding that justifies the file, and the cleanest instance is a single
research group across two papers.

Ali and Smith's 2021 parser generator verified a *generic simulator* that executed the
grammar as data: the automaton was an argument, and the proof covered the machine running
it. Their 2022 successor generates readable C that calls verified primitives — which moves
the emitted control flow **outside** the proof. The verification perimeter shrank between
the two papers. Both say "verified." They do not mean the same thing.

The pattern generalizes past that toolkit and is worth recognizing on sight: **the
constructs a formalism verifies first are the ones easy to verify** — fixed-width fields,
enumerations, counted repetition — and the dependent construct, where a value read from
the input decides how the rest is read, arrives last and arrives as generated glue. In the
2022 work the `CASE` construct, the one carrying the format's context sensitivity,
compiles to a bare host-language `switch` with no verified counterpart.

So the audit action is mechanical and it is the highest-yield thing in this file:

- **Enumerate the DSL's constructs and sort them into two piles**: those with a verified
  runtime counterpart, and those that compile to host-language control flow.
- Expect the second pile to correlate with the format's context-sensitive constructs.
  Check `context-sensitivity.md` for which those are.
- **Pin every verification claim to a version**, and re-ask these questions whenever the
  code-generation strategy changes. A changelog entry about readability can be a
  verification regression.

## The toolchain below the proof

A proof about source is a claim about source. Three separate gaps sit between it and what
runs, and each has a named instance.

**Extraction is unverified.** Korkut's own words about a Rocq-to-C++ pipeline: "our
extractor is not verified." The extraction toolchain is a TCB component of every
verified-parser claim that reaches production through one, and the team's own remedy is
differential testing against a second extractor. Ask which extractor, and whether anything
checks its output.

**The compiler's machine model is not the machine.** D'Silva, Payer and Song's
correctness-security gap is the general form: an optimisation can preserve the source's
functional semantics and destroy a security property, because the model tracks the state
of the program and not the state of the underlying machine. The audit consequence is
concrete and applies far beyond verified code — **a UB-dependent bounds check found in the
source is not a check that exists in the binary**, and the question is settled against
build flags (`-fwrapv`, `-fno-strict-overflow`, a sanitiser) rather than against the
source. The same argument bounds every proof: it holds inside an observation space, and
security properties usually depend on observables the space omits.

**Verified code links against unverified code.** A safe parser inside an unsafe host still
supplies gadgets to an attacker holding a bug elsewhere; the process is only as isolated
as its weakest component (`parser-combinators.md` has the hardening checklist).

## Preconditions on the configuration, not the input

Egolf and Lasser's Coq-verified lexer carries a hypothesis named `rules_are_unambiguous`.
That is not a precondition on the input — it is a precondition on the *rule set the
integrator supplies*, and nothing in the verified artifact establishes it. A verified
component whose guarantee is conditional on how you configure it has handed the obligation
back, and an audit should find the hypothesis and ask who discharged it.

The same paper supplies a distinction worth carrying into every report: **correctness and
resource claims are separate axes.** Verbatim is provably correct *and* provably O(n²) —
the authors fit a quadratic to their own measurements at 0.99996. A proof of correctness
says nothing about whether the thing terminates in time an attacker will allow.

Two more escape clauses of the same species, worth quoting when someone treats a proof as
absolute: CakeML's guarantee of liveness "unless we run out of memory," and every
extraction-based pipeline's implicit assumption that the runtime it extracts onto behaves
as modelled.

## Two artifacts, one claim

The recurring shape in this literature is two artifacts — one proved, one deployed — with
an argument connecting them: a Haskell specification of PDF's pre-DOM staging beside a
production parser informed by it; an ACL2 parser and semantic validator beside operational
C, generated from the same metalanguage expressions so a reviewer checks single-expression
translations rather than whole functions. That is a good pattern. The audit question is
not whether to believe it but where its edges are.

- **Which artifact is deployed?** The proved one usually is not.
- **What does the equivalence rest on?** Review of the generated translations,
  differential testing on a corpus, or an intention stated in a paper. Only the first two
  are evidence, and neither is a proof.
- **What did the specification exclude?** Consistently: the primitive parsers, error
  handling and recovery, and whatever was tedious. The published PDF pre-DOM specification
  omits its own primitives and says so; one ACL2 parser skips the header check and never
  parses objects the cross-reference table does not mention. Anything excluded is
  unverified, and exclusions cluster in error paths — which is where `weird-machines.md`
  says the entrances are.
- **Syntax proofs say nothing about the object graph.** Where a format's meaning is a
  graph, the rules over it — required fields, referent types, prohibited cycles — are a
  separate validator that has to exist somewhere; `trust-chains.md` has the shapes it
  takes.

Beware one specific overclaim, because it is easy to make and this corpus contains it: a
paper generating a validator from metalanguage expressions may still have hand-written the
parser. Check which half the generation covers.

## What is out of scope is the more useful half

A verification paper's unsupported list tells you more than its theorem, because it is the
part that maps onto formats you actually audit.

EverParse's is explicit: recursive formats beyond lists; **offsets within data — "table of
contents" — naming PDF and VHDX by name**; and text formats. That makes a claim citable
that an auditor otherwise has to hedge: for an offset-bearing format, the state of the art
in generated verified recognizers does not reach it. `trust-chains.md` covers exactly
those formats, and this is why its recommendations are staged passes and coverage
measurement rather than "generate the parser."

Where a scope statement is available, put it in the report. "This format is outside what
verified parser generation currently supports, per the tool's own documentation" is a
stronger sentence than a general caution, and it survives review.

## Two properties worth demanding by name

**Double-fetch freedom.** Where the input buffer stays writable by another party while
validation runs — a shared memory region, a DMA target, a kernel reading userspace — a
validator with no exclusive read access can be validating a snapshot that no longer
exists. EverParse's answer is operational rather than a slogan: **read each byte at most
once**, which makes validation a decision about a logical snapshot. Nothing else in this
skill says "count reads per byte." Where a validator re-reads a field it already checked,
that is a finding independent of whether the arithmetic is right, and `c-idioms.md` has
the local spelling.

**The rejection half of the specification.** Delaware's decoder condition has two parts,
and only one of them is what positive testing exercises. A round trip over valid inputs
tests that the decoder accepts what the encoder produced. The other half — that the
decoder *rejects* everything outside the encoder's image — is the half attackers use, and
the half nobody writes tests for. Ask which half a test suite covers, and expect the
answer to be the first.

Verbatim's contract has the same shape from the other side: a validator that returns
`(tokens, remaining_suffix)` has said nothing about the suffix, so **check that every
caller requires it to be empty**. That is the `all_consuming` check from
`parser-combinators.md` arriving as a proof obligation.

## Generated is not agreed

"Generated from a grammar" does not close Rule 3, and this is measured rather than argued.
Levillain, Naud and Rasoamanana built the same specifications with several parser
generators and found **four-way accept-set disagreement** among the results. The
generators agreed about neither the format nor each other.

Two audit actions follow, both cheap:

- **Measure the descriptive-versus-hand-written line split** beside any generated parser,
  and audit the hand-written half first. Every DNS defect they found was there — in Nail's
  C transformation, Parsifal's OCaml, Hammer's `act_domain`. The grammar is not where the
  bugs are; the glue is.
- **Compile the generated code with warnings on and read the integer-conversion ones.**
  That is where Nail's underflow sat, reachable from `many uint32` on an empty file.

And where a generated recognizer is offered as a differential oracle (`differentials.md`),
ask where its description came from. A description written by a language model is a
plausible-looking artifact with no accept-set guarantee in either direction; see
`grammar-inference.md` for what that costs.

## What a rewrite is validated against

A verified replacement accepted because it is **test equivalent to the legacy parser** has
been pulled back toward the old accept-set, including the parts of it nobody intended.
This is the tension inside every "drop-in replacement" claim and the papers proposing them
do not always notice it.

Ask what the acceptance criterion was. If it was agreement with the incumbent, the new
parser has inherited the incumbent's over-acceptance and the differential you would have
found between them has been engineered away rather than resolved. The honest criterion is
agreement with the *specification*, with disagreements against the incumbent triaged
individually — which costs more and is the recommendation.

## Honest costs

Say these when recommending verification, or the recommendation is advocacy.

- **Writing the format specification is the work.** Roughly one person-year for Hyper-V
  network virtualization; six thousand lines of format description generating thirty
  thousand lines of C.
- **Verifying an existing implementation is slower still.** The ASN.1 stack effort was
  estimated at about six person-years, ran DER-only, and cost roughly fifteen times in
  extraction slowdown.
- **Proof obligations are not one-off.** A verified PEG scaffold cost four to six weeks
  and 150-plus obligations, with four named ways the proofs break under ordinary change.
- **The payoff is real and should be stated too.** Six properties covered 49 of 52 known
  ASN.1 CVEs. A fifteen-year-old function that had survived code review, unit tests and
  fuzzing still held three defects when proved about — one of them a bug in the
  specification rather than the code. And runtime cost is not the obstacle people assume:
  under 2% of cycles per byte in production, and a verified network stack measured at
  +0.1%, 3.6% and 7.1% page-load overhead for Ethernet, IP and TCP.

The shape of the recommendation that survives contact: verify the *specification* first,
because that is where the ASN.1 work found a defect no amount of testing would have
surfaced, and because the specification is the artifact the differential hunt in
`differentials.md` needs whether or not anyone ever proves anything about the code.

## Sources

- S. Ali, S. Smith. Work in Progress: A Verified Parser Generator for Microcontroller
  Applications. LangSec / IEEE SPW 2021, and A Secure Parser Generation Framework for IoT
  Protocols on Microcontrollers, LangSec / IEEE SPW 2022 — the two papers whose
  verification perimeter differs, and the `CASE` construct compiling to unverified control
  flow.
- T. Ramananandro. EverParse: Secure Binary Data Parsers for Everyone. LangSec / IEEE SPW
  2023 (keynote) — the four stated guarantees, double-fetch freedom as
  read-each-byte-once, the unsupported list naming PDF and VHDX, and the under-2%
  cycles-per-byte production figure.
- T. Ramananandro. From Legacy to Verified Parsers with AI. LangSec / IEEE SPW 2025
  (invited) — the person-year cost of writing a format specification, the Hyper-V
  deployment since 2019, and test-equivalence-to-the-legacy-parser as an acceptance
  criterion.
- J. Korkut. From Proof to Practice: Extracting Verified Programs to Modern C++. LangSec /
  IEEE SPW 2026 (keynote) — "our extractor is not verified", and differential testing
  against a second extractor as the remedy.
- D. Egolf, S. Lasser. Verbatim: A Verified Lexer Generator. LangSec / IEEE SPW 2021 —
  `rules_are_unambiguous` as a precondition on the configuration, the separation of
  correctness from resource claims, and the tokens-plus-suffix contract.
- N. Pona, V. Zaliva. Research Report: Formally-Verified ASN.1 Protocol C-language Stack.
  LangSec / IEEE SPW 2020 — the six properties covering 49 of 52 ASN.1 CVEs, the
  fifteen-year-old function with three defects including a specification bug, and the cost
  and scope of the effort.
- V. D'Silva, M. Payer, D. Song. The Correctness-Security Gap in Compiler Optimization.
  IEEE CS SPW 2015 — a proof holding only inside its observation space, and why a
  UB-dependent check in the source is not a check in the binary.
- O. Levillain, S. Naud, A. T. Rasoamanana. Work-in-Progress: Towards a Platform to
  Compare Binary Parser Generators. LangSec / IEEE SPW 2021 — measured four-way accept-set
  disagreement, and every DNS defect sitting in the hand-written half.
- B. Delaware. From Verified Parsers and Serializers to Format-Aware Fuzzers. LangSec /
  IEEE SPW 2018 (slides) — the two-part decoder condition whose rejection half positive
  testing never exercises, and the MirageOS page-load overheads.
- Z. Lucas, N. Shankar. Top Down PEG Scaffold. LangSec / IEEE SPW 2024 (slides) — four to
  six weeks and 150-plus proof obligations, with four named ways proofs break under
  change.