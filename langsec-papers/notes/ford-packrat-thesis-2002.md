# ford-packrat-thesis-2002

## What it is

Bryan Ford's MIT MS thesis (September 2002), 112 pages, supervised by Frans Kaashoek. It
does three things. It takes Birman and Ullman's Top-Down Parsing Language — TS/TDPL and
gTS/GTDPL, formal systems from the early 1970s used only to model top-down parsers — and
develops it into a practical syntax notation with sequencing, ordered choice (`/`), greedy
`*`/`+`/`?`, and the syntactic predicates `&e` and `!e`. It presents **packrat parsing**:
memoizing every (nonterminal, input position) result so a backtracking recursive-descent
parser over such a grammar runs in linear time, implemented in Haskell where lazy
evaluation supplies the memo table as ordinary algebraic data types rather than an
explicit table. And it presents **Pappy**, a packrat parser generator for Haskell,
evaluated by three functionally equivalent Java parsers measured over 60 unmodified
Cryptix source files.

Two things it is *not*. It is not the PEG paper: the word "PEG" does not appear, the
notation is called TDPL or "parsing grammar (PG)", and none of the PEG-formalism results
the corpus cites Ford for — well-formedness, completeness, the `a* a` example, closure
under intersection and complement, undecidable emptiness and equivalence — are in it.
Those are POPL 2004. It also contains no security content at all: no threat model, no
adversary, no mention of denial of service. Every security consequence the corpus draws
from it is the corpus's inference from performance results.

## Claims and figures

**Notation and expressiveness (Chapter 2).**

- The CFG/PG distinction is stated as direction of information flow: a CFG says how
  strings are *written*, a parsing grammar says how they are *read* (§2.3). Ordered choice
  is asymmetric and implies priority; `/` is used instead of `|` precisely to mark that.
- Repetition is greedy by construction, and this is what makes longest-match tokenization
  expressible (§2.3.3). Converting a CFG to a PG "in the obvious way" — reverse the
  arrows, swap `|` for `/` — can produce a grammar matching **nothing at all**. The
  two-line example is `S → A a; A → aA|a`: the PG's `A` consumes every `a` and `S`'s
  trailing `a` can never match. The fix uses a predicate: `A ← a A &(a) / a`.
- Tokenization cannot be stated cleanly in a pure CFG (§2.4.1). Ford unfolds an
  S-expression grammar into seven productions to express "two identifiers need whitespace
  between them, a parenthesis and an identifier do not," and shows the PG version in five
  lines with the rules implicit in greedy repetition.
- Reserved words are worse (§2.4.2): with one reserved word `foo`, the CFG must "feel
  around the edges" with `NotF`, `NotO` and `LettersOpt` productions. The PG form is
  `Identifier ← !(ReservedWord) Letter+ Space*`, with each keyword written `IF ← 'if'
  !(Letter) Space*` so `iffy` is not read as `if` followed by `fy`.
- Dangling-else and Haskell's `let`/`\`/`if` tails (§2.4.3): the innermost-binding rule
  everyone wants falls out of ordered choice, and language specifications that give an
  ambiguous CFG plus an informal side-note about resolution are "stepping across the gap …
  into the TDPL paradigm of describing how phrases are read."
- **Limitations, stated by Ford (§2.4.4).** A PG cannot express ambiguity even where it is
  wanted, which rules it out for natural language. Some unambiguous CFGs appear to have no
  PG equivalent — `S → aSa|aSb|bSa|bSb|a`, odd-length strings over {a,b} with `a` in the
  middle, because TDPL has no way to find the middle of a homogeneous string with no
  syntactic signposts. And the ambiguity-checking argument for CFGs "is undermined by
  several practical problems": undecidability means tools can only check membership in a
  conservative safe class such as LALR(1), and real grammars have so many *intended*
  ambiguities that unintended ones are lost — "at best you might be lucky to notice that
  the number of shift/reduce conflicts reported by the parser generator has increased
  since the last compile." Ford proposes an **unordered-choice operator** asserting the
  alternatives are non-overlapping, machine-checked and then reduced to ordered choice,
  and leaves the overlap-checking algorithm as future work.

**The algorithm (Chapter 3).**

- Backtracking recursive descent is exponential in the worst case because of redundant
  calls on the same substring (§3.1.2). Memoization removes the redundancy; there are only
  n+1 distinct suffixes, so the result matrix is n+1 columns by one cell per nonterminal
  (§3.1.3). Packrat parsing is the lazy version, computing cells on demand in the order a
  recursive-descent parser would (§3.1.4).
