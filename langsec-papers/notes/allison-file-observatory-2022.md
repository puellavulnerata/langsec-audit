# allison-file-observatory-2022

## What it is

The 2022 progress report on JPL's file observatory, by Tim Allison, Wayne Burke, Dustin
Graf, Chris Mattmann, Anastasija Mensikova, Mike Milano, Philip Southam and Ryan
Stonebraker. It updates [[allison-file-observatory-2021]] on three fronts: the ingest
pipeline was decoupled from AWS-specific services so the observatory can run on one
virtual machine; a fresh Common Crawl gather was performed and its truncation cost
measured; and the analytics shifted from "what is in the files" to "which parsers fail on
which producers' files." The user interface was rebuilt as an Electron desktop application
after a heuristic usability evaluation. As before, no vulnerability is reported and no
parser is audited.

## Claims and figures

- **Common Crawl truncation, quantified** (Section IV). In CC-MAIN-2021-31 (July/August
  2021), nearly a quarter of PDFs hit Common Crawl's 1 MB truncation limit and had to be
  refetched from the original URL. The gather produced 6.4 million non-truncated files at
  1.6 TB in two days, and 1.9 million refetched full files at 9.8 TB over two weeks, the
  refetcher throttled per domain. Arithmetic on those figures: the truncated files average
  about 5.2 MB against about 250 KB for the rest, so the documents a non-refetching corpus
  omits are roughly twenty times the size of the ones it keeps and account for
  six-sevenths of the corpus by bytes.
- **Parser outcomes are defined three ways** (Section V): success — completed within a
  reasonable time with no warnings; warn — completed but wrote to stdout or stderr; crash
  — non-zero exit or exceeded a time limit. Timeouts were set heuristically per parser,
  because typical runtimes differ so much between them.
- **Failure clusters by producer** (Section V, Figure 1). Crash rate is computed per
  (parser, creator tool) pair — crashes on documents made by that tool, over documents
  made by that tool. Caradoc crashed on 99% of documents whose creator tool was Acrobat
  Distiller Windows. Across the sample, ClamAV, Caradoc and pdfcpu crashed more often than
  the other parsers.
- **The association is statistically significant** (Section V, Figures 3-6). A chi-square
  test over parser outcomes against creator tool rejects independence; the largest
  chi-square values belong to Acrobat Distiller Windows, Adobe PDF Library, and Mac OS X
  Quartz PDF Context. The authors note many parser/creator cells had no crashes at all, so
  the table is sparse.
- **Sample sizes** (Section V). The underlying dataset is a SafeDocs-internal collection
  called "eval three" of roughly one million documents, mostly from Common Crawl but
  including synthetic fuzzed files. A 30,000-file subset was used for demonstration, the
  general chi-square ran over about 80,000 documents, and the ten-creator-tool analysis
  over 36,549.
- Machine learning was the initial approach and was dropped: conventional statistics were
  "both sufficient and more performant" for this question (Section V).
- The ingest refactor (Section III) replaced AWS Batch and Athena with parsers wrapped as
  Apache Tika `tika-server` parsers in Docker containers, so processing runs on a local
  filesystem, an S3 bucket or Google Cloud Storage, and metadata lands in local or hosted
  Postgres. The stated motive is technology transfer: coupling to proprietary cloud
  services blocked adoption by partners without the same services.
- The interface work (Section VI) followed a Nielsen-style heuristic evaluation plus
  interviews with Peter Wyatt and the PDF Association. The finding worth carrying: Kibana
  was embedded rather than reimplemented, because the bespoke UI's value was only in the
  chained-query visualizations Elasticsearch's own query language could not express. Trail
  of Bits' Polyfile hex editor is invoked through Docker.
- Future work (Section VII.B): Apache Tika parses recursively, so files embedded in PDFs —
  XMP metadata, font files, ICC profiles, user attachments — are themselves parseable, and
  indexing their features is the next target.

## Generalizes

**A crash rate is a property of a (parser, producer) pair, not of a parser.** This is the
strongest transferable claim in either observatory paper, and it changes how any
robustness or differential measurement must be reported. One tool crashing on 99% of
another tool's output, in a dataset where most parser/producer cells crash on nothing,
means a headline rate computed over a mixed corpus is an average of wildly different cells
and predicts nothing about traffic with a different producer mix. Stratify by producer,
report the cells, and say what the corpus's producer distribution was.

**A strict reference implementation may be useless as an oracle for real traffic.** The
corpus already recommends spanning a panel from strict to reconstructing. This adds the
operating cost: at 99% crash on the dominant producer, that strict tool contributes almost
no usable comparisons on such files, and its disagreements are noise rather than signal.
Check a candidate oracle's outcome rate on the producer that dominates the traffic before
building a harness around it.

**Separate "warn" from "crash," and record the timeout with the result.** Three-valued
outcomes are the right granularity for a panel: a tool that completes while complaining is
telling you something a binary pass/fail throws away. And because "crash" here includes
"exceeded a hand-set per-tool time limit," the limit is part of the measurement and
belongs in the report beside it. A crash rate quoted without its timeout is not
reproducible.

