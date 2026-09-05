# underwood-android-shotgun-2016

## What it is

Katherine Underwood (University of Calgary) and Michael E. Locasto (SRI International,
Infrastructure Security Group), "In Search Of Shotgun Parsers In Android Applications,"
SPW 2016. Sixteen pages. The paper asks whether the shotgun-parser anti-pattern can be
*detected mechanically* rather than argued about, and takes the first step: it proposes
three graph-theoretic characteristics of a shotgun parser, implements a measurement for
the first of them by extending FlowDroid's static taint analysis, and runs it over 55
Google Play applications. The deliverable is a distribution of tainted path lengths per
application, normalized so applications of different sizes can be compared, plus a ranking
of Android API sources by the path lengths they produce. It is explicitly groundwork —
"the first steps toward building a tool" — and the authors are careful that the measure is
necessary but not sufficient. The companion deck is `underwood-shotgun-slides-2016`.

## Claims and figures

**Three characteristics, each necessary but not sufficient (Section V.B).** This is the
paper's conceptual contribution and it is stated as a definition, not a result:

1. **Spread relative to size.** For a control flow graph G and an input datum x, the
   tainted subgraph P_x is the connected subgraph induced by the vertices tainted by x.
   Compare the diameter of P_x to the diameter of G. "If the diameter of P_x is comparable
   to that of G, this is a strong indicator for the presence of a shotgun parser," and
   many large tainted subgraphs indicate many shotgun parsers.
2. **Number of variables per tainted path**, relative to the total number of distinct
   variables in the code. Many distinct variables on one tainted path is an indicator.
3. **Use before full recognition.** In the good case, "the 'recognition and validation'
   phase should be described by a well-defined formal grammar, and the 'use' phase should
   involve well-defined access to a strongly typed data structure." In the bad case
   validation of x is intermixed with use of x, or absent.

The worst case is all three at once: many tainted execution paths, each long relative to
the graph, each involving many variables, "and tainted variables are read from and written
to in an arbitrary order." Only the first was implemented.

**What was actually measured (Sections V.C–V.E).** FlowDroid, itself an extension of Soot,
operates on Jimple — a typed three-address intermediate representation — and constructs a
dummy main method invoking every Android lifecycle callback in every possible order, since
Android has no single entry point. Underwood and Locasto add two `taintPropagationHandler`
implementations (`SGPHandlerLite`, `SGPHandlerVerbose`) that intercept every taint
propagation, give each flow fact a unique id and a length field, increment the length by
one for each derived flow fact, and record the **source context** — the API call that
originated the taint — recursively recovering it from predecessor flow facts where needed.
Two deliberate departures from stock FlowDroid: it normally emits only paths terminating
at a predefined sink, and here **all** tainted paths are captured regardless of whether
they reach a sink.

**Normalization (Section V.E).** Path lengths are divided by an upper bound D on the
interprocedural graph diameter, D = Σ_{m∈M} d_m, the sum of the diameters of every
accessible method's subgraph, each computed by Floyd–Warshall. The authors state plainly
that this is "a valid upper bound (albeit not a tight one)" chosen because FlowDroid keeps
no single whole-program graph object, and that the correct approach would use the
distribution of path lengths with a mean and standard deviation. Normalized lengths
therefore lie in [0, 1].

**Sources and sinks (Section V.D.2).** Taken from SuSi's machine-learned classification of
the Android API. A source is any call into a resource method returning non-constant values
into application code. This deliberately treats data as tainted if it comes from anywhere
outside the application, including elsewhere on the same device, "as malicious activity on
a mobile device may originate from a compromised system component or other application, as
in a permission re-delegation style attack."

**The sample (Section V.E.1, Table I).** 55 applications from 15 of Google Play's 25
categories: Books & Reference 4, Comics 7, Entertainment 1, Finance 5, Library & Demo 5,
Live Wallpaper 5, Medical 2, Music 2, Personalization 1, Photo 1, Social 6, Tools 3,
Transportation 3, Travel 4, Weather 4. The selection is bounded by tooling cost: FlowDroid
needs "up to 100 GB of RAM to analyze applications of significant complexity"; on a 32 GB
machine an application under 10 MB took roughly 20 minutes and sometimes failed; the final
dataset was restricted to **apps under 2 MB**. Regional restrictions blocked some banking
and media apps. Section VI.B says "all 56 applications", the only place a different count
appears.