- **Left recursion is degenerate** (§2.3.5, §3.2.1). In a hand-written recursive-descent
  parser it is infinite recursion; in a packrat parser it is a circular data dependency, a
  failure mode Ford calls "slightly friendlier" because lazy evaluators often detect it at
  runtime. The subtle case: `Foo ← Bar Foo` becomes left-recursive if `Bar` can match the
  empty string.
- **Iterative combinators break the linear bound** (§3.2.3). "Iterative combinators
  effectively create 'hidden' recursion whose intermediate results are not memoized in the
  result matrix." The worked case: `A ← x*` implemented with a repetition combinator, over
  an input of n `x`s, costs O(n) per cell across n+1 cells, so O(n²) for the matrix, where
  the primitive form `A ← x A / ()` keeps each cell constant-time. **Ford's own
  calibration, which matters:** the problem "is not necessarily serious in practice,"
  because usually only the cell at the start of the sequence is ever needed and lazy
  evaluation never computes the tails, so the effective work is unchanged — "a partial
  regression to the more conventional functional backtracking approach, and for many
  practical grammars occasional backtracking is acceptable." The real objection is
  unpredictability: "it may be difficult to predict whether there are combinations of
  input strings that might lead to exponential parse times in a complex grammar, and what
  forms those input strings might take." His library ships "a variety of 'safe'
  constant-time combinators, as well as a few 'dangerous' iterative ones, which are
  convenient but not necessary."
- **State breaks memoization** (§3.2.5, §3.3.2). Memoization assumes there is only one way
  to parse a nonterminal at a position; state means there can be many. A state change
  forces the parser to build an entirely new derivations structure from that point, with
  the old cell becoming a link into the new matrix. "If state changes occur too frequently
  the algorithm may become inefficient, or under certain conditions even 'blow up' and
  take exponential time and space." Ford's position is not that state is forbidden —
  §3.2.5 shows a working `getState`/`setState` implementation — but that "the viability of
  packrat parsing with state depends on the properties of the specific language being
  parsed." The motivating example is C and C++, where the parse depends on which
  identifiers are type names.
- **Space (§3.3.3).** A packrat parser "literally squirrels away everything it has ever
  computed about the input text, including the entire input text itself," so storage is a
  constant multiple of input size, whereas LL(k), LR(k) and plain backtracking recursive
  descent can be built so space grows only with nesting depth — "in practice often orders
  of magnitude smaller." Ford names XML streams as a case where the cost is not justified.
- **Localized backtracking (§3.3.1).** Each parsing function returns at most one result;
  ambiguity must be resolved locally, inside the function. No global disambiguation
  strategy, no list of parses.

**Generator and measurements (Chapters 4–5).**

- Pappy rewrites `*` and `+` into fresh right-recursive nonterminals that *are* memoized
  (§4.2.2), and rewrites *direct* left recursion into right recursion with higher-order
  semantic values (§4.2.1). Indirect left recursion is detected and reported as an error,
  deliberately: Ford argues generalized left-recursion rewriting "would be triggered by
  language designers accidentally more often than intentionally." Pappy's left-recursion
  rewriting is explicitly **not** equivalence-preserving, unlike Birman and Ullman's
  gTS/GTDPL algorithm, which rewrites so a grammar *fails gracefully* where it would loop
  (§6.1.2).
- Memoization is a tunable, not a given (§4.4.2). "Virtual inlining" de-memoizes any
  nonterminal that is non-recursive and under roughly 25 operators; the Java parser has 90
  nonterminals after simplification and **only 51 are memoized**.
- The `Derivs` tuple is split into two levels (§3.3.3, §4.4.3). Using a flat tuple made
  the Java parser "over an order of magnitude slower under GHC," an effect Ford says is
  probably specific to lazy-evaluation targets.
- **Space, §5.2**, over 60 Cryptix Java files, GHC 5.04 with profiling: fully monadic
  parser **646 bytes of live heap per byte of input** (σ 301), hybrid
  monadic/pattern-matching parser **297** (σ 106), Pappy-generated **441** (σ 87). Data
  points: 47, 27 and 33 respectively — small files were parsed before garbage collection
  ever ran. One 130 KB file was included in the analysis but omitted from the plot.
