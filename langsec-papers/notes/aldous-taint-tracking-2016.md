# aldous-taint-tracking-2016

## What it is

Peter Aldous and Matthew Might (University of Utah) report the implementation and
evaluation of the non-interference analysis they had proved sound but never built in their
SAS 2015 paper. The tool is called Data; the target is Dalvik bytecode, i.e. Android
applications. The analysis is a small-step abstract interpreter over a CESK machine
(control, environment, store, continuation) in the Van Horn and Might
abstracting-abstract-machines style, extended with a taint store and a context taint set
so that implicit flows — leaks through control flow rather than through assignment — are
tracked as well as explicit ones. The paper's technical contribution is an independence
result: the taint information can be recovered *after* abstract interpretation finishes,
from the state graph plus a record of which addresses each state read and wrote, rather
than being carried inside the state space. Removing the context taint set from the state
space is what makes the analysis tractable, because that component alone contributes an
exponential factor. The evaluation runs both variants over Android applications from the
DARPA APAC programme with a 24-hour timeout. The analysis is not a bug finder: it
eliminates false negatives by construction and is offered as machinery for *proving the
absence* of information flows, at the cost of false positives.

## Claims and figures

- **The design goal is an absence claim** (Section 1). "This analysis is distinct from
  analyses that focus on identification of bugs; it is successful not when it helps
  analysts to identify and fix problems but when it helps analysts to prove the absence of
  problems… this automated analysis eliminates false negatives (and, consequently, permits
  false positives)." Section 5.1 repeats it: Data "is not designed to identify bugs or
  vulnerabilities" and its utility "is not usefully measured by comparisons against tools
  that identify bugs."
- **Implicit flows are the thing ordinary taint tracking misses** (Section 2.2, Listing
  1). `if (x) y = true; else y = false;` assigns `y` only constants and yet always gives
  `y` the value of `x`. Traditional taint tracking follows explicit flows and does not
  catch this. Tracking it requires tainting the program *context*, per Denning and
  Denning.
- **A control-flow graph is not enough** (Section 2.2). Denning and Denning's
  postdominance argument does not cover function calls or exceptional control flow. Aldous
  and Might use an **execution point graph** instead, whose nodes are pairs of a code
  point and the depth of the stack, and state that "a subtle class of information leak
  does exist (in languages with functions) that could elude an analysis that uses a
  control flow graph to detect implicit flows." The demonstrating program is in the SAS
  2015 paper and in the companion deck, not here.
- **Where the complexity is** (Section 3). The taint store `T` does not change asymptotic
  complexity — there can be no more taint values than abstract values. The context taint
  set is "a fully fledged additional component to each state," it grows monotonically,
  widening the store does not help it, and "there is no obvious way to widen the context
  taint set separately."
- **The a posteriori result** (Section 3.2.1, restated in Section 7). Any sound state
  graph, plus bookkeeping recording the addresses read and written at each state, is
  enough to reconstruct the program's information flows and to prove non-interference —
  with no additional theoretical work. The bookkeeping is kept outside the state space, so
  store widening and arbitrary allocators remain usable. Taint propagation is a
  fixed-point computation over the finished graph.
- **Timeout and completion counts** (Section 4.1, 4.2, Table 1). Twelve APAC applications
  were attempted; six timed out under every analysis. Applications timed out after 24
  hours. Separating abstract interpretation from taint tracking allowed "six applications
  instead of four" to be analysed, and made the ones that already completed faster.
- **Table 1 figures** (a posteriori runtime / states / lines covered): BattleStat 139 s /
  190 / 188; chatterbocs 399 s / 499 / 447; Filterize 80,238 s / 6,844 / 1,375; Filterize
  under 1CFA 27,917 s / 3,944 / 1,255; ICD9 918 s / 539 / 415; rLurker 636 s / 609 / 572;
  Valet 43,822 s / 2,382 / 1,254. Under in-state tracking, Filterize (both allocators) and
  Valet did not complete at all.
- **Accuracy was measured on exactly one application, and it was chosen for being the
  smallest** (Section 4.1). "Since these pairings number in the millions, it was
  impossible to verify each one by hand. Instead, we counted the pairings in Filterize,
  the application with the smallest number of sources and sinks used (16 sources and 19
  sinks for a total of 304 pairings, with four of those flows relying on library methods
  and therefore being out of bounds)."
