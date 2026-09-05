# paranjpe-bohemia-2021

## What it is
Paranjpe and Tan's Bohemia is a black-box validator for parsing *libraries* — not for the
parsers people write with them. The premise is that a grammar file plus a generator is
trusted as though the generator were correct, while in practice parsing libraries are
validated only by whatever test grammars past users happened to file bugs about. Bohemia
adapts Le, Afshari and Su's Equivalence Modulo Inputs technique from compiler testing to
grammars: take a context-free grammar G and a set of input strings I it generates, mutate
G in ways that provably preserve its behavior *on those strings*, and require the library
to produce equivalent parsers for G and for each variant H. Equivalence is defined in two
stages (Section IV-A) — both parsers recognize every string in I, and both build the same
parse tree for each. Any disagreement, hang, or memory exhaustion is a library bug. The
tool is 400 SLOC of Python plus ~200 more of per-library input and output adapters; it was
run against five libraries implementing four different parsing algorithms and found nine
bugs.

## Claims and figures
- Four mutation strategies (Section IV), composed in the order Unroller -> Roller ->
  Adder -> Pruner (Section V-A):
  - **Prune dead productions**: remove productions not used in any traversal that
    generates a string in I. Parse trees must be unchanged.
  - **Add productions**, two kinds: *structurally similar* alternatives — replacing `)`
    with `]` and `}` in `( START )` so an LR(k) parser must choose among three
    productions on seeing `(` and backtrack when wrong — and *mutual recursion*, adding
    `ATOM -> START` to a grammar where `START -> ATOM`, testing whether the library
    detects the cycle rather than looping. Parse trees must be unchanged.
  - **Roll productions**: split `S -> A1...An` at a boundary, introducing a fresh
    nonterminal. This *does* change the parse tree, so the new nonterminals are tagged
    inlinable and the checker collapses them before comparing.
  - **Unroll productions**: add a production straight from a node to the partial
    intermediate string below it in the traversal, shortcutting expansions. This makes
    the variant grammar **ambiguous** on purpose.
- The equivalence checker compares trees node by node from the root, inlining any node
  tagged inlinable and continuing; O(n) in tree nodes (Appendix A).
- Nine bugs across five libraries (Table I): Lark 4, Nearley 1, Derpy 2, Happy 1,
  Earley.rb 1. By algorithm: four in Earley parsers, one in CYK, two in a derivative
  parser, two in LALR. By kind: two output mismatches (wrong parse tree), seven infinite
  loop or memory overflow. By status: one already known, four new and confirmed by
  developers, four new and unconfirmed because the developers did not reply; one Lark
  Earley bug was fixed as a result.
- Two of the nine bugs, 5 and 7 (Sections VII-B and VII-D), fire on the *original*
  unmutated grammar and input. In Bug 5 Derpy's derivative parser fails to recognize a
  string that is in the language and returns an empty parse tree; in Bug 7 it hangs. The
  grammars are ordinary arithmetic-expression grammars with parentheses and infix
  operators.
- Bug 8 (Section VII-E): after an unroller mutation adds the redundant production
  `START -> 1 + 1 + START` to a grammar that already generates the input `1+1+1`, Lark's
  LALR parser fails to recognize the string. Happy's LALR parser accepts it. Bug 9 is the
  converse — a roller-plus-adder variant that Happy's LALR loops on and Lark's LALR
  parses.
- Bug 6 (Section VII-C): Lark's Earley parser builds a tree for the variant grammar that
  contains "internal library specific data structures that should not be visible" — the
  parser's own implementation state leaking into the result the caller consumes.
- Bug 1-4 (Section VII-A): one roller-plus-adder variant of `START -> a START b | c`
  hangs Lark's Earley and CYK parsers, exhausts memory in Nearley, and hangs Earley.rb —
  four libraries, one mutated grammar.

## Generalizes
The transferable finding is that **the accepted language of a generated parser is not the
language of the grammar file**, and the gap is not a rounding error: two LALR
implementations of the same nominal algorithm disagreed on which strings are in the
language of the same grammar. Wherever an audit's Step 1 answer to "what defines this
format" is "the `.g` / `.lark` / `.y` file", the library and its version belong in the
answer too, and the generator is inside the trust boundary in exactly the way
`trust-chains.md` treats any stage whose output the next stage cannot re-check.

The sharper, immediately actionable corollary is about **algorithm choice as a
configuration knob**. Lark exposes LALR, Earley and CYK for the same grammar; the paper's
Bug 8 and Bug 9 show LALR implementations differing on membership, and Bugs 1-4 show one
grammar hanging Earley and CYK in one library while other libraries survive it. A diff
that switches backend for performance is therefore a change to the accepted language, on
the same footing as reordering PEG alternatives in `peg-packrat.md`. This also qualifies
that file's Hammer "backends are a classification oracle" recommendation: the oracle
reports the backend's *implementation*, and a library that miscompiles a grammar under one
backend gives a wrong answer with a confident face.

The testing method generalizes further than the tool does. Metamorphic testing over
equivalence-preserving grammar mutations gives a **test oracle where no second
implementation exists**, which is the gap in `differentials.md`'s list: round-trip
idempotence, canonicality and differential fuzzing all need either a serializer or a rival
parser, and accept-set diffing needs a trusted generator for the declared grammar. EMI
needs only one library and a grammar. The two mutations that carry the most signal are
generic: adding a redundant-but-derivable production (does the parser still accept what it
accepted?) and adding a cycle through a nonterminal that can be reached without consuming
input (does the library detect it or hang?). Both are checks any project with a grammar
file can run.

