# allison-cc-main-pdf-corpus-2023

## What it is

A 22-slide LangSec 2023 talk (25 May 2023) by Tim Allison, Mike Milano and Ryan
Stonebraker (JPL/Caltech) with Peter Wyatt (PDF Association), announcing
CC-MAIN-2021-31-PDF-UNTRUNCATED, a public corpus of roughly 8 million PDF files gathered
from the web in August and September 2021 and published through Digital Corpora. It is a
dataset announcement, not a study: no parser is run, no finding is reported, and there is
no accompanying paper. The one methodological point is in the name. Common Crawl truncates
every file it stores at 1 MB, so PDFs pulled straight out of a crawl are largely prefixes;
the JPL team extracted 6 million untruncated files from Common Crawl's WARC files and
re-fetched the other 2 million from their original URLs. This is the corpus that fixes the
truncation problem [[allison-wide-reach-corpus-2020]] measured, and it continues the same
group's observatory series ([[allison-file-observatory-2021]],
[[allison-file-observatory-2022]]).

## Claims and figures

- **Scale and packaging** (slide 4): ~8 million PDFs, crawled August/September 2021,
  distributed as 7,933 zip files at `digitalcorpora.org/cc-main-2021-31-pdf-untruncated/`.
- **Provenance of the files** (slide 11): 6 million extracted from Common Crawl WARC
  files, 2 million re-fetched from their original URLs, geolocated with MaxMind's free
  GeoLite2 database.
- **Common Crawl's properties** (slide 8): a monthly crawl, ~3 billion files and 400 TB
  uncompressed for the March/April 2023 crawl, hosted under the AWS Open Data Sponsorship
  Program, stored as WARC, **files truncated at 1 MB**.
- **The size distribution** (slide 16), the deck's only measurement. Under 1 kB: 7,275
  files. Under 10 kB: 109,092. Under 100 kB: 1,671,726. Under 1 MB: 4,604,023. Under 10
  MB: 1,692,893. Under 100 MB: 210,735. Up to 1 GB: 3,686. Over 1 GB: 2. The buckets sum
  to 8,299,432. 77% of the corpus is under 1 MB, which corroborates the truncation figure
  from the other direction — the remaining 23% is what a raw crawl would have delivered as
  prefixes. 2.6% exceeds 10 MB, 0.04% exceeds 100 MB, and exactly two files in 8.3 million
  exceed 1 GB.
- **Published metadata tables** (slides 13, 17–21), each shipped twice: a `*-1k.csv` of
  the first thousand rows with a UTF-8 BOM so a human can open it in a spreadsheet, and a
  full `*.csv.gz` without one.
  - *Provenance*: source URL, the Common Crawl WARC file and offsets, **whether Common
    Crawl flagged the file as truncated**, and the size and SHA-256 of the fetched or
    re-fetched bytes. 1,293,543,097 bytes compressed.
  - *Hosts*: host, TLD, IP address, country, latitude and longitude from GeoLite2.
    247,695,554 bytes compressed.
  - *pdfinfo*, from Poppler: PDF version, creator tool, producer application, creation and
    modification dates, page count, and technical flags including semantically tagged, web
    optimized and contains JavaScript. 328,982,096 bytes compressed.
  - *Apache Tika*, announced as "coming soon": automatic language identification, an
    out-of-vocabulary statistic, attachment types and counts, and **incremental update
    counts**.
- **A reusable tool** (slide 14): `commoncrawl-fetcher-lite`
  (`github.com/tballison/commoncrawl-fetcher-lite`) extracts non-truncated files of any
  type from Common Crawl and emits a list of URLs for the truncated ones to be fetched
  later.
- **Stated audiences** (slide 5): parser DDL developers, security research, privacy
  research, ML for file-structure and parser induction, and digital preservation.
- **Related work** (slide 22): Turski et al., "CCpdf: Building a High Quality Corpus for
  Visually Rich Documents from Web Crawl Data", ICDAR 2023.

## Generalizes

**A crawl-derived corpus is a corpus of prefixes until someone fixes it, and the fix has
to be recorded per file.** The truncation cap is at the collection layer, invisible in the
files themselves, and a truncated instance of a format with a trailer exercises the
recovery path rather than the normal one — so a corpus that silently contains them
measures the wrong parser. The transferable practice is the provenance table's truncation
flag: a corpus is usable as evidence only if each file carries how it was obtained, and an
auditor can ask for that column by name.

**Publish the size distribution of a test corpus, and compare its tail against the
resource bounds the code declares.** Two files over 1 GB in 8.3 million means a corpus of
this shape essentially never exercises a large-input path. A project claiming its limits
are tested because it "runs against the corpus" has tested the limits the corpus reaches,
which for web-collected artifacts is two or three orders of magnitude below where the
interesting allocation arithmetic lives. This is the deck's table used as an auditing
question; the deck itself draws no such conclusion.

