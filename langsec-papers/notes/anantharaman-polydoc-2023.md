# anantharaman-polydoc-2023

## What it is

Prashant Anantharaman, Robert Lathrop, Rebecca "bx" Shapiro and Michael E. Locasto (Narf
Industries, under DARPA SafeDocs contract HR001119C0074) test whether malicious PDF files
are structurally malformed. The hypothesis they set out to check is the pessimistic one:
that malicious files "do not possess many (or any) structural or syntactic malformations,"
which would make structural detection useless. PolyDoc is the harness: it pulls PDF files
from the PolySwarm network — a crowdsourced malware-intelligence platform aggregating 49
threat-detection engines into a proprietary "PolyScore" between 0.20 and 1.0 — and runs
each file through four PDF tools inside nsjail, under `bpftrace`, recording both the
tools' error messages and kernel-level tracing of how they read the file. Errors are then
classified with the SafeDocs PDF Error Ontology and cross-tabulated against PolyScore as
heatmaps. Two corpora: a 2,068-file benign baseline drawn from GovDocs, and a 58,906-file
"live hunt" collection scraped from PolySwarm submissions over two days. Section 2 frames
the whole thing as an argument for **format-aware tracing** — "a gdb(1) for format F" that
instruments the parser's own virtual machine rather than the CPU's — with `bpftrace`
chosen as the best available approximation rather than as the right tool.

## Claims and figures

- **The corpora.** Live hunt: 58,906 unique PDF files over two days (Section 5.3).
  Baseline: 2,068 files selected at random from the 231,106-file GovDocs PDF set,
  restricted to files designated safe by the PDF Association and other SafeDocs
  participants (Section 5.2). The live-hunt set is acknowledged as skewed: "Files
  submitted to the PolySwarm network are skewed towards malicious," and over 60% of it
  scores above 0.8 (Table 3 gives 38,890 of 58,906, i.e. 66%).
- **The tool panel** (Table 1), with the exact invocations: Caradoc 0.3 `caradoc extract
  --verbose --decode-streams --relax-streams`; Mutool 1.18.0 `mutool clean -s -d -i -f`;
  Poppler 0.84.0 `pdfinfo -box -meta -js -struct -struct-text -isodates -dests`; Didier
  Stevens' pdf-parser 0.7.4 `pdf-parser.py -v -O`.
