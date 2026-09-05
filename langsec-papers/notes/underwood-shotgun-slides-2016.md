# underwood-shotgun-slides-2016

## What it is

The 53-slide deck Katie Underwood (Calgary) and Michael Locasto (SRI) presented on 25 May
2016 for `underwood-android-shotgun-2016`, *In Search Of Shotgun Parsers In Android
Applications*. The paper itself is in the corpus and is already cited in
`shotgun-parsers.md`, but has no note; this note therefore covers the deck and flags which
of its material the paper does not have. The deck runs through the same three-property
operational definition of a shotgun parser, framed in static taint analysis over
control-flow graphs, and the same FlowDroid-based Android measurement — and then does
something the paper does not: it applies the definition by hand to three pieces of real,
non-Android code, two vulnerable and one sound, and draws a calibration from the contrast.

## Claims and figures

- The three hallmarks, each a necessary but not sufficient condition (paper Section V-B,
  deck slides 6–13). **(1) Spread relative to size:** for input n, the taint-induced
  connected subgraph P_n of the control-flow graph G, with d(P_n) compared to d(G); d(P_n)
  comparable to d(G) indicates input n is not handled in a principled manner, and a large
  |S| for S = {P_i | 1 ≤ i ≤ |N|} is evidence for multiple shotgun parsers in one
  application. **(2) Use before full recognition.** **(3) Number of variables in each
  tainted path:** re-read P_n as a weighted graph where edge E(x, y) carries the number of
  variables tainted by n after node x, so regions where edge weight increases triage which
  statements to look at. The worst case exhibits all three in abundance.
- The deck concedes the second property is the unmechanizable one: "we can't quantify
  whether arbitrary input to an arbitrary piece of code is 'fully recognized'". Its
  substitute is a declared per-type standard the code must exhibit — the example given
  verbatim is "for inputs of type O, you must do 5 reads of 4 bytes each, then write 20
  bytes in a specific order" — checked by identifying read/write memory events that take
  place after input is received.
- Their FlowDroid modifications (slides 17–18): track all tainted paths rather than only
  those terminating in a sink, assign unique identifiers to each taint source, record the
  specific source API call for each taint, and add taint-propagation handler functions to
  measure path length. The handler initialises a previously unseen flow fact to length 0,
  stores its source context, and sets `f.length = F.length + 1` for each outgoing flow
  fact.
- **ImageTragick (CVE-2016-3714), deck slides 23–25 — deck only.** Seven direct function
  calls between input and attempted validation, but the input is also passed elsewhere;
  raw input is passed between and used in five different functions before being read into
  a native data structure; input use and validation are intermixed; and the validation
  mechanism is unsuitable. Their verdict: a shotgun parser.
- **Heartbleed (CVE-2014-0160), deck slides 26–27 — deck only, and the more useful of the
  two.** Input is passed via several function calls before processing "but not used along
  the way", so there is a low degree of use/validation intermixing — and yet there is an
  "almost total lack of validation of heartbeat payload". A long path that is *not* a
  shotgun parser under their own metric, with the defect somewhere else.
- **Mongrel's HTTP/1.1 parser, deck slides 28–29 — deck only, as the positive control.** A
  finite state machine for HTTP defined with the Ragel compiler; a finite state machine is
  a regular grammar; the input language is correctly and formally defined and the input
  data correctly and formally recognized. Measured against their three properties it is
  the clean case.
- The calibration slide (slide 33): "Not all vulnerabilities are shotgun parsers... and
  not all shotgun parsers are necessarily vulnerable." With the reasons the pattern still
  matters: input data scattered through the code is "not just an issue of attack surface,
  but being error-prone", and path length "also speaks to how long it takes you to do the
  parsing — why aren't you validating as soon as data enters your software?"
- Practical issues (slide 34): FlowDroid's dummy main method is required by the Android
  lifecycle, Jimple is an intermediate representation, and static analysis of real
  applications is memory-intensive — they ran out of both memory and time.
- For completeness, the numbers below are the **paper's** and are not recoverable from the
  deck, whose results slides are images: 55 applications from 15 of Google Play's 25
  categories; the majority of tainted paths cover less than 10% of their graph diameter;
  average path length is under 30% of graph diameter for every application and under 5%
  for the majority; tainted path length distributions are typically inverse-power-log
  shaped; the Open Comic Reader application carried a cluster of paths exceeding 80% of
  graph diameter; the source with the longest maximum tainted path was
  `Bundle.getParcelable(String)`, an inter-process communication object.

## Generalizes