**A crawl-derived corpus without refetching is missing most of its bytes and nearly all
its large documents.** Truncation at a size limit does not remove a random sample; it
removes exactly the large, complex documents where deep nesting, high object counts and
long cross-reference chains live — the constructs an audit cares about most. Two weeks of
polite refetching for two days of crawling is the honest cost of not having that bias, and
a corpus that skipped it should say so.

**Embedded formats are separate languages and a corpus that indexes only the outer one
undercounts the surface.** A container format's real attack surface includes every parser
reached through it — colour profiles, fonts, metadata, attachments — each with its own
grammar and its own implementation.

## Specific

- The parser panel (Caradoc, ClamAV, pdfcpu, qpdf, poppler, Apache Tika) and the producers
  (Acrobat Distiller Windows, Adobe PDF Library, Mac OS X Quartz PDF Context).
- Common Crawl's 1 MB truncation is a property of that dataset, though the lesson about
  size-truncated collections is not.
- The specific embedded types named for PDF: XMP, font files, ICC profiles.
- Everything in Sections III and VI — Tika-server, Docker, Postgres, Electron, Kibana,
  Polyfile — is engineering for running an observatory and changes no audit action.

## Audit actions

- If the project runs a differential harness or a parser panel, stratify every rate by the
  producer that wrote the input and report the per-cell numbers. A single headline figure
  hides cells at 99%.
- Ask what the producer distribution of the project's production traffic is, and whether
  the test corpus matches it. Where it does not, the measured error rate is not the
  deployed error rate, and the report should say which producers are untested.
- Before adopting a strict implementation as a differential oracle, measure its outcome
  rate on the producer that dominates the traffic. A tool that rejects nearly everything
  real generates disagreements that carry no information.
- Record three outcomes rather than two, and record the per-tool timeout as part of the
  result. Then ask what fraction of "crashes" are timeouts.
- When a corpus is offered as evidence, ask how it was collected, what fraction was
  truncated or dropped, and whether it contains synthetic or fuzzed files. Report the
  corpus's size distribution alongside its file count.
- For a container format, ask which embedded formats the code reaches and whether any
  testing covers them; the outer parser's corpus does not.

## Rules

Rule 3 primarily: producer-stratified outcome data is the empirical shape of a
differential population, and it says where to look — the cells where one implementation
fails and the others do not are where two readers disagree about the same bytes. Rule 1
indirectly, through what a corpus can support about narrowing an accepted language, and
through the observation that the documents omitted by truncation are exactly the
structurally complex ones.

## Limits

- A progress report. No vulnerability, no exploit, and no claim that any observed crash is
  exploitable rather than a denial of service.
- "Crash" conflates a non-zero exit with exceeding a heuristic, hand-chosen per-parser
  timeout. The 99% figure for Caradoc is therefore partly a statement about the time
  limit, and the paper gives neither the limits nor the split.
- The dataset includes synthetic fuzzed files and the paper does not say what fraction.
  Crash rates measured on it are not crash rates on real traffic.
- Sample sizes shrink through the analysis — roughly one million available, 30,000 for
  demonstration, about 80,000 for the general chi-square, 36,549 for the ten-tool analysis
  — and the authors note the resulting table is sparse, with many cells having no crashes.
  Chi-square on a sparse table is a weak instrument and no correction is mentioned.
- Creator tool is self-declared metadata inside the document. It can be absent, wrong, or
  forged, and the paper does not treat it as any of those. Anyone stratifying by producer
  in an adversarial setting is stratifying by an attacker-controlled field.
- No causal account is offered for why a given parser fails on a given producer's output.
  The association is measured, not explained, so it does not tell an auditor which
  construct is responsible.
- Only ten creator tools were analysed, chosen by frequency out of the 300-plus observed
  in the 2021 work.
- The truncation and refetch figures are for PDFs in one monthly Common Crawl. The derived
  size ratio is arithmetic on the paper's own totals, not a figure it states.

## Existing coverage

- `pdf-format.md` already names Caradoc as strict where mutool and poppler reconstruct,
  and advises a panel spanning both ends of that range. The producer-stratified crash data
  is the measurement behind that advice and sharpens it into a caution about oracles.
- `filters-and-detectors.md` has "Disagreement is the stronger signal" (the panel as
  detector, and its by-product of fingerprinting which writer produced an artifact), the
  base-rate discipline, and the error-taxonomy and uncategorized-rate practice. The
  three-valued outcome and the per-tool timeout belong with that material.
- `grammar-inference.md` has corpora as under-approximations and what a corpus can
  support.
- `differentials.md` has "Testing for disagreement," including differential fuzzing over a
  corpus.
- `trust-chains.md` and `pdf-format.md` cover embedded objects and the ICC profile as a
  trust chain inside a trust chain; the embedded-file indexing here is the
  corpus-measurement version of that and adds nothing to it.
- [[allison-file-observatory-2021]] has the bug-tracker sourcing method, the stressfulness
  base rates, and the near-miss key search; none of that is repeated here.
