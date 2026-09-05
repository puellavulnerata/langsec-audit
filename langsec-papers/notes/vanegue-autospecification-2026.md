# vanegue-autospecification-2026

## What it is

Julien Vanegue (Bloomberg), joint with Shubham D. Ugare and Tarun Suresh, LangSec 2026, 21
May 2026. A 33-slide deck with no accompanying paper in this corpus. The problem it opens
with is that most software is not merely unverified but unspecified, and that verification
needs the developer's intent, so the question is whether code contracts can be inferred
with no human in the loop and at a scale of hundreds of millions of lines. Slides 3-12 are
a textbook walkthrough of verification-condition generation on a `ReLU` function, ending
with the synthesized postcondition implying `out = MAX(0,x)`. The content is two tools.
**Fun2Spec** infers pre- and postconditions for C/C++ with an LLM, uses
counter-example-guided feedback to reject invalid candidates, and is claimed as the first
LLM contract-inference tool for C++ to scale to multi-million-line projects; it is
accepted at FSE'26 and open source at `github.com/bloomberg/fun2spec`. **Spec-Agent**
extends it with separation-logic contracts, so it can say something about
memory-manipulating code, and validates candidates by contract fuzzing rather than by the
project's own tests. Both were run on Bloomberg's BDE and BlazingMQ, about 4 million lines
of C++ between them.

## Claims and figures

- **Assumptions** (slide 15): the target must be open-source C/C++, must be testable (the
  deck names `*.t.cpp`), and optionally should be well commented.
- **Contract languages** (slides 17 and 23), four of them, each a strict extension of the
  one above it:
  - propositional, `p ::= true | false | p ∧ p | p ∨ p | ¬p`
  - first-order, `fp ::= p | ∃x.fp(x) | ∀x.fp(x)`
  - propositional separation logic, `sp ::= p | sp ⋆ sp | x ↦ n`
  - first-order separation logic, `fsp ::= sp | ∃x.fsp(x) | ∀x.fsp(x)`

  Slide 24 gives the standard `swap` example, pre `x ↦ v1 ⋆ y ↦ v2` and post
  `x ↦ v2 ⋆ y ↦ v1`.
- **Fun2Spec results** (slide 19), columns test-valid / test-invalid / compilation error /
  trivial / average atoms / time. Qwen2.5-32B-Instruct at 1 retry: 69.41 / 6.09 / 24.50 /
  14.97 / 2.29 / 628.3 s; at 5 retries: 84.52 / 4.81 / 10.67 / 6.37 / 3.21 / 1247.2 s; at
  10 retries: 86.94 / 4.81 / 8.25 / 5.78 / 3.22 / 1831.9 s. Qwen2.5-Coder-7B-Instruct at 1
  retry: 57.61 / 19.48 / 22.92 / 12.93 / 1.86 / 773.42 s; at 5 retries: 72.16 / 19.48 /
  22.92 / 6.78 / 2.36 / 1585.8 s; at 10 retries: 73.45 / 19.48 / 22.92 / 6.42 / 2.41 /
  2485.3 s. The 7B model's invalid rate and compilation-error rate are identical at 1, 5
  and 10 retries.
- **Fun2Spec limitations** (slide 20), stated by the authors: contracts are "functionally
  tested, not verified", and "rarely, some bad contracts go through (found by manual
  inspection)"; and the contract language is too verbose for memory programs — which is
  what motivates separation logic in Spec-Agent.
- **Spec-Agent results** (slide 26), two repositories, columns test-valid / test-invalid /
  compile error / trivial / average atoms. On BDE: Claude Code with Sonnet 4.6 78.06 /
  4.52 / 17.42 / 10.89 / 2.24; Claude Code with Opus 4.6 81.48 / 4.71 / 13.80 / 17.34 /
  2.34; Spec-Agent with CWM 81.00 / 0.00 / 19.00 / 8.30 / 2.78; with Qwen3.5-35B-A3B 85.10
  / 0.00 / 14.90 / 10.29 / 3.21; with Qwen2.5-32B 85.85 / 0.96 / 13.18 / 5.63 / 3.86; with
  Qwen3-Coder-Next 85.87 / 0.00 / 14.13 / 5.84 / 3.35. On BlazingMQ: Sonnet 4.6 62.64 /
  2.16 / 35.19 / 14.18 / 2.13; Opus 4.6 66.69 / 2.19 / 31.12 / 11.92 / 2.46; CWM 69.77 /
  0.00 / 30.23 / 8.94 / 3.07; Qwen2.5-32B 72.41 / 0.38 / 27.20 / 6.13 / 3.97;
  Qwen3.5-35B-A3B 76.97 / 0.20 / 22.84 / 17.13 / 4.05; Qwen3-Coder-Next 77.73 / 0.00 /
  22.27 / 16.94 / 4.15.
- **Spec-Agent limitations** (slide 31): it performs contract fuzz testing, not full
  verification; it does not always synthesize the strongest contract, "but always a
  correct contract"; and it still struggles with the most complex first-order
  separation-logic contracts.

## Generalizes

- **A tested contract is an under-approximation with a test suite behind it, and must be
  reported as one.** The deck says this about its own output twice, in the authors' words:
  "functionally tested, not verified". A contract validated this way states what the tests
  or the fuzzer could not falsify. It cannot carry an absence claim, and it is not an
  invariant.
