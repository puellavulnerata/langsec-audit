# rinard-algebraic-program-analyses-2021

## What it is
Rinard, Sipma and Bourgeat's work-in-progress paper proposing that every program analysis
be characterized not by its algorithm but by the set of program execution traces it
identifies. Traces are sequences of label/state pairs; an analysis A is identified with a
predicate over traces, usually defined in terms of the data structure the analysis
produces. Sets of traces ordered by reverse subset inclusion form a lattice whose least
upper bound is intersection and greatest lower bound union, which induces a lattice over
analyses: fewer traces means more precise. The paper works the standard dataflow analyses
into this form — variable value, reaching definitions, live variables, very busy
expressions, control flow graph, post-dominator, unrealizable transition, loop exit — and
then shows two "factored" analyses assembled as least upper bounds of those microanalyses.
The bulk of the paper is program-analysis theory with no security content. Its langsec
content is one page, Section 1.3, which proposes a three-phase program structure for input
handling and, for each phase, names properties an analysis could verify. The paper is
marked DO NOT DISTRIBUTE on every page and its concepts are credited to conversations with
Sergey Bratus.

## Claims and figures
Section 1.3, the whole of the material bearing on an audit:

- The structure proposed is **three** phases, not two:
  - **Input Parsing Phase** — reads the input, populates the data structures holding its
    parts, rejects syntactically incorrect input.
  - **Input Validation Phase** — reads those data structures to check that it is possible
    to fully process the input, rejects if not, and may copy relevant data into different
    data structures the processing phase reads.
  - **Input Processing Phase** — "the only phase that performs any effects that persist
    beyond the computation that the input triggers."
- The requirement across all three: if parsing or validation rejects, "the program behaves
  as if the input never existed."
- Each phase gets checkable properties, and each is stated partly as a *prohibition*:
  - Parsing: writes **only** data structures designed to hold input data. Where the format
    is specifiable by a deterministic context-free or regular grammar, an analysis may
    also verify that the structure of the code corresponds to the structure of the
    grammar.
  - Validation: reads **only** the data structures designed to hold input data, **never
    reads input**, and **writes no data at all**. Plus, that specific safety checks are
    applied to specific data structure components.
  - Processing: **never reads additional input**, and everything passed to a critical
    function was checked in the validation phase.
- Two named alternatives to the phase structure (Section 1.3): processing each input as a
  transaction whose effects commit only after the whole input is successfully processed,
  citing Shen and Rinard's filtered iterators; and structuring the program so parsing and
  validation complete before processing starts, citing the DNP3 control stack work.
- Elsewhere, one calibration worth carrying: the least upper bound of a sound analysis and
  an unsound one is a **conditionally sound** analysis — sound *given* the property the
  unsound one specifies (Section 1.2). The paper names the usual instances: many dataflow
  analyses assume no out-of-bounds accesses, no null dereferences, no API misuse, and
  those assumptions are themselves sets of traces that belong in the statement of the
  result.
- Every trace predicate in the framework is monotonic on trace extension and therefore
  specifies a **safety** property; liveness is not expressible (Section 2.2). Termination
  has to be smuggled in as a loop-exit analysis carrying a proved per-loop iteration bound
  *n*, which rejects all traces where the loop runs more than *n* times (Section 4.4).

## Generalizes
The three-phase split is the transferable item, and it refines the corpus's two-part
decomposition in a way that maps onto a real distinction in code. The corpus has
`input -> RECOGNIZER -> (contract) -> PROCESSOR`; the phase this adds between them is the
one that answers "can this input actually be processed", as distinct from "is this input
syntactically well-formed". That is the same stage `trust-chains.md` calls the graph
validator, generalized off object graphs and onto any input whose processability is not a
syntactic property: referents that must resolve, resources that must exist, quantities
that must fit, cross-field relations no grammar states.

The per-phase prohibitions are what makes the split auditable rather than a diagram. Each
is a question about code with a yes-or-no answer:

- Does anything in the parsing phase write outside the structures that hold parsed input?
  A write elsewhere is processing that ran before recognition finished.
- Does the validation phase touch the raw input? If it re-reads bytes rather than reading
  the parsed structure, the parsed structure is not authoritative and there are two
  parsers — the corpus's "same field re-read from the raw buffer" symptom, arriving here
  as a phase-boundary violation.
- Does the validation phase write anything? A validator that mutates has ordered its own
  checks against its own effects, and the effects survive a later rejection.
- Does the processing phase read more input? A read there is the streaming case, and it
  means recognition did not complete before processing began.

