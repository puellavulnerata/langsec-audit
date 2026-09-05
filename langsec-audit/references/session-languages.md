# Session languages

Read this during Step 4. Handling input involves two languages, not one: the language
of individual messages, and the language of *sequences* of messages. LANGSEC applies to
both, and the second is almost always the less specified of the two — formats routinely
ship an EBNF or ASN.1 module for the message and nothing at all for the session.

This generalizes past network protocols. Any interface whose set of acceptable inputs
depends on history has a session language: a chunked file format whose later chunks are
interpreted according to earlier ones, an object with an initialize/use/destroy
lifecycle, a consent or confirmation flow, a transaction protocol, a streaming decoder.
Use-after-free is a session-language violation with better branding.

## The session language is usually regular

This is the good news, and the audit should say so when it is true: a protocol state
machine is a finite automaton, so unlike most message formats, the session language can be
recognized exactly. Equivalence of finite automata is decidable — standard automata theory
rather than anything the langsec literature had to establish — so two implementations can
be mechanically compared. When a codebase does not exploit that, it
is leaving the one tractable part of the problem on the table.

## Input-enabledness is where the bugs are

A message sequence chart specifies one happy flow. A state machine diagram in a
specification usually specifies a few. Neither is the session language, because a real
implementation is **input-enabled**: in every state, every message may arrive, including
messages that are unexpected, out of order, repeated, or from a later phase. The session
language is the *total* function from (state, message) to behavior, and the flaws live
in the cells nobody thought about.

The concrete audit action is to build that matrix. For each state, for each message type
the parser can produce, record what happens. Reaching for "the spec doesn't say" is the
finding: the implementation does something, and if nobody chose it, an attacker did.

Prose specifications make this hard on purpose. RFC 4253's rule about what may be sent
between `SSH_MSG_KEXINIT` and `SSH_MSG_NEWKEYS` is a list of permitted ranges with
carve-outs, followed elsewhere by a blanket instruction to answer unrecognized messages
with `SSH_MSG_UNIMPLEMENTED` and otherwise ignore them. Reconstructing an automaton from
that is a research task, and every implementer does it independently. Note also that
"otherwise ignore" is an accept-more rule, so it is a differential generator in the
sense of `differentials.md`.

## The happy flow is all you will be given

Both sources of truth cover the same narrow part of the language. Specifications document
the happy flow; captured traffic contains the happy flow. When Tse and Johnson ran real
SSH, SMB, IMAP, HTTP and SMTP sessions through a TCP session parser built from RFC 793,
what the captures exercised was the transitions that are supposed to work. A test suite
built from pcaps measures completeness and says nothing about soundness, and soundness is
the property under attack. The sequences that test it are the ones nobody sends: a message
repeated, two phases interleaved, a message from a later phase arriving first, anything at
all after teardown.

Check the specification's diagram against the specification's prose too, because they
routinely disagree and the prose is the one implementations follow. RFC 793's ASCII state
machine omits the transitions to CLOSED on an in-window RST that the surrounding text
requires, and it does not show the three-message FIN-ACK / FIN-ACK / ACK teardown that
real stacks perform and that Tse and Johnson had to add a transition for. An
implementation diffed against the picture produces false findings in both directions.

## Where the state machine actually lives in the code

Look for it in this order, and record which you found:

Poll, de Ruiter and Schubert name the first, third and fifth of these; the second is from
the companion talk, and boolean flags are this skill's own addition.

1. **An explicit automaton**: an enum of states, a transition table, and a single place
   where the current state is consulted before dispatch. Rare, and the thing to recommend.
2. **A dispatch table reinstalled per phase.** OpenSSH's `dispatch_fn *dispatch[255]`,
   rebuilt by `dispatch_set` calls as the connection advances, is the canonical example.
   The state is real but implicit: it is encoded in *which handlers are currently
   installed*, so the automaton exists only as the history of calls that mutated the
   table. Reading the state machine off this requires tracing every `dispatch_set` site.
3. **The program counter.** `receiveA(); sendB(); receiveC(); sendD();` — the state is the
   point of execution and the automaton is the control-flow graph. Common in clients, in
   anything written straight from a message sequence chart, and in anything with a
   blocking read per step. The state is at least always consistent, which puts it above
   the two below, but it is the hardest form to check for input-enabledness: "what if a
   different message arrives here" has to be asked separately at every receive site, and
   the usual answer is an exception unwinding to a handler that has no idea which phase it
   was in.
