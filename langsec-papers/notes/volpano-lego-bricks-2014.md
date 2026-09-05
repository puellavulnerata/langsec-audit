# volpano-lego-bricks-2014

## What it is

Volpano sketches a way of not shipping JavaScript. The argument is that because JavaScript
is general-purpose, analysing it for safety or for information flow is undecidable in the
direction that matters — "at best, we can semi-decide unsafe programs, not safe ones" — so
the burden that vendors place on users by shipping code cannot in principle be discharged.
His alternative is to ship a *blueprint* instead: a description of how to assemble a
reactive program from a library of primitive, locally held components, each weak enough to
be inspected. The component is called a LEGO brick and is a pair (H, δ) over signals and
states, with a transition function; a LEGO system is what accumulates from repeatedly
snapping bricks together, an operation defined as a variant of the product construction
for deterministic finite automata; a LEGO output system adds a function from
configurations to outputs, which in a browser means DOM elements. Signals are three-valued
propositional variables that forget the past; states remember it. Worked examples are a
binary keyboard, ripple-carry adders in incremental and non-incremental form, and a
two-option drop-down menu reproducing Safari's HTML `select` behaviour. The paper says its
results are preliminary and the work in progress; there is no implementation evaluation,
no security evaluation, and no input-handling case study.

## Claims and figures

- Motivation (§I): JavaScript's expressiveness makes automating safety analysis "no easier
  than automating it for a general-purpose programming language," and with respect to
  information flow "we can semi-decide programs that leak sensitive data but not those
  that don't." Proof-carrying code is cited as an earlier attempt to shift the burden to
  the producer, and rejected on the grounds that code is "typically too low level and
  inscrutable" to accept in the first place.
- Three-valued signals (§II): a basic signal takes truth value T or I, where I is
  *indeterminate*, never F. The reason given is that negation and indeterminacy must be
  distinguished: mutually exclusive signals such as mouse-up and mouse-down mean that the
  occurrence of one implies the negation of the other, but "the absence of a signal in a
  cycle does not imply its negation. It only means the signal did not occur." Conjunction
  uses Kleene's weak three-valued logic, so `F & I = T & I = I & I = I`. Indeterminacy
  also covers a signal defined over a DOM object that is not currently in the tree.
- States versus signals (§II, §III-A): "States are used to remember history while signals
  forget the past." A signal can encode history only when its occurrence is unique in a
  total ordering; where the preceding signals are only partially ordered, several paths
  reach the same signal and the output function cannot tell them apart, so "signals in
  general have amnesia."
- The design thesis (§II): "The cost of remembering the past is a function of input
  encoding and is reflected directly in brick size, just as it is in deterministic finite
  automata. The idea is to make the added complexity from having to remember the past
  reflected directly in brick size so that unwanted or extraneous behavior might become
  more obvious."
- Snap (§IV): the product construction, with the wrinkle that inconsistent signals — two
  mutually exclusive basic signals in one cycle, or a signal both occurring and
  indeterminate — are unreachable, so ∆′ is defined only over consistent pairs. Snapping
  therefore "can produce unreachable signals but for a different reason" than the
  classical construction.
- State explosion as an intended signal (§V-A): the incremental ripple-carry adder needs
  only the previous bit and the carry. The non-incremental version, which accepts one
  whole operand before the other, must remember it, and "the size of the LEGO brick is
  exponential in operand length just as the size of a deterministic finite automaton under
  the same requirement would be. This growth should be embraced as it reflects in brick
  size the added complexity from having to remember history."
- The menu example (§V-B): the naive rule "open the menu when the mouse is down and
  positioned over the closed-menu object" is wrong, because dragging the mouse onto the
  object would open it. Opening must require a click — an MD event with no prior MD since
  the last MU — so a one-state mouse-drag system is snapped in first to distinguish a
  click from a drag. The resulting open-the-menu system has nine signals and three states;
  the option-selection system, after snapping in a mouse-position brick and a one-bit
  memory brick for the previous selection, has 28 states and two signals.
- Runtime (§V-C): systems run in parallel like a logic analyzer, signals sampled at the
  end of each clock cycle, deterministic transitions, output functions evaluated for
  configurations in their domain. Written in JavaScript, under development. Whether the
  clock can tick fast enough to keep DOM updates fluid is stated as an open question that
  "will likely depend on the browser."
- Origin (§VI): the project began as an attempt to replace JavaScript inside Adobe Reader,
  "the exploits of which are well known. The premise was that Reader didn't need such
  power."

## Generalizes

- **The delivery-side reading of computational power as privilege.** The corpus applies
  Rule 1 to input languages; this applies the identical argument to shipped programs, and
  the Adobe Reader origin is the cleanest statement of it — a document viewer did not need
  a general-purpose language, and it got one. This is a rhetorical asset rather than an
  audit action, since `grammar-classification.md` and `SKILL.md` already carry the
  principle.
- **Absence is not negation.** In an event- or message-driven machine, "this event did not
  occur in this cycle" and "this event is impossible or forbidden here" are different
  facts, and an encoding with only two values conflates them. The corpus reaches the same
  place from a different direction — `session-languages.md` notes the cost of keeping
  negation out of a transition's test list, which is why `hasSynFlag` and `hasNoSynFlag`
  must both exist as predicates — so this is corroboration rather than new material.
