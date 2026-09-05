# anantharaman-polydoc-slides-2023

## What it is

The 26-slide LangSec 2023 talk (25 May 2023) by Prashant Anantharaman, Rob Lathrop, Bx
Shapiro and Michael E. Locasto of Narf Industries for the paper
`anantharaman-polydoc-2023` ("PolyDoc: Surveying PDF Files from the PolySwarm Network"),
which the skill already cites in `pdf-format.md` and `filters-and-detectors.md`. There is
no note file for the paper — its material went into the reference tree directly — so this
note records what the deck carries and, in particular, the handful of things it has that
the paper does not. The deck is otherwise a faithful condensation: the design-space
argument for `bpftrace` over detonation and control-flow tracing, the four-tool panel with
versions and command lines, the GovDocs baseline, the live-hunt corpus, the heatmap
presentation, the malware-category breakdown, and the uncategorized-error finding all
appear in the paper in more detail.

## Claims and figures

Deck-only, or sharper in the deck than in the paper:

- **The exact counts behind the paper's Figure 4** (slide 23), which the paper's text
  gives only as approximations. Known versus uncategorized error instances across the
  live-hunt corpus: Poppler 2,173 known and 251 uncategorized (10.4% uncategorized);
  Caradoc 53,522 and 55,579 (51.0%); Pdftools — Didier Stevens's `pdf-parser.py` — 0 and
  697, so **every error it emitted was uncategorized**; Mutool 5,440 and 3,154 (36.7%).
  The "No Errors" column is 22 files. The spread across four tools on one corpus runs from
  a tenth to all of a tool's output.
- **The operational PolyScore bands** (slide 5): 0.2–0.5 read as benign, 0.7–1.0 as
  malicious. The paper defines benign and malicious only as "closer to 0.2" and "closer to
  1.0" and never prints thresholds, so this is the definition behind every heatmap in both
  artifacts.
- **Follow-on work with a number** (slide 25): a further 7,700 PolySwarm files analysed,
  and a scanner called "Sir-parse-a-lot" in progress for integration into PolySwarm as an
  additional threat engine, predicting PolyScore and malware class from PDF-tool error
  messages using patterns learned from previously seen PolySwarm and GovDocs data. The
  paper's Section 6.3 says only that such filters "may be feasible in future work."
- **The tracing complaint stated compactly** (slide 9): "Parsers contain their own virtual
  machines, and instrumenting just the parser logic is challenging"; malware detonation
  focuses on the payload rather than the delivery mechanism. Slide 25 closes with the
  admission that format-aware tracing remains unsolved and that one-size-fits-all tooling
  does not work across complex formats.

Everything else in the deck is in the paper: 58,906 files collected over two days, only 22
producing no error from any of the four tools and only one of those carrying malware
labels; the GovDocs baseline of 2,068 curated-clean files with 1,880 producing no errors
and the rest failing in mutool or poppler; the PolyUnite category counts (Trojan 28,807,
Mass Mailer 25,950, Security Assessment Tool 9,046, Virus 337, Cryptominer 245, with a
long tail down to single files); over 60% of collected files scoring above 0.8; the
cryptominer family being a PDF header and `%%EOF` wrapped around a Windows PE32+ with no
xref table and no objects; and the observation that Caradoc's errors skew benign while
mutool's and poppler's skew malicious.

## Generalizes

**Measure the uncategorized rate per tool, not across the panel.** This is a sharpening of
an existing recommendation rather than a new one. The deck's numbers show the rate ranging
from 10% to 100% across four parsers of the same format on the same corpus, which means an
aggregate figure hides the tool whose output the taxonomy does not describe at all. A
taxonomy adopted for a panel needs a per-tool coverage figure, and a tool at 100%
uncategorized is contributing nothing to any rule built on the taxonomy.

Nothing else in the deck generalizes beyond what the paper already supports and the tree
already carries.

## Specific

The PDF tools and their versions (Caradoc 0.3, Mutool 1.18.0, Poppler 0.84.0, Pdftools
0.7.4) and the exact command lines; the PolySwarm platform, its 49 engines, its
proprietary PolyScore and its PolyUnite labels; the SafeDocs PDF error ontology's per-tool
regular expressions; and every count above.

## Audit actions

- When a report recommends classifying parser errors against a taxonomy, ask for the
  uncategorized rate **for each tool in the panel**, and treat a tool whose output the
  taxonomy does not cover as excluded from the rule rather than contributing to it.
- Where a scoring service supplies the labels a structural rule is fitted against, ask
  what score band was read as which verdict. The bands here are a talk-slide detail that
  decides the meaning of every published figure.

## Rules

Rule 3 at one remove, through the panel: the tools disagree about the same files, and that
disagreement is what the corpus study measures. Rule 2 not at all — no recognizer boundary
is examined. Rule 1 not at all.

## Limits

- A talk deck for a paper the skill already cites; nothing in it is independent evidence.
- The per-tool uncategorized counts are instances of errors, not files, and Caradoc emits
  many errors per file, so the four tools' bars are not comparable as rates of anything
  except their own output.
- The "Sir-parse-a-lot" scanner and the further 7,700 files are announced as in progress
  with no results, no accuracy figures and no follow-up in the paper.
- The PolyScore bands are read off a slide with no justification for the cut points, and
  the 0.5–0.7 range is left undefined in both artifacts.
- Every limit recorded against the paper applies: one format, one two-day collection
  window, a population skewed malicious by how files reach PolySwarm, proprietary and
  unauditable ground-truth labels, and an association between malformation and malice that
  is not a causal claim.

## Existing coverage

- `filters-and-detectors.md` already carries the whole of this work's transferable
  content: the malformation/malice association and its benign base rate, "Classify errors;
  do not grep for messages," "Track the uncategorized rate" with the "third of one tool's
  output, and the majority of another's" figure, disagreement across a panel as the
  stronger signal, werewolf files as the target structural detection does not see, syscall
  and library tracing as the cheap way to get structural features when parsers cannot be
  modified, and the observation that format-aware tracing is the tool class that does not
  yet exist. The paper is cited there by name.
- `pdf-format.md` "Malformation as signal" carries the 59,000-file figure, the 22
  well-formed files, the one with malware labels, the Caradoc-strict-versus-reconstructing
  panel advice, and the cryptominer-is-a-PE finding, and cites both the paper and the
  error ontology.
- [[robinson-error-messages-2021]] and [[robinson-dowker-complex-2022]] are the
  statistical treatments of the same kind of panel data; [[allison-file-observatory-2022]]
  has the producer-stratified version.
- The per-tool uncategorized counts appear nowhere in the tree, and
  `filters-and-detectors.md` currently states that finding as two informal fractions.

**Verdict: does not clear the bar as a separate citation.** The paper is already in the
tree and carries everything of consequence. The deck's one useful increment is the exact
per-tool uncategorized counts, which would let `filters-and-detectors.md` replace "a third
of one tool's output, and the majority of another's" with four measured percentages
including a tool at 100% — a one-line sharpening of an existing sentence, attributed to
the paper.
