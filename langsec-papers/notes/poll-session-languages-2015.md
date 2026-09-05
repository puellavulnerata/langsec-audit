# poll-session-languages-2015

## What it is

Poll, de Ruiter and Schubert's LangSec/SPW 2015 overview of the Nijmegen group's decade of
protocol state machine work. Its thesis is that an input language has two levels — a
language of messages and a language of *sessions*, meaning sequences of messages — and
that LangSec's argument for rigorous specification applies to the second as much as the
first. Eight short sections cover what a session language is, how implementations track
session state, how specifications fail to write it down, how flawed implementations break
security, model-based testing as stateful fuzzing, and L\* state machine inference. It
reports no new experiment; it synthesizes results the group published elsewhere on
smartcards, EMV bank cards, e-passports, feature-phone midlets, a USB internet-banking
token, SSH and TLS, and states a research direction. This is the paper
`session-languages.md` is largely built from.

## Claims and figures

**Session languages (Section II).** Even when the session language is effectively a single
fixed sequence, an implementation must cope with two kinds of deviation: errors in an
individual message, such as a bad MAC, and errors in the order of messages. The common
handling pattern is that some errors abort the session and others are ignored, silently or
with a warning; any error in a security protocol's critical phase, such as key
negotiation, should abort and restart, because those protocols are fragile and a small
deviation can destroy the guarantees entirely.

Protocols also contain correct messages insertable at any stage. The paper names three:
TLS's HEARTBEAT, sendable at any time when no handshake is in progress; SSH_MSG_IGNORE,
which may arrive at any moment, must always be ignored, and exists for traffic padding
against traffic analysis; and SSH_MSG_DEBUG.

Order restrictions arise wherever there is access control — a smartcard performs a
security-critical operation only after receiving the correct PIN, and then only once. Many
security requirements are expressible as constraints on message order in temporal logic,
and Schneider proposed state machines as the general framework for the policies
enforceable by runtime monitoring.

**Implementing (Section III).** An individual message can be handled in two clean stages,
parse then process the parse tree. A session cannot: it has to be handled incrementally,
one message at a time, because you cannot wait for the session to complete and then feed
the whole string to a parser for the session language. Generating code from a
session-language specification yields a skeleton that still has to be refined manually.

Three implementation shapes are given by name: an explicit state variable, tested in a
`step()` procedure; the program point itself, as in `receiveA(); sendB(); receiveC();
sendD();`, where the automaton is the control-flow graph; and OpenSSH's global array of
256 function pointers, indexed by the packet-type byte and rewritten at various stages,
which the authors call an efficient state machine and a clever use of function pointers
whose behaviour is far from trivial to understand from the code.

The paper's own OpenSSH security code review confirmed that OpenSSH follows the RFCs, and
records the method: first draw protocol state diagrams from the RFCs, then read the source
with those diagrams as a reference. "We could not contemplate checking the correctness of
an implementation like OpenSSH without drawing the protocol state machines."

**Specification (Section IV).** Session languages are commonly specified in prose. Message
flow diagrams and message sequence charts appear only as examples, abstract away payloads,
and cover only the happy flow. Specifications are meticulous about naming and numbering
message *types* and usually introduce no names at all for protocol *states*; the paper
recommends naming states or phases, and notes those names can be used as constants in the
program code. Recovering SSH's state machine, which is absent from RFCs 4250–4254, took
the authors several days, and they observe that everyone implementing SSH repeats that
work independently.

Input-enabledness is stated here: a robust implementation should handle any sequence of
inputs, so for every state the machine should specify what happens for every possible
input. Drawing all those transitions quickly becomes very messy, and the paper offers
three mitigations — merge transitions sharing a source and destination; omit the abort and
ignore transitions from the diagram and give them in prose; or use Harel StateCharts
nested states so that a common error transition out of a set of states is drawn once.

Figure 1 is the automatically inferred machine of a bank-card payment application, in
three versions: raw, transitions merged where source, destination and response agree, and
all same-source-same-destination transitions merged into one arrow labelled "Other." It
has many self-loops and many transitions back to the second state from the top, which is
effectively the start of a session. The caption makes the operational point: in the fully
merged bottom image it is *easy to check* that PIN verification, in the VERIFY branch,
precedes the security-critical GENERATE AC 1st TC branch. Merging is what makes an
ordering property checkable by eye.