The "behaves as if the input never existed" requirement is a stronger statement of total
rejection than "rejection is total and loud": it quantifies over effects rather than over
the parser's internal state, and it is the property that a partially advanced cursor, a
log line, or a half-initialized structure each falsifies. The transaction framing is the
implementation of it where the phase split cannot be had — commit at the end, and a
rejection is a rollback.

The conditional-soundness point generalizes as report wording. A static analyzer's clean
result on a parser written in an unsafe language is sound *conditional on* the absence of
exactly the memory errors the audit is looking for; that assumption should appear in any
report that leans on the tool, because it is not a technicality here — it is the property
under audit.

## Specific
The lattice, the trace predicates for the eight example analyses, the equations, the
pseudo-Haskell trace checkers in Section 7, and the two factored analyses in Section 5 are
program-analysis material with no audit consequence. The framework's inability to express
liveness, and the loop-exit workaround, are properties of this formalization, not facts
about parsers. The Astrée and Lerner-et-al. comparisons in Section 9 are positioning.
Nothing in the paper is implemented, measured, or applied to a parser.

## Audit actions
- In Step 3, ask for **three** boundaries rather than one, and name each in the report:
  where syntactic recognition completes, where processability validation completes, and
  where effects begin. A codebase with the first and third but not the second has its
  cross-field and referential checks scattered through processing, which is the shotgun
  pattern one level up from bytes.
- Check each phase against its prohibition. Grep the validation code for reads of the raw
  buffer and for writes of any kind; grep the processing code for reads of the input
  stream or file handle. Each hit is a Rule 2 finding with a one-line statement.
- Ask what persists after a rejection. Log writes, cache entries, allocated objects,
  counters, partially advanced offsets, metrics, and anything sent to another component
  all falsify "as if the input never existed" — and each is a specific thing to look for
  rather than a general exhortation.
- Where the phase split is impractical, ask whether processing effects are transactional:
  staged and committed once, or applied as they are computed. "Applied as computed" plus
  "validation can still fail" is the finding.
- Where a static analysis result is cited as evidence in favour of the code, state the
  assumptions it is conditional on. For a C or C++ parser those assumptions typically
  include the absence of the class of bug being audited.

## Rules
Rule 2 only, and squarely: the three phases are Rule 2 given a shape, the prohibitions are
Rule 2 made checkable, and "as if the input never existed" is Rule 2's rejection clause
stated over effects. The observation that code structure can be checked against grammar
structure when the format is deterministic context-free or regular touches Rule 1
glancingly — it is a reason the weak class is worth having — but the paper does not
develop it. Nothing bears on Rule 3.

## Limits
This is a work-in-progress paper with no implementation, no evaluation, no case study and
no measurement of any kind. Nothing in it has been run on a program. The langsec content
is one page of prose proposing a structure and listing properties that "may" be verified
by analyses that do not exist; no analysis in the paper's own catalogue checks any of
them, and the paper does not claim otherwise. The three-phase structure is offered as
something that "may be beneficial", not as a validated practice, and no argument is given
for why the parse/validate split falls where it does rather than elsewhere.

The framework itself is restricted to safety properties over finite traces, so it cannot
express termination or any liveness property directly; the loop-exit workaround requires
an externally proved iteration bound and therefore assumes the hard part. The framework is
also positioned against abstract interpretation on two claimed advantages — that it admits
unsound analyses and that it does not require enriching the base semantics — with no
demonstration that either advantage yields a result abstract interpretation could not.

Section 1.3's proposal that a parsing phase's code structure can be checked against the
grammar's structure is conditioned on the format being specifiable by a deterministic
context-free or regular grammar, which excludes essentially every binary format with a
length field (`context-sensitivity.md`), so the condition is doing more work than it
appears to.

## Existing coverage
`shotgun-parsers.md` has the two-part decomposition `input -> RECOGNIZER -> (contract) ->
PROCESSOR`, the contract-as-type requirement, the "delete the downstream checks" test, and
symptoms including re-reading a field from the raw buffer and checks that run too late; it
has no third phase and no per-phase prohibitions. `trust-chains.md` has the separate
graph-validation stage with its four rule shapes, and reports a missing one as a Rule 2
finding at artifact level — the closest existing statement of the validation phase, but
scoped to object graphs. `SKILL.md` Step 3 already asks whether rejection is total,
whether anything happens before the boundary, and whether a validated type exists, and its
Scope section already separates validator from parser as two different things to be
auditing against. `grammar-inference.md`'s "Which direction the approximation runs" covers
the sound-overapproximation versus fuzzing-underapproximation material more usefully than
this paper does, including measured numbers from Aldous and Might; the only thing this
paper adds there is the conditional-soundness framing. Nothing in the tree currently
states the "as if the input never existed" requirement over persistent effects, or names
transactional commit as the fallback where phase separation is impractical.
