# anantharaman-parsley-reducer-2022

## What it is

Prashant Anantharaman, Steven Cheung, Nicholas Boorman and Michael E. Locasto (Dartmouth,
SRI, Narf), *A Format-Aware Reducer for Scriptable Rewriting of PDF Files*, LangSec / IEEE
SPW 2022, from DARPA SAFEDOCS. The argument is that even given a correct parser, defensive
input handling needs the other half: a principled way to *transform* a parsed structure
and write it back out. Regex search-and-replace cannot do it because the structure is a
graph, and parsing toolkits generally ship no serializer at all. The authors add two
things to the existing Parsley PDF checker: a Reducer API — selector, filtering rule,
transformer, run over the Parsley intermediate representation produced by the syntax pass
— and a serializer (under 200 lines of Rust) that emits a syntactically valid PDF from
that IR. Six case-study rewriting rules fix malformations found by running the Parsley
type checker over a million CommonCrawl and GovDocs files; a seventh deliberately
*injects* a malformation to test other parsers. Everything is evaluated by running a panel
of independent PDF tools — MuPDF, mutool clean, qpdf, PDFMiner, Ghostscript, Caradoc —
over before-and-after pairs, through the Meriadoc recognizer.

## Claims and figures

- **Malformation frequencies over 1M files** (Table 1, §4.1): page tree node errors 20k,
  null references 5k, incorrect `/Lang` key 1k, incorrect `/PageMode` 500. The
  introduction gives "over 3000" for page tree node malformations in the same corpus,
  which contradicts Table 1; cite the table and flag the discrepancy, or cite neither.
- **Syntactic well-formedness base rate** (§5.1): of two random samples of 10,000 files
  each, 6,753 and 7,171 passed Parsley's *syntax* pass. Roughly 28–32% of real-world PDFs
  fail a specification-following syntax checker before any type checking happens.
- **The unparser's own bugs** (§3.4). Two, both encoding-side. The trailer `/Size` was
  computed as the number of cross-reference entries rather than one greater than the
  highest object number, which is what the specification says; qpdf and mutool caught it.
  And special characters were not escaped on output — PDF name objects require `#`-hex
  (`Lime#20Green`), string objects require octal `\ddd` — so emitted names split into
  fragments that matched no PDF type.
- **The feedback loop, quantified** (Table 6, §5.5, dataset 2, 7,171 files). First
  serializer version: qpdf saw 24 files fixed and 15 newly broken; MuPDF saw 33 fixed and
  **101 newly broken**. After the two bugs above were fixed: qpdf 26 fixed / 1 broken,
  MuPDF 35 / 2. A first-cut 200-line unparser damaged about 1.4% of well-formed files.
- **Per-tool outcomes** (Table 4, datasets 1 / 2): files that newly open after
  transformation — MuPDF 48 / 31, mutool clean 726 / 96, qpdf 5 / 16, PDFMiner 217 / 401;
  files newly broken — 0 / 2, 0 / 0, 1 / 2, 11 / 25. The two datasets disagree by nearly
  an order of magnitude on mutool, so these are not stable population estimates.
- **Off-the-shelf cleaners are not safe normalizers** (Table 5, §5.4, dataset 2): Caradoc
  clean 24 fixups / 0 errors; **mutool clean 24 fixups / 32 errors**; Parsley 47 / 4.
  Several mutool clean outputs were empty files. One file that qpdf originally read and
  several viewers displayed came out of mutool clean claiming to need a password, so
  neither mutool nor qpdf could then open it.
- **Text extraction as the safety criterion** (§1.1 Definition 1.2, §5.3, Figures 5–6). A
  transformation is called safe when both files are well-formed and the transformed file's
  extracted text is identical to or a superset of the original's, across multiple tools.
  Ghostscript extracted more text from over 200 dataset-1 files and errored on 9; PDFMiner
  extracted more from over 400 dataset-2 files. More text comes from repaired page trees
  that extractors can now walk further down.
- **Adversarial generation** (§4.8, Table 2). Into 4,200 randomly chosen files, append the
  Catalog object's ID to every page tree node's `/Kids` array — an edge that is
  type-illegal *and* creates a cycle. mutool rejected 3,177 previously accepted files with
  "non-page object in page tree (Catalog)"; qpdf rejected only 221. 18 files sent `mutool
  clean` into an infinite loop where the originals ran in under 10 seconds; one file
  pushed qpdf past a one-minute timeout, the original having run in 50 seconds and the
  modified one not terminating in three minutes. The mutool loop was reported in 2020 and
  fixed in 1.19, but package managers were shipping 1.16 at the time of the study.
- **Developer effort** (Table 3): 15 lines for the `/Lang` deletion rule, 32 for
  `/PageMode`, 55 for Info-dictionary redaction, 65 for null-reference removal, 120 for
  the adversarial rule, 150 for the page-tree repair rule.
