# ford-packrat-icfp-2002

## What it is

Bryan Ford's ICFP 2002 functional pearl, twelve pages, written while he was at MIT. It
presents **packrat parsing**: a backtracking recursive-descent parser made linear-time by
memoizing the result of every (parse function, input position) pair, and implemented in
Haskell not as an explicit table but as a lazily evaluated recursive data structure, one
tuple per input position with one field per nonterminal, tied together by a doubly
recursive top-level function. The algorithm's theory is Birman and Ullman's 1973 work on
top-down limited backtrack parsing (GTDPL), which Ford says was never put into practice
because of the memory sizes of the day; the pearl's contribution is the marriage of that
algorithm with lazy functional programming. It is a parsing-technology paper with no
security content and no adversary. This is not the PEG formalism paper — that is
`ford-peg-2004` — and it is not the thesis, `ford-packrat-thesis-2002`, which is the same
work at 112 pages with the Pappy generator and the stateful-parsing chapter. Sections 2–3
build the parser, 4 compares its recognition power with LL and LR, 5 gives three
limitations, 6 measures a Java parser, 7 places it against prior work.

## Claims and figures

**Linearity, and what it rests on (§2.3).** For input of length *n* there are only *n*+1
distinct suffixes, so with a fixed number of nonterminals there are at most a constant
times *n*+1 distinct intermediate results. Provided "the grammar uses only the standard
operators of Backus-Naur Form, only a fixed number of previously-recorded cells in the
matrix need to be accessed in order to compute each new result", so parsing is linear. The
two assumptions — a fixed nonterminal count, and constant work per cell — are the ones
everything else in the paper qualifies.

**Unlimited lookahead comes from the forward pointers (§2.3, §4.1).** A cell's computation
may consult cells widely spaced in the matrix, so "while LL and LR parsers can only look
ahead a constant number of terminals in the input, packrat parsers can look ahead a
constant number of terminals *and nonterminals* in any combination."

**More powerful than LR (§4.1).** The grammar `S ← A | B`, `A ← xAy | xzy`, `B ← xByy |
xzyy` is not LR(k) for any k — an LR parser must choose between A and B on seeing `z` and
one `y` — while a packrat parser derives both in parallel and the choice is settled by
which has a success result at the end.

**Grammars compose; LL and LR grammars do not (§4.2).** Two worked cases. Folding
tokenization into an otherwise LR(1) expression-and-assignment grammar (`ID ← 'a' | 'a'
ID`, `EQ ← '=' '='`, `NE ← '!' '='`) breaks it: after an identifier the parser must decide
between a primary expression and the left side of an assignment on the next token alone,
and cannot tell an assignment `=` from the first half of `==`. Separately, adding array
indexing to both sides of an assignment — nonterminals `P` for expressions and `L` for
lvalues, each with an indexing production — makes the grammar not LR(k) for any k even
with a separate lexer. The general statement: "because a packrat parser does not give
'primitive' syntactic constructs (terminals) any special significance as an LL or LR
parser does, any terminal or fixed sequence of terminals appearing in a grammar can be
substituted with a nonterminal without 'breaking' the parser."

**Integrated lexical analysis is free (§3.2).** Because decisions can depend on complete
results from other parse functions, lexing needs no special treatment. Longest-match falls
out, and syntactic predicates (followed-by, not-followed-by) and semantic predicates —
decisions that depend on the *semantic value* another nonterminal produced — both become
expressible, and both "require unlimited lookahead in general and cannot be implemented by
conventional parsing algorithms without giving up their linear time guarantee".

**It is not all of context-free (§4.3).** `S ← xSx | x` defeats a packrat parser for the
same reason it defeats LR: the parser would have to know where the middle of a homogeneous
string is before parsing it. Ford adds that "the precise theoretical capabilities of the
algorithm have not been thoroughly characterized".

**Left recursion (§3.1).** Not supported; `A ← A a / a` becomes a circular data dependency
rather than an infinite recursion, which Ford calls a "friendlier" failure "since modern
lazy evaluators often detect circular data dependencies at run-time but cannot detect
infinite recursion". The fix is the standard right-recursive rewrite with the
left-associative semantics rebuilt by returning a function of type `Int → Int` from the
suffix rule.