- **The triviality rate is the number that decides whether a synthesis result means
  anything**, because `true` passes every test. The deck reports it as a first-class
  column and it does not go to zero: 5.6-17.3% across the best configurations, and
  *higher* for the stronger of the two agentic-coding baselines on BDE (17.34%) than for
  several weaker configurations. Any audit shown inferred contracts, assertions or
  specifications should ask for this number before granting the artifact weight.
- **Retries buy validity up to a ceiling, then stop, and they do not repair wrongness.**
  From 1 to 10 retries the 32B model goes 69.41% to 86.94% valid while wall-clock triples
  (628 s to 1832 s), and its invalid rate barely moves (6.09% to 4.81%). The 7B model's
  invalid and compilation-error rates are *identical* across 1, 5 and 10 retries: retries
  fix coverage, not confident wrongness. This is a calibration for any proposal to put an
  LLM in a loop generating an artifact that something downstream will trust.
- **The compilation-failure rate is large and belongs in the denominator.** It runs 8-35%
  depending on repository and model. "We specified the codebase" honestly means "we have a
  compiling, non-trivial, test-surviving contract for this fraction of functions", and the
  fraction is materially below the headline validity number.
- **Separation logic is the contract language for the memory-shaped part of an input
  path.** The deck's own admission is that propositional and first-order contracts are too
  verbose for memory programs. If a project's inferred contracts over a buffer-and-length
  interface are all propositional, they are describing something other than its memory
  discipline.

## Specific

Bloomberg's BDE and BlazingMQ, the `*.t.cpp` testability requirement, and the particular
model line-up are the deck's. Both tools are C/C++ only and require an existing test
suite; Fun2Spec additionally prefers well-commented code. The `ReLU` walkthrough is
exposition, not a result.

## Audit actions

- Where a project offers inferred, generated or LLM-produced contracts, assertions or
  specifications as evidence that its input handling is understood, ask three questions
  before granting them weight: what fraction is trivial, what fraction was validated by
  testing rather than proof, and what the compilation or parse failure rate was.
- Carry "functionally tested, not verified" into the report as the wording for any
  contract in this class. It is the same calibration `reporting.md` already requires for a
  verification claim — which property, over which abstraction — applied to a weaker
  artifact.
- Where a codebase has no written specification for a format or an interface — the Step 1
  finding #1 case — contract synthesis is one more vehicle for a first draft, alongside
  the methods in `grammar-inference.md`, and it inherits that file's conclusion: an
  inferred artifact describes the implementation, so its value is comparison against a
  specification, another implementation or a previous release, never authority.
- A recognizer boundary is a contract — a postcondition of the recognizer that the
  processor assumes as a precondition. Where that contract exists only as an inferred,
  test-validated predicate, the boundary is a convention with statistics behind it, not a
  type, and `shotgun-parsers.md`'s test still applies: if the downstream checks cannot be
  deleted, the contract is not real yet.

## Rules

Rule 2, weakly and only as machinery: the contract at the recognizer boundary is what
makes "full recognition completed here" a checkable statement rather than an assertion,
and this is a way of writing such contracts down where nobody did. Nothing in the deck
bears on Rule 1 or Rule 3.

## Limits

- Slides only. The Fun2Spec paper is FSE'26 and is not in this corpus, so everything is at
  slide granularity: no benchmark description, no definition of "valid" or "trivial", no
  count of functions attempted, no per-function data.
- "Test valid" means the contract survived the project's own tests (Fun2Spec) or contract
  fuzzing (Spec-Agent). Neither is verification, and the deck says so on both limitation
  slides.
- Slide 31's "always a correct contract" is contradicted by slide 20's admission that bad
  contracts rarely get through, and by the non-zero test-invalid column in several
  Spec-Agent configurations. Do not repeat that claim.
- Both evaluations are Bloomberg C++ with an existing test suite, open source and
  well-commented by assumption. Nothing supports transfer to code without tests, to C, or
  to closed-source targets.
- No security evaluation at all: no vulnerability found, no parser audited, no
  input-handling case study, no adversarial input anywhere. The link to LANGSEC is the
  general one that unspecified software cannot be verified.
- No confidence intervals, no variance across runs, no sample sizes, and no statement of
  how the two repositories were sampled.
- The comparison between agentic coding harnesses and Spec-Agent is a comparison of whole
  pipelines, not of models; nothing isolates which part of the difference comes from the
  contract-fuzzing validation step.

## Existing coverage

- `shotgun-parsers.md` is the corpus's home for the contract idea: `input → RECOGNIZER →
  (contract) → PROCESSOR`, "the contract is what goes missing", the test that a real
  contract lets the downstream checks be deleted, and the recommendation to make the
  contract a type. It asks for the contract to be written down and says nothing about
  inferring one.
- `grammar-inference.md` is the natural home for the material that does transfer. Its
  "What each method actually produces" section enumerates corpus mining, automaton
  learning, sequence models, fuzzing and specification transcription, with no entry for
  contract or specification synthesis; its "Which direction the approximation runs" and
  "What an inferred artifact is good for" sections already state the discipline this
  deck's numbers belong under.
- `reporting.md` requires recording which property a verification claim covers over what
  abstraction, and `weird-machines.md`'s "Verification is not immunity" argues the general
  case — the latter already cites Vanegue, for the program-proof-aliasing problem.
- `cpp-idioms.md` covers the C++ recognizer-boundary type. Nothing anywhere in
  `references/` mentions separation logic, contract inference, pre/postconditions, or
  LLM-assisted tooling.
- The corpus has two other Vanegue notes, `vanegue-aegc-retrospective-2018` and
  `vanegue-heap-models-2015`; neither overlaps this material.
