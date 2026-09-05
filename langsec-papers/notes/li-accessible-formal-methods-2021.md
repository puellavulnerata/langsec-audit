# li-accessible-formal-methods-2021

## What it is

An eight-page LangSec/IEEE SPW 2021 paper by Letitia W. Li and Greg Eakman (FAST Labs, BAE
Systems) with Elias J. M. Garcia and Sam Atman (Special Circumstances), funded under DARPA
SafeDocs (HR001119C0072). The problem is that a PDF reader must decide whether a document
is malicious or invalid, and that decision splits in two: syntax (is this a well-formed
string of the input language) and semantics (do the parsed objects satisfy the standard's
rules about types, required fields and cycles). The paper builds both halves in ACL2 — a
first-order theorem prover based on a subset of Common Lisp — and then argues that
requiring developers to write ACL2 is the reason this never happens in practice. Its
contribution is therefore as much a workflow as a parser: a metalanguage called **Tower**,
written as S-expressions and driven from a GUI, from which the authors generate both the
ACL2 functions with their correctness theorems *and* an equivalent C function, so that a
developer who does not know the prover can still add a verified check. Scope is PDF
throughout, with a claim that the Tower structure carries to other document formats.

## Claims and figures

**Semantic rules cannot be checked during syntax parsing (§I).** "During syntax parsing,
objects referenced in the field of another object may not have been yet parsed, and
therefore we cannot check any of the attributes of the referenced object (such as its
type, or even its existence)." So semantic properties are checked after the first parse,
whether inside the parser or beside it.

**The pipeline (§I, Figure 1).** A grammar drives a code/proof generator; one branch
produces a Hammer-based PDF parser in C plus a C format validator, the other an ACL2
verified parser plus an ACL2 format validator; both feed a valid/invalid verdict. The
Hammer-based C parser is the operational one and is what actually analyses documents; the
ACL2 parser is a proof-of-concept that the authors intend to grow into an equivalent of
it. Only the *validator* half is generated from Tower.

**PDF object types (§II).** "Every major structure in PDF, including the xref table and
trailer, is constructed from the eight built-in types of objects: boolean values, integer
and real numbers, strings, names, arrays, dictionaries, streams, and the null object."

**Why the naive parse fails (§III).** Parsing forward from the start of the file looking
for `<integer> 0 obj` and `endobj` breaks when those strings occur inside a stream, and
looking for the `xref` tag has the same problem; it would also still require checking
offsets against the xref table to learn which objects are in use.

**Grammars cannot express the offset jump (§III).** "Context-free grammars like Augmented
Backus–Naur form (ABNF) cannot express the jump to offsets required in PDFs, which can
instead be described with Parsing Expression Grammar rules", citing Medeiros and
Ierusalimschy's parsing machine for PEGs. Listing 2 is accordingly an ABNF grammar
supplemented with explicit jump annotations of the form "match (XrefOffset) from file
start, apply rule Xref". Parsing starts from the trailer — described as unambiguous — then
the xref table, then the objects at the offsets it names.

**The verified parser (§IV).** Composed from verified functions with ACL2 proofs of
soundness and completeness — that the functions reject malformed input and accept all
valid input. Admission to ACL2 already guarantees termination. Listing 3 is the top-level
`parse-pdf`: read the file as a list of characters (needed to jump to offsets), find the
last `startxref`, parse the number between it and the last `%%`, take the xref section as
the characters between that offset and the start of the trailer, parse it into offsets,
and parse all objects at those offsets. Stated behaviours: the parser assumes the PDF
matches the grammar and **ignores the header check**; **objects not referenced in the xref
table are not parsed**; and object references are *not* followed during syntax checking,
because following them may not terminate on cyclic references (citing Bogk and Schöpl).
The parsed "number of entries" is not used in parsing but is checked against the final
number of xref entries as a semantic property.

**The specification and the model (§V).** ISO 32000-2 is "a hand-written 700+ page
document that uses natural language with some structure indicated through the use of
formatting and tables". The Arlington PDF DOM, produced by the PDF Association under
SafeDocs, is a specification-derived machine-readable definition of PDF 2.0, extracted
semi-automatically from the standard's tables and then manually corrected.

**Four rule types (§V).** The rules the authors currently express, "as provided by the PDF
specification rule tables":

- **Required field rules** — a field the specification marks Required for that object type
  must be present (an OutlineItem must have a Parent).