**How things can go wrong (Section V).** Consequences listed: incompatibility between
implementations; denial of service where a strange sequence crashes an implementation;
broken cryptographic guarantees; a bypassed security check; and — where a protocol is
built from sub-protocols, as it usually is — unwanted feature interaction between
sub-protocols caused by messages arriving in the wrong order.

Two flawed implementations are described. An SSH client contained no implementation of a
protocol state machine whatsoever, so the user could be asked for a username and password
before any session key had been established; the programmers had carefully followed the
specs for individual messages and forgotten to check order at all, and it worked fine
against any compliant server, so the extra exploitable behaviour would never show up in
normal use. (The paper cites Poll and Schubert, WITS 2007, and does not name the product;
the companion deck names MIDPSSH.) And the e.dentifier2, a USB-connected smartcard reader
for internet banking at one of the largest banks in the Netherlands, had one transition
that should not have been present, letting a non-standard sequence of USB commands bypass
the user pressing OK. The paper stresses that this was a commercial product presumably
subjected to thorough security review, and that it left millions of customers with a
flawed and unpatchable device.

Fingerprinting: analysis of e-passports from ten different countries showed the
nationality could be determined from the error messages returned in abnormal sessions, in
a protocol specifically designed not to leak information. A comment hidden in one of the
ICAO specification documents does prescribe a standard error message for incorrect inputs,
but it is not very clear and had apparently been overlooked in virtually every
implementation examined.

The weird-machine claim is stated as a **conjecture**, not a finding: bugs in a protocol
state machine are *less likely* to produce a programmable weird machine than bugs in
message-format handling, with the parenthetical "(Indeed, we have never encountered any.)"
The intuition given is that state machine bugs let an attacker skip a security-critical
step, while message-parsing bugs expose variety an attacker can try to program with
crafted input.

**Stateful fuzzing (Section VI).** Model-based testing against a state machine model —
fire sequences, compare responses against the model's predictions — is essentially a
stateful form of fuzzing, the stage after field-level protocol fuzzing. Peach and SNOOZE
support it generically; it has been used on SIP in VoIP, on IEEE 802.11 wireless, and to a
limited extent on GSM phones. The authors used it for compliance testing of e-passports
against diagrams built from the ICAO specifications.

**Extracting specifications (Section VII).** L\* (Angluin 1987), as implemented in
LearnLib or Tomte. All that is needed is a test harness that can fire the protocol's
message types and record responses; the message set should cover the different types
occurring in the protocol. The cost figure is worth carrying: the EMV bank-card harness is
**300 lines of code**; TLS is considerably more work; and a harness is built once per
protocol and then reused across every implementation of it, which is what makes it worth
building for important standard protocols.

Results, with their populations:

- **Bank cards.** A surprising variety in implementations, and **no exploitable security
  flaws**.
- **e.dentifier2.** Learned with a Lego robot operating the keyboard, before and after the
  fix; the restricted-alphabet models in Figure 2 exhibit the flaw and confirm the repair.
  Figure 3, the same device learned with a larger input alphabet, is explicitly "not meant
  to be readable" and included to illustrate the complexity — "worrying – or, from the
  attacker's point of view, promising." The device only has to ask for a PIN, display
  data, ask for OK or CANCEL, and get the card to sign if and only if OK was pressed; the
  authors see no reason for the complexity, and since it is closed source running a
  proprietary secret protocol they can only guess whether it is deliberate, a sloppy
  specification, or a sloppy implementation.
- **TCP.** Fiterau-Brostean et al. learned TCP fragments and found differences between
  Windows 8 and Ubuntu Linux usable for fingerprinting, similar to those `nmap` uses.
- **TLS.** Eight server implementations — GnuTLS 3.3.8, PolarSSL 1.3.8, Java Secure Socket
  Extension 1.8.0, OpenSSL 1.0.1, MiTLS 0.1.3, RSA BSafe C 4.0.4, NSS 3.17.1, RSA BSafe
  Java 6.1.1. **All eight implement a different state machine.** Most have more states
  than expected and behaviour that seems unnecessary. For **three of the eight** — GnuTLS,
  JSSE and OpenSSL — the spurious behaviour raises new security concerns. OpenSSL's
  inferred diagram also exhibited CVE-2014-0224, present since OpenSSL's first release;
  JSSE's flaw is CVE-2014-6593.

