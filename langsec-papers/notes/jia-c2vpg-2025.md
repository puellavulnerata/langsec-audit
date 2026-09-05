# jia-c2vpg-2025

## What it is

Xiaodong Jia and Gang Tan (Penn State), *C2VPG: Translating Practical Context-Free
Grammars into Visibly Pushdown Grammars by Order-Based Tagging*, LangSec / IEEE SPW 2025.
A visibly pushdown grammar partitions its terminals into call, return and plain symbols,
so the stack action for each input symbol is fixed by the symbol itself: push on a call,
pop on a return, nothing on a plain. That restriction buys linear-time parsing, closure
under intersection, concatenation and complement, and parser generators that have been
formally verified. The obstacle to using it is that real languages are specified as
ordinary context-free grammars and nobody has marked the call and return symbols. C2VPG
infers that marking automatically: it finds the recursive structures in a CFG, searches
for an assignment of call and return tags making every recursion nest inside a matched
pair, and — the paper's contribution — allows a terminal's tag to depend on its context,
resolved by an *order* on return symbols. The evaluation runs the tool over all 396
grammars in the ANTLR grammars-v4 repository.

## Claims and figures

**The class (Section II-A).** A well-matched VPG has only three rule forms: `L → ε`, `L →
cL₁` with c plain, and `L → ‹a L₁ b› L₂` with `‹a` a call and `b›` a return (Definition
II.1). The paper states two facts about the class that matter for an audit: VPG languages
are a **subset of the deterministic context-free languages**, so a deterministic PDA can
always be built from a VPG; and the set of visibly pushdown languages is **closed under
intersection, concatenation and complement** (both Section II-A, citing Alur and
Madhusudan). Section V separately notes Sénizergues' result that equivalence is decidable
for deterministic context-free languages, against Hopcroft's undecidability for
nondeterministic CFGs. Composing the two gives decidable equivalence for VPGs, which the
paper does not state in that form, though its Section V argument — that parsers ideally
should not exceed deterministic context-free precisely so that two of them can be checked
for functional equivalence — depends on it.

**Any CFG can be tagged into a VPG, and that is weaker than it sounds (Section III).**
Footnote 2 is the honest statement: the tagging maps a CFG to a VPG **over a new set of
terminals**, and "CFGs are still more expressive than VPGs when they share the same
terminals." The tagging function is unconstrained — the companion deck states flatly that
"f is quite flexible — it can be any function" and that "the complexity of parsing CFG is
shifted to f." The paper's version: "While always possible, finding translations with
efficient taggers remains an open problem." The whole contribution is finding *efficient*
taggers, not finding taggers.

**The motivating shape (Section III).** For `L → cLc | c` the same terminal `c` has to be
call, return and plain at once; tagging by position gives `L → ‹cLc› | c`, and a
preprocessor turns `ccc` into `‹ccc›` for the VPG parser, after which the tags are
stripped from the parse tree to recover the CFG's. The harder case is dangling-else:

    if x then if y then z            →  <if x then> <if y then> z
    if x then if y then z else w     →  <if x then> <if y then z else> w

`THEN` is the return symbol in the first parse and `ELSE` in the second, so whether `THEN`
closes the construct depends on whether an `ELSE` follows — which a VPG, where the tag is
a property of the symbol, cannot express. Order-based tagging fixes an order `THEN < ELSE`
and runs a stack: push call and return symbols as they arrive, and when a return symbol of
higher priority arrives, discard the lower-priority one on the stack and pair the new one
with the call beneath it. Any calls left on the stack at the end pair with the return
symbols after them. Each symbol is pushed and popped at most once, so the tagger is linear
in the number of tokens (Section III, Algorithm 2).

**The machinery (Sections III–IV).** A *dependency loop* is a cycle in the graph of `L →
s₁ L' s₂` edges in which at least one edge's right-hand context `s₂` can derive a nonempty
string (Definitions III.2, III.3); it is *well-founded* under a tagger when the tagged
`s₁s₂` is well-matched and some call in `s₁` pairs with a return in `s₂` (Definition
III.4). A *recursion tuple* `(L, s₁, s₂)` records such a loop (IV.2). A tagger is a triple
`(Σ_call, Σ_ret, M)` where `M` maps each call symbol to an ordered list of return symbols
of increasing priority (IV.1). It is *compatible* with a CFG when, for every recursion
tuple, `s₁s₂` is well-matched but `s₂` alone is not, and every rule body is well-matched
(IV.3). Algorithm 4 searches for one by backtracking (Algorithm 5) over three moves: add a
call symbol from `s₁`, pair a new call with a new return drawn from `s₂`, or extend an
existing call's return order with a new symbol (Algorithms 6–8).