- **Referenced object type rules** — the referenced object must be of a permitted type,
  per the Link column (an OutlineItem's `/Prev` must be another OutlineItem).
- **Value type rules** — the value in a field is constrained (Count must be a positive
  integer, or a reference to an object that is an integer).
- **Cycle rules** — circular references on certain fields, `/Kids` in a page tree and
  `/Next` in an outline, may cause reader errors.

Table I gives the PageTreeNode row: `Type`, `Parent`, `Kids`, `Count`, all four Required,
with `Type` fixed to `Pages`, `Count` constrained positive, and `Parent` linked to
PageTreeNode or PageTreeNodeRoot.

**What violations do to readers (§V).** "Violations of the specs can cause various errors
in the PDF reader, including cyber exploits or unintended behavior such as error messages,
a blank document, or a document displayed differently than desired. For example, if the
Kids field did not point to a Page Tree or Page, then some readers would display blank
pages and Adobe Reader would display an error message. Missing required fields, such as
Count, can also cause errors, where regardless of the number of PageObjects referenced,
the document will only contain a single page."

**Termination for cycle checks (§V).** A function that follows object references will not
terminate on a cycle and so cannot be admitted to ACL2. The bound used is the object
count: "In a PDF without cycles with N total objects, each object refers to the next
object, and etc, then at most there can be N-1 references. If the number of expansions
exceeds the length of the list, then a cycle must be present and the function terminates."

**Generation and proof (§VI).** Each Tower expression becomes a single-expression ACL2
function plus theorems, rather than one large function with lemmas. Iterations over a list
(`ForAll`) are proved by induction: a base case for a one-element list, an inductive step,
and a conclusion that the iterate returns true exactly when the per-element check does;
the proof hint tells the prover not to expand the per-element function, so the iteration
proof depends only on the fact that it is passed an object list. The claimed review
benefit is that "we only require the reviewer check the translation for helper functions
and single expression code translations, instead of longer functions with multiple inner
expressions". The same Tower expression also emits the equivalent C, and modularity means
one sub-expression can be swapped for another without touching the rest.

**Evaluation (§VI).** "We tested our validator on a set of PDFs provided by the SafeDocs
program with known semantic errors." Parsing was done by the provided Hammer-based parser
and the AST passed to the validator. "We identified 4 PDF with cycles, including the
example provided by Caradoc, and another with object reference errors." In the Listing 5
file the seeded error was a PageTreeNode (object 6) missing its required `/Kids`; the
validator additionally found that the same object was missing the required `/Count`, and
that object 2's `/Kids` referenced object 3, which declares `/Type /StructTreeRoot` while
carrying none of the characteristic fields of a StructTreeRoot and all of the fields of a
Page object.

**Related work (§VII).** Caradoc validates typing, hierarchy and cyclic references but
does not systematically generate and check rules from the whole specification. JHOVE
checks well-formedness of catalog, page tree, page, font and stream objects but presents
no grammar, verified parser or validator. Bogk and Schöpl's Coq parser proves termination
and handles syntax but not the standard's semantic properties. Parsley reasons about data
formats including PDF indirect objects and does some semantic validation such as unique
object numbers. Kestrel's ACL2 ABNF parser has soundness and completeness theorems and an
unimplemented `parse` function. Narcissus derives encoder and decoder together in Coq with
a proof that they are inverses.

## Generalizes

- **The reason graph rules cannot be checked while parsing** — at the moment a reference
  is parsed, its referent may not have been — is a property of every format whose meaning
  is a graph, not of PDF.
- **The four rule shapes.** Required fields, permitted referent type, value constraints,
  acyclicity on named edge sets. These are the shapes a specification's object tables take
  in any format with typed nodes and typed edges.
- **Bounding reference expansion by the element count** to make a cycle check terminating.
  This is the form of the check that a prover will admit, and it is different from a
  visited set: cheaper, and it detects a cycle without localizing it.
- **The two-artifact "verified" pattern** — a proved artifact and a deployed artifact with
  an argument connecting them — together with the paper's own candour about which is
  which.
- **Generating both the proved and the deployed check from one source expression**, so
  that review is of single-expression translations rather than whole functions. That is a
  transferable engineering answer to "the proof is on code we do not ship".
- **The observation that an index-driven format needs a grammar formalism with an added
  jump primitive**, and that ABNF alone cannot state it.

## Specific

The eight PDF object types, the PageTreeNode key table, `/Kids`, `/Next`, `/Prev`, the
Arlington DOM, and the trailer-first parse order are PDF. ACL2's single-threaded `state`
object — one copy only, and every function taking it must return it — and the use of
`search ... :from-end` to find the last `startxref` are ACL2 mechanics. The GUI's layout,
which mirrors the semantic PDF object grammar of Listing 4 (type, then field, then
function, then optional value), is specific to this format's object shape, though the
authors expect the Tower structure underneath to survive a format change.

## Audit actions

- Ask which of the four rule kinds the code implements, and where. A codebase with a
  syntax parser and no graph-validation stage has three of the four missing and nothing
  announcing it.
- Where a cycle check exists, ask what makes it terminate. An expansion bound derived from
  the element count is the version a prover will accept; a visited set is the version that
  tells you which edge closed the cycle. Either is better than neither, and the absence of
  both on `/Kids`, `/Next`, `/Prev` or any parent pointer is a finding.
- For any "verified parser" claim: which artifact is deployed, what the equivalence to the
  deployed one rests on, and what the verified artifact excluded. This paper answers all
  three against itself, which makes it a good calibration example — the ACL2 parser skips
  the header check, never parses unreferenced objects, and is not proved equivalent to the
  C parser that actually runs.
- Check that the semantic validator consumes the same parse result the consumer will use.
  Here the validator takes the AST from the operational Hammer parser, which is the right
  shape; a validator that re-parses the file is a second parser and a differential.
- Where checks exist in two languages — a reference implementation and a production one —
  ask whether they are generated from one source or maintained in parallel.
- Ask whether *inherited* attributes are validated. Li names PDF's inheritable fields (a
  required `MediaBox` may be present or inherited from a parent) as unhandled; "required
  field present" is the wrong rule when the specification means "present or inherited",
  and a checker implementing the literal rule produces false positives while one
  implementing neither produces silence.
