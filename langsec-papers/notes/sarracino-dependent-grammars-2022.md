# sarracino-dependent-grammars-2022

## What it is

John Sarracino (Cornell), Gang Tan (Penn State) and Greg Morrisett (Cornell Tech) extend
regular languages with one operator: monadic bind, written `>>=`, replacing concatenation.
A grammar is `0 | . | p|p | pure v | p >>= f | p*`, where `f` maps a parsed value to the
grammar used for the rest of the input, so a value already parsed decides how the
remainder is parsed. They adapt Brzozowski derivatives to this language, prove the
derivative sound and complete against a big-step parsing relation, mechanize the whole
thing in Coq, build a library of the usual combinators on top of it, and prove functional
correctness of a netstring parser as a case study. The stated motivation is that
data-dependent formats resist formal reasoning, and that the traditional formalisms do not
model the highly optimized low-level parsers that read a value and branch on it. Nothing
is deployed; the artifact is a Coq development
(`github.com/jsarracino/dependent-regular-grammars`).

## Claims and figures

- Syntax and semantics in Figure 1 (Section III-A). Bind subsumes both map and traditional
  concatenation, which are derived in Figure 2 — `p @ f = p >>= (λx. pure (f x))` and `p $
  p' = p >>= (λx. p' >>= (λy. pure (x,y)))`.
- `filter p f = p >>= λx. if f x then pure x else 0` (Section III-A). Semantic validation
  is a derived combinator, not a primitive: predicates over parsed values live inside the
  grammar. `filter_spec` (Figure 10) proves that if `filter p f` parses to `v` then `f v =
  true`. Character matching is likewise derived — `char c = filter pAny (λc'. c = c')` —
  so the derivative and epsilon-interpretation functions contain no ASCII-specific code
  (Section IV-B).
- Kleene star's body must be **productive**: `PStarIter` requires the interior parse to
  consume a nonempty string (Section III-A, following Harper). The consequence, Lemma 3.1,
  is that the only epsilon-interpretation of `p*` is the empty list, which is what keeps
  epsilon-interpretation finite and total and makes the derivative of bind computable.
  Harper's normalization of unproductive regexes into productive ones is **not** adapted
  to dependent grammars in this work (footnote 1, Section III-A), so a grammar with an
  unproductive star body has to be rewritten by hand and no algorithm is given.
- Derivative of bind (Figure 4): `D_c (p >>= f) = (D_c p >>= f) | (alternation over x ∈
  ‖p‖_ε of D_c (f x))`. It is finite exactly because `‖p‖_ε` returns a finite list.
- `parse p s = ‖derivs p s‖_ε`, and Theorem 3.4 gives soundness and completeness in one
  bidirectional statement: `(s,p) ↝ v ⟺ v ∈ parse p s`. Note that `parse` returns a
  **list** of values, possibly with duplicates (Figure 3 caption); alternation is unbiased
  union, and `any ps` "returns the union of all of their parse results... If the
  individual parsers of `ps` are disjoint then the behavior is equivalent" to first-match
  (Section IV-D).
- Smart constructors (Figure 8) are required, not an optimization: "without algebraic
  simplifications, the derivative operator can cause an exponential blow-up to the
  grammar" (Section IV-B). `alt` collapses `pFail`; `bind` collapses `pFail` and `pPure`.
- The simplification `pStar pFail = pFail` is **false** in their semantics and is
  therefore absent, because `pStar pFail` parses the empty string to the empty list while
  `pFail` parses nothing at all (Section IV-B).
- Termination is by construction: the derivative is a total Gallina function. The paper
  contrasts this with data-dependent parser generators, whose "performance is extremely
  unintuitive (indeed, ill-formed grammars can cause them to have nonterminating behavior
  during parsing)" (Section II-B).
- Netstring case study (Section V). `net_str = num >>= net_str_body` with `net_str_body n
  = char ":" $> (repeat n pAny) <$ char ","` (Figure 12). `repeat_spec` proves `repeat n
  p` yields exactly `n` results (Figure 10). `net_str_spec` (Section V-B) is
  bidirectional: `net_str` parses `s` to body `v` iff there is a prefix `s'` with `s = s'
  ++ ":" :: v ++ ","` and `s'` parses under `num` to `length v`.
- The parser covers **one level** of netstring. It does not evaluate interior length
  prefixes or interior separators (Section V-A). The paper works through why:
  `9:ab4:cdef,,` must be rejected if the interior format is two netstrings and accepted if
  it is one or none, so "nested netstrings are not very well defined without having prior
  knowledge of the format structure."
- Performance: `vm_compute` of the parse function took about **60 seconds for a
  1024-character netstring** — "surprisingly tractable but unrealistic for actual parsing
  applications" (Section V-C). No extraction to OCaml was done.
