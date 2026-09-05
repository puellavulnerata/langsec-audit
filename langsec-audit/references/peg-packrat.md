# PEGs and packrat parsing

Read this alongside `parser-combinators.md` whenever the recognizer is a combinator
parser, a PEG grammar, or any backtracking recursive-descent reader — which covers
Hammer, nom, Parsec and their descendants, and a great many hand-written top-down parsers
whose authors never used the word. That file covers the engineering. This one covers the
formalism underneath, which settles several questions the engineering cannot.

## Ordered choice is the whole difference

A parsing expression grammar looks like EBNF with `/` where you expected `|`, and the
substitution is not cosmetic. CFG alternation is unordered: `A → a b | a` and `A → a | a
b` describe the same language. PEG choice is **prioritized** — alternatives are tried left
to right and the first success is taken unconditionally — so `A ← a b / a` and `A ← a / a
b` are different grammars, and in the second the `a b` branch is never taken on any input
starting with `a`.

Three consequences the audit can act on.

**Order is semantics, so reordering alternatives is a change to the accepted language.**
Any diff that moves a branch of a `choice` / `alt` / `h_choice` should be reviewed as a
protocol change. It will not show up as a behavioral difference in any test whose inputs
all match the same branch either way.

**A shadowed alternative is dead grammar that looks live.** Where an earlier branch always
succeeds on the inputs a later branch would have matched, the later one is unreachable —
but its combinator is still constructed and still on the call path, so neither line
coverage nor grep finds it. The usual shape is a shorter alternative placed ahead of a
longer one that extends it, which silently truncates every long match.

**Whether two alternatives commute is undecidable in general.** Ford proves disjoint match
sets *sufficient* for commutativity, not necessary, and disjointness of two PEGs is itself
undecidable. There is
still a mechanical move worth recommending where the author plainly meant the alternatives
to be unordered: `e1 / e2` is equivalent to `e1 / !e1 e2`, which forces disjointness and
makes order irrelevant. If that rewrite changes what the parser accepts, the original was
order-dependent and somebody needs to know which branch was winning.

One identity is worth carrying separately, because it breaks a refactor that looks
routine. Sequence distributes into choice on the left but **not** on the right:
`e1 (e2 / e3)` equals `(e1 e2) / (e1 e3)`, but `(e1 / e2) e3` does *not* equal
`(e1 e3) / (e2 e3)`. Factoring out a shared suffix — the obvious tidy-up — can change the
language. Treat it as a semantic change in any diff until tested.

## Repetition is greedy, and an empty-matching body hangs

`e*` and `e+` consume as many matches as they can and never give any back; there is no
backtracking into a completed repetition. This is usually what you want, and it is why
PEGs express longest-match tokenization directly where CFGs cannot. It also means a
repetition followed by something the repetition itself matches is dead: Ford's example is
`a* a`, which can never match any string at all.

The failure mode to grep for is a repetition whose body can succeed without consuming
input. `e*` where `e` matches the empty string is a non-terminating loop — the formalism
calls this the star-loop condition, and its theorem is scoped to the strings that trigger
it: `e*` handles no input string on which `e` succeeds without consuming. A grammar can
therefore parse most traffic and hang on the one input that reaches the empty branch.
Concretely: `h_many(h_optional(p))`, `many0` over a parser with an epsilon branch, any
repetition over a choice with an empty alternative. That is a hang, reachable from input,
in a parser that was very likely adopted for safety.

Left recursion is the same class of bug by another route. `A ← A a / a` is degenerate,
directly or through a cycle of nonterminals, and every top-down scheme shares the
limitation. In a combinator library the cycle runs through whatever ties the knot —
`h_indirect` in Hammer, a lazy binding or a box elsewhere — so it surfaces as a runtime
stack overflow rather than a build error. Walk the indirection points and check each cycle
for a step that must consume.

## Well-formedness is checkable; completeness is not