Two of the nine bugs also generalize as a class rather than as instances: a recognizer
that **rejects a string in its own declared language** (Bug 5) is a completeness failure
in `grammar-classification.md`'s vocabulary, and one that **hangs on a conforming input**
(Bug 7) is a termination failure — both on grammars nobody would call adversarial. A
report that treats "we use a parser generator, so the grammar is the language" as settled
is asserting soundness, completeness and termination of a component nobody tested.

## Specific
The mutation strategies' construction — traversals, mnemonics, partial intermediate
strings, the inlinable tagging that lets rolled and unrolled trees be compared — is
machinery of this tool. The five libraries, their per-library bug counts, and the specific
arithmetic grammars in Figures 9 through 14 are not a population anyone should generalize
from; they are the libraries whose input and output adapters were written. Bohemia's
restriction to libraries accepting arbitrary context-free grammars, which excludes LL and
PEG libraries by construction (Section II), is a property of the method's reliance on
grammar mutation rather than a statement about those libraries' quality.

## Audit actions
- In Step 1, when a format's defining artifact is a grammar file, record the library and
  version alongside it. "The language is what the grammar says" is a claim about a
  third-party component, not a fact about the code.
- Check the library's bug tracker for open recognition bugs against the algorithm the
  project actually uses, and check whether the project pins a version. The four
  unconfirmed bugs in this paper are still latent in whatever versions shipped.
- Treat a change of parsing backend or algorithm in a diff — Lark's `parser=` argument and
  its equivalents — as a change to the accepted language, and require the same evidence a
  grammar change would need.
- Where a grammar is ambiguous, find out what the library does with the ambiguity: return
  all trees, return one, or fail. Bug 8 is an LALR parser rejecting a string because of an
  added production that made the grammar ambiguous, and any grammar with duplicated
  derivable productions has that shape by accident.
- Look for cycles among nonterminals that can be entered without consuming input. This is
  the CFG-library analogue of the left-recursion and star-loop checks in `peg-packrat.md`,
  and the paper shows four libraries hanging or exhausting memory on one such grammar.
- Recommend an EMI-style regression check where a project owns its grammar: prune
  unreachable productions, add a derivable production, roll a rule into a fresh
  nonterminal, and require the parser to accept the same corpus and build the same tree
  modulo the introduced nonterminals. It needs no second implementation.
- Inspect what the parse tree actually contains before downstream code walks it. Bug 6 is
  library internals appearing as nodes; any consumer that dispatches on node type is
  processing something the grammar does not describe.

## Rules
Rule 3 principally, at a site the corpus does not currently name: the grammar and the
generated parser are two components that must agree about a language, and the paper
demonstrates them disagreeing, as well as two independent LALR implementations disagreeing
with each other. Rule 1 secondarily, in the negative direction — the seven hang and
memory-exhaustion bugs are termination failures in the recognizer, and a recognizer that
does not halt has more power available to the input than the format's class predicts.
Nothing here bears on Rule 2.

## Limits
No bug found here is shown to be a security bug. The paper opens with psychic paper, the
Windows media parsers and the Yacc and Flex CVEs as motivation and then asserts that wrong
parse trees "may trigger the generation of wrong semantic values that harm the system"; it
demonstrates no exploit, no CVE, and no downstream consequence for any of the nine. The
denial-of-service claim for the seven hang and overflow bugs is the strongest supported
one, and even there the trigger is a *grammar*, not attacker input, in five of the seven —
only Bugs 5 and 7 fire on an input against an unmutated grammar, and both are in Derpy, a
research implementation of parsing with derivatives rather than a production library.

The grammars Bohemia tests carry **no semantic actions** (Section IV-A), which is stated
as a design decision to keep adapters simple and named as future work. Essentially every
real deployed grammar has semantic actions, and those are where the parse-to-application
boundary lives, so the evaluated configuration is not the configuration anyone ships.

The population is five libraries chosen because adapters could be written for them, four
of them Earley, CYK or derivative parsers whose use in security-relevant input handling is
rare compared to LALR and recursive descent. LL and PEG libraries — which includes most of
what `peg-packrat.md` and `parser-combinators.md` cover — are out of scope by
construction. Nine bugs across five libraries is not a base rate: the paper reports no
count of mutations generated, no runtime, no false-positive rate, and no measure of how
many grammars were seeded. It also explicitly declines to compare Bohemia against general
fuzzing, listing that as future work while claiming the output-mismatch bugs "would be
hard to find" by fuzzing on the strength of manual inspection.

The mutual-recursion mutation has an acknowledged soundness gap (Section IV-C): a library
that unwinds the recursion a few steps would produce a legitimately different parse tree
and be scored as buggy. The authors report that none of the tested libraries did this and
ignore the case thereafter.

## Existing coverage
`differentials.md` covers the parse-tree differential as the sharp form of the concept,
gives the zeroth/first-order hierarchy, and lists four test techniques — round-trip
idempotence, byte-level canonicality, differential fuzzing, accept-set diffing — all of
which need a second artifact this method does not. It does not treat the grammar and its
generated parser as the two disagreeing components. `parser-combinators.md` warns that a
generator does not fix an unsafe host language (Cloudbleed and Ragel) and that generators
fail when the format outgrows the tool's class, and its "'Verified' is a scoped claim"
section asks which artifact is deployed — adjacent, but about verified parsers rather than
about unverified libraries being wrong. `peg-packrat.md` has the left-recursion and
star-loop checks, the "order is semantics" rule for reordering alternatives, and the
Hammer backend-as-oracle recommendation this paper qualifies. `grammar-classification.md`
supplies the soundness / completeness / termination vocabulary these bugs fall into.
`grammar-inference.md` covers recovering a grammar rather than validating a library
against one. Nothing in the tree currently says the parsing library is inside the trust
boundary, mentions EMI or metamorphic testing, or flags a backend switch as a language
change.