- **Time, §5.3**, over the 28 files above 10 KB, GHC 5.04 without profiling, 1.28 GHz AMD
  Athlon, Linux 2.4.17: monadic **26.3 KB/s** (σ 8.9), hybrid **52.1 KB/s** (σ 17.1),
  Pappy **34.4 KB/s** (σ 5.9). The generated parser's deviation is 17% of its mean against
  ~33% for both hand-coded parsers, which Ford attributes to Pappy having rewritten away
  the hidden recursion the hand-written ones retain. Notably, the two hand-coded parsers
  *do* use iterative combinators and their space "nevertheless appears to grow fairly
  linearly."

**Relation to other algorithms (Chapter 6).**

- Lookahead is the critical difference from LL/LR (§6.2.1): LL and LR look ahead a
  constant number of *terminals*, a packrat parser looks ahead a constant number of
  terminals **and nonterminals in any combination**, because following a forward pointer
  in the matrix skips arbitrary text. `{aⁿbⁿ} ∪ {aⁿb²ⁿ}` is the separating example — no
  LR(k) grammar recognizes it; the direct TDPL transcription does, by reducing under both
  alternatives in parallel and deciding at the end.
- **Linear time assumes constant-cost RAM.** "With log-cost RAM, packrat parsing becomes
  O(n log n)" (§6.2.1). LL/LR run on a stack machine; packrat inherently needs random
  access.
- **Grammar composition (§6.2.2)** is the thesis's own headline claim, and it is concrete.
  A small expression-plus-assignment grammar is LR(1) with a separate lexer; folding in
  three trivial token rules (`ID`, `EQ ← '=' '='`, `NE ← '!' '='`) makes it not LR(1),
  because after an identifier the parser must decide immediately whether `=` is assignment
  or the first half of `==`. Adding array indexing on both sides of an assignment makes it
  not LR(k) for **any** k, even with a separate lexer. The general statement: "any
  terminal or fixed sequence of terminals appearing in a grammar can be substituted with a
  nonterminal without 'breaking' the parser," because packrat lookahead can take arbitrary
  nonterminals into account.
- GTDPL recognizes `{aⁿbⁿcⁿ}`, which no CFG does (§6.1.3), and TDPL can simulate any
  pushdown automaton so covers every LL(k) and LR(k) language. Ford states as **unproven
  conjecture** that CFLs and TDPL languages are incomparable, and separately that
  gTS/GTDPL is properly stronger than TS/TDPL. Predicates are not reducible to TS/TDPL;
  they need GTDPL (§6.1.1–6.1.2, Figures 6-1 and 6-2).
- **Why nobody built it before** (§6.1.4): Birman and Ullman proved the linear-time
  algorithm existed but it was never implemented, "probably because computers at the time
  had much more limited RAM," and compilers of the period had to stream. ANTLR and Parsec
  provide selective backtracking "without memoization, creating the danger of exponential
  worst-case parse time, and thereby making it impractical in general to rely on
  backtracking as a substitute for prediction or to integrate lexical analysis with
  parsing."
- Scannerless parsing is claimed as a first: "the first practical parsing algorithm to
  support scannerless parsing in linear time, without imposing complex constraints on the
  grammar" (§7.4). SDF's GLR-based alternative buys comparable expressiveness at the cost
  of linear time (§6.4).

## Generalizes

- **Ordered choice as semantics, and the CFG→PG conversion hazard.** The `S → A a; A →
  aA|a` example is a general migration finding: a grammar translated between formalisms
  "in the obvious way" can silently accept a different language, or none.
- **Grammar composition as a property of the recognizer technology.** That an LR grammar
  stops being LR when a lexer is folded in, and stops again when an unrelated feature is
  added, is the general statement behind "our parser generator started reporting conflicts
  after we added a field." It is a structural fact about the technology, not a build
  annoyance, and it predicts which recognizers survive format evolution.
- **A separate lexer is a second reader.** The thesis's whole tokenization argument — that
  standard tokenization rules cannot be stated in the CFG and end up as informal
  side-notes or as references to a specific parser's behavior — is the
  specification-ambiguity finding arriving from the grammar-design side.
- **Reserved words as a language difference.** `!(ReservedWord) Letter+` is the general
  "recognize A-minus-B" construction; the corpus already recommends it, and this is the
  canonical example.
- **Memoization voided by state, and by hidden loops.** Both are general properties of any
  memoizing parser, not of Haskell.
- **Linear time is relative to a machine model.** The O(n log n) under log-cost RAM
  applies to any claim of linearity that involves a random-access memo table.
