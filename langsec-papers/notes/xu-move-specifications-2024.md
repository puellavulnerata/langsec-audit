# xu-move-specifications-2024

## What it is

Meng Xu, who worked on the Move Prover at Meta before moving to Waterloo, reports on what
happened when a large formal-verification effort met industrial developers new to formal
methods. The subject is the Diem Payment Network, a smart contract written in Move and
verified by the Move Prover (MVP) against the Move Specification Language. The argument is
that specifications divide into three kinds by how much assurance they add — *abstracting*
specs, which lock in requirements and constrain an implementation nobody has read; *proof
assistance*, which exists only so the automated verifier succeeds and should be written on
an as-needed basis; and *denotational* specs, which restate the implementation in a
declarative notation and add nothing a verification-condition generator could not derive
itself. From that division follows the paper's practical claim: the spec-to-code ratio a
verified project advertises measures nothing, because it counts all three kinds equally.
The paper is explicitly a research report and its evidence is exemplary code from one
codebase, not a study.

## Claims and figures

- DPN has accumulated 11,813 lines of code including 8,372 lines of specs, which the paper
  calls a 7:5 code-to-spec ratio (§1) and later a 5:7 spec-to-code ratio (§3.1). The two
  statements are not consistent with each other; take the line counts, not the ratio.
- The breakdown that matters (§1): a core suite of ≈800 LoC of specs guards the most
  critical safety properties, access control among them; ≈500 LoC serve as proof
  assistance to that core; the rest — mostly pre- and post-conditions on internal
  functions — "merely shadow the implementation and do not contribute to formal proof."
- Unit specs (pre/post-conditions) are over 90% of spec LoC in DPN (§3).
- The Ethereum 2.0 Deposit Contract advertises a 5:3 ratio, more specs than code (§3.1).
  Xu's point is that this number is unfalsifiable as an assurance claim.
- Three interpretations of "spec" collected from experienced developers new to formal
  methods (§1): specs are contracts between implementation and user-facing functionality;
  specs are extensions to the type system; specs are definitions of high-level state
  machines. Each is held sincerely and each produces a different kind of spec.
- Unit specs add assurance only if they (§3) contract a user-facing interface, confine the
  implementation to a set of possibilities, or are indispensable to a refinement proof.
  MSL has no syntactic distinction between a spec on a `public entry` function and one on
  a private helper, so the categories cannot be counted without asking the developers.
- The `[abstract]` / `[concrete]` pair (Figure 2) is the one place the language does
  distinguish. `error_code(category, reason)` has `ensures [concrete] result == category +
  (reason * 256)`, used when verifying the body, and `ensures [abstract] result ==
  spec_error(category, reason)` with an axiom that `spec_error` is injective, used at call
  sites. A different encoding satisfies the abstract clause and not the concrete one.
- Proof assistance is exemplified by axiomatizing cryptography (Figure 3): `encrypt` and
  `decrypt` get `[abstract]` summaries over uninterpreted functions plus the axiom
  `spec_decrypt(key, spec_encrypt(key, data)) == data`. Without it, nothing involving
  those functions is provable.
- The denotational case (Figure 4) is a spec whose whole content is that `foo` calls
  `run_foo` and returns what it returns. Appendix A gives the reason for the name: MVP's
  VCGen already encodes the denotational semantics of every Move statement, including the
  call instruction, so such a spec is "just repeating the denotational semantics" in
  another notation and "brings no additional information."
- Denotational specs are not worthless — Xu allows them value as N-version programming
  (§3.2 View 2), as generated documentation, and as executable properties for
  property-based testing (§1) — but that is diversity and documentation, not assurance
  from formal methods. Specs written with the N-version mindset "usually change with code
  in lockstep," which makes co-evolution a detectable signature.
