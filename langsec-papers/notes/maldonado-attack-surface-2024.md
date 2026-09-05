# maldonado-attack-surface-2024

## What it is

Froylan Maldonado and Matthew L. Levy (Naval Information Warfare Center Pacific), LangSec
2024. A one-page extended abstract, marked work in progress, with a seventeen-slide
companion deck. The complaint is that "attack surface" is used constantly and defined
badly: the practitioner definitions the authors quote — IBM's "sum of vulnerabilities,
pathways, or methods … that hackers can use", and NIST SP 800-171's "set of points on the
boundary of a system … where an attacker can try to enter, cause an effect on, or extract
data" — measure two different things, and the research literature has consequently reduced
attack-surface measurement to counting entry and exit points, following Manadhata and
Wing. The deck names three questions that framing cannot answer: how to describe an ROP
attack, how to measure the attack-surface reduction that hardening buys, and how to
measure the complexity of an exploitative input. The proposal is to borrow the
weird-machine vocabulary instead, and to define a program's attack surface as the tuple
`(E, Q_weird)`, where `Q_weird` is the set of states present in the implementation but not
in the intended finite state machine, and `E ⊆ L` is the set of *exploitative strings* —
the
subset of the input language that carries the program from a normal state into a weird
one. The claim is that this makes weird-state counts and exploit-string "sizes" comparable
across programs and gives "a framework to proof security properties of applications", and
that mapping exploit strings to states would let one "envisage a topological space that
can be manipulated using known mathematical techniques." No measure is defined, no program
is measured, and no topology is constructed.

## Claims and figures

There are no figures and no numbers anywhere in either artifact. The content is four
definitions and one worked example.

- **Weird states** (deck slide 6): states "not present in the IFSM but are in the
  implementation", reachable through the set of exploitative strings.
- **Exploitative strings** (slide 7): `E`, the strings in the program's input language `L`
  that take a normal state to a weird one. The abstract's containment `E ⊆ L` is the only
  formal relation stated.
- **Attack surface** (slide 8, and the abstract): the tuple `(E, Q_weird)`. The abstract
  adds that "all the tuples of the form (E,Q) define an attack surface of a program" and
  that an attack vector is "a sequence of inputs, E, that map to a subgraph Q of the
  program that is running on the CPU."
- **The Rule 1 statement**, in the abstract's own words: "the attack surface is the
  property of the code and property of the data format, and if the code is complex, it can
  involve many states with many inputs and thus becomes responsible for increasing the
  attack surface."
- **The worked example** is deck-only (slides 10 to 13). An eight-byte stack buffer read
  by `gets()`, compiled twice — binary *n* with no protection, binary *m* with DEP/NX. The
  exploit strings are written as concatenations of named segments —
  `s_n = w_p + w_rip + w_addr + w_nop + w_sh` for the unprotected binary against
  `s_m = w_p + w_rip + w_VA + w_addr + w_nop + w_sh` for the hardened one, where
  `w_p` is the overflow padding, `w_rip` the padding to the saved return address, `w_addr`
  the address to divert control to, `w_nop` a NOP sled, `w_sh` the shellcode, and `w_VA`
  the extra ROP-gadget collection the hardened binary requires. The conclusion drawn
  (slide 14) is that the notation "shows how to write exploits in this sort of format to
  express the difficulty in achieving an advantageous state" and gives the "beginnings of
  being able to compare 'complexity' of attack vectors."

## Generalizes

Nothing that the corpus does not already hold from stronger sources.

The abstract's own sentence that the attack surface is a property of the data format and
of the code's state count is Rule 1 restated, and `format-design.md` already puts it more
usefully: it is the particular *use* of a format, not the format in the abstract, that is
the attack surface. `E ⊆ L` says that shrinking the input language shrinks the
exploitative subset, which is Rule 1 again with different letters.

The one framing worth keeping, and it is small, is the diagnosis rather than the proposal:
**entry-and-exit-point attack-surface metrics have no vocabulary for anything inside the
boundary.** That is a real and citable observation, and the useful form of it is a
question to put to any attack-surface number a project reports — what does it count, and
would it change if the code behind the same entry point were replaced by something twice
as complex? An audit that reduces an input language answers a different question from one
that closes a port, and conflating them is how hardening gets credited for the wrong
thing.

## Specific