- **You cannot check a PG for unintended ambiguity**, and Ford's account of why the CFG
  alternative underdelivers in practice generalizes to any "but the parser generator would
  have warned us" argument.

## Specific

- Every measurement is Haskell under GHC 5.04, and the biggest single result — the order
  of magnitude lost to a flat `Derivs` tuple — Ford himself says is "probably specific to
  Haskell and other languages with a similar lazy evaluation model."
- The elegance argument (memo table as ordinary algebraic data types, no explicit hash
  table) is a property of non-strict functional languages. In a strict language the memo
  structure has to be hand-coded, which changes both constants.
- Pappy's specifics — the ~25-operator virtual-inlining threshold, the switch operator for
  left-factored literal prefixes, the two-level `Derivs` layout, the Haskell
  type-inference restriction on iterated subrules — are implementation details of one 2002
  generator.
- The absolute throughput figures (26–52 KB/s) are 2002 hardware and carry nothing; the
  *ratios* and the standard deviations are the transferable part.
- Java was chosen precisely because it is the easy case: "Java does not require the parser
  to maintain state about declared types as C and C++ parsers do, or to perform special
  processing between lexical and hierarchical analysis as Haskell's layout scheme
  requires."

## Audit actions

- When a project's grammar is being moved between formalisms — CFG to PEG, yacc to a
  combinator library, one DDL to another — treat the translation as a language change and
  ask for evidence it accepts the same set. The all-`a` example is the demonstration that
  "obvious" translations can accept nothing.
- When a parser generator starts reporting conflicts after a feature addition, record it
  as a structural finding: the format has moved out of the class the recognizer technology
  covers, and the usual response (add a lookahead token, hack the lexer, add a semantic
  predicate) is making up the missing power ad hoc.
- Ask whether tokenization is specified anywhere, or only implied by the behavior of one
  lexer. A separate lexer whose rules exist only as code is a second parser with an
  unwritten grammar.
- For a generated parser, ask which nonterminals are actually memoized. A generator that
  de-memoizes rules for space (Pappy: 51 of 90) is trading against the guarantee, and the
  grammar file does not show which ones.
- Where a linear-time claim is made, ask what machine model it assumes and what the
  constant is *for this grammar*, measured. Do not carry a published constant across
  implementations.
- For left recursion, check the empty-match case specifically: `Foo ← Bar Foo` is
  left-recursive whenever `Bar` can succeed without consuming.
