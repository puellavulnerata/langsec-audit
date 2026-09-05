# bell-logic-fc-2025

## What it is

Owen M. Bell, Sam M. Thompson and Dominik D. Freydenberger (Loughborough), *Research
Report: Parsing with the Logic FC*, LangSec / IEEE SPW 2025. A survey and position paper,
not an experiment: the data-availability statement says "No data was analysed, captured or
generated for this work." FC is a first-order logic over strings, introduced by
Freydenberger and Peterfreund for information extraction in database theory, whose
variables range over the *factors* (contiguous substrings) of one finite input string. Its
atoms are string equations `x =. α` where α is a string of terminals and variables, and a
distinguished universe variable `s` denotes the whole input. Bell and colleagues argue
that because model checking an FC formula against an input is exactly recognition, FC and
its fragments constitute a declarative alternative to grammars and regexes for input
handling, and that its compositionality gives a framework for combining several parsers
into one verifier. The report surveys the complexity landscape of the fragments (Section
III), positions FC against the LangSec principles (Section V), and sketches the
combination framework (Section VI). No implementation exists; the conclusion describes a
"promising initial prototype" and lists building a real one as future work.

## Claims and figures

- **Model checking is recognition, and it is decidable because the model is finite**
  (Section III). Variables range over the factors of a specific input, so the domain is
  finite; the report contrasts this with string-constraint-solving approaches, where
  satisfiability is the question asked and is hard or undecidable.
