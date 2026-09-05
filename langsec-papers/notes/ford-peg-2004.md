# ford-peg-2004

## What it is

Bryan Ford's POPL 2004 paper introducing parsing expression grammars: a recognition-based,
rather than generative, formal foundation for machine-oriented syntax. The argument is
that Chomsky's generative grammars were built to model natural language, that their
ability to express ambiguity is the wrong tool for formats meant to be precise, and that
ambiguity in a CFG is both hard to avoid and the reason general CFG parsing is inherently
super-linear. A PEG replaces unordered alternation `|` with prioritized choice `/`, adds
greedy repetition and syntactic predicates, and thereby defines a language by a procedure
that decides membership rather than by a system that generates strings. §2 gives the
informal treatment with worked examples; §3 the formal semantics and the decidability
results; §4 the reductions to Birman's TDPL and GTDPL, including a predicate-elimination
procedure that proves those two systems equivalent in recognition power; §5 open problems;
§6 related work. This is the paper the corpus cites for prioritized choice and its
consequences; the packrat algorithm and its costs are in Ford's two 2002 papers.

## Claims and figures

- **Prioritized choice (§1, §2).** `e1 / e2` tries e1, and on success takes it
  unconditionally. `A → a b | a` and `A → a | a b` are the same CFG, while `A ← a b / a`
  and `A ← a / a b` are different PEGs, and in the second the `a b` branch never succeeds
  on input starting with `a`.
- **Greedy repetition (§2).** `?`, `*` and `+` are greedy, not nondeterministic, and never
  give back what they consumed. "The expression `a* a` for example can never match any
  string." Longest match is therefore the default, which is why a PEG can express lexical
  syntax that a CFG cannot.
- **Syntactic predicates (§2).** `&e` matches e and backtracks, keeping only success or
  failure; `!e` succeeds exactly when e fails. Predicates may contain arbitrary parsing
  expressions, so lookahead is unbounded. §3.2 desugars `&e` to `!(!e)`, `e?` to `e/ε`,
  `e+` to `e e*`, and a character class to an ordered choice over its terminals.
- **One grammar, no lexer (§2.1).** Figure 1 is a complete PEG for PEG syntax, lexical and
  hierarchical together. CFGs cannot express the greedy rule for identifiers or the
  negative constraints in string literals; regular expressions cannot express recursion.
  Whitespace is handled by a `Spacing` nonterminal attached to each token by convention.
- **Tokens can depend on hierarchical context (§2.2).** The C++ `vector<vector<float> >`
  problem disappears in a unified PEG, because `>>` can be one token or two depending on
  where it appears. Ford's own warning follows immediately: "a powerful syntax description
  paradigm also means more rope for the careless language designer to hang himself with",
  and the traditional token behaviour is recoverable as `LANGLE <- !LSHIFT '<' Spacing`.
  Nestable Pascal comments, which no regular expression can describe, are one line:
  `Comment <- '(*' (Comment / !'*)' .)* '*)'`.
- **Prose meta-rules in specifications are unresolved ambiguity (§2.3).** Dangling ELSE is
  handled by ordering the alternatives. C++ resolves statement-versus-definition with an
  informal rule that "such a sequence is always interpreted as a definition if possible";
  Haskell resolves lambda, let and conditional syntax with an informal longest-match rule.
  Ford's point is that PEGs let these be stated in the grammar; the audit's point is that
  the meta-rule marks the spot.
- **Reordering alternatives is undecidable in general (§2.3).** Whether two alternatives
  in a `/` expression can be swapped without changing the language "is often obvious, but
  sometimes is not, and is undecidable in general."
- **Success does not mean consumption (§2.4, §3.4).** `L(G)` is the set of strings on
  which the start expression *succeeds*; nothing requires the input to be consumed.
  Without the final `EndOfFile` in Figure 1, "any ASCII file starting with at least one
  correct Definition would be interpreted as a 'correct' grammar, even if the file has
  unreadable garbage at the end." `EndOfFile <- !.` is the fix.
