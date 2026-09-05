# Recognizers used as filters and detectors

Read this when the code under audit does not consume the input but decides whether
something else may: an antivirus or sandbox pipeline, an upload or ingest gate, an IDS or
DPI engine, a mail or document sanitizer, a WAF, a CI artifact check. The rules apply
differently here, because the recognizer's output is a verdict rather than a value, and
because the component that acts on the input is somewhere else, running different code.

## The requirement is a relation between two accept-sets

For a consumer, Rule 2 is internal: recognize the whole input before processing it. For a
filter the requirement is a relation — **everything the protected consumer accepts must be
seen and understood by the filter.** The filter's accepted language has to cover the
consumer's, and every place it does not is a bypass that exists whether or not anyone has
found it.

Those places are enumerable rather than hypothetical, which makes this the most tractable
audit in the file. Ask for both accept-sets and difference them:

- **Encodings and compression methods** the consumer implements and the filter does not. A
  scanner that cannot decompress a method sitting in front of an extractor that can is a
  filter with a documented bypass; `zip-format.md` has the archive version and
  `pdf-format.md` the stream-filter version. Encryption is the same shape with the key
  held by the recipient.
- **Extensions, versions, and dialects.** The consumer's parser is newer, or older, or
  from a different vendor.
- **Recovery.** The filter gives up where the consumer repairs (`trust-chains.md`). This
  is the most common gap and the least often noticed, because both components behave
  correctly by their own lights.
- **Resource limits.** Depth caps, size caps, timeouts. An input engineered to be
  expensive is an input the filter did not examine, so what happens at the limit *is* the
  policy: a timeout that fails open is an unauthenticated bypass with a documented
  trigger.
- **Format dispatch.** The component deciding which format the bytes are is part of the
  filter, and the filter and the consumer must dispatch identically, in the same order,
  over the same bytes — `second-parsers.md`, "Deciding which language it is." Polyglots
  live here, as do artifacts that are not the format at all: a whole malware family has
  been observed consisting of a document header followed by a Windows executable, where
  nothing about the file is a parsing question and everything depends on what dispatch
  decided to call it.

## Malformation is a signal with a base rate

Running real parsers over an artifact and using their *errors* as features works: across a
corpus of tens of thousands of real-world PDFs, malicious files carried markedly more
structural malformations than benign ones, and files that produced no error from any tool
were almost uniformly benign. Structural malformation and malice are genuinely associated,
and the association is cheap to compute.

The number that decides whether it is deployable is the other one. Benign artifacts also
produce errors — in a curated-clean corpus, on the order of one file in ten drew a
complaint from a mainstream parser. **A rule that rejects on any parser error is an
availability decision, and the report must state it as one**, with the benign rejection
rate measured on the project's own traffic rather than assumed. Where that rate is
unacceptable, the useful form is not a lower threshold but a smaller set of error classes
chosen for a low benign base rate — constructs the format permits and no real writer
emits.

Two practical constraints on doing this at all:

- **Classify errors; do not grep for messages.** Parser diagnostics are not a stable
  interface, and a rule keyed to a message string silently stops firing at the next
  upgrade. Map messages to a taxonomy of error classes and version the mapping with the
  tool.
- **Track the uncategorized rate.** In the PDF work, a large fraction of the errors real
  parsers emitted on real-world files matched nothing in a taxonomy built from a clean
  corpus — a third of one tool's output, and the majority of another's. A taxonomy derived
  from benign data underfits the distribution the filter actually sees, so the
  uncategorized rate is a measure of how much of the signal is being thrown away, and it
  belongs on the dashboard beside the detection rate.

Two things sharpen a base rate before it goes in a report.

**Which direction is the detector working in?** Robinson measured the same panel-derived
signal two ways and got materially different results: finding non-compliant files inside
benign traffic reached AUC 0.95, while finding compliant files inside a quarantine queue
reached 0.80. Those are different jobs with different costs, and a figure quoted from one
does not transfer to the other. Say which one the deployment is.