- **The number to report is length before first use, not path length.** This is the whole
  content of the ImageTragick/Heartbleed contrast and it sharpens a measurement the skill
  already recommends. A deep call chain that merely carries bytes without touching them is
  not evidence of scattered recognition; a short chain that reads, branches on, and copies
  the bytes at every hop is. An auditor who records only total propagation distance will
  report every deep call graph as a finding and will miss the actual signal, which is
  where use begins relative to where recognition ends.
- **A metric needs a positive control in the same tree.** Mongrel is the deck's, and the
  practice transfers: before calling any path long, measure something in the codebase that
  you believe is a clean recognizer, so the numbers are calibrated against that tree
  rather than against intuition. Absolute path lengths mean nothing across codebases; the
  paper's own data show the distribution shape varies by application.
- **The unmechanizable property has an auditable substitute.** "Is the input fully
  recognized" is not decidable, but "does this code exhibit the declared read/write
  sequence for this type before it uses the value" is checkable. That is the same object
  as the recognizer/contract/ processor decomposition the skill already teaches, expressed
  as an observable event sequence rather than as a type — which is what makes it available
  when the language has no type system strong enough to hold the contract.
- **A shotgun-parser finding is structural and does not assert exploitability.** Saying so
  in the report is what keeps it credible; the deck says both directions of the disclaimer
  out loud, and an auditor should too.

## Specific

- FlowDroid, Soot, Jimple, SuSi, and the Android lifecycle dummy-main workaround.
- Android Parcel objects and IPC as the highest-risk taint source on that platform, and
  the confused-deputy framing that goes with it.
- Google Play category selection as the sampling frame.

## Audit actions

- When measuring tainted path length, record two numbers per path — total length, and
  length before the first use of the tainted value — and report the second. Where a tool
  reports only the first, say so in the report as a limitation of the measurement.
- Measure a recognizer in the same tree that you judge to be clean, and quote it beside
  the findings as the baseline.
- Where "is it fully recognized" is the question, write down the expected sequence of
  reads and writes for the type and check the code against it, rather than asking whether
  validation happens somewhere.
- State explicitly that a shotgun-parser finding is a finding about structure. Do not let
  it be read as a claim of exploitability without a path.

## Rules

Rule 2 chiefly — the second hallmark *is* Rule 2, and the deck's contribution is a way to
look for it. Rule 1 through the Mongrel counterexample: a regular input language
recognized by a finite state machine is the shape a clean recognizer takes, and it is
clean because the language is weak, not because the code is careful.

## Limits

- The three case studies are hand analyses of code diagrams shown on slides. No tool was
  run against ImageTragick, Heartbleed or Mongrel; there are no numbers, no reproducible
  procedure, and no way to check the judgements. They illustrate the definition; they do
  not measure anything.
- The Heartbleed reading in particular is the presenters' judgement about a codebase they
  did not instrument, which is exactly the kind of claim their own tool exists to replace.
- Only property 1 was implemented and measured, in both deck and paper. Properties 2 and 3
  are future work.
- The deck's results and workflow slides are images; nothing numeric survives text
  extraction, so every figure has to come from the paper.
- The Mongrel/Ragel example is already the skill's own, cited from the Bratus and
  Patterson material; the deck adds no new evidence about it, only its placement as a
  control.
- The paper's own limitations apply to everything the deck presents: a small sample
  restricted to very small applications, no Games category because popular games were too
  large to analyse, and a version-specific SuSi source/sink list that should have been
  regenerated per Android API version and was not.

## Existing coverage

`references/shotgun-parsers.md` has the tainted-path-length handle at lines 114–137,
citing this paper by name at line 122 for recording and normalizing path lengths per
application, followed by the caveat about a taint tool's sanitiser list being its
accept-set. It has the recognizer/contract/processor decomposition and "what is the
contract, where is it written, and what type expresses it" at lines 30–46, and Mongrel's
Ragel-based HTTP parser deployed in front of Apache as refactoring recipe 6 at lines
200–212. What it does not have is the propagation-versus- use distinction: nothing in the
file says that the number worth reporting is length before first use, and nothing draws
the ImageTragick/Heartbleed contrast that makes the point. It also lacks the "not all
shotgun parsers are vulnerable" calibration in those words, though `reporting.md` covers
calibration generally.

**Verdict: clears the bar on one point** — length before first use, with Heartbleed as the
worked counterexample — which is a one-paragraph sharpening of a measurement
`shotgun-parsers.md` already recommends. The rest of the deck restates the paper.