- **Left recursion is degenerate (§2.4).** Direct or mutual, it is unavailable in PEGs as
  in top-down parsing generally. Ford treats it as no great loss because repetition
  operators express what left and right recursion express in a CFG.
- **PEGs are purely syntactic (§2.4).** "Like a CFG, a PEG is a purely syntactic
  formalism, not by itself capable of expressing languages whose syntax depends on
  semantic predicates." Java has a unified PEG; C and C++ need an incrementally built
  symbol table to distinguish identifiers from typedef names; Haskell needs a separate
  pipeline stage for layout.
- **Parsing is a function, not a relation (§3.3).** For any expression and input there is
  exactly one outcome and one step count: `⇒G` is proved to be a function. A successful
  outcome is always a prefix of the input. There is no ambiguity for a PEG to resolve —
  order resolves it silently instead.
- **The ∗-loop condition (§3.3).** "A repetition expression `e*` does not handle any input
  string x on which e succeeds without consuming input." The scope is per input string,
  not per grammar: an expression that matches empty only on some inputs makes `e*` hang
  only on those.
- **Closure and non-context-freeness (§3.4).** Parsing expression languages are closed
  under union, intersection and complement, with explicit constructions: `e1S / e2S` for
  union, `&e1S e2S` for intersection, `!e1S` for complement. The class includes
  non-context-free languages; `aⁿbⁿcⁿ` is given as `D ← &(A !b) a* B !.` over `A ← aAb/ε`,
  `B ← bBc/ε`.
- **Emptiness and equivalence are undecidable (§3.4).** Emptiness by reduction from Post's
  correspondence problem, using intersection closure; equivalence follows from emptiness.
- **Completeness is undecidable, well-formedness is not (§3.5, §3.6).** A grammar is
  *complete* if its start expression either succeeds or fails on every input — i.e. never
  loops. That is undecidable. *Well-formedness* — no left recursion, and no repetition
  over a body that can succeed consuming nothing — is a structural property computed by
  fixed-point iteration, and every well-formed grammar is complete. It is conservative: "a
  grammar can have left-recursive rules but still be complete if its degenerate loops are
  actually unreachable."
- **The `⇝` simulation relation (§3.5).** The machinery under well-formedness is a
  three-valued abstraction of parsing that ignores the input: `e ⇝ 0` means e might
  succeed consuming nothing, `e ⇝ 1` that it might succeed consuming at least one
  terminal, `e ⇝ f` that it might fail. Thirteen rules, computed to a fixed point over the
  grammar's finite expression set. This is the decidable answer to "can this expression
  succeed without consuming input", which is the question behind both the hang and the
  accepts-everything failure below.
- **Grammar identities (§3.7).** Sequence and choice are associative. Sequence distributes
  into choice on the left but *not* on the right: `e1(e2/e3) ≡ (e1e2)/(e1e3)`, while
  `(e1/e2)e3 ≢ (e1e3)/(e2e3)` — the counterexample is e1 succeeding and e3 failing, where
  the factored form fails outright and the distributed form goes on to try e2. Predicates
  move left within a sequence: `e1 !e2 ≡ !(e1 e2) e1`. A choice is commutative **if** its
  alternatives are disjoint, and any choice can be forced disjoint:
  `e1 / e2 ≡ e1 / !e1 e2 ≡ !e1 e2 / e1`, the latter two being disjoint.
- **Reductions (§4).** `e*` is eliminated by a *right*-recursive nonterminal
  `A ← e A / ε`. Predicates can be eliminated from any well-formed, repetition-free
  grammar whose language excludes ε, in three stages. Any PEG reduces to GTDPL, whose
  single composite form is `A ← B[C,D] ≡ B C / !B D`; any predicate-free PEG reduces to
  TDPL, described as "the PEG analog of Chomsky Normal Form". The corollary at §4.4.1: a
  linear-time parser can be constructed for any PEG on a reasonable random-access machine,
  by reducing to GTDPL and using Aho and Ullman's tabular technique. §4.4.2 concludes TDPL
  and GTDPL are equivalent in recognition power, which the abstract calls "an unexpected
  result contrary to prior conjectures".
