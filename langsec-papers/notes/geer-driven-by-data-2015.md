# geer-driven-by-data-2015

## What it is

Dan Geer's SPW15 keynote, "Driven by Data" (nominal delivery draft). It is a policy and
risk-management essay, not a technical paper: no method, no data of its own, no code. The
through-line is that societal dependence on the Internet is growing faster than the means
to secure it, that dependence is the root of risk, and that the danger is common-mode
failure masked by complexity. LangSec enters as "one of, if not the, answer to the
question of common mode software failure" and as a path away from ambiguity. Geer argues
for aviation- and CDC-style incident reporting (mandatory above a severity threshold,
voluntary near-miss below it), raises Schneier's sparse-versus-dense-vulnerabilities
question, worries that optimized machine-learning models are non-interrogable languages,
and closes with three questions he puts to the LangSec community: what to teach, how to
teach it, and how to test that it took hold. The weird-machine framing recurs throughout,
mostly rhetorically.

## Claims and figures

Geer's own numbers are about attack surface and dependence, not about parsers; they do not
bear on an audit. The technically concrete content is quoted from others.

- **The Meacham underhanded-crypto backdoor** (quoted at length, John Meacham's 2015
  Underhanded Crypto Contest winning entry). An AES-CTR library passes all FIPS and RFC
  test vectors and interoperates with OpenSSL, but "becomes exploitable specifically when
  it gets used as part of an implementation of IPSec over IPv6 in a resource constrained
  IP stack." The bug: "when an encoded stream is split on a boundary that is not divisible
  by 16 and then subsequently restarted... the key schedule will be reseeded by the
  current IV," causing a full plaintext reveal. A forged ICMPv6 packet triggers it;
  another forged ICMP packet restores conforming behavior. Compromised packets are dropped
  by the receiver as MAC-corrupt and resent with 16-byte-aligned fragments, so "by
  flitting back and forth between MTUs, an eavesdropper can obtain almost the entire
  plaintext." Geer's gloss: "a weird machine triggered by specific input in a specific
  setting with the extra feature that a different specific input can put the system back
  into normal operation," attractive for unpatchable IoT devices and plausibly deniable.
- **Hornby's formulation** (quoted from Taylor Hornby, via Meredith Patterson): "The
  illusion that your program is manipulating its data is powerful. But it is an illusion:
  The data is controlling your program." This is the corpus's own thesis in one sentence.
- **Bratus on proofs and preconditions** (quoted): correctness proofs "in the C.A.R. Hoare
  sense" hold "for _specific preconditions_" and say nothing about "_what_ and _how much
  of_ unwanted computation these proven pieces of code would be capable when the
  preconditions do not fully hold" — a "dark computation" universe "dual and larger than
  that of the intended computation."
- **The sparse-versus-dense question** (attributed to Schneier). Are software
  vulnerabilities dense or sparse? If sparse, each fix meaningfully reduces attack
  surface; if dense, fixing one more is "essentially irrelevant." Geer offers no answer,
  only that it decides whether finding and fixing bugs is worth the effort.
- **Postel's law reconsidered** (attributed to Eric Allman, 2011). Geer notes Allman's
  argument that interoperability and security are in tension and "be conservative in what
  you accept" has become the necessary rule.
- **Fuzzing's evidentiary limit** (Geer's own aside): "If I fuzz the daylights out of some
  input-accepting code and simply nothing happens, can I make the claim that the absence
  of evidence is the evidence of absence? Almost surely not."

## Generalizes

- **A cipher or codec whose internal state carries across a fragment or restart boundary
  is a streaming-recognition finding, and the trigger can be an out-of-band packet.** The
  Meacham example is the concrete case: the keystream state depended on where the stream
  was split, so splitting it on an unaligned boundary and restarting reseeded the key
  schedule. This is the streaming hazard `SKILL.md` Step 3 already names — processing
  element *k* is not full recognition when a later element (here, a restart) changes the
  interpretation of an earlier one — applied to cryptographic state rather than to a parse
  tree. The transferable check: any stateful transform (cipher mode, compressor,
  incremental hash) whose state survives a fragment boundary must define what happens at a
  non-aligned split, and a reversible trigger that flips between correct and incorrect
  behavior is a backdoor signature, not a flaky bug.
- **A backdoor triggered by an input outside the tested alphabet is invisible to testing
  and to inferred models.** The Meacham bug fires only on a forged ICMPv6 in a specific
  stack; a conformance suite that never sends that input sees a correct library. This is
  exactly the caveat `session-languages.md` already states about learned state machines —
  messages you cannot send are transitions you cannot discover, and inference finds logic
  flaws, not hidden behavior.