The `(E, Q_weird)` notation itself. The `gets()` example and its segment names, which are
one Linux stack overflow written out twice with a Windows API call spliced into the second
version: the deck's own labels are inconsistent, describing `w_VA` in prose as calling
`VirtualAlloc()` and in the segment list as "ROP gadget collection to disable
VirtualAlloc", and the hardened string still ends in a NOP sled and inline shellcode. The
example is illustration, not measurement, and nothing in it transfers.

## Audit actions

- When a project reports an attack-surface number — from a scanner, a compliance
  questionnaire, or a hardening review — ask what it counts. Entry and exit points do not
  move when the input language behind them gets stronger, so an attack-surface figure and
  a LangSec finding are answers to different questions and neither substitutes for the
  other.
- When crediting a mitigation, say whether it removed weird states or only made the
  exploitative string longer. This is the distinction `branco-set-theory-exploits-2018`
  already frames as removing a capability versus pricing it, and this paper's example is
  the same point in string form; the corpus needs it once, not twice.

That is the whole list, and both items are restatements.

## Rules

**Rule 1** in principle — the abstract asserts that input-language complexity is what
grows the attack surface — but the assertion is made in one sentence and nothing in the
proposal follows from it. The weird-state material is the same Rule 1 argument
`weird-machines.md` already carries from Dullien and Bratus et al. Rules 2 and 3 do not
appear: there is no recognizer, no ordering of recognition against processing, and no
second implementation to disagree with the first.

## Limits

- A one-page extended abstract of work in progress. There is no method, no implementation,
  no experiment, no data, and no related-work section beyond the six references.
- No measure is defined. The paper's central promise is comparing the "size" of
  exploitative string sets and weird-state sets between programs, and no size, metric,
  distance or cardinality is given for either. `Q_weird` is not enumerable for any real
  program by any means the paper describes.
- The topology is conditional on a step nobody has taken: "if we can map exploit strings
  to actual states in a program, it is possible to envisage a topological space." No such
  map is constructed and no topological technique is applied. The deck's closing slide
  calls `(E, Q_weird)` a "topological definition of attack surface"; nothing in either
  artifact supplies a topology.
- The single worked example computes nothing. That `s_m` has one more named segment than
  `s_n` is offered as evidence that DEP/NX raised the difficulty, which was assumed in
  advance — the deck labels the step "Sanity Check" and says "we know that the attack
  surface of binary m is lower than n, so it would make sense if the exploit string
  constructed to be more 'complex'."
- The claim that the framework "gives a framework to proof security properties of
  applications" is asserted on one slide with nothing behind it.
- No format, no grammar, no parser, no protocol and no recognizer appears in either
  artifact. The domain is memory-corruption exploitation of compiled binaries.

## Existing coverage

- `weird-machines.md` already carries everything the proposal borrows, and from the
  sources the abstract itself cites: Dullien's observation that the weird-state set
  explodes in the presence of bugs and of the transitions crafted input can drive;
  exploitation as programming the weird machine; the distinction between a weird machine
  and reprogramming; and the report template requiring Instructions, State, Primitives,
  Bound and Observables, which is the structured description of an exploitative string
  that the deck's segment notation gestures at.
- `weird-machines.md`'s calibration section already warns against stretching the
  weird-machine label, and its "name the state the attacker wants and ask whether the
  available steps move monotonically toward it" test does the work an enumeration of
  `Q_weird` would do, without needing the enumeration to be possible.
- `branco-set-theory-exploits-2018` is the same shape of contribution from the same
  workshop series — notation for exploit difficulty and mitigation effect, no
  implementation, no measurement — and was already judged not to clear the bar. Its
  salvageable remainder, the removes-versus-prices distinction, is also this paper's.
- `format-design.md` already states the format-and-its-use-is-the-attack-surface point,
  and `reporting.md` already covers what a finding must be anchored to.
- Not in the tree, and the only thing here that is not: the observation that entry- and
  exit-point attack-surface metrics have no vocabulary for anything inside the boundary,
  which is one sentence of calibration for reading someone else's attack-surface number.

**Verdict: does not clear the bar.** The abstract restates the weird-machine definition in
new letters, proposes a measurement without defining a measure, and illustrates it with an
example that measures nothing and assumes its own conclusion. Everything usable is already
in `weird-machines.md` from the works this paper cites. The single sentence worth keeping
— that entry-and-exit-point attack-surface counts say nothing about complexity behind the
boundary — can be stated without the `(E, Q_weird)` notation and does not need this paper
as a citation.
