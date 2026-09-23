# Writing the report

Read this before writing anything up, and skim it at the start of a long audit so the
findings get framed correctly the first time. It holds the output structure and the rules
for what belongs in it.

## Structure

```
# LANGSEC audit: <target>

## Scope
What was examined, what was not, and what was assumed.

## Input language inventory
One row per recognizer, not per format; siblings repeat the Input value.
| Input | Entry point | Specification | Language class | Recognizer class | Depth |

## Recognizer boundary
Where it is, or that there isn't one. Note any streaming that the format doesn't permit.

## Session language
Where the state machine lives, or that it doesn't exist. Drop this section only when the
input is a single artifact with no history, and say that is why rather than dropping it
in silence.

## Findings

### F<n>: <title>  [structural | session | differential | weird-machine | implementation]

- **Rule violated:** minimal power / full recognition before processing / composition agreement
- **Location:**
- **Reachable input:** the byte string, or the message sequence, that gets there
- **Reachability:** observed | constructible | hypothesis
- **Consequence:** what an attacker gets, computes, or makes two parties disagree about
- **Structural fix:** what removes the class
- **Local fix:** what stops this instance

## Step coverage
One line per step: findings (linked), checked and nothing found (with what backs it), or
not run (with why).

## Checked and found sound
## Open questions
```

## Disclosing coverage

A structural claim and an absence claim look identical on the page, and this method's
output is mostly the two of them. The report therefore has to say not only what was found
but where the looking went — otherwise a subsystem nobody opened reads exactly like a
clean one.

**Every inventory row carries a depth.** Three values are enough: *probed*, meaning an
executable check was run; *read*, meaning the code was read and reasoned about; and
*listed*, meaning identified but not examined. Because the column is part of the table,
a recognizer cannot appear in the inventory, appear in no later section, and quietly read
as absence of findings rather than absence of examination — the cell would be empty and an
empty cell is visible. Keying the table by recognizer is what makes this work: a row per
format lets a probed sibling's depth stand for an unprobed one.

Two things this buys past honesty. It makes the report's own coverage reviewable, so
someone can disagree with where the depth went. And the rows below *probed* are a work
queue — each is a named next probe, which is more use to whoever receives the audit than a
silent gap.

**Every step gets an outcome, not only every finding.** Findings are organised by
category, so a step that produced nothing produces no text, and "this step found nothing"
is indistinguishable from "this step was never run." One line per step, with three
permitted outcomes: findings, linked; *checked, nothing found*, with what backs it; or
*not run*, with why.

This is a different axis from depth, and both are needed. A language can be probed
exhaustively by Steps 1 through 3 and never subjected to Step 6 — depth says *what* was
examined, the step line says *how*. Steps 6 and 7 also do not decompose by input language
at all: Step 6 asks what an attacker can compute from state accumulated across a
subsystem, and Step 7 is keyed by the implementation language rather than the wire format.
Neither would fit a column on the inventory even in principle.

*Checked, nothing found* is worth publishing rather than filler, and Step 6 is the case
that proves it. "All three ingredients are present, and the transitions compose into
nothing beyond keyed writes into a bounded array" is a real result about the system, and
it is the sentence the next auditor most wants, because it says the question was asked and
answered rather than skipped. The same goes for a section these rules let you omit:
"omitted, the input has no history" and "omitted, I did not think about it" are otherwise
the same silence.

**Checked and found sound** keeps what the inventory cannot: subsystems that are not
inventory rows. For input languages the depth column now draws the distinction the section
was invented for, so do not draw it twice. It remains an *absence* claim, so say what
backs it — see the approximation-direction section of `grammar-inference.md` for which
tools can support one and which cannot, and Step 5's note on checking a sweep before
trusting it to have come back empty.

## Bounding a claim about a filter

Rule 3 says agreement can only be tested for. Where the component is a filter and the
claim is about an invariant it maintains, that testing has a **budget**, which is more
than the rule alone gives you.

Lintilhac, Ackerman and Cybenko's framing: treat the claimed invariant as a property to be
tested, fix a tolerance ε and a confidence 1−δ, and the number of queries needed follows.
Monotonicity under addition is the invariant to demand of a gate — adding content should
not turn a rejection into an acceptance — and **its negation is precisely the evasion
primitive**, so the property is not arbitrary.

Two asymmetries to carry into the wording of any such claim:

- **Accept and reject are not symmetric.** A passing test bounds the distance from the
  property with confidence 1−δ. A failing test tells you a counterexample exists and
  nothing about how far off the system is.
- **A mutation fuzzer is a property tester with an unstated seed distribution.** Its
  seed-corpus redundancy sets a floor on any claim drawn from it — where redundancy
  exceeds the tolerance you are testing for, the campaign cannot establish the property no
  matter how long it runs.

And state where the guarantee stops. In their own work the property was tested over a
feature vector rather than over the file, so the claim ends at the feature extractor —
which is itself an unaudited parser. Any report using this framing should name the
artifact the property was actually tested over.

## Calibration

- Anchor every finding to a concrete input, and say how reachable that input is.
  **Observed**: the shape appears in captured traffic, or a specification requires it.
  **Constructible**: a concrete input demonstrably reaches the code and was run, with no
  evidence that anything emits it. **Hypothesis**: no concrete input yet — which is not a
  finding, so put it under Open questions and label it. Constructible is neither of the
  others and is not the lesser finding it looks like: the adversary is often the one
  choosing whether an input occurs, and a measured result whose input nobody has seen in
  the wild is where confirmed bugs frequently start. But a report that does not separate
  the three invites the strongest reading, because measured output reads as observed
  input. The threat model sets the weight. "No backend sends this" is a claim about
  today's backends, and somebody chooses the backend; "no real file looks like this"
  barely matters when the attacker supplies the file.
- Prefer one structural finding to five instances of it. List the instances underneath
  the structural finding, not as peers of it.
- Skip generic hygiene — naming, missing `const`, formatting. It dilutes the findings
  that matter and other reviews already cover it.
- Say when an effort cannot succeed. If the format's class puts full recognition beyond
  what any implementation can decide, hardening that parser is spending against an
  undecidable problem. Naming that is part of the job; the recommendation is then to
  weaken the format or to recognize a defined subset, and the report should say which.
  Do not overshoot in the other direction: a class is a worst case, and some
  context-sensitive formats — length-prefixed ones especially — are cheap to recognize.
- Separate what the specification permits from what this implementation accepts. Both
  directions are findings: accepting more than the spec is attack surface; accepting
  less is an interoperability bug that becomes a differential the day someone fixes it.
- Record which property a verification claim covers and over what abstraction. "Verified,"
  "memory-safe," "generated from a grammar" and "provably linear" each close one question
  and leave the others open; `weird-machines.md` has the argument and
  `peg-packrat.md` the specific case of linear time versus decidable agreement.

## Sources

- P. Lintilhac, J. Ackerman, G. Cybenko. Research Report: Testing and Evaluating
  Artificial Intelligence Applications. LangSec / IEEE SPW 2024 — property testing as a
  budget for a claimed filter invariant, monotonicity as the invariant to demand and its
  negation as the evasion primitive, the accept/reject asymmetry, and seed-corpus
  redundancy as a floor. Their classifier was constructed monotonic, so the method's
  behaviour on a failing system is untested.
- R. Branco, K. Hu, H. Kawakami, K. Sun. A Mathematical Modeling of Exploitations and
  Mitigation Techniques Using Set Theory. LangSec / IEEE SPW 2018 — the five property axes
  (address, content, operation, repetition, timing) as a refinement of a primitive
  description. Their own deck concedes the axes do not model partial control.