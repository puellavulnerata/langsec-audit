# irwin-compel-grammar-2018

## What it is

Keith Irwin (Winston-Salem State University), LangSec / IEEE SPW 2018. The premise is that
LangSec can make a format checkable but cannot make anyone check it: a program that skips
validation entirely behaves identically to one that validates correctly, for as long as
nobody attacks it, so the omission is invisible to users, testers and interoperability
partners alike. Irwin's answer is a protocol-design technique. The protocol specifies a
function `G` that falls out of performing a required check, and the value of `G` is used
as the key encrypting part of that message or of the next one. An implementation that does
not do the check has no key, so it fails visibly on well-formed traffic. The paper extends
Irwin's 2015 Security Protocols XXIII paper, which gave a `G` for inequality checks only,
with two new ones: regular-language membership and context-free-language membership. It is
a construction paper — no implementation, no experiment, no deployment.

## Claims and figures

- **Four properties a `G` function must have** (Section II). (1) When the check fails, `G`
  is undefined. (2) When it succeeds, `G` has a large range. (3) When it succeeds, `G` is
  hard to predict without doing the check. (4) There must be no small implementation
  mistake that yields the correct value on success and a *predictable* value on failure.
  Property 4 is new in this paper; Irwin's example of violating it is folding in the index
  at which a value occurs in a list, since implementations return `-1` on absence and an
  attacker can key to that.
- **The `Z` function** (Section II), corrected from an error in the 2015 paper: `Z(i) =
  z_b` if `i = b`; `H(Z(2i))` if `0 < i < b`; `H(Z(floor(sqrt(i·b))))` if `i > b`, for
  protocol constants `b`, `z_b` and hash `H`. It is undefined at 0, and an implementation
  that omits the explicit zero check — by falling through to an `else`, or checking only
  half the first condition — enters a recursive case that never terminates. Irwin states
  the consequence plainly: this converts a silent unchecked-input vulnerability into a
  denial of service, and he argues an obvious shutdown beats silent exploitation in most
  systems.
- **Regular-language `G`** (Section III) establishes four things: that the string
  recognized is the one in the message, that the run ends in an accept state, that every
  transition taken was defined, and that the correct automaton was used. `A`: label states
  with distinct positive integers, accept states even and non-accept odd; `a(0) = b(s0)`,
  `a(i) = 2a(i-1) + b(s_i)`; `A = a(n)·j` where `j` is the largest integer with `2^j |
  a(n)`, so `A = 0` exactly when the run ends outside `F`. Irwin notes `a` reaches `2n +
  lg(b(s0))` bits in the worst case, calls this "somewhat inconvenient", and defers a fix.
- `V` (Section III): label every state and every symbol with a distinct prime `p(x)`; set
  `v(s)` to the product of `p(s)` and `p(σ)` for every `σ` with `δ(s,σ)` undefined; then
  `V = Π v(s_i) mod p(σ_{i+1})` over the run, which is zero exactly when a transition
  outside `δ` was taken. Irwin shows this is computable by repeated modular multiplication
  over a per-state bit vector, so no arbitrary-precision arithmetic is needed for `V`.
  `G_FSA = Z(A·V)`.
- **Whole-automaton dependence** (Section III-A), presented as optional and "somewhat
  expensive". A seed carried in the message drives a hash chain that relabels `|S|`
  pseudo-randomly chosen transitions per message, so an implementation whose automaton has
  missing or spurious states or transitions computes wrong labels some of the time — *even
  on messages that never exercise the divergent region*. This is the part that catches an
  implementer who built a nearly-right automaton that happens to be correct on common
  traffic.
- **Context-free `G`** (Section IV). Irwin takes "the easy way out" on grammar ambiguity:
  the protocol must fix not only the language but the grammar and enough of the parsing
  algorithm that sender and receiver produce the *same parse tree*, because an LR(1)
  specification parsed by an LALR(1) generator may accept the same language with different
  trees. Each production rule is then treated as an FSA over lexemes and non-terminals,
  and `AV(n) = A(...)·V(...)·Π_{i=1..|c|} AV(c_i)^{i+1}`, where the exponent forces both
  the presence and the order of children. `G_CFL = Z(AV(P(m)))`.
- **Admitted gap** (Sections IV and VI): the context-free construction does *not* catch an
  implementation using a grammar that differs from the specified one but agrees on every
  message actually exchanged. The regular construction does catch the analogous case, but
  only when the optional whole-automaton procedure is enabled.
- **Why over-permissive implementations happen** (Section II). An implementer using a
  formalism weaker than the language requires can only accept every valid message by
  accepting *more* than the language: `a*b*` for `a^n b^n` is the worked instance, and
  Irwin names Lua's pattern library as a real case of a matcher weaker than regular
  expressions being used where a regular language was meant. A programmer in this position
  "might feel the implementation is correct" because every valid message is accepted and
  the test suite contains no invalid ones.
- **Not validated** (Section VI). The proposed experiment is two versions of one protocol
  and two randomized groups of programmers, comparing missed-check rates. It has not been
  run.
- **Related work** (Section V) contrasts the approach with model checking, conformance
  testing, and verified protocol code generation, on the argument that tool use is
  voluntary and protocol compliance is not.

## Generalizes

The design move is the transferable part, and it is stateable without any of the
machinery: **make the result of a required check load-bearing for correct operation, so
that skipping it fails on well-formed input rather than silently on malformed input.**
Deployed protocols already contain weaker instances of the same idea — a handshake
transcript hash both sides must have computed over the same parse of the same messages is
one — and the design question generalizes to any format the project controls.

