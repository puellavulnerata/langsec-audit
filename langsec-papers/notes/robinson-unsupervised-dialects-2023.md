# robinson-unsupervised-dialects-2023

## What it is

Michael Robinson and Tate Altman (American University) with Denley Lam and Letitia Li (BAE
Systems FAST Labs) continue the line of work in [[robinson-dowker-complex-2022]]:
partition a corpus of files into *dialects* using nothing but the messages a panel of
parsers emits when it consumes them. The 2022 paper assumed messages were conditionally
independent given the dialect and classified files into two known populations. This one is
unsupervised and drops that assumption where it hurt most. A dialect is redefined
(Definition 1) as a subset of files A together with a set of **required messages** R_A,
such that once a file is conditioned on both A and R_A, the remaining messages are
independent. Correlated messages — two parsers emitting the same kind of syntax error, one
parser run under two option sets — are absorbed into the required set rather than
corrupting the model. The practical consequence is an algorithm: file counts per message
pattern form a function on a partially ordered set, a *monotonic decomposition* of that
function into terms 1_{U_y}·g (g decreasing, U_y the up-set of a root pattern y) is
exactly a decomposition into dialects, and a greedy construction finds the unique coarsest
such decomposition. The roots of the decomposition are the required-message sets; the
coarseness is the point, because the objective is not the best-fitting model but the one
an analyst can hold in their head. Demonstrated on three unrelated formats — CSV, PDF and
NITF.

## Claims and figures

- **The definition and what it buys (Sections I-C, II).** In the earlier work all messages
  within a dialect were assumed independent, which is false when two parsers emit the same
  kind of error, or when the same regex is matched against the same parser run with
  different options. Conditioning on the required messages restores independence for the
  rest. Lemma 1 then rewrites P(K|A) as 1_{U_{R_A}}(K)·g(K) with g monotonic decreasing,
  provided every message has probability below 1/2 within the dialect; Proposition 1 says
  the support of a dialect has a unique minimal message pattern, namely the required
  messages.
- **Preprocessing (Section III).** Any message occurring on more than half the files is
  inverted, and its *absence* recorded instead. This is what keeps the p < 1/2 hypothesis
  true. In the NITF data several regexes matched more than 50% of the time and were
  inverted; 103 of 136 messages were extant at all.
- **Monotonicity violations are where dialects begin.** Under the model, adding messages
  to a pattern can only reduce its file count, so a pattern that is a strict superset of
  another and yet *more common* cannot be one dialect. The deck states the rule with CSV
  numbers on both sides: `{, ASCII}` 1417 against `{, " ASCII}` 682 is consistent, while
  `{, UTF-8}` 119 against `{, " UTF-8}` 196 is not, and the second is a dialect boundary.
- **The algorithm (Section IV, Algorithm 1, Proposition 3).** Lemma 3 gives a unique
  maximal monotonic decreasing function below f; Algorithm 1 constructs it by a recursive
  sweep upward from the minimal elements of the poset, setting g(m) = min({f(m)} ∪ {g(x) :
  x < m}). Proposition 3 is proved by induction on the number of places where f fails to
  be monotonic, peeling off one dialect per violation. Working over an arbitrary finite
  poset rather than the full power set 2^M means only the message patterns actually
  observed need be represented.
- **Optimality (Theorems 1 and 2, Section IV, proofs in Section VI).** The construction
  yields a minimally refined monotonic decomposition — simultaneously the largest dialects
  and the fewest of them — and the true dialects are bounded below by, and strictly finer
  than, the candidate dialects. Expectation maximization and latent class analysis can fit
  such data but give no guarantee tying the components they find to the latent ones; that
  guarantee is what the poset structure buys.