- **The empty-string limitation (§4.2.4).** In a predicate-free, repetition-free grammar,
  an expression matches the empty string *iff* it matches all input strings and produces
  only ε results — so `ε ∈ L(G)` implies `L(G) = VT*`. A start expression that can succeed
  consuming nothing accepts everything.
- **Open problems (§5).** Birman's transformation turns loop failures caused by grammar
  circularity into ordinary recognition failures, by building run-time circularity checks
  into the grammar rather than deciding statically — so any PEG can be made complete. A
  conservative disjointness test would justify adding an unordered `|` operator that a
  tool could check, letting a designer assert order-independence and have it verified.
  Whether there is any context-free language no PEG recognizes is unproven.
- **Related work (§6).** ANTLR and the Parsec combinator library "conform to this model in
  practice, if perhaps unintentionally", and "generally use 'naive' backtracking methods
  that risk exponential runtime in worst-case scenarios". The and-predicate is Parr's; the
  not-predicate "appears to be new".

## Generalizes

Everything formal in this paper generalizes, because it is about the formalism rather than
a format — and it applies to every backtracking recursive-descent parser, not only to ones
whose authors said "PEG". The corpus already carries the main lines. What is worth adding:

**A grammar's top level can accept everything by accident.** Two of the paper's results
compose into one check: `L(G)` is defined by success rather than consumption (§3.4), and a
start expression that can succeed consuming nothing accepts every input (§4.2.4). Combined
with a missing end-of-input terminator, a parser built entirely out of optional elements
is not a lax parser — it is a parser with no accept condition at all.

**"Can this succeed without consuming?" is a cheap decidable question.** The `⇝` relation
answers it by fixed-point iteration over the grammar (§3.5), and it is the question behind
the hang (`e*` over an empty-matching body), the accepts-everything case above, and the
soundness of the `e1/e2 ≡ e1/!e1 e2` rewrite. A codebase whose grammar is a walkable data
structure can answer it; one whose grammar is composed closures cannot.

**A separate lexer is a second grammar, and therefore a differential.** The paper's case
for unified grammars (§2.1) is expressiveness, but the security consequence follows: a
format whose reference implementation tokenizes context-dependently — `>>` as one token or
two — cannot be reproduced by an implementation with a context-free scanner in front, and
the disagreement will be at the token boundary, where nobody looks. Conversely, a unified
grammar removes the boundary entirely.

**Prose meta-rules in a specification mark the ambiguity the format never removed.**
"Longest match", "interpreted as a definition if possible", "the parser should prefer" —
Ford names C++ and Haskell as living examples (§2.3). Every such clause is a place where
two conforming implementations may differ, and unlike a SHOULD clause it is not phrased as
optional, so it does not show up in the usual sweep for specification ambiguity.

**A parser that needs a symbol table is outside the formalism.** C and C++ cannot be given
a PEG because the typedef distinction requires state accumulated during the parse (§2.4).
So where a parser consults or mutates a table mid-parse, none of the guarantees in this
paper apply to it — not the linear time, not the well-formedness analysis, not
determinism. This is the same escape hatch as a predicate callback attached to a grammar,
seen from the formalism's side.

**Converting a loop failure into a recognition failure is a general technique** (§5),
independent of PEGs: run-time circularity checks in place of a static decision. It is
exactly what Bogk and Schöpl's visited set does for PDF's reference cycles, and Ford's
framing supplies the reason the same move keeps reappearing — the static question is
undecidable and the dynamic one is not.

## Specific

The reduction machinery of §4 — the g0/g1 splitting functions, the d, n, h0 and h1
transformations, the three-stage predicate elimination — is a proof technique for
establishing TDPL/GTDPL equivalence. It is not something an auditor uses, and its results
(the reductions exist; linear-time parsing follows) are what carry.