**Theorem IV.1 is soundness, not completeness.** If the search returns a tagger, the
tagged CFG converts to a VPG and its language, ignoring tags, equals the original CFG's.
The paper states plainly that the algorithm "is not complete and may not return a tagger
because we impose additional restrictions on the returned tagger for efficiency reasons."

**Evaluation (Section V, Table I).** Over all 396 ANTLR grammars: **241 succeed (61%), 150
fail (38%), and 5 (1%) exceed a two-hour limit.**

**Runtimes (Table II).** Successful translations are cheap — median 0.01 s, mean 0.77 s,
max 162.33 s. Failures are not — median 0.10 s, mean 73.54 s, max 4165.08 s, the
backtracking searching a space with no tagger in it. (The table's printed column headers
are in an order inconsistent with its values; this is the only coherent assignment.)

**Success falls with grammar size (Figure 1).** Grammar counts per band: 8 under 1 KB, 20
at 1–2 KB, 92 at 2–3 KB, 75 at 3–5 KB, 80 at 5–10 KB, and 116 over 10 KB. The rate is high
below 3 KB and declines from there.

**Three reasons translation fails (Section VI), all structural rather than incidental.**

1. **Multi-token delimiters.** The algorithm tags one token. Ada2005 pairs `IF` with `END
   IF`, two tokens, and no single-token tagging exists.
2. **Call symbols hidden inside a nonterminal.** Modelica's `class_definition` rule opens
   with the nonterminal `class_prefixes` — which expands to `class`, `model`, `record` and
   others — and closes with `end`. The opening delimiter is a set behind a nonterminal, so
   there is no terminal to tag as the call.