4. **Boolean flags.** `handshake_done`, `authenticated`, `ctx->flags |= GOT_HELLO`. Every
   flag doubles the state space, most combinations are unreachable in intent and reachable
   in fact, and no single place decides whether a message is permitted. This is shotgun
   parsing at the session level, and it should be reported with the same language Step 3
   uses for the message level.
5. **Nothing at all.** Handlers run whenever their message arrives. MIDPSSH shipped this
   way. If the audit finds no state check on the path from dispatch to handler, that is
   the finding, ahead of anything about the individual handlers.

## One grammar per receiving state

The default arrangement is one recognizer for the message language plus a state check
somewhere after it. Anantharaman, Locasto, Ciocarlie and Lindqvist invert that: **select
the recognizer by state**, so each state has its own grammar and a message that is not
permitted now is not merely rejected — it is not in the language being recognized at all.

The corpus does not otherwise carry this idea, and it is worth reaching for because of
what it does to the input-enabledness matrix above. Where there is one grammar and a state
check, every cell of the matrix is a check somebody has to remember to write. Where there
is a grammar per state, the cells the specification does not cover are *parse failures*
rather than unguarded paths, and the matrix becomes a property of the grammar set rather
than of the handler code.

Two things travel with it. Their design advice — **delete states by making optional
features mandatory** — is the session-level version of weakening the language, and it is
unusually actionable because optionality is what multiplies the reachable state count. And
their calibration is worth quoting whenever someone reports a clean fuzzing run: fuzzing a
recognizer with strings drawn from its own grammar tests **completeness and never
soundness**. It tells you the parser accepts what it should. It cannot tell you what else
it accepts.

Their clients are small — XMPP and MQTT, under a hundred lines each — so treat this as a
design recommendation with a demonstrated instance rather than as a technique proven at
scale.

## Negotiated parameters are session state

That same TCP session parser passed cleanly on IMAP and HTTP captures and failed partway
through every SSH and SMB one. Nothing was malformed. Both endpoints had agreed the window
scale option during the handshake, and the parser's in-window test compared against the
unscaled window, so from the eighth packet on it rejected valid data as out of window. A
value settled back in the three-step handshake changed the meaning of a field in every
message after it, and the parser's notion of state did not carry it — which is why the
failure surfaced at the eighth packet rather than at the option exchange.

Generalize the shape, because it appears wherever there is a handshake: negotiated
versions, cipher and compression suites, TLS extensions, HTTP/2 settings and header table
sizes, content codings, charsets, capability flags, agreed window and frame sizes. Each is
a value settled early that later messages are interpreted against, which makes it part of
the state as surely as the phase is. This is context-sensitivity — see
`context-sensitivity.md` — with the distance measured in messages rather than bytes.

The audit action: enumerate what the handshake can agree, and for each item find the state
field that records it and the later checks that read it. A check consulting a default
where it should consult the negotiated value is wrong in both directions, accepting what
it should reject on some sessions and rejecting what it should accept on others. It is
wrong only on the sessions where the option is in use, which is exactly why it survives
testing.

## Effects committed before the verdict

The symptom this file has been calling "state set but not cleared on error" has a sharper
form, and `ntpd`'s `receive()` is the worked example. Van Gundy's account of the NTP
vulnerabilities is that the function performs authentication, and *along the way* commits
effects — counters, peer state, timers — before the authentication result is known. The
bug is not a missing reset on the error path. It is that there is no point in the function
before which nothing has happened.

Two shapes to look for, both from that codebase:

- **An authentication-result enum that mixes verdicts with message kinds.** The crypto-NAK
  CVE turns on a value that is simultaneously "authentication failed" and "this was a
  particular kind of packet", so a switch handling the second meaning silently accepts the
  first.
- **A per-mode exception table that inverts the default.** Where a protocol has modes and
  a table records which checks each mode skips, the default is decided per row and no
  single place states the policy. Read the table, not the code around it.

The audit question generalizes past NTP: **for the handler under review, what has already
happened by the time the verdict is computed?** Not what is cleaned up afterwards.

## Can this parser be written as `f(buffer, length)`?

Zheng, Xie and Zhang use this as a diagnostic and its *failure* is the finding. A message
parser that genuinely needs nothing but a buffer and a length has no session state. One
that needs a connection object, a mode flag, a negotiated parameter or a previous message
has session state, and everything in this file applies to it whether or not anybody has
drawn a state machine.