- **A rewriting rule can break the file it repairs** (§4.5). The null-reference removal
  rule deletes any key whose indirect referent is missing; if that key was mandatory —
  `/Pages` in the Catalog, say — the result is syntactically valid and type-invalid. The
  authors say so.
- **Why a type checker cannot simply follow the spec here** (§4.5). PDF 2.0 clause 7.3.10
  makes any undefined object Null, and a Null-valued key in a dictionary is to be treated
  as absent. Since any key may hold an indirect reference unless the spec forbids it, a
  faithful type checker must model *every* key as a disjunction with Null plus a flag for
  the exceptions.
- **Duplicated version authority** (§4.6). The PDF version appears in the header and in
  the Catalog, and the higher of the two wins. The rewrite rule changes both, explicitly
  "to ensure there are no parser differentials if specific parsers only read one or the
  other."
- **What normalization destroys** (§3.3, §8). The serializer keeps only in-use objects,
  drops comments, drops unreferenced and superseded objects, escapes every string
  character in octal, and removes linearization and incremental updates. Output diverges
  substantially from input by design.

## Generalizes

**The unparser is a second model of the format and has its own bug classes.** The corpus
already says to look for re-serialization on any path. This paper supplies the shapes and
the cost. Both Parsley serializer bugs were encoding-side and neither is findable by
testing the parser: a *derived field computed by the wrong rule* (a count where the spec
said highest-index-plus-one), and *escaping omitted on output* for a type whose grammar
requires it. Every emitter has both surfaces. The measured version — 101 of 7,171 files
broken on the first attempt — is what makes "write a serializer" an expensive
recommendation rather than a free one.

**Shotgun serialization is a real anti-pattern, symmetric to shotgun parsing.** The
authors name it as a design goal to avoid: code that validates or transforms *while*
serializing parts of the structure. The corpus's Rule 2 covers the read direction; this is
the write direction, and the fix is the same — generate output from a fully validated
value in one place, with no decisions taken partway through the emit.

**Transform-rather-than-inspect has a measurable cost, and this is the measurement.**
`filters-and-detectors.md` already calls regenerating the artifact from a validated parse
the strongest and most expensive recommendation in the file. Here is what it cost on PDF:
a 200-line serializer, 15 to 150 lines per rewriting rule, one to two residual regressions
per 7,000 files after a feedback loop against four independent parsers, and the loss of
linearization, incremental updates, comments and every superseded object. Any
recommendation to normalize should carry a version of that paragraph.

**A normalizer cannot be validated against a specification; it is validated against a
panel of consumers.** There is no oracle for "this rewrite preserved meaning," so the
method is a differential one: run *N* independent consumers over before-and-after pairs
and count newly-accepted against newly-rejected, plus a content-preservation check (here,
extracted text must be a superset). That criterion transfers to any format with multiple
independent readers and some extractable content, and it is the shape any normalization
claim should be required to take.

**"Just run it through the standard cleaner" is not a safe normalization step.** mutool
clean introduced 32 regressions against 24 fixes on 7,171 files, including empty output
and a file that became unreadable to every tool tested. Where a pipeline shells out to a
repair tool on a trust path, ask for its measured regression rate on the actual corpus.

**Corrupt-and-compare is a cheap parser test generator for any graph-structured format.**
Take files a consumer already accepts, inject one structurally illegal edge, and see who
notices. The injection to prefer is one that is both type-illegal and cycle-creating,
because it separates three populations at once: parsers that type-check the graph, parsers
that carry a visited set, and parsers that do neither and hang. mutool caught 76% of the
injections and qpdf 5%, on the same 4,200 files.

**The version in the pipeline is the accepted language, not the version upstream.** The
infinite loop was fixed three years before the study and the fix was not in the packages
people had installed. A finding against a shelled-out parser is a finding against the
pinned or distro version.

**Duplicated authority must be rewritten in every place it appears.** The corpus already
names duplicated authority as a differential red flag; the operational corollary here is
that a rewriting path must update all copies atomically, or it *creates* the differential
it was deployed to remove.

## Specific

PDF's particular malformations — `/Lang` written as a name rather than a string, page tree
nodes missing `/Count` or `/Kids`, `/PageMode` outside its six-value allowlist, indirect
references to objects that are not in the file — and the specific repairs for each. Clause
7.3.10 and its consequence for type-checker construction. The `#`-hex and octal escaping
rules for PDF names and strings. The Info dictionary's nine optional fields and the
metadata they leak (`/Creator (John Doe; TeX)`, the pdfTeX full banner). Caradoc and
pdfcpu refusing files above version 1.7, which is why a downgrade rule exists at all. The
Parsley IR's shape and the selector/filter/transformer split of the Reducer API. None of
this is a claim about formats in general.

## Audit actions

