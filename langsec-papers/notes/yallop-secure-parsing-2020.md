# yallop-secure-parsing-2020

## What it is
Jeremy Yallop's LangSec 2020 keynote (48 slides) on joint work with Neel Krishnaswami,
presenting `asp`: a parser-combinator library whose type system statically rejects every
ambiguous grammar, so that a parser which compiles is guaranteed deterministic and
linear-time, and whose performance objection is answered by staged compilation. The talk
runs in four parts — why combinators are attractive and why they misbehave; a typed
algebra of context-free expressions that decides the ambiguity question; staging to remove
the abstraction overhead; and open problems in verifying staged code. It is a talk about a
published system, with a live demonstration of the pathology and a throughput benchmark
against yacc.

## Claims and figures
- The appeal of combinators, stated as two properties: parsers resemble BNF (`sexp =
  (lparen >> star sexp >> rparen) ⊕ atom` beside `sexp ::= LPAREN sexp* RPAREN | ATOM`),
  and parsers are ordinary functions.
- The pitfalls, stated as two: **"declarative? not in practice"**, illustrated by writing
  `p ⊕ q ≢ p ⊕ q` — the combinator expression does not obey the equations the grammar
  notation it resembles obeys; and **complexity "exponential (or worse)"**, shown as a
  curve and backed by a live demonstration.
- `asp`'s four stated aims together: **conventional interface, unsurprising semantics,
  guaranteed determinism, competitive performance.**
- The interface is an abstract grammar of context-free expressions: `chr`, `eps`, `seq`,
  `bot`, `alt`, `fix`, `map`, over arbitrary token types, from which `option`, `star`,
  `plus` and infix operators are defined as ordinary user code. A parser is obtained by
  `parser : α t → (char Stream.t → α)`, over an imperative stream, and **it may fail** —
  the failure being at parser-construction time, not at parse time.
- The four-way quiz that motivates the type system, with `asp`'s verdicts: `alt` of `'a'`
  and `'b'` accepted; `alt` of `'a'` and `'a'` **rejected as disjunctive
  non-determinism**; `seq (chr 'a') (option (chr 'b'))` accepted; `seq (option (chr 'a'))
  (option (chr 'a'))` **rejected as sequential non-determinism**. Also rejected: left
  recursion, and grammars that are not left-factored.
- Context-free expressions have a denotational semantics over sets of strings, with `fix`
  interpreted as the union of the ascending chain `L₀ = ∅`, `Lₙ₊₁ = f(Lₙ)`.
- **CFEs form an idempotent semiring**, and the talk lists the laws: associativity and
  commutativity of `∨`, `⊥` as its unit, idempotence `g ∨ g = g`, associativity of `·`
  with `ε` as unit, distribution of `·` over `∨` on both sides, and `⊥` annihilating `·` —
  plus equations for `µ`. This is the contrast with the pitfall slide: the algebra a
  reader expects of a grammar actually holds here.
- Types are triples `τ ∈ { NULL : 2; FIRST : P(Σ); FLAST : P(Σ) }` — whether the language
  contains the empty string, the set of possible first characters, and a follow-set. Joins
  are componentwise: `NULL = τ₁.NULL ∨ τ₂.NULL`, `FIRST` and `FLAST` are unions.
- **The apartness predicate is the whole mechanism**: `τ₁ # τ₂ ≜ (τ₁.FIRST ∩ τ₂.FIRST = ∅)
  ∧ ¬(τ₁.NULL ∧ τ₂.NULL)`, with the property that if `L ⊨ τ` and `M ⊨ τ′` and `τ # τ′`
  then `L ∪ M ⊨ τ ∨ τ′`. The alternation typing rule carries `τ # τ′` as a side condition,
  which is precisely what makes the two ambiguous examples above untypeable. The system is
  described as a **syntactic type system for LL(1) grammars**, with semantic soundness
  (`Γ; ∆ ⊢ g : τ` and well-formed environments imply `⟦g⟧ ⊨ τ`) and **type inference
  requiring no annotations, even for fixed points.**