3. **Regular subgrammars that do not look regular.** asmMASM's `expression` rule (`number
   'DUP' expression ('+' number 'DUP' expression)*`) admits no well-founded tagging, yet
   the subgrammar is equivalent to the regular expression `(number 'DUP')* number ('+'
   (number 'DUP')* number)*`. Detecting that a grammar is convertible to a regular one is
   undecidable, and converting it destroys the structure the language designer wrote down.

**Scope (Section II-B).** Parser grammars only: lexer grammars, semantic actions and
annotations are ignored. Footnote 1 is the load-bearing caveat — XML is a VPG "if a whole
XML tag is treated as a terminal symbol; this requires a lexer that returns XML tags as
tokens."

## Generalizes

**Visibly pushdown is a rung the audit's ladder does not currently name, and it is the one
worth aiming at.** Between regular and deterministic context-free sits a class that keeps
almost everything the audit wants from regular languages — linear-time recognition,
closure under complement so a rejecting filter is constructible, and mechanical comparison
of two recognizers via determinism — while still describing arbitrary nesting. Reporting
"this format is context-free" gives up all of that; reporting "this format is visibly
pushdown" keeps it. Any format whose nesting is delimited by distinct, self-identifying
markers is a candidate: XML, JSON, and nested TLV where the tag distinguishes container
from leaf.

**The test is decidable by inspection, and it is a Step 2 question.** For each token, can
you say — from the token alone, with no context and no lookahead — whether it opens a
nesting level, closes one, or does neither? If yes for every token, the format is visibly
pushdown-shaped and the strong properties are available. If some token's role depends on
what comes after it, that is the dangling-else shape, and it is where a hand-written
parser has to look ahead, guess, or backtrack, and where two implementations guess
differently.

**The three failure modes are three format-design defects with names.** Multi-token
delimiters, an opening delimiter that is a set hidden behind a nonterminal, and a
construct whose nesting is not really nesting. Each is a concrete thing to look for in a
grammar or a specification, and each has a concrete fix: make the delimiter one token (at
the lexer, if necessary), make the open marker a single distinguishable terminal, and
recognize the non-nesting construct with the weaker machine it actually needs.

**The complexity is conserved, not removed — and the tagger is part of the recognizer.**
This is the calibration to carry away, and the deck states it more bluntly than the paper.
A CFG can always be turned into a VPG by tagging, so "we parse with a verified linear-time
VPG parser" is not a complete claim about the system: the tagger runs first, over the
whole token stream, and its complexity and correctness are in scope. The general form
covers every claim of the shape "we made recognition cheap by preprocessing" — a
normalizer, a tokenizer, a canonicalizer, a framing pass. Audit the preprocessing pass as
part of the recognizer or the guarantee is about a component rather than the system.

**A tagger is a parser and therefore a differential site.** It decides, before the grammar
sees anything, which opening marker matches which closing one — and it makes accept/reject
decisions of its own: Algorithm 2 returns None on a string it cannot match. Two systems
sharing a grammar but not a tagger, or a tagger reimplemented in a second language,
disagree about structure while agreeing about syntax. The paper does not raise this; it
follows from the mechanism.

**61% of 396 real grammars, and 38% that fail for structural reasons.** A citable base
rate for how often a practical language grammar can be automatically placed on this rung,
and a warning that the rate falls as grammars grow. The failures are more informative than
the successes, because the three causes are properties of how the language was designed.

## Specific

The ANTLR repository and the restriction to its parser rules; the dependency-loop,
recursion-tuple and compatible-tagger definitions; the backtracking search and its three
extension moves; the order mapping `M` and the stack discipline in Algorithm 2; the
runtimes; and the particular grammars named (Ada2005, Modelica, asmMASM) as instances
rather than as shapes. Dangling-else itself is a programming-language phenomenon: it needs
an optional trailing clause that retroactively changes where an earlier construct ends,
which most binary wire formats do not have. The 61% figure is over grammars for
programming languages and DSLs and does not transfer to file or network formats.

## Audit actions

- In Step 2, when a format nests, apply the per-token test above before settling on
  "context-free". A format that passes it should be reported as visibly pushdown, with the
  three consequences named: linear-time recognition is achievable, a complement filter is
  constructible, and two recognizers can be compared for equivalence rather than only
  fuzzed against each other.
- Grep a written grammar (ANTLR, Bison, Yacc, ABNF) for a terminal that appears in both an
  opening and a closing position — the `L → cLc` shape, the same delimiter for open and
  close, a quote character terminating what it started. Each is a token whose stack action
  is not determined by the token, and the recognizer has to recover the missing
  information somewhere.
- Look for constructs where an optional trailing element changes which earlier element
  closed a scope — dangling `else`, an optional footer that turns a record boundary into a
  continuation, a terminator that only terminates when nothing follows. Report the
  ambiguity against the format, not against the parser that guessed.
- Where nesting is delimited by more than one token (`END IF`, a closing keyword chosen
  from a set, a two-byte sentinel split across reads), note that this is what puts the
  format off the cheap rung, and that the fix is lexical: emit the whole delimiter as one
  token so the parser sees a single call or return symbol.
- Where a system claims linear-time, verified, or formally analysed parsing on top of a
  preprocessing pass, ask for the preprocessing pass's own complexity and its own
  accept-set, and treat any pass that can reject as part of the recognizer. Where the pass
  is reimplemented anywhere else in the tree, treat it as a second parser under Step 5.
- When a project already holds a CFG and wants stronger guarantees than "it parses", C2VPG
  is a concrete thing to point at — with the expectation set by the paper: roughly three
  grammars in five convert automatically, less often for large ones, and a failure means
  the search found nothing rather than that nothing exists.

## Rules

Rule 1 above all: this is a weakening move, taking a format from context-free down to a
class whose recognizer is a deterministic pushdown automaton with the stack discipline
fixed by the input alphabet, which is as close to "no stronger than the language" as a
nesting format gets. Rule 3 secondarily — membership in the deterministic context-free
languages and closure under complement are what make agreement between two implementations
testable rather than only searchable, and the tagger-as-second-parser observation is a
differential site.

## Limits

- **Sound, not complete, and the paper says so.** A failure means this algorithm's search
  found no tagger under its efficiency restrictions. It is not evidence that the language
  is not visibly pushdown. The 38% is a property of the tool.
- **The 61% is over ANTLR grammars for programming languages and DSLs.** Nothing here
  supports a base rate for binary formats, network protocols, or document formats, and the
  dangling-else problem the paper is built around is a programming-language construct.
- **Parser grammars only.** Lexer grammars, semantic actions and annotations are ignored,
  and the entire approach presupposes a tokenizer that already exists and is correct.
  Footnote 1 makes this load-bearing: XML counts as a VPG only given a lexer that returns
  whole tags as tokens, so the tokenizer is doing work that is not analysed anywhere.
- **"Converted to a VPG" is over a new terminal set.** VPGs remain strictly weaker than
  CFGs over the same terminals. The result does not show that context-free power was
  unnecessary; it shows the structure can be re-expressed once the terminals carry tags.
- **The efficiency claim is about taggers this algorithm returns.** Tagging functions in
  general are arbitrary, and the paper calls finding efficient ones an open problem. There
  is no lower bound, no characterization of which grammars admit efficient taggers, and no
  measurement of tagger throughput on real input — only the linear-in-tokens argument for
  Algorithm 2.
- **Decidable equivalence for VPGs is a composition of two facts the paper states, not a
  claim the paper makes.** VPLs ⊆ DCFLs (Section II-A) and DCFL equivalence is decidable
  (Sénizergues, cited in Section V). No complexity figure is given for that decision
  procedure, and it is a statement about grammars, not about implementations.
- **No security evaluation of any kind.** No parser was built from a converted grammar, no
  differential was found, no vulnerability is reported, and no converted grammar was
  compared against the original for accepted-language differences beyond the proof.
- **Failure is expensive.** Five grammars exceeded a two-hour limit, and failing runs
  average 73.54 s with a maximum over an hour. A tool that costs more when it cannot help
  is awkward to put in CI.
- **Theorem IV.1's proof is a sketch** resting on the tagged-CFG-to-VPG construction from
  the authors' prior TOPLAS work; the language-equivalence half is one sentence.
- **Table II's column headers are printed inconsistently with its values.** The reading
  given above is inferred, and no other assignment is internally coherent.

## Existing coverage

- **Nothing in `references/` mentions visibly pushdown grammars, automata or languages** —
  `grep -rin "visibly pushdown\|VPG"` over the skill returns only bibliography entries for
  this paper and its deck. The ladder table in `grammar-classification.md` runs regular →
  deterministic context-free → nondeterministic context-free → context-sensitive →
  recursively enumerable, and the rung this paper is about sits inside its second row
  unnamed. The file's "Parse time and decidable agreement are separate axes" qualification
  is the place this material bears on most directly: PEGs are the example of linear
  parsing without decidable equivalence, and VPGs are the opposite case — both properties
  at once — which the file has no example of.
- `grammar-classification.md`'s "Weakening a format" list already recommends one authority
  per fact, canonical encodings, and nesting expressed structurally with an explicit depth
  bound. Single-token, distinct open and close delimiters would be a new entry there, and
  `format-design.md`'s in-band-signaling material is the neighbouring argument.
- `peg-packrat.md` and `parser-combinators.md` carry the linear-time-guarantee-with-
  preconditions material, which is where the tagger-is-part-of-the-recognizer point
  belongs; `differentials.md` carries "a detector run before the parser is a parser with a
  smaller domain", which is the same observation about a preprocessing pass from the other
  end.
- Among the notes: `fisher-locking-front-door-2021.md` records a Galois ladder slide that
  does list visibly pushdown automata between restricted CFGs and LL(k);
  `lampesberger-xml-learner-2016.md` has XML mapped onto a visibly pushdown alphabet with
  `startElement` as calls and `endElement` as returns; and `woods-rl-grit-2021.md` states
  the visual-demarcation precondition and confirms that `references/` mentions no visibly
  pushdown languages. Three notes now point at the same missing rung.

**Verdict: clears the bar.** The visibly pushdown rung and its per-token test are a Step 2
addition; the three failure modes are format-design findings; and the
tagger-is-part-of-the- recognizer point calibrates every "linear-time after preprocessing"
claim.
