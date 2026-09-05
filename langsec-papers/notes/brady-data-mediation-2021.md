# brady-data-mediation-2021

## What it is

Brady and Smith (Dartmouth) describe a planned system, not a built one: a tool chain that
would read a C program's source, build a data-flow graph, compute a vertex cut separating
data inputs from data outputs, and insert generated parser-combinator recognizers at the
cut. The novelty claimed is the *rationing*: rather than mediate every data structure,
rank the program's data structures by access frequency in a Pareto histogram and mediate
only the top τ percent, with τ ∈ [0, 100] as a dial the developer sets. Training runs over
a set of standard command-line Linux applications at several τ values would each yield a
normalized execution time and a fuzzer-derived error count; k-nearest-neighbours over
those points would then let a solver take any two of {error rate, speed degradation, τ}
and return the third for an unseen program. The paper is a work-in-progress report: the
design, the tool-chain shortlist and the intended experiment are described, and no
experiment has been run.

## Claims and figures

There are no measurements. Every figure with data in it is labelled a sample or a
hypothetical, and this must not be lost in later prose:

- Figure 1 is a "hypothetical program" whose three most-used data structures account for
  83% of accesses (Section II-A). Figure 8 in the Appendix is a "sample Pareto chart" over
  routines, where routines A–D cover 88.7% of calls and A–C cover 73.6%. Both are invented
  illustrations of the Pareto principle, not measurements of any program.
- Figures 5, 6 and 7 are captioned "Sample" and show the *expected* shape of the results:
  the authors expect a quadratic-ish curve, normalized baseline at (1,1), the steepest
  drop at the most-used structures, levelling to an asymptote above zero as τ → 100
  (Section IV).
- The planned τ grid is {0, 25, 50, 75, 100}, refinable if the correlation is poor
  (Sections III-C and IV), and the intended tolerance for a new program's predicted values
  is ±5% on either error rate or speed degradation (Section III-C).
- Their qualifying criterion for a mediated data structure (Section II-A): one that is
  global to the program, or is used by one or more subroutines and can be modified by any
  of them.
- The mediation step (Section II-B): flag data inputs as sources and outputs as sinks,
  take the graph's vertex cut, and place the transformation there. The τ==0 run also
  collects the access counts that feed the Pareto ranking.
- Two planned optimizations (Section III-A). A *cost analysis* pass prunes parsing of data
  a routine does not use: "a routine that uses only one element in a structure only needs
  that element validated with the rest of the structure ignored and invalidated." A *taint
  analysis* pass catches interactions the graph missed, intended mainly for validating the
  mediator itself.
- An explicit non-goal (Section III-A): existing shotgun parsers in the target program
  will not be removed, though the authors cite Underwood and Locasto's work as a possible
  route in a later version.
- Tool-chain shortlist (Sections III-A and IV): clang with `-fembed-bitcode` or
  whole-program-llvm for bitcode, llvm2cpg to a code property graph, Joern for graph
  queries, Kaitai Struct as the intermediate "System Descriptor Language", Hammer as the
  combinator back end for C with Nom named for Rust, Taint Rabbit and Dytan for static and
  dynamic taint, VUzzer as the data-pattern-aware fuzzer. A Python prototype of the
  plotting-and-solver front end exists; the mediator itself does not.

## Generalizes

One idea is general and survives the absence of results: **retrofitting recognizers into
an existing program is a placement problem, and placement has a cost that someone will
demand be rationed.** An audit that recommends "extract the recognizer" into a large
legacy program will be met with exactly this question, and the shape of the answer — pick
a cut in the data flow graph, mediate a prefix of a ranked list, measure what the rest
costs — is worth having in mind even though this paper does not validate it.

The critique the paper invites is more useful than its proposal, and it does generalize:
**access frequency is the wrong ranking for this purpose.** Rule 2 cares about which data
crosses the trust boundary and how far it travels before recognition completes; the Pareto
histogram ranks by how often a structure is touched, which is a performance ordering. A
structure read once, from the network, before any check, sits at the bottom of a
frequency-ranked list and at the top of a trust-boundary-ranked one. The paper's own
metric concedes this indirectly: it measures the security benefit of a τ setting as the
count of errors under fuzzing, which is a count of *crashes found*, not a statement about
what language the program now accepts.

