# branco-fusionprobe-2024

## What it is

A single-page poster from Rodrigo Branco, Imani Palmer, Rob Adams and Edmond Rogers
(Information Trust Institute) describing FusionProbe, a Ghidra plugin at the
proof-of-concept stage. It takes Ghidra's static call graph for a binary and joins it to a
dynamic call graph derived from Memorizer, a kernel instrumentation that produces lossless
instruction-to-object memory access traces (CAPMAPs), then looks at where the two graphs
intersect. A second thread on the same poster treats the fused graphs as feature vectors
and trains a decision-tree classifier to label software good or bad. The stated aim is
insight into "how software actually runs"; the authors say plainly that "this initial
exploration is not conclusive evidence."

## Claims and figures

- The classification experiment used CAPMAPs of proof-of-concept exploits for four CVEs
  (CVE-2016-7042, CVE-2014-0196, CVE-2015-3290, and one written CVE_2016-100044) against
  three ordinary Linux commands (`ar`, `cp`, `cpio`) — seven artifacts in total.
- Features were graph metrics; the classifier was a decision tree; reported accuracy,
  precision, recall and F1 were all 1.0.
- The features ranked best by F-score: weak components, number of isolates, strong
  components, max authority, and standard degree centrality.
- In the worked example, the two main intersection points between the static and dynamic
  graphs were `rwsem_marke_wake` and `rwsem_down_write_slowpath` (the poster's spelling of
  the first is evidently a typo for `rwsem_mark_wake`).
- Future directions named: graph neural networks, Node2vec embeddings, and extending
  labelling from whole binaries to files, functions, call chains and software versions.

## Generalizes

Nothing does. The only durable observation is a negative calibration that the poster's own
conclusion already concedes: perfect accuracy, precision, recall and F1 over seven
artifacts, four of which are exploit proofs-of-concept and three of which are archiving
utilities, is a statement about the size of the dataset and not about the classifier. A
decision tree separating four kernel exploits from `ar`, `cp` and `cpio` has been given a
task with no difficulty in it. This is worth remembering only as the shape of claim to
discount elsewhere.

The one thing an auditor might carry away is a tool name. Memorizer (Roessler et al.,
SYSTOR 2021) produces instruction-to-object memory access traces in the Linux kernel, and
`filters-and-detectors.md` already recommends tracing as a way to obtain coverage when the
parsers cannot be modified. That is a pointer, not a finding, and it belongs to the cited
paper rather than to this poster.

## Specific

Everything: the Ghidra plugin, the Memorizer dependency, the seven-artifact dataset, the
particular graph metrics, and the kernel functions named as intersection points.

## Audit actions

None. Nothing here tells an auditor what to check, grep, measure, or recommend.

## Rules

None. The poster does not concern input languages, recognizer boundaries, or component
agreement. It is a program-analysis and classification exploration that happens to use
exploit proofs-of-concept as one of its two classes.

## Limits

- Seven artifacts. No held-out set, no cross-validation, no baseline, no class balance
  worth the name, and the two classes are drawn from entirely different populations
  (kernel exploit PoCs versus userspace archiving tools), so the classifier may be
  separating exploits from utilities on any incidental property.
- The authors state the work is not conclusive evidence and that the classification is an
  initial promise.
- The static/dynamic fusion is illustrated on one example with two intersection points
  identified by eye. There is no method stated for finding intersections generally and no
  evaluation of whether the intersections mean anything.
- No connection is drawn, or attempted, to parsing, input handling or format recognition.

## Existing coverage

- `filters-and-detectors.md` covers structural features and classification honestly,
  including the requirement to state a base rate and to publish a benign rejection rate
  alongside any structural rule; nothing on this poster meets that bar.
- `grammar-inference.md` covers what can and cannot be claimed from learned models, and
  warns that everything in `differentials.md` applies worse to a neural recognizer.
- `shotgun-parsers.md` uses call-graph language for the tainted-path-length measurement,
  which is a different use of a call graph and already has a measured population behind
  it.

**Verdict: does not clear the bar.** A proof-of-concept poster with a seven-sample
experiment supports no audit action, and its perfect scores would be actively misleading
if cited. Cite nowhere.