It is a fast first pass over a codebase: read the signatures. Every extra parameter
carrying history is a piece of the session language that lives in an argument list rather
than in an automaton.

## Flaw classes to check for by name

- **Message accepted early**, before the state that should precede it — the TLS
  early-CCS and skipped-ServerKeyExchange families come from this.
- **Message accepted late**, after the phase it belongs to has ended.
- **Message accepted twice**, where the second occurrence resets, downgrades, or
  re-derives something the first established.
- **A sequence that bypasses a step** that was meant to be mandatory. The e.dentifier2
  internet-banking device could be driven through a sequence of USB commands that
  skipped the user's physical OK press: every individual message was well-formed and
  the session was not.
- **State set but not cleared on error.** A failed handshake that leaves
  `authenticated` set, or a partially advanced phase after a rejected message. Error
  paths are the usual route into states the design never contemplated; see
  `weird-machines.md`.
- **State machine differing between peer roles**, or between the fast path and a
  resumption or renegotiation path, which is a differential in the sense of
  `differentials.md` with sequences rather than byte strings as its inputs.

Calibrate the consequence when writing these up. Across bank cards, e-passports, SSH, TLS
and an internet-banking token, Poll, de Ruiter and Schubert *conjecture* — their word —
that session-machine flaws let an attacker *skip* a step, while programmable weird
machines come from the message-format side; they add that they have never encountered one
arising from a protocol state machine. Treat it as the open question `weird-machines.md`
also records it as, not as a settled result. So report a session finding as the step it
skips and the guarantee that step was carrying, and reach for weird-machine language only
if Step 6's three ingredients are genuinely present at session level.

**Nothing binds a request to the response that authorized it.** Cross-site request forgery
is a session-language flaw and reads much better as one than as a web-specific hazard: the
server's automaton accepts a state-changing message without requiring evidence that the
sender saw the message that granted the right to send it. The general shape is a
transition whose precondition is "the peer has been told X" and whose implementation
checks only "the peer is authenticated". Look for it wherever a protocol has a challenge
and a response and the response carries nothing derived from the challenge.

## The observer's automaton is not the endpoint's

Anything validating a conversation it is not a party to — an IDS, a firewall, a
protocol-aware proxy, a capture-based validator, a load balancer tracking connection state
— runs a different automaton from either endpoint, and the difference is structural rather
than a defect. A TCP session parser written as an omniscient observer has to collapse
SYN-SENT and SYN-RCVD into one state, because an observer does not have a side; it loses
the transitions endpoints make for reasons that never reach the wire, such as a local
close or entering LISTEN; and it needs transitions the endpoints' own diagram does not
draw.

Every one of those differences is a set of message sequences the observer and the endpoint
classify differently, which is the mechanism behind the whole history of intrusion
detection evasion. It is the same argument as `differentials.md`'s section on fixing a
differential with a monitor, reached from the state machine side. So when the audit finds
a component judging a session from outside, the finding is not that its state machine has
bugs. It is that the component is solving a different problem from the endpoints, and the
report should name the sequences on which the two disagree.

## Extracting the machine

The state machine can be recovered from a running implementation by black-box state
machine learning — the L\* algorithm as implemented in LearnLib, sometimes called
protocol state fuzzing. It needs a harness that can send the protocol's messages, a
reset, and deterministic behavior. Recommend it when the implementation is testable and
the specification is prose.

It works because the implementation answers the queries, which is the whole difference
between this and the tempting alternative of mining a session grammar out of a corpus of
captured conversations — that one cannot recover the language at all, for reasons that are
a theorem rather than a tooling gap; `grammar-inference.md` has it, and has what a corpus
is legitimately good for. Where a model already exists, the complementary technique is
model-based testing, or stateful fuzzing: fire sequences at the implementation and compare
the responses against the model's predictions. Peach and SNOOZE do this generically, and
it has been aimed at SIP, 802.11 and GSM stacks.

Two caveats to state in any recommendation. The inferred machine is an approximation,
and it is only as good as the input alphabet: messages you cannot send are transitions
you cannot discover. And it finds flaws in program logic, not deliberately hidden
behavior, since a backdoor triggered by a message outside the alphabet is invisible to
it.

