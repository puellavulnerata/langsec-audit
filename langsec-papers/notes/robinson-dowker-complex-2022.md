# robinson-dowker-complex-2022

## What it is

Robinson (American University) with Anderson, Huntsman and Li (BAE Systems FAST Labs) give
a probabilistic model of how a *panel* of parsers behaves on a corpus, and turn it into a
classifier that separates two dialects of a format. The method never looks at file
contents. Each file is run through every parser in a panel; each parser's stderr is
matched against a fixed set of regexes and its exit code recorded, giving each file a
Boolean vector over a fixed message set. Files are then grouped by their exact *message
pattern* — the set of messages that fired — and each distinct pattern is weighted by how
many files exhibit exactly it. That weighted structure is the weighted Dowker complex.
Assuming messages are independent once conditioned on dialect, and that each dialect has
just two message probability levels (a small set of characteristic messages at an elevated
rate, and everything else at a background rate), the model predicts the weight of every
pattern in closed form. Thresholding the posterior probability that a file with pattern K
belongs to a dialect gives the classifier. Two by-products matter as much as the
classifier: patterns where the two dialects occur in roughly equal proportion are the
ambiguous ones a human should look at, and places where the model's monotonicity
prediction fails localise dependent messages, which is where dialects part company.

## Claims and figures

- **Corpus and instrumentation (Section II).** DARPA SafeDocs Evaluation 3, "Universe A":
  100,001 hand-curated good PDFs and 100,001 bad ones, 200,002 total. Good files are
  syntactically and semantically valid or unambiguously correctable, largely drawn from
  Common Crawl; bad files carry syntax errors, semantic violations or other malformations,
  sourced partly from Common Crawl and partly constructed by the test and evaluation team,
  some malicious and some merely non-compliant. **13 distinct base parsers run with
  various options for 29 parser configurations, producing 3,022 Boolean messages** — 29 of
  them exit codes, the rest stderr regexes. The parsers are caradoc, hammer, mutool,
  origami, pdfium, pdfminer, pdftk, pdftools, peepdf, poppler, qpdf, verapdf and xpdf.
- **Message regexes are templated stderr strings (Section II-A).** Variable fields —
  object numbers, offsets — are replaced by patterns, so `Error in Flate/Zlib stream in
  object [number]!` becomes one message rather than thousands. Multi-line messages force
  the regex set to carry single- and multi-line duplicates in different orders, since
  newlines cannot serve as message delimiters.
- **The independence assumption is tested, not assumed (Section II-B).** χ² tests on every
  pair from a random sample of 30 messages, run separately over the good and the bad
  files. Most pairs are independent, typically with p far above 0.05; a small banded
  subset is strongly dependent, and the bands are traceable to a few individual messages.
  The dependent pairs are mostly *the same regex against the same base parser run with
  different options* — messages 19 and 140 are the identical caradoc regex under `extract`
  and under `stats`.
- **Two probability levels per dialect (Section IV, Figure 7).** For the good files about
  six messages are elevated, averaging p_good = 0.380, against a background threshold of
  p_0 = 0.25. For the bad files, 54 messages are elevated at about p_bad = 0.312 at the
  same threshold. The two characteristic sets intersect in four messages. Any message
  occurring in more than half of files is inverted first and its *absence* used — pdfium's
  `Processed \d+ pages\.` is the example, uninformative when present and meaningful when
  missing.
- **Monotonicity, and the diagnostic value of its failure (Lemma 1 and Corollary 1,
  Section III-C).** If every message has probability below 0.5 and messages are
  conditionally independent within a dialect, then K1 ⊂ K2 implies P(K2|A) < P(K1|A), so
  the expected file count strictly decreases as messages are added to a pattern. Adding a
  message can therefore never increase the file count under the model. Where the data show
  the opposite — the paper's *inconsistent edge* — the independence assumption has failed
  for those messages, and the failure is informative.
