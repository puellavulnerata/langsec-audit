# lucas-top-down-peg-scaffold-2024

## What it is

A slide deck from Natarajan Shankar (SRI) and Zephyr Lucas (Dartmouth) reporting work on a
verified PEG parser inside PVS, extending Blaudeau and Shankar's verified packrat parser
interpreter (CPP 2020). The parser is organised around a **scaffold**: a two-dimensional
array indexed by input position and nonterminal, holding one entry per cell, where an
entry is `fail`, `pending`, `loop`, `good` or `push`. This is packrat's memo table made
explicit and given a datatype rich enough to carry the parser's own bookkeeping. Three
contributions are claimed. First, **runtime loop detection**: rather than restricting the
parser to grammars that pass a conservative static well-formedness check, the scaffold
detects dependency loops for the actual input during the parse, so `loop` becomes a third
parse outcome alongside success and failure. Second, a **proof of parse** that falls out
of the PVS proof invariants, can be checked independently, and from which the parse tree
is extractable. Third, two grammar-level modifications for speed: replacing several PEG
constructors with a single Birman–Ullman `let x = A then B else C`, and widening the base
case from a single terminal byte to an arbitrary DFA. The deck also reports on what the
verification cost and how the proofs held up under change. DARPA-funded (HR001119C0075 and
HR001119C0121).

## Claims and figures

- **The scaffold and its entries.** `scaffold(len) : TYPE = ARRAY [pos: upto(len) -> ARRAY
  [non_terminal -> (nice_entry?(len, pos))]]`, with the entry datatype `fail(dep) |
  pending | loop | good(dep, span) | push(pos, nt)`. The PEG datatype itself is `epsilon |
  failure | any(p) | terminal(a) | concat(e1,e2) | choice(e1,e2) | check(e) | neg(e)`,
  over a byte alphabet and 255 nonterminals.
- **Loop detection is done at runtime because it cannot be done statically.** "Non-trivial
  left recursion is provably impossible to detect within a grammar." The deck
  characterizes the two existing responses as either modifying PEG semantics to define
  behaviour for left recursion (e.g. treating any instance of it as failure) or
  introducing "necessarily conservative checks of well-formedness" and parsing only
  grammars that pass. This work instead detects a dependency loop in the scaffold **for
  the given input**.
- **Proof of parse.** Defined as "a structure which can be used to verify a correct
  parse", with formats defined for success, failure *and* loop outcomes and valid proofs
  extracted from the parser's output. Claimed properties: the proof falls out of the PVS
  invariants naturally, can be independently verified, the parse tree is easily extracted
  from it, and building and checking it has "negligible overhead". The theory point is
  honest: for CFGs proof-checking is provably cheaper than parsing (Chomsky and
  Schützenberger 1963), and "open question whether or not this is easier for PEGs."
- **Let-Then-Else neither gains nor loses power.** `lte(A, B, C) ≡ AB / (!A)C`, and in the
  other direction `AB ≡ lte(A, B, f)`, `A/B ≡ lte(A, ε, B)`, `&A ≡ lte(lte(A, f, ε), f,
  ε)` and `!A ≡ lte(A, f, ε)`. The motivation given is that even with memoization a PEG
  "can be slow because it is not backtracking efficiently from failure."
- **DFA tokenization.** Changing the base case from a single terminal to any DFA, with the
  parenthetical warning: "This is tricky — DFA and PEG semantics are not compatible."
- **Measured speedups, explicitly non-rigorous.** Let-Then-Else: around 30%. With the DFA
  construct: parsing time halved. The slide says "Currently non-rigorous testing."
- **What the verification cost.** "The original proofs were hard: took around four to six
  weeks with over 150 nontrivial proof obligations." The proofs then "replayed robustly
  through these modifications even though the change was significant."
- **Four named sources of proof non-robustness**, with the remark that "a lot of
  post-processing is needed to define proof strategies and refactor proofs to make them
  robust": proof commands that mention formula numbers break when a sequent's formulas are
  reordered; commands containing expressions break when those expressions change, for
  instance when Skolem names change; a change in the order of cases desynchronizes a
  proof; and changed definitions detach proof obligations from their proofs.