- Where a format is index-driven, ask whether its written grammar can express the jump at
  all, or whether the grammar covers only the parts reachable by forward parsing.

## Rules

Mostly **Rule 2**, at the level of the artifact rather than the byte string: a
syntactically well-formed object graph that violates the standard's type and cycle rules
has not been fully recognized, and acting on it is processing before recognition
completed. The paper's own framing — syntax first, then semantics, with the semantic stage
necessarily after the whole parse — is Rule 2 for a format whose validity is a property of
the whole.

Secondarily **Rule 1**: the cycle rules exist because following references is a
non-terminating computation over attacker-supplied structure, and the termination bound is
how the checker is kept weaker than the input it is checking.

**Rule 3** only obliquely: the paper's motivation for generating ACL2 and C from one
expression is precisely that two hand-written implementations of the same check will
diverge.

## Limits

- **The soundness and completeness proofs are on generated functions and small helpers**,
  not on the parser as a whole against ISO 32000. The examples given are of the shape
  "`parse-number` returns NIL if the input contains any non-digit characters, and returns
  a number for all valid input".
- **The two parsers are not proved equivalent.** "If we can demonstrate the equivalence of
  the operational and verified parsers, guarantees of our verified parser can then extend
  to the operational parser" is conditional, and §VIII lists making the ACL2 parser
  functionally equivalent to Hammer as future work.
- **The Tower-to-C translation is not proved either.** The proposed evidence is
  differential testing that had not been done: "we could generate many objects with
  various types to pass as input into the functions expressed in ACL2 vs C, and test that
  the outputs are in fact equivalent."
- **The ACL2 parser is hand-written and hard-coded.** §VIII: it was "manually written with
  the grammar as a reference", and grammar changes require manual edits to both the parser
  and its proofs. Generating the parser from the grammar is future work.
- **The evaluation is a handful of files with known seeded errors**, not a corpus study.
  No count of files tested, no false-positive rate, no throughput, no comparison against
  Caradoc or JHOVE on the same set. Four PDFs with cycles and one with reference errors
  are the reported findings.
- **Coverage exclusions in the parser.** No header check; objects the xref table does not
  reference are never parsed, so the tool can say nothing about unreferenced objects or
  cavities; references are not resolved during syntax parsing.
- **Untested on much of the format.** §VIII: not tested on a wide range of PDFs containing
  the less common objects, nor on a PDF with incremental updates; inheritable fields
  unhandled.
- **The rules carry no conditions.** Version-conditional rules — "this applies only to PDF
  2.0" — are named as future work, so the four shapes as implemented are unconditional.
- **Detection of malicious behaviour is aspirational.** Checks for OpenAction items
  sending data to external sites or executing JavaScript are listed as future work; the
  validator as built checks conformance, not malice.
- **The paper does not claim these defects are invisible to readers.** §V says the
  opposite for the `/Kids` case: some readers display blank pages and Adobe Reader shows
  an error.

## Existing coverage

Cited in three files. What rests on it, and whether it holds:

**`references/trust-chains.md`**