- The completeness gap (§7.2, Figure 8) is the sharpest result. `spec add1 { ensures
  forall i in 0..len(v): v[i] = old(v)[i] + 1 }` is satisfied both by the correct `add1`
  and by one that adds a `vector::pop(v)` backdoor at the end. The complete spec needs the
  second clause `ensures len(v) == len(old(v))`. A unit spec aims to say "this function
  does X and only X" and MSL cannot express the "only X" part, so "a single blind spot in
  the spec can easily undermine months if not years of verification efforts." Xu names
  s2n, seL4 and CompCert as systems with the same exposure.
- No tooling measures spec coverage — which lines of code are covered and confined by
  which spec (§7.2, "Observation"), to the author's knowledge. The analogy drawn is line
  and branch coverage for test suites, and the proposed route is data-flow analysis over a
  machine-checkable proof to find the variables that do *not* participate in it.
- Move's global state is `G : (T, address) → Optional<T>`, reachable only through five
  primitives — `exists<T>`, `move_from<T>`, `move_to<T>`, `borrow_global<T>`,
  `borrow_global_mut<T>` (§2). That closed, typed, enumerable state is what makes the next
  item possible.
- State invariants (`invariant [state] p`) and transition invariants (`invariant [update]
  p`) range directly over `G` and are "completely oblivious of the actual implementation"
  (§5.1). Abstractly, they define an infinite family of communicating finite-state
  machines, one per address, over a common `G` (§5.2): **SI defines the nodes — the legal
  and illegal states — and TI defines the edges.** The paper says of a specification with
  SI and no TI that it gives "only half of the finite-state machine spec — the nodes — and
  what is missing are the spec for edges, i.e., under what condition a state transition is
  allowed" (§2).
- SI and TI arrived late in MSL and changed the character of the spec suite (§1): early
  DPN specs were "almost entirely denotational in nature and are strongly coupled with the
  implementation (e.g., spec and code change almost in lock-step)"; global invariants are
  "fairly stable in DPN, indicating that they are closer to capture requirements."
- Data invariants (DI) are a refinement type system (§4.1) with three capabilities beyond
  mainstream type systems: cross-field relations, first-order quantifiers, and *temporary
  violation* — a DI does not hold of a `&mut T` and is re-checked when the mutable borrow
  reaches end of life, so the borrow's scope is a critical section in which the type's
  invariant is legitimately false (§4.1, Figure 5c).
- A DI adds verification assurance only when its type appears in a user-facing signature,
  appears in a unit spec of interest, or can be persisted to `G` (marked `key` or
  `store`); otherwise it targets an ephemeral internal type and is "social coordination"
  rather than assurance (§4.2).
- Verification is not compositional by default (§2): verifying `f` inlines the *body* of
  any callee `g`, even when `g` has its own unit spec. Using `g`'s spec instead requires
  an explicit annotation. A spec can therefore be verified and play no part in any proof.
- Move spec arithmetic uses unbounded mathematical integers, not bit-vectors, so "in spec,
  there is neither arithmetic overflow nor underflow" (§2, footnote 1).
- Porting SI/TI outside Move needs `G` to be identified explicitly — heap or filesystem
  for C/C++/Rust — and needs separation logic wherever a type-sliced region can be reached
  through multiple live pointers, which Move's borrow semantics prevent (§7.3).

## Generalizes

**A specification's size is not an assurance measure; what one scrutinized line constrains
is.** Xu's ROI framing is the usable form: if N lines of reviewed spec constrain 10N lines
of unreviewed implementation, that is a 10x return, and a 1:1 spec-to-code ratio with no
abstraction is a return of nothing. Auditors meet "this component is formally verified,
here is the ratio" and currently have no question to ask back. The question is: which
clauses would a wrong-but-plausible implementation violate, and which merely restate what
the code does?

**The three-way classification transfers to any codebase with contracts, invariants or
refinement types, verified or not.** Assertions, preconditions, schema constraints and
typed wrappers all divide the same way — constraining the implementation, existing to
placate a tool, or paraphrasing the code. The test is cheap and does not require reading
the prover: a constraint that changes in the same commit as the code it describes is
paraphrasing it.

