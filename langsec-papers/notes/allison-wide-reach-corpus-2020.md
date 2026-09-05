# allison-wide-reach-corpus-2020

## What it is

A JPL/Caltech research report (Allison, Burke, Constantinou, Goh, Mattmann, Mensikova,
Southam, Stonebraker, Timmaraju) on assembling a ~30-million-file PDF corpus for DARPA
SafeDocs parser development, and on making it searchable. Three gathering methods are
described and measured — bulk extraction from Common Crawl, focused link crawling with
Sparkler, and custom API scrapers against issue trackers — followed by feature extraction
(Apache Tika metadata, ClamAV signatures, PolyFile structural elements, and the error
messages, exit values and processing times of `pdftotext`, `pdftops`, `pdfinfo`, `caradoc`
and `pdfid`) into Athena/Elasticsearch with Kibana on top. It is a methods-and-lessons
report, not a study of PDF or of any parser. Its value to an audit is that it measures the
bias of the corpora everyone else's "we tested against real files" claim rests on.

## Claims and figures

- Common Crawl's December 2019 crawl: 2.45 billion URLs, 234 TB uncompressed; WARC 50 TB
  compressed, WAT 17.6 TB, WET 8 TB, and a 300 GB compressed URL index (Section III-A-1).
  `application/pdf` was tenth by count at 2,030,356 files, about 0.1% of the crawl (Table
  I).
- **Common Crawl truncates every retrieved file at 1 MB, and 22% of the PDFs in the
  December 2019 crawl — nearly 430,000 — were truncated** (Section III-A-1). The team had
  to re-pull them from their original URLs.
- **Crawl coverage of a single site is not close to complete.** For `jpl.nasa.gov`: Google
  reported 1.2 million pages and 50,700 PDFs, Bing 1.8 million and 64,300, and Common
  Crawl 128,406 pages and **7** PDFs (Table II). The authors' suspected cause is that the
  site's links are produced by JavaScript and the crawler does not render it.
- Older Common Crawl crawls carry no detected content type, so selecting files by format
  from them means running detection over everything, or trusting the HTTP `Content-Type`
  header, or trusting the URL's extension (Section III-A-1).
- Sparkler on the Ghostscript Bugzilla and the IRS site: 71,508 pages crawled yielded 311
  PDFs, and it could not return all available PDFs at reasonable search depth (Section
  III-B). Issue trackers were better served by Bugzilla's and JIRA's APIs.
- **ClamAV detection base rate on a labelled-malicious population**: of 3,115 JPL Security
  Operations Center emails annotated as malicious (25.55% of 12,190 user-reported emails),
  ClamAV in its default configuration flagged 274 — **8.76%**, leaving 2,854 false
  negatives (Tables III and IV, Section IV-A).
- ClamAV on a random 20,000 PDFs drawn from GovDocs1 and Common Crawl: 68 detections,
  0.34% of the sample, with `Heuristics.OLE2.ContainsMacros` and
  `Pdf.Exploit.CVE_2017_2957` tied as most frequent at n=22 each (Table V). ClamAV scanned
  at roughly 183 files/second on one 2.4 GHz Core i9 container.
- GovDocs1's language distribution is heavily English; Common Crawl's PDFs are broader and
  closer to the ~59% English share of web content generally (Figures 8 and 9, Section V).
- PDFs are containers: the top-ten file types across containers and embedded files put
  images, fonts and further PDFs inside the PDFs (Figure 5, Section V).
- Corpus features the authors treat as the ones a parser developer needs to slice on:
  creator tool, producer, PDF version, creation year, page count, annotation count,
  digital signature presence, detected language (Table VI). Different creator software
  implements the standard differently, and version adoption moves over time (Figures 6 and
  7).

The companion deck adds four things the paper does not carry, folded in here:

- **A layered reading of PDF as a stack of recognizers**: tokenization, object/stream
  parsing, document graph, embedded resources, then rendering and interactivity — with two
  concrete ambiguities named at the bottom two layers. "Where does the stream actually
  end?" for an object whose body contains further `endstream` tokens, and the reference
  token `32 0 R` written as `32 0 R %comment 33 0 R`, where a comment sits inside what a
  reader must treat as one three-token reference.
- **Exit values, error messages and processing times from a panel of command-line PDF
  tools as corpus features**, alongside Tika metadata and ClamAV hits.
- **Out-of-vocabulary percentage of the extracted text** as a sortable per-file feature,
  and a "significant terms" query comparing which structural keys appear more often in
  version 1.7 files than 1.6 files.
- Corpus minimization (`cmin`) named as future work, and 27,000 PDFs (20 GB) recovered
  from issue trackers, with post-processed names like `PDFBOX-975-0.zip-3.pdf` recording
  that the PDF was extracted from an archive attached to a bug. The issue-tracker source
  is the one the team went on to develop; [[allison-file-observatory-2021]] is the
  follow-on and supersedes this paper on corpus sourcing and analytics.