What makes it worth the effort is the comparison afterwards. A learned machine can be
diffed against the specification, against a previous release, and against another
implementation of the same protocol — the last being a session-level differential test,
and historically a productive one. Learned TLS machines have ranged from small and
readable to sprawling, and complexity itself is a reportable finding: a state machine
nobody can hold in their head is one nobody has checked.

## The structural fix

One explicit, total automaton, in one place, consulted before any handler runs. The
handler receives a validated message *and* the current state, and cannot be reached in a
state that does not permit it. Rejection terminates the session rather than ignoring the
message, except where the specification requires ignoring — in which case say so and
note the accept-more consequence.

For the transitions themselves, the shape worth recommending splits each one into a list
of pure **tests** over (current state, message) and a list of **effects** on the state,
with no effect running unless every test passed. That is Rule 2 at the session level
written as code structure: a transition's accept condition can be read, reviewed and
tested without reading its state updates, and the state updates cannot run on a message
the tests did not accept. Tse and Johnson's TCP session parser is the worked example, and
two things fall out of the shape. The test list stays a flat conjunction, so it lines up
against the specification's prose conditions and can be diffed against them clause by
clause — at the cost of needing both `hasSynFlag` and `hasNoSynFlag` as separate
predicates, which is the honest price of keeping negation out of the list. And adding a
transition the specification forgot becomes appending to a list rather than editing
control flow, which is what makes the missing teardown above a small change instead of an
argument.

Be honest in the report about the costs, because they are why this is rare: a complete
input-enabled state machine is genuinely messy to write down, and state handling
interleaves with the rest of the message processing in a way that resists generation from
a specification. That is this skill's assessment of the practice, not a result borrowed
from either source below — Tse and Johnson argue the contrary case for their own
framework. The recommendation is still the automaton, but an audit that
pretends this is free will be ignored.

## Sources

- P. Anantharaman, M. Locasto, G. F. Ciocarlie, U. Lindqvist. Building Hardened
  Internet-of-Things Clients with Language-theoretic Security. LangSec / IEEE SPW 2017 —
  one grammar per receiving state, deleting states by making optional features mandatory,
  and the calibration that fuzzing a recognizer from its own grammar tests completeness
  and never soundness. Their clients are under a hundred lines each.
- M. Van Gundy. Complex Paths and Derelict Sentinels: software engineering underpinnings
  of recent NTP vulnerabilities. LangSec Workshop 2016 (slides) — `ntpd`'s `receive()`
  committing effects before the authentication verdict, the crypto-NAK enum mixing
  verdicts with message kinds, and the per-mode exception table that inverts the default.
- M. Zheng, D. Xie, X. Zhang. Large Language Models for Validating Network Protocol
  Parsers. LangSec / IEEE SPW 2025 — the `f(buffer, length)` diagnostic, whose failure
  indicates session state.
- N. W. Filardo. Research Report: Mitigating LangSec Problems With Capabilities. LangSec /
  IEEE SPW 2016 — CSRF as a transition accepted without evidence that the sender saw the
  message granting the right to send it.

- E. Poll, J. de Ruiter, A. Schubert. Protocol State Machines and Session Languages:
  Specification, Implementation, and Security Flaws. LangSec / IEEE SPW 2015 — the session
  language as a finite automaton, input-enabledness, three of the five places a state
  machine lives in code — an explicit state variable, the program point, and nothing at
  all — the flaw classes and the e.dentifier2 skipped-button case, the *conjecture* that
  session flaws let an attacker skip a step rather than program a machine, and L*/LearnLib
  protocol state fuzzing with its Peach and SNOOZE model-based counterparts. The companion
  talk supplies OpenSSH's `dispatch[255]` and MIDPSSH; boolean flags are this skill's own.
- K. S. Tse, P. C. Johnson. A Framework for Validating Session Protocols. LangSec / IEEE
  SPW 2017 — the captures that exercised only the working transitions, RFC 793's diagram
  disagreeing with its own prose, the window-scale negotiation the parser's state did not
  carry, the omniscient observer's collapsed states, and the tests-and-effects transition
  shape with its `hasSynFlag`/`hasNoSynFlag` cost.
- RFC 793 — the ASCII state machine that omits transitions its own surrounding prose
  requires.
- RFC 4253 — the KEXINIT/NEWKEYS message-range rule and the blanket
  SSH_MSG_UNIMPLEMENTED instruction.