**"Does X" is the easy half; "and only X" is the half that is missing.** The `add1`
backdoor is a general lesson for input handling. A postcondition that constrains the
values a parser produces says nothing about how many bytes it consumed, what else it
mutated, or what it left in a partially-initialised structure. Every checklist item in
Step 3 — nothing acted on before the accept decision, rejection total and loud, no cursor
left advanced — is an "only X" property, and specification languages built around
postconditions systematically cannot state them. Where the code's contract does not
constrain the length, the position, or the untouched state, those are exactly the degrees
of freedom left for a backdoor or a bug.

**Spec coverage is unmeasured, and the absence of a denominator is itself a finding.** For
a test suite everyone asks for coverage; for a specification nobody can, because the
tooling does not exist. An audit meeting a verification claim should ask which lines of
the implementation any spec clause constrains, expect no answer, and record that the claim
has no denominator.

**State invariants and transition invariants are the vocabulary for what Step 4 asks
for.** Most specifications give a message grammar and no state machine; SI/TI names the
two halves that are missing and makes the omission visible — a list of legal states with
no statement of legal transitions is half a specification, and it is the half that
survives review because it looks complete. The nodes-versus-edges split is worth importing
directly into how a session-language finding is written.

**Before asking for a state invariant, name the state.** SI/TI work in Move because the
persistent store is closed, typed, and reachable through five operations. The transferable
audit action is the precondition: enumerate what constitutes the component's persistent
state — which globals, which heap structures, which files, which table rows — and if that
list cannot be written down, no state invariant can be written either, and every claim
about "the system's state" is about something nobody has delimited.

**A summarised callee is an assumption boundary, and the assumptions should be listed.**
Axiomatising crypto as uninterpreted functions with an inverse axiom is necessary and
sound practice, and it also means nothing below that boundary was verified. The general
question for any verified or contract-checked component: which callees are modelled rather
than analysed, and what does the model assume of them?

**Ask whether the verification is compositional.** Where a verifier inlines callee bodies
rather than using their specs, the callee's spec is decorative — it is checked but nothing
depends on it, so weakening it silently costs nothing and strengthening it buys nothing.

**A specification over idealised arithmetic is not a specification of the code.** Move
specs use unbounded integers, so the whole overflow/underflow class lives outside what any
DPN spec can say. The same gap appears wherever a model uses mathematical integers, sets
or strings in place of machine words, buffers and byte arrays.

## Specific

MSL's surface syntax — `requires`/`aborts_if`/`ensures`, `spec schema` and `include`,
`invariant [state]` and `invariant [update]`, the `acquires` annotation, `key` and `store`
abilities — is Move's. So are Move's linear types and borrow semantics, the five `G`
primitives, the MVP/weakest-precondition/SMT pipeline, and DPN's role and permission
scheme. The claim that SI and TI "provide assurance unconditionally" is argued from the
blockchain setting specifically: `G` is the only persistence, and on-chain storage costs
money so developers keep only what matters there, which makes the on-chain types a
naturally good abstraction. Neither premise holds off-chain, and Xu says so.

## Audit actions

- When told a component is formally verified, ask which parts of the specification are
  abstracting and which restate the implementation, and ask for the subset an auditor
  should actually read. "Read all 8,372 lines" and "read these 800" are different reviews.
- Ignore spec-to-code and assertion-density ratios. Ask instead which lines of
  implementation any given clause constrains, and whether anyone has measured it.
- For every contract or postcondition on an input handler, ask what the function may do
  that the contract does not forbid: change a length, advance a cursor, leave a partially
  built object, touch state the contract does not mention. Absence of an "only X" clause
  is where a backdoor or an unnoticed side effect sits.
- Check version history. Specs, assertions or schema constraints that change in the same
  commit as the code they describe are shadowing it; at best they buy N-version diversity,
  and they should not be counted as assurance.
- Ask whether the verification is compositional or inlines callee bodies, and therefore
  which annotations are load-bearing.