**Results (Section VI).** The distribution shape is the headline. For most applications
tainted path lengths "tend to follow an inverse power log-like shape, with the majority of
tainted paths being very short," and this shape recurs across applications from unrelated
categories. "The majority of paths cover less than 10% of their respective graph
diameters." Across applications, every average normalized path length is under 30% of
graph diameter and "the majority of tainted paths are less than 5% of their graph
diameter." The authors read this as encouraging: the spread-relative-to-size anti-pattern
is not rampant.

The value is in the outliers. Named cases: "Garfield Daily" has an almost trimodal
distribution rather than the usual shape; "Canadian Tire Money Tracker" has a large
cluster of paths at 15–20% of diameter; "Open Comic Reader" looks typical below 20% but at
full scale has clusters of paths exceeding **80% of graph diameter**, and these are
clusters rather than single paths, visible in a sample with path counts up to 90,000.
Applications in Library & Demo have very few tainted paths, which the authors attribute to
that category holding plugins whose functionality lives in a host application.

**Source-type ranking (Section VI.B).** 1,080 unique source types were observed across the
dataset, with minimum, maximum and average path length computed for each. The longest
*average* path came from `android.content.Context.getContext()` called inside an Aviary
photo-effects library. The longest *maximum* path came from `getParcelable(String)`. The
authors' reading: "the most common type of input data being propagated in our longest
tainted paths is an object designed to transmit messages from one process to another,"
which is a concern given co-resident malicious applications and confused-deputy attacks.
Also noted: many sources have a minimum path length of zero, meaning the source call was
detected but the data was never propagated.

**Scope claim (Section V.F).** "While this work focuses on the analysis of Android
applications, our static control flow graph-based methodology is not Android-specific. Our
graph-based definition of the three characteristics of a shotgun parser can be applied to
any code that uses data from an external source." Android was chosen for binary
availability, for FlowDroid, and because a single library bug reaches enormous numbers of
users (Stagefright is the cited example).

**The three questions for property 3 (Section VII.C).** To decide use-before-full-
recognition, the paper says you must answer: does there exist code which constitutes a
parser; is it used to completely parse the input before that data is used in any way; and
"is the nature of the parser appropriate for the language complexity of the input data?
(For example, it is inappropriate to attempt to validate a context-free input language
using a regular grammar)." The proposed mechanization is to capture the Jimple statement
at each propagation, reconstruct the statement sequence per path, extract per-variable
read and write events, and from those build a heuristic and per-type policies — the
example policy given is "each field of object type x must be written to before any field
of object type x is read."

## Generalizes

- **The three characteristics are a definition of the pattern in graph terms**, and the
  authors say explicitly that they apply to any code consuming external data. Spread
  relative to graph size, variable count per tainted path, and read/write ordering per
  variable are language- and platform-independent.
- **Normalizing by graph size is what makes the measure comparable.** A path of length 90
  in a graph of diameter 100 and one in a graph of diameter 1000 are different findings,
  and raw path length is not a number worth reporting.
- **The distribution shape matters more than any single value.** An inverse-power-law
  shape with a fat cluster far out on the tail is the signal; the tail is where to look,
  and a deviation from the usual shape is itself a reason to look.
- **Rank by input source, not only by code location.** Aggregating path length per source
  API tells you which *inputs* are handled badly, which is a different and more actionable
  list than which files are bad.
- **A source with maximum path length zero is a real observation** — the input is read and
  never used — and worth separating from sources that propagate.
- **Inter-process message objects are the worst-behaved source class here**, and the
  underlying reason generalizes: an opaque structured object handed across a trust
  boundary by a platform mechanism gets treated as trusted because the platform delivered
  it.
- **The over-tainting confound** — an analysis that taints an object when any subfield is
  tainted cannot distinguish a long path through validated, structured data from a long
  path through raw bytes — applies to every taint tool, not to FlowDroid alone.
- The three questions for use-before-full-recognition are Steps 2 and 3 of the skill's own
  procedure, arrived at independently.

## Specific

- FlowDroid, Soot, Jimple, SuSi, Dexpler and the Android activity lifecycle. The
  dummy-main construction exists because Android callbacks have no fixed order; a program
  with a real entry point does not need it and does not inherit its cost.
- The specific resource numbers (100 GB, 32 GB/20 minutes, the 2 MB cutoff) are properties
  of FlowDroid in 2016 on that hardware.
- `getParcelable` and Android IPC Parcels; the permission re-delegation threat model.
- Jimple's limitations on the future work — it does not map one-to-one to bytecode memory
  events, and local variable names are unique only within a method, so read/write
  sequences can be described only per-variable per-method.