- **Composing two independently specified state machines means taking their product.**
  Where a codebase runs two machines over one event stream, the real session language is
  the product, and the product contains configurations neither specification names,
  including ones that are inconsistent and must be unreachable rather than merely
  unvisited.
- **A behaviour that depends on a distinction the specification never names needs history,
  and history is state.** Click versus drag is a small clean instance: both are mouse-down
  over the object, and only a retained bit distinguishes them. This is the shape of a
  session-language finding stated in miniature.
- **State count as a price paid for retained history.** If the state a component keeps
  grows with the length of the interaction rather than staying bounded, it is remembering
  something that a different ordering would let it consume incrementally. Volpano treats
  the growth as a feature of the notation — it makes the cost visible — which is the same
  instinct as reporting a structural fact rather than its symptoms.

## Specific

- The entire formalism: bricks, systems, output systems, the snap rules in Table I, Kleene
  weak three-valued conjunction with I, the notation I_{c1,...,cn}, and the claim that
  inconsistent signals are unreachable.
- Everything about the browser instantiation: the DOM object names (DDC-0, ADDC-1,
  MO-NDDC-0), Safari's `select` semantics, the logic-analyzer runtime, the open clock-rate
  question.
- The ripple-carry adders, in both forms, and the state and signal counts of the menu
  systems.
- The blueprint delivery model, which presupposes a client-side library of trusted bricks
  and a browser willing not to run JavaScript.

## Audit actions

Thin, and worth saying so. Nothing in the paper is about recognizing untrusted input; it
is a proposal for constructing programs. The candidates, in descending order of
usefulness:

- In an event-driven handler, check whether the code can distinguish "the event did not
  arrive" from "the event is not permitted in this state," and what it does when it
  cannot. Collapsing the two is how a drag becomes a click.
- Where two state machines consume the same event stream — a UI machine and a session
  machine, a transport machine and an application machine — build the product rather than
  reviewing each alone, and identify the configurations that must be unreachable. Those
  are the cells the code has to refuse, not merely never reach.
- Where behaviour depends on a distinction the specification does not name, locate the
  state that carries it. If there is none, the implementation is deciding by accident.
- Measure the state a component retains per session and ask what it is for. State that
  grows with interaction length is buffering, and buffering is where a later element gets
  to reinterpret an earlier one.

None of these needs this paper to be made; the first three are already reachable from
`session-languages.md` and the fourth from Step 3.

## Rules

Rule 1, applied to program delivery rather than to input: choose components weak enough
that their behaviour can be read off, and refuse to accept an artifact whose safety is
undecidable. Rule 2 not at all — there is no input recognition here. Rule 3 obliquely, in
that snapping two machines together is exactly the composition problem, and the paper's
answer works only because both components are finite automata, which is the one rung of
the ladder where composition is decidable. That last point is the paper's implicit
argument for staying regular, and the corpus already makes it in `session-languages.md`.

## Limits

- Preliminary and in progress by the author's own statement. There is no implementation
  evaluation, no performance measurement, no security evaluation, and no user study.
- The runtime is under development and is written in JavaScript, running inside the
  browser whose JavaScript the proposal exists to avoid. Whether DOM updates can keep up
  is an open question the paper poses and does not answer.
- The examples are a keyboard, two adders and a two-option drop-down menu. The largest
  system described has 28 states. Nothing indicates how the approach scales to an
  application, and the paper's own honest observation is that history costs exponential
  state — which is a reason to expect it not to.
- The blueprint model requires a client-side library of reusable bricks that does not
  exist; the paper says "more work is needed to develop other LEGO pieces that have high
  potential for reuse" and hopes eventually to rival component reuse in the games
  industry.
- Nothing here concerns parsing, recognizing, or handling untrusted data. Signals are
  trusted UI events sampled by the runtime. Any use of this material for input handling is
  an extension the paper does not make and does not support.
- The undecidability argument in §I is about analysing arbitrary JavaScript, and is
  asserted rather than developed. It supports "do not accept arbitrary code," not any
  claim about what LEGO systems guarantee, and no safety or non-interference property is
  proved for them.

## Existing coverage

- `grammar-classification.md` already carries computational power as privilege, the W3C
  Rule of Least Power, and the ladder that makes finite automata the decidable rung.
  Nothing in this paper strengthens that.
- `session-languages.md` covers the session language as a finite automaton with decidable
  equivalence, input-enabledness and the (state, message) matrix, the five places a state
  machine lives in code, and — most closely — the transition shape that splits tests from
  effects and pays for keeping negation out of the test list by carrying both `hasSynFlag`
  and `hasNoSynFlag`. That is the corpus's version of the absence-is-not-negation point,
  reached from an implementation rather than from a three-valued logic.
- `weird-machines.md` covers the "what can an attacker compute here" question that
  motivates reducing a viewer's power, and `format-design.md` covers ambiguity and
  extension power.
- Nothing in `references/` discusses composing two state machines by product construction,
  or reactive UI programming. Neither is currently a gap the skill has.

Does not clear the bar. This is a design proposal for building reactive programs out of
composable finite automata, not an analysis of input handling, and every idea in it that
transfers — power as privilege, staying regular so composition is decidable, absence
versus negation in a transition table, history as state — is already in the corpus,
reached from sources that also supply audit actions. The product-construction framing for
two machines over one event stream is the only material with any claim on
`session-languages.md`, and it is a sentence at most. Cite nowhere.