Figure 1's grammar for PEG syntax, the `Spacing`-per-token convention, and the C++ and
Haskell design examples are illustrations of a notation, not properties of formats an
audit will meet.

The desugaring rules (§3.2) are about the concrete-to-abstract mapping in this paper's
formalism. The one with any downstream use is `&e ≡ !(!e)`, which means counting "the
predicates in this grammar" is counting `!`.

## Audit actions

- Ask whether the top-level parser can succeed while consuming nothing. If the start rule
  is a sequence of optionals, or a choice with an empty alternative, the parser accepts
  every byte string, and the missing end-of-input check is then not a laxness but a total
  absence of an accept condition.
- Where the grammar exists as inspectable data, run or ask for the well-formedness check
  before fuzzing for hangs: no left recursion through the indirection points, no
  repetition over a body that can match empty. It is a fixed-point iteration, not a
  search. Where the grammar is only composed closures, report the missing check rather
  than the individual loops.
- Treat the check as conservative when it *fails*. A left-recursive rule whose loop is
  unreachable is a well-formedness failure and not necessarily a bug, so a rejected
  grammar needs a reading, not an automatic finding.
- Where a format is implemented once with a lexer and parser and once scannerlessly — or
  once with a hand-written tokenizer and once with a regex split — put the token boundary
  on the differential list. The disagreements are `>>` versus `> >`, greedy identifiers,
  and anything a comment or string literal can contain.
- Grep the specification, not just the code, for ambiguity resolved in prose: "longest
  match", "if possible", "prefer", "shall be interpreted as". Each is an unresolved
  grammar ambiguity handed to implementers, and belongs in the report as a finding against
  the format.
- Where the parser consults or updates a table during the parse (a symbol table, a
  declaration set, a dictionary of already-seen ids), say so explicitly in Step 2: the
  recognizer is not a PEG and inherits none of the guarantees, whatever library it is
  written in.
- When a hang is fixed by a visited set or a re-entry check, record it as the general
  technique it is — converting a loop failure into a recognition failure — and note that
  it changes the accepted language.

## Rules

Rule 1 — predicates take a grammar off the context-free ladder, so "context-free with a
bit of lookahead" is a misclassification and the predicates should be counted and
justified; the `⇝` and well-formedness analyses are the decidable part of asking how much
power the recognizer has. Rule 2 — the language is what succeeds, not what is consumed, so
an end-of-input terminator is what makes a PEG parser a recognizer of the whole input
rather than of a prefix. Rule 3 — linear-time parsing and decidable agreement are separate
axes: every PEG parses in linear time, and emptiness and equivalence of PEGs are both
undecidable, so a fast recognizer is no evidence that two implementations agree.

## Limits

- The paper proves that disjointness *implies* commutativity of a choice (§3.7), not the
  converse. Two overlapping alternatives that consume the same amount on the overlap still
  commute. Disjointness is a sufficient condition and a forcible one, not a
  characterization.
- The ∗-loop condition (§3.3) is scoped to input strings on which the body succeeds
  consuming nothing, not to the grammar as a whole.
- Well-formedness is sufficient for completeness, not necessary (§3.6).
- The linear-time corollary (§4.4.1) is about what can be constructed: it requires a
  tabular or memoizing parser on a random-access machine. A naive backtracking PEG parser
  is not linear, as §6 says of ANTLR and Parsec. The space cost is not discussed here; it
  is in the 2002 packrat papers.
- The class relationships are not settled. PEGs express all deterministic LR(k) languages
  and some non-context-free languages, and Ford says the incomparability of the two
  classes is "strongly suggested" but that a proof that some context-free language is not
  a PEG "appears surprisingly elusive" (§1, §5).
- The paper offers no security analysis, no implementation measurements, no corpus and no
  vulnerability. The only performance statement is the linear-time corollary.
