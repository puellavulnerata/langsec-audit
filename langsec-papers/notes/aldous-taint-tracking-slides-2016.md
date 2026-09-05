# aldous-taint-tracking-slides-2016

## What it is

The 115-slide deck Peter Aldous and Matthew Might (Utah) presented for
`aldous-taint-tracking-2016`, *A posteriori taint-tracking for demonstrating
non-interference in expressive low-level languages*. The paper is in the corpus and is
already cited in `grammar-inference.md`, but has no note; this note covers the deck and
marks what the paper does not have. The deck is unusually informative for a deck because
its presenter notes were exported into the PDF, so the reasoning behind each design choice
is written out. It walks through Denning-and-Denning-style taint tracking performed inside
a small-step abstract interpreter: a CESK machine extended with a taint store (CESKT) and
then a context taint set for implicit flows (CESKTB); the immediate-postdominator trick
for deciding when a tainted control context ends; a concrete counterexample showing that
version unsound; the execution point graph as the fix; the complexity argument for running
taint propagation *after* abstract interpretation rather than inside it; and a results
table.

## Claims and figures

- CESKT: `T = Addr → Taint`, running in parallel with `S = Addr → Val`. Whenever a value
  is written to the store, the aggregate taint of the source addresses is combined into
  the destination address in the taint store. Any lattice works as the taint domain
  (Denning); they use a binary one.
- CESKTB: `B = P(C)`, the context taint set, a set of code points at which branches on
  sensitive values occurred. An assignment made under a non-empty context taint set gets
  an implicit taint labelled with a pair — the code point of the branch and the code point
  of the assignment — and any observable behaviour occurring under a non-empty context
  taint is unsafe.
- The immediate postdominator ends the tainted context: the first node appearing along
  every path from the branch to the exit. Because postdominance does not consider infinite
  loops, what this proves is **termination-insensitive** non-interference; the deck states
  that adding termination analysis would give the unqualified property.
- **The counterexample (deck only, ~slides 60–66).** A recursive method: frame 0 calls
  itself with frame 1; any frame other than 0 returns early if the secret is set; then, if
  the frame is 1, print `"not "` and return; otherwise print `"true"`. Two executions
  differing only in the secret reach the same code point at different stack depths,
  holding different but *untainted* local values, and print different text. One bit leaks
  undetected, and putting it in a loop leaks arbitrarily much. The paper asserts that "a
  subtle class of information leak does exist (in languages with functions) that could
  elude an analysis that uses a control flow graph to detect implicit flows" and
  attributes the demonstration to the authors' SAS 2015 paper; the deck shows the program.
- The fix: project the abstract state graph not to a control-flow graph but to an
  **execution point graph** whose nodes are pairs of a code point and an abstract stack
  height (paper Section 2, deck slides 70–74). The deck's design rationale is the part
  worth keeping, and it is counter-intuitive: you want the projection to use *as little
  information as possible*, because less information means more node merging, more merging
  means an earlier postdominator, and an earlier postdominator means taint propagates less
  far. "We actually want to make our graph as imprecise as possible." Stack heights must
  themselves be abstracted, since even CFA2 and PDCFA cannot always compute an exact
  height, so the abstraction needs an indeterminate value — and nodes with indeterminate
  stack height are never postdominators.
- Complexity (deck slides 88–96). The state space is bounded by |C|·|E|·|S|·|K|·|T|·|B|.
  The taint store contributes |T| = |Addr|·|Taint| and in practice moves in lockstep with
  the value store, so it adds little. The context taint set contributes |B| = 2^|C|,
  exponential in program size, and that is the term that makes the analysis intractable.
  Running taint propagation over the finished abstract state graph leaves the asymptotic
  complexity unchanged, but: projection to the execution point graph is then bounded by
  CESK rather than CESKTB, the graph is already known when taint propagation runs,
  intermediate results become available, and the technique should carry to other
  augmented-state analyses such as abstract counting.
- **Deck results, marked preliminary and inconsistent with the paper.** The deck says of
  the in-state analysis "Of 12 test applications, 12 time out", and gives 5/12 for the a
  posteriori version. Its accuracy table reads: chatterbocs 23 flows, 1 TP / 1 FP / 20 TN
  / 0 FN; Filterize 300 flows, 4 / 220 / 76 / 0; ICD9 25, 0 / 0 / 25 / 0; rLurker 25, 0 /
  2 / 23 / 0; Valet 25, 1 / 5 / 19 / 0. The deck also carries an un-deleted authoring note
  on the results slide — "TODO make a table showing the results of augmented state" — and
  an explicit "please note that these results are preliminary."
- **The paper's numbers differ and should be preferred.** Its Table 1 lists six
  applications plus a 1CFA variant, and its prose says the separation of abstract
  interpretation from taint tracking allowed six applications to be analysed instead of
  four, with a 24-hour timeout. Its Table 2 gives, for Filterize, 0CFA at 4 TP / 190 TN /
  106 FP / 0 FN and 1CFA at 4 / 224 / 72 / 0, over 304 source/sink pairs — that is, no
  information flows in 190 (62.5%) of pairs under 0CFA and 224 (73.7%) under 1CFA. The
  deck's Filterize row (300 flows, 220 FP, 76 TN) matches neither.
