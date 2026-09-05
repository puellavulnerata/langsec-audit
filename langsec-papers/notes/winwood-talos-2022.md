# winwood-talos-2022

## What it is

Simon Winwood and Mike Dodds (Galois), a work-in-progress report on **Talos**, a tool that
synthesizes example documents from a format description written in DaeDaLus, Galois's
data-dependent data-description language (funded by DARPA SafeDocs). The target is testing
the *specification*, not the parser: generate documents from the DaeDaLus description,
feed them to existing implementations of the same format, and where they disagree, amend
the description. Three stated use cases — testing a DaeDaLus description against
implementations that already exist, testing a hand-written parser against a DaeDaLus
description of its intended behaviour, and testing the application that consumes a
parser's output. The design is two layers: a dependency analysis that cuts the format into
independent **slices**, then a per-slice search backed by an SMT solver, with an outer
traversal that makes the non-dependent choices at random and defers to the solver only
where a slice begins. Evaluated against DaeDaLus descriptions of PPM, NITF and PDF; only
PPM works end to end. Only positive examples — documents inside the format — are
generated.

## Claims and figures

- Synthesis for DaeDaLus is undecidable in general, because the language is
  Turing-complete (Section I-B). What makes the tool feasible is an empirical hypothesis
  about real formats, in three parts: "even where data-dependency is present in a format,
  the majority of the format is usually non-data-dependent"; the dependency is local
  rather than global, so "length fields, for example, can be chosen independently of other
  dependent values"; and the computations involved are simple, "such as concatenating
  bitvectors, or checking values are in (numerical) ranges." Where those hold, "synthesis
  for a data-format is in general equivalent to general program input synthesis, but in
  practice it is much easier."
- A non-dependent format is context-free and generation is then trivial — select
  productions (Section II, citing Purdom 1972 and Celentano et al. 1980). All the
  difficulty comes from data dependency.
- **Entanglement** (Section III-C): two variables are entangled if the choice of one
  affects the allowed choices for the other. Variables free in a guard are entangled; so,
  more subtly, is the discriminant of a `case` over a sum type with the variables
  constrained in its alternatives. A slice is an erasure of the format in which everything
  not entangled is replaced by holes, and the format is the disjoint union of its slices
  plus the non-dependent remainder. Their Example 3 — three bytes `x`, `y`, `z` with
  `Guard x > z` and `Guard y > 0x01` — splits into a slice over `{x,z}` and a slice over
  `{y}`.
- Slices need not be contiguous, either in the format or in the synthesized bytestream;
  two slices can correspond to interleaved code.
- **Control flow entangles too, and the analysis must be conservative about it** (Section
  III-E): "We must not make a choice in one slice which forces the program down an
  infeasible path for the other slice." Talos joins slices that overlap in control flow,
  entangling variables that would otherwise be independent, because "the choice of input
  byte can affect another byte through control flow, as well as through guards."
- Function calls are inlined where possible. Where a call stands for an unbounded
  computation it gets a slice specification of three kinds — internal, entangled with the
  arguments, and return slices entangled through the return value — computed to a fixed
  point over a lattice, which is what makes the analysis terminate on recursive
  descriptions (Section III-E).
- The synthesis split (Section III-D): "all dependent nondeterminism is resolved through
  the inner slice synthesis function, not through the outer execution loop," so constraint
  solving is localized to the dependent slices and unconstrained byte reads are just
  chosen at random.
- Results (Section IV). PPM synthesizes in "typically, under a second," but Talos "can
  fail to finish in a reasonable time due to (randomly generated) large image sizes,"
  which the authors read as an argument for tracking the dependencies that drive the
  amount of work — "in the case of a table length, for example, choosing large values will
  require a corresponding large amount of work in producing the table entries." NITF: the
  document header synthesizes; the whole format does not. Optimizations including
  user-supplied grammar inverses and partial concrete execution gave "a 5x improvement in
  synthesis time" and it still fails. PDF: they "do not expect Talos to synthesize an
  entire PDF, at least, not without some assistance," and envisage it instead as a library
  producing well-formed replacement objects inside a larger PDF.
- **The multi-level specification problem** (Section IV). PDF's DaeDaLus description has a
  layer of basic objects (strings, numbers, arrays, dictionaries) and higher-level
  concepts (pages, fonts) expressed as predicates over those objects. The symbolic
  strategy "can be thought of as eagerly selecting control paths ... but lazily selecting
  the data values," so to produce a font description it constructs some PDF object and
  then checks the object has the right form; "this check is unlikely to succeed, and so
  the synthesis strategy will backtrack and try again." The fix in progress is propagating
  allowed value shapes backwards so choices that can never succeed are not made. The
  authors note that such multi-level specifications "can lead to clearer, and thus
  preferable, specifications" while exposing this weakness — a stated trade-off, not a
  defect of PDF.
