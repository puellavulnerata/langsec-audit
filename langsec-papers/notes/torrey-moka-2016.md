# torrey-moka-2016

## What it is

A research report from Jacob Torrey and Jonathan Miodownik at Assured Information
Security, funded under DARPA's STAC program, following on from their Crema work
([[torrey-crema-2015]]). The question is how much of a large general-purpose codebase
could actually run in a restricted computational environment — specifically, how much of
it is provably terminating and so could be expressed in a sub-Turing language. The method
is to build the Linux 4.x kernel with clang-3.8, emit LLVM bitcode for every compilation
unit, and run custom LLVM passes over it that sort functions into three groups: provably
sub-Turing (Walther-recursive), possibly sub-Turing after human-in-the-loop refactoring to
remove edge cases that should never be hit, and genuinely requiring Turing-completeness.
The paper is explicitly incomplete — "the results are not ready at this time" — and
describes the experiment design and the metrics rather than findings. The companion deck,
whose id is `miodownik-moka-slides-2016` and which names the project Moka, carries the
only numbers either artifact reports, all labelled preliminary.

## Claims and figures

- The three groups (Section III), with group 2 explicitly probabilistic: a component "has
  the design patterns of others that are sub-Turing or could be made so, but without a
  human-in-the-loop knowledgeable of that sub-system or module, no guarantees can be
  made."
- The "low-hanging fruit" pass (Section III-A): mark sub-Turing every function that
  contains no looping construct, recursive call or co-recursive call, or that contains
  only loops within the bounds of Walther recursion so that termination is provable. The
  paper observes such loops "may already be candidates for unrolling during optimization
  or have fixed bounds".
- RT-Linux as an oracle for group 3 (Section III-B). The real-time fork's core scheduling
  loop hands execution to tasks with a fixed time budget, so examining that loop and the
  routines around it yields a set of components that genuinely demand unbounded looping.
- The bootstrapped classifier (Section III-C). As a human classifies the residue, the
  function's AST patterns plus the classification train a binary classifier for the rest,
  and newly discovered sub-Turing patterns are fed back into an LLVM pass to sweep up
  similar functions.
- Two proposed metrics (Section IV-A). **Raw percentage SLOC by group**, obtained by
  modifying the kernel build to track dependencies across all compilation steps,
  de-duplicating across every object built, and counting with `sloccount`. And **profiled
  execution percentage** — profile the kernel under typical workloads and map hot routines
  to the groups — on the ground that "if the findings from this effort show that a sizable
  majority of the code analyzed could be executed in a constrained computational
  environment, but these regions of code are seldom executed compared to the full
  Turing-complete functions, the safety benefits would be diminished."
- The authors' own criticism of their second metric (Section IV-A), which is the best
  paragraph in the paper: profiling "fails to determine whether the code that may have
  vulnerabilities or is in a more powerful computational group is reachable by
  attacker-controlled input", and they name the counterexample — a driver responding only
  to certain device messages such as USB packets, rarely scheduled, but able to compromise
  the kernel if an attacker can craft the input. They call for methods that categorize
  attacker access instead of CPU scheduling time.
- The PDF footnote (footnote 2 to Section III), which is the concrete instance of group 2:
  "normal operations of parsing should always terminate, however the specification for the
  format allows for unbounded looping. If refactored, a PDF parser would be able to
  correctly parse well-behaved inputs, and reject the edge-cases indicative of malicious
  behavior."
- Scope of the build (Section II-A, Section IV): a `tinyconfig` x86-only kernel;
  device-specific drivers out of scope, general-interface drivers such as USB 2.0 and PCI
  retained. Building with clang required patches to build settings and Makefiles and
  expansion of GNU-assembler-specific macros in some assembly files. Each pass writes
  machine-readable JSON, collated by a final pass, because the kernel's build process is
  too complex to analyse in one shot.
- **Deck, slide 20 ("Results So Far"), the only measurements anywhere in this work:**
  354,337 SLOC; ~96% ANSI C; 2,473 loops; 305 terminating loops; 2,168 undecided and
  needing evaluation; 23% of functions contain an undecided loop. That is 12.3% of loops
  proven terminating and 87.7% left unclassified in either direction.
- **Deck technique detail (slides 13–15).** A loop counts as bounded when its induction
  variable is defined and known to have an upper bound and no other internal variable
  modifies it; internal induction-variable modifications are simplified with LLVM alias
  analysis. Argument promotion has to run first before a bound read out of an array, as in
  `for (i = 0; i < buff[2]; i++)`, becomes visible to the pass at all. Recursion counts as
  sub-Turing only if LLVM can unwind it; otherwise it is analysed by hand or counted as
  Turing-complete "to be safe".
- Deck slide 21: recursion turned out not to be a factor in the kernel, and the authors
  expect application servers to have more recursive calls and less refinement, which is
  where they propose to look next. The deck's summary line, "much of the linux kernel
  already can be run sub-TC", is stronger than its own table supports.

## Generalizes

- **The measurement is portable, cheap, and answers a question the skill already asks but
  has no mechanical way to answer.** Step 2 says to classify the recognizer as well as the
  language; over any LLVM-compiled tree this yields a number: what fraction of the
  functions on the untrusted input path contain a loop whose bound is not visible as a
  compile-time property? The classification rule is simple enough to restate in any
  language — no loop, no recursion, or a loop whose induction variable has a bound not
  modified inside the body.