- **Full FC model checking is PSPACE-complete** (Theorem 6, citing Freydenberger and
  Peterfreund's Theorem 4.1). Two restrictions buy polynomial time. Bounded *width* — the
  maximum number of free variables in any subformula — gives model checking in
  O(k·m·n^2k), where n is the input length, m the formula size and k the width (Theorem
  7); bounded treewidth implies bounded width. Bounded *quantifier rank*, the nesting
  depth of quantifiers, does the same by limiting the number of nested loops in a top-down
  evaluation.
- **The conjunctive-query fragment is not the cheap one.** FC-CQ, built from atoms,
  conjunction and existential quantification alone, has NP-complete model checking, and
  remains NP-hard even when the input string has length one (Theorem 9, Thompson and
  Freydenberger). Acyclicity — the existence of a join tree — restores polynomial time via
  Yannakakis' algorithm, but only after Freydenberger and Thompson's polynomial-time
  rewriting of each concatenation term into binary terms, which may report that no such
  rewriting exists.
- **FC cannot define all the regular languages** (Section I; the report cites a proof "to
  appear at LICS 2025"). Regular constraints — atoms `x ∈. γ` for a regular expression γ —
  give FC[REG], which is strictly more expressive and captures generalized core spanners.
  Constraints of any kind can be added without changing the complexity results provided
  they are efficient to evaluate.
- **Recursion climbs back up.** FC-Datalog, which extends FC-CQ with Datalog-style
  recursion, captures P (Theorem 11); the companion deck adds that its model checking is
  EXPTIME-complete. Restricted fragments come back down: Linear FC-Datalog captures
  NLOGSPACE, and Deterministic One Letter Lookahead (DOLLA) FC-Datalog captures LOGSPACE
  (Theorem 12, from Bell, Day and Freydenberger, ICDT 2025). The deck names a further
  Strictly Decreasing fragment with linear-time model checking, expressing the palindrome
  language, and states that deterministic regex — regular expressions with backreferences
  whose extended Glushkov automaton is deterministic — can be simulated there.
- **Succinctness is unbounded.** The size blow-up from an FC formula to an equivalent
  regular expression is not bounded by any recursive function (Theorem 4.8 of
  Freydenberger and Peterfreund), and the same holds for the conjunctive-query fragment
  (Theorem 8 of Thompson and Freydenberger). Example 13 is the concrete case: "contains no
  factor `bab`" is `¬∃x : x =. bab` in FC, against the regex `a*(bb*aaa*)*b*(a|ε)` or an
  eight-rule grammar over a binary alphabet, both of which grow as the alphabet grows.
- **Equivalence and satisfiability are undecidable for FC, and remain so for FC-CQ**
  (Section V, citing the same two sources). The report names finding fragments with
  decidable equivalence as its first future-work item.
- **Example 8** works a delimiter-separated-value format in FC[REG]: an FC formula picks
  out records by splitting the universe into prefix, content and suffix and constraining
  each with a regular expression, and a second formula detects a repeated record. The
  report notes an HTTP request has the same shape — request line, headers, blank line,
  body — and the same construction would apply.
- **Section VI, the combination framework.** Every formula defines a relation, and a
  relation symbol can be a placeholder for anything that computes one: another FC formula,
  an FC-Datalog program, a parser built from another model such as a context-free grammar,
  an existing relational database, or a hand-written implementation for something cheap to
  verify such as equal length. The claimed payoff is a "weak equivalence" — to compare two
  such combined recognizers one need only decide the equivalence of the subrelations.
- **Section V's motivation for replacing regexes** cites Michael et al. (ASE 2019) that
  developers find regexes hard to write and interpret, with portability and ReDoS as the
  two named consequences, and argues that explicit composition (`φ3 := φ1 ∧ φ2`) lets the
  time complexity be tested incrementally per component.

## Generalizes

Two things survive outside the formalism, and both are calibrations rather than actions.

**Expressing a prohibition positively is where validators grow and drift.** The `bab`
example is a clean statement of something the corpus argues from closure properties: a
negative condition ("this substring must not occur") is one clause in a logic that has
negation, and an alphabet-sized construction in a formalism that does not. The regex and
the grammar both grow with the alphabet; the formula does not. This is the mechanism
behind denylist regexes that are wrong on the characters nobody thought about.

**Efficient evaluation and decidable comparison are independent axes, again.** FC exhibits
the same split the corpus already draws for PEGs: fragments here reach LOGSPACE and even
linear-time model checking while equivalence stays undecidable for the whole logic and for
its conjunctive fragment. A formalism being fast to run says nothing about whether two
specifications written in it can be shown to agree.

## Specific

Everything else. The fragment zoo — EP-FC, FC-CQ, FC[REG], FC-Datalog, Linear, DOLLA,
DOLLA+, Strictly Decreasing — and the "lenses" (width, treewidth, quantifier rank,
acyclicity and join trees, Yannakakis' algorithm) are internal to the formalism. So is the
comparison with monadic second-order logic, which encodes strings as positions with symbol
predicates and a linear order and cannot compare factors of unbounded length. The DSV/CSV
formula, the constrained-quantifier optimization, and the claim that unsatisfied
subformulas make better error messages than a grammar-based parser can are all
illustrations without measurement behind them.

## Audit actions

None that this paper supports. There is no tool to recommend — the implementation is
future work — no measurement to take, no pattern to grep for, and no calibration that
stops a bad finding. An auditor who reads it and then audits a parser does exactly what
they would have done otherwise.

The nearest thing to an action is a sharpening of advice the corpus already gives: when a
validator's job is to prohibit something and it is written as a positive pattern that has
to enumerate the alphabet, that pattern will be wrong somewhere, and the fix is a
formalism with a complement operation rather than a longer pattern.
`grammar-classification.md` already makes that argument from closure under complement.

## Rules

Rule 1 by way of the fragment hierarchy: the report explicitly maps "principle of least
expressiveness" onto choosing an FC fragment. Rule 2 is claimed in Section V — model
checking is exactly the accept/reject decision, taken before anything else runs — but the
claim is that a declarative formalism has the property by construction, which is the same
thing the corpus already says about generated recognizers and combinator libraries. Rule 3
is where the report is weakest and admits it: equivalence is undecidable for FC and for
FC-CQ, and the Section VI "weak equivalence" only relocates the question to the
subrelations, which may be arbitrary hand-written code.

## Limits

- **No implementation, no evaluation, no data.** The report says so. Every efficiency
  claim is a complexity result from prior work, not a measurement; the only remark about
  running code is that brute force plus range-minimum-query and longest-common-prefix
  structures gave a "promising initial prototype."
- **Every complexity theorem is imported**, from Freydenberger and Peterfreund (ICALP
  2021), Thompson and Freydenberger, Freydenberger and Thompson (ICDT 2022), and Bell, Day
  and Freydenberger (ICDT 2025). This report proves nothing new.
- **The polynomial bounds are polynomial in a parameter that is not small.** O(k·m·n^2k)
  for width k is quadratic only at width 1; the report does not say what width a realistic
  format specification needs.
- **The combination framework is where the guarantees leak out.** Admitting "a by-hand
  implementation" or "an existing relational database" as a relation means the composed
  recognizer's properties are those of its weakest component, and the promised weak
  equivalence requires deciding equivalence of subrelations that may be arbitrary
  programs. The report does not address this.
- **FC is weaker than it first appears**: it cannot define all regular languages without
  regular constraints, so the constraints are not an optional extra for most real formats
  — and they import whatever formalism defines them, along with its own class.
- **The claim that declarative models are easier to compare visually than grammars or
  automata** (Section V) is asserted, attributed to a preference of the authors, and has
  no user study, no example comparison and no metric behind it.
- **Nothing addresses binary formats, length fields, offsets or sessions.** Every worked
  example is text: `banana`, `abⁿabⁿ`, an email address, DSV, and a mention of HTTP.

## Existing coverage

- `grammar-classification.md` already carries the separation this report re-exhibits:
  "Parse time and decidable agreement are separate axes", worked through PEGs, with the
  ladder table's equivalence column and the two lines that matter. It also carries closure
  under complement as the reason a positive validator for a regular language is easy to
  write and prove, using C's format-string syntax as the instance — which is the `bab`
  observation from the other side. Its "Writing the grammar down" section lists the actual
  vehicles (ABNF, ASN.1, Kaitai, combinators over a declared grammar, attribute grammars);
  FC is not a vehicle anyone can use yet.
- `peg-packrat.md` and `parser-combinators.md` cover the declarative-recognizer argument
  in the form projects adopt, including recognition being structurally before processing
  as a property of the code's shape rather than the author's discipline — the same Rule 2
  claim Section V makes for FC.
- ReDoS and catastrophic backtracking are covered per language in `python-idioms.md`,
  `java-idioms.md`, `javascript-idioms.md`, `perl-idioms.md`, `cpp-idioms.md` and
  `lua-idioms.md`, and as a red flag in `grammar-classification.md`.
- Nothing in `references/` mentions FC, document spanners, Datalog, or logic-based
  recognition, and after reading this report nothing needs to.

**Verdict: does not clear the bar.** A survey of a formalism with no implementation, no
measurement and no security evaluation, whose two transferable observations are ones the
corpus already makes from closure properties and from PEGs. Cite nowhere.
