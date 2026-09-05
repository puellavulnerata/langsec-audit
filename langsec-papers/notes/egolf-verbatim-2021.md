# egolf-verbatim-2021

## What it is

Egolf, Lasser and Fisher (Tufts) present Verbatim, a lexer implemented and verified in the
Coq proof assistant. It takes a list of lexical rules — label/regex pairs — and a string,
and tokenizes by repeatedly taking Brzozowski derivatives of each regex over the input,
returning a token list plus whatever suffix it could not process. The correctness target
is the maximal-munch specification: each token is the longest prefix of the remaining
input matching some rule, labelled by the earliest matching rule in the list. Roughly 700
lines of specification and 1200 lines of proof; extracted to OCaml and evaluated as a JSON
lexer. The scope is lexical analysis only — no parser, no security evaluation, no corpus.

## Claims and figures

- The maximal-munch specification is given formally (Section II-C, Figures 3 and 4): the
  first word is the maximal prefix with respect to the rule list, ties broken by the rule
  with the *least index*. `TOKENSNIL` and `TOKENSCONS` make the unlexable remainder an
  explicit output, so the specification itself sanctions partial lexing.
- Soundness, Uniqueness and Completeness are all proved (Section V). Soundness and
  Completeness both carry the hypothesis `rules_are_unambiguous R`: each label maps to
  exactly one regex. The constraint was added to make the proof tractable, and the
  motivating counterexample is `R = [(l1, a*); (l2, b*); (l1, b)]`, where the string `b`
  must be labelled `l2` — the earliest *matching* rule — not `l1`, the earliest label
  associated with any matching rule (Section V-A). Rule lists of that shape are disallowed
  rather than handled.
- Termination is not structural. `lex'` recurses on the suffix returned by `max_pref`,
  which Coq's checker cannot see is shorter, so the function carries an extra parameter
  that is an accessibility proof in the `<` relation on string length, and recurses
  structurally on that proof term (Section IV, Figures 5 and 6).
- The sound-labeling lemma required case analysis over the five-way partition of the rule
  list, producing **625 subgoals**, discharged with nine distinct tactics; 465 of the 625
  fell to one contradiction pattern, 92 to a second, 68 to a third (Section VI).
- Complexity is O(tn) in the number of tokens t and input length n, hence **O(n²)** in the
  worst case, because Verbatim must scan to the end of the input to rule out a longer
  prefix even when the maximal prefix is one character (Section VII). Confirmed
  empirically on a JSON lexer over 30 prefixes of a 60-entry World Bank GDP list, five
  trials each: quadratic regression correlation coefficient 0.99996, on OCaml
  4.11.0+flambda with `-O3`.
- The evaluated JSON lexer does not support escape sequences, and the evaluation data
  contained none (Section VII, footnote 1).
- Verbatim lexes partially by design, for error reporting. Ausaf, Dyckhoff and Urban's
  Isabelle/HOL lexer, the closest comparable, returns `None` if it cannot lex the whole
  string (Section VIII).
- Future work names the two fixes: a DFA-based matcher in place of live derivative-taking,
  and Reps's memoization of unproductive (state, suffix) pairs to reach linear worst case
  (Section IX).

## Generalizes

**Maximal munch is a policy choice with two knobs, and both are auditable.** Any tokenizer
answers two questions: how far does a token extend, and which rule labels it when several
match. Longest-prefix plus earliest-rule is one answer among several, and Verbatim's value
to an auditor is that it makes the pair explicit and shows that the second knob is subtle
enough to force a proof-tractability restriction. Rule *order* is semantically
load-bearing: permuting the list changes the accepted labelling. That is the same finding
as ordered choice in `peg-packrat.md`, arriving at the lexical stage instead of the
syntactic one.

**Partial lexing is a Rule 2 hazard with a type signature.** `lex : String -> list Rule ->
(list Token) * String` hands the caller tokens *and* an unconsumed remainder, and whether
the remainder is an error is the caller's decision. A caller that ignores the second
component accepts trailing garbage. This is the `all_consuming` / `h_end_p` check from
`parser-combinators.md` restated one layer down, and it applies to any tokenizer that
returns a position rather than requiring end of input.

