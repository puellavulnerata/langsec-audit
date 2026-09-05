# boddy-emergent-computation-2021

## What it is

Boddy, Carciofini, Carpenter, Mahrer, Peroutka and Nelson (Adventium Labs) report work in
progress on DECIMAL, a DARPA-funded automata formalism for modelling what a system
computes *across* an abstraction boundary rather than inside one layer of it. The
motivating claim, stated in the Introduction, is that verifiably safe input parsing solves
only part of the problem: Meltdown, Spectre, ExSpectre and RIDL need no error or
inconsistency in input parsing and no weird states in Dullien's sense, and arise instead
in the runtime that executes the program. A CPU micro-architecture executing ISA
instructions is such a runtime, and — citing McIlroy et al. — such interpreters are
emulators, so unless deliberately constrained they are permissively specified: given
instructions they perform the specified computation, and the problem is what else they do
along the way. DECIMAL composes timed interface automata extended with registers and
symbolic predicates over transition labels, translates the composition to SMV, and
model-checks LTL/CTL properties in nuSMV. Case studies model Meltdown at the
ISA/micro-architecture boundary on x86-like and RISC-V (Ariane) architectures. The tools
are described by the authors as between proof of concept and prototype.

## Claims and figures

- The formalism's four ingredients (Summary of Approach): **interface automata** (de
  Alfaro and Henzinger) separating environment-controlled inputs from system-controlled
  outputs, so composition works the same within and across abstraction levels; **timed
  automata**, because timing side channels are prevalent, may have high bandwidth, cross
  security boundaries without a shared clock, and because variable timing is itself a
  computational mechanism — "determining which of two asynchronous events wins a timing
  race"; **registers** for storage and comparison; and **symbolic predicates** over
  transition labels, to name classes such as legal versus illegal memory accesses without
  enumerating address sets.
- Finiteness is bought by fiat: finite-size registers, bounded-length symbolic predicates
  over finite domains, and time as a finite set of bounded-integer countdown timers rather
  than clocks (Summary of Approach).
- The disabling condition checked for Meltdown, in CTL (Summary of Approach):
  `¬(¬legal[protectedAddr] ∧ ¬inCache[S] ∧ E[¬inCache[S] U inCache[S]])` — "it is false
  that data S at a prohibited-access location, initially not in cache, will on some
  execution path eventually appear in the cache." nuSMV produces a counterexample trace
  for their Meltdown model in about 10 seconds on a laptop-class machine. Time does not
  appear in the CTL formula but decides whether the property holds of the model.
- Their operational definition of abstraction (Defining Abstraction): an abstraction level
  is a timed interface automaton; an abstraction interface is a mapping between two
  levels, given as output labels of the abstract automaton synchronized with input labels
  of the concrete one (the abstract automaton controls) plus output labels of the concrete
  automaton synchronized with inputs of the abstract one (information flows up). The
  definition deliberately says nothing about information hiding.
- The load figure Figure 5 (`LOAD-REGISTER-INDIRECT`) parameterizes the race by three
  constants — CT, the memory-address legality check time; CRT, L1 cache read time; MRT,
  memory read time — and states that `CRT < CT < MRT` models Intel behavior: a cache hit
  posts `mem[addr]` regardless of legality, while a cache miss posts `mem[addr]` if legal
  and 0 otherwise. Whether the exploit succeeds is whether the deny transition co-occurs
  early enough to roll execution back before the cache side effect. Figure 2's notes give
  `MissedCacheFetchDuration := 300` cycles, attributed to ExSpectre, and 1k+ if not in L3;
  the other timer values are marked arbitrary.
- Composition also expresses ordering constraints as separate automata: Figures 7–9 show
  four per-instruction automata composed with two small automata enforcing in-order
  dispatch and in-order commit, leaving no ordering restriction except data dependencies.
- Generalizing across exploits (Figure 10, and the discussion around it): every
  micro-architectural attack of this family has the same four steps — set up the timing
  channel (e.g. flush the cache), perform the speculative exploit so unauthorized
  information is present in the micro-architecture, encode it (e.g. by referencing one of
  256 page-sized blocks), then time accesses to those addresses. The sequence is
  independent of how each step is accomplished, subject to inter-step consistency: Flush
  in step 1 and its matching encoding in step 3 set up Reload; Prime and a different
  encoding set up Probe. A two-level hierarchy of `Read_secret` over {Flush+Reload,
  Prime+Probe} × {Spectre, Meltdown, RIDL} encodes six exploits.
- A modelling economy worth knowing (Defining Abstraction): the top-level automaton
  defining the space of possible programs can be made strongly Markov — every transition a
  self-loop on the initial state — giving one state and one transition per instruction
  rather than a state space growing exponentially in program length. This works only
  because in DECIMAL register changes, predicate tests and timer operations all live on
  transitions rather than on states.

## Generalizes

The core claim is format-independent and is the reason to keep this note: **a system whose
every layer is individually correct, whose inputs are parsed without error, and which
reaches no weird state can still be driven to compute something its designers did not
intend, because the composition of two layers has behavior neither layer's specification
names.** The authors' definition of abstraction makes the checkable version of that
explicit — an interface names some transitions of the concrete layer, and the concrete
layer has states and transitions that correspond to nothing in the abstract one. Those
unnamed transitions are where emergent computation lives, and asking which they are is a
question you can ask at any layer boundary, not just at ISA/micro-architecture.