- **The denominator is reachability from the trust boundary, not lines of code and not CPU
  time.** The authors' USB-driver counterexample is the argument and they make it against
  their own metric. This is the calibration to apply to any "N% of our code is memory-safe
  / bounded / verified" claim: ask what fraction of the code *an attacker can reach* has
  the property. A rarely-executed driver is not a small share of the attack surface.
- **Conservative classification has a direction, and the direction has to be stated.** A
  loop the tool cannot bound is counted as Turing-complete, so the count under-reports
  safety and never over-reports it. Any tool making a totality or termination claim should
  be asked which way it errs, and a tool that errs the other way is reporting something
  else.
- **"Undecided" is a required third bucket.** A classifier over termination cannot
  honestly have two outputs. A report that offers only "safe" and "unsafe" has silently
  assigned the residue to one of them, and here the residue is 88% of the loops.
- **Where a specification permits unbounded iteration that no legitimate producer uses,
  bounding it is an accept-set change whose cost can be named.** The PDF footnote is the
  general recommendation in miniature: refactor the parser so it terminates, accept that
  this rejects some specification-legal inputs, and observe that those are the inputs you
  wanted to reject. This is the "restrict to a defined subset" recommendation with an
  argument attached, and it connects directly to the reference-cycle material already in
  `context-sensitivity.md`.

## Specific

- Walther recursion as the particular sub-Turing class, and Crema as the vehicle.
- The Linux `tinyconfig` build mechanics, the clang and Makefile patches, and the RT fork
  used as an oracle for genuinely unbounded components.
- LLVM pass mechanics: alias analysis for induction variables, argument promotion as a
  prerequisite, unwinding as the recursion test.

## Audit actions

- On the input path, enumerate every loop whose termination depends on a value read from
  the input rather than on a constant or on a bound documented in the format. Report the
  count. This is the loop-granularity form of the "resources sized by the input" idiom the
  skill already carries at allocation granularity, and it is greppable in a way that idiom
  is not.
- Hold a base rate against any project claim of boundedness: on a pared-down kernel, an
  LLVM-based analysis proved 305 of 2,473 loops terminating and left 2,168 undecided. A
  project claiming most of its code is bounded should be asked how the residue was
  counted.
- Where the format permits unbounded iteration and no real producer relies on it,
  recommend bounding it, and state in the recommendation which specification-legal inputs
  are lost.
- Refuse SLOC percentage and profile weight as exposure measures. Ask for the fraction
  reachable from the trust boundary, and if nobody has that number, that absence is itself
  worth reporting.

## Rules

Rule 1 throughout: the recognizer should be no stronger than the language, and this is an
attempt to measure how much of a real system's code is stronger than it needs to be. Rule
2 only through the PDF footnote, where bounding the parse is what makes full recognition
terminate. Nothing here bears on Rule 3.

## Limits

- **The paper reports no results at all.** It says so: "As this is a research report on an
  on-going effort, the results are not ready at this time. A camera-ready report would
  contain the latest findings." Every figure above comes from the deck and is marked
  preliminary there.
- The deck's 354,337 SLOC is a `tinyconfig` x86 build with device-specific drivers
  excluded. It is not the Linux kernel, and quoting it as such would be wrong by an order
  of magnitude.
- 305 of 2,473 loops proven terminating supports neither "much of the kernel can run
  sub-Turing" (the deck's summary claim) nor "88% of the kernel needs Turing
  completeness". 2,168 loops were not classified either way. The only sound statement is
  the conservative one: at least 12% of loops are provably bounded, and the rest is
  unmeasured.
- Neither of the two proposed metrics has any reported result. There is no SLOC-by-group
  figure, no profiled execution figure, and no output from the Section III-C classifier.
- The RT-Linux comparison is described as planned, not performed.
- Nothing in this work connects a computational-power classification to an actual
  vulnerability. The risk framing (`Risk = Threat × Vulnerability × Consequence`) is
  asserted, and the authors cite Cox's critique of that very formula in their own
  bibliography.
- 23% of functions containing an undecided loop is a count over the analysed set, not over
  the functions reachable from any input path. The paper's whole point about reachability
  applies to its own numbers.
- The paper's reference [7] for Walther recursion reads "C. Walther, 'Security
  applications of formal language theory,' Artificial Intelligence, vol. 70, no. 1, 1994",
  which is a mangled entry — that title belongs to the Dartmouth technical report, not to
  Walther's AI paper. Do not propagate the citation as printed.

## Existing coverage

`references/grammar-classification.md` has "Classify the recognizer too" — that the
predictor of exploitable bugs is the mismatch between the language's class and the code's
power — and the "bounding a field does not lower the class in any useful sense" note; it
has no mechanical way to take that measurement over a tree, which is what this supplies.
`references/context-sensitivity.md` has the Bogk and Schöpl PDF material: the three
cheapest reference cycles found by failing to prove termination, and the 500-line cost of
proving the visited-set fix correct — which is the same recommendation as this paper's
footnote 2, arrived at from the other direction. `references/parser-combinators.md` has
termination as a type obligation, and `references/weird-machines.md` has "a proof of
termination is a proof of termination and nothing else". `SKILL.md` Step 7 carries
"resources sized by the input" including recursion depth. Nothing in the tree mentions
Walther recursion, sub-Turing languages, Crema, or LLVM-pass-based classification of a
codebase's computational power; `grep -rin "walther\|sub-turing\|crema"` over
`references/` and `SKILL.md` returns nothing.
