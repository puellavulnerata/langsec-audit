# gennissen-weird-machines-2020

## What it is

Jordy Gennissen (Royal Holloway, visiting King's College London), LangSec 2020
work-in-progress talk, 13 slides, titled "Weird Machines aren't that weird: We are". It
proposes a definition of a weird machine as an *abstraction discrepancy* rather than as an
emergent computational device, locates the discrepancy in the translation steps between
levels of abstraction, and gives two exhaustive causes for it. There is no implementation,
no evaluation, and no case study beyond a two-slide integer-overflow illustration. It is
offered as a correction to existing definitions, which the deck says either miss corner
cases or are difficult to reason about, citing Dullien (TETS 2017, whose LangSec talk is
noted at [[dullien-unexploitability-2018]]) and Vanegue (LangSec 2014).

## Claims and figures

- The definition: a weird machine is the machine that appears when either the execution of
  the target program is inconsistent with the defined behaviour, or the source program has
  undefined behaviour.
- The two causes are named separately and treated as exhaustive: **incorrectness** —
  unsound or inconsistent behaviour, a compiler bug being the example — and
  **undefinedness**, where anything may happen in practice, a buffer overflow being the
  example.
- Weird machines occur *in translation*, and the chain of translations is longer than
  compilation: Haskell to Python to C to assembly to objects to executable to process,
  "all our own construction". A later slide widens it to include hardware flaws and side
  channels on one end and logic and semantic issues plus compiler optimizations on the
  other, across a line labelled source language, compiled language, execution, hardware.
- The worked illustration is an integer overflow shown twice: as incorrectness, where the
  source computes 18446744073709552000 and the target computes 2^64 → 0; and as
  undefinedness, where the source computes 0 and the target's 2^64 is undefined.
- Three questions offered for flaw identification once a weird machine is found: what
  caused it; does it persist, or does it terminate or self-heal; and can it be programmed.
- The summary claim: a weird machine and its vulnerability are an abstraction discrepancy,
  observable through small program transformations.

## Generalizes

Two things, both small.

The self-healing question is the useful one. `weird-machines.md`'s calibration section
already distinguishes a machine from a switch statement; this adds a distinction between a
machine and a transient. A weird state the program leaves on its own — a cursor that
resynchronizes correctly on the next element, a flag cleared by the next successful
operation, an inconsistency a later re-read repairs — supports one step and not a
sequence, and a report that calls it a machine will not survive scrutiny. The question to
ask of a discovered weird state is therefore whether the next input element inherits it.

The two causes give a crude but usable dichotomy for saying where a fix belongs.
Incorrectness means some translation is unsound and the fix is in the translator; the
report's audience is whoever owns the compiler, the code generator, the serializer, or the
protocol bridge. Undefinedness means the source program asked a question with no answer
and the fix is in the source. Confusing the two produces recommendations aimed at the
wrong owner.

## Specific

The formulation is stated for compilation and program semantics. Nothing in the deck
concerns input handling, formats, or grammars, and the deck does not attempt to apply the
definition to a parser.

## Audit actions

- When a weird state is found in Step 6, ask whether it persists across the next input
  element or is repaired by it. A state that does not persist is not memory in the sense
  the three ingredients require, and the finding is a bug rather than a machine.
- When reporting one, say whether it came from a translation that is unsound or from
  source-level behaviour that has no defined answer, because that decides who can fix it.

Neither of these is enough on its own to justify citing this deck; both are refinements to
wording the tree already has.

## Rules

Rule 2, indirectly — the discrepancies described are exactly the places where a component
acts on a value it did not establish. The deck does not frame anything in terms of
recognition.

## Limits

- Work in progress, presented as such. No evaluation, no case study, no tool, no results.
  The claimed observability "through small program transformations" is asserted and not
  demonstrated.
- The definition is not shown to be better than the ones it corrects: no corner case that
  Dullien's or Vanegue's formulations miss is exhibited, and no reasoning task is shown to
  become easier under this one.
- The two causes are presented as exhaustive without argument. Nothing is said about
  implementation-defined or unspecified behaviour, which is neither undefined behaviour
  nor incorrectness.
- The three flaw-identification questions are posed and not answered; no method is given
  for deciding whether a weird machine persists or self-heals.
- The integer-overflow example is a single arithmetic case and carries no security
  consequence.

## Existing coverage

`weird-machines.md` covers this ground and covers it better. It has Dullien's account of
the weird state space exploding in the presence of bugs and of the transitions between
those states; the searchable signature — a programmer believing a constraint on
input-derived data holds when it does not, and coding to that belief; the three
ingredients with memory named explicitly; Vanegue's program proof aliasing and the
verification gaps; and a calibration section that already refuses the over-reach this deck
would otherwise invite. What the file does not currently ask is whether a weird state
persists or self-heals, which is the one question this deck contributes.