- **Table 2, Filterize.** 0CFA: 4 true positives, 190 true negatives, 106 false positives,
  0 false negatives. 1CFA: 4 / 224 / 72 / 0. Section 4.2 converts these: 0CFA proves no
  flow for 190 (62.5%) of the 304 source/sink pairs, 1CFA for 224 (73.7%). "This
  alleviates more than half of the workload for a human analyst charged with proving the
  absence of information flows."
- **Zero false negatives is structural** (Section 4.2). "As its theoretical basis
  suggests, there are no false negatives in the analysis." Overtainting is attributed to
  0CFA merging control flow on return from a function.
- **The precise analysis was the faster one** (Section 4.2). "1CFA was more precise, so it
  covered many fewer lines of code and discovered many fewer states. As a result, it was
  significantly faster in a posteriori taint tracking (it timed out in in-state taint
  tracking with both allocators)." 27,917 s against 80,238 s on the same application.
- **The proof is analysis-agnostic** (Section 5.2). It needs only a sound state graph plus
  read/write information, so a more precise analysis such as PDCFA, or optimisations such
  as abstract garbage collection, can be substituted and the non-interference proof still
  applies. The proof relies on Dalvik's instructions allowing only four stack operations —
  no change, a single push, a single pop, and an arbitrary number of pops for a thrown
  exception — and the authors conjecture it would generalise to any language whose
  semantics use only combinations of pushes and pops, including languages with `call/cc`.
- **The generalisation is offered as a conjecture** (Section 5.3). "When designing future
  analyses based on small-step abstract interpreters, it is likely that it will be
  similarly practical to perform the analysis after abstract interpretation rather than
  extending the state space."
- **Entry points come from parsing Android's binary formats** (Section 3.1.3). With no
  `main` function, Data must read `AndroidManifest.xml` and `resources.arsc` to find
  layout files and thence UI entry points, and the authors note that Android's binary
  format "is created and read by copying C structs to and from memory." It then applies
  **entry-point saturation** (Liang et al.) to ensure all program behaviours are analysed
  in the absence of a single entry.
- **Register de-allocation** (Section 3.1.2). The analyser runs liveness analysis in
  reverse to rebuild use-def chains and allocates a distinct abstract store address per
  chain, so that values the Android SDK's register allocator had merged do not get
  conflated in the abstract store. Precision lost by the *compiler* has to be undone
  before the analysis can be precise.

## Generalizes

- **An absence claim has to rest on an over-approximating argument, and it costs false
  positives.** This is the paper's central transferable idea and the reason it belongs in
  an audit skill at all. Zero false negatives is bought, not found; the deliverable is a
  smaller pile for a human, not a clean bill.
- **Ask which of the two errors a tool is designed to eliminate.** A tool whose false
  negatives are zero by construction can support "this does not happen." A tool tuned for
  precision cannot, however good its findings are.
- **Any tool tracking only explicit flows cannot support a non-leakage claim.** Implicit
  flows through control flow are invisible to it, and Listing 1 is a four-line
  demonstration.
- **An implicit-flow analysis needs stack information, not just a control-flow graph.**
  Ending a tainted context at a CFG postdominator is unsound in the presence of functions.
- **Lift the bookkeeping out of the machine.** Instrumenting an analysis to answer a
  question about itself is usually worse than reconstructing the answer from what it
  produced. Stated by the authors for small-step abstract interpreters, and offered as a
  conjecture beyond that.
- **The cheap analysis is not reliably the fast one.** More precision shrank the state
  space faster than it added cost here, so "we used the imprecise configuration because
  the precise one will not scale" is worth checking rather than assuming.
- **Whole-tree entry-point enumeration is itself a parsing problem.** Data cannot find the
  entry points without correctly parsing a struct-copy binary format. Any audit that
  enumerates parse sites from configuration, manifests or a build system inherits the
  accuracy of whatever read those files.
- **Where no ordering is established, assume all orderings.** Entry-point saturation is
  the analysis-side admission that there is no session language; it is the same move an
  auditor makes in Step 4 when no state machine is written down.

## Specific

- CESK, CESKT, CESKTB; the abstracting-abstract-machines construction; 0CFA and 1CFA
  continuation-address allocators; PDCFA and abstract garbage collection as the named
  alternatives.