**Stratify by producer, not just by parser.** Allison and colleagues found parser failures
clustering by the tool that *wrote* the file — Caradoc crashed on 99% of one producer's
output, with a chi-square test rejecting independence. So a crash rate is a property of a
**(parser, producer) pair**, and an unstratified panel measurement is an average over a
population whose composition the attacker partly chooses. Two caveats travel with that
result and should travel with any reuse of it: their "crash" conflates a non-zero exit
with a hand-set per-tool timeout, and the creator tool is self-declared metadata an
attacker can set.

## Disagreement is the stronger signal

A panel of independent parsers gives more than the union of their errors: it gives the
places where they *disagree*, which is the langsec-native detector. Note what is and is
not measured here — the corpus study below scores per-tool error co-occurrence, not
cross-tool disagreement as a feature, so this section is an argument from the accept-set
relation rather than a reported result. One tool finding an object where another finds
nothing, two tools recovering different structures, a strict implementation rejecting what
a permissive one renders — each is evidence that the artifact was built to be read two
ways, which is the thing worth catching and is not visible to any single parser.

This costs nothing extra to build if the project already runs a panel, and it is the same
harness as the differential testing in `differentials.md`. Two adjacent uses are worth
naming in a report so the work gets funded once: the panel's disagreements are a
regression test for the project's own parser, and the pattern of accept/reject across
implementations fingerprints which writer produced an artifact, which is provenance
information the same run produces for free.

## Structural features beyond errors

Anything a recognizer can measure is a feature, and the ones that survive contact with
real traffic are those with a near-zero base rate in benign data:

- **Coverage and cavities** — covered fraction, cavity count, largest cavity
  (`trust-chains.md`). Content in space nothing parses is not something ordinary writers
  produce.
- **Counts and depths** — nesting depth, element counts, update-chain length, references
  per element.
- **Ratios** — metadata to content, declared to actual sizes, compressed to decompressed.
- **Constructs that are legal and unused.** Every format has a long tail the specification
  permits and no shipping writer emits. A machine-readable model of the format
  (`grammar-inference.md`) plus a corpus tells you which constructs those are, and their
  appearance in traffic is close to a pure signal.

Where the parsers cannot be modified, these can often be obtained by observing them:
syscall- and library-level tracing yields read lengths, buffer counts, and the gaps
between accessed offsets without touching the tool. Taint-tracking instrumentation maps
input bytes to the code that consumed them, which is coverage measured directly — but that
one is not free of the binary: the tooling here builds against an LLVM pass, so it needs a
rebuild rather than just a trace. The
tool class that does not really exist yet is format-aware tracing — a debugger for the
format's own virtual machine rather than the CPU's — and if the project is building one,
the metric set is format-specific by construction: cavities matter for random-access
formats and are meaningless for a streaming protocol that cannot seek.

## What structure cannot tell you

Be precise about the claim, because overselling it is how this work loses its budget:

- A well-formed artifact can be entirely malicious. Structural checks say nothing about a
  valid document carrying a phishing payload, a valid archive containing a signed
  backdoor, or a malicious sub-format wrapped correctly. Werewolf files — the term is
  Carmony and colleagues', reported by PolyDoc, which also credits Jana and Shmatikov for
  the same shape — are the design target of anyone building these, and structural
  detection does not see them.
- A malformed artifact is usually just badly written. Most real traffic diverges from its
  specification somewhere. Where a study reports a benign base rate, check whether the
  benign population is the same corpus as the malicious one — in the PDF work below it is
  not — and check the denominator behind any "well-formed implies benign" claim, which
  there rests on 22 files out of 58,906.
- The honest framing is therefore not "we detect malware structurally." It is that the
  filter **reduces the input language reaching the consumer**, so that whatever the
  consumer's parsing bugs are, fewer of them are reachable. That is a Rule 1 argument and
  it holds independently of any detection rate.

## A rule that matches nothing reports nothing

A detection rule is a program, and one of the programs it can be is the recognizer for the
empty language. Nothing in the normal operation of a rule engine reports this: the rule
loads, it runs, it never fires, and a rule that never fires is indistinguishable from a
rule whose condition never occurred.