- Wherever the system parses, modifies and re-emits: name the unparser, list every field
  it *derives* rather than copies — counts, sizes, offsets, lengths, checksums — and
  recompute one by hand against the specification's exact words. Parsley got `/Size` wrong
  by one definitional step and no test of the parser would have found it.
- Ask which characters the emitter escapes, for which output type, and against which
  grammar. Output escaping is a recognizer for the output language and it is usually
  missing or hand-rolled.
- Where a normalizer, sanitizer or "clean" pass sits on a trust path, ask for its before-
  and-after numbers against a panel of independent consumers: files newly accepted, files
  newly rejected, content lost. If those numbers do not exist, the relation between the
  normalizer's output language and the consumer's accepted language is unmeasured, and the
  requirement in `filters-and-detectors.md` is unmet.
- Where a format states one fact in two places, check that every rewriting path updates
  both, and construct the input where they disagree.
- Where a repair rule deletes elements for structural reasons, ask what happens when the
  deleted element was mandatory.
- Grep every recursive walk over an object graph for a visited set. Where there is none,
  build the self-referencing edge and time it; where the walk is in a tool the pipeline
  shells out to, check the installed version against that tool's fix history rather than
  its latest release.
- Ask what the normalizer discards. Signatures, incremental updates, linearization and
  annotations do not survive a regenerate-from-IR pass, and a signature-verifying consumer
  downstream of a normalizer is verifying nothing.

## Rules

Rule 3 chiefly: normalization exists to collapse unlabeled dialects so that components
agree, and the normalizer is itself a component that must agree with both sides. Rule 2 in
the write direction: emit only from a fully validated structure, never validating or
transforming partway through the emit. Rule 1 where the normalization genuinely narrows
the accepted language — which is the only durable benefit on offer, since the repair rules
themselves are heuristics.

## Limits

- Everything operates only on files that already pass Parsley's syntax pass — 68% and 72%
  of two random samples. The 28–32% that fail are the population most in need of repair
  and the reducer cannot touch them. This is not a tool for normalizing PDF; it is a tool
  for normalizing syntactically valid PDF.
- "Safe normalization" is defined as well-formedness plus text extraction being a
  superset. That is not semantic preservation. Visual rendering was not compared, and §6.4
  says comparing it is future work. Images, forms, annotations, embedded files and
  signatures are outside the criterion entirely.
- Signatures are destroyed by construction: the serializer drops incremental updates and
  rewrites offsets.
- Four Parsley outputs were still malformed after the feedback loop. The loop reduces
  errors; nothing argues it converges.
- The per-tool numbers are unstable across the two datasets (mutool fixups 726 vs 96), so
  they characterize these samples, not the PDF population.
- The adversarial experiment injected exactly one malformation type. "qpdf does not flag
  most adversarial files" is a statement about Catalog-in-`/Kids` and nothing else.
- Rules are written by hand, 15 to 150 lines each, and no rule set is claimed complete for
  any class of malformation. Automatic rule generation from type-checker output is future
  work.
- The claim that normalization reduces parser differentials is an argument, not a
  measurement: no experiment shows two consumers agreeing more often after the rewrite
  than before.
- Table 1's page-tree figure disagrees with the introduction's by nearly an order of
  magnitude.

## Existing coverage

- `filters-and-detectors.md` already recommends parsing, validating and regenerating the
  artifact as the strongest available filter design, requires that the benign rejection
  rate be measured and published, and requires fail-closed behaviour and isolation. This
  paper is that recommendation carried out, with the costs attached; the file has no
  numbers for either.
- `differentials.md` has "look for re-serialization anywhere in the path — the writer is a
  second model of the format", round-trip idempotence and byte-level canonicality as
  tests, and the repair-vocabulary grep. It does not name the two failure shapes an
  emitter has.
- `pdf-format.md` covers page-tree `/Kids` acyclicity, `/Type` disagreeing with contents,
  reconstruction as a per-implementation dialect, cavities, incremental updates and
  signatures, and the recommendation to bound and carry visited sets on `/Prev`,
  `/Length`, `/Kids`, `/Parent` and `/Extends`. The adversarial-injection result is direct
  evidence for that last recommendation and is not there.
- `trust-chains.md` has the graph-validation stage and recovery as a second dialect.
- `shotgun-parsers.md` says a front-end filter must reject rather than rewrite, citing
  IE8. This paper is the case for rewriting done properly, and the two need reconciling in
  phase 3: the IE8 objection is to rewriting *without* recognition, whereas this rewrites
  a fully parsed IR and regenerates from it. The distinction is real and the corpus does
  not currently draw it.
- `grammar-inference.md` has the Arlington model as the specification-derived yardstick,
  which is the artifact these hand-written repair rules approximate.
- `format-design.md` covers duplicated authority and in-band markers; `json-format.md` and
  `protobuf-format.md` both cover signatures over one serialization among many.
- Nothing in the tree names shotgun serialization, and nothing describes how to validate a
  transformation when no oracle for meaning exists.
