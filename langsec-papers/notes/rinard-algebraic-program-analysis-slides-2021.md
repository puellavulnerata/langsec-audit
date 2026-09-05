# rinard-algebraic-program-analysis-slides-2021

Slide deck for the same work as [[rinard-algebraic-program-analyses-2021]]; see
`rinard-algebraic-program-analyses-2021.md` for the paper, whose Section 1.3 is where the
three-phase structure, the per-phase prohibitions, the "as if the input never existed"
requirement and the conditional-soundness calibration are recorded. The deck does add
material the paper note does not carry — a four-way comparison of parsing approaches with
their costs, the filtered-iterator pattern spelled out with its two preconditions, and a
longer parse-phase property list — so this note records that and nothing else. Phase 3
should read the two notes together and place the deck-only items alongside the paper's.

## What it is

Martin Rinard (MIT), LangSec / IEEE SPW 2021 invited talk. Funded under DARPA AMP;
collaborators Henny Sipma and Thomas Borgeaut; inspiration credited to conversations with
Sergey Bratus. The first eight slides are the langsec content — how to build an input
handler, and what an analysis could verify about one built in a specified style. The
remaining two thirds develop the trace-set lattice, which the paper covers and which
changes no audit action. No experiments, no implementation claimed, no program analysed.

## Claims and figures

Deck-only material:

- **Four ways to build an input handler, with costs.** Parser generator, parser
  combinators, filtered iterators, and hand-coded — the last named on the slide as
  *current most common practice*.
  - *Parser generator*: correct by construction, clean identification of the input
    language. Against it: a new tool in your tool chain; new code you can manipulate only
    indirectly; input-language changes may take the language outside the scope of the
    parser generator; it captures input-language semantics only partially; and you only
    get a parse tree.
  - *Parser combinators*: clear direction about how to build a parser, promotes correct
    coding styles. Against it: must use stylized coding patterns; dependence on the
    combinator library; also directed towards producing a parse tree.
  - *Filtered iterators*: very flexible coding style; actions can safely be coded close to
    the corresponding part of the input; protection against unanticipated faults; supports
    application-specific properties. Against it: dependence on an atomic execution
    mechanism, and potential dependences on discarded input units.
  - *Program analysis over a specified style* (the deck's proposal): flexible coding
    style, no explicit dependence on any external component or system, analysis deployable
    as desired, can verify application-specific properties and how input affects the
    execute phase. Against it: you need an effective program analysis system, and
    constraints on coding style.
- **The filtered iterator, defined as a pattern.** Input divided into units; iterate over
  input units; for each, parse and process it. Parsing and processing execute
  *atomically*, aborting on error or assertion violation, so that the code executes as if
  the input unit never existed.
- **A longer parse-phase property list than Section 1.3's.** Alongside "all input data is
  either written into newly allocated data structures or discarded" and the
  CFG-corresponds-to-a-deterministic-context-free-grammar item the paper has, the deck
  lists: the allocated data structures comprise a **tree**; the code never dereferences
  uninitialized or null references; allocated structures are big enough to hold the input
  data; potential error cases are checked for and handled; no writes to externally visible
  data and no invocations of effectful operations; and **no memory leaks**, glossed on the
  slide as errors being handled correctly.
- **Check phase, two items more concrete than the paper's.** Values of data structure
  fields are within bounds; required elements and correlations between fields are present.
- **Execute phase, one item more concrete.** Verify how data flows from the data
  structures holding the input to the procedures that process pieces of it, and verify
  that the appropriate checks were applied to each piece before that piece is processed.
- **The analyses needed are composite**, and are named: interprocedural control flow
  analyses, linear pointer analysis, value flow analyses, data structure consistency
  properties. This is the deck's motivation for the lattice half.

## Generalizes

The **tree** requirement on the parse phase's allocated structures is the deck's best
audit-actionable item and it is not in the paper note. It is a concrete, checkable form of
"is there a data type that can only hold valid input": a parse result that is a tree has
no aliasing between subobjects and no back-references, which is what lets the validation
phase be a traversal and lets downstream reasoning stay local. A parse result that is a
graph means validation cannot be a single walk, and every consumer re-establishes the
contract for itself. It also connects to the deck's grammar-correspondence item — a
deterministic context-free recognizer builds a tree; a result that is a graph means
something stronger was implemented.

The **filtered iterator** is a named design pattern for the streaming case, arriving with
exactly the precondition the streaming case needs — no dependence on discarded input
units, which is the same condition as no later element changing an earlier one's
interpretation — plus a second the corpus does not state: the parse and processing of one
unit must be atomic, so an aborted unit leaves nothing behind. The paper cites Shen and
Rinard's filtered iterators only as the transaction framing; the deck is where the pattern
and its two preconditions are stated, and that pair is what a report needs when it must
*recommend* a design for streaming input rather than only diagnose one.

The four-way comparison supplies honest-cost material for a generator or combinator
recommendation from an author with no stake in either, including one cost the corpus does
not state: a generator gives you a parse tree and captures the input language's semantics
only partially, so the semantics live outside the generated code either way.

## Specific

The trace lattice and its worked examples — value analysis, reaching definitions, live
variables, the early/late/mixed predicate taxonomy, the very-busy-expressions construction
composed with a termination analysis — are program-analysis pedagogy already covered by
the paper note and change no audit action. The deck's treatment of fuzzing, model checking
and concolic testing as under-approximating trace sets is covered better, with numbers, in
`grammar-inference.md`.

## Audit actions

- Ask whether the parse result is a tree. If subobjects alias one another, or hold
  back-references into the input buffer or into each other, the validation phase cannot be
  a traversal and the contract is being re-established by every consumer.
- Check that allocated structures are sized to hold the input, that no uninitialized or
  null reference is dereferenced on any path, and that the error paths leak nothing and
  leave no partially constructed result. These are parse-phase properties, so a failure is
  a Rule 2 finding rather than an ordinary memory bug.
- Where the code streams, ask whether it is a filtered iterator and test both
  preconditions: is each unit's parse-and-process atomic, and can a discarded unit affect
  a later one? A "no" to the first means an aborted unit leaves state behind; a "yes" to
  the second means the pattern does not apply to this format at all and the streaming
  finding stands.
- When recommending a parser generator, state the deck's four costs alongside the
  corpus's: a new tool in the chain, code manipulable only indirectly, an input-language
  change that can take the language outside the tool's scope, and a parse tree rather than
  semantics.

## Rules

Rule 2, as with the paper. The tree requirement touches Rule 1 by the same route the
grammar-correspondence property does: the shape of the result witnesses the class of the
recognizer that built it.

## Limits

Slides, so everything the paper note says about the absence of implementation, evaluation
and measurement applies here and more so. The parse-phase property list is what the author
proposes analyses *should* check; the deck names no analysis that checks any of it. The
filtered iterator's atomicity requirement is a runtime dependency with no mechanism
offered. "Correct by construction" is the deck's phrasing for parser generators and should
not be carried into the corpus, which already documents the counterexample — Cloudbleed, a
parser bug in a Ragel-generated parser with the memory unsafety in the emitted C
(`parser-combinators.md`).

## Existing coverage

Beyond what `rinard-algebraic-program-analyses-2021.md` records: `parser-combinators.md`
"Recommending a rewrite" and "Honest costs" already carry generator and combinator costs,
including "a format the tool's class cannot express, at which point the context-sensitive
parts get bolted on outside the generated code", which is the deck's scope-exit item;
"only get a parse tree" and "captures input-language semantics only partially" are not
there. `SKILL.md` Step 3 covers streaming as the hard case and states the no-later-element
condition, but grep for `filtered iterator` across `references/` and `SKILL.md` returns
nothing, and nothing in the tree requires or discusses a tree-shaped parse result.