- **The benign error base rate** (Table 2, Section 5.2). Of the 2,068 curated-safe GovDocs
  files, 1,880 produced no error from any tool and 188 — 9.1%, roughly one in eleven —
  drew at least one complaint: 120 mutool file-level problems, 58 poppler file-level
  problems, 4 mutool xref-table, 3 mutool syntax, 1 each mutool lexing, mutool system and
  poppler lexing. All of these files nevertheless received the lowest possible PolyScores,
  0.20 to 0.24. (The prose says "more than 80%… run without producing any errors," which
  is looser than its own table's 90.9%.)
- **Well-formed files in the wild are almost nonexistent, and almost uniformly benign**
  (Section 5.3.1). "In our entire PolySwarm dataset of 58,906 files, we found only 22
  files that produced no errors in any of the PDF tools. Among these, 21 contained low
  PolyScores and had no PolyUnite labels assigned to them. One file had the 'Trojan' and
  'Mass Mailer' labels." That is 22 files out of 58,906 — 0.037% of the corpus.
- **The association** (Conclusions). "There is an association between the level of
  malformations present in the PDF and whether a file is drawn from the malicious set as
  compared to a validated benign set. In particular, malicious PDF files seem to have
  significantly more malformations than 'normal' PDF files." No effect size, no
  significance test, no per-file malformation count comparison is reported; the evidence
  is the heatmaps and the two tables.
- **Which errors point which way** (Section 5.3, Figure 3a). For Caradoc, every error
  class except unrecognized errors and character-encoding errors leans toward *low*
  PolyScores. For Mutool and Poppler, most error classes except compression and internal
  system errors co-occur with high PolyScores. Uncategorized errors point opposite ways
  depending on the tool: toward benign for Mutool and Poppler, toward malicious for
  Caradoc.
- **The uncategorized-error finding** (Section 6.2, Figure 4). Running the error
  ontology's regular expressions over live-hunt errors: for Caradoc the number of
  uncategorized errors exceeded the number of categorized ones; for Poppler `pdfinfo`
  "close to 10% of the errors were uncategorized"; for Mutool "around 35% of the errors
  produced… were unaccounted for." The ontology's expressions "were selected after studies
  on GovDocs data," i.e. a taxonomy built on a clean corpus underfits what real-world
  submissions produce. Figure 4 counts instances of errors, not files.
- **The cryptominer family** (Section 5.4). Of the 245 files carrying the Cryptominer
  label (Table 4), none produced "no errors" and none received a low PolyScore. All failed
  Caradoc with the same "problems with character encoding" error. On inspection, "all of
  these files contained the PDF header but did not contain a trailer or Xref table.
  Instead, these files contained an entire Windows executable," confirmed by `file` as
  PE32+.
- **Cross-tool error classes barely overlap.** For the cryptominer set: "Other than the
  'File-level problems' error message being common between Mutool and Poppler, none of the
  other error categories reported by these PDF tools are common across tools."
- **Strictness spread across the panel** (Section 6.2). "Caradoc follows the strictest set
  of rules among the PDF tools we use in our study. Mutool and Poppler ignore Xref table
  errors and reconstruct the Xref table — following a more permissive approach… Most
  practical PDF tools focus on providing some output to the user — failing only when every
  other option fails."
- **Why xref errors are common** (Section 5.3.2). Incremental updates leave old tables in
  place, so xref tables accumulate errors, and "most modern PDF tools ignore the indices
  in the Xref tables and reconstruct internal Xref tables by parsing the entire PDF file."
- **The `bpftrace` feature set** (Table 3), reported as per-PolyScore-band averages:
  buffer count, gap count, gap size, event count, read count, requested read length.
  Sample values: the 0.2–0.3 band (10,216 files) averages 2.08 buffers, 1.97 gaps,
  936,195-byte gaps, 58.79 events, 53.38 reads, 304.62-byte requested reads; the 0.9–1.0
  band (32,918 files) averages 1.72, 2.10, 284,528, 67.19, 61.48, 247.65. The mid-range
  bands hold very few files — the 0.5–0.6 band has 7 — and carry the extreme values (14.57
  average gaps, 12.2 MB average gap size, 1,145.71 events).
- **The malware-label distribution** (Table 4, from PolySwarm's PolyUnite labels; a file
  may carry several): Trojan 28,807; Mass Mailer 25,950; Security Assessment Tool 9,046;
  Virus 337; Cryptominer 245; Downloader 79; Prepender 45; Exploit 43; Worm 37; Nonmalware
  30; Backdoor 25; Greyware 16; Browser Modifier 15; Dropper 8; then single-digit counts
  for CVE, Keylogger, Password Stealer, Injector, Adware, Spyware, Clicker, Bot and
  Banker.
- **Format-aware tracing as the missing tool class** (Sections 2 and 6.1). "Parsers
  contain their own virtual machine: the interpreter for the language format whose symbols
  they may be consuming. We thus want to build a tracer for that interpreter… a 'gdb(1)
  for format F'." The stated goal is byte accounting — "the story of a byte's journey"
  from an input offset to its final resting place in process memory — complicated by a
  byte existing in at least three PDF namespaces at once: the OS file offset, the offset
  relative to the start of the PDF File as ISO 32000-2 means it, and an offset relative to
  a specific format feature instance in the DOM.
- **Metrics do not transfer between formats** (Section 6.1). "'Cavities' or 'gaps' are a
  vital metric for PDF files, but they may not translate to other data formats such as
  JPEGs or network protocols since they are not designed to have offsets and hence cannot
  have cavities." Also: "network protocols rarely support seek operations, but support
  length fields, checksums, and numerous bitvectors."
- **Why not PolyTracker** (Section 2). Instruction- and memory-level tracers "produce too
  much information at too high a performance cost," and several need source access;
  PolyTracker "tracks which bytes of input are operated on by which functions in the code
  by adding an LLVM pass to instrument the programs" (Section 3). `bpftrace` was chosen as
  the point in the design space giving control-flow, syscall, memory and error-message
  visibility "without additional instrumentation and intervention."
- **Isolation is treated as a requirement, not a nicety** (Section 4.3.1). Each tool runs
  in its own Docker container; analysis runs as `bpftrace -f json -c nsjail --config
  nsjail.cfg -- {command}`, with namespaces, resource limits and syscall filters, because
  "downloading and running analyzers on malicious files has risks."
- **The two hypotheses for the association** (Conclusions). Either attacker tooling does
  "the bare minimum structure needed to templatize a PDF file that holds a specific
  exploit code," or there is "a minimum floor of malformed complexity necessary to exploit
  particular vulnerabilities" — a level of incorrect structure needed to drive the target
  into a vulnerable state, greater than what parsers tolerate in benign files. The authors
  do not choose between them.
- **The counterexample the authors flag themselves** (Section 1, footnote 1). The 2005
  Windows WMF exploit used an existing format feature for handling anticipated errors in
  the printer setup language to transfer control to attacker code: "even a slight isolated
  malformation was enough."

## Generalizes

- **Parser errors are usable features, and the number that decides deployability is the
  benign rate, not the detection rate.** The whole method — run a panel of real parsers,
  classify their diagnostics, correlate with a label — transfers to any format with more
  than one independent implementation.
- **Classify diagnostics; do not match on message strings.** The ontology exists precisely
  because messages are per-tool and per-version. The corollary is that the mapping has to
  be versioned with the tool.
- **Track the uncategorized rate as a first-class metric.** A taxonomy built on clean data
  underfits the distribution a filter actually sees, and the uncategorized fraction
  measures how much signal is being discarded. This is the paper's most transferable
  methodological point and it is not PDF-specific.
- **A strictness spread across the panel is what produces signal.** A permissive tool that
  reconstructs and a strict tool that rejects disagree on exactly the files worth looking
  at; a panel of similarly permissive tools produces almost nothing.
- **"Well-formed" is not a usable population in the wild.** 22 files in 58,906 produced no
  error from any tool. Any rule phrased as "accept if it parses cleanly everywhere"
  rejects essentially all real traffic; any rule phrased as "reject on any parser error"
  is an availability decision.
- **The feature set is a property of the format, so it must be derived, not inherited.**
  Cavities need offsets; a streaming protocol has none. Ask what this format makes
  measurable before importing a metric list.
- **Some artifacts are not the format at all, and structure has nothing to say about
  them.** The cryptominer family is a dispatch question — what decided to call it a PDF —
  not a parsing question.
- **Instrument the format's machine, not the CPU's.** The gap the paper names is real and
  general: control-flow, syscall and instruction tracers all answer questions about the
  host, and none of them answer "which construct of the format was being recognized when
  this happened."

## Specific

- Everything about PolyScore: the 49-engine panel, the proprietary weighting, the 0.20
  floor the authors cannot explain, and the PolyUnite label vocabulary. The "ground truth"
  here is an aggregated antivirus verdict.
- The four-tool panel, their versions and flags, and every per-tool result — in particular
  the direction each tool's uncategorized errors point, and Caradoc's error classes
  leaning benign while Mutool's and Poppler's lean malicious.
- The 9.1% GovDocs figure is PDF-specific and corpus-specific; the equivalent number for
  any other format or corpus has to be measured, not borrowed.
- Xref-table reconstruction, the trailer, `/Prev` chains and incremental updates.
- The SafeDocs PDF Error Ontology and its regular expressions.
- The cryptominer signature (PDF header, no trailer, no xref, PE32+ body).

## Audit actions

What this paper supports that the tree does not currently carry:

- **A `bpftrace`-shaped recipe for the "measure it" recommendation.** When
  `filters-and-detectors.md` or `trust-chains.md` tells an auditor to measure coverage,
  cavities or read patterns on parsers the project cannot modify, this paper gives the
  exact method — kernel-level tracing under a jail, per-file summary statistics, no source
  access and no instrumentation — plus the concrete metric list (buffer count, gap count,
  gap size, event count, read count, requested read length). That is a usable
  recommendation and the tree currently gestures at it in one sentence.
- **Isolation configuration as a reportable item.** The tree tells an auditor to treat
  missing isolation as a finding but names no mechanism. `nsjail` with namespaces,
  resource limits and seccomp filters, one container per tool, is the paper's worked
  answer and is worth naming.
- **The panel-composition question.** Ask whether the project's parser panel spans the
  strictness range. If every tool in it reconstructs, the panel produces the same verdict
  as one tool and the disagreement signal does not exist. Concretely: is there a
  Caradoc-class strict checker anywhere in the pipeline?
- **The three-namespace observation as a Step 1 question.** A byte offset in a
  random-access format is meaningless without saying what it is relative to — the OS file,
  the format's own notion of file start, or a construct instance. `trust-chains.md` asks
  "what is the offset relative to?" for the format; this adds the tracing-side version,
  which is where measurements silently go wrong.
- **A calibration for structural-detection findings.** The paper's own footnote — the WMF
  exploit that needed one small malformation, and the observation that some attacks (a
  malicious sub-format, a phishing payload) have nothing to do with syntax — belongs
  beside the "what structure cannot tell you" list, sourced.

## Rules

- **Rule 1** is where the paper lands in the end: the deployable form of its result is not
  "we detect malware" but "we reduce the input language reaching the consumer." That is
  the framing `filters-and-detectors.md` already uses and this paper is its empirical
  support.
- **Rule 3** for the panel work: four implementations of one format disagreeing about what
  a file is, with the disagreement being the observable. Section 6.2's strictness spread
  and Section 5.4's non-overlapping error classes are the concrete instances.
- **Rule 2** only obliquely — the tools studied recover rather than reject (mutool and
  poppler reconstructing xref tables), which is Rule 2 failing in the wild and being the
  reason malformation is tolerated at all.

## Limits

- **The two corpora are different populations from different sources.** The "benign"
  baseline is a curated-safe GovDocs sample of 2,068 files; the "malicious" set is 58,906
  self-selected submissions to a malware-intelligence platform, acknowledged as skewed
  malicious. This is not a matched control within one stream, and every confound that
  separates GovDocs from PolySwarm submissions — era, producer software, provenance,
  submitter motivation — rides along with the malformation difference.
- **No effect size and no test.** "Significantly more malformations" is prose, not a
  statistic. The paper reports no per-file malformation counts for the two corpora side by
  side, no confidence interval and no significance test.
- **Ground truth is an aggregated AV score.** PolyScore is proprietary, its weighting is
  undisclosed, its floor of 0.20 is unexplained by the authors, and it is a probability
  estimate rather than a verdict. Files were never independently confirmed malicious.
  "Benign" and "malicious" are defined only as "closer to 0.2" and "closer to 1.0"
  (Section 5.1) with no cutoff given.
- **The `bpftrace` metrics are not shown to separate the classes.** Section 6.3 claims
  benign and malicious traces "deviate in specific behaviors, such as gaps between
  offsets… and the number of memory events, as seen in Table 3," but the two
  well-populated bands are close on most columns and the *benign* band has the larger
  average gap size (936 KB against 285 KB). The dramatic rows are the bands holding 7 and
  14 files. Table 3 is per-band averages with no dispersion, no per-file distribution and
  no classifier evaluation, so nothing there supports using these as detection features
  yet. The paper says as much: "more research is needed to construct first-pass filters."
- **The well-formed-implies-benign result rests on 22 files**, one of which was malicious.
  It is a statement about a bucket containing 0.037% of the corpus.
- **The uncategorized-error percentages are per error instance, not per file** (Figure 4),
  and Caradoc emits many errors per file, so the tools are not comparable on that axis.
- **No file was hand-verified against the labels**, and the malware categories come from
  the same proprietary system as the scores.
- **PolyDoc implements no part of the PDF specification** (Section 4.2). It has no
  independent view of correctness; every judgement is a tool's judgement.
- **Two days of collection**, one platform, one format, four tools, four tool versions,
  all from 2020–2021 vintage.
- **The conclusion is explicitly an association, not a mechanism.** The authors offer two
  competing explanations and pick neither, and note that "the truth is likely a blend."
- **Werewolf files are the hypothesis the paper cannot refute.** It cites the term to
  Carmony et al. (NDSS 2016) and Jana and Shmatikov (S&P 2012); it does not coin it, does
  not demonstrate one, and its data cannot rule them out — a well-formed malicious file is
  exactly the case that lands in the 22.

## Existing coverage

Cited in two files, both with a `## Sources` entry naming it, and `mentions.md` records
two passages (`filters-and-detectors.md` lines 37–40, 44–48, 50–54, 65–70, 104–107,
119–120; `pdf-format.md` lines 121–129). This is the paper the whole of
`filters-and-detectors.md`'s empirical spine rests on.

**`references/filters-and-detectors.md`.**

- L37–40, "a whole malware family has been observed consisting of a document header
  followed by a Windows executable, where nothing about the file is a parsing question and
  everything depends on what dispatch decided to call it" — **supported**, Section 5.4.
  The 245 cryptominer-labelled files. The prose's framing as a dispatch rather than a
  parsing question is the corpus's and is a fair reading.
- L44–47, "across a corpus of tens of thousands of real-world PDFs, malicious files
  carried markedly more structural malformations than benign ones" — **supported as a
  claim** by the Conclusions, with the **scope missing**: the benign comparison set is a
  different corpus (2,068 curated-safe GovDocs files), not benign files within the same
  stream, and the paper reports no effect size. Worth one clause: "compared against a
  separately curated benign corpus."
- L47–48, "and files that produced no error from any tool were almost uniformly benign" —
  **supported** (21 of 22), but the denominator is worth carrying: 22 files in 58,906. As
  written a reader may take this as a usable acceptance rule when it covers 0.04% of
  traffic. Suggested addition: "— though only 22 files in 58,906 were in that category at
  all."
- L48–49, "Structural malformation and malice are genuinely associated, and the
  association is cheap to compute" — **supported**; "cheap" is fair given the method needs
  no source access and no instrumentation.
- L50–54, "Benign artifacts also produce errors — in a curated-clean corpus, on the order
  of one file in ten drew a complaint from a mainstream parser" — **supported** exactly:
  188 of 2,068, 9.1% (Table 2). Note that the paper's own prose says "more than 80%" clean
  where its table says 90.9%; the corpus took the table's figure, which is the right
  choice.
- L54–61, "A rule that rejects on any parser error is an availability decision… the useful
  form is not a lower threshold but a smaller set of error classes chosen for a low benign
  base rate" — the first half is **supported** by Table 2; the second half is the corpus's
  recommendation, not the paper's, and is consistent with Section 6.2's suggestion of
  Pareto analysis over the error set. Not overstated, but not attributable either.
- L63–66, "Classify errors; do not grep for messages… Map messages to a taxonomy of error
  classes and version the mapping with the tool" — **supported in substance** by the
  paper's use of the error ontology, though the paper never states the version-drift
  argument. The ontology is Shepard's and is separately cited in Sources, correctly.
- L66–70, "In the PDF work, a large fraction of the errors real parsers emitted on
  real-world files matched nothing in a taxonomy built from a clean corpus — a third of
  one tool's output, and the majority of another's" — **supported**, Section 6.2: ~35% for
  Mutool, more than half for Caradoc, ~10% for Poppler. One precision to preserve if this
  is ever sharpened: those are fractions of error *instances*, not of files.
- L70–72, "the uncategorized rate is a measure of how much of the signal is being thrown
  away, and it belongs on the dashboard beside the detection rate" — the corpus's
  inference from the paper's "the PDF Error Ontology may be underspecified for files that
  real-world threat engines receive." Reasonable and not overstated.
- L73–89, the "Disagreement is the stronger signal" section — **not found in this source
  as a result.** PolyDoc runs a panel and reports per-tool error/PolyScore co-occurrence;
  it never treats cross-tool disagreement as a feature or evaluates it as one. Section
  6.2's strictness observation and Section 5.4's "none of the other error categories… are
  common across tools" are the nearest support, and they support the *shape* of the
  argument but not its detection value. The fingerprinting claim ("the pattern of
  accept/reject across implementations fingerprints which writer produced an artifact") is
  nowhere in this paper. `mentions.md` does not attribute this section to anyone, which is
  correct as it stands; it should not acquire a PolyDoc citation later.
- L104–107, "syscall- and library-level tracing yields read lengths, buffer counts, and
  the gaps between accessed offsets without touching the tool, and taint-tracking
  instrumentation maps input bytes to the code that consumed them, which is coverage
  measured directly" — the first clause is **supported** and unusually precise: Table 3's
  columns are exactly read length, buffer count and gap count/size, and Section 2 gives
  "without additional instrumentation and intervention." The second clause is
  **misattributed if read as PolyDoc's**: it describes PolyTracker, which the paper cites
  (Sections 2 and 3) and explicitly did *not* use, and which works "by adding an LLVM pass
  to instrument the programs" — so "without touching the tool" does not extend across the
  conjunction. Suggest splitting the sentence and naming PolyTracker, or dropping "without
  touching the tool" from the shared subject.
- L107–111, "The tool class that does not really exist yet is format-aware tracing — a
  debugger for the format's own virtual machine rather than the CPU's" and "the metric set
  is format-specific by construction: cavities matter for random-access formats and are
  meaningless for a streaming protocol that cannot seek" — **supported**, and close to
  Sections 2 and 6.1's own wording ("gdb(1) for format F"; cavities not translating to
  JPEG or network protocols).
- L119–120, "Werewolf files are the design target of anyone building these, and structural
  detection does not see them" — **supported in substance**, but the term is **not this
  paper's**: it cites Carmony et al. and Jana and Shmatikov for it. The Sources entry
  currently credits PolyDoc with "werewolf files as the design target structural detection
  does not see," which makes this a secondary citation without saying so.
- Sources entry, L156–160 — "the malformation/malice association, the benign error base
  rate, the uncategorized-error finding, werewolf files as the design target structural
  detection does not see, and tracing parsers to obtain structural features" — accurate
  apart from the werewolf attribution noted above.

**`references/pdf-format.md`, "Malformation as signal" (lines 121–129).**

- "PolyDoc ran nearly 59,000 real-world files through Caradoc, mutool, poppler and
  pdf-parser under `bpftrace` and classified the results with the SafeDocs PDF error
  ontology: only 22 produced no error from any tool, and only one of those carried malware
  labels" — **supported** in every particular (58,906 files; Table 1's four tools; Section
  4.5's ontology; Section 5.3.1's 22 and 1). The one thing left out is that a separate
  2,068-file GovDocs baseline was also run, which is where the benign base rate comes
  from; the file correctly forwards that to `filters-and-detectors.md`.
- "Caradoc is strict where mutool and poppler reconstruct, so a panel spanning both ends
  of that range is what produces disagreement worth acting on" — first half **supported**
  verbatim by Section 6.2; the second half is the corpus's recommendation and is sound,
  but the paper does not evaluate it.
- "the 'cryptominer' family in that corpus was a PDF header followed by a Windows PE with
  no trailer and no cross-reference table, which is a dispatch question rather than a
  parsing one" — **supported**, Section 5.4, including the absent trailer and xref. Adding
  the count (245 labelled files) would make it citable rather than anecdotal.
- Sources entry — "the malformation-versus-malice corpus study" — accurate. The adjacent
  entry crediting `gitlab.special-circumstanc.es/andrea/error-ontology` as "the
  error-class taxonomy and per-tool regular expressions PolyDoc classifies against"
  matches the paper's reference [42] exactly.

Nothing else in the tree draws on it. `trust-chains.md` covers cavities and coverage
measurement from Tullsen, Harris and Wyatt, not from here; `differentials.md`'s
format-dispatch section is Dabrowski's. The paper's own related work names Tullsen et al.
2022 and Wyatt 2021, both already in the corpus, which is consistent with how the tree
splits the PDF material.