**Limitation 1, determinism (§5.1).** Each parse function returns at most one result.
"Multiple alternatives have always been implicitly disambiguated by the order in which
they are tested: the first alternative to match successfully is the one used, independent
of whether any other alternatives may also match." A parse function may not return
multiple results for a caller to use in parallel or for a global strategy to disambiguate
later. A nondeterministic memoized top-down parser returning lists of results would not be
linear time; general CFG parsing is equivalent in complexity to boolean matrix
multiplication (Lee), so no linear solution is likely.

**Limitation 2, statelessness (§5.2).** "A packrat parser's memoization system assumes
that the parsing function for each nonterminal depends only on the input string, and not
on any other information accumulated during the parsing process." C and C++ are the named
instance, because the parser must build a table of type names to tell type names from
other identifiers. "Although a stateful packrat parser can be constructed, the parser must
start building a new result matrix each time the parsing state changes. For this reason,
stateful packrat parsing may be impractical if state changes occur frequently." Note the
strength of that claim: *impractical*, with details deferred to the thesis. The
exponential wording belongs to the thesis (§3.3.2), not to this paper.

**Limitation 3, space (§5.3).** A packrat parser "literally squirrels away everything it
has ever computed about the input text, including the entire input text itself", so
storage is always a possibly substantial constant multiple of input size. LL(k), LR(k) and
simple backtracking parsers can be built so space grows with maximum nesting depth
instead, "which in practice is often orders of magnitude smaller than the total size of
the text". The mitigation offered is splitting the per-position tuple into categories
(lexical tokens, expressions, statements, declarations) so that most positions never
evaluate most nonterminals.

**Iterative combinators break the assumption (§3.3).** "Using iterative combinators within
packrat parsing functions violates the assumption that each cell in the result matrix can
be computed in constant time … Iterative combinators effectively create 'hidden' recursion
whose intermediate results are not memoized in the result matrix, potentially making the
parser run in super-linear time." Ford immediately calibrates this: "This problem is not
necessarily serious in practice, as the results in Section 6 will show, but it should be
taken into account when using iterative combinators." His library ships "a variety of
'safe' constant-time combinators, as well as a few 'dangerous' iterative ones".

**Space measurements (§6.1).** Two versions of a Java packrat parser — one fully monadic,
one using monadic combinators for the higher-level rules and direct pattern matching for
lexical analysis — over 60 unmodified Java source files from the Cryptix library, compiled
with GHC 5.04 with optimization and profiling, measuring live heap. **The fully monadic
parser averaged 695 bytes of live heap per byte of input; the hybrid averaged 301.**
Ford's own reading is reassuring rather than alarming: "a typical modern machine … should
have no trouble parsing source files up to 100-200KB", and space grew "fairly linearly"
despite the iterative combinators. The hybrid's lexical section is about twice as long as
the monadic equivalent, so pattern matching is "somewhat more cumbersome but not
unreasonable when efficiency is important".

**Throughput and the LR comparison (§6.2).** On the 28 test files over 10KB, on a 1.28GHz
Athlon under Linux 2.4.17: the fully monadic parser averaged 25.0 KB/s (σ 8.6), the hybrid
49.8 KB/s (σ 16). For comparison Ford converted a free YACC Java grammar to Happy, an LR
parser generator for Haskell; **GHC could not compile the resulting 230KB Haskell source
even without optimization on a machine with 1GB of RAM**, which Ford offers as evidence
that a packrat parser's temporary storage is likely to be exceeded by later compiler
stages anyway. Under the Hugs interpreter the LR parser "consistently performs
approximately twice the number of reductions and allocates 55% more total heap", and the
packrat parser was faster on all but the largest files.

**Prior work (§7).** Birman and Ullman's GTDPL parser "can simulate any push-down
automaton and thus recognize any LL or LR language, and it can even recognize some
languages that are not context free", and "all 'failures' such as those caused by left
recursion can be detected and eliminated from a GTDPL grammar". On contemporaries: "many
practical top-down parsing libraries and toolkits, including the popular ANTLR and the
PARSEC combinator library for Haskell, provide similar limited backtracking capabilities …
However, all of these parsers implement backtracking in the traditional recursive-descent
fashion without memoization, creating the danger of exponential worst-case parse time, and
thereby making it impractical to rely on backtracking as a substitute for prediction or to
integrate lexical analysis with parsing." NSLR(1) (Tai; Salomon and Cormack) is named as
the only prior linear-time scannerless algorithm, with the relative power left open:
"packrat parsing is less restrictive of rightward lookahead, but NSLR(1) can also take
leftward context into account."