- **A worked inconsistent edge, and semantic inference from it (Section IV-B, Table
  III).** In the good files, the pattern {243, 334} has weight 7,470 and the pattern {243,
  943, 334} has weight 24,101: adding message 943 more than triples the file count.
  Message 943 is an otherwise unspecified nonzero exit code from `origami pdfcop`,
  emitting no stderr text at all. From the co-occurrence alone the authors infer that it
  is often indicative of problems with compressed streams. This is meaning recovered for
  an opaque exit code without reading the parser or the files.
- **Top patterns and their taxonomy (Tables III and IV).** Good files: 24,101 and 7,470
  compressed-stream error, 5,170 syntax error (lexing), 3,313 syntax error (newline
  placement), 1,767 type error. Bad files: 16,980 on the same lexing syntax-error pattern
  that appears in the good files, then 4,702, 4,000 and 2,825 on patterns of **104, 84 and
  72 messages** respectively, all damaged or missing cross-reference tables, and 1,715 on
  a syntax error. Aside from the shared lexing pattern there is no overlap between the two
  sets' most common patterns.
- **A quantified ambiguous cell.** The one shared top pattern holds 5,170 good files and
  16,980 bad, i.e. **23% good and 77% bad**, and the collected messages cannot tell a
  recoverable lexing error from an unrecoverable one. That pattern is exactly the kind of
  cell the method flags for human attention.
- **Classification result (Section IV-D, Figure 11).** Posterior thresholding, with
  P(K|good) estimated three ways, plotted as precision against recall over all thresholds.
  Empirical estimation from a good-files-only training set performs best; the closed-form
  theoretical estimate from Equation (1) is close behind; **classifying on message count
  alone is substantially worse**, because it misclassifies the bad files that produce few
  messages. Precision exceeds recall at most thresholds: files the method calls good
  really are good, while many good files are missed for having unusual patterns.
- **The prior is a policy knob (Section III-F).** P(A) is the hardest factor to estimate
  and functions as a risk setting: overestimate it when dialect A is the dangerous one,
  and underestimate it when A is benign and false alarms are the cost.
- **Bootstrapping (Abstract, Section IV-D).** The two-dialect classifier can be trained
  from a set consisting primarily of one dialect; the model supplies the other side.
- **Polyglots (Section V).** Patterns whose file ratio is close to 1 are, the authors
  argue, where intentionally ambiguous files are easiest to construct, so knowing which
  patterns those are is a starting point for building probe files.

The companion deck adds three things. A representation theorem: the Dowker complex alone
is lossy — it ignores duplicate columns, and non-isomorphic file/message relations induce
the same complex — while **the complex together with the weight function determines the
matrix up to isomorphism**, which is why the weighting is not a decoration. An
explainability lemma, stated only on a slide, that each message pattern isolates a
semantic formal concept, with an empirical conjecture that these align with semi-manually
built message ontologies. And a note that the bad files producing no messages at all are
mostly files with non-embedded fonts.

## Generalizes

- **Group by the message pattern, not by the message count.** The whole result is that the
  joint pattern of which parsers complained carries information the count throws away, and
  the precision/recall gap is the measurement. Any pipeline already running a parser panel
  and reducing it to "how many errors" is discarding most of its signal for free.
- **Disagreement between parsers is measurable as a statistic over a corpus, not only as
  an anecdote per file.** The panel-disagreement idea is not new; expressing it as a
  distribution over co-occurrence patterns, with a closed-form prediction to compare
  against, is what lets a violation be *detected* rather than noticed.
- **Deviation from a predicted independence structure localises the interesting files.**
  The inconsistent-edge test is cheap, needs no ground truth, and points at exactly the
  message pairs whose co-occurrence is not accidental. Two uses transfer: finding dialect
  boundaries, and assigning meaning to diagnostics that carry no text — an exit code, a
  return value, a metric — from the company they keep.
- **Patterns where the two populations occur in equal proportion are where to spend expert
  time.** This is a general triage rule for any two-population corpus study: the model
  tells you which cells it cannot decide, and those are the cells where a new
  discriminating feature has to be invented, over a drastically smaller set of files.
