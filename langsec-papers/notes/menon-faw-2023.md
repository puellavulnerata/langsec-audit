# menon-faw-2023

## What it is

Pottayil Harisanker Menon and Walt Woods (Galois, Inc.), "Corpus-wide Analysis of Parser
Behaviors via a Format Analysis Workbench", LangSec / IEEE SPW 2023, DARPA SafeDocs under
HR0011-19-C-0076; the title page marks the two as equal contributors. A tool paper. The
Format Analysis Workbench (FAW, `github.com/GaloisInc/FAW`) builds the cross product of a
corpus of inputs with a population of parsers and then lets an analyst query it. Every
parser/input interaction is reduced to *binary features* — exited non-zero, printed this
message, called this function, is version 1.7 — so analysis becomes a search for
statistical relationships among features (Section IV-A, a framing the authors attribute to
Ambrose et al.'s topological view of program/input interactions). Around that sit a
decision DSL that turns features into per-file verdicts, a gold-standard diff, statistical
root-cause tools, a rendering-differential detector, and plugin slots for PolyFile,
PolyTracker and a grammar-inference algorithm. Section I-A states the goal as post-hoc
rather than pre-hoc analysis: not finding dangerous inputs by fuzzing, but taking a vague
idea of a differential to concrete evidence in hours instead of weeks. The results
(Section III) are demonstrations of the tool, all on PDF.

## Claims and figures

- **Scale** (Section III). 20 parsers against 1,040,628 PDF files in about 13 days on 96
  cores across 4 machines, offline, with the machines sharing one database. One of those
  parsers is a rendering-differential test between MuPDF and `pdftoppm` that costs about
  10 seconds per file on its own.
- **Feature counts scale sub-linearly with corpus size** (Section III). On a 10,000-file
  subset the included parsers produced 320,717 novel binary features. Real-valued
  key/value pairs are thresholded into binary features for the analysis tools.
- **Matching a gold standard of validity took about two hours of analyst time** (Section
  III). SafeDocs set a target of 0.01% false positives with false negatives as low as
  possible against another team's generated gold standard for "is this valid PDF"; the FAW
  reached 0% false positives and 0.5% false negatives. The paper prints the alarm logic
  that got there, and it is a regular expression over the text `pdffonts` prints, matching
  files with a non-embedded font whose name is not one of a hand-listed set of families
  commonly shipped with operating systems (Arial, Courier, Helvetica, Times).
- **The root-cause metric: absolute risk reduction over pairs of features** (Section
  IV-D). `ARR(A, B) = P(A|B) − P(A|¬B)`, borrowed from epidemiology. It is 0 when the two
  features are independent, 1 when identical, −1 when inverted. Features with `min(P(A),
  1−P(A)) < ε` are dropped as noise. The metric is asymmetric, so the tool reports `ARR(A,
  B)` when `|ARR(A, B)| > |ARR(B, A)|` and `ARR(B, A)` otherwise, which makes IMPLIES
  relationships come out large regardless of the direction of implication. The authors
  call the metric "shockingly powerful" for diagnostics: if exit code Z occurs only on
  files that also produce message Y, either feature surfaces the other.
- **The worked instance of that** (Sections III and IV-D). QPDF has a generic "file is
  damaged" error whose cause is invisible without reading QPDF's source. The clustering
  plugin shows it is implied by MuPDF's "cannot find startxref" and "object missing
  'endobj' token", which grounds what QPDF means by damaged without touching its code.
- **Rendering differentials, with a purpose-built distance function** (Sections III and
  IV-E). An image comparison flagged **422 files out of 10,000** with significant visual
  differences when rendered by MuPDF versus `pdftoppm`. Algorithm 1 is the distance: trim
  one pixel off all edges because PDF renderers treat the border differently; align the
  second image to the first with an ECC-maximizing geometric transform; apply a one-pixel
  high-pass filter to remove constant background-colour differences; apply a width-2
  Gaussian blur so multi-pixel differences dominate; take the maximum absolute value
  within 9×9 convolutions and rescale each image by it with ε = 10 to correct for render
  darkness; then take the maximum root-mean-squared error over 50×50 windows. The authors
  state plainly why: existing algorithms reported single-pixel offsets and slightly
  different colour choices as large differences.
- **The root cause of those differentials was a metadata label, not a syntax error**
  (Section III). Tracing them with the statistical tools pointed primarily at incorrectly
  labelled embedded fonts — multiple fonts marked with the font type "Type", and every
  file exhibiting that produced a differential.
- **Polyglot base rate** (Section III). PolyFile, which carries parsers for more than 260
  MIME types, found **24 polyglot files in a 10,000-file corpus**.
- **A blind spot with a named producer and a named exfiltration channel** (Section III).
  Combining PolyTracker's blind-spot detection with the root-cause tools identified the
  `/Identity-H` encoding, often created by the Joomla! CMS, as a construct that "permits
  users to exfiltrate whatever information they'd like without affecting the rendered
  output."
- **Grammar inference as a pipeline plugin** (Sections III and IV-G). RL-GRIT was
  integrated to annotate inputs with byte patterns likely to trigger a parser behaviour;
  the demonstrated link is between JavaScript errors in PDFs and the presence of the
  `/Url` key. The authors twice say the underlying technology "needs to be further
  developed" and "needs additional work to be of significant utility."
- **New formats are cheap** (Section III). A NITF distribution with two parsers was stood
  up in 10 minutes of developer time. Distributions shipped: iccMAX, NITF, PDF. Private
  ones built for MavLink, netcap, RTPS streaming data, DDS and JPEG. A parser needs only
  to be an executable; its stdout, stderr and exit code become features via regex capture.
- **The decision DSL** (Section IV-B). Filters are named groups of regular expressions
  matched against features; outputs are boolean expressions over filters. Reference
  decisions can be uploaded as JSON and are automatically diffed against the current DSL's
  verdicts, with discrepancies surfaced for investigation.
- **Input transformers and universal parser parsers** (Section IV-C6). Inputs can be
  transformed before reaching the parsers — the authors name the fuzzer `zzuf` as
  something this is designed to work with — and a "universal parser parser" runs over
  *every* parser's output to emit further features, so a format-wide consideration is
  implemented once rather than per parser.
- **Corpus as CI** (Section IV-H). A developer mode recomputes only the database delta
  when a parser's version field is bumped, and a web/CLI interface adds, updates and
  re-executes parsers against the corpus and reports aggregated results, so a parser
  change can be regression-tested against a million files without a human in the UI.
- **Positioning** (Section V). FAW is the generalization of the "PDF Observatory" from the
  Icarus work; the closest external artifact is Allison et al.'s File Observatory, which
  the authors characterize as limited to the queries ElasticSearch supports and therefore
  unable to produce the Section IV-D results.

## Generalizes

**Pairwise absolute risk reduction turns a panel of parsers into a root-cause tool, and
the corpus does not currently have it.** The tree already recommends running several
parsers and treating their errors and disagreements as features. What it does not say is
what to do with the resulting feature soup. `ARR(A, B) = P(A|B) − P(A|¬B)`, computed
pairwise with the noise filter and the take-the-larger-magnitude-direction trick, extracts
IMPLIES relationships between features cheaply and is agnostic to format, tool and
language. Its most useful application is the one the paper demonstrates: an uninformative
diagnostic from the component under audit ("file is damaged", "parse error", "invalid")
gets a meaning by finding which other tools' specific messages imply it. That is a
technique an auditor can apply to a project's own logs the moment a second implementation
exists.

**Differential testing needs an equivalence relation on outputs, and choosing it is part
of designing the test.** `differentials.md` says to compare parsed results rather than
crash behaviour. That is the easy case, where outputs are values. Where a parser's output
is a rendering, an image, a layout, a serialization with permitted variation, or anything
else compared for *semantic* rather than byte equality, the naive comparison drowns in
representational noise and the test reports everything. The generalizable content of
Algorithm 1 is its structure, not its pixels: normalize away the differences the
specification permits (border handling, alignment, background level, brightness), amplify
the differences it does not, and reduce with a *localized maximum* rather than a global
average so that one small wrong region is not averaged into agreement by a large correct
one. Any project doing differential testing over non-canonical outputs has to build this
and should be asked how theirs handles each of the four.

**A parser/input cross product is a database, and its useful unit is the binary feature.**
Reducing every observation to a yes/no proposition about one (parser, input) pair is what
makes error messages, exit codes, function calls, version tags and derived measurements
comparable in one query. The practical consequence is that any executable is a usable
parser — no source, no instrumentation, no library binding — and that the panel of
`filters-and-detectors.md` costs about as much as writing regexes over its output. The
sub-linear growth of novel features with corpus size is the reason the approach does not
collapse at scale.

**Turn the corpus into CI, not into a one-off study.** Version each parser, recompute only
the affected part of the cross product on a change, and diff verdicts against a stored
reference set. A corpus used once is a paper; a corpus wired to a build is a regression
test for the accepted language, and it catches the case that ordinary tests never do —
that a patch quietly changed which inputs the parser accepts.

**A detector run before a parser has a base rate, and here it is one measured number.** 24
polyglots per 10,000 real-world files is 0.24%, and it is the kind of figure a report
needs before recommending that anyone alert on format ambiguity.

**Two mainstream renderers of a widely deployed format disagree *visibly* on about 4% of
real files.** 422 in 10,000 is the strongest single number in the paper for arguing that
agreement between independent implementations must be tested and cannot be assumed, and
that the disagreements are not exotic corner cases but ordinary web documents.

**Root causes of differentials are often in metadata labels rather than in syntax.** The
font-type mislabelling case is the general shape: both parsers parsed the bytes correctly
and disagreed about what a declared type meant. A differential hunt that only looks for
malformed input will not find these.

## Specific

Everything PDF: `/Identity-H` and Joomla!, the font type "Type" mislabelling, QPDF's "file
is damaged" and the two MuPDF messages that imply it, the unembedded-font regular
expression, and `/Url` as a predictor of JavaScript errors. The image-differencing
algorithm's constants — one-pixel trim, width-2 blur, 9×9 windows, ε = 10, 50×50 RMSE
windows — are tuned to PDF page rasters and would have to be re-derived for any other
rendered format. The 13-day/96-core/20-parser figure and the 320,717 features are
properties of one corpus and one parser set. FAW's plugin taxonomy, `config.json5`, the
Docker build model and the pyinfra teaming mode are implementation, not method. RL-GRIT's
integration is a demonstration; [[woods-rl-grit-2021]] is the paper on the method itself
and the corpus's verdict on it stands.

## Audit actions

- **Where a panel of implementations already exists, compute pairwise ARR over their
  observed features** — exit codes, error messages, parsed field values, timing buckets —
  and read off the implications. Use it specifically to give meaning to the project's own
  generic diagnostics: find the other tools' specific errors that imply "parse failed",
  and report what the code is actually rejecting rather than what its message says.
- **When a project reports differential testing over non-canonical outputs, ask for the
  distance function and for its false-positive behaviour.** Byte or pixel equality over
  renderings, layouts, or re-serializations will either report every file or be quietly
  loosened until it reports none. Ask which permitted variations are normalized away, and
  whether the reduction is a local maximum or a global average.
- **Ask whether the corpus is wired to the build.** A corpus that is re-run on every
  parser change, with verdicts diffed against a stored reference, tests the accepted
  language; one that was run once for a report does not. Recommend the first, and note
  that recomputing only the delta is what makes it affordable.
- **Ask which coverage the corpus has of the format's writers, and expect the differential
  root cause to be a declared type rather than a syntax error.** Grep for the sites where
  one component acts on a `/Type`, `Content-Type`, subtype or encoding label supplied by
  the input, and check that every consumer agrees on what each label means.
- **Treat "we matched the gold standard" as a claim about agreement with another
  implementation's judgement, not about correctness** — and see the calibration point
  below about how that agreement was reached.
- Where the project cannot instrument its parsers, note that this whole approach needs
  only an executable and its stdout, stderr and exit code, so the cost of standing up a
  panel is writing regular expressions rather than integrating a library.

## Rules

**Rule 3, throughout.** The paper is machinery for the corpus's own position that
agreement between components is undecidable in general and can only be tested for. It
supplies the harness, a measured disagreement rate between two mainstream implementations,
and a method for tracing a disagreement back to its cause.

**Rule 2 at one remove**, through the PolyTracker integration: bytes that provably cannot
affect output were never recognized, whatever the parser returned.
[[brodin-blind-spots-2023]] is where that argument lives; FAW's contribution is running it
over a corpus and attaching root causes to the results.

Nothing here bears on Rule 1. FAW measures what implementations do; it has no opinion on
what the language should be.

## Limits

- **A tool paper with no security findings.** No vulnerability, no CVE, no exploit, and no
  claim that any of the 422 rendering differentials or the 24 polyglots is exploitable.
  Section III's results are demonstrations that the workbench produces answers.
- **The headline numbers are on a 10,000-file subset**, not on the 1,040,628-file corpus:
  the 422 differentials, the 24 polyglots and the 320,717 features are all from the
  subset, run once, with no repetition, no confidence intervals and no manual validation
  of the flagged files. The rendering-differential algorithm has no measured
  false-positive or false-negative rate anywhere in the paper.
- **"Parity with a gold standard" is agreement with another SafeDocs team's generated
  labels**, not with the specification and not with ground truth. The 0% / 0.5% figures
  describe how well one alarm logic reproduces another team's alarm logic on one corpus.
- **The calibration point worth carrying forward: the gold-standard result was achieved by
  exactly the practice `filters-and-detectors.md` warns against.** The winning rule is a
  regular expression over parser output strings, keyed to the exact wording of `pdffonts`
  output and to a hand-listed set of font family names. It is not a taxonomy, it will not
  survive a tool upgrade, and its two-hour construction time is the argument for it. Cite
  the two-hour figure as evidence that panel-based validity detection is cheap to reach;
  do not cite the regex as a method.
- **The two-hour analyst-time claim is anecdotal** — one developer already familiar with
  regular expressions, on one format, once.
- **ARR is a pairwise association measure and the authors say so.** Section VI names the
  limitations themselves: an error implied by a *combination* of features is not found, OR
  relationships and partitions are future work, and finding feature groups that imply
  distinct error sets is not implemented. It is also association, not causation, over a
  corpus with no independence structure; the paper's language of "root cause" is stronger
  than the statistic.
- **The grammar-inference integration is explicitly immature**, by the authors' own
  statements, and produced one demonstrative link.
- **The comparison to Allison et al.'s File Observatory is the authors' characterization
  of a competing system**, not a benchmark; nothing is measured against it.
- **Everything demonstrated is PDF**, with iccMAX, NITF, JPEG and several protocol formats
  named as distributions that exist rather than as formats analysed. The 10-minute NITF
  figure is setup time, not analysis.

## Existing coverage

- `filters-and-detectors.md` "Disagreement is the stronger signal" already recommends a
  panel of independent parsers, already notes that the panel's disagreements are the
  langsec-native detector and that the same harness serves differential testing, and
  already names the regression-test and writer-fingerprinting by-products. FAW is the
  tooling for that section. What is absent from the file is any method for *analysing* the
  panel's output: ARR, IMPLIES relationships and root-causing a generic diagnostic appear
  nowhere in the tree, and neither does any measured disagreement rate between two
  implementations of a real format.
- `filters-and-detectors.md` "Classify errors; do not grep for messages" is in direct
  tension with how FAW's headline result was obtained; the note above is the calibration
  that keeps both honest.
- `filters-and-detectors.md` "Structural features beyond errors" already lists coverage
  and cavities, counts and depths, ratios, and legal-but-unused constructs, and already
  says taint-tracking instrumentation maps input bytes to the code that consumed them. The
  polyglot base rate is a number that section wants and does not have.
- `differentials.md` "Testing for disagreement" has round-trip idempotence, byte-level
  canonicality, differential fuzzing over a corpus, and accept-set diffing. All four
  assume outputs that can be compared for equality. Nothing in the file addresses
  comparing outputs that are only semantically comparable, which is the gap Algorithm 1
  fills.
- `differentials.md` "Disagreement is also identity" covers implementation fingerprinting;
  FAW produces that as a by-product but adds nothing to the argument.
- `grammar-inference.md` covers what corpus-derived artifacts can and cannot support, and
  [[woods-rl-grit-2021]] already concluded that the RL-GRIT method itself changes no audit
  action. The FAW integration does not change that.
- `trust-chains.md` "Coverage: the bytes nobody parses" and [[brodin-blind-spots-2023]]
  carry the blind-spot material, including the read-versus-inert distinction and the
  boundary statistics. The `/Identity-H` case is a PDF instance of it with a named
  producer.
- `pdf-format.md` already carries the declared-`/Type`-versus-contents disagreement, the
  Arlington model, and the PolyDoc corpus study; the font-label differential is another
  instance of the first and belongs there if anywhere.
- [[allison-file-observatory-2021]], [[allison-file-observatory-2022]],
  [[robinson-error-messages-2021]], [[robinson-dowker-complex-2022]],
  [[huntsman-geometry-2020]] and [[cowger-icarus-2020]] are the sibling SafeDocs corpus
  and panel-statistics work; a phase-3 placement should decide once for the whole family
  which statistic the tree recommends, since Robinson's Dowker method and Menon and
  Woods's ARR are competing answers to the same question over the same kind of data.
- Neither `FAW`, `Format Analysis Workbench`, `PolyFile`, `PolyTracker`, `absolute risk
  reduction` nor `IMPLIES` appears anywhere in `references/`.

**Verdict: clears the bar, on two items.** The ARR/IMPLIES technique for root-causing a
generic diagnostic against a panel, and the requirement that differential testing over
non-canonical outputs define and defend a distance function. Two numbers are worth
carrying: 422 visible rendering differentials per 10,000 real files between MuPDF and
`pdftoppm`, and 24 polyglots per 10,000. The FAW architecture, the plugin model and the
gold-standard regex are provenance, not method.