**Per-file structural metadata is what makes base rates computable.** "Contains
JavaScript", incremental update count, page count, attachment count and producing tool are
exactly the features `filters-and-detectors.md` wants base rates for before anyone alerts
on them, and a published corpus with those columns turns "we think this is rare" into a
number.

## Specific

PDF, Common Crawl, the digitalcorpora URLs, Poppler's `pdfinfo` field set, Tika, GeoLite2,
and the August/September 2021 snapshot date. The 1 MB cap and the WARC format are Common
Crawl's, not properties of crawling in general. The size table is a fact about
web-published PDFs in 2021 and would not transfer to a corpus of the same format collected
from mail attachments, an enterprise document store, or a bug tracker.

## Audit actions

- **Name a corpus, its date and its provenance when recommending differential or
  regression testing over real inputs.** For PDF this is the current largest published
  untruncated set; "test against real files" without a named corpus is not a
  recommendation anyone can act on or audit.
- **Where a project's corpus came from a crawl, ask for the truncated fraction and what
  was done about it.** Prefixes test recovery, not recognition, and they inflate any
  measured malformation rate.
- **Ask for the corpus's size distribution and put it beside the code's declared bounds.**
  If the largest file in the corpus is far below the limit the code enforces, the limit
  and the arithmetic around it are untested, and that is a finding about the test suite
  rather than about the parser.
- **Compute the base rate of a structural feature from published corpus metadata before
  recommending anyone alert on it** — JavaScript presence and incremental-update count are
  both directly available here.
- Apply the sampling caution from [[allison-wide-reach-corpus-2020]] unchanged: this is
  public-web content reachable without JavaScript rendering, so enterprise and offline
  document populations are absent whatever the file count says.

## Rules

Rule 3 at one remove only, and by the same route as the rest of the corpus-methods
material: agreement between implementations can be established only by testing, so the
properties of the test corpus bound what any agreement claim means. Nothing here bears on
Rule 1 or Rule 2.

## Limits

- **A dataset announcement with no analysis.** No parser was run over the corpus in this
  talk, no malformation, validity or malice statistics are reported, and there is no
  companion paper. The deck's own content is provenance and packaging.
- **No labels of any kind.** Nothing says which files are valid, malformed, malicious or
  even parseable. Unlike GovDocs' curated-clean subsets there is no ground truth here, so
  the corpus supports differential and regression work and supports no claim requiring
  known-good or known-bad.
- **The representativeness claims are unevidenced.** Slide 7 asserts the corpus is
  "representative of the public web" with "equal representation from around the world";
  nothing in the deck measures that, and the crawl biases the same group measured in 2020
  — JavaScript-generated links unreachable, single-site coverage as low as 7 PDFs out of
  tens of thousands — are not revisited.
- **The arithmetic is not reconciled.** The size buckets sum to 8,299,432 against a
  headline of "~8 million"; no exact file count appears anywhere in the deck.
- **The Tika metadata was future work at the time of the talk** (slide 21, "coming soon"),
  so the language, out-of-vocabulary, attachment and incremental-update columns should not
  be assumed present.
- **Geolocation is of the serving host's IP under a free database**, not of the document's
  origin, its authors or its subject.
- **One snapshot in time.** Format-version and producing-tool distributions move, and
  everything derived from this corpus is a statement about the web of late 2021.

## Existing coverage

- [[allison-wide-reach-corpus-2020]] is the direct predecessor and already carries the
  measurement this corpus responds to — 22% of the PDFs in the December 2019 Common Crawl
  truncated, nearly 430,000 files — along with the crawl-coverage and stratification
  arguments, the ClamAV base rate, and the audit action of asking where a corpus came
  from. This deck adds the artifact and the size distribution and nothing else.
- [[allison-file-observatory-2021]] and [[allison-file-observatory-2022]] are the
  analytics built on corpora of this kind, including the producer-stratified crash data
  and the panel practice.
- `grammar-inference.md` has the theory: corpora are under-approximations, "the residual
  risk is everything the corpus did not contain," and no amount of positive data closes
  the gap. It names no corpus.
- `filters-and-detectors.md` "Structural features beyond errors" wants near-zero benign
  base rates for exactly the features this corpus's metadata would supply, and has none.
- `pdf-format.md` cites SafeDocs corpus work and a "corpus of 200,000-plus files" for the
  Arlington validation, without naming a dataset.
- Grep confirms that no reference file names `Common Crawl`, `GovDocs`, `digitalcorpora`
  or any other corpus by name.

**Verdict: clears the bar narrowly, and for one sentence's worth.** The citable content is
the named artifact — the largest published untruncated PDF corpus, with per-file
provenance including a truncation flag — plus the size distribution, which supports the
audit question of whether a test corpus's tail reaches the bounds the code enforces.
Everything else the tree already has, better, from the 2020 report.