- **The authenticated bytes and the processed bytes differing is what makes the Meacham
  attack self-masking.** The MAC drops the malformed fragments, so retries carry the
  aligned, correctly encrypted version, and the leak hides inside ordinary retransmission.
  That the MAC covers a different framing than the one that produced the leak is the
  coverage-mismatch shape `differentials.md` treats.
- Everything else — dependence as risk, common-mode failure, incident-reporting regimes,
  vulnerability density, non-interrogable ML models, the three teaching questions — is
  policy and research agenda. It motivates why an auditor's work matters; it does not
  change what the auditor checks.

## Specific

- The Meacham backdoor is specific to AES-CTR with a key schedule reseeded from the IV on
  an unaligned restart, inside IPSec-over-IPv6 on a small stack. The mechanism does not
  transfer to cipher modes without that state dependency; the *category* (state across a
  restart) does.
- The attack-surface, breach-frequency, HTTP-Archive and dark-reachability figures are
  2014–15 macro statistics and have no per-codebase use.
- The teaching/compliance questions are addressed to the LangSec community as a field, not
  to an auditor of a specific codebase.

## Audit actions

Thin, and all derived from the one quoted example rather than from the keynote's argument.

- For any stateful cryptographic or compression transform applied to a stream, check what
  happens when the stream is fragmented or restarted on a boundary the transform does not
  expect — an unaligned split, a re-init mid-stream, a resumed session. A transform whose
  state is reseeded or reset by resumption, and whose incorrect output is then masked by a
  MAC or checksum that covers only the re-sent framing, is the Meacham shape. Report it as
  a streaming Rule 2 finding, not as a crypto-primitive bug.
- Treat a fault whose effect toggles cleanly between correct and incorrect on a repeatable
  external trigger as a candidate backdoor, and note that conformance testing and grammar
  inference cannot find it because the trigger is outside the alphabet they exercise.
- When told a component is proved correct, record the preconditions the proof assumed and
  treat behavior outside them as unaudited — the same point `weird-machines.md` makes
  about verification narrowing rather than closing Step 6.

## Rules

- **Rule 2**, only through the Meacham example: a stateful transform acting on a fragment
  before the whole stream is recognized, with resumption changing the earlier
  interpretation, is the streaming case the rule already covers.
- The keynote invokes weird machines constantly but adds no mechanism to the account in
  `weird-machines.md`; the Bratus "dark computation" quote is a restatement of that file's
  premise.
- Rules 1 and 3 appear only as slogans ("Ambiguity is insecurity", Postel reconsidered)
  the corpus already carries with primary citations.

## Limits

- A policy keynote. No experiment, no measurement of its own, no method an auditor can
  run. Every concrete technical item is quoted from someone else (Meacham, Hornby, Bratus,
  Schneier, Allman), so this note is the wrong citation for any of them — cite the source,
  not the keynote.
- The sparse-versus-dense question is raised and left open; the keynote supports no claim
  about vulnerability density in either direction.
- The Meacham backdoor is a contest entry described in prose, not a studied vulnerability
  with a population or a base rate. It is an illustration, usable as one and nothing more.
- Nothing here supports a general recommendation about incident reporting, ML
  interrogability, or teaching as an audit action; those are field-level arguments.

## Existing coverage

- `SKILL.md` Step 3 already states the streaming rule the Meacham example instantiates —
  "Processing element k while k+1 is unread cannot be full recognition... only if no later
  element can change the interpretation of an earlier one." The example adds a
  cryptographic instance but no new rule.
- `session-languages.md` lines 174–177 already carry the caveat that inferred models and
  testing cannot find a backdoor triggered by a message outside the alphabet, which is
  exactly why the Meacham trigger evades conformance testing.
- `differentials.md` lines 183–188 cover signature/checksum coverage mismatch —
  authenticated bytes not equal to interpreted bytes — which is the mechanism that makes
  the Meacham leak self-masking under retransmission.
- `weird-machines.md` lines 175–216 ("Verification is not immunity") already make the
  Bratus precondition point, with Vanegue's program-proof-aliasing framing and a primary
  citation.
- `format-design.md` and `differentials.md` already carry Postel's law and its
  reconsideration with the Sassaman–Patterson–Bratus and RFC 1122 sources; Allman's
  version adds nothing the corpus needs.
- Nothing in the tree covers vulnerability density, incident-reporting policy, or ML
  interrogability, and nothing should on this keynote's evidence — it changes no audit
  action in those areas.

## Verdict

Does not clear the bar as a citation. It is a motivational keynote whose one
audit-relevant artifact, the Meacham AES-CTR backdoor, is a quoted illustration of a
streaming/coverage finding the corpus already states with better sources. Recorded here;
cited nowhere.