- The parsing algorithm derived from a typing derivation is given, dispatching on whether
  the next character is in one branch's `FIRST` or the other's, and is **sound and
  complete — it parses exactly the words of the language.**
- **Guarantee: well-typed parsers do not back-track, hence linear time.** The talk then
  notes yacc is also linear-time and the remaining gap is constant-factor.
- Staging closes that gap. The argument is stated as `abstraction ⇒ overhead` versus
  `abstraction + staging ⇒ no overhead`: specialize the code once the grammar is known,
  quoting the code that touches the input stream and evaluating everything that depends
  only on the grammar. A binding-time improvement makes this pay — CPS-convert `if peek
  stream == 'a' then e` into `peek (fun c → if c == 'a' then e) stream`, so `c` becomes a
  static character, expand the test into a match over the alphabet, then **prune the match
  using the types**, leaving only the branches the FIRST sets permit.
- The result, on a throughput chart with no printed values (axis marked to 40 MB/s): on
  `arith`, unstaged is near 1 MB/s, yacc around 11 and staged around 14; on `sexp`,
  unstaged near 1, yacc around 28 and **staged around 42**. The slide's title is "faster
  than yacc!".
- Two open problems. **Heterogeneous staging**: a homogeneous system (host language =
  target language) forces one language to be both expressive enough for the types and
  low-level enough to be fast, and limits both guarantees and performance; generating a
  lower-level target from a higher-level host is the proposal. **Verified staging**:
  relating parser operations and their algebraic properties (`seq p (seq q r) ≅ seq (seq p
  q) r`) to a typed interface to C with a reduction semantics, so that a staged program
  can be verified.

## Generalizes
The central result is not about OCaml or about this library, and it is directly usable:
**ambiguity in a recognizer can be a compile-time error rather than a review item.** The
corpus already tells an auditor to look for ordered choice whose branches overlap, for
alternatives whose arrangement in the source changes the accepted language, and for
backtracking that makes complexity input-dependent. Krishnaswami and Yallop show those are
all decidable properties of the grammar, computable from three small facts per production
— nullability, first set, follow set — and enforceable by a type checker with full
inference. That changes what an audit can *ask for*: not "please review the ordering of
these alternatives" but "please use a recognizer construction in which an overlapping
alternation does not compile".

Three consequences transfer to codebases that will never adopt `asp`:

**The two named failure shapes are a grep-shaped checklist.** *Disjunctive
non-determinism*: two alternatives whose first sets intersect — in a hand-written parser,
two `case` arms or two `if` branches that can both match the same next token, resolved by
order. *Sequential non-determinism*: two adjacent optional or repeated elements drawn from
overlapping character sets, so the boundary between them is not determined by the input —
`seq (option a) (option a)` is the minimal instance, and every "optional whitespace then
optional separator" in a real format is a candidate. Both are findings without any tool.

**Determinism and linear time are the same property.** The guarantee here is that a
well-typed parser never backtracks, and linear time is a corollary. So when a codebase's
recognizer has a complexity question, the underlying question is whether its grammar is
ambiguous, and fixing the ambiguity fixes the complexity. That is a better recommendation
than a step limit, and it connects the algorithmic-complexity findings to the
grammar-classification ones rather than leaving them as separate issues.

**The performance objection has an answer.** Combinator and generated parsers are commonly
refused on speed. A staged combinator library beating yacc on both benchmarks is a data
point to cite, and the mechanism — specialize away everything that depends only on the
grammar, prune the resulting dispatch with the grammar's own first sets — explains why the
speed and the safety come from the same place rather than trading off.

Finally, the semiring laws are worth carrying as an expectation: the algebra a grammar
notation implies (choice commutes, sequencing distributes over choice) is a property a
recognizer construction either has or does not, and a library where it does not is a
library where the source order is part of the language definition.