- Two prior encodings were tried and abandoned (Section II). A direct SMT encoding of the
  whole problem, including recursive definitions and inductive datatypes, "showed promise
  for smaller problems, but did not scale"; those SMT-LIB features "are experimental and
  unpredictable" in solvers such as Z3, and DaeDaLus's `Many` combinator "worked well for
  simple parsers, but failed to terminate when nested." A miniKanren encoding "proved to
  be non-scalable" because a naive encoding ignores the structure of the format.
- **Negative examples are not generated at all** (footnote 2 and Section V-C), and the
  authors explain why the problem is harder even to state: "a random sequence of bytes is
  likely to be outside the format, but is not useful as a testcase. Instead, we need to
  synthesize examples that are 'nearly' inside the format." Three untried ideas are
  offered — mutate positive examples outward, mutate the format and generate positives
  from the mutant, or reuse failures encountered during generation.
- Document quality is unaddressed (Section V-C). Specification coverage and a uniform
  distribution over documents are named as wanted and not achieved; "producing documents
  containing a mostly zero values, for example, is unlikely to be useful."
- Closing framing (Section VI): "There is no absolute success criterion, because we will
  always be able to find pathological parsers which foil the generator." And the
  comparison that matters most for an audit: against "a parser written in a more
  traditional style, with generated portions and embedded C or Haskell semantic actions,"
  where "generating input for these parsers would be infeasibly complicated, whereas for
  DaeDaLus it is merely a difficult problem that can be solved."

## Generalizes

**A grammar you can only run forwards is half an artifact, and the property that decides
it is whether the dependencies are declarative.** The corpus already recommends generating
inputs from the declared grammar and diffing accept-sets. Winwood and Dodds are the report
on what that costs and when it is available at all. A description whose constraints are
guards over named values can be run backwards; one whose constraints live in embedded
host-language actions cannot, and half the testing value is gone before anyone tries. So
when an audit recommends that the grammar be written down, it should say in what — and
"can inputs be generated from it?" is the concrete test of whether the artifact is a
specification or a parser in disguise.

**Data dependency is a graph, not a count, and control flow contributes edges.** The
corpus counts constraints (Parsley's guards and attributes) and binds (Sarracino's `>>=`)
to size a format's context-sensitivity. Winwood and Dodds' correction is that two fields
are also entangled when a branch taken on one restricts what the other may be — the
union-tag case is theirs — so a count taken from explicit constraints alone is a lower
bound. Drawing the graph rather than the count also gives the more useful answer: isolated
clusters mean fields can be reasoned about, tested and generated in groups; a globally
entangled format is one where SKILL.md Step 2's informal test ("can each element be
validated on its own?") fails everywhere at once.

**The dependency structure, not the size of the format, decides whether spec-derived
testing is tractable.** Their hypothesis — most of a real format is dependency-free, its
dependencies are local, and the arithmetic in them is ranges and bitvector concatenation —
is the condition under which generation works, and it is checkable by inspection of a
format description before anyone builds anything. Ask it before recommending accept-set
diffing.

**A count or length field multiplies work for everything that has to build or walk the
container, generators included.** Talos fails on PPM when it happens to choose a large
image size. The same field that lets an attacker make a parser allocate lets it make a
fuzzer, a validator, or a test generator do unbounded work, and the mitigation is the one
Step 7 already asks for: a bound that is a documented property of the format rather than a
runtime guard.

**A specification written as a generic value plus a later predicate has deferred the
constraint, and something downstream pays.** PDF's "an object, and then a predicate saying
which objects count as a font here" is easier to read and is exactly the shape that makes
generation build the wrong thing and backtrack. The parser-side consequence is the same
shape from the other direction: the recognizer constructs a generic object and a separate
later pass decides whether it was the right one — which is the graph-validation stage in
`trust-chains.md`, and a stage anyone can skip. Where a format is specified this way, name
the component that runs the predicate and establish what has already been done with the
object by the time it runs.

**Positive-only generation covers one direction of a two-directional test.** Conforming
documents generated from a description test that an implementation does not reject what
the specification permits. They cannot test that it rejects what the specification
forbids, and the near-miss inputs that would are precisely the ones nobody knows how to
generate. Any recommendation to conformance-test against a spec-derived corpus should say
which direction it covers; mutation of positive examples is the available stopgap, is what
these authors propose themselves, and is a heuristic rather than a coverage claim.