The GnuTLS case is worth having in full because it is the cleanest instance of an
always-permitted message with a state side effect: a HeartbeatRequest sent *during* the
TLS handshake has the unwanted side effect of clearing the buffer that stores the
handshake messages, corrupting the MAC that client and server exchange at the end of the
handshake to prove they saw the same messages. Not an exploit in itself, but it weakens
the integrity guarantee, and an attacker might use it to bypass the check. The paper's
general position on such cases: even where spurious behaviour turns out harmless it should
not be there, if only to avoid the work of assessing its security impact.

The stated limitation of inference, in the same section: the models obtained are only
guaranteed to be an *abstraction* of the implementation, so without reading the code you
cannot exclude additional undetected behaviour, and a well-hidden backdoor or Easter egg
will not be found — though in the authors' experience many flaws in program logic will be.

**Conclusions (Section VIII).** The slogan is "No more prose specifications of protocol
state machines!" If the full machine is large, give separate machines for sub-protocols;
name the states; and where prose is the only option for the non-happy flows, put it all in
one place rather than in sentences scattered through long documents. The category's size
is left open: "How large and important this category of security flaws is remains to be
seen." The paper endorses deprecating Postel's Law, citing Geer and the Postel patch. The
authors note their original motivation was formal verification and provably correct code
generation, and that they now expect protocol state machines to be more useful simply as a
convenient specification formalism.

## Generalizes

- The two-level input language, and the observation that the session level is the less
  specified of the two.
- That session handling is necessarily incremental, so Rule 2 at session level can only be
  per-message-in-state, never "recognize the whole session first."
- Input-enabledness, and the (state, message) matrix as the object to build.
- The taxonomy of where session state lives: explicit variable, program point, dispatch
  table, nowhere.
- Named states as both a specification deliverable and a code artifact.
- Merging transitions to make an ordering property checkable — a reporting technique for
  any learned or hand-drawn machine, not just for smartcards.
- The always-permitted message with a state side effect, as a flaw class distinct from
  early, late, repeated or skipped messages.
- Feature interaction between sub-protocols driven by message ordering.
- Behavioural fingerprinting from responses to inputs the specification does not cover.
- L\*, model-based testing, and the harness-per-protocol economics.
- The honest limits of inference: abstraction, alphabet-bounded, blind to deliberate
  backdoors.

## Specific

- OpenSSH's 256-entry function-pointer array and the RFC 4250–4254 numbering.
- The EMV and ICAO specifics, including the 300-line EMV harness and the overlooked ICAO
  error-message comment.
- The eight TLS implementations and their version numbers; the two CVEs.
- The e.dentifier2's four required functions, its unpatchability, and the Lego robot.
- The bank-card outcome — variety without exploitable flaws — is a statement about EMV
  card applets circa 2013 and transfers to nothing else.

## Audit actions

Things this paper supports that the tree does not currently carry:

- **Draw the specification's state machine before reading the code, and budget for it.**
  The paper's OpenSSH review is the worked instance, and its cost is stated: several days
  across five RFCs for a machine the RFCs do not contain. An audit that reports "the
  implementation matches the spec" without having built that diagram is asserting
  something it did not check.
- **Check every message the specification permits at any time for state side effects.**
  TLS HEARTBEAT, SSH_MSG_IGNORE and SSH_MSG_DEBUG are the named examples, and GnuTLS is
  the bug: an always-legal message that clears the handshake transcript buffer and so
  corrupts the MAC comparing what the two peers saw. The grep is for the handler of any
  ignore/debug/keepalive/heartbeat/no-op message, and the question is what it touches.
- **Ask whether the protocol is built from sub-protocols, and what a message from one can
  do while another is running.** The paper names feature interaction between sub-protocols
  as a distinct consequence of ordering flaws; nothing in the tree currently asks for it.
- **Ask whether the specification names its protocol states, and whether those names
  appear as constants in the code.** A specification meticulous about message-type
  numbering and silent about state names is a specification that pushed the state machine
  onto every implementer, and the absence is cheap to check and cheap to fix.
