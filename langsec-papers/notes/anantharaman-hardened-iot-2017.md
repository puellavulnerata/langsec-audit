# anantharaman-hardened-iot-2017

## What it is

Prashant Anantharaman, Michael Locasto, Gabriela Ciocarlie and Ulf Lindqvist (Dartmouth
and SRI International), "Building Hardened Internet-of-Things Clients with
Language-theoretic Security," SPW 2017. A methodology paper with a working
implementation: build a client for a stateful application-layer protocol by writing the
protocol state machine explicitly and then writing a *separate recognizer for each
receiving state*, so a message is fully recognized against the grammar for the state it
arrived in before any transition fires. The recognizers are Hammer parser combinators; the
state machine is the Ruby `state_machine` gem. Implemented for XMPP and MQTT, evaluated on
a Raspberry Pi 2 against existing clients for connect time and per-message recognition
time, with unit-test coverage and a generational fuzzer built from the parsers themselves.

## Claims and figures

- Motivation from CVE (Section II-B). Searching CVE for "XMPP" and "MQTT" over 2013-2016
  turned up at least 14 XMPP vulnerabilities, of which only two were cryptographic
  (improper STARTTLS); almost all the rest came from crafted input. MQTT showed fewer
  results but a higher proportion of crafted-input bugs. Table I gives parser-related
  against cryptographic counts per product: Prosody IM 4 / 0, Cisco Jabber 4 / 1, Pidgin
  3 / 0, Smack IM 1 / 1, IBM Message Sight 2 / 0, WebSphere MQ 1 / 0.
- The architecture (Figure 4 and Section III): "Depending on the current state, a
  different parser is called to recognize the message." The method is four steps —
  construct a simplified state machine from the specification, build it with the state
  machine gem, identify the input language for each state, and define a parser for each
  receiving state. Transitions fire only after the message parses: their
  `stream_1_received` handler calls `validate_stream` and fires
  `starttls_sending` only if it returned true and the state is the expected one.
- Simplification by making optional features mandatory (Section III). They enforce TLS and
  password-based authentication, which deletes the states and transitions covering the
  non-TLS and no-password cases. The cost is stated plainly in Section V: "We simplified
  the language of the protocols to make it more strict, by enforcing rules that were
  otherwise optional in the protocol. This would reduce functionality of the protocol,
  but, at the same time, improve the security of the protocol."
- File organization (Section III): all validators live in one class and return booleans,
  and are called from everywhere recognition is needed. The stated reasons are reuse and
  making it easier for auditors to find mistakes in input recognition.
- Connect time on a Raspberry Pi 2. Table II, XMPP: theirs 0.42 s, Xrc 0.59 s, Smack
  0.30 s, QXMPP 0.41 s, SleekXMPP 0.90 s. Table III, MQTT: theirs 218 µs, ruby-mqtt
  2.3 ms, pyMQTT 1.2 ms.
- Per-message recognition cost and the human effort beside it. Table IV, XMPP: Stream 1
  17 ms / 39 lines of Hammer, Proceed 18 ms / 20, Stream 2 27 ms / 39, Success 3 ms / 20,
  Stream 3 24 ms / 39, Bind 11 ms / 25. Table V, MQTT: Connect Ack 39 µs / 6, Subscribe
  Ack 126 µs / 7, Ping received 97 µs / 6, with the note that MQTT acknowledgements are
  about two bytes.
- Effort. Section IV-A says "just under 250 lines of code" gives the input recognizers for
  a simplified XMPP. The abstract's "less than a hundred lines of code" is a different and
  smaller claim; the tables support the 250 figure, so cite that one.
- Coverage (Table VI), from the Ruby `coverage` gem: state machine 100% for both
  protocols, parser validation 86.55% for XMPP and 81% for MQTT.
- Fuzzing (Section IV-C). The fuzzer takes the parser-combinator object, derives a parse
  tree from it, and emits strings by traversing that tree; the sequences were fed to the
  client, which did not crash. The authors state the limitation themselves: such fuzzers
  "need to be targeted towards dependencies between fields and protocol boundaries."
- Recommendation to specification writers (Section V): "Specifications could be more exact
  if they specified the protocol state machine and the input language for each receiving
  state. This would prevent parser differentials."
- Stated limitations (Section III). Parser-combinator toolkits express context-free
  grammars and regular expressions, so a context-sensitive or Turing-complete input
  language must be simplified down to one of those, "resulting in loss of functionality";
  the authors argue the loss is worth taking. The result also assumes the correctness of
  Hammer and of the state machine gem.

## Generalizes

**One grammar per receiving state.** This is the transferable idea and the corpus does not
currently state it. The input language of a stateful protocol is not one language but a
family indexed by state, and a recognizer for the union accepts, at every point in the
session, every message that is valid at any other point. Selecting the *recognizer* by
state is strictly stronger than handing a validated message plus the current state to a
handler: a wrong-phase message never parses at all, so no handler has to remember to
check the phase, and the phase check cannot be forgotten in one branch out of five.

The audit question that follows is a three-way classification. Does the code have one
parser and no state check; one parser plus a state check somewhere downstream; or a
parser per receiving state? The middle case is the common one and it is where
phase-confusion bugs live.

**Weakening a session language by making optional features mandatory.** Every optional
feature is a branch in the state machine, so forbidding the option deletes states rather
than adding a check. It is the cheapest available structural weakening and the cost is
interoperability with peers that do not offer the feature — a cost the authors state.

**Validators in one place, returning a verdict.** The recognizer boundary expressed as
file layout, with auditability named as a reason. That is a review-time property worth
asking for by name.

**A specification that gives message grammars and no per-state input language leaves
every implementer to invent the pairing**, and their pairings will differ. This is
`session-languages.md`'s "most specifications give a message grammar and no state machine"
sharpened one notch: it is not only the automaton that is missing, it is the assignment of
languages to states.

**Fuzzing a recognizer with strings generated from its own grammar tests completeness and
never soundness.** Any evaluation of that shape answers "does it accept what it should"
and says nothing about what else it accepts. Ask where a fuzzing corpus came from before
reading a no-crash result as evidence.

## Specific

The XMPP and MQTT message inventories, the two state machines (Figures 1 and 3), and the
MQTT packet layout with its message type in the first four bits (Figure 2). The
Ruby/Hammer/`state_machine` toolchain, including `before_transition` hooks that fire
methods. The timing numbers, which compare a deliberately stripped client against
full-featured ones on one board — the authors say so themselves: "our clients are
comparatively light weight and need fewer features than the traditional clients; hence,
the similar CPU time values."

## Audit actions

- For any stateful protocol implementation, report in Step 4 which of the three shapes it
  has: one parser, one parser plus a downstream state check, or a parser per receiving
  state. A single parser for every message type is a recognizer for the union language,
  which is larger than any individual state's language and is not what the protocol
  permits at that moment.
- Check the ordering at each transition: is the message recognized before the event fires,
  or does the handler run and validate as it goes?
- Where a protocol has optional security features, ask whether the implementation
  negotiates them or requires them, and count the states each option adds to the machine.
  Requiring is a language weakening with a stateable cost.
- When an evaluation cites a fuzzing campaign, ask where the inputs came from. Inputs
  generated from the parser's own grammar cannot find over-acceptance.
- Read parser coverage separately from state-machine coverage. 100% on a generated state
  machine is nearly free; the untested paths are in the 81-86% on the recognizers.

## Rules

Rule 2 is the paper's thesis, applied at both levels simultaneously: recognize the whole
message against the current state's grammar, and only then fire the transition. Rule 1 in
the simplification step — enforcing TLS and passwords, and refusing anything above
context-free, are deliberate reductions in the power of the accepted language. Rule 3 in
the recommendation to specification writers, and in the CVE table's implication that
crafted input rather than cryptography is where these implementations diverge.

## Limits

- Two protocols, one implementation each, written by the authors. No third-party
  implementation of their design, and no interoperability testing beyond connecting to
  Vines and Mosquitto.
- The CVE counts come from keyword searches on two strings over 2013-2016 with no
  denominator, and Table I covers six products. Nothing here supports a rate or a
  comparison against other protocol families.
- There is no security evaluation. The clients were not attacked. The fuzzing established
  that generated valid sequences did not crash them.
- The abstract's claim is that the clients "correctly recognize all valid messages in our
  tests" — a completeness claim only. Soundness, that they reject everything else, is not
  tested anywhere in the paper.
- Coverage is line coverage from the Ruby `coverage` gem, not path or grammar coverage.
- Timing comparisons are against feature-complete clients on one board, and the authors
  disclaim the comparison.
- The two effort figures disagree: "less than a hundred lines" in the abstract against
  "just under 250 lines" in Section IV-A.
- The approach inherits the correctness of Hammer and of the state machine gem, as the
  authors say.
- The loss of functionality from deleting optional states is acknowledged and never
  measured; nothing addresses what happens when a simplified client meets a peer that
  needs the removed options.

## Existing coverage

`session-languages.md` covers where the state machine lives, input-enabledness and the
matrix that exposes it, negotiated parameters as state, and Tse and Johnson's
tests-then-effects transition shape as the structural fix. What it does not say — and this
paper's contribution — is that the *recognizer itself* should be selected by state. The
file's structural fix stops at "the handler receives a validated message *and* the current
state."

`parser-combinators.md` and `peg-packrat.md` cover Hammer at length: the start-with-the-
grammar framing, the backends as a classification oracle, termination as a type
obligation, and the data-definition-language section. The Ruby bindings and this
particular use of them add nothing to either file. `grammar-classification.md` already
lists Hammer as a vehicle built for writing the grammar down.

`shotgun-parsers.md` covers the pattern the paper is reacting to, including the
scattered-validation diagnosis and the myths section. The paper's own framing of shotgun
parsers is a summary of that literature and adds nothing.

Grepping `references/` for subset and profile language finds nothing on the move of
deleting states by making an optional feature mandatory.