Whether an arbitrary PEG halts on every input — Ford's *completeness* — is undecidable.
But there is a decidable structural property, **well-formedness** (no left recursion, no
repetition over an empty-matching body), which implies it and which is computed by a
straightforward fixed-point iteration over the grammar. That is the practical answer to
the previous section: those hangs are not something you have to fuzz for, they are
something a tool can rule out in advance.

So the audit question is whether anything actually runs that check, and the answer usually
follows from the library's shape. Where the grammar exists as a data structure that can be
walked before parsing — Hammer builds a parser tree, and generators have a grammar file —
the analysis is possible and may already be there. Where the parser exists only as
composed closures, there is nothing to analyze, and the first input that reaches the
degenerate loop finds it in production. Report the missing check, not the individual loop.

There is a third position, where consumption is enforced by the parser's *type* and the
star-loop condition has no expressible instance at all. See "Termination as a type
obligation" in `parser-combinators.md`, along with why a fuel counter is the wrong answer
to the same question.

## The language is what succeeds, not what is consumed

In the formalism a string is in `L(G)` if the start expression *succeeds* on it. Nothing
requires the whole input to be consumed. Ford flags this about his own grammar for PEG
syntax: without a final `EndOfFile <- !.`, any file beginning with one valid definition is
a "correct" grammar however much garbage trails it.

This is why the end-of-input check in `parser-combinators.md` is the highest-yield item on
that list. It is not a library wart that a careful author avoids — **it is the default
behavior of the formalism**, so every PEG-derived parser accepts trailing data unless
somebody wrote the terminator: `h_end_p`, `all_consuming`, `eof`, `!.`. A parser missing
it is a polyglot host by construction; see the trailing-data red flag in
`grammar-classification.md` and what a second reader does with the remainder in
`differentials.md`.

## Predicates buy real power, and take the grammar off the ladder

The syntactic predicates `&e` and `!e` match without consuming, and they are what make
PEGs more than a notation. Ford proves the language class closed under union,
**intersection and complement**, and they reach outside context-free altogether: `aⁿbⁿcⁿ`
is a PEG. That the context-free languages lack the intersection and complement closures is
standard theory rather than a result of his, but it is the contrast that makes the
property matter.

Both directions belong in a report.

Used deliberately this is a capability to recommend. "Recognize a defined subset" from
`format-design.md`, and "an identifier that is not a reserved word," are the same shape —
a difference of two languages — and a PEG states it directly instead of bolting a second
validator on after the parse. Hammer exposes it as `h_butnot`, `h_difference` and `h_xor`;
those combinators exist because the formalism supports them and a CFG toolchain could not
offer them.

Used carelessly, a grammar thick with `!` and `&` is not "context-free with some lookahead
sugar," and any claim in the code comments or the report that the format is context-free
is then wrong. Predicates are a power grant in the sense of Rule 1: count them, and ask of
each whether the format needs it or whether it is patching over an ambiguity that should
have been removed from the format instead.

## Linear time and decidable agreement are different axes

This is the point most often muddled, and it bears directly on Rule 3.

**Every PEG parses in linear time.** There is no PEG that needs cubic parsing, no
ambiguity to resolve, no grammar-class restriction to satisfy first.

**Emptiness and equivalence of PEGs are both undecidable.** You cannot decide whether a
PEG accepts anything at all, nor whether two PEGs accept the same language.

A linear-time recognizer is therefore not evidence that two implementations of a format
can be shown to agree. Cheap to parse and cheap to reason about are separate properties,
and PEGs sit on opposite sides of them. When a report says the recognizer is provably
linear, it should say in the same breath that this closes nothing in Step 5: the
differential hunt stays open and the available tools are tests, not proofs.

## Packrat: linear time, and the four things that void it

Packrat parsing makes a backtracking recursive-descent parser linear by memoizing the
result of every (rule, input position) pair. Without the memo table the same grammar is
worst-case **exponential**, and that is the real difference between a packrat parser and
the ordinary backtracking most libraries do — Ford named ANTLR and Parsec as carrying
exactly that risk at the time he wrote.

Four properties of the guarantee are audit material.