## Generalizes

The measurements of corpus bias transfer to any format and any project that assembles
inputs by crawling:

- A web-crawl corpus is an under-approximation with a *measurable and severe* bias, not a
  neutral sample. The `jpl.nasa.gov` row is the number to quote: a crawler that does not
  render JavaScript found 7 of a site's tens of thousands of PDFs.
- Size truncation at the collection layer silently changes what a corpus tests. A fifth of
  the PDFs in a month's crawl are prefixes of PDFs, and a prefix of a format with a
  trailer exercises the recovery path rather than the normal one.
- Signature-based malware detection has a detection rate, and it is not near one. 8.76% on
  a population humans had already labelled malicious is the figure to hold against any
  design that treats an AV pass as a filter.
- Sampling has to be stratified by the properties that determine dialect. For any format
  with multiple writers, that is producing tool, format version and year; for text-bearing
  formats it is also language and script.
- Container formats need the embedded-type distribution measured, not assumed, because the
  sub-format inventory is what Step 1 is asking for.

## Specific

- The 1 MB truncation, the 300 GB index and the crawl's type distribution are properties
  of Common Crawl, not of corpora generally.
- Tika, ClamAV, Sparkler and the Athena/Elasticsearch/Kibana pipeline are the authors'
  tool choices; nothing in the paper argues they are the right ones.
- The PDF layering and the two tokenization ambiguities in the deck are PDF facts, and
  `pdf-format.md` states the stream-extent problem in its own terms already.
- GovDocs1's English concentration is a property of that dataset.

## Audit actions

- When a project claims regression or differential coverage from a corpus, ask where the
  corpus came from, and apply the bias: crawled files are those reachable without
  JavaScript, under the crawler's size cap, and published on the public web. Say in the
  report which populations are therefore untested — in PDF's case, everything produced by
  enterprise document pipelines and never posted.
- Ask for the corpus's stratification by creator tool, format version and year. A corpus
  dominated by one writer tests one dialect, and the differentials of Step 5 live between
  dialects.
- Where a scanner or AV pass stands between attacker input and a parser, get its detection
  rate on the project's own labelled data before crediting it in the threat model; 8.76%
  is the published starting expectation, not 100%.
- For a container format, measure the distribution of embedded types in the corpus and
  check that Step 1's inventory names each of them.
- Where the project already runs several parsers over its corpus, capture exit codes and
  stderr as features — this is the cheapest version of the panel in
  `filters-and-detectors.md`, and it is what makes the corpus queryable by malformation.

## Rules

Bears on Rule 3 only at one remove: agreement between implementations can be established
only by testing, so the properties of the test corpus bound what any agreement claim
means. Nothing here bears on Rule 1 or Rule 2.

## Limits

- No claim is made that the corpus is representative of anything. The authors state the
  opposite for web crawling: no guarantees of representativeness for files in "typically
  offline" domains.
- The ClamAV numbers are one tool, in default configuration, at one point in time, on one
  organisation's user-reported email; the authors say explicitly that comprehensive
  reports on ClamAV's effectiveness are not known to them and that the false negatives
  need examination they did not do. Do not generalise 8.76% to AV as a category.
- The paper prints the 20,000-file detection rate twice and inconsistently: "68 malicious
  files ... (0.34%)" and then "68 (0.0034% of the sample corpus)". 68/20,000 = 0.34%; the
  second figure is the fraction printed as a percentage. Cite 0.34%.
- The 20,000-file feature-extraction and visualisation work is a proof of concept on a
  random subset, not on the 30 million files.
- The jpl.nasa.gov comparison is a single site, and the search-engine counts are those
  engines' own estimates, which are not exact.
- No parser was audited, no vulnerability was found, and no grammar was inferred; the
  report stops at making files findable.
- The deck's Common Crawl scale figure ("2.45 trillion pages") contradicts the paper's
  2.45 billion URLs; the paper's figure is the one to use.

## Existing coverage

- `grammar-inference.md` has the theory this is the empirical footnote to: corpus mining
  yields an under-approximation, "the residual risk is everything the corpus did not
  contain", and Gold's result that no amount of positive data closes the gap. It has no
  numbers on how a real corpus is biased; this paper supplies them.
- `filters-and-detectors.md` already covers parser errors as features, error
  classification over grepping for message strings, the benign base rate that decides
  deployability, and disagreement across a panel. The deck's exit-code-and-stderr feature
  set is the same technique, earlier and without the taxonomy.
- `pdf-format.md` covers the PDF layering, stream extents, `/Length` as an indirect
  reference, embedded sub-formats and the ten stream filters; it also cites PolyDoc for
  the malformation-versus-malice corpus study, which is the mature version of what this
  paper gestures at.
- `trust-chains.md` has coverage and cavity measurement, which is where the "which bytes
  does any tool actually read" question already lives.
- Neither `corpus`, `Common Crawl`, `GovDocs` nor any base rate for signature scanning
  appears anywhere in `references/`.