- **Report a learned or drawn machine in merged form.** Merging transitions that share a
  source, destination and response — Figure 1's bottom image — is what turns an unreadable
  diagram into one where "PIN verification precedes the security-critical operation" can
  be checked by eye. This belongs with `reporting.md`'s guidance as much as with Step 4.
- **Ask why a state machine is as complex as it is, and record the answer as a finding
  when there isn't one.** The e.dentifier2 discussion is the model: enumerate the
  functions the component actually has to perform, compare against the machine's size, and
  where the gap is large say so without needing to name an exploit.
- **Recommend the harness, not just the technique, and price it.** 300 lines for EMV, more
  for TLS, built once per protocol and reused across implementations and releases. That
  turns "recommend state machine learning" into a recommendation with a cost attached.
- **Where prose is unavoidable for the non-happy flows, require it in one place.** A
  concrete, cheap specification recommendation the tree does not make.

## Rules

Rule 2 at the session level, which is Step 4's whole subject, and specifically its
incremental form. Rule 3 secondarily: eight TLS implementations with eight different state
machines is a session-level differential result, and the e-passport and TCP fingerprinting
are differentials used as identity. Rule 1 appears negatively — the paper's conjecture is
that session-machine flaws generally do *not* hand the attacker computation.

## Limits

- **The weird-machine claim is a conjecture, and the authors say so.** The supporting
  evidence is an absence of observation across their own case studies, not a measurement.
  Any prose resting on it must not call it a finding.
- **No base rate.** "How large and important this category of security flaws is remains to
  be seen" is the paper's own conclusion. It supports no claim about how common session
  flaws are.
- **The populations are session-heavy endpoint implementations**: smartcard applets, a USB
  banking token, e-passports, SSH and TLS clients and servers, TCP stacks. Nothing here
  supports a claim about file formats or stateless request handling.
- **Bank cards produced variety and no exploitable flaws.** The differential observation
  is the result; there is no vulnerability count.
- **Inferred models are abstractions.** Bounded by the input alphabet, unable to exclude
  undetected behaviour without the code, and blind to a backdoor triggered by a message
  outside the alphabet.
- **No new experiment.** Every figure above is either a pointer to a separately published
  result of the group's or a qualitative observation. The eight TLS machines are de
  Ruiter's thesis work; the passport fingerprinting is Richter, Mostowski and Poll 2008;
  the TCP learning is Fiterau-Brostean et al.
- **One identification in the paper should not be reused.** It attaches the FREAK nickname
  to CVE-2014-6593, the JSSE state machine flaw. FREAK is normally recorded against the
  export-RSA downgrade, CVE-2015-0204. The tree does not currently repeat the paper's
  version and should not adopt it without checking.
- The paper argues that generating a session-language implementation from a specification
  produces a skeleton needing manual refinement, so it does not support a "generate the
  state machine" recommendation the way the message level supports "generate the parser."

## Existing coverage

Heavily drawn on. `session-languages.md` is built from this paper — its `## Sources`
credits it with the finite-automaton framing, input-enabledness, the five places a state
machine lives, the flaw classes, the e.dentifier2 case, the skip-a-step calibration, and
L\*/LearnLib with Peach and SNOOZE. `differentials.md` cites it for disagreement as
identity. `weird-machines.md` cites it for the open question about session-level weird
machines. `SKILL.md` Step 4's four questions are this material in operational form, and
its "dispatch table reinstalled per phase" is the OpenSSH exhibit.

Auditing the prose against the paper, claim by claim:

- **`session-languages.md` 14–20**, "a protocol state machine is a finite automaton, so …
  its equivalence to a specification is decidable, and two implementations can be
  mechanically compared", and the matching `## Sources` line — **not found in this
  source** for the decidability wording. Section IV says session languages can be
  described by finite state machines, grammars, or regular expressions, and Sections
  VI–VII rely on comparing machines, but the paper nowhere states that equivalence is
  decidable. The claim is true as automata theory and does not come from Poll. Either drop
  the attribution or move it to a source that argues it; `grammar-classification.md`'s
  ladder table already has the fact.
- **`session-languages.md` 22–33**, input-enabledness — **supported** (Section IV, "Beyond
  the happy flow(s)"). The corpus's "a real implementation *is* input-enabled" hardens the
  paper's "a robust implementation should be able to handle any sequence of inputs", but
  the paper's surrounding argument that implementations must cope with order errors
  whether or not anyone designed for it carries it. "The total function from (state,
  message) to behavior" is corpus vocabulary and is fine as such.