- Proof burden: the netstring correctness proof "was surprisingly involved" for so simple
  a format, needing a new lemma that a parser always consuming `n'` characters makes
  `repeat n p` consume `n*n'`, and the authors judge it "unlikely that our naive proof
  technique could scale to more complicated applications" (Section V-C).
- Related work positioning (Section II-C): built on RockSalt's regular-language formalism;
  less expressive than Danielsson's total parser combinators because left recursion is
  unsupported, with the claim that "the complexity of Danielsson's derivative operator is
  entirely due to supporting left-recursion, and not due to data-dependency."

## Generalizes

**Data dependency has a minimal shape, and it is one operator with a named binding.** The
corpus already treats a format's context-sensitivity as countable when a DDL writes it
down (Parsley's attributes and guards, in `parser-combinators.md`). Sarracino, Tan and
Morrisett push that to its floor: every dependency in the format is a `>>=`, every
dependent value is a bound variable with a visible scope, and everything else is regular.
The audit form is a count. In any grammar artifact — a DDL description, a combinator
program, an ABNF with prose notes — count the constructs where a parsed value is consumed
by later *parsing*, as opposed to later processing. That count is the format's dependency
budget, and each item is a place Rule 3 has to be tested rather than argued.

**Semantic validation is expressible as a grammar construct, so its absence from the
grammar is a finding.** `filter` is not a primitive here; it falls out of bind plus
failure. The consequence for an audit is sharp: if a project's grammar formalism has no
way to write a predicate over a parsed value, then every semantic check is outside the
recognizer by construction, and Step 3's boundary can be drawn no further than the syntax.
Conversely, where the predicate is in the grammar, `filter_spec` is what the contract in
`shotgun-parsers.md` looks like when it is real — a downstream consumer can rely on the
predicate because it is part of what "parsed" means.

**An "obviously equivalent" simplification in a parser is a change to the accepted
language, and the empty input is where it shows.** `pStar pFail = pFail` is exactly the
kind of peephole identity a hand-written fast path or an optimizing parser generator would
apply without comment, and it is wrong: one accepts the empty string, the other accepts
nothing. Whenever an audit meets a fast path beside a general path, or a simplified
grammar beside the specification's, the empty and zero-length cases are the first inputs
to try. This is Step 5's differential hunt applied to an optimization rather than to a
second parser.

**Residual-based recognition without simplification is a resource-exhaustion target.** The
derivative grammar grows as input is consumed, and the paper states the growth is
exponential without algebraic simplification. Any implementation that rewrites its grammar
or its state as it consumes input — derivative parsers, Earley-style item sets,
dynamically constructed matchers — needs the simplification step, and its absence is a
denial of service driven by input length rather than by any single oversized field.

**A repetition whose body can match the empty string is a defect of the grammar, and the
cure is a well-formedness condition rather than a runtime guard.** `peg-packrat.md`
already carries this as the star-loop condition and `parser-combinators.md` as Bogk and
Schöpl's inexpressible empty-string parser. Sarracino et al. are a third instance with a
different mechanism — the semantics simply give no meaning to an unproductive star — and
the same audit question: for every repetition on the input path, can the body succeed
while consuming nothing?

**A length-prefixed container whose interior grammar is not fixed by the format is
ambiguous, and no recognizer can settle it.** The `9:ab4:cdef,,` discussion is a general
statement dressed as a netstring aside. Where a format allows a counted or
length-delimited region whose contents are "whatever the application puts there," two
conforming implementations may parse the same bytes into different structures, and the
disagreement is in the format rather than in either parser. For any nested length-prefixed
format, ask what fixes the interior grammar — a type tag, a profile, an out-of-band
agreement. If nothing does, that is a Rule 3 finding against the specification.

**A parser that returns a set of results has deferred a choice that someone downstream
will make silently.** Alternation here is unbiased, so an ambiguous grammar yields several
parse values and the framework does not pick one. Any consumer that takes the head of that
list has reintroduced an ordering decision with no proof attached — the same defect
`peg-packrat.md` describes for ordered choice, arriving from the opposite direction.

## Specific

- The Coq mechanics: the `parser` inductive indexed by return type, the `Parses` relation
  in `Prop`, proof by inversion on the parse derivation, `vm_compute`, Gallina's totality
  and guardedness check. The Gallina primer (Section IV-A) is tutorial material.
- The exact derivative rule for bind and the finite-epsilon-interpretation argument that
  makes it computable.
- The netstring grammar of Figure 12 and `net_str_spec`.
- The 60-second-per-1024-characters figure. It measures Coq's evaluator interpreting a
  deeply embedded grammar, not the cost of verified parsing; do not quote it as one.
- The claim that the formalism is "strictly less expressive than data-dependent parser
  generators, as regular languages are strictly smaller than context-free languages"
  (Section II-B). See Limits.

## Audit actions

- Where a recognizer rewrites its own grammar or state as it consumes input, ask whether
  simplification is present. Without it, input length drives grammar size and the parser
  is a denial-of-service target independent of any field value.
- For every algebraic simplification, fast path, or "equivalent but faster" branch in a
  parser, test the empty input and the zero-length element against the general path. That
  is where an identity that holds for nonempty strings stops holding.
- For every repetition construct on the input path, ask whether the body can succeed while
  consuming nothing.
- Where the format nests a length-prefixed or counted region, ask what determines the
  grammar of the interior. If nothing does, report the ambiguity against the format, not
  against either implementation.
- Count the places in the grammar artifact where a parsed value decides how later bytes
  are parsed. Report the count. Each one is a differential candidate for Step 5.
- Ask whether the grammar formalism in use can express a predicate over a parsed value. If
  not, every semantic check is downstream of the recognizer by construction, and say so in
  Step 3 rather than listing the checks.
- Where a count field drives a repetition, look for the implementation's version of
  `repeat_spec`: something that establishes the result has exactly `n` elements. A loop
  that can exit early on error and still return a structure has no such property.
- Where a parse can yield more than one result, find the code that picks one.

## Rules

Rule 1: the design is a deliberate, minimal increment of recognizer power — regular plus
one operator — with the productivity restriction on star as the guard that keeps the added
power computable. Rule 2: `filter` inside the grammar, with `filter_spec` as the
machine-checked form of the recognizer's contract; nothing downstream can observe a value
the predicate rejected. Rule 3: the nesting ambiguity is a case where two conforming
parsers may disagree and the format is at fault; the false `pStar pFail` identity is the
same failure inside one implementation, between a grammar and its optimization.

## Limits

- Proof of concept. One format, single-level netstrings, of the authors' choosing. No
  real-world format, no protocol, no corpus, no comparison against an existing parser.
- **The class of dependent regular grammars is never characterized.** The paper's
  assertion that the work is "strictly less expressive" than data-dependent parser
  generators is about the base language being regular rather than context-free, and does
  not survive contact with the case study: netstrings are not context-free (Grosch, Koenig
  and Lucks, already in `context-sensitivity.md`) and are recognized here. Since `f` is an
  arbitrary total Gallina function from values to grammars, the expressive power is
  bounded by totality and nothing else. Do not repeat the "strictly less expressive" line
  as a class claim.
- No left recursion. Alternation is unbiased union, not ordered choice, so nothing in the
  development resolves ambiguity or defines a preferred parse.
- The correctness results are about which values are produced for accepted input. There is
  no claim about rejection behavior beyond the parsing relation getting stuck, no error
  reporting, no error localization, and no analysis of what a partial parse leaves behind.
- Nothing about memory safety, resource bounds, or an executable artifact. The parser runs
  inside Coq; extraction was not done, and 60 s per kilobyte is the only performance
  number.
- The proof burden is acknowledged by the authors not to scale, on a format of four
  constructs.
- Harper's productivity normalization is not adapted, so the well-formedness restriction
  on star is a constraint the grammar author must satisfy manually.
- The netstring parser is single-level by design. The interesting half of the calc-regular
  problem — nested lengths, and the `5:9999:,` overhang in `context-sensitivity.md` — is
  explicitly left to future work.

## Existing coverage

- `context-sensitivity.md` carries the whole netstring background: the Grosch/Koenig/Lucks
  pumping-lemma proof that netstrings are not context-free, the accumulator recognizer,
  the self-delimiting-length condition (and why netstrings fold the colon into the
  number), the nesting-bound chain with `5:9999:,` as the attack, and the leading-zeros
  defect in Bernstein's own sample implementation. Sarracino et al.'s parser is exactly
  the unnested case that file says the security argument holds for.
- `parser-combinators.md` has "Termination as a type obligation" (Bogk and Schöpl's
  dependent-pair result type, `many` as one-or-more), "'Verified' is a scoped claim; find
  the scope" with its three questions, the DDL section including "A DDL makes the
  context-sensitivity countable" (Parsley), and the honest-costs list. The counting
  argument above belongs against the Parsley passage; the smart-constructor point is new.
- `peg-packrat.md` has the star-loop condition, the empty-matching-body grep, and ordered
  choice with its shadowed branches.
- `grammar-classification.md` cites the calc-regular paper in its sources.
- `differentials.md` has "a fast path beside a general path" as a differential site; the
  `pStar pFail` case is that pattern arising from an optimization rather than a second
  implementation.
- Nothing in `references/` currently discusses derivative-based parsing, residual
  grammars, grammar blow-up as a resource-exhaustion mechanism, or parsers that return a
  set of parse results.