- **The pipeline is feature-agnostic.** The construction needs only a binary relation
  between artifacts and features. Stderr regexes are one choice; the deck lists syscalls,
  traces, machine-learning outputs and grammar productions as others, and the mathematics
  does not change. The construction is also well-defined whether or not the independence
  model holds; independence buys the closed form and the monotonicity prediction, not the
  clustering.
- **Run the panel confined.** The deck's pipeline diagram puts the parsers in a Docker
  sandbox with limited input/output access, on the grounds that the files are dangerous
  and the parsers are numerous, old and buggy.

## Specific

- The parameter values are this corpus's: six characteristic good-file messages at 0.380,
  54 characteristic bad-file messages at 0.312, background threshold 0.25, and the choice
  of 0.25 justified by the observed agreement between predicted and actual weight
  histograms. None of these are constants of the method.
- The two-probability-level assumption is stated as an assumption that this dataset
  happens to satisfy (Section I-C, Figure 7), not as a general property of parser panels.
- The specific messages, their numbers, the regex table, and the inference that message
  943 concerns compressed streams are facts about these parser versions. The paper's own
  dependency finding — that the strongest correlations come from the same regex applied to
  the same parser under different options — is an artefact of how the 29 configurations
  were built from 13 parsers.
- The dialect split here is "curated good PDFs versus curated bad PDFs", which is
  compliance, not two coexisting readings of an ambiguous clause. The paper motivates the
  work with the ambiguous-clause case and evaluates it on the compliance case.
- The 50/50 prior is a property of the evaluation corpus, chosen by its builders.

## Audit actions

- Where a project already runs several parsers over an artifact — a scanner panel, a
  validation gate, a CI check — ask what it does with the result. If it counts errors or
  thresholds on any-error, the finding is that the co-occurrence pattern is available at
  no extra cost and is measurably better, and the measurement to demand is a
  precision/recall curve for pattern-based against count-based classification on the
  project's own traffic.
- Ask whether the panel's messages have been checked for redundancy. Running one parser
  under several option sets inflates the feature count without adding information, and the
  χ² test over message pairs is the cheap way to find it. Redundant features make an
  independence-based model overconfident.
- Recommend the inconsistent-edge check as a standing diagnostic wherever a corpus of
  artifacts and a panel of tools exist: sort patterns by file count and look for a pattern
  that is a strict superset of another and yet more common. Each hit is either two
  diagnostics measuring one underlying condition, or a subpopulation the model does not
  describe, and both are worth a name.
- Use it to give meaning to opaque diagnostics. A nonzero exit code with no text, a
  generic "parse failed", a metric with no documentation: the set of other messages it
  co-occurs with, against the set it does not, is evidence about what it detects, and it
  costs one pass over data the project may already have.
- When a two-population study reports an overall accuracy, ask which patterns it cannot
  separate and how many artifacts sit in them. Here that is a single pattern holding
  22,150 files split 23/77, and it is the honest place to point a human. An audit
  recommending a detector should ask for the same breakdown rather than the aggregate
  number.
- Before believing a classifier built this way, ask what the prior was set to and why. The
  paper is explicit that P(A) is a risk setting rather than an estimate, so a deployed
  threshold encodes a policy decision that should be written down as one.
- Where the recommendation is to build probe or test files that stress an ambiguous part
  of a format, the ambiguous message patterns are where to start, since those are the
  inputs the existing tool panel already fails to separate.

## Rules

- **Rule 3**, primarily. The method measures where implementations disagree about the same
  bytes, and does so at corpus scale over a panel rather than pairwise. Its premise — that
  a specification clause with several self-consistent readings produces divergent
  behaviour at multiple independent points in a parser's code — is Rule 3 restated as
  something statistically detectable, and its output is a map of where agreement fails.
- **Rule 2** indirectly, through the filter case: this is machinery for a component that
  decides whether something else may consume an artifact, so it inherits the requirement
  that the filter's accepted language cover the consumer's rather than any property of one
  parser alone. Nothing here establishes that relation; it measures the panel's behaviour.