The second general point is the tension in the cost-analysis optimization. Validating only
the fields a routine reads and leaving the rest of the structure "ignored and invalidated"
is partial recognition by construction: the object handed downstream is not a member of
the format's language, only of a projection of it, and every later consumer inherits the
obligation to remember which fields were checked. That is the raw-buffer-plus-convention
failure the skill already names, arriving as an optimization.

## Specific

The τ mechanism, the Pareto histogram, the k-NN solver and the ±5% tolerance are specific
to this unbuilt system and support nothing. The tool-chain list is a snapshot of what was
available to a C/LLVM project in 2021 and is not a recommendation the paper earns. The
target population — standard Linux command-line applications built with clang — is the
only population any eventual number would describe.

## Audit actions

- When someone proposes mediating or hardening "the most important" input paths first, ask
  what the ranking is. If it is execution frequency, profiling data, or a hot-path list,
  say plainly that this orders by performance impact and not by exposure, and ask for the
  ordering by distance from the trust boundary instead.
- Where a validating wrapper checks only the fields its immediate caller reads, report it
  as partial recognition under Rule 2 and name the downstream consumers that now inherit
  the unchecked fields. "Only the fields we use are validated" is the finding, not the
  defense.
- Where a security/performance tradeoff is offered as a dial, ask what the security axis
  measures. A count of fuzzer-induced errors is a measure of crashes avoided, not of the
  accepted language shrinking, and a recommendation phrased in the first can be met
  without moving the second at all.

## Rules

Rule 2, mostly as a caution: the paper's central mechanism is deliberate partial
recognition, and both the τ dial and the cost-analysis pruning trade against full
recognition before processing without saying so. Rule 1 is touched only insofar as
generating recognizers from a declared description is the intended end state.

## Limits

- No results of any kind. No program has been mediated, no τ has been evaluated, no time
  or error number has been collected. "We are currently selecting the initial sample
  programs and expect to have our first data points soon" (Section IV).
- Every plotted curve is an expectation drawn by the authors, and the Pareto percentages
  (83%, 88.7%, 73.6%) are properties of invented example data.
- The mediator, the SDL conversion, the parser generation and the merge step were all
  unbuilt at publication; only a Python plotting-and-solver prototype existed.
- Scoped to C programs compiled through LLVM, with Hammer as the recognizer; nothing is
  claimed about other languages, and Rust via Nom is named as a possibility only.
- Existing shotgun parsers are explicitly left in place, so the accepted language after
  mediation is the union of the new recognizer's language and whatever the untouched
  scattered checks already accepted — the paper does not address what that union is.

## Existing coverage

The skill already covers everything this paper would contribute, and covers it with
evidence. `shotgun-parsers.md` has the refactoring recipes (extract the recognizer, make
the contract a type, delete the downstream checks, generate from a grammar, front it with
a validating recognizer) with the three constraints on the front-end pattern, and it has
tainted path length from Underwood and Locasto — the same paper Brady and Smith cite — as
the quantitative handle, measured over 55 Google Play applications rather than planned.
Its taint-tool caveat (the sanitiser list is the tool's accept-set) is the calibration
this paper's taint pass would need. `grammar-classification.md:158–165` already names
Kaitai Struct, Hammer and Nom as vehicles for writing the grammar down, with
`parser-combinators.md` routed from it for auditing and recommending them.
`grammar-inference.md` covers what a fuzzing corpus is and is not evidence of. No file
currently discusses ranking recognizer placement by frequency, and on this paper's
evidence none should; the one durable thing here is the counter-argument in Generalizes,
which is a sentence for `shotgun-parsers.md`'s refactoring section if phase 3 wants it,
and needs no citation to make.

**Verdict: does not clear the bar.** A work-in-progress design with no measurements cannot
support a recommendation, and citing it would cite a plan.