- **CSV (Section III-A).** A simple random sample of 3,005 files from van den Burg,
  Nazábal and Sutton's CSV corpus, with 33 messages extracted by their CleverCSV tool: 14
  delimiters, 3 quote characters, 3 escape characters, 13 text encodings. Four of the 33
  never occurred. About 89% of files are comma-delimited; ASCII files delimited by ASCII
  commas are about 70% of the sample, and about half of those carry ASCII `"` as a quote
  character. Table I lists the 20 message patterns with at least 5 files; Table II gives
  the resulting 14 dialects, so the analyst reads 14 rows instead of 20. The `, " ASCII`
  pattern is subsumed into the `, ASCII` dialect. The prior study on the same dataset
  found 39 CSV dialects; this method returns a coarser 14 as the common ones.
- **PDF (Section III-B).** 10,000 files curated by the DARPA SafeDocs test and evaluation
  team for evaluation exercise 4, run through 11 parsers with various options for 3,004
  Boolean messages (Table III: poppler 995, mutool 796, xpdf 598, caradoc 253, qpdf 136,
  hammer 65, pdfminer 62, origami 39, pdftk 29, pdfium 21, pdftools 10). One message per
  parser is an exit code; the rest are stderr and stdout regexes. **1,658 distinct message
  patterns** were observed. At a threshold of 100 files the decomposition gives 4 dialects
  (Table VI): 3,684 files rooted on a compressed-stream error, 270 on a missing or
  misplaced `endstream` delimiter, and 111 and 109 on two distinct syntax errors. At a
  threshold of 25 files it gives **10 dialects against 43 message patterns**, roughly a
  quarter as many. Valid files still produce numerous warnings.
- **NITF (Section III-C).** 2,626 files from the SafeDocs hackathon exercise 5, run
  through 6 parsers for 136 messages (afrl 42, gdal 36, codice 28, hammer_nitf 15, nitro
  9, kaitai 6). At a threshold of 25 files, 20 message patterns compress to **12
  dialects** (Table X), each with a human-readable interpretation: valid files (352 at
  root), corrupted data payload (93), read access error (70, 60, 49, 27), corrupted header
  length (54, 43, 41, 25), corrupted header (26), and valid but unsupported version (26).
  All but the two most common dialects contain a parser error message.
- **The NITF dialects are length-field damage, sorted by which length field (Section
  III-C).** Most of the twelve correspond to a corrupted length field in the NITF header.
  Because NITF permits random access to the data payload, a corrupted length explains the
  two messages that indicate reading beyond the end of the file. What separates one
  dialect from another is *which* length fields were corrupted, and the separation is
  visible only because different parsers read different fields at different points in
  their parse. The dialect rooted on one particular message turned out on inspection to be
  files of a version the `afrl` parser does not support.
- **Headline claim (Section V).** "In practice, an analyst needs to consider about half
  the number of dialects as distinct message patterns."
- The deck adds that the same method has been applied to MPEG, JPEG and English text files
  besides the three formats in the paper, and that the group is extending it to
  ontology-tagged error matrices and to byte histograms drawn from file contents and
  traces. It also states plainly the caveat the paper leaves implicit: a message pattern
  does not certify dialect membership, since non-tabular ASCII text containing commas
  produces the `, ASCII` pattern without being a CSV file at all.

## Generalizes

- **A count table over a panel's message patterns is enough to recover the dialect
  structure, and the arithmetic is trivial.** Nothing here needs file contents, a grammar,
  or labels. The input is a matrix of files against Boolean features and the output is a
  small set of feature patterns with counts, each of which an analyst can name. Any
  project that already runs several tools over an artifact stream has the input.
- **A superset pattern more common than its subset is a dialect boundary.** This sharpens
  the 2022 "inconsistent edge" from a diagnostic that something is wrong into the
  constructive step that finds the dialects. It is one sort and one pass over a count
  table, needs no ground truth, and applies to any Boolean feature set at all.
- **Invert any feature that fires on more than half the population.** The model needs
  per-feature probability below 1/2, and the fix is to record absence rather than
  presence. This is a general hygiene rule for feature sets built from tool output, where
  "no error" is usually the common case and therefore the uninformative one.
