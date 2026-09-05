# vangundy-ntp-2016

## What it is

Matthew Van Gundy (Cisco Advanced Security Initiatives Group), "Complex Paths and
Derelict Sentinels: software engineering underpinnings of recent NTP vulnerabilities,"
LangSec/SPW 2016. Eight slides; the last is an untitled "Refclock spoofing" diagram whose
content is an image and is not recoverable from the PDF. The deck walks ntpd's
packet-consistency checks as implemented and shows that two structural properties of that
code — a receive routine whose tests and state updates are interleaved, and an
authentication-result enumeration read through a per-mode exception table — produced
CVE-2015-7871. The title names both: a complex path is a validation decision spread
across a branch chain that also mutates state, and a derelict sentinel is a check that
exists, is correct, and is not on the path some input takes.

## Claims and figures

- Deployment shape (slide 3, credited to Sharon Goldberg and Aanchal Malhotra): every NTP
  host is both a client and a server, so an ordinary laptop answers queries from the
  public Internet.
- Off-path defence (slide 4). NTP has no source-port randomization. What stops off-path
  impersonation is TEST2, which drops a response unless the query's T3 equals the
  response's T1; the transmit timestamp carries roughly 32 bits of entropy, and the deck
  likens the mechanism to TCP sequence-number randomization.
- The `receive()` pseudocode (slide 5) is the substance. It is a chain of `if`/`elif` over
  a `flash` bitmask, three session variables `org`, `xmt` and `rec`, and two mode flags
  `broadcast` and `interleave`. Three properties are visible in it:
  - `elif broadcast == True: pass  # skip further tests`. A mode flag routes past the
    anti-spoofing tests entirely.
  - The interleaved mode is entered from inside a failure branch: after `flash |= test2`,
    if `rec != 0 and pkt.T1 == rec` the code sets `interleave = True` and returns. A
    packet that failed a test changes the mode the next packet is judged in.
  - `rec = pkt.receive_time()` and `org = pkt.T3` execute before `if flash == True:
    return`. State is committed for packets the same routine is about to reject, and the
    state committed is exactly what the next TEST2 compares against.
- Crypto-NAK (slides 6-7). The deck quotes the specification: "Ephemeral associations are
  mobilized upon the arrival of a packet and are demobilized upon error or timeout."
  Authentication errors elicit a crypto-NAK response; the crypto-NAK is handled late,
  during the other packet-consistency checks; and authentication state is one of
  {NONE, OK, ERROR, CRYPTO}. A crypto-NAK packet is one with `keyid == 0x00000000`.
- CVE-2015-7871, "NAK to the Future" (slide 7). For most ephemeral associations,
  `auth in {ERROR, CRYPTO}` rejects and `auth == NONE` rejects if authentication is
  required. For symmetric active mode packets the table is different: `auth in
  {NONE, ERROR}` gets special handling for certain broken clients, and everything else
  mobilizes — so `auth == CRYPTO`, a crypto-NAK, mobilizes a new symmetric association,
  and with `keyid == 0` that association is unauthenticated. An attacker's unauthenticated
  crypto-NAK makes the victim peer with the attacker.

## Generalizes

**Effects before the verdict.** Wherever a receive routine both decides and updates, ask
whether any state assignment can execute on a message the same routine later rejects. In
ntpd the assignments are precisely the ones the anti-spoofing test will read, so a
rejected packet steers the acceptance of the next one — Rule 2 broken at the session
level with no memory-safety bug anywhere in the picture. This is a sharper statement than
"state set and not cleared on error": here the state is set on a path that never claimed
to have accepted anything.

**A mode flag that short-circuits validation is a differential inside one
implementation.** `broadcast` selects between two accepted languages in the same function,
and the audit question is who controls the bit.

**An enumeration that mixes verdicts with message kinds.** `CRYPTO` in
{NONE, OK, ERROR, CRYPTO} is not an authentication outcome, it is "the packet was a
crypto-NAK." Merging the two questions into one variable means every later comparison
must get both right, and one table got it wrong. Grep for status enumerations whose values
are not all the same kind of thing.

**Per-mode and per-role exception tables that invert the default.** The default rejected
on an authentication error; the symmetric-mode table's fall-through mobilized. Build the
(mode × authentication result) matrix and read the cells out of the code. Such tables are
usually there for backward compatibility — "special handling for certain broken clients"
is on the slide — and each entry is a documented decision to accept more.

**Ask what an authentication failure causes, not only what it prevents.** Here it caused
an association to be created.

## Specific

The T1/T2/T3 timestamp exchange, TEST1/TEST2/TEST3, the `flash` bitmask, `org`, `xmt`,
`rec`, interleaved mode and the crypto-NAK message are NTP's. The roughly-32-bits figure
is about NTP's transmit timestamp, and it is the whole anti-spoofing defence only because
there is no port randomization. The everybody-is-a-server property is an NTP deployment
fact, though it recurs in peer-to-peer time and routing protocols.

## Audit actions

- In any receive or transition routine, list every assignment to state that outlives the
  call, and for each ask whether a path runs from that assignment to a rejection. The
  finding is the assignment, not the rejection.
- Grep for early-exit branches whose effect or comment is "skip further tests," and for
  mode flags consulted before validation rather than after.
- Build the (state or mode) × (authentication or validation result) matrix and fill every
  cell from the code rather than the specification. CVE-2015-7871 is one cell.
- Where authentication has more than two outcomes, ask what each value means and whether
  any of them is a message kind rather than a verdict.
- Cite this `receive()` as the worked counter-example when recommending
  `session-languages.md`'s tests-then-effects transition shape; it violates that shape in
  all three available ways at once.

## Rules

Rule 2, at the session level and primarily: state is committed before the accept-or-reject
decision completes, and rejection is therefore not total. Rule 3 secondarily: the
broadcast bypass and the divergent per-mode authentication tables are two accepted
languages inside one implementation, which is a differential without a second program.
Rule 1 only indirectly, in that the crypto-NAK is a message type carried in an
authentication-result variable.

## Limits

- Eight slides. The `receive()` listing is Van Gundy's pseudocode rendering, not source,
  and no ntpd version is given.
- No measurement of anything: no prevalence, no corpus, no count of affected
  implementations or hosts, no comparison against other NTP implementations.
- CVE-2015-7871 is named but the deck gives no affected version range, no patch, and no
  statement about whether other implementations shared the flaw.
- The "≈ 32-bits entropy" figure is asserted, not measured, and the deck does not discuss
  what reduces it in practice.
- The final slide's content is not in the PDF text, so whatever the refclock-spoofing
  argument was cannot be recovered from this file.
- Nothing here is a general claim about protocol implementations; it is one code path in
  one daemon, presented as an illustration.

## Existing coverage

`session-languages.md` covers most of the frame already: boolean flags as the worst place
for a state machine to live (item 4 of "Where the state machine actually lives in the
code"), "State set but not cleared on error" in the named flaw classes, and Tse and
Johnson's tests-then-effects transition shape as the structural fix. What is not there is
the inversion this deck supplies — effects that run *before* the verdict rather than
surviving after an error — and a worked counter-example at that level of detail.

`differentials.md` has "a fast path beside a general path" and the second-parser hunt; the
broadcast bypass and the per-mode authentication tables are that pattern inside a single
function. `format-design.md` has "Authentication is not recognition"; the crypto-NAK case
adds its converse, an authentication *failure* that is itself a protocol message and
causes state to be created.

Grepping `references/` and `SKILL.md` finds no mention of NTP, crypto-NAK, CVE-2015-7871,
timestamp-based anti-spoofing, or off-path attacks.