Chandler and Wick's audit action is the one to take: **demand a solved witness input for
every rule**. A rule with no witness has not been shown to do anything. Their synthesis
reached 91.8% of a 6,689-rule subset, so most of this is automatable and the residue is
small enough to inspect.

The same work supplies the reason to re-run it: **a filter's accepted language drifts
under the engine's own maintenance**, with no change to the rules. A fix to the engine's
escape parser voided a class of rules, and a live Suricata bug voided every rule using
whitespace in `http.uri`. So rule regression testing across engine upgrades is a concrete
recommendation, and the version pair — ruleset and engine — is what a claim about coverage
is actually about.

For scale: 18,019 of 30,710 Emerging Threats rules use no position keyword at all, and the
corpus holds 84,601 `content` matches against 6,448 `pcre`.

## What makes a learned filter sound

Where a filter is learned from traffic rather than written, the question is not accuracy
but whether the learned language is an under-approximation *by construction* or only by
hope. Lampesberger names the three properties that settle it: the learner is
**consistent** — the hypothesis accepts every observed sample; **conservative** — it
changes hypothesis only on a sample it rejects; and **strong-monotonic** — successive
hypotheses only grow. A learner with all three cannot accept something it has not seen a
reason to accept, which is the property an under-approximation claim needs. Ask for the
three by name; a learner missing any of them is producing an approximation in an unknown
direction.

Two consequences. **The training corpus is an attack surface** — a learner that accepts
what it observes will accept what an attacker arranges for it to observe, and the answer
is an unlearn-and-sanitize operation rather than a better threshold. And **the learned
language drifts with the traffic**, so the accept-set relation this file rests on must be
re-established after retraining.

`grammar-inference.md` covers what such an artifact can and cannot support as a claim.

## The filter is the most exposed component

It runs untrusted input through more parsers than anything else in the system, usually
including old and unmaintained ones, and the operators of the system are not present when
it does. Treat isolation as a finding when it is missing: one process per artifact,
sandboxed with namespaces and syscall filtering, memory and CPU bounded, no network, no
persistence between artifacts, and the timeout policy written down and fail-closed. A
filter that crashes, times out, or exhausts memory is a filter that returned no verdict,
and the disposition for "no verdict" is a security decision, not an operational default.

## Parse-validate-regenerate, measured

The recommendation below is the strongest in this file and has been made here without a
price. Note first that `shotgun-parsers.md` argues a front end must reject rather than
rewrite, on the IE8 evidence. That argument is about editing bytes nobody parsed; what
follows is regeneration from a validated parse, and that file draws the distinction.
Anantharaman and colleagues built it for PDF, and their numbers change how it should be
phrased.

**It only ever touches the files that were already fine.** Between 28% and 32% of randomly
sampled real-world PDFs fail a specification-following syntax check outright, so about a
third of live traffic never reaches the regeneration stage. This is a gate for the
conforming majority plus a policy decision about the rest, and the policy decision is
where the risk moves.

**The unparser will be wrong at first.** Their first-cut unparser was 200 lines and broke
101 of 7,171 files; a feedback loop against a parser panel got it to 2. Budget for the
loop, and note what it implies — the writer's correctness is established empirically
rather than proved, which is `unparsing.md`'s round-trip obligation arriving as an
engineering cost.

**Do not accept an existing normalizer as a substitute.** `mutool clean` introduced 32
regressions against 24 fixes on their corpus, including files that came out empty, and 18
files hung it outright — a bug fixed upstream in 2020 that distributions were still
shipping. A normalizer is a second parser and a second writer; it inherits both problems.

The upside belongs beside the costs: one injected type-illegal cycle-creating edge in
4,200 files was caught by `mutool` 3,177 times and by `qpdf` 221, the same defect an order
of magnitude apart in detection.

Two adjacent precisions from the same idea. Bangert and Zeldovich's generator gives the
round trip its exact form: `parse(generate(x))` holds and `generate(parse(y))` does
**not**, because constants and offsets are what a regeneration normalizes away. And a
filter's contract has two halves — Hardin and Slind state the second one, that no
well-formed message is dropped, which this file has been asserting only in its first half.

## What to recommend