- **Absorb correlated features into the required set instead of pretending they are
  independent.** Two tools reporting the same underlying condition, or one tool run twice
  under different options, are one feature wearing two hats. Conditioning on them rather
  than assuming them away is the general repair for an independence model over a redundant
  feature set.
- **A format's real traffic partitions along the axes its parsers can see, and those axes
  are usually not the ones the specification emphasises.** For CSV the axes are encoding,
  delimiter, quote character and escape character — four dimensions the name "comma
  separated values" does not admit exist. For NITF they are which header length field is
  damaged. Enumerating the axes is a precondition for saying which language the project's
  parser actually accepts.
- **Test coverage is per dialect, not per corpus.** The paper's own motivation: to have
  adequate coverage every dialect must be present in the test sample, so an analyst must
  first know which files comply with which dialect. This turns a vague "use a diverse
  corpus" into a checkable list.
- **Where a format has random access driven by length fields, corrupted-length behaviour
  is the dominant observable dialect axis, and different implementations expose it at
  different points.** The NITF result is empirical support for treating a length field as
  a cross-element relationship whose violation propagates rather than as a local check.

## Specific

- The CSV message set is CleverCSV's encoding/delimiter/quote/escape detectors, which is a
  format-specific instrument; the CSV "dialects" are combinations of those four choices
  and say nothing about a format whose variation is structural rather than lexical.
- The PDF dialect names — compressed-stream error, `endstream` delimiter placement, two
  syntax errors — are properties of the SafeDocs exercise-4 corpus and of these parser
  versions, and the specific message numbers are meaningless outside this dataset.
- The NITF header, its length fields, and the six named NITF parsers.
- The counts, thresholds and dialect totals for all three formats.

## Audit actions

- Where a project runs a panel of parsers or validators over an artifact stream — a
  scanner bank, an ingest gate, a CI check, a fuzzing triage pipeline — ask for the table
  of distinct message patterns with counts. If nobody has one, that table is a day's work
  and is the input to everything else here. If somebody has one, the decomposition reduces
  it by roughly half to three-quarters, and each surviving root is a behaviour worth
  naming.
- Sort that table and look for a message pattern that strictly contains another and yet
  has a higher file count. Each hit is a dialect root: a subpopulation the panel is
  treating as noise. Report the roots and their interpretations, not the raw pattern list.
- Check that features derived from tool output have been inverted where they fire on the
  majority. A feature set where "parsed without complaint" is a positive on 80% of traffic
  carries its information in the absences.
- Ask whether the project's parser development or test corpus is partitioned by dialect at
  all, and whether every dialect has representatives in it. A corpus that is 70% one
  dialect tests one dialect.
- For a project that owns its grammar, the actionable recommendation from this line of
  work is to say **which dialects the grammar covers** — deliberately, in writing — rather
  than discovering the answer from field failures. Covering a dialect and declining to
  cover it are both defensible; not knowing which you did is not.
- For any format with length fields and random access, ask which length fields the code
  reads, at what point in the parse, and what it does when one is inconsistent with the
  file size. Different answers to that question are what separated the NITF dialects, and
  two implementations differing there is a differential by construction.
- Where a detector is built on parser messages, ask what an attacker who knows the message
  set can do. The authors state the evasion directly: craft files that avoid producing
  certain messages.

## Rules

- **Rule 3**, primarily. A dialect in this sense is a set of files on which the panel's
  members behave in a distinguishable joint way, so the dialect structure of a corpus is a
  map of where implementations agree and where they part company, measured rather than
  argued. The NITF section is the sharpest instance: the dialects exist because parsers
  read the same length fields at different points.
- **Rule 1** at one remove. Knowing the dialects is the precondition for the
  recommendation to accept one of them: a grammar covering a named dialect is a weaker
  accepted language than a grammar covering whatever the corpus contained, and this is how
  the dialects get named.
