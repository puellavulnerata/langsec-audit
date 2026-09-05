# robinson-error-messages-2021

## What it is
Robinson's study of whether a file's compliance with its format can be decided from the
*pattern of error messages* a panel of independent parsers emits about it, without looking
at the file's bytes at all. The method: run every file through 22 parser configurations,
capture stderr, match it against a fixed set of 955 regular expressions, and reduce each
file to a 955-bit vector recording which messages fired. Two labelled samples are then
required — a predominantly compliant one and a predominantly non-compliant one — and a
pseudo-likelihood ratio (the "Bernoulli misclassification test") scores each file by
whether its message vector is more characteristic of the other sample than of its own. The
case study is PDF, using the DARPA SafeDocs Evaluation 2 corpus: 10,000 files,
individually hand-adjudicated for compliance and benignity by experts, with a panel
convened for about two dozen contested files. A second, separate analysis uses principal
components and pairwise message correlations to ask how much the parsers duplicate each
other. No semantics of any error message is used anywhere; only co-occurrence statistics.

## Claims and figures
- **Corpus and ground truth** (Section III, Table I). 10,000 files in two sets.
  `internet_sourced`, a 9,000-file subset of Common Crawl: 7,206 expert-judged valid,
  1,794 rejected. `dangerous`, 1,000 hand-curated non-compliant and malicious files: 488
  valid, 516 rejected. So **20% of a Common Crawl PDF sample was judged non-compliant or
  malicious by experts**, and **49% of a deliberately curated "dangerous" set was judged
  benign and compliant** — including files their authors intended as malicious but which
  the experts deemed ineffective.
- **Detection performance** (Sections V and VII). Area under the ROC curve 0.95 for
  finding non-compliant files inside the mostly-benign set, 0.80 for finding compliant
  files inside the mostly-problematic set. Stated as false reporting rates: roughly 5% in
  the first direction, roughly 20% in the second. Robinson's own reading is that
  "malicious files that are fully compliant with the format are harder to detect than
  those that cause errors or warnings in some parsers".
- **A zero-probability message is a near-perfect rule.** The plateau in the `dangerous`
  ROC curve comes from files where the benign-set pseudo-likelihood evaluated to exactly
  zero — files producing a message that never occurs on any file in the benign sample.
  Robinson notes those "happen to be truly non-compliant files" (Section V).
- **Message vocabulary is wildly unevenly distributed** (Table II). Of 955 distinct
  messages, caradoc's three modes account for 588, poppler's three tools 171, mutool's two
  46 each, pdfminer's two 20 each; the remaining thirteen parsers contribute one or two
  messages apiece. A minority of the panel supplies most of the vocabulary.
- **Parser redundancy is low** (Section VI). The median-correlation matrix over
  message pairs, grouped by parser, is "fairly dark" — most pairs of parsers are largely
  uncorrelated, so "one ought to use all parsers if possible". `pdftools_pdfid` correlated
  with nothing else at all. The sharp division between the informative and the redundant
  falls at `origami_pdfcop` in the sorted ordering.
- **Different options on the same parser buy little; different codebases buy a lot**
  (Section VII). Robinson's summary: "more programmers contributing different code instead
  of one programmer's code run in many different ways", with `xpdf_pdfinfo` and
  `xpdf_pdftops` named as substantially interchangeable.
- **Natural files cluster; adversarial files do not** (Section IV). PCA of the benign set
  shows three dense clusters composed entirely of valid files, with rejected files forming
  a "haze" outside them; Robinson hypothesizes the clusters are popular PDF-producing
  toolchains. The `dangerous` set instead shows two loose clusters mixing valid and
  rejected. His conclusion: for naturally occurring traffic a statistical test suffices,
  and for files that test the limits of their format "a deeper format-aware analysis would
  be necessary".
- **The curation rule for benign-but-non-compliant files** (Section III) is a langsec
  argument stated as a labelling policy: such files were marked rejected because parsers
  repair non-compliance differently, the standard does not dictate how repairs are made,
  and a malicious file can be built to exploit the difference.