- Dalvik's four stack operations, on which the non-interference proof's induction rests.
- Android specifics: `AndroidManifest.xml`, `resources.arsc`, layout files, the SDK's
  sparing register allocation and the use-def-chain workaround.
- The APAC application set, the 24-hour timeout, and every runtime figure.
- Denning's lattice of security types; the analysis uses a binary one.

## Audit actions

What the tree could use from this paper and currently does not:

- **Three questions to put to any taint or information-flow result offered as evidence.**
  Does the tool track implicit flows at all? If so, does it end a tainted context using a
  graph carrying stack information, or only code points? Is the resulting claim
  termination-sensitive? The first two come straight from Sections 2.2 and 3; the tree has
  none of them. (`shotgun-parsers.md` asks only about the sanitiser list.)
- **The out-of-scope disclosure.** Section 4.1 excludes "leaks that depend on the inner
  workings of library methods," and four of Filterize's 304 pairings are out of bounds for
  that reason. That is the same shape as the sanitiser-list caveat already in
  `shotgun-parsers.md` and belongs beside it: a zero-false-negative claim is zero within a
  declared scope, and the scope is where the false negatives went.
- **A `reporting.md` addition for the "Checked and found sound" section.** The honest form
  of an absence claim is a fraction with a denominator — "no flow for 190 of 304
  source/sink pairs" — not "we found nothing." `grammar-inference.md` makes the
  approximation-direction argument; `reporting.md` does not carry the "give the
  denominator" instruction, and this paper is the model for it.
- **Entry-point enumeration as a parse-dependent step.** SKILL.md tells a whole-tree
  auditor to enumerate candidate parse sites before going deep. It does not say that the
  enumeration usually comes from a manifest, a build file or a routing table that
  something else parsed, and that an incomplete inventory is a finding about *that*
  parser. Section 3.1.3 is the concrete case.
- **Compiler-merged state as a precision floor.** Section 3.1.2's use-def-chain
  reconstruction is a reminder that an analysis of compiled artifacts inherits whatever
  the compiler conflated. Relevant whenever an audit's evidence comes from bytecode or a
  binary rather than source.

## Rules

None of the three directly; this is analysis methodology, not input handling. The nearest
connection is **Rule 2**, in that establishing a property over every execution before
asserting it is the same discipline as recognizing the whole input before acting on it.
The material's real home is the calibration of what an audit may claim — `reporting.md`'s
"Checked and found sound" section and `grammar-inference.md`'s approximation-direction
argument, where it already sits.

## Limits

- **Six of twelve applications never completed under any configuration**, at a 24-hour
  timeout. "Tractable" here means 6/12 rather than 4/12, not that the analysis scales.
- **Accuracy rests on one application and 304 hand-checked pairings.** Filterize was
  picked because it had the *fewest* sources and sinks of those used; elsewhere the
  pairings "number in the millions" and were not verified. The 62.5% and 73.7% figures
  therefore describe the easiest measurable case, and the paper offers no evidence that
  they hold anywhere else.
- **The precision-is-faster result is one data point** — Filterize, a posteriori tracking
  only. Under in-state tracking, 1CFA timed out with both allocators. Nothing supports it
  as a general rule.
- **"Lines of code covered" is not "the application was analysed."** Filterize's a
  posteriori run covered 1,375 lines and Valet's 1,254; the companion deck gives those
  applications' total sizes as 2,913 and 362,649 lines respectively. Coverage of a large
  application is a fraction of a percent.
- **Zero false negatives is scoped.** Flows through library internals are excluded by
  construction, and the claim is over the source/sink pairs the tool enumerated from a
  configured list.
- **Non-interference here is termination-insensitive.** The paper does not say so in these
  words — the qualifier is stated in the companion deck — but the postdominance argument
  does not consider infinite loops, so a program that diverges on a secret is outside the
  proof. Any citation of the non-interference result should carry the qualifier.
- **The paper's soundness rests on the SAS 2015 proof, not on this paper.** Section 3.2.2
  says the proof "is essentially the same"; the proof itself is elsewhere.
- **The generalisations in Sections 5.2 and 5.3 are conjectures**, marked "it may be
  possible," "it might be possible," and "it is likely."
- **Nothing here is about parsing, formats, or attacker-supplied input.** The threat model
  is a privacy leak from an installed Android application, and the "sources" are phone
  location and passwords, not untrusted input.