- **`session-languages.md` 65–87**, the five places a state machine lives, and the `##
  Sources` line crediting the paper with them — **overstated**. Section III gives three:
  an explicit state variable, the program point, and OpenSSH's function-pointer array.
  Section V adds the fourth, no state machine at all. **Boolean flags are not in this
  paper**; that category is the corpus's own, and it is a good one. Proposed fix: credit
  the paper with four and mark the boolean-flag case as the corpus's addition, or drop the
  count from the Sources line.
- **`session-languages.md` 85–86**, "MIDPSSH shipped this way" — **not found in this
  source**. The paper describes the SSH client without naming it and cites Poll and
  Schubert WITS 2007. The name is in the companion deck
  (`poll-session-languages-slides-2015`), which is not in `session-languages.md`'s
  Sources. Add the deck, or attribute to WITS 2007.
- **`session-languages.md` 68–69**, `dispatch_fn *dispatch[255]` — the paper says a global
  array with **256** function pointers; the `[255]` spelling and `dispatch_set` come from
  the deck's screenshot of openssh source. Both are accurate to their own source; the
  citation should point at the deck for the identifier-level detail.
- **`session-languages.md` 35–41**, the RFC 4253 KEXINIT/NEWKEYS rule — **not found in
  this source**, though correctly attributed to the RFC rather than to Poll. The paper
  says only that SSH's state machine is absent from RFCs 4250–4254; the quoted rule is the
  deck's exhibit. No correction needed, but a phase-3 editor adding "as Poll et al. note"
  here would be wrong.
- **`session-languages.md` 113–121**, the flaw classes, and the e.dentifier2 skipped-OK
  case — **supported** (Section V), including the TLS early-CCS family via CVE-2014-0224.
- **`session-languages.md` 130–136**, "Poll and de Ruiter's **finding** is that
  session-machine flaws let an attacker *skip* a step … they report never having
  encountered one" — **overstated in one word and supported in the rest**. Section V says
  "We conjecture that …" and "Intuitively, …"; the never-encountered-any parenthetical is
  exactly right. Proposed replacement: "Poll, de Ruiter and Schubert's *conjecture*, with
  the supporting observation that across bank cards, e-passports, SSH, TLS and an
  internet-banking token they had never encountered one." The calibration the passage
  draws from it — do not reach for weird-machine language without Step 6's three
  ingredients — is if anything strengthened by saying it is a conjecture. The same passage
  names two of the paper's three authors; Schubert is dropped here and present in the `##
  Sources` entry.
- **`session-languages.md` 158–162 and 173–177**, L\* with its two caveats — **supported**
  (Section VII), except that the paper names **Tomte** alongside LearnLib and the corpus
  names only LearnLib, and the harness requirements the corpus lists (a reset,
  deterministic behavior) are standard L\* practice rather than anything the paper states.
- **`session-languages.md` 168–171**, Peach, SNOOZE, SIP, 802.11 and GSM — **supported**
  (Section VI), including the paper's own "to a limited extent" on GSM, which the corpus
  drops without harm.
- **`session-languages.md` 182–184**, learned TLS machines ranging from readable to
  sprawling — **supported** (Section VII), and understated: the paper's numbers, eight
  implementations with eight distinct machines and three raising security concerns, are
  more citable than the qualitative range and are currently nowhere in the tree.
- **`session-languages.md` 207–211**, the honest costs — **supported** (Sections III, IV
  and VI).
- **`differentials.md` 277–282**, e-passport nationality from abnormal-session error
  responses, `nmap`, and inference reproducing the distinguishers — **supported** (Section
  V and Section VII), with the note that the passport result is Richter, Mostowski and
  Poll 2008 and the TCP result Fiterau-Brostean et al., both cited by this paper rather
  than produced in it. The corpus's "state machine inference has since reproduced the
  distinguishers independently" matches the paper's "the differences found are similar to
  those used by tools such as nmap."
- **`weird-machines.md`** `## Sources`, "the open question of whether session-language
  flaws give rise to weird machines, left open here because that work reports never having
  met one" — **supported**, and the most accurate rendering of the conjecture anywhere in
  the tree. `session-languages.md` 130–136 should be brought into line with it.