- SuSi's source/sink list is specific to an Android API version, and the paper flags that
  matching the list to each application's target API is required for completeness.

## Audit actions

- Measure how far untrusted data travels before recognition completes, and normalize it by
  something representing the size of the code — a graph diameter, a call-graph depth, a
  function count. Report the distribution, not the mean.
- Look at the tail, not the average. A cluster of paths far out is the finding; a low
  average is not a clean bill.
- Aggregate by input source as well as by location, and report the sources with the
  longest maximum paths. That list is where to spend the manual review.
- For each long path, ask the second and third characteristics by hand even where no tool
  computes them: how many distinct variables does this path touch relative to the code's
  total, and in what order is each piece of state read and written. A field read before it
  is written is use before recognition, concretely.
- Ask the three questions the paper poses for property 3: is there code that constitutes a
  parser; does it complete before any use; and is its power matched to the input
  language's class. The third is Step 2 and the auditor should say so.
- Where a platform hands the application a structured object across a process or trust
  boundary — an IPC parcel, a shared-memory struct, a deserialized RPC message — treat it
  as a source with the same status as the network, and check whether the code does.
- Before quoting any taint-tool number, ask what it treats as a source, whether the source
  list is tied to a platform version, and whether the tool taints a whole object when one
  field is tainted.

## Rules

Rule 2, throughout. The three characteristics are three ways of asking whether recognition
completed before processing; property 3 is Rule 2 stated directly. The paper's third
question for property 3 — is the parser's power appropriate to the input language's class
— is Rule 1, and it cites the BruCON material for the
context-free-validated-with-a-regular- grammar example. Nothing here bears on Rule 3.

## Limits

- **Only the first of three characteristics was implemented.** The variable-count and
  read/write-ordering measurements are future work. Any claim that this paper *detects*
  shotgun parsers overstates it; it measures one necessary condition.
- **The correlation between long tainted paths and shotgun parsing is unverified.** The
  paper's own future work says an ideal test "would be to assess its performance on
  applications which contain known vulnerabilities stemming from unprincipled input
  handling. In particular, it would be valuable to confirm the correlation between very
  long input paths and shotgun parsing." That confirmation is not in this paper.
- **The measure cannot distinguish good long paths from bad ones.** Stated in Section
  V.D.4: because FlowDroid taints an object when any subfield is tainted, "a long path of
  length l which starts with validation and native structure population is treated the
  same as a path of length l consisting exclusively of propagations of raw, unvalidated
  input." This is the single most important caveat in the paper and it undercuts using a
  length number as evidence on its own.
- **Paths do not correspond to realizable executions.** FlowDroid's dummy main invokes all
  lifecycle methods in all orders; identifying which ordering produces a given long path
  is listed as work still to be done.
- **The normalizer is a loose upper bound.** Sum of per-method diameters, acknowledged as
  not tight, chosen for tractability. Normalized values are therefore systematically
  small, which matters when reading "less than 5% of graph diameter" as reassurance.
- **The sample is small and biased small.** 55 applications, all under 2 MB, none from
  Games, none from categories blocked by regional download restrictions, at most 7 from
  any category. The authors say directly that they do "not have a large enough sample set
  to draw any significant conclusions about behaviour of apps from particular categories."
- **No ground truth and no validation.** No known-vulnerable application was analysed, no
  false-positive or false-negative rate exists, and no application was manually confirmed
  to contain or lack a shotgun parser.
- The analysis is purely static, so runtime memory events are outside it.
- One internal inconsistency: 55 applications everywhere except Section VI.B's "all 56".

## Existing coverage

One file draws on this paper: `references/shotgun-parsers.md`, in the section "A
quantitative handle: tainted path length" (lines 114–125) and the Sources entry at
219–222. `bibliography/mentions.md:292` records the attributing fragment. Nothing else in
the tree mentions taint path length, FlowDroid or Android application analysis; the
Android hits in `zip-format.md` and `differentials.md` are the Master Key bugs, unrelated.

**Supported.**

- shotgun-parsers.md:122–123, "operationalized on Android applications in Underwood's
  SPW16 paper, which recorded and normalized tainted path lengths per application."
  Sections V.D.4 and V.E, exactly.
- shotgun-parsers.md:116–120, the general instruction to measure how far untrusted data
  travels before it is fully recognized, and the reading that short paths mean a
  recognizer exists while long ones mean checking is smeared across the call graph. This
  is the paper's characteristic 1 stated in prose, and it matches the paper's own
  interpretation.