- Zero false negatives in every row of both tables, which the paper attributes to the
  construction rather than to tuning: "As its theoretical basis suggests, there are no
  false negatives in the analysis."

## Generalizes

- **A postdominator-based analysis wants the coarsest graph its soundness proof allows.**
  This reverses the usual assumption that more context sensitivity is better. Merging
  nodes brings the postdominator earlier, which stops taint sooner, which is the whole
  point of the analysis. An auditor reading a taint tool's configuration should not assume
  that turning precision up improves the result; for this class of analysis the two knobs
  trade against each other in a direction most people guess wrong.
- **A sound implicit-flow analysis needs stack information, not just a control-flow
  graph.** Any tool that ends a tainted context at a CFG postdominator is unsound in the
  presence of recursion, and the deck supplies the program shape to demonstrate it. That
  is directly usable: it is a test case for evaluating an information-flow tool before
  relying on its output.
- **"Termination-insensitive" is a qualifier every non-interference claim needs.** A
  program that diverges depending on a secret leaks through that channel, and the proof
  does not cover it. When a report cites a non-interference or non-leakage result, the
  qualifier belongs in the sentence.
- **Zero false negatives is a property of the construction, and it is what makes the
  output an absence claim.** It has to be asked for explicitly and it is paid for in false
  positives — 220 of 300 on the paper's largest application. Any tool offered as evidence
  that something does *not* happen should be asked which of the two errors it is designed
  to eliminate.

## Specific

- The CESK/CESKT/CESKTB machinery, Van Horn and Might's abstracting-abstract-machines
  construction, CFA2 and PDCFA as the reference points for abstract stack heights.
- Android and Dalvik as the target, the APAC application set, and the particular runtimes.

## Audit actions

- When a taint-analysis result is offered as evidence, ask three questions the deck makes
  askable: does the tool track implicit flows at all; if so, does it end tainted contexts
  using a graph that carries stack information or only code points; and is the resulting
  claim termination-sensitive.
- Use the recursive-leak program shape as a test input for any information-flow tool being
  relied on for an absence claim.
- Where a whole-program analysis will not finish, ask whether the bookkeeping that blew up
  the state space can be lifted out and run over the finished graph instead — here the
  context taint set contributed a 2^|C| factor and lifting it out moved four completed
  analyses to six.
- When quoting this work, quote the paper's figures, not the deck's.

## Rules

None of the three directly. This is material about how an audit's absence claims are made
and what they cost, so it belongs with the over-approximation discussion in
`grammar-inference.md` and with `reporting.md`'s calibration rules rather than with any of
the three rules. The nearest connection is Rule 2, in the sense that establishing a
property over every execution before making a claim is the same discipline as recognizing
the whole input before acting on it.

## Limits

- The deck's own numbers are marked preliminary, contain an un-executed TODO, and disagree
  with the paper's on the number of applications analysed (5 versus 6) and on the
  Filterize accuracy row. Nothing in the deck should be cited in preference to the paper.
- Both cover Android/Dalvik applications only, and only a minority of them completed. The
  paper's Table 1 reports lines covered by abstract interpretation — 1,375 for Filterize
  and 1,254 for Valet — against total application sizes the deck gives as 2,913 and
  362,649 respectively. On the large application the analysis covered a fraction of a
  percent of the code, so "analysed" means something much narrower than it sounds.
- The absence claim is scoped to the source/sink pairs the tool enumerated, and the
  sources and sinks come from a configured list, exactly as `shotgun-parsers.md` already
  warns about taint tools generally.
- The counterexample demonstrates unsoundness of one specific formulation. It is not a
  claim that any particular deployed tool has the bug, and an auditor should test rather
  than assert.
- The complexity improvement is empirical. The deck states plainly that the asymptotic
  complexity is unchanged and only "some parts are improved — it might help runtime
  performance."

## Existing coverage

`references/grammar-inference.md` already carries this work in its "Which direction the
approximation runs" section: over-approximating sound static analysis as the shape an
absence claim must take, the 62.5%/73.7% Filterize figures, the observation that the more
precise analysis was also the faster one, and the general form of the a posteriori result
— "instrumenting the machine to answer a question about it is usually worse than answering
the question from what it produced" — with the paper listed in its Sources. What is *not*
covered anywhere: implicit information flows as a category, the requirement that a tainted
context be ended using stack information rather than a control-flow graph, the
counterexample program shape, the termination-insensitivity qualifier, and the
coarser-graph-is-better design rationale. `references/shotgun-parsers.md` has the adjacent
caveat about a taint tool's sanitiser list being its accept-set.

**Verdict: clears the bar narrowly**, on the three questions to ask of an implicit-flow
tool and the test case that goes with them. The rest of the deck is the paper, and the
paper is already well used.