- Not Rule 1. Nothing in the paper concerns the power of the input language or of any
  recognizer.

## Limits

- No detection claim. The good/bad split is compliance with ISO 32000-2 as judged by
  format experts, not malice; the bad set mixes deliberately malicious files with merely
  non-compliant ones and the paper does not separate them. Nothing here supports a
  statement about detecting attacks.
- The corpus is hand-curated with a constructed 50/50 base rate. No natural prevalence,
  and therefore no benign false-positive rate transferable to real traffic.
- The independence assumption is known to be violated and is handled by *inflating* p_0
  above its per-message estimate until predicted and observed histograms agree. The
  authors say plainly that some multi-way dependence structure is lost. The empirical
  estimator, which avoids the assumption, outperforms the theoretical one.
- Testing dependence exhaustively is infeasible: the χ² work is a random sample of 30 of
  3,022 messages, and the paper states that testing even pairwise dependence is
  impractical beyond a few dozen messages. The independence conclusion is a sample result.
- The model handles two dialects at a time, with the disjointness of their characteristic
  message sets as a hypothesis (Lemma 2) that the data do not exactly satisfy — the two
  sets share four messages.
- Everything depends on a pre-existing message set that "covers all the relevant aspects"
  and is "diverse enough to discriminate". The paper says this is an assumption and that
  it does not know how to measure feature diversity; the deck lists it as the open
  limitation and conjectures that a few messages do most of the work. A dialect
  distinguished by nothing any parser complains about is invisible to the method — as are,
  empirically, the bad files that produce no messages at all.
- The features are stderr strings, matched by regex. The corpus's own advice in
  `filters-and-detectors.md` — classify errors, do not grep for messages, because
  diagnostics are not a stable interface — applies to this pipeline, and the paper does
  not address version drift. It is defensible as a one-snapshot analysis of a corpus with
  the tool versions pinned; it is not a rule to deploy.
- The Dowker complex, the simplicial structure and the topology do almost no work in the
  results. The classifier is Bayes' rule over patterns, and the operational content is
  "group files by exact message pattern and count". The topological framing supplies the
  representation theorem in the deck and the vocabulary, not the performance.
- No comparison against any classifier other than message count. No baseline using file
  content, no supervised learner over the same feature matrix.
- The polyglot claim is offered as intuition, with no constructed example.

## Existing coverage

- `filters-and-detectors.md` is where this belongs and already carries a great deal of it.
  Its "Malformation is a signal with a base rate" section has the PolyDoc corpus result
  and the benign-error base rate; "Disagreement is the stronger signal" already argues
  that a panel's disagreements are the langsec-native detector and cost nothing extra
  where the panel exists; "Classify errors; do not grep for messages" and "Track the
  uncategorized rate" are the operational cautions. What is absent is the specific,
  measured claim that the *pattern* beats the *count*, the inconsistent-edge diagnostic,
  and the ambiguous-cell triage rule.
- `differentials.md` has "Testing for disagreement" and "Disagreement is also identity";
  the latter is the same observation as the deck's on fingerprinting which writer produced
  an artifact. Nothing there is statistical or corpus-scale.
- `pdf-format.md` cites a SafeDocs-corpus study and a 200,000-plus-file corpus in its
  discussion of the Arlington model, and has the malformation-versus-malice PolyDoc
  source; the SafeDocs Evaluation 3 Universe A dataset itself is not named anywhere in the
  tree.
- `grammar-inference.md` names PADS, which Robinson positions as the nearest prior work —
  same shape of sparse responses from many simple filters, different goal.
- `trust-chains.md` has the coverage/cavity measurements as structural features and names
  damaged cross-reference tables and recovery as a second dialect; the bad-file clusters
  here are largely xref damage, which corroborates it without adding to it.
- Nothing in the tree currently covers the weighted Dowker complex, the independence model
  over parser messages, or posterior thresholding as a classification method.