- **Transform rather than inspect where the workflow allows it.** Parse the artifact,
  validate it, and *regenerate* it from the validated parse, forwarding only the bytes the
  filter itself produced. This collapses the two accept-sets into one by construction, and
  cavities, unreferenced elements, and dialect quirks do not survive the round trip. It is
  the strongest recommendation in this file and the most expensive.
- **Shrink the accepted format subset** so the difference between the filter's language
  and the consumer's is small enough to enumerate. Note the direction: this file needs the
  filter to *cover* the consumer, and the cheapest way to get there is to reduce what the
  consumer will act on rather than to grow the filter. Where the consumer's grammar can be
  obtained, `format-design.md` gives a construction that derives an enforceable subset
  from it by deleting rules, which bounds the set the filter has to cover by something you
  can actually write down.
- **Share one grammar, or one parser, between filter and consumer**, so divergence
  requires a code change rather than a version drift.
- **Fail closed**, on parser error, timeout, resource limit, and ambiguous dispatch.
- **Measure and publish the benign rejection rate** alongside any structural rule, and the
  uncategorized-error rate alongside any taxonomy.

## Sources

- P. Anantharaman, S. Cheung, N. Boorman, M. E. Locasto. A Format-Aware Reducer for
  Scriptable Rewriting of PDF Files. LangSec / IEEE SPW 2022 — parse-validate-regenerate
  built and measured: the 28-32% of real PDFs failing a syntax check, the 200-line
  unparser breaking 101 of 7,171 files before a parser-panel loop, `mutool clean`'s 32
  regressions against 24 fixes, and the injected-edge detection gap between `mutool` and
  `qpdf`.
- J. Bangert, N. Zeldovich. Nail: A Practical Interface Generator for Data Formats.
  LangSec / IEEE SPW 2014 — `parse(generate(x))` holding where `generate(parse(y))` does
  not, and constants and offsets as what a regeneration normalizes away. A prototype, with
  the authors' own note that they have no meaningful performance or security metrics.
- J. Chandler, A. Wick. Research Report: Synthesizing Intrusion Detection System Test Data
  from Open-Source Attack Signatures. LangSec / IEEE SPW 2023 — a rule that recognizes the
  empty language and reports nothing; the solved witness input as the audit demand; a
  filter's language drifting under engine maintenance; and the position-keyword and
  content-versus-pcre counts.
- H. Lampesberger. An Incremental Learner for Language-Based Anomaly Detection in XML.
  LangSec / IEEE SPW 2016 — consistency, conservativeness and strong monotonicity as what
  makes a learned filter under-approximating by construction, and poisoning with its
  unlearn-and-sanitize answer.
- M. Robinson. Looking for Non-compliant Documents Using Error Messages from Multiple
  Parsers. LangSec / IEEE SPW 2021 — the detection-direction asymmetry, AUC 0.95 against
  0.80 for the two directions of the same signal.
- T. Allison, W. Burke, D. Graf, C. Mattmann, A. Mensikova, M. Milano, P. Southam, R.
  Stonebraker. Research Report: Progress on Building a File Observatory for Secure Parser
  Development. LangSec / IEEE SPW 2022 — parser failure clustering by producer, and the
  caveats on that result's crash definition and self-declared metadata.
- D. S. Hardin. Formal Synthesis of Filter Components for Use in Security-Enhancing
  Architectural Transformations. LangSec / IEEE SPW 2021 — the second half of a filter's
  contract, that no well-formed message is dropped.

- P. Anantharaman, R. Lathrop, R. Shapiro, M. E. Locasto. PolyDoc: Surveying PDF Files
  from the PolySwarm Network. LangSec 2023 — the malformation/malice association, the
  benign error base rate, the uncategorized-error finding, and tracing parsers to obtain
  structural features. Werewolf files as the design target structural detection does not
  see are reported there but credited by it to Carmony et al. and to Jana and Shmatikov.
- A. Shepard. PDF Error Ontology trees for SAFEDOCS, 2020 —
  `gitlab.special-circumstanc.es/andrea/error-ontology`, a worked parser-error taxonomy
  with per-tool patterns, and a reasonable starting point for building one.