## Existing coverage

The paper is cited in exactly one place: **`references/grammar-inference.md`**, in the
"Which direction the approximation runs" section (lines 195–210), with a Sources entry at
lines 254–257. `mentions.md` records the one passage, at lines 198–204 of that file.
Nothing in `shotgun-parsers.md`, `filters-and-detectors.md`, `reporting.md` or `SKILL.md`
draws on it, and its `perl-idioms.md` taint-mode material is unrelated.

Claim by claim against the paper:

- L196–199, "Aldous and Might's non-interference work calibrates what the mechanical
  version costs: the analysis eliminates false negatives by construction and pays in false
  positives" — **supported**, Section 1 and Section 4.2, near-verbatim.
- L199–201, "on their largest analysed application it proved no flow existed for 62.5% of
  source/sink pairs under a context-insensitive analysis and 73.7% under a
  context-sensitive one" — the figures are **supported** exactly (190/304 and 224/304,
  Table 2 and Section 4.2), and 0CFA/1CFA is a fair rendering of
  context-insensitive/context-sensitive. But **"their largest analysed application" is not
  found in this source and inverts the paper's reason for the number's existence.**
  Section 4.1 says Filterize was chosen because it was "the application with the smallest
  number of sources and sinks used," and that hand-verification was impossible anywhere
  else. Filterize is the largest by states found, runtime and lines covered — so the
  phrase is defensible only under a reading nobody will take — while the deck puts
  Filterize at 2,913 lines against Valet's 362,649. Suggested replacement: "on the one
  application whose source/sink pairs were few enough to check by hand, it proved no flow
  existed for 62.5% of 304 pairs under a context- insensitive analysis and 73.7% under a
  context-sensitive one." That is both accurate and stronger for the point the section is
  making, because it puts the denominator in.
- L201–203, "The deliverable is a smaller pile for a human, not a clean bill" —
  **supported**, Section 4.2's "alleviates more than half of the workload for a human
  analyst" and Section 5.1.
- L204–206, "The more precise analysis was also the *faster* one, because precision shrank
  the state space faster than it added cost, so 'we used the cheap analysis because the
  precise one will not scale' is worth checking rather than assuming" — **supported** as
  to the mechanism (Section 4.2 gives fewer lines covered, fewer states, faster runtime),
  but the **scope is missing**: it is one application under one of the two tracking modes,
  and the same configuration timed out under the other. The recommendation to check rather
  than assume survives that; a reader should just not take it as a general finding.
- L206–210, "the analysis became tractable only once the extra bookkeeping was lifted out
  of the state space and run over the finished graph afterwards — the general form being
  that instrumenting the machine to answer a question about it is usually worse than
  answering the question from what it produced" — **overstated in degree**. Section 4.2's
  actual claim is that separation "improves the tractability," moving four completed
  analyses to six of twelve; half the corpus still timed out under both. And the general
  form is the authors' own conjecture in Section 5.3 ("it is likely"), restricted to
  small-step abstract interpreters; "usually worse" states it more firmly than the source.
  Suggested softening: "the analysis completed on six applications instead of four once
  the extra bookkeeping was lifted out… the authors expect that shape to hold for analyses
  of this kind generally."
- Sources entry, L254–257 — "what an over-approximating absence claim costs and delivers,
  the more precise analysis also being the faster one, and lifting bookkeeping out of the
  state space rather than instrumenting the machine" — accurate as a summary of what the
  file uses.

Two adjacent passages that are **not** this paper and should not drift into being cited to
it: `shotgun-parsers.md` L122–125 attributes tainted path length to Underwood's SPW16
paper, which is correct; and `filters-and-detectors.md` L104–107's "taint-tracking
instrumentation maps input bytes to the code that consumed them" is PolyTracker's
capability as described in `anantharaman-polydoc-2023`, not Aldous and Might's — Data is a
static analysis of Dalvik bytecode and does not map input bytes to anything.

A note for `aldous-taint-tracking-slides-2016.md` exists and covers the deck, including
the recursive-leak counterexample program, the termination-insensitivity qualifier, and
the "make the graph as imprecise as possible" design rationale — all of which are in the
deck and not in the paper. It repeats the "largest application" phrasing from
`grammar-inference.md`; the correction above applies there too.