- Lines 155–165, the four rule shapes for an object graph. **Supported** — §V's four rule
  types, in the same order and with the same content. The file's generalization of them to
  ELF, DWARF, protobuf's `Any` and JSON Schema is stated in the tree's own voice; Li
  claims only that the approach extends to other document formats (§VIII), so the wider
  claim is the tree's and is not attributed to the paper. That is the correct handling.
- Lines 150–151, "They cannot be checked while parsing, because at the moment a reference
  is parsed its referent generally has not been." **Supported**, and near-verbatim from
  §I. The Sources entry at 198–200 credits Li only with the four rule shapes; this
  justification is Li's too and is the sentence that makes the four shapes an argument
  rather than a list.
- Lines 169–171, "mechanically generated checks over a corpus reliably turn up violations
  nobody seeded, because artifacts with defects of this kind still open and still render."
  Attributed to Wyatt, correctly. Li supports the first half — the validator found an
  unseeded missing `/Count` and an unseeded type confusion — but **contradicts the second
  half for its own example**: §V says a bad `/Kids` target makes some readers show blank
  pages and Adobe Reader show an error. The attribution keeps this out of trouble; do not
  extend the "still render" clause to Li when phase 3 places this material.

**`references/pdf-format.md`**

- Lines 102–104: "Generated checks over a SafeDocs corpus turned up an object declaring
  itself a structure-tree root while carrying every field of a page — a defect no renderer
  complains about." Two problems.
  - "a defect no renderer complains about" is **not found in this source**, and the paper
    says something close to the opposite about the neighbouring rule: a `/Kids` field not
    pointing to a page tree or page produces blank pages in some readers and an error
    message in Adobe Reader. The paper makes no claim at all about how a renderer treats
    the mis-typed object 3. Proposed wording: "— a defect the syntax parse cannot see."
  - "over a SafeDocs corpus" **overstates the scope**. §VI is a set of SafeDocs-supplied
    files with known semantic errors, of which four had cycles and one had reference
    errors. Proposed wording: "Generated checks over a small set of SafeDocs files with
    known semantic errors turned up …", which also preserves the point that the
    interesting finds were the *unseeded* ones.
- Line 93, "Nine basic object types". **Not from this source** — §II says "the eight
  built-in types" (counting integer and real as one line item). The count is presumably
  from ISO 32000 or Tullsen; recorded here only so that a later pass does not attribute it
  to Li.
- Lines 92–95, the acyclic edge sets. Li supplies `/Kids` and outline `/Next`; `/Prev` and
  object-stream `/Extends` come from elsewhere in the tree. **Supported** as far as it
  goes.
- Sources at 192–194 credits Li with "the semantic rule shapes and the ACL2/Tower
  pipeline", which is accurate.

**`references/parser-combinators.md`**

- Lines 202–208, "'Verified' is a scoped claim; find the scope", with the two-artifact
  pattern illustrated by "an ACL2 parser and semantic validator beside the operational C,
  both generated from the same metalanguage expressions so that a reviewer checks
  single-expression translations rather than whole functions." **Overstated.** Only the
  semantic validator is generated from Tower. §VIII states the ACL2 parser "was manually
  written with the grammar as a reference. The PDF parser is therefore still hard-coded",
  and the operational C parser is a pre-existing Hammer-based one, not generated from
  anything the paper introduces. The "single-expression translations" clause is
  **supported** exactly (§I and §VI). Proposed wording: "an ACL2 semantic validator and
  its C equivalent generated from the same metalanguage expressions, beside a hand-written
  ACL2 parser and an operational Hammer-based C one."
- Line 210, "Which artifact is deployed? The proved one usually is not." **Supported** —
  "we mainly use the operational C parser for actual document analysis."
- Lines 211–213, what the equivalence rests on. **Supported**, and this paper is an
  unusually clean instance: the ACL2-to-C equivalence is proposed to be established by
  differential testing that had not been performed, and the ACL2-to-Hammer equivalence is
  future work.
- Lines 214–219, what the specification excluded: "the ACL2 parser skips the header check
  and never parses objects the cross-reference table does not mention." **Supported**
  exactly, both clauses from §IV.
- Lines 220–223, syntax proofs say nothing about the object graph. **Supported** — it is
  the paper's own opening argument.
- Sources at 309–311. Accurate.

No claim resting on this paper was found **misattributed**. Two are **overstated**
(`pdf-format.md:102–104` on both the renderer clause and the corpus scope;
`parser-combinators.md:204–206` on what is generated), one clause is **not found in this
source** (the renderer clause), and one uncredited borrowing is worth noting
(`trust-chains.md:150–151`).