**Open problems (§8).** Interactive streams are the named difficulty: a read-eval-print
loop expects the parser to say at each line whether more input is needed, and "this
requirement violates the packrat algorithm's assumption that the entire input stream is
available up-front". Whether packrat suits infinite streams is open. A grammar compiler
"could also reduce iterative notations such as the popular '+' and '*' repetition
operators into a low-level grammar that uses only primitive constant-time operations,
preserving the linear parse time guarantee" — stated here as future work; the thesis has
the implementation.

## Generalizes

- **The memoization contract.** Linear time holds only while a rule's result at a position
  is a function of the input alone. Everything that breaks it — parser state, unmemoized
  iteration — breaks the guarantee, and this is a property of memoized backtracking
  parsing in any language, not of Haskell.
- **Space proportional to input, not to nesting depth.** The distinction from LL/LR/simple
  backtracking is the transferable part; the constant is not.
- **Determinism and first-match-wins.** A parser of this family cannot report that two
  alternatives both matched. Ambiguity in the format does not disappear; it is silently
  settled by rule order.
- **Grammar composability.** That a terminal can be replaced by a nonterminal without
  breaking the parser is what makes scannerless parsing and grammar reuse work here and
  not under LR.
- **The class is not context-free.** GTDPL recognizes some non-context-free languages, and
  packrat fails on some unambiguous context-free ones. "It is a PEG library" is not
  evidence about where a format sits on the ladder in either direction.
- **The whole input must be available.** A constraint on deployment, not on grammar
  design.

## Specific

The Haskell construction — the `Derivs` tuple, `dvChar` treating raw characters as another
nonterminal's result, and the doubly recursive `parse` function that ties the knot — is
specific to a non-strict language; in a strict language the same algorithm needs an
explicit table and an evaluation order. Left recursion presenting as a *detected* circular
data dependency rather than a stack overflow is likewise a property of lazy
implementations. All of §6 is specific: one grammar (Java), one corpus (60 Cryptix files),
one compiler (GHC 5.04) and one interpreter (Hugs), 2002 hardware. The
monadic-versus-pattern-matching comparison is a fact about Haskell combinator overhead.

## Audit actions

- **Compute the memory ceiling before believing the linear-time claim.** Memo table size
  is roughly nonterminal count times input length; measure the constant for the grammar in
  hand rather than reusing Ford's, and establish what bounds the input before the parser
  sees it. Ford's parsers are the existence proof that the constant can be in the
  hundreds.
- **Find everything that makes a rule's result depend on more than the input.** Symbol
  tables, mode flags, values negotiated earlier. Each is a state change that voids the
  memoization contract, and the paper names the C/C++ typedef table as the classic case.
- **Find the iterative repetition combinators**, and treat each as a cell doing unbounded
  work. Report them when a claim of linear time is being relied on — but carry Ford's
  calibration too, since he measured space growing roughly linearly with them present.
- **Ask what the parser does with ambiguity.** A packrat or PEG parser returns one result
  and cannot say that a second alternative also matched, so an ambiguous format is
  resolved by rule order and nothing announces it. If the peer implementation orders
  differently, that is a Rule 3 differential no test of "did it parse" will find.
  Ambiguity detection needs a different algorithm.
- **Do not read a packrat/PEG library as evidence of a weak language.** GTDPL reaches
  outside context-free, so adopting the library can raise the recognizer's class above the
  format's; and packrat does not cover all of context-free either, so a format can also be
  out of reach.
- **Ask whether the input arrives all at once.** A packrat parser fed incrementally, or
  reused across message boundaries in a session, is being used outside the algorithm's
  stated assumption.
- **Where the parser is scannerless**, note that the token boundary now lives inside the
  same ordered-choice grammar as the structure, so a reordering that looks like a
  tokenization tidy-up can change what the whole grammar accepts.

## Rules

**Rule 1** primarily: the paper is a precise account of a recognizer's computational power
— where it sits relative to LL, LR and context-free, and what that power costs in space.
The GTDPL result and the `xSx` counterexample are both class facts an auditor needs when
placing a recognizer on the ladder.

**Rule 2** in one useful direction: the algorithm requires the whole input up front, so
full recognition before processing is structural rather than a discipline. The
counterweight is that a backtracking parser runs semantic actions on paths it later
abandons, which the paper does not discuss but which follows from its model.