**A verified component's theorem can have a precondition on its configuration, not its
input.** `rules_are_unambiguous` is a constraint on the rule list a deployment supplies. A
rule set violating it compiles, runs, and is unproved. When a codebase uses a verified
generator, the audit question is not only "which artifact is deployed" but "does the
deployed configuration satisfy the theorem's hypotheses."

**Verification is orthogonal to resource bounds.** Verbatim is provably correct and
quadratic. Soundness, completeness and termination — the three properties
`grammar-classification.md` names — say nothing about time, and a verified recognizer can
still be the denial of service. Ask for the complexity claim separately from the
correctness claim, and ask what bounds the input length before the recognizer runs.

## Specific

The Coq mechanics — the `Acc lt` accessibility parameter, structural recursion on a proof
term, the `inj_all` tactic — matter only to someone building in Coq. So do the 625-subgoal
count and the nine tactics, which are proof-engineering data. The derivative algebra
itself (`∂a`, `nullable`) is standard and not an audit artifact. The missing
escape-sequence support is a property of this one experimental JSON lexer.

## Audit actions

- Ask what disambiguation policy the tokenizer implements and whether it is written down:
  longest match or first match, and on a tie, earliest rule, latest rule, or unspecified.
- Treat a reordering of lexer rules or `alt` branches in a diff as a language change until
  tested; the accepted labelling depends on the order.
- Find the tokenizer's return type. If it yields tokens plus a remaining position or
  suffix, find every caller and check that each requires the remainder to be empty.
- Where a verified lexer, parser or generator is in use, read the theorem's hypotheses and
  check the deployed rule set or grammar against them. A violated side condition means an
  unproved component that looks verified.
- Ask for the recognizer's worst-case time separately from its correctness.
  Derivative-based matching with no DFA and no memoization is quadratic in input length,
  and the fix is a bound on input size before the lexer runs, or a different matcher.

## Rules

Mostly **Rule 2**: the unprocessed-suffix output is recognition that deliberately does not
complete, and it pushes the accept-or-reject decision onto the caller. Secondarily **Rule
3**: rule ordering and label ties are exactly where two implementations of the same rule
list diverge, and the paper shows the tie-breaking rule is subtle enough that a proof
assistant balked at it. **Rule 1** only weakly — the recognizer is a regular-language
matcher over a regular rule set, so the power is matched; the quadratic cost is a resource
fact independent of class.

## Limits

- Correctness is relative to the paper's own maximal-munch specification (Figures 3 and
  4). If maximal munch is the wrong policy for a format, Verbatim is provably the wrong
  lexer.
- Soundness and Completeness are proved only for rule lists satisfying
  `rules_are_unambiguous`. Nothing is proved about lists where one label appears on two
  rules.
- No performance is proved. The O(n²) result is an analysis plus one empirical fit, on one
  data set of at most 60 JSON records, on one laptop.
- It is a lexer. There is no parser, and combining it with Lasser et al.'s verified LL(1)
  generator is stated as future work.
- The proofs cover the Coq development; the deployed artifact is OCaml obtained by
  extraction, and the extraction, the OCaml runtime and the compiler are outside the
  proof.
- The security motivation in Section I is a list of citations to CVEs, not a measurement.
  The paper offers no evidence that a verified lexer would have prevented any of them.

## Existing coverage

- `parser-combinators.md` has "'Verified' is a scoped claim; find the scope" with its four
  questions, the end-of-input check as "the single highest-yield check", and Bogk and
  Schöpl's termination-as-a-type-obligation — the same termination problem Verbatim solves
  with well-founded recursion instead of a dependent pair.
- `peg-packrat.md` line 48 notes that PEGs express longest-match tokenization directly
  where CFGs cannot, and covers ordered choice, shadowed branches and the factoring
  identity.
- `grammar-classification.md` supplies the soundness / completeness / termination
  vocabulary and the "class is a worst case" caution.
- `reporting.md` requires recording which property a verification claim covers.
- Nothing in the tree treats lexing as a distinct stage, names maximal munch, or raises
  rule ordering inside a lexer. Nothing anywhere pairs a correctness proof with a
  complexity claim, which is the sharpest thing this paper offers.