- **The deployment property**: because the method needs no rendering and interprets no
  message, the whole panel can run "completely sandboxed aside from stderr", and outputs
  are discarded (Section I).

## Generalizes
The method is format-agnostic by construction — nothing in it reads the file, and PDF
enters only as the format the parsers happen to be for. The transferable content is a
small set of measurements and one calibration.

The measurement worth carrying is **panel redundancy**. A project running several parsers
as a filter has an implicit assumption that they are independent; Robinson gives a cheap
way to test it — correlate the error vectors pairwise and rank — and finds the answer is
non-obvious, with one tool independent of everything and several near-duplicates. The
specific corollary generalizes further than the numbers: **running one tool in several
modes is not diversity, and separately-authored codebases are**. Any panel whose apparent
size comes from option combinations is smaller than it looks.

The **zero-benign-occurrence message** is the sharpest usable rule and it strengthens
`filters-and-detectors.md`'s "constructs that are legal and unused" into something a
project can compute from data it already has: for each error message, its rate on a clean
corpus. Messages with a measured zero benign rate are the low-base-rate rules that file
argues for, identified empirically rather than by reading the specification.

The **base rates** transfer as calibration for any report that proposes rejecting on
parser error. One in five files from an ordinary web crawl was judged non-compliant or
malicious by experts, and half of a curated adversarial collection was judged benign — so
"non-compliant" and "malicious" are weakly related populations even in the corpus built to
separate them, and neither label is available cheaply.

The **asymmetry** is the most important calibration and it is easy to state backwards. The
method is good at finding the bad file in a benign population (AUC 0.95) and much worse at
finding the good file in a bad one (AUC 0.80). A detector deployed against ordinary
traffic is operating in the first regime; a triage tool sorting a quarantine queue is
operating in the second, and Robinson's numbers say it will be about four times worse.

Finally, the PCA clustering is evidence for a claim `filters-and-detectors.md` already
makes without support — that the accept/reject pattern across a panel fingerprints the
writer that produced an artifact. Robinson observes dense producer-shaped clusters among
valid files and offers the toolchain hypothesis explicitly as a hypothesis.

## Specific
The 22 PDF tools, the 955 regular expressions, the sorted parser ordering with its cut at
`origami_pdfcop`, and the identification of `pdftools_pdfid` as the uncorrelated outlier
are facts about this panel of PDF tools at this moment, and would have to be recomputed
for any other format or any other set of versions. The three dense clusters in the benign
PCA are a property of the PDF-producing ecosystem. The specific AUC values depend on the
SafeDocs corpus's composition, and the observation that malicious-by-intent files were
judged harmless by experts is a fact about how that corpus was built.

## Audit actions
- Where a project runs several parsers as a filter or a scanner, measure their redundancy
  rather than assuming it. Correlate error vectors pairwise across a corpus, and report
  the effective panel size. A panel of *n* invocations that is really *k* independent
  codebases should be described that way.
- Check whether the panel's diversity comes from distinct implementations or from option
  flags on the same tool. The second is a differential the project already has, not a new
  one.
- For any rule of the form "reject on parser error", compute the per-message benign rate
  on the project's own traffic and prefer the messages whose rate is zero. Report the
  rule's benign rejection rate as an availability decision, per
  `filters-and-detectors.md`.
- Ask which direction the deployment runs. Detecting bad files in ordinary traffic and
  detecting good files in a quarantine queue are different problems with materially
  different accuracy, and a report should not carry a number measured in one regime into
  the other.
- Where a format permits parsers to repair non-compliant input and does not specify the
  repair, treat repairable-but-non-compliant input as a rejection candidate and say why:
  divergent repairs are a differential the attacker chooses among. This is the curation
  rule, and it is a defensible default for any filter's policy.
- Where a panel of parsers is run on untrusted input, check that only stderr crosses the
  sandbox. A method that discards renderings and never interprets message text can be run
  under maximal isolation, which is the answer to the "the filter is the most exposed
  component" problem in `filters-and-detectors.md`.