## Specific
`asp` is an OCaml library using MetaOCaml-style staging, and the benchmark figures are for
two small grammars in that setting. The type system is for **LL(1)** grammars — the
restriction is the source of the guarantee, and it means grammars that a human would
consider reasonable but that are not left-factored, or are left-recursive, must be
rewritten before they can be expressed. The heterogeneous-staging and verified-staging
material is future work with no results.

## Audit actions
- For each alternation in a recognizer — combinator `alt`, PEG ordered choice, a `switch`
  on a discriminator, a chain of `if` tests — compute the first sets of the branches and
  check they are disjoint, and check that at most one branch is nullable. An intersection
  means the accepted language depends on branch order, which is a silent protocol change
  waiting for a refactor.
- For each place two optional or repeated elements are adjacent, ask what determines the
  boundary between them. If both can match the same next token, the parse is ambiguous and
  whatever the code does is a policy nobody wrote down.
- Where a parser's worst-case complexity is a concern, ask first whether the grammar is
  ambiguous rather than reaching for a step or depth limit. `peg-packrat.md` and
  `parser-combinators.md` have the memoization and step-limit answers; this supplies the
  root-cause one.
- When recommending a combinator library or a generator, ask what it guarantees about
  ambiguity. Most guarantee nothing and resolve overlap by order; a library that rejects
  overlapping alternations at construction time is a materially different recommendation
  and worth naming as such.
- When a team refuses generated or combinator parsing on performance grounds, ask for the
  measurement, and cite staged combinators outperforming yacc as evidence that the
  trade-off is not inherent.
- Where a parser is constructed at run time from a grammar value, check whether
  construction can fail and whether that failure is handled — in `asp` the ambiguity check
  fires at `parser` construction, which is a different failure mode from a parse error.

## Rules
Rule 1: the type system is a mechanical enforcement that the recognizer stays inside
LL(1), which is the weakest useful class above regular and exactly the "recognizer no
stronger than the language" half of the rule, made into a compile-time obligation. Rule 3:
an ambiguous grammar is a grammar two implementations can resolve differently, so ruling
out ambiguity statically removes a differential's precondition rather than testing for its
consequences.

## Limits
LL(1) only. Every guarantee here — determinism, linear time, soundness and completeness of
the parsing algorithm — is conditional on the grammar being expressible in that class, and
formats that are not (anything needing more than one token of lookahead, anything
genuinely context-sensitive, anything with data-dependent lengths) get no help from it.
Rejecting left recursion and non-left-factored grammars means real grammars must be
rewritten, and the deck does not report what that costs. The benchmarks are two small
grammars, `arith` and `sexp`, with values read off an unlabelled chart; there is no
comparison on a large real-world format and no memory measurement. The correctness results
are about the parser matching the grammar's denotation — they say nothing about whether
the grammar matches a specification. Nothing here addresses semantic actions, error
reporting, error recovery, or streaming input. Verified staging is stated as an open
challenge, so the staged output is *not* covered by the proofs that cover the unstaged
semantics.

## Existing coverage
`peg-packrat.md` is the closest file and covers the ordered-choice problem from the PEG
side — shadowed branches, the factoring identity that does not hold, and rewriting a
choice to be order-independent — and it covers the linear-time claim and its
preconditions. `parser-combinators.md` lists "Ordering in `choice`/`alt`" as a check and
points at `peg-packrat.md` for the rest. `grammar-classification.md` states that
unambiguous context-free grammars are exactly the deterministic ones and that deciding
ambiguity for an arbitrary CFG is undecidable. **What none of them say is that for a
restricted class the question is decidable, cheap, and enforceable by a type checker with
inference** — which turns the corpus's existing "check the ordering by hand" advice into
"ask why the construction permits the ordering to matter". The FIRST/FLAST/NULL apparatus,
the apartness predicate, the two named non-determinism shapes, and the staging benchmark
are all absent from the tree. `parser-combinators.md`'s "Honest costs" section, which says
sequential alternatives are slower than table dispatch and that nom benchmarks near
hand-written C, is where the staging result belongs.