- **PVS2C** generates "safe, efficient, standalone C code for a full functional fragment
  of PVS", translating through an intermediate language in A-normal form with a light
  static analysis identifying reference release points. Listed under future work:
  "Verification of code extractor."
- Other future work: lazy scaffold column allocation for sparse DFA-based PEG parsing,
  adding attribute grammars and views to PEG semantics, an abstract machine that would
  formalize this and other parsing algorithms, and rigorous profiling.

## Generalizes

**A parser with a runtime loop detector has three outcomes, and the third one needs a
disposition.** This is the audit action the deck earns. `peg-packrat.md` currently frames
the termination question as static: is the grammar well-formed, and does anything check it
before the first parse. A runtime detector answers a different question — did *this*
parse, on *this* input, cycle — and returns a verdict that is neither accept nor reject.
Every caller then has to decide what that means, and the answers diverge: treat it as
rejection and the parser is safe but the accepted language is now input-dependent; treat
it as success on partial results and Rule 2 is violated; ignore the distinction and a loop
is indistinguishable from a failure in the logs. Wherever a recognizer can return "I could
not decide", find the code that consumes that verdict and name what it does.

**Runtime detection moves termination from a property of the grammar to a property of the
pair.** The trade is real and worth stating in both directions when recommending it. A
conservative static check rejects grammars that would in fact have terminated, and the
grammar author has to restructure; a runtime detector accepts any grammar and pays with an
accept-set that no longer follows from the grammar alone. For Rule 3 this matters: two
implementations of the same grammar, one with a static check and one with runtime
detection, do not accept the same language, and neither does the same implementation on
inputs that approach the boundary.

**A proof of parse is worth asking for as a boundary artifact, and this is the second
independent instance.** The corpus already carries Parsley's version. What Shankar and
Lucas add is that the structure fell out of the correctness invariants rather than being
designed separately, that it covers failure and loop outcomes as well as success, and —
importantly — that the complexity claim is honest: for CFGs, checking is provably easier
than parsing; for PEGs, nobody knows. So "the checker is cheaper than the parser" is a
claim to demand evidence for, not to assume, and "negligible overhead" here is an
unmeasured assertion about building the proof rather than a theorem about checking it.

**The cost of verifying a parser, and the cost of keeping it verified, are separate
numbers and both belong in a recommendation.** Four to six weeks and 150-plus nontrivial
proof obligations is the first number. The second is the maintenance story, and the four
named failure modes are the transferable part: proofs that reference formula positions,
that embed generated names, that depend on case ordering, or that are attached to
definitions all break when the specification moves. When an audit recommends verifying a
component, or evaluates a project's claim to have done so, ask what happens to the proofs
on the next change — and take "a lot of post-processing" as the realistic answer rather
than an admission of poor practice.

**Widening the base case is a lexer, and the seam is where a differential would live.** A
PEG whose terminals are single bytes does token-level work at byte granularity; putting a
DFA in the base case halves the time and reintroduces a two-level language. The deck's own
warning — DFA and PEG semantics are not compatible — is the generalizable caution: a DFA
is longest-match, PEG choice is ordered and shortest-successful, and any implementation
that composes the two has to decide which discipline wins at the seam. Wherever a
hand-written tokenizer sits under a PEG or combinator grammar, ask whether the tokenizer's
match policy and the grammar's choice policy agree, because that seam is invisible in both
artifacts.

**The deployed artifact is not the proved one, again.** PVS2C produces the C; verifying
the extractor is future work. This is the standard scoped-verification question and it is
answered here in the paper's own future-work list, which makes it a clean example to cite
when asking it elsewhere.

## Specific

The PVS datatypes, the scaffold's five-constructor entry type, the 255-nonterminal bound,
the `buildproof`/`buildloop`/`buildtree` structure, and PVS2C's A-normal-form pipeline are
all specific to this implementation. The 30% and 2× speedups are properties of one unnamed
benchmark under testing the authors call non-rigorous and should not be quoted as
expectations. The Let-Then-Else equivalences are a fact about PEG algebra and would
transfer, but no audit action depends on them: they are an implementation optimization
internal to a parser generator, not something an auditor of consuming code can check.

## Audit actions