Three further pieces transfer. First, **an interpreter for a lower-level language is
permissively specified by default**: it is specified by what it must compute, not by what
it must not do along the way, so its specification cannot rule out the extra behavior. Any
layer that emulates, interprets, or executes on behalf of a caller inherits this. Second,
**time is a branch**. A race whose winner depends on attacker-influenced data supplies
input-controlled branching without any tag, flag or opcode in the input — which is the
branching ingredient in `weird-machines.md` arriving through a channel that grepping the
parse code cannot find. Third, **an attack family often factors into an invariant sequence
of steps and a set of independent choices per step**, and modelling the invariant sequence
once buys the whole cross product; their six-exploit hierarchy is the worked example.

## Specific

Everything concrete here is about CPU micro-architecture. The CT/CRT/MRT ordering, the
300-cycle miss, the cache-set encoding, in-order dispatch and commit, and the specific
Meltdown property are facts about speculative execution and transfer to no file format.
The DECIMAL syntax, its SMV translation, and the composition tooling are project artifacts
described but not released in the paper (the formalism is "available on request"). The
authors themselves mark the extension to protocol layering as future work and say
multi-layer communication protocols involve "a quite different notion of abstraction" from
the ISA/CPU boundary, with the similarity of imperfect isolation only *appearing* to hold
— so treat any protocol-stack reading of this paper as the authors' conjecture, not their
result.

## Audit actions

- At each layer boundary enumerated in Step 1, ask what the lower layer does that the
  upper layer's interface has no name for, and which of those effects are observable to
  whoever supplies the upper layer's input. Effects with no name in the upper
  specification cannot be constrained by it.
- Ask whether any layer in the stack is an interpreter, emulator or executor for a
  language the layer above supplies — a bytecode VM, a template engine, a query planner, a
  rules engine, a regex engine, a JIT. If so, its specification is a lower bound on its
  behavior, and the question is what else it does per instruction, not whether it computes
  the right answer.
- Look for timing races on the input path where the winner depends on input-derived data:
  two concurrent operations on the same object with a check in one and a use in the other,
  a validation whose cost depends on the value being validated, a cache whose hit or miss
  is decided by an attacker-chosen key. Report the race as input-controlled branching
  under Step 6 rather than as a TOCTOU bug alone.
- Where a component is claimed safe because a lower layer filtered or a higher layer
  validated, ask which transitions of the lower layer the higher layer's model actually
  covers. This sharpens the existing "layer boundaries are not filters" check in Step 3
  into a specific question with a findable answer.
- When reporting a family of similar findings, factor them as this paper factors exploits:
  the invariant sequence of steps is the finding, and the per-step alternatives are its
  instances. That is the same move `shotgun-parsers.md` calls building a taxonomy rather
  than a list.

## Rules

Mainly Rule 3, and in a direction the skill states but does not develop: components can
agree perfectly about the language they exchange and still compose into a system with
behavior neither one specifies, because agreement about messages is not agreement about
everything observable. Secondarily Rule 1 — the interpreter/emulator argument is
computational power exposed at a layer boundary rather than in a grammar — and a
calibration against over-reading Rule 2, since the paper's whole premise is that correct
recognition at every layer does not close this class.

## Limits

- Work in progress. The models and tools are "somewhere between proof-of-concept and
  prototype stage," focused on understanding tradeoffs rather than on a functional tool.
- Nothing here discovers an unknown vulnerability. The case studies re-derive Meltdown,
  Spectre and RIDL, which were known when the models were built. The authors state the
  matching caution themselves: a model just detailed enough to represent a known
  phenomenon is no more useful than an experiment designed to predict it, and they name
  "at what level of the implementation to ground the models" as an open question.
- The models are finite only by construction — bounded registers, bounded predicates,
  countdown timers, and a Markov top-level automaton — so the verification result is over
  a hand-chosen abstraction, and nothing in the paper bounds what the abstraction drops.
- No performance data beyond the single 10-second Meltdown counterexample; no claim about
  how the composition or the model checking scales.
- Timing constants other than the 300-cycle L3 miss are explicitly arbitrary, and
  `cache_set` is explicitly not a model of any specific cache.
- The extension to protocol stacks and to formats is future work, stated as such.

## Existing coverage

`weird-machines.md` is the file this bears on. It already carries Dullien's account of the
weird state space, the three-ingredient test (memory, sequencing, branching), the
"verification is not immunity" section with Vanegue's program-proof-aliasing argument, and
the calibration against calling a switch statement a weird machine. What it does not
currently say is that emergent computation can appear with no parsing error and no weird
state at all, purely from composition across a layer boundary — that is the gap this paper
fills, and it belongs beside "verification is not immunity" as a second reason a clean
parser does not close Step 6. Its list of branching sources (a tag, a flag, a length) does
not include a timing race; `c-idioms.md:88` mentions timing only for `memcmp` in
authentication comparisons. `context-sensitivity.md:187` covers speculative *parsing* with
rollback, which is a different sense of the word and should not be conflated. SKILL.md
Step 1 already says to expect parsers all the way down and that layer boundaries are where
one layer's assumptions about another's output go unstated; this paper supplies the
sharper version of that question. `format-design.md:15` uses "emergent property" for an
unwritten specification, a third unrelated sense — do not let this paper's "emergent
computation" collide with it.
