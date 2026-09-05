# tse-session-protocols-2017

## What it is

Tse and Johnson (Middlebury College), LangSec / IEEE SPW 2017. A four-part framework for
writing *session* parsers — recognizers for the language of message sequences, assuming
some other component has already recognized each individual message. The parts are a
Haskell embedded DSL for describing a protocol state machine, a runner that pushes a
sequence of messages through it, a micro/macro testing harness, and a generator that emits
a Graphviz diagram plus an ASCII table of the implemented machine so it can be eyeballed
against the diagram in the specification. The proof of concept is a TCP session parser
built from RFC 793, evaluated against crafted packets and against eight real captures. The
stated end goal — none of it done here — is to generate C from the Haskell model and
verify it with the seL4 methodology, following Johnson's earlier USB work.

## Claims and figures

**The framework (Sec. II).** A `Transition` is a name, a list of `Test`s and a list of
`Effect`s. A `Test` is `(State, Message) -> Bool`, pure, over the current state and the
incoming message. An `Effect` is `State -> State -> Message -> State`; it takes two states
because effects chain within one transition and each must see both the pre-transition
state and the partially-updated one. `validate ts s m = all (== True) tests` — the test
list is a flat conjunction. A `DFA` is a list of `(ProtocolStatus, [Transition])`, and
`runDFA` returns `Maybe State`, with `Nothing` for a sequence the machine rejects. The
paper describes `Nothing` as "an implicit outgoing transition for each ProtocolStatus"
(Sec. III-B-2), which is how the machine is made total without writing the reject cells.

**Ordered choice, not disjointness (Fig. 4).** `canChangeState` walks the transition list
and returns the effects of the **first** transition whose tests all pass. Nothing checks
that two transitions out of a state have disjoint test sets, so the machine is
deterministic by list order rather than by construction. The paper does not remark on
this; it is visible in the code figure.

**Negation costs a predicate (Sec. III-B-2).** The `Test` list contains `hasSynFlag` and
`hasNoSynFlag`, `hasAckFlag` and `hasNoAckFlag`, `hasFinFlag`/`hasNoFinFlag`,
`hasRstFlag`/`hasNoRstFlag`, `hasData`/`hasNoData`, `isAckingFin`/`isNotAckingFin`,
because "using the NOT operator and somehow combining that notion with a list of Tests for
a transition are messy and non-conforming to the structure of the framework."

**Size of the TCP instance (Sec. III-B, Tables I and II).** Nine `ProtocolStatus` values —
Listen, Syn, SynAck, Established, HalfClosedUnack, HalfClosed, SimultaneousClosed,
WaitingToClose, Closed. Seventeen transitions, 18 `Test`s, 15 `Effect`s. `HostInfo` has
twelve fields and is close to a one-to-one match for the TCB, with one addition:
`finStatus`, tracking Sent / Confirmed / not-yet-sent.

**The captures (Sec. III-C-2, Table III).** Eight sessions: SSH (51 packets, failure), two
SMB connections (26 and 24, both failures), IMAP (38, success), three HTTP connections
(10, 45 and 32, all success), SMTP (48, success). The three failures have one cause. Both
endpoints negotiated the TCP window scale option during the handshake; the parser's
`isInWindow` test compared against the *unscaled* window advertised in the handshake, so
on the SSH capture "it transitions to Nothing after processing the 8th packet" because the
packet's data length exceeds the unscaled window. Removing `isInWindow` from every
transition made all three sequences parse to completion. Nothing in any of the three
captures was malformed; the paper's own description is "a sequence of 51 valid packets."
The stated fix is three coordinated changes: `Options` must encode all options defined
across the TCP-related RFCs, `HostInfo` must record which options are in use, and
`isInWindow` must scale.

**The SMTP oddity (Sec. III-C-2e).** The SMTP session parsed successfully but did not end
in a four-step teardown: one host sent FIN, it was acknowledged, and the other host
answered with RST rather than FIN.

**Real data versus crafted data (Sec. III-C).** 43 micro-tests over individual transitions
and three macro-tests over sequences, all passing, did not find the window-scale defect;
the captures did. The paper's own conclusion in Sec. III-C-3 is the reverse-facing one:
"both protocol specification and real data capture only the happy flow, which describes
the valid sequences of messages. However, just handling the semantically valid sequence of
packets is insufficient; a secure parser must be able to handle all inputs, or else it can
be exploited."

**The observer's machine differs structurally (Sec. III-D).** The parser is written as "an
omniscient observer" validating a conversation it is not party to, and its state diagram
therefore differs from RFC 793's in three ways, all of them consequences of the design
rather than defects: fewer states, because an observer has no side — SYN-SENT and SYN-RCVD
collapse into one `Syn`, FIN-WAIT-1 and (the paper writes) CLOSE-WAIT-1 into
`HalfClosedUnack`; missing transitions, because Closed→Syn and Closed→Listen "require
non-packet parsing logic" that never appears on the wire; and *more* transitions than the
diagram draws, especially into Closed, because "the document does specify that for those
originating states, if the incoming packet is in window and has its RST flag set, the
machine should transition to Closed," which the ASCII diagram does not show.

**Extending the machine is appending to a list (Sec. III-E, III-F).** The paper reports
having had to add a transition "to accommodate the occurrence of FIN-ACK, FIN-ACK, ACK
instead of a regular four-step teardown," and argues that adding a transition, or a
condition to an existing one, is a list edit rather than a control-flow edit.

**Declared limitations (Sec. III-E).** Five, presented as prioritization rather than
difficulty: retransmissions and duplicates are not handled correctly; out-of-order
delivery is treated as invalid; URG and PSH are ignored; the parser assumes packets carry
no options; sequence- and acknowledgment-number overflow is not handled.

## Generalizes

- **The tests/effects split as a code shape.** Splitting a transition into pure predicates
  over (state, message) and state updates that cannot run unless every predicate passed is
  Rule 2 at the session level expressed as structure. It is language- and
  protocol-independent, and it buys two things the paper demonstrates: the predicate list
  can be diffed clause by clause against the specification's prose conditions, and adding
  a transition is an append.
- **Negation has a price in this shape**, paid in paired predicates. Any audit
  recommending the shape should quote the price.
- **Determinism by list order.** Whenever transition selection is first-match rather than
  disjoint-guard, two overlapping transitions are silently resolved by declaration order.
  This is the same hazard `peg-packrat.md` records for ordered choice, arriving at the
  session level, and it generalizes to every dispatch loop that returns on first match.
- **Captures measure completeness, not soundness.** A test suite built from pcaps
  exercises the transitions that are supposed to work. This holds for any protocol and any
  corpus of recorded traffic.
- **Negotiated parameters are session state.** A value settled during a handshake changes
  how every later message is read; if the state does not carry it, checks silently consult
  a default and are wrong only on the sessions that use the option — which is why the
  defect survives testing. TCP window scale is the instance; the shape recurs in every
  handshake.
- **An observer's automaton is not an endpoint's**, and the differences are structural:
  collapsed states where the observer has no side, missing transitions for events that
  never reach the wire, and extra transitions the specification's diagram omits. This is
  the general statement about IDSes, firewalls, proxies, load balancers and capture-based
  validators.
- **Diagram versus prose.** Where a specification ships both, they disagree, and
  implementations follow the prose. Generating a diagram from the implementation and
  comparing it against the specification's is a cheap review artifact.

## Specific

- The nine states, seventeen transitions and the specific `Test`/`Effect` names are TCP,
  and the collapse of SYN-SENT/SYN-RCVD is specific to TCP's two-sided handshake.
- The "8th packet" figure is the SSH capture; the two SMB captures fail "somewhere in the
  middle" with no packet number given.
- Window scale is the TCP instance of the negotiated-parameter shape; nothing about the
  scaling arithmetic transfers.
- Haskell, Graphviz `dot`, and the two Bash scripts that convert the emitted files are
  implementation choices, not part of the argument. The paper says an earlier version used
  Ragel and was abandoned because "building on top of Haskell was faster and more
  intuitive."

## Audit actions

- Where a session machine exists, check how the transition out of a state is selected. If
  it is first-match over a list, the guards may overlap; ask whether any two transitions
  out of the same state can both fire on one message, and if so whether the order is
  deliberate. A generated-diagram diff will not show this, because both edges are drawn.
- Ask what the handshake settled and, for each item, find the state field that records it
  and every later check that reads it. A check consulting a constant where it should
  consult a negotiated value is the window-scale defect.
- Ask what the test corpus is made of. If it is captures, say in the report that it
  measures completeness only, and name the sequences that would test soundness: a repeated
  message, two phases interleaved, a later-phase message arriving first, anything after
  teardown.
- Generate a state diagram from the implementation and compare it against the
  specification's. Where the specification ships a diagram and prose, diff those against
  each other too, and expect the prose to be the one implementations followed.
- Where the component judges a conversation it is not party to, enumerate its collapsed
  states, its absent transitions and its extra ones, and report those as the sequences on
  which it and the endpoints disagree — not as bugs.
- Check whether the reject case is a written transition or an implicit fall-through. An
  implicit reject makes the machine total by construction, which is good, but it also
  means no code exists to review for what rejection *does* — whether the session ends, the
  message is dropped, or the state advances anyway.

## Rules

Rule 2, primarily and at the session level: a transition's effects cannot run unless the
whole predicate list passed, which is full recognition before processing, with the message
sequence as the input. Rule 3 secondarily: the collapse of an observer's automaton
relative to an endpoint's is a composition disagreement whose disagreeing inputs are
message sequences, and the window-scale failure is a disagreement between the parser and
the endpoints about what the language even is. Rule 1 is engaged only implicitly — the
paper calls its structure a DFA, but see Limits.

## Limits

- **The "DFA" is not one.** `State` carries ports, sequence numbers, acknowledgment
  numbers, window sizes and an initial sequence number, and the tests are predicates over
  those. The *control* skeleton has nine states; the machine as a whole is an extended
  finite state machine over unbounded data. Any claim that a session language is regular
  and therefore mechanically comparable applies to the skeleton, not to the guards, and
  this paper is the demonstration of the gap rather than a counterexample to the claim.
- **The parser is incomplete by declaration.** Retransmission, duplicates, out-of-order
  delivery, URG, PSH, options of any kind, and sequence-number wraparound are all outside
  it. It cannot support any claim about TCP session parsing in general.
- **Nothing was verified.** There is no proof, no generated C, no seL4 anything — those
  are future work. The only correctness evidence is 43 micro-tests, three macro-tests,
  eight captures, and a diagram a human compared to RFC 793's by eye, which the paper
  describes as "informally verify" and "persuade ourselves."
- **The captures are one machine's traffic, not a population.** Eight sessions from
  ordinary use of five applications; no adversarial input was tried at all. The paper says
  so.
- **No performance, memory or scale claim.** The related-work section flags concurrency
  and scale as issues the framework has not addressed.
- **The framework's own ergonomics are self-assessed.** "This model of writing session
  parsers makes it easy to write and debug parsing logic" is the authors' report on their
  own tool, over one protocol, with no comparison and no second user.
- **A figure/prose inconsistency inside the paper.** Fig. 3 defines `type Transition =
  ([Test], [Effect])`, a pair, while the prose and the `canChangeState` code in Fig. 4
  both use a three-tuple with a leading name string. The three-tuple is what the rest of
  the paper uses.
- **`CLOSE-WAIT-1` (Sec. III-D) is not an RFC 793 state.** RFC 793 has CLOSE-WAIT and
  FIN-WAIT-1; the paper appears to mean one of those. Do not repeat the name.

## Existing coverage

### What the skill draws from it

`references/session-languages.md` cites it in `## Sources` (lines 222–226) and draws on it
in four passages; `SKILL.md` Step 4 draws on it once without attribution. Verdicts against
the paper:

- **`session-languages.md:46–52`** — "When Tse and Johnson ran real SSH, SMB, IMAP, HTTP
  and SMTP sessions through a TCP session parser built from RFC 793, what the captures
  exercised was the transitions that are supposed to work." **Supported** (Sec. III-C-2,
  Table III; Sec. III-C-3 states the happy-flow conclusion in the paper's own words).
- **`session-languages.md:54–59`** — two clauses, and they need separating.
  - "RFC 793's ASCII state machine omits the transitions to CLOSED on an in-window RST
    that the surrounding text requires": **supported**, Sec. III-D, near-verbatim.
  - "and it does not show the three-message FIN-ACK / FIN-ACK / ACK teardown that real
    stacks perform and that Tse and Johnson had to add a transition for": **overstated in
    attribution.** Sec. III-F says only that they had to add a transition "to accommodate
    the occurrence of FIN-ACK, FIN-ACK, ACK instead of a regular four-step teardown." The
    paper never says RFC 793's diagram omits that teardown, and never says which capture
    exhibited it — the one capture it describes as ending unusually is SMTP, which ended
    with RST rather than FIN. The direction of the claim is right; the source does not
    carry "does not show" or "real stacks perform." Proposed wording: "…and their TCP
    parser needed a transition added for the three-message FIN-ACK / FIN-ACK / ACK
    teardown that RFC 793's four-step diagram does not cover."
- **`session-languages.md:91–96`**, the negotiated-parameters section. Three sub-claims:
  - "passed cleanly on IMAP and HTTP captures and failed partway through every SSH and SMB
    one": **supported** by Table III, though incomplete — SMTP also passed, and is the
    more interesting pass because it ended with RST rather than a FIN teardown. Worth
    adding.
  - "the parser's in-window test compared against the unscaled window, so from the eighth
    packet on it rejected valid data as out of window": **supported for SSH only.** The
    packet-8 figure is the SSH capture; the SMB failures are located only as "somewhere in
    the middle of each conversation." Proposed wording: "so on the SSH capture it rejected
    valid data as out of window from the eighth packet."
  - "**A value settled three messages earlier** changed the meaning of a field in every
    message after it": **not supported.** The window scale is agreed in the three-way
    handshake — packets 1 and 2 — and the failure is at packet 8, five or six messages
    later. If "three" was meant to name the three-message handshake, the sentence does not
    say so. Proposed wording: "A value settled in the three-message handshake changed the
    meaning of a field in every message after it."
  - "and the parser's notion of state did not carry it": **supported**, Sec. III-C-2a and
    III-C-3 ("`HostInfo` should encompass a notion of which options are used").
- **`session-languages.md:138–146`**, the observer's automaton. All three differences —
  collapsed SYN-SENT/SYN-RCVD, lost transitions that never reach the wire (local close,
  entering LISTEN), extra transitions the endpoints' diagram does not draw — are
  **supported** by Sec. III-D, and the tree's framing of them as structural rather than
  defective matches the paper's. The generalization to IDSes, firewalls and proxies is the
  tree's own and is sound.
- **`session-languages.md:194–205`**, the tests-and-effects shape. **Supported** in every
  particular: the split, the flat conjunction, effects gated on all tests passing, the
  paired `hasSynFlag`/`hasNoSynFlag` cost with the paper's own reason, and adding a
  transition as an append. This is the file's best-evidenced Tse passage.
- **`session-languages.md:207–211`** — "a complete input-enabled state machine is
  genuinely messy to write down, and state handling interleaves with the rest of the
  message processing in a way that resists generation from a specification."
  `resolutions.md` marks this ambiguous between Poll et al. and this paper, on the grounds
  that "both state the cost." **Not found in this source.** Tse and Johnson argue the
  opposite about their own framework: the omissions in Sec. III-E "exist because we
  decided to prioritize other features and functionalities of TCP, not because they are
  complicated to implement; in fact, our framework makes it easy to include them," and
  Sec. III-F is a claim that the shape makes writing and debugging easy. The passage
  should rest on Poll et al. alone.
- **`SKILL.md:203–206`**, Step 4's fourth question — "What did the handshake settle? … A
  check consulting a default where it should consult the negotiated value is wrong only on
  sessions using that option, which is why it survives testing" — is this paper's
  window-scale finding compressed into an audit question. **Supported**, and unattributed;
  `bibliography/mentions.md` has no row for it.

### What the skill does not draw from it, and could

- **First-match transition selection.** `canChangeState` returns the first transition
  whose tests all pass, so nothing forces the guards out of one state to be disjoint.
  Neither `session-languages.md` nor `peg-packrat.md` connects ordered choice to session
  machines, and it is a concrete thing to check in any dispatch loop that returns on first
  match — including OpenSSH-style dispatch tables and every `if/else if` chain over
  message types. This is the strongest unused item in the paper.
- **The implicit reject transition.** `runDFA` yields `Nothing` for anything no transition
  accepts, which the paper calls "an implicit outgoing transition for each
  ProtocolStatus." `session-languages.md:186–192` recommends rejection terminating the
  session but does not distinguish an implicit total machine from an explicitly enumerated
  one, and the distinction matters: the implicit form is total for free but leaves no code
  to review for what rejection does.
- **The generated-diagram review artifact.** Sec. II-C emits a Graphviz diagram plus an
  ASCII table binding each edge to its `Test`s and `Effect`s, for comparison against the
  specification's diagram. `session-languages.md` recommends learning a machine with L\*
  from a running implementation, but not the far cheaper move of generating one from
  source where the machine is already explicit — and the per-edge test/effect table is
  what makes the diff meaningful rather than decorative.
- **Micro versus macro tests.** 43 single-transition tests plus three sequence tests, with
  the stated reason for both — micro-tests "pinpoint specific and isolated errors" while
  macro-tests reveal "that (independently working) transitions do not work together as
  expected." That is a testing recommendation the tree could make in one line, and the
  paper is the evidence that neither level caught the window-scale defect the captures
  did.
- **`finStatus` as the one field the TCB does not have.** The paper's `HostInfo` is
  "almost … one-to-one correspondence to TCB" plus a field tracking whether a FIN was sent
  and acknowledged. An observer needs state an endpoint does not, which sharpens
  `session-languages.md`'s observer section beyond "collapsed states."
- **The extended-state-machine caveat.** `session-languages.md:14–20` and `SKILL.md:208`
  both say session languages are usually regular and therefore mechanically comparable.
  This paper's `State` is unbounded, and its guards are arithmetic over sequence numbers
  and windows. Recording the caveat — the control skeleton is finite, the guards are not,
  and decidable comparison applies to the skeleton — would keep the claim honest without
  weakening the recommendation.