- Where a recognizer can report anything other than accept or reject — a loop, a timeout,
  a resource limit, an "unknown" — find every caller and establish what each does with it.
  An inconclusive parse treated as a rejection is correct; treated as anything else it is
  a Rule 2 finding.
- Where a PEG or recursive-descent parser handles non-termination at runtime rather than
  by a static grammar check, note that the accepted language now depends on the input and
  the detector, so it cannot be read off the grammar and cannot be compared with another
  implementation's by comparing grammars.
- When recommending verification, state the maintenance cost as well as the construction
  cost, and ask specifically what happens to the proofs when the specification changes.
- Where a component claims a verified parser, ask which artifact is deployed and whether
  the extractor or code generator that produced it is itself verified.
- Where a tokenizer sits beneath a PEG, combinator or recursive-descent grammar, check
  whether the tokenizer's longest-match policy and the grammar's ordered-choice policy can
  disagree at a token boundary.
- Where a parse result crosses a trust boundary or is serialized and read back, ask
  whether the parser can emit a checkable proof of parse instead — and ask for evidence,
  not assumption, that checking it is cheaper than re-parsing.

## Rules

**Rule 2** most directly: a parser that can terminate with "loop" has a third disposition
besides accept and reject, and Rule 2 is a statement about a decision on the whole input —
so the caller's handling of the third case is where the rule is kept or lost. **Rule 3**
in two places: a proof of parse lets a second component check the first's result instead
of re-parsing, which removes a differential rather than testing for one; and a runtime
loop detector makes the accepted language a property of grammar-plus-input, so two
implementations of one grammar can differ without the grammar differing. **Rule 1** only
in that the Let-Then-Else reformulation is explicitly power-preserving in both directions,
which is the right thing to establish about any change to a recognizer's notation.

## Limits

- Slides only; no paper in this corpus. The loop-detection algorithm, the proof-of-parse
  format and the soundness argument are shown as PVS fragments without explanation.
- The performance numbers are labelled non-rigorous by the authors, with no benchmark
  named, no corpus, no hardware, and no baseline other than the previous version of the
  same parser. "Negligible overhead" for the proof of parse is asserted with no
  measurement at all.
- No security evaluation. No vulnerability, no differential, no comparison of accepted
  languages against another PEG implementation.
- The claim that non-trivial left recursion is "provably impossible to detect within a
  grammar" is stated without citation on the slide and sits uneasily beside the decidable
  well-formedness check the corpus already documents from Ford — the intended reading is
  presumably that the *conservative* check rejects grammars that would terminate, not that
  no sound static check exists. Do not carry the slide's phrasing forward.
- The verification is of the parser *interpreter* over a PEG datatype, not of any
  particular format's grammar. Nothing here says anything about whether a grammar
  describes the format it claims to.
- PVS2C's output is not verified, and the deck says so.
- The DFA base case is described as tricky because the semantics are incompatible; the
  deck does not say how the incompatibility was resolved, so the correctness of that
  modification rests on the replayed proofs alone.

## Existing coverage

- `peg-packrat.md` is where all of this belongs. It already has "Well-formedness is
  checkable; completeness is not", including that well-formedness implies termination, is
  computed by fixed-point iteration, and that the audit question is whether anything runs
  it before the first parse. Runtime loop detection is a third option not currently
  described, and the three-outcome consequence is not in the file or in its checklist.
- `peg-packrat.md` also has the left-recursion and star-loop material, and points at
  "Termination as a type obligation" in `parser-combinators.md` as the third position
  where the star-loop condition has no expressible instance. Runtime detection is a fourth
  position and sits at the opposite end of that spectrum from the type obligation.
- `parser-combinators.md`, "A proof of parse is a boundary you can check cheaply", already
  makes the recommendation from Parsley. This is a second instance in a different tool,
  plus the open complexity question that qualifies the word "cheaply" for PEGs.
- `parser-combinators.md`, "'Verified' is a scoped claim; find the scope", already asks
  which artifact is deployed. The unverified PVS2C extractor is a clean instance.
- Nothing in the tree currently gives a cost figure for verifying a parser, or discusses
  proof maintenance under specification change; the four named non-robustness sources are
  new.
- Nothing in the tree discusses the tokenizer/grammar seam as a place where match policies
  can disagree.