- Not Rule 2. Nothing here concerns the recognizer boundary or the ordering of recognition
  against processing.

## Limits

- No vulnerability, exploit, or detection result. This is corpus analysis and clustering;
  the word "malicious" does not attach to any dialect found.
- The dialects recovered from the PDF and NITF corpora are mostly *error* clusters —
  compressed-stream failures, syntax errors, corrupted length fields — because the corpora
  were curated to contain malformed files. They are not two coexisting valid readings of
  an ambiguous specification clause, which is the case the work is motivated by.
- There is no ground truth and no evaluation against a known partition. The CSV comparison
  to a prior study's 39 dialects is informal: the authors say they find "a somewhat
  coarser collection of 14 being most common". Dialect interpretations in Tables VI and X
  are the authors' readings of the messages, not validated labels.
- Dialects are assumed disjoint. The authors state that this holds for CSV but **not** for
  PDF or NITF, and argue the model remains useful anyway. Files complying with several
  formats at once are outside the model, except as a posterior mixture over dialects.
- Relaxing conditional independence to monotonicity yields bounds on the mixture rather
  than the best decomposition (Theorem 2), and the greedy construction leaves genuine
  ambiguity: when several messages are statistically dependent they need not all be
  selected as required (Lemma 8).
- "About half as many dialects as message patterns" spans a wide range in the paper's own
  three cases — 14 against 20 for CSV, 12 against 20 for NITF, 10 against 43 for PDF — and
  every one of those is measured at a file-count threshold the analyst chose. The
  reduction is real; the factor is not a constant.
- Everything depends on message coverage. A dialect that provokes no message from any
  parser in the panel is invisible, and the authors concede a knowledgeable adversary
  could craft files to avoid producing particular messages. Their answer is diversity of
  messages, including messages derived from system calls, not a measurement.
- The features are regexes over stderr and stdout, so `filters-and-detectors.md`'s rule —
  classify errors, do not grep for messages, because diagnostics are not a stable
  interface — applies here as it did to the 2022 paper. Nothing addresses version drift.
- Cost: the algorithm is linear in the number of dialects and quadratic in the number of
  message patterns, and the PDF case had 1,658 patterns.
- A message pattern does not establish that a file belongs to the format at all; the
  deck's example is unstructured ASCII text containing commas, which produces the dominant
  CSV pattern.

## Existing coverage

- `filters-and-detectors.md` already has the panel argument in "Disagreement is the
  stronger signal" — that a panel's disagreements are the langsec-native detector and cost
  nothing extra where the panel exists — and the base-rate discipline in "Malformation is
  a signal with a base rate", including the caution to classify errors rather than grep
  for messages. What is not there is the dialect decomposition itself: the
  monotonicity-violation rule for finding subpopulation roots, the majority-feature
  inversion, or the reduction figure.
- `differentials.md` has "Testing for disagreement" and "Disagreement is also identity",
  both pairwise and per-file rather than distributional.
- `grammar-inference.md` covers what a corpus can support, corpora as
  under-approximations, and the sub-language hypothesis; the dialect partition is the
  operational form of that hypothesis and is not described there.
- `context-sensitivity.md` and `trust-chains.md` carry length fields, offsets and random
  access as the structural problem; the NITF result is field evidence that this is the
  axis real corpora vary along, and neither file cites a corpus measurement to that
  effect.
- `pdf-format.md` names caradoc, mutool and poppler and notes that a panel spanning strict
  and reconstructing parsers is informative; the SafeDocs exercise-4 corpus is not named
  anywhere in the tree.
- The predecessor note [[robinson-dowker-complex-2022]] covers the weighted Dowker
  complex, the independence model, the inconsistent-edge diagnostic and the two-dialect
  classifier. Nothing in the tree covers monotonic decompositions or the unsupervised
  partition.
- No reference file mentions CSV or NITF at all.