**Rule 3** through §5.1 and §4.2: local, order-dependent disambiguation means two
implementations of an ambiguous format agree only by coincidence, and composability cuts
both ways — grammars that compose are grammars whose accepted language changes when
somebody edits an apparently unrelated rule.

## Limits

- **No security content whatsoever.** No adversary, no resource exhaustion as an attack,
  no malformed input beyond "fails to parse". Every security consequence in the tree is
  the corpus's own inference from the mechanics.
- **The measured constants are one implementation of one grammar.** 301 and 695 bytes per
  input byte are properties of two Haskell Java parsers on 60 Cryptix files under GHC
  5.04. They are not a property of packrat parsing, and they should be cited as a
  demonstration that the constant can be in the hundreds, not as the constant.
- **Ford's own framing of the space cost is that it is affordable.** He argues the cost is
  likely below that of later compiler stages, and offers 100–200KB source files as
  comfortable. A report using these figures as an amplification finding is making an
  argument Ford does not make; that is legitimate, but it is the tree's argument.
- **State does not "degrade to exponential" in this paper.** §5.2 says stateful packrat
  parsing "may be impractical if state changes occur frequently" and defers to the thesis.
  The exponential claim exists in the corpus, in `ford-packrat-thesis-2002` §3.3.2 — "may
  become inefficient, or under certain conditions even 'blow up' and take exponential time
  and space" — and should be cited there.
- **The repetition-rewriting generator is future work here.** §8 says a grammar compiler
  *could* reduce `*` and `+` to constant-time primitives; the thesis has Pappy, which
  does.
- **The linear bound is conditional** on a fixed nonterminal count and on the grammar
  using only standard BNF operators, both stated in §2.3.
- **The language class is explicitly uncharacterized** (§4.3), so the paper supports "more
  than LR, less than all CFGs, and outside CF in places" and no sharper statement.
- **The LR comparison is weak evidence.** Five files, run under an interpreter, against a
  parser generated from a converted YACC grammar that the optimizing compiler could not
  build at all. Ford presents it as "a rough performance comparison" and it should be
  quoted as one.
- Nothing here supports a claim about PEG *formalism* — ordered choice as a semantic
  commitment, the star-loop condition, well-formedness, closure under intersection and
  complement, undecidable emptiness and equivalence. Those are `ford-peg-2004`.

## Existing coverage

Everything in the tree that draws on this paper is in `references/peg-packrat.md`, in the
section "Packrat: linear time, and the four things that void it" (lines 140–188), plus the
Sources entry at 249–250. `parser-combinators.md` (13, 68, 72, 103),
`grammar-classification.md` (45) and `reporting.md` (63) all point at that section rather
than restating it.

- **Lines 142–146**, that without the memo table the same grammar is worst-case
  exponential, "and Ford named ANTLR and Parsec as carrying exactly that risk at the time
  he wrote." **Supported**, §7, near-verbatim. `resolutions.md` marks it ambiguous against
  the thesis, which carries the same sentence; either citation is correct.