## Rules
Rule 3, in the detector setting: the whole method is an instrument for measuring
disagreement among independent implementations of one format, and its accuracy is a
measure of how much they disagree. It supports `filters-and-detectors.md`'s central
requirement — the filter's accepted language must relate correctly to the consumer's —
with a way to survey the population of accepted languages rather than reason about one
pair. Rule 1 only indirectly, through the curation policy's argument that unspecified
repair behavior enlarges every implementation's accepted language differently.

## Limits
This is a detector paper, not a parser paper. Nothing in it says anything about how to
write a recognizer, where a boundary belongs, or what any of the 955 messages means; the
method's defining property is that it does not interpret them.

The test is **supervised and needs three samples**: a diverse parser panel, a labelled
compliant set, and a labelled non-compliant set. The labels in this study came from
individual expert manual adjudication of 10,000 files with a panel convened for contested
cases — an input almost no project can produce. Robinson flags unsupervised bootstrapping
from a single sample as untried future work.

The statistics are deliberately crude and Robinson says so repeatedly ("absolutely
rudimentary"). The pseudo-likelihood assumes the 955 messages are independent, which is
known false; the author's own characterization is that it trades recall for precision and
that pseudo-likelihoods are "useful for classification but not for uncertainty
quantification", so no per-file confidence follows. Repeated instances of the same message
are discarded even though the paper notes repetition is exactly what a repairing parser
produces. The threshold *T* is chosen by inspecting the ROC curve against ground truth, so
the reported accuracies are not out-of-sample.

The 955 regular expressions are keyed to message strings, which `filters-and-detectors.md`
warns is not a stable interface; the paper neither versions the mapping nor reports what
happens across parser upgrades. Parser versions are not given anywhere. Failure to
terminate within several minutes was recorded as one more message, so timeouts and
diagnostics are not distinguished in the model.

The clustering result is a hypothesis. Robinson states that the cause of the three dense
clusters "cannot be determined solely from the relation matrix" and proposes toolchains as
an explanation, with the continuity test that would check it listed as future work.
Likewise, the closing suggestion that an attacker would find fully-compliant malicious
files hard to craft "especially if the attacker does not know the set of parsers being
used in advance" is speculation with no supporting measurement, and it is a
security-by-obscurity argument.

Finally, the ground truth conflates two properties throughout. "Rejected" means
non-compliant *or* malicious, and "valid" means compliant *and* benign; the paper says so
and uses the shorthand anyway. Nothing in the results separates a detector of malformation
from a detector of malice, and Section VII's own framing — that fully compliant malicious
files are the hard case — is the admission that it is measuring the former.

## Existing coverage
`filters-and-detectors.md` is the file this belongs to and already covers most of the
ground: "Malformation is a signal with a base rate" carries the association between
malformation and malice, the benign error rate of roughly one file in ten from the PolyDoc
work, and the rule that rejecting on any parser error is an availability decision;
"Disagreement is the stronger signal" already recommends a panel of independent parsers
and notes the panel's pattern fingerprints the producing writer; "Classify errors; do not
grep for messages" is the constraint this paper's 955 regexes sit awkwardly against;
"Constructs that are legal and unused" is the general form of the zero-benign-occurrence
rule; "The filter is the most exposed component" wants exactly the sandboxing property
Section I claims. What is not in that file: any measurement of *redundancy within a
panel*, the one-tool-many-modes versus many-codebases finding, the detection-direction
asymmetry with its two AUC figures, or the Common Crawl non-compliance base rate.
`pdf-format.md` cites SafeDocs corpus work and the PDF error ontology.
`differentials.md`'s "Disagreement is also identity" covers implementation fingerprinting
from divergent behavior. `grammar-inference.md` covers what a corpus can and cannot
establish. The bibliography records this paper (`index.tsv` line 151) and its three
successors — the weighted Dowker complex work of 2022 and the unsupervised dialect
clustering of 2023 — which take the same message-vector data further; a phase-3 placement
should check those before citing this one as the state of the technique.