**Space is linear in the input with a large constant.** A packrat parser retains the whole
input plus a memo table over it. Ford measured 695 bytes of live heap per byte of input
for a fully monadic Java parser and 301 for a hybrid of the same parser using direct
pattern matching for lexical analysis — two variants of one parser, over 60 Cryptix source
files. He also notes that both grew fairly linearly in practice despite using iterative
combinators that break the guarantee in theory. Treat the numbers as the shape of the
finding: the memory ceiling is input size times a constant in the hundreds, which for
unbounded attacker-controlled input is an amplification factor nobody wrote down. Bound
the input before the parser sees it, and measure the constant for this grammar.

**It does not stream.** Space use is proportional to input size rather than to recursion
depth, and unlimited lookahead means a decision can rest on input arbitrarily far ahead;
Ford lists interactive and incremental input as future work rather than as a solved case.
For Step 3 that is unusually convenient — full recognition before processing is a
constraint of the algorithm rather than a discipline anyone has to maintain — but a
packrat parser being fed incrementally, or reused across message boundaries, is doing
something the algorithm does not support.

**State voids the memo table.** Memoization assumes a rule's result at a position depends
only on the input. Any parser state — a symbol table, a mode flag, a value negotiated
earlier in the session — breaks that, because the same rule at the same position now has
more than one answer, and the parser must start a fresh memo structure at each state
change. Ford's functional pearl puts this as stateful packrat parsing being *impractical*
where state changes are frequent; the sharper statement, that the algorithm degrades
toward exponential time and space, is in his thesis. So find every semantic action and
validation predicate that reads or writes anything outside the parse (`h_action` and
`h_attr_bool` are the things to grep in Hammer, and `h_put_value`, `h_get_value` and
`h_bind` are the same escape hatch by another name — each carries a value out of one part
of the parse and into another, invisibly to any backend), and where one exists the
linear-time claim is void until someone shows the state changes are rare. This is the
negotiated-parameters problem from `session-languages.md` arriving from the parsing side.

**Iterative combinators are unmemoized loops.** A repetition combinator runs its loop
inside a single memo cell, so the intermediate results are not cached and the
constant-work-per-cell assumption behind the linear bound no longer holds. Ford says this
plainly about his own combinator library, and his parser generator avoids it by rewriting
`*` and `+` into right-recursive nonterminals that *do* get memoized. `h_many`, `h_many1`,
`h_sepBy`, nom's `many0`/`many1` and Parsec's `many` are each a place the guarantee is
weakened; how much depends on how much backtracking happens inside the body. Name them
when a report claims linear time.

One further consequence comes from the backtracking model rather than the memoization:
**semantic actions run on paths that are later abandoned.** An alternative can match, run
its action, and then fail further along the sequence — the parser backtracks, the action's
effects do not. Anything that logs, allocates, mutates, or counts inside an action is a
Rule 2 violation with a precise mechanism: processing that ran on input the recognizer
went on to reject. Actions must be pure functions of what they matched.

## Hammer: the backends are a classification oracle

Hammer is the langsec-adjacent instance and has one property worth using deliberately. The
grammar is built as a data structure of combinators and then executed by a choice of
backends — packrat by default, plus a regex/RVM engine (`PB_REGULAR`), `PB_LL` with a
chosen `k`, `PB_LALR`, and `PB_GLR` — and `h_compile` targets one of them.

The consequence is that **failure to compile is a measurement**. Step 2 asks you to place
the format on the ladder and justify it in a sentence; here you can instead try the
weakest backend and let the tool answer. If the grammar compiles under `PB_REGULAR`, the
format is regular by construction rather than by argument. If it will only run under
packrat, say so and say which construct is responsible — predicates, or an alternation no
bounded lookahead resolves — and that is a Rule 1 finding with a reproducible
demonstration attached.

Recommend it as a standing check rather than a one-off. A codebase that compiles its
grammar to the weakest backend accepting it has a regression test for its own
computational power, and any later change that raises the class breaks the build.

Two other Hammer specifics matter for an audit:

- It is **bit-oriented**, so fields that are not byte-aligned live in the grammar instead
  of in shift-and-mask code. That removes a family of `c-idioms.md` arithmetic bugs
  structurally rather than by care.
