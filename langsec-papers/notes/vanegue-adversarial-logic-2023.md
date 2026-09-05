# vanegue-adversarial-logic-2023

## What it is

Julien Vanegue's 2023 LangSec keynote presents **Adversarial Logic** (AL), a program logic
for reasoning about exploitability rather than correctness. The framing slide sets out
three problems that are not the same problem: correctness proves the absence of bugs, so
it must have no false negatives; incorrectness (O'Hearn's Incorrectness Logic) proves the
presence of bugs, so it must have no false positives; exploitability proves that a bug
leads to a security vulnerability, and it is "fundamentally under-approximate" because one
exploitable path is sufficient to exploit. AL is Incorrectness Logic made parallel: a
program `cp` and an adversary `ca` run side by side, share no variables, exchange messages
over channels, and the adversary — not the specification — declares what must hold for the
attack to have succeeded, via a new command `adv_assert(B)`. The judgment carries an
outcome tag `ε ∈ {ok, ad}` rather than IL's `{ok, er}`, so the same rules apply to the
program's normal execution and the adversary's. The deck works two examples in full
derivation and sketches a third; the last quarter turns to relational AL, comparing two
executions, and gives a URL parser differential as the motivating case. It is a keynote
deck, 23 slides, with no implementation, no evaluation and no tool.

## Claims and figures

**The three-way split, and the direction each one approximates in (Problem statement).**
Correctness: no false negatives. Incorrectness: no false positives. Exploitability:
under-approximate, because one path suffices. The stated open problem is how to
distinguish exploitable from non-exploitable bugs.

**AL in a nutshell (slide of that name).** IL with adversarial transitivity added for
error composition; program and adversary composed in parallel; they share no variable and
exchange messages on channels; the adversary decides the success assertion; and the
adversarial assertion need only be satisfied on **one** path.

**Three rule fragments (Adversarial Logic Structure).** *Core* rules are IL's with the `ε`
symmetry restored (Unit, Constancy, Consequence, Assume, Disjunction, Rand, Assign, Local,
Seq, Choice, Iterate-zero, Iterate-non-zero; `while` and `if` are derived from `assume`,
sequencing and choice). *Communication* rules are Read, Write, Par and Com, where a
channel is a list and Read removes a value while Write appends one. *Knowledge* rules are
how the adversary learns: PBV, AdC — which takes a conditional `write(s,v1)` guarded by
`Q` on the program side and a `read(s,v2)` on the adversary side, and concludes the
adversary now knows `∃v1. Q ∧ v1 = v2` — plus Success (`Q ⇒ B`) and Failure (`Q ⇒ ¬B`) for
discharging `adv_assert`. The syntax includes a distinguished adversary-chosen symbolic
value `α`, `rand()`, and types `uint8 | uint32 | float`.

**The oscillating bit protocol (Motivation, then three derivation slides).** A server
draws `uint8 secret = rand8()`, then loops: read a credential, set `err` to 0 if it equals
the secret, 1 if the secret is less, 2 if the secret is greater; call `do_serve` when
`err` is 0; and write `err` back to the client every round. The client starts at `guess =
UINT8_MAX`, `step = (UINT8_MAX/2)+1`, and on each round subtracts `step` when the reply is
1, adds it when the reply is 2, then halves `step`. It is a binary search driven entirely
by a three-valued error code, and the derivation ends with the adversary establishing `ret
= 0` — the secret recovered — via PBV and Success. Nothing in the server is memory-unsafe,
malformed or out of specification; the reply value alone is the channel.

**Relational AL (Relational Analysis in Adversarial Logic).** Comparing two or more
executions, of one program or of two comparable programs, is what Vanegue calls the shift
from a *saboteur* to an *arbiter* model of the adversary: the adversary's job is to judge
a disagreement rather than to corrupt a state. The limitation is stated flatly on the same
slide — **"IL/AL cannot prove simulation results due to under-approximation."** These
logics exhibit a disagreement; they cannot establish agreement.

**The URL differential (Relational Example, titled "URL parsing in python (urllib vs
rfc3986)").** On the input `evil.com://good.com`, `urllib3.util.parse_url` returns
`Url(scheme=None, auth=None, host='evil.com', port=None, path='//good.com', query=None,
fragment=None)` while `urlparse` on the next line returns `ParseResult(scheme='evil.com',
userinfo=None, host='good.com')`. One library says the host is `evil.com`; the other says
the host is `good.com` and the scheme is `evil.com`. The slide points at Kallus and
Smith's `dippy_gram` for systematic treatment.