- Where the target has a protocol or object lifecycle, ask for both halves: the legal
  states and the legal transitions. Report a specification with states and no transitions
  as half a state machine, in those words.
- Enumerate the persistent state any invariant would range over, by name, before accepting
  or writing an invariant about it.
- List the callees modelled rather than analysed — crypto, allocators, platform calls —
  and treat everything under them as unverified.
- Check whether the specification's arithmetic is the code's arithmetic. Unbounded
  integers in the model mean the overflow class was never in scope.

## Rules

**Rule 2** most directly, one level up from code: a specification is where "recognized"
gets defined, and a denotational spec defines nothing — it re-describes whatever the code
already does, so a wrong recognizer and its spec agree. The `add1` gap is Rule 2's
"rejection must be total" and "nothing else happened" questions arriving as a
specification-completeness problem. **Rule 3** in the `[abstract]`/`[concrete]` pair: two
descriptions of one function, with callers verified against one and the body against the
other, agree only if the abstraction is sound — the same shape as a validator checking a
decoded form while a consumer uses the raw one. **Rule 1** barely: DI as a refinement type
narrows a type's admissible values, which is weakening an internal language.

## Limits

- One codebase, one language, one prover. The author states that supporting evidence for
  generalisation is missing and lists the systems he intends to survey — Frama-C, SAW,
  TLA+, KeY, Prusti, NatSpec/SMTChecker, Certora.
- The categorisation of individual specs is subjective by the author's own admission
  (§3.1): "the interpretation of these code snippets, especially on the usefulness of
  specs in these examples, is subjective," with user studies planned as follow-up.
- The ≈800 and ≈500 LoC figures come with no stated method for arriving at them, and the
  paper says outright that unit specs on internal functions cannot be classified "without
  interviewing the developers."
- The two ratio statements in the paper disagree, and neither is defended as a
  measurement.
- No vulnerability was found, no exploit constructed, and there is no comparison against
  an unverified baseline. This is a reflection on practice, not a study of outcomes.
- The three developer "views" are the author's colleagues on one team, not a survey.
- The claim that no spec-coverage tooling exists is scoped to the author's knowledge as of
  2024.
- Nothing in the paper concerns parsing, input languages or untrusted bytes. Every
  transfer to input handling in this note is by analogy, and the analogy is between a
  specification and a recognizer, not between a smart contract and a parser.

## Existing coverage

- `reporting.md` (Calibration, last bullet) already says to record which property a
  verification claim covers and over what abstraction. This paper supplies the next
  question — how much of the implementation the claim constrains — and the observation
  that nobody can currently answer it.
- `parser-combinators.md`, "'Verified' is a scoped claim; find the scope", has four
  questions: which artifact is deployed, what the equivalence rests on, what the
  specification excluded, and whether syntax proofs cover the object graph. Xu adds a
  fifth axis, orthogonal to all four: what fraction of the specification is load-bearing.
- `weird-machines.md`, "Verification is not immunity", already carries the general point
  that a proof does not establish that the program did nothing else, via Vanegue's program
  proof aliasing. The `add1`/`vector::pop` example is a two-line concrete instance of it,
  and Xu's proposed FPCC "no-other-effects policy" is the same missing property named from
  the specification side.
- `session-languages.md` opens with "Is the session language written down anywhere? Most
  specifications give a message grammar and no state machine." SI/TI is a vocabulary for
  exactly that gap, plus the nodes/edges split for reporting it.
- `context-sensitivity.md` has "Element-local checks defending a non-local invariant",
  which is the recognizer-side cousin of a DI that holds of every instance while the
  cross-instance property lives in an SI.
- Not covered anywhere: spec-to-code ratio as a false metric, the abstracting / proof
  assistance / denotational division, spec coverage as an unmeasured quantity, the "and
  only X" incompleteness, lockstep co-evolution as a signature of a shadowing spec, or the
  SI/TI nodes-and-edges vocabulary.