- `h_length_value` expresses a length-prefixed field as a single combinator — the counting
  automaton from `context-sensitivity.md`, written once in the grammar rather than as
  `end = ptr + len` at every site, which is that file's recommendation available off the
  shelf.

One caveat cuts against the oracle. `h_attr_bool` attaches an arbitrary predicate to a
parser, and everything inside it is invisible to the backends. A grammar that compiles
under `PB_LALR` tells you its *combinator structure* is LALR and nothing whatever about
the predicates hanging off it. Count them, read them, and treat each as syntax that
escaped the grammar in the sense of `parser-combinators.md`.

## The tokenizer has a policy too

Ordered choice is the parser's disambiguation rule; a tokenizer has one as well, and it is
rarely written down. Ask which: **longest match or first match**, and what breaks a tie
between two rules matching the same length. Egolf and Lasser's verified lexer implements
maximal munch with a stated tie-break, which is what makes it provable at all.

The audit consequence is the same shape as the one for ordered choice: **reordering lexer
rules is a language change**, silent in review and invisible to any test that does not
exercise the overlap. Where a tokenizer's rules are generated from a list, the list's
order is part of the accepted language and belongs in the report.

One further check from the same work, and it is the tokenizer's version of
`all_consuming`: a lexer returning a pair of tokens and a **remaining suffix** has said
nothing about that suffix. Find the callers and confirm each requires it to be empty. A
caller that ignores it accepts trailing garbage at the lexical level, below where the
grammar would notice.

## Checklist

- Is end of input required at the top level?
- Any repetition over a body that can match empty?
- Any left recursion through the indirection points?
- Does anything check well-formedness before the first parse?
- Are alternatives order-dependent, and has any diff reordered them?
- Has a sequence-over-choice ever been right-factored in this grammar's history?
- Are the memoization assumptions intact — no parser state, and where are the iterative
  combinators?
- Do semantic actions have effects that survive backtracking?
- What is the memory ceiling as a multiple of input size, and what bounds the input?
- Is there a weaker backend this grammar compiles under, and has anyone tried?

## Sources

- B. Ford. Parsing Expression Grammars: A Recognition-Based Syntactic Foundation. POPL
  2004 — prioritized choice and its consequences, the `a* a` degenerate repetition, the
  star-loop condition, completeness as undecidable against decidable well-formedness by
  fixed-point iteration, the missing `EndOfFile` in Ford's own PEG grammar, closure under
  intersection and complement, and linear-time parsing beside undecidable equivalence.
- S. M. Hallberg, A. Crain, M. L. Patterson, S. Bratus. The State of Hammer: Ready for
  ICS. LangSec / IEEE SPW 2016 — Hammer as the langsec-adjacent instance: bit-oriented
  primitives, the length-value combinator, and the DNP3 grammar's use of the *syntactic*
  predicates `h_and` and `h_not`, which a backend can see. The semantic-predicate hazard
  below is about Hammer's API rather than about this deck, which does not use
  `h_attr_bool`.
- D. Egolf, S. Lasser. Verbatim: A Verified Lexer Generator. LangSec / IEEE SPW 2021 —
  maximal munch with a stated tie-break as the disambiguation policy to ask for, rule
  reordering as a language change, and the tokens-plus-suffix contract. See
  `verified-parsers.md` for its configuration precondition and its O(n²) bound.
- B. Ford. Packrat Parsing: Simple, Powerful, Lazy, Linear Time. ICFP 2002 — the measured
  memory constant, 301 and 695 bytes of live heap per byte of input.
- B. Ford. Packrat Parsing: a Practical Linear-Time Algorithm with Backtracking. MS
  thesis, MIT, 2002 — iterative combinators as unmemoized loops, and the generator's
  rewriting of repetition into right-recursive nonterminals that do get memoized.
- G. Couprie. Nom, a Byte Oriented, Streaming, Zero Copy, Parser Combinators Library in
  Rust. LangSec / IEEE SPW 2015 — nom as a PEG descendant, and its repetition combinators.
