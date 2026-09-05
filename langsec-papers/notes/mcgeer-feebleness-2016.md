# mcgeer-feebleness-2016

## What it is

Rick McGeer (US Ignite), "Security Through Feebleness: An Unorthodox Manifesto," a
LangSec/SPW 2016 slide deck of about eighteen slides. The argument: most vulnerability
classes are consequences of bugs, bugs cannot be found deterministically in a
Turing-complete program because halting is undecidable, and the way out is to build
systems from computational models chosen for what can be verified about them rather than
for expressive convenience. The deck presents a verification-cost ladder, a cautionary
tale about Verilog and VHDL, software-defined networking as the success case, an
extension of that argument to software-defined infrastructure, and a closing speculation
about wrapping an unverifiable program in verifiable models. It is the talk accompanying
the paper `mcgeer-verifiable-sdi-specs.pdf` ([[mcgeer-sdi-specs-2016]]); the SDN and SDI
material overlaps, while the Verilog/VHDL history and the runtime-correspondence
speculation appear only in the deck (checked against the paper's text).

## Claims and figures

- The verification hierarchy, on the slide "The Turing Hierarchy And the Verification
  Hierarchy": logic-free, meaning an isomorphism check, verifies in polynomial time;
  state-free is NP-complete; finite-state runs from NP-complete to PSPACE-complete
  "depending on exact variant of temporal logic being used"; Turing-complete is
  undecidable. McGeer's gloss on the weaker rows: "powerful enough for many applications
  but largely unused in programming."
- Turing-complete languages are easy to build and powerful, and in exchange are "often
  more powerful than required" and "impossible to verify" (slide "Turing-Complete
  Languages").
- The Verilog/VHDL tale. Hardware is finite-state — datapath combinational and therefore
  state-free, control a collection of finite state machines — and by the early 1990s
  BDD- and SAT-based verification existed as products from every major EDA vendor. Both
  languages predate that, grew up as simulator programming languages, and mixed simulator
  control with hardware description. The consequences McGeer lists: it was hard to tell
  what the hardware was, designs could not be formally verified, and they could not even
  be synthesized. The industry's repair was synthesis semantics and *synthesizable
  subsets* of the languages. His proposed analogue is a "computational" semantics for
  C/Java/Python and compilable subsets of them.
- SDN as the positive case. A traditional switch does control and data together, runs
  autonomously, and is a Turing machine, so verification is undecidable. Removing the
  control plane leaves state-free forwarding tables, isomorphic to a state-free logic
  network and checkable with a SAT engine, putting verification in NP. The stated
  methodology is "Don't verify the controller — verify its output before updating the
  network," improved by a *safe update*: an update schedule that preserves the invariant
  across the change. He adds that network specifications are themselves often state-free.
- The SDI extension asks the same of orchestration engines (Ansible, Heat), which he
  characterizes as finite-state or restricted-state, with the key task being to extract a
  formal model from them or extend SDN specification languages to emit infrastructure
  specifications.
- The closing proposal, which the slide itself labels "Wild Speculation": bracket an
  unverifiable program with a finite-state input generator and a finite-state output
  specification and check the correspondence at runtime. He notes assert statements
  already do this informally, but "mixed with execution code," which "complicates
  execution and makes model hard to extract," and is "not coupled to FV." He calls it a
  significant research opportunity, not a result.

## Generalizes

The Verilog/VHDL history is the transferable item. The skill repeatedly recommends
weakening a format or recognizing a defined subset of it, and this is an industrial-scale
precedent for that recommendation succeeding: a language that could not be checked
acquired a named subset that could be, and the subset became the thing tools implemented
and designers targeted. It also shows the shape of the cost — the subset arrived after
the ecosystem had grown around the full language, and it had to be given a name before
anyone would build for it.

Second, the SDN structure generalizes past networking: where a component too powerful to
verify produces an artifact that something else then acts on, do not try to verify the
producer, verify the artifact before it is committed. That applies to a configuration
generator feeding a daemon, a policy compiler feeding an enforcement point, a template
engine feeding a ruleset. The safe-update corollary generalizes too: if the artifact is
installed incrementally, the intermediate configurations are also states the system runs
in, and they are not the state that was verified.

Third, the diagnosis behind the Verilog story — a description language that accreted
around an executor ends up mixing description with control, and thereby loses
checkability — applies to any format whose specification is "whatever this implementation
does."

## Specific

The ladder's entries are about verifying *designs and programs*, not about recognizing
input languages, and they are a different axis from the Chomsky ladder in
`grammar-classification.md`. Do not merge the two tables: a format's class and a
program's verification cost answer different questions, and the deck gives no citation
for its entries.

The SDN claims proper — OpenFlow rulesets being state-free, forwarding-table verification
landing in NP — are network-specific and are argued at length in the paper rather than
here. The SDI and orchestration material is a research programme rather than a finding.

## Audit actions

- Where an unverifiable component emits an artifact another component consumes, ask
  whether the complete artifact exists and is checked between production and commitment,
  or whether it is applied element by element. Element-by-element application means the
  intermediate states were never the thing that was checked.
- When recommending restriction to a defined subset, the synthesizable-subset precedent
  is available as evidence of feasibility. State the cost honestly with it: it took a
  decade and a tool ecosystem, and it worked because the subset got a name.
- Where a project's input language is defined only by its own implementation, ask whether
  that implementation describes or executes, and whether the two are separable. Verilog
  is the case where they were not, and nothing could be checked as a result.
- Do not import the verification ladder into a Step 2 classification argument.

## Rules

Rule 1 throughout: the deck is a restatement of computational power as privilege, argued
from verification cost rather than from attack surface. The "verify the output, not the
producer" pattern is Rule 2 raised from a message to a system — a complete accept-or-
reject decision on the whole artifact before anything acts on it. Nothing bears on Rule 3.

## Limits

- A slide deck. No measurement, no evaluation, no code, no citations for the verification
  table. It is a position argument and contains no result.
- The finite-state row of the ladder is explicitly variable ("depends on exact variant of
  temporal logic") and the deck does not say which logic it means.
- The closing proposal is labelled speculation by its author and has no implementation.
- The Verilog/VHDL story is told without dates, without naming the subset standards, and
  without addressing whether different tools implement the same subset. Nothing here
  supports any claim about subset differentials, which is the obvious follow-on question.
- Nothing in the deck concerns attacker-controlled input, a parser, or a wire format.

## Existing coverage

`grammar-classification.md` carries the Chomsky ladder with decidability of validity and
of equivalence, the "a class is a worst case, not a prediction" qualification, and the
disposal of "bounding a field lowers the class" — none of which is a verification-cost
ladder. Grepping `references/` and `SKILL.md` finds no mention of Verilog, VHDL,
synthesis, SDN, or software-defined anything.

`SKILL.md` Step 2 already ends at "the recommendation is to weaken the format or
recognize a defined subset"; the deck supplies a precedent for that sentence and little
else. `filters-and-detectors.md` and `trust-chains.md` both cover checking an artifact
between stages, but neither phrases it as verifying the output of a producer too powerful
to verify. The remaining SDN and SDI content is the paper's, and
[[mcgeer-sdi-specs-2016]] is the citable form of it.
