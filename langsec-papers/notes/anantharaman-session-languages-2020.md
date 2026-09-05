# anantharaman-session-languages-2020

## What it is

Prashant Anantharaman and Sean Smith (Dartmouth), LangSec 2020, 12 slides, explicitly a
work-in-progress talk. It asks what formalism fits languages whose notion of "well-formed"
changes over a connection's lifetime, and surveys four candidates without choosing among
them: session types over typed pi-calculi, register automata and their symbolic variant, a
sequence-of-languages construction, and a three-layer version of it that adds the
software's internal actions. Dartmouth TR2020-881 is given as the full treatment. No
implementation, no evaluation, no case study beyond two DNS fragments.

## Claims and figures

- The framing, on the "Why Session Languages?" slide: protocols specify what the correct
  flow is and do not specify what happens when an arbitrary sequence of messages arrives.
  This is Poll and de Ruiter's input-enabledness observation, reached independently and
  stated less sharply.
- Session types are presented as "types for communication protocols": they fix the message
  sequence and the types each party must match. The example, from Neykova et al.'s SPY
  work, is a Scribble `OnlineWallet` global protocol between roles S, C and A, including a
  value-level refinement on a message — `@<amount <= balance+overdraft>` guarding `pay`.
  The gap named: session types do not say what happens when a party must alter its grammar
  based on what it received.
- The DNS example, used on two slides. The sender must ensure that the answers relate to
  the number of questions asked, and the type that matches the DNS response depends on
  values in the DNS request.
- A register automaton is given as a 6-tuple (R, Q, q0, v0, F, ∆) — a finite set of
  registers, states, a start state, an initial register assignment, accepting states and
  transitions — with registers supporting equality and inequality tests. Symbolic register
  automata put first-order predicates on transitions instead of individual symbols, which
  "reduces the number of states needed drastically."
- The DNS register-automaton fragment stores the request's `domain_list` into a
  `requested_domain_values` register on a transition guarded by `dst_ip==dnsserver &&
  src_ip==client`. An XML concrete syntax for register automata exists at
  `automata.cs.ru.nl`.
- Sequences of languages: for classes C1 and C2, the session class C1/C2 is {Lseq/Lext :
  Lseq ∈ C1, Lext ⊆ C2}, and a handshake is decomposed as LSver LSkinit LSkreply L*Sconn.
- Three-layer grammars add Lint for internal actions: {Lseq/Lext/Lint}, where each string
  in Lint can influence what Lext is going to be.

## Generalizes

The register is the audit-usable idea. A session's state is not only its phase; it is also
the *values* carried forward that later messages must match — transaction and request
identifiers, nonces, sequence numbers, question counts, negotiated identifiers. A state
machine that tracks phase and not values will accept a well-formed response that answers a
different request, and every check in it will pass.

The DNS shape is a cross-message length relationship: a count in one message bounding a
count in another. That is `context-sensitivity.md`'s subject with the distance measured in
messages rather than bytes, and it is the reason a per-message grammar cannot express the
constraint at all.

Symbolic transitions explain why explicit automata are rare in code. An automaton
enumerated symbol by symbol over a protocol with identifiers is unwritable; predicates on
transitions plus registers for the values is the form that fits on a page. Worth carrying
into any recommendation that a codebase adopt an explicit automaton, because the usual
objection is size.

The layering claim — that internal actions decide which external language comes next — is
the general reason a session model reconstructed only from the wire is incomplete. The
missing information is on the endpoint, not in the capture.

## Specific

Nothing here is tied to a format or a language. The specific formalisms, their notation,
and the claim about which class DNS sits in are the deck's; the audit-usable content is
the distinction between phase state and value state.

## Audit actions

- In Step 4, after locating where the state machine lives, ask separately what *values* it
  carries across messages and which later checks read them. Grep for the request
  identifier being stored and then compared: a response accepted on phase alone, without
  matching a transaction ID, nonce or request identifier, is a finding.
- Where a request field bounds or types a response field — question count against answer
  count, requested record type against returned type, a requested range against a returned
  range, a requested resource against a returned one — find the check that relates them.
  It is usually absent, and its absence is invisible to any per-message grammar.
- When recommending an explicit automaton, recommend one with predicates on transitions
  and registers for the correlating values, and say so; recommending a symbol-enumerated
  automaton for a protocol with identifiers is recommending something nobody will write.

## Rules

Rule 2 at the session level: a response is not fully recognized until it has been checked
against the request that it claims to answer. Rule 3 where two ends disagree about which
responses answer which requests.

## Limits

- Work in progress with no implementation, no evaluation and no case study. The final
  slide lists both directions as open questions.
- The C1/C2 and C1/C2/C3 constructions are defined and nothing is proved about them — no
  closure properties, no decidability results. They support no claim about what can be
  mechanically checked.
- No cost statement anywhere. This matters: a register automaton over an unbounded value
  domain is not a finite automaton, so the good news in `session-languages.md` — that the
  session language is usually regular, hence exactly recognizable and mechanically
  comparable against a specification — does not obviously survive adding registers, and
  the deck does not say what replaces it. Treat "add registers" as giving up decidable
  equivalence unless someone establishes otherwise.
- The session-types example is quoted from other authors' work; nothing in the deck
  evaluates session types against a real implementation.

## Existing coverage

`session-languages.md` is extensive and already carries input-enabledness and the matrix
that follows from it, the five places a state machine lives in code, the flaw classes,
L*/LearnLib extraction with its alphabet caveat, the observer-versus-endpoint automaton,
and the tests-and-effects transition shape. Its "Negotiated parameters are session state"
section is the same insight one step less general — a value settled during a handshake
that later messages are read against — with the window-scale case as its example. What is
not there: request-to-response correlation as a checkable relation distinct from
negotiation, registers and symbolic transitions as the vehicle, or the warning that
registers cost decidable equivalence. `context-sensitivity.md` handles the same shape
within a single message.