**A differential as an adversarial assertion (Parser differential: URL confusion
attack).** Two pseudo-code parsers scan a URL for the last `:` and, in the first parser
only, the last `.`. `parseURL1` extracts the host as everything before the colon *only
when the last dot precedes the last colon*, and otherwise returns the whole string or the
suffix after the colon; `parseURL2` conditions on the colon alone. The adversary writes
the same symbolic `α` to both, reads back `q1` and `q2`, and asserts `q1 ≠ q2`. The
composition is written `P1 || P2 || A`. The attacker's win condition is the disagreement
itself — a property of neither parser alone.

**Stated caveats (Caveats and the future).** AL has interleaving semantics and needs true
concurrency; it cannot reason about pointers, only integers, which is the motivation for
CASL (Concurrent Adversarial Separation Logic, with Raad, O'Hearn and Berdine); and it
cannot reason about non-termination, which is the motivation for INTL (with Raad and
O'Hearn). Both are work in progress.

## Generalizes

- **An exploitability claim and an absence claim approximate in opposite directions, and a
  report should never blur them.** "We found a path" is the strongest thing an
  under-approximate analysis produces; "there is no path" is not a claim this class of
  reasoning can make at all. The same asymmetry is why a bug-finding tool's silence is not
  evidence and a verifier's success is not immunity.
- **Agreement between two components can be exhibited but not proved by this machinery.**
  Vanegue's "IL/AL cannot prove simulation results" is Rule 3 reached from the
  program-logic side rather than from the decidability side: one witness settles
  disagreement, and nothing settles agreement. It is a second, independent reason for the
  skill's standing position that composition can only be tested for.
- **A parser differential is a relational property, so it is not findable by any analysis
  of one parser.** Writing the goal as `adv_assert(q1 ≠ q2)` over `P1 || P2 || A` makes
  that structural rather than methodological: no precondition, postcondition or type on
  either parser expresses it, which is why differential testing is the only tool that
  finds these.
- **An error code returned per round is a channel, and the audit question is how many bits
  it carries and how many rounds are permitted.** The oscillating bit protocol
  distinguishes three outcomes per round and therefore recovers a byte in eight rounds.
  Any handler that returns a distinguishable response for "wrong in this direction" versus
  "wrong in that direction" — a comparison result, a padding versus MAC error, a timing
  difference, a distinct rejection reason — hands the sender a search procedure, and the
  containment is either collapsing the responses or bounding the interaction.
- **Adversary knowledge accumulating across a session is separate from any single message
  being malformed.** AL needs a whole rule fragment for it. An audit that only asks "is
  this message valid" cannot see it; the question belongs at the session level, alongside
  the input-enabledness matrix.
- **Model the attacker as a program with its own state that shares no variables with the
  target and reaches it only over named channels.** That is the audit's scope statement
  made formal, and it is a useful discipline: anything the attacker is assumed not to know
  has to be something no channel carries.

## Specific

- The proof rules themselves — Read, Write, Par, Com, PBV, AdC, Success, Failure — and the
  `ε ∈ {ok, ad}` tagging. Nothing in an audit is conducted by deriving triples.
- The uint8/uint32/float type system and the integers-only restriction; AL as presented
  cannot say anything about a parser that manipulates pointers, which is most of them.
- The named follow-on work (CASL, INTL) and the surrounding logic literature:
  Incorrectness Logic (O'Hearn, POPL 2020), Incorrectness Separation Logic (Raad et al.,
  CAV 2021), Concurrent ISL (Raad et al., POPL 2022), Adversarial Logic (Vanegue, SAS
  2022), Relational Adversarial Logic (Vanegue, submitted to FMSD), Local Completeness
  Logic, Outcome Logic, Hyper-Hoare Logic.
- The two toy programs (the `n > 10M` CTF example and the oscillating bit server) are
  vehicles for derivations, not findings about real software.

## Audit actions

- When a report cites a tool's result, say which direction it approximates in: a bug
  finder that reports nothing has established nothing, and a verifier that succeeds has
  established a property over an abstraction. Vanegue's three-way split is the compact way
  to say it.
- Never write that two implementations agree. Write that no disagreement was found by the
  method used, name the method, and name what it did not cover.
- For any request/response handler, enumerate the distinguishable responses the caller can
  observe for a single request — including error codes, rejection reasons, response sizes
  and the mere fact of a connection reset — and ask what a caller learns from each. Then
  ask what bounds the number of requests. A three-valued reply plus unbounded rounds is a
  search.
- Where a value is compared against a secret, check whether the comparison's *outcome*,
  and not merely its success, reaches the sender. Returning "less than" and "greater than"
  as distinct outcomes is the finding, independent of any memory-safety property of the
  code.
- Where two parsers for the same format are reachable in one system, state the attacker's
  goal as the disagreement and test for it directly against the parsed field values,
  rather than looking for a crash in either. `dippy_gram`-style differential fuzzing is
  the operational form; the deck's own Python one-liner on `evil.com://good.com` is a
  starting probe for any Python codebase that imports both `urllib.parse` and `urllib3`.

## Rules

- **Rule 3** is where this material lands. "IL/AL cannot prove simulation results due to
  under-approximation" is a second justification, from program logic rather than from
  decidability, for the rule's claim that agreement can only be tested for. The
  `adv_assert(q1 ≠ q2)` formulation is the rule's test written as a goal predicate.
- **Rule 2, at the session level.** The oscillating bit protocol is a per-message-valid
  session that is nonetheless an oracle: the adversary's knowledge is session state that
  no message-level recognizer examines.
- **Rule 1** only obliquely: the keynote is about what an adversary can *establish*, and
  the corpus's framing of computational power as privilege is not engaged.

## Limits

- A keynote deck. No implementation, no benchmark, no case study on real code, no
  evaluation of any kind. The two derivations are of programs written for the slides.
- AL reasons about integers only. It has no account of pointers, memory or the heap, which
  excludes essentially every real parser bug; the deck says so and names CASL as the
  intended fix.
- AL cannot reason about non-termination, so nothing here bears on parser hangs,
  algorithmic complexity attacks, or reference cycles.
- Interleaving semantics only; the deck asks for true concurrency.
- Nothing is automated. There is no decision procedure, no tool, and no claim that
  derivations can be found rather than written by hand. "How to distinguish exploitable
  from non-exploitable bugs" is posed as the open problem, not answered.
- The URL slide is a screenshot of two library calls, not a study. Its second call is
  labelled `urlparse` while the slide title says `rfc3986`; take the shapes of the two
  results as the point and Kallus and Smith's paper as the evidence.
- Relational AL is cited as submitted to FMSD, so the relational fragment was unpublished
  at the time of the talk.

## Existing coverage

- `weird-machines.md` already carries Vanegue's earlier LangSec work in depth — the
  prefix/suffix/non-contiguous formalisation, the transducer-game model, the program proof
  aliasing problem, the resource-logic argument and the CompCert memory-model gap, all
  cited to `vanegue-weird-machines-pcc-2014`. Its "What to write in the report" checklist
  has **Observables** ("what the machine returns to the attacker at each step, which
  decides whether it can be programmed adaptively or only blind") and the convergence test
  that separates a working machine from a crash. The oscillating bit protocol is a clean
  worked instance of both, at session rather than memory level; the bits-per-round and
  bounded-rounds framing is not stated there.
- `reporting.md`'s Calibration section already says to record which property a
  verification claim covers and over what abstraction. The absence/presence/exploitability
  split with the direction of approximation for each is a sharper statement of the same
  discipline.
- `differentials.md` covers the differential hunt, structural comparison as the oracle,
  and "Do not fix a differential with a monitor" with its undecidable-equivalence
  argument. `SKILL.md`'s Rule 3 cites TR2011-709 for undecidability of agreement above
  deterministic context-free. Vanegue's under-approximation argument is a different route
  to the same conclusion and is not in the tree.
- `kallus-dippy-gram-2023.md` covers the URL differential material — including `urllib3`
  and CPython's `urllib` — far more thoroughly than this deck, with tables of per-parser
  field assignments. Anything about URL parsing should be cited there, not here.
- `session-languages.md` has the observer's automaton, the input-enabledness matrix and
  negotiated state, but nothing on responses as an information channel or on adversary
  knowledge accumulating across a session.
- `dullien-unexploitability-2018.md` is the corpus's other treatment of exploitability as
  a formal question and should be read alongside this before any placement decision.