- **Lines 150–155**, "Ford measured 301 and 695 bytes of live heap per byte of input for
  two Java parsers." **Supported** as to the numbers (§6.1) with one wording slip already
  logged as phase-6 candidate 4 in `bibliography/report.md`, and confirmed here: these are
  two *versions of one* Java parser — fully monadic, and monadic with a pattern-matching
  scanner — not two Java parsers. Proposed wording: "Ford measured 301 and 695 bytes of
  live heap per byte of input for two versions of a Java parser, over 60 real source
  files." The file would also be stronger for naming the corpus, since a per-byte constant
  with no corpus behind it reads as a rule of thumb. The framing at 152–155 ("an
  amplification factor nobody wrote down") is the tree's inference, not Ford's; see
  Limits.
- **Lines 157–161**, "It cannot stream. The algorithm assumes the entire input is
  available up front; Ford lists interactive and incremental input as an open problem."
  **Supported**, §5.3 for the assumption and §8 for the open problem. §8's specific case
  is the read-eval-print loop, and infinite streams are the separate open question. The
  Rule 2 gloss that follows — that this makes full recognition a constraint of the
  algorithm rather than a discipline — is the tree's own and is sound.
- **Lines 163–172**, "State voids the memo table." **Supported** as to mechanism: §5.2
  gives the assumption, the fresh result matrix per state change, and the C/C++ typedef
  table as the instance. But **"Ford is explicit that with frequent state changes the
  algorithm can degrade to exponential time and space" is not found in this source.** §5.2
  says only that stateful packrat parsing "may be impractical if state changes occur
  frequently" and refers the reader to the thesis. The exponential claim *is* in the
  corpus, in `ford-packrat-thesis-2002` §3.3.2. The sentence is therefore correct and
  mis-pointed: attribute it to the thesis, which the file already cites two lines later
  for a different claim.
- **Lines 174–181**, "Iterative combinators are unmemoized loops … Ford says this plainly
  about his own combinator library." **Supported**, §3.3, and the mechanism is stated in
  the file exactly as Ford states it. Two things the file drops. First, Ford's own hedge
  in the same paragraph — "not necessarily serious in practice, as the results in Section
  6 will show" — and §6.1's finding that space grew fairly linearly with the iterative
  combinators in use. Second, ICFP says only *super-linear*, not exponential; the file's
  "the guarantee is weakened" is the right strength. The generator that rewrites `*` and
  `+` into right-recursive memoized nonterminals is **future work in this paper** (§8) and
  an implemented result in the thesis; Sources at 251–253 already credits the thesis for
  it, which is correct.
- **Lines 183–188**, semantic actions running on abandoned paths. **Not found in this
  source** and correctly not attributed — the file introduces it as "one further
  consequence … from the backtracking model", in its own voice. `resolutions.md` records
  it as implicit in both Ford papers and stated in neither.
- **Lines 59–64**, left recursion. Attributed to POPL 2004 and the thesis, correctly. ICFP
  §3.1 adds a detail the file could use: in a lazy implementation left recursion appears
  as a circular data dependency that the evaluator often detects at run time, which is a
  different symptom from the stack overflow the file names for combinator libraries
  generally. An enrichment, not a correction.
- **Sources, lines 249–250**, crediting this paper with "the measured memory constant, 301
  and 695 bytes of live heap per byte of input." Accurate but narrow: the ANTLR/Parsec
  observation at 142–146 is also this paper's (as well as the thesis's), and the streaming
  limitation at 157–161 rests on §5.3 and §8.

**Material in the paper that would change an audit action and is nowhere in the tree.**
Three items, in order of value.

1. **Determinism (§5.1).** Nothing in `peg-packrat.md` says that a packrat parser returns
   at most one result and therefore cannot detect that two alternatives both matched. The
   file covers ordered choice extensively — order is semantics, shadowed alternatives, the
   `e1 / !e1 e2` rewrite — but always as a property of the grammar. The consequence for
   the *audit* is different and belongs in Step 5: format ambiguity is not removed by a
   PEG, it is silently resolved, so the differential with a peer that resolves differently
   cannot be found by any test that asks only whether the parse succeeded. Ford's other
   half of this — that a nondeterministic memoized parser would not be linear, general CFG
   parsing being equivalent to boolean matrix multiplication — is the reason no library
   gives you both.
2. **Grammar composability (§4.2), with the two worked examples.** The `==` versus
   assignment `=` case and the lvalue-indexing case are compact demonstrations that an
   LL/LR grammar can be broken by a change elsewhere in it, and that a packrat grammar
   cannot be broken the same way. This is a real argument for recommending a PEG-family
   recognizer, and it is a different argument from the ones the tree currently makes
   (linear time, `h_butnot`, the backend oracle). It also carries a warning worth stating:
   the same property means a scannerless grammar has no protected token layer, so an edit
   to a lexical rule is an edit to the whole language.
3. **The class boundaries (§4.3, §7).** GTDPL "can even recognize some languages that are
   not context free", and packrat fails on `S ← xSx | x`. `peg-packrat.md` reaches the
   first point only through predicates ("Predicates buy real power, and take the grammar
   off the ladder"), which understates it: the *backtracking model itself*, before any
   predicate, is already outside the context-free languages. And the second point — that
   adopting a packrat parser can leave a context-free format unreachable — appears
   nowhere.

Two further items are real but probably below the bar. The throughput figures and the LR
comparison (§6.2) are 2002 measurements on an interpreter and support nothing an auditor
would do. The split-tuple space optimization (§5.3) is an implementation technique for
someone writing a packrat parser, not for someone auditing one.

No claim in the tree resting on this paper is **misattributed** to another author or
**overstated** beyond its source, with one exception of pointing rather than substance:
the exponential-with-state sentence at `peg-packrat.md:167` is true of the corpus but not
of this paper. One wording slip stands at 150–152 ("two Java parsers"), already on the
bibliography's own phase-6 list and confirmed here.