- The claim that context-free languages are not closed under intersection and complement —
  the natural companion to §3.4 — is not in this paper. It is standard, but it is not
  Ford's.
- Nothing here supports a claim about how PEG *libraries* behave. The paper is about the
  formalism; the library-level facts in the tree (memoization, iterative combinators,
  memory constants) come from the 2002 papers.

## Existing coverage

Heavily covered, and correctly attributed. `peg-packrat.md` is built on this paper:
ordered choice and its three consequences (lines 9–42), greedy repetition and the ∗-loop
condition (44–57), left recursion (59–64), completeness against well-formedness (66–85),
success rather than consumption with the `EndOfFile` example (87–100), predicates and
closure with `aⁿbⁿcⁿ` (102–122), and linear time beside undecidable equivalence (124–138).
The `## Sources` entry at 240–244 lists exactly these. `grammar-classification.md`:39–45
repeats the linear-time-versus-agreement point with a pointer here.

Checking the prose against the paper:

- **Supported.** `peg-packrat.md`:11–16 (the `a b / a` pair, §1), 38–42 (left- but not
  right-distribution, §3.7, with the counterexample reasoning intact), 44–50 (`a* a`, §2),
  59–64 (left recursion direct and mutual, §2.4), 66–73 (completeness undecidable,
  well-formedness decidable by fixed point and implying it, §3.5–§3.6), 87–92 (`L(G)` by
  success and the missing `EndOfFile`, §2.4 and §3.4), 104–107 (closure under intersection
  and complement, `aⁿbⁿcⁿ`, §3.4), 128–132 (linear time for every PEG, §4.4.1; emptiness
  and equivalence undecidable, §3.4), 142–146's ANTLR-and-Parsec sentence (§6 — the same
  claim is in this paper as well as the packrat work).
- **Overstated.** `peg-packrat.md`:31–32, "They commute exactly when their match sets are
  disjoint". §3.7 proves only that disjointness is sufficient: "A choice expression
  `e1/e2` is commutative if its subexpressions are disjoint", and the proof shows order
  can matter only when both succeed and consume *different amounts*. Overlapping
  alternatives can commute. Proposed wording: "They commute whenever their match sets are
  disjoint, and disjointness is not decidable" — which loses nothing the section then
  uses, since the forcing rewrite at 34–36 is exactly right.
- **Overstated in scope.** `peg-packrat.md`:52–54, "the formalism … declares such grammars
  to handle no input at all". The §3.3 theorem is per input string: `e*` fails to handle
  exactly those x on which e succeeds consuming nothing. A grammar containing such a
  repetition can still handle every other input, and being incomplete is not the same as
  handling nothing. The concrete examples that follow (`h_many(h_optional(p))` and
  friends) are cases where the body matches empty at every position, so the practical
  advice is unaffected. Proposed wording: "declares that such a repetition handles no
  input on which its body can match empty".
- **Supported but attributed loosely.** `peg-packrat.md`:105–107, "which the context-free
  languages do not have". True and standard, but not stated in this paper; §3.4 only
  proves closure for parsing expression languages. If a citation is ever attached to that
  clause it should not be Ford.
- **Correctly separated.** The packrat section (140–188) draws on the 2002 thesis and ICFP
  paper, and the `## Sources` block splits the three Ford items accurately: the memory
  constants to ICFP, the iterative-combinator point to the thesis, and only the formal
  results to this paper. Nothing in the packrat section is falsely resting on POPL 2004.

What is in the paper and not in the tree: the `⇝` relation as the decidable
"can-succeed-consuming-nothing" analysis under well-formedness; §4.2.4's result that a
start expression able to succeed on nothing accepts everything; the unified-grammar
argument and the lexer boundary as a differential; prose meta-rules in specifications as
unresolved ambiguity; the symbol-table exclusion (§2.4) as the formalism's own statement
of where its guarantees stop; and Birman's run-time-circularity-check transformation (§5),
which is the general form of the visited-set fix recorded in `context-sensitivity.md`.
Those are the Audit actions above.