## Specific

- The micro-DaeDaLus syntax of Figure 1, the two-ordered-bytes and
  non-deterministic-choice examples, and the Example 3 slice diagram.
- The three kinds of slice specification for function calls and the lattice fixed point
  that makes the analysis terminate.
- The report that SMT-LIB's recursive datatypes are unreliable in current solvers, and the
  abandoned miniKanren encoding.
- Every performance figure: under a second for PPM, 5x on NITF, header-only on NITF, PDF
  not attempted at whole-document scale. These are a 2022 status report on a prototype,
  not a bound on the approach.
- The claim that DaeDaLus is what makes this feasible where a parser with embedded
  semantic actions would not be. It is an argument from the authors' experience with one
  DDL, offered without a comparison.

## Audit actions

- Before recommending "generate test inputs from the grammar," check the three conditions:
  are the dependencies declarative rather than host-language code, are they local rather
  than global, and are the computations in them arithmetic and range checks? A description
  with embedded semantic actions fails the first, and the recommendation should not be
  made for it.
- Draw the format's entanglement graph rather than counting its constraints, adding an
  edge wherever a value selects a branch that constrains a later field. Report the
  clusters. That is the answer to "which fields can be validated independently."
- For every count or length field, ask what work it multiplies: allocation and iteration,
  and also validation and any generation the project does for testing.
- Where a specification describes a value generically and constrains it later, name the
  component that evaluates the predicate and establish what runs before it.
- When recommending conformance testing against a corpus derived from a specification,
  state which direction it covers, and say plainly that generating near-miss negative
  examples is not a solved problem.

## Rules

Rule 3 principally: the entire tool exists so that a description and an implementation, or
two implementations, can be *tested* for agreement in the setting where agreement cannot
be established. The undecidability of synthesis for a Turing-complete description language
is Rule 1's cost restated on the generation side — a description language powerful enough
to describe anything is one you cannot run backwards. Rule 2 only through the multi-level
specification observation, where the constraint that decides validity is evaluated after
the value has been built.

## Limits

- Work in progress, and says so. One format (PPM) end to end, one partial (NITF header),
  one not attempted at scale (PDF). No results table, no comparison against another
  generator, no coverage measurement.
- **The intended use is never demonstrated.** No generated document is fed to another
  implementation, no discrepancy is found, and no bug in any parser is attributed to
  Talos. Everything about the testing value is prospective.
- The tractability hypothesis — real formats are loosely coupled — is stated from the
  authors' experience with the formats they encoded and is not measured. No entanglement
  statistics are given for PDF, NITF or anything else.
- The slicing analysis is conservative wherever slices share control flow, so its slices
  over-approximate entanglement; the paper does not say how much that costs on real
  formats.
- Positive examples only. Negative generation is future work with three untried ideas.
- Nothing about the distribution or quality of what is generated; uniformity and
  specification coverage are named as unaddressed.
- Nothing about parser security follows from any of it. Talos neither analyses nor hardens
  a parser; it generates inputs for one, and the strongest claim in the paper is about how
  fast it can do so for PPM.

## Existing coverage

- `differentials.md`, "Testing for disagreement," already carries the recommendation this
  paper is about: "Accept-set diffing. Generate inputs from the declared grammar and
  confirm the code accepts them; mutate them and confirm it rejects." Talos is the
  feasibility report on the first clause and the statement that the second is unsolved.
  Nothing there currently qualifies the recommendation by format.
- `parser-combinators.md`'s DDL section names DaeDaLus in the list of data-definition
  languages and works through Parsley's attributes and constraints as making the
  context-sensitivity countable; the control-flow entanglement correction and the
  generable-not-just-parseable property both belong against that passage.
- `grammar-inference.md`, "What an inferred artifact is good for," lists use "as a
  test-input generator in both directions"; this is the same use with a declared rather
  than an inferred grammar, and supplies the cost the corpus does not currently state.
- `trust-chains.md`'s "The last stage is a graph validator" and `pdf-format.md`'s DOM
  section carry the layered generic-object-plus-predicate structure; neither notes that
  the same layering is what defeats generation from the description.
- `context-sensitivity.md` covers length-driven work on the parsing side; nothing in
  `references/` observes that a length field also bounds the cost of *producing* a
  conforming input.
- Nothing in `references/` mentions Talos, program slicing, entanglement, SMT-backed input
  synthesis, or the difficulty of generating near-miss negative examples.