- shotgun-parsers.md:220–222 (Sources), "FlowDroid extended to measure how far untrusted
  data spreads across 55 Google Play applications." Correct on the tool, the extension,
  and the count.

**Overstated.** Three, all in the same short passage, and together they change what the
number is worth.

- shotgun-parsers.md:123–125, "turns a stylistic objection into a number that survives a
  code review argument." The paper's own position is weaker in three separate ways that
  the prose does not carry: the measure is explicitly *necessary but not sufficient*; the
  correlation between long paths and shotgun parsing is named as unconfirmed future work;
  and the analysis "does not capture the good-practice case in which validated data is
  read into a native object", so a long path through well-typed validated data and a long
  path through raw bytes are the same number. Handed a long-path finding, a competent
  engineer will make exactly that third objection and be right. Proposed replacement: keep
  the recommendation, add the caveat — a long path is a candidate for manual review rather
  than a finding, because the measurement cannot tell validated propagation from raw
  propagation, and the correlation with the pattern was never confirmed.
- shotgun-parsers.md:117–120, "Short paths mean a recognizer exists and the rest of the
  program works on validated objects." The inference runs the wrong way given the confound
  above: short paths are consistent with a recognizer and also with input that is simply
  unused (the paper found many sources with minimum path length zero). The safe reading is
  that long paths are worth looking at and short ones establish nothing.
- The absent base rate. The paper's numbers are the calibration a reader needs and none of
  them are in the tree: the majority of paths are under 10% of graph diameter, every
  application's average is under 30% and most under 5%, and the distribution is
  inverse-power-law-like. Without those, "long" has no referent and any number can be
  reported as alarming. Adding one clause with the base rate would make the recommendation
  usable.

**Misattributed.**

- shotgun-parsers.md:123–124, "Even a rough version — count of functions between entry
  point and deepest input-derived read." That is not the paper's measure, and the sentence
  sits close enough to the attribution to read as though it were. Underwood and Locasto
  count **taint propagation steps over Jimple statements**, normalized by the sum of
  per-method subgraph diameters. The tree's proxy is a reasonable cheap substitute and
  should stay, but it should be marked as the tree's own suggestion.
- shotgun-parsers.md:221–222 (Sources), "normalized by application size." The normalizer
  is an upper bound on interprocedural control-flow-graph diameter — the sum of per-method
  diameters computed by Floyd–Warshall — not application size. Application size (the 2 MB
  `.apk` cutoff) is the *sampling* constraint, which is a different thing and is also
  worth recording since it is what makes the sample unrepresentative.

**Not found in this source.** Nothing in the passage is absent from the paper. The taint
tool caveat that follows at lines 127–137 is Costin's and is attributed correctly.

**What the tree could still take.** The tree uses roughly a quarter of what this paper
offers.

- **Characteristics 2 and 3 as manual audit questions.** The tree has only the path-length
  measure. The other two need no tool: how many distinct variables does a long path touch
  relative to the code's total, and what is the read/write order per piece of state. The
  paper's own proposed policy shape — "each field of object type x must be written to
  before any field of object type x is read" — is a directly checkable rule and reads as a
  restatement of Rule 2 at the level of a struct.
- **The three questions for use-before-full-recognition** (is there a parser; does it
  complete before any use; is its power matched to the input language's class). That is
  Steps 2 and 3 compressed into three sentences from outside the tree, and it is quotable.
- **The base rate.** Under 10% of graph diameter for most paths, under 5% average per
  application, inverse-power-law shape, and the outlier clusters at 80%+ that are the
  actual findings. This is exactly the kind of calibration the brief asks Limits sections
  to preserve, and it converts "long path" from a judgement into a comparison.
- **Ranking input sources by path length.** Aggregating across an application set to find
  which *APIs* produce the worst-handled data is a different deliverable from a per-file
  finding list, and the concrete result — IPC message objects topping the list —
  generalizes to any platform where a trusted-looking mechanism delivers
  attacker-influenced structured data.
- **The over-tainting confound as a general caveat on taint output.** `shotgun-parsers.md`
  already warns that a taint tool's sanitiser list is its accept-set; the companion
  warning is that a tool tainting a whole object when one field is tainted cannot
  distinguish validated from unvalidated propagation, so its path lengths are an upper
  bound on disorder, not a measurement of it.
- **The cost of the method**, if the tree ever recommends it: whole-program
  interprocedural taint analysis needed up to 100 GB of RAM and forced a 2 MB binary-size
  cutoff. A recommendation to "just measure it" should carry that.