- Where a generator claims to "handle" left recursion, ask whether the rewriting preserves
  the language (Pappy's does not, deliberately) and whether indirect left recursion is
  handled or merely detected.

## Rules

Rule 1, but from an unusual angle: the thesis's grammar-composition argument is about
which *recognizer* class survives contact with a growing format, which is the recognizer
half of Rule 1's "no stronger than the language" — and it argues the opposite direction
from most of the corpus, that a stronger recognizer is what lets the grammar stay honest
instead of being contorted. Rule 2 through space and streaming: a packrat parser
structurally cannot process before it has the whole input. Rule 3 barely — nothing in the
thesis is about two implementations agreeing, and the undecidability results the corpus
uses for that come from the 2004 paper.

## Limits

- **No security content whatsoever.** No adversary, no threat model, no denial of service.
  Every security reading is inference.
- **One language, one corpus, one compiler, one machine.** Java, 60 unmodified Cryptix
  source files (largest 130 KB), GHC 5.04, a 1.28 GHz Athlon on Linux 2.4.17 — and Java
  was chosen because it is the case with no parser state and no layout processing. Ford
  lists C, C++, ML and Haskell as the languages that "may prove more difficult for a
  packrat parser to handle efficiently" (§7.5).
- **Partial data.** Space figures rest on 47, 27 and 33 samples out of 60 because small
  files never triggered garbage collection; timing rests on the 28 files over 10 KB.
- **The thesis's own numbers are not the ICFP numbers.** 646/297/441 over three parsers
  here; 695/301 over two in the ICFP pearl. Note the trap: **301 appears in the thesis as
  the monadic parser's standard deviation**, not as a mean, so a later pass "correcting"
  the ICFP figure against the thesis would produce nonsense.
- **The iterative-combinator problem is bounded by Ford's own caveat.** He says it is "not
  necessarily serious in practice," gives the lazy-evaluation reason, and his measured
  hand-coded parsers using those combinators still grew linearly. The defensible claim is
  unpredictability, not measured cost.
- **State is not forbidden.** §3.2.5 implements it; the position is that viability depends
  on the language.
- The class results are hedged: incomparability of CFLs and TDPL languages is conjecture,
  gTS/GTDPL being properly stronger than TS/TDPL is conjecture, and the middle-`a`
  language "appears not to be expressible."
- **It contains none of the PEG-formalism results.** No well-formedness, no completeness,
  no `a* a`, no star-loop condition, no `EndOfFile <- !.`, no closure under intersection
  or complement, no emptiness or equivalence undecidability. It does not use the word
  "PEG".

## Existing coverage

### What rests on this paper

All of it is in `references/peg-packrat.md`; `parser-combinators.md` refers across rather
than restating. Per `bibliography/resolutions.md`:

- **142–146** (memo table, exponential without it, ANTLR and Parsec named) — ambiguous
  between the thesis and the ICFP pearl. Thesis support: §3.1.2 for the exponential
  blow-up, §6.1.4 for ANTLR and Parsec verbatim.
- **150–155** (301 and 695 bytes per input byte) — resolved to the ICFP pearl. The thesis
  gives different figures for three parsers.
- **157–161** (cannot stream; interactive and incremental input an open problem) —
  ambiguous. Thesis support: §3.3.3 and §7.5.
- **163–172** (state voids the memo table; fresh memo structure per state change;
  exponential degradation) — ambiguous. Thesis support: §3.2.5 and §3.3.2.
- **174–181** (iterative combinators as unmemoized loops; generator rewrites `*`/`+` into
  right-recursive nonterminals that get memoized) — **resolved to the thesis**, correctly:
  §3.2.3 and §4.2.2, and the ICFP pearl has no generator chapter.
- **59–64** (left recursion degenerate, cycles through indirection points) — ambiguous
  between the thesis and POPL 2004; the thesis devotes §2.3.5, §3.2.1 and §4.2.1 to it.
- The `## Sources` entry at 251–253 credits the thesis for exactly the two items in
  174–181.

### Whether the prose holds

- **"Without the memo table the same grammar is worst-case exponential"** (142–144) —
  **supported**, §3.1.2.
- **"Ford named ANTLR and Parsec as carrying exactly that risk at the time he wrote"**
  (145–146) — **supported**, §6.1.4, near-verbatim.
- **"A packrat parser retains the whole input plus a memo table over it"** (150–151) —
  **supported**, §3.3.3.
- **"Ford measured 301 and 695 bytes of live heap per byte of input for two Java
  parsers"** (151–152) — **supported** against the ICFP pearl, **not found in this
  source**. The thesis's figures are 646 (monadic), 297 (hybrid) and 441 (Pappy) over 60
  files. `bibliography/report.md` item 4 already flags the "two Java parsers" wording as a
  slip; the additional finding here is that the thesis supersedes the measurement with a
  third parser and standard deviations, and that the numeral 301 recurs in the thesis as a
  standard deviation. Suggested wording if anyone revisits it: "Ford measured 695 and 301
  bytes of live heap per byte of input for two Haskell implementations of a Java grammar
  (ICFP 2002), and 646, 297 and 441 for three in the thesis."
- **"It cannot stream. The algorithm assumes the entire input is available up front; Ford
  lists interactive and incremental input as an open problem"** (157–159) — **supported in
  substance, slightly firmer than the source.** §3.3.3 supports the retention claim
  outright. §7.5 phrases the streaming question as an area that "may have difficulty and
  warrants further study," with the read-eval-print loop as the motivating case and
  infinite streams as a separate open question. "Cannot stream" is the right operational
  reading of §3.3.3; it is not Ford's word.
- **"the parser must start a fresh memo structure at each state change"** (166–167) —
  **supported**, §3.2.5 exactly (`setState` calls the top-level `parse` to build a new
  matrix; the old cell becomes a link into it).
- **"Ford is explicit that with frequent state changes the algorithm can degrade to
  exponential time and space"** (167–168) — **supported**, §3.3.2, near-verbatim.
- **"A repetition combinator runs its loop inside a single memo cell, so the intermediate
  results are not cached and the constant-work-per-cell assumption behind the linear bound
  no longer holds"** (174–177) — **supported**, §3.2.3, with the O(n²) derivation. But the
  passage is **incomplete in a way that matters**: it omits Ford's own calibration that
  the problem "is not necessarily serious in practice" because lazy evaluation usually
  never computes the tail cells, that the observed behavior is "a partial regression to
  the more conventional functional backtracking approach," and that Chapter 5's hand-coded
  parsers using those combinators still measured as growing linearly. The defensible
  finding is the one Ford actually rests on — you cannot predict which inputs trigger it —
  and the current wording ("how much depends on how much backtracking happens inside the
  body") gestures at that without saying it. Recommended addition rather than replacement:
  one sentence giving the mechanism and the reason it is still worth reporting.
- **"his parser generator avoids it by rewriting `*` and `+` into right-recursive
  nonterminals that *do* get memoized"** (177–179) — **supported**, §4.2.2 for the
  rewriting and §4.4.2 for the fact that recursive definitions are never virtually
  inlined, so the new nonterminals stay memoized.
- **"Left recursion … `A ← A a / a` is degenerate, directly or through a cycle of
  nonterminals, and every top-down scheme shares the limitation"** (59–61) —
  **supported**, §2.3.5 and §3.2.1. The thesis adds a detail the passage's grep advice
  would benefit from: `Foo ← Bar Foo` is left-recursive whenever `Bar` can match empty
  (§3.2.1).
- **Claims in `peg-packrat.md` attributed to "Ford" that are absent from the thesis**, all
  correctly assigned to POPL 2004 in that file's Sources but worth listing so a later pass
  does not re-cite them here: the `a* a` example (49–50), well-formedness and completeness
  and the fixed-point iteration (66–73), the missing `EndOfFile <- !.` in Ford's own PEG
  grammar (89–92), closure under intersection and complement and `aⁿbⁿcⁿ` as a PEG
  (102–107), and undecidable emptiness and equivalence (128–132). All are **not found in
  this source**. The `aⁿbⁿcⁿ` result does appear in the thesis (§6.1.3) but as a GTDPL
  grammar, not a PEG. A citation of the thesis for anything phrased in terms of "PEG" is
  an anachronism.
- No claim in the tree resting on this paper is **misattributed**.

### What the tree could take and has not

Ranked by what would change an audit action:

1. **Grammar composition (§6.2.2)** — the largest omission. `peg-packrat.md` mentions
   composition only in passing via the abstract's phrasing; the thesis has the two worked
   examples showing an LR(1) grammar losing its class first to integrated tokenization and
   then to one added feature, plus the general statement that in a parsing grammar any
   terminal can be replaced by a nonterminal without breaking the parser. That is a Step 2
   finding shape the tree does not currently have: *the recognizer technology's class is a
   property that a growing format will eventually violate, and the violation is visible in
   the build.*
2. **Ambiguity checking is what a PEG gives up (§2.4.4)**, together with Ford's account of
   why the CFG alternative underdelivers — conservative safe classes, and unintended
   ambiguities lost among intended ones. Also his proposed unordered-choice operator,
   which is the same construction as `peg-packrat.md`'s `e1 / !e1 e2` recommendation
   arrived at from the design side, and in a stronger form (assert disjointness everywhere
   it is meant, and check it) rather than as a diagnostic rewrite.
3. **The CFG→PG conversion hazard (§2.3.3)** — a translated grammar that matches nothing.
   A concrete migration check for any project moving between formalisms.
4. **Scannerless parsing as a differential-avoidance property**, with the thesis's
   tokenization and reserved-word constructions as the demonstration. Currently
   `differentials.md` treats "a detector run before the parser is a parser with a smaller
   domain"; a separate lexer is the same finding and the tree does not say so.
5. **Linear time assumes constant-cost RAM; log-cost makes it O(n log n)** (§6.2.1) — a
   one-line qualification for `peg-packrat.md`'s "Every PEG parses in linear time."
6. **Memoization is a generator knob** (§4.4.2): 51 of 90 nonterminals memoized in the
   Java parser, de-memoization applied to non-recursive definitions under ~25 operators.
   An audit question for any generated parser claiming linearity.
7. **The class relationship is incomparable, not "stronger"** (§6.1.3), with the
   middle-`a` language as the counterexample and both directions flagged as conjecture.
   The honest form of "where does a PEG sit on the ladder."
8. **The thesis's own measurements** as a second data point beside the ICFP figures,
   including the standard deviations and the observation that the generated parser's
   variance was half the hand-written parsers' because the hidden recursion had been
   rewritten away — which is the empirical support for the iterative-combinator finding
   the tree currently makes on theory alone.