The corresponding audit question is the contrapositive and needs no protocol change at
all: for each validation step, what else depends on its result? A check whose only effect
is a branch that valid input never takes is a check nothing exercises, and it is the kind
that gets deleted, weakened for a compatibility bug, or written wrong from the start
without anyone noticing.

Irwin's Section II argument about weaker formalisms also generalizes and is sharper than
the usual version. Using a formalism below the format's class is not merely inelegant: to
accept all valid messages it must accept a superset, so over-acceptance is entailed, and a
test suite of valid messages cannot reveal it. That converts a style objection into a
prediction.

Property 4 generalizes into an idiom about failure indicators: a failure signalled by an
in-band value of the success domain is predictable and forgeable, where an absent value is
not. `-1` from an index lookup, `npos` used arithmetically, and a parse function returning
0 for both "the value zero" and "error" are the same mistake at the level of a function
return.

## Specific

The `G`/`Z`/`A`/`V` constructions are specific to protocols the designer controls and can
change incompatibly; there is no way to add this to a deployed protocol without breaking
every existing implementation, and the slides list "not be able to just use old version
without G" as an assumption. The prime labelling, the hash-chain relabelling and the
parse- tree exponentiation are a construction, not a portable test. The requirement that
the protocol pin the parsing algorithm to the level of the generated parse tree is
stronger than any real specification does, and Irwin acknowledges it as taking the easy
way out.

## Audit actions

- For each validation step, name what consumes its result. Report checks with no
  downstream consumer as a finding in their own right: they are the checks that
  valid-input testing and interoperability testing both pass over, so their correctness is
  untested by construction.
- Where the project designs or is changing the protocol, recommend deriving something
  later stages need — a key, a MAC input, a transcript hash over the *parsed* structure —
  from the recognition step, so that a skipped or divergent recognition surfaces as an
  interoperability failure on well-formed messages rather than as a vulnerability on
  malformed ones.
- Grep for in-band failure sentinels: `indexOf`/`find` results used before the `-1`/`npos`
  test, functions returning 0 for both a legitimate value and an error, `strtol` without
  `errno`. Report them as the failure case having a predictable value rather than no
  value.
- Where an implementation validates with a formalism weaker than the format's class — a
  Lua pattern for a regular language, one regular expression for a context-free one —
  report over-acceptance as the consequence and predict that positive-only tests pass.
  This is the argument to attach to the `lua-idioms.md` pattern findings.
- If recommending anything in this family, state the trade Irwin accepts: the design turns
  silent acceptance of unchecked input into a hang or a hard failure.
  Availability-critical systems may not take it, and the recommendation should say so
  rather than leave it implicit.

## Rules

Chiefly **Rule 2**: the whole technique exists to make the absence of full recognition
observable, at the point where an implementation is built rather than after it is
attacked. Also **Rule 3**: the whole-automaton construction is differential detection
moved to run time — two peers holding different automata for the same protocol will derive
different keys on ordinary traffic, which is a mechanical test for an agreement the corpus
otherwise says can only be tested for. **Rule 1** only obliquely, through the context-free
construction's requirement that the designer pin the grammar and the parsing algorithm.

## Limits

- No implementation, no measurement, no experiment; Section VI says so and proposes the
  experiment as future work. Nothing here supports a claim that the technique works on
  real programmers.
- It compels *performing* the check, not honouring it. Irwin states in Section I that a
  program can compute `G` and then ignore the validation result, so this is "not quite a
  complete solution".
- The context-free `G` does not detect a divergent-but-overlapping grammar (Section IV).
  The regular `G` detects the analogous case only with the optional and expensive
  whole-automaton procedure enabled, which Irwin says a designer may omit.
- `A` grows to `2n + lg(b(s0))` bits in message length and needs arbitrary-precision
  arithmetic; only `V` is arranged to avoid it. No performance numbers of any kind.
- Non-termination on unchecked input is a designed property, not an accident, so any
  protocol built this way has a denial-of-service mode by construction.
- The threat model is the honest-but-careless implementer. It says nothing about a peer
  that computes `G` correctly and then misbehaves, and nothing about an attacker choosing
  messages.
- Assumes implementers cannot fall back to a pre-`G` version of the protocol and will not
  deliberately reimplement `G` without checking. Both are stated assumptions, not results.

## Existing coverage

- `SKILL.md` Step 3 already says "Never assume a check exists because it would be sensible
  to have one. Find it in the code or report it missing." Irwin is the design-side
  counterpart: arrange matters so that a missing check cannot hide. Nothing in the tree
  currently says that.
- `format-design.md` carries the design rules, "Error handling is a recognition question",
  "Authentication is not recognition" and the ordered "What to recommend" list. None of
  its items makes a check's result load-bearing, and none addresses compelling an
  implementer.
- `format-design.md` "In-band signaling" covers control and data sharing one channel;
  Irwin's property 4 is the same shape one level down, at a function's return value, and
  is not stated anywhere in the tree.
- `differentials.md` treats disagreement as something to test for after the fact ("Testing
  for disagreement", "Where a second parser hides"). The whole-automaton construction is
  the same question answered at design time, continuously, by ordinary traffic.
- `lua-idioms.md` "Patterns are not regular expressions" is the worked instance of Irwin's
  weaker-formalism argument; `grammar-classification.md` covers the other direction,
  regular expressions with backreferences used as validators. Neither states the
  over-acceptance entailment.
- `session-languages.md` notes that session languages are usually regular and so can be
  compared mechanically against a specification or another implementation. `G_FSA` is a
  way of making that comparison happen at run time on every message.
