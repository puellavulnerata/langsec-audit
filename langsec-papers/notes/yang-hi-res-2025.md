# yang-hi-res-2025

## What it is

Yang, Solanki, Rixner and Dautenhahn present Hi-Res, an in-kernel framework that traces
every memory access a monitored process makes in kernel mode, lifts each access from an
address to the *object* it lands in, tags it with dynamic context — the syscall in
progress, the instruction address doing the access, the instruction address that allocated
the object, and the call stack at allocation — and uses the resulting set of context
tuples as a fingerprint of what that workload did. Two detector policies are built on it:
a signature detector that matches a process's tuples against tuples harvested from a known
exploit, and an anomaly detector that flags tuples not present in a profile built from
normal workloads. The mechanism descends from Memorizer, which pioneered lossless
instruction-to-object tracing in the Linux kernel; Hi-Res's own contributions are the
per-process specialization (via page-table decoupling, so only monitored processes run the
hooked kernel text), a lighter allocator, and the policy interface. Evaluation is five
Linux kernel CVEs against eighteen normal workloads, plus LMbench and Phoronix performance
runs on Linux 5.10. This is a runtime detection paper, not an input-handling paper:
nothing in it audits, weakens, or recognizes an input language.

## Claims and figures

- **The motivating observation (Section 3, Figure 1).** The DirtyPipe exploit
  (CVE-2022-0847) and the `df` utility are indistinguishable to coarse-grained kernel
  defences — neither involves illegitimate userspace access nor corrupts a stack canary —
  but differ sharply at object granularity: the exploit modifies supposedly read-only
  pages in the page cache and traverses code paths and objects needed to trigger the bug,
  and normal workloads "never touch `struct cred` and escalate their own privilege."
- **Features (Section 5.1).** `syscall` (index), `access_ip` (address of the accessing
  instruction), `alloc_ip` (address of the allocator call for the accessed object),
  `callstack` (the call stack at `alloc_ip`).
- **Signature detector (Section 5.2, Tables 2 and 3).** Each workload run 20 times, the
  intersection across trials taken to suppress nondeterminism, similarity measured as
  weighted Jaccard with inverse-document-frequency weights. With feature tuple `(syscall,
  access_ip, alloc_ip)` and 95 trials — 5 exploits × (itself + 18 normal workloads) — the
  confusion matrix is 5 true positives, 90 true negatives, **0 false positives, 0 false
  negatives.** Signature sizes: CVE-2022-0185 1135 features, CVE-2022-0847 813,
  CVE-2022-2639 1132, CVE-2021-3490 117, CVE-2021-31440 132; the largest is 99,880 bytes
  in the prototype's encoding.
- **Anomaly detector (Section 5.3, Tables 4 and 5).** 19 of 20 trials per normal workload
  form the training union, 1 is held out; anomaly score per syscall is |N \ O| / |N|. With
  `(syscall, access_ip, alloc_ip, callstack)` over 23 trials — 18 normal plus 5 exploits —
  the result is 5 true positives, 18 true negatives, **0 false positives.** The normal
  profile reaches 230,919 features, about 21 MB. Per-syscall unique feature counts across
  the normal profile: `access_ip` min 2 / average 207 / max 3852; `alloc_ip` 2 / 10 / 488;
  `callstack` 2 / 37 / 1423.
- **Feature count versus discrimination (Figures 3 and 4, and the Conclusion).** Adding
  features lowers the pairwise similarity of distinct workloads and so lowers the false
  positive rate, but the authors' own summary is that "system call is the most effective
  feature while adding more features results in marginal benefits."
- **The mimicry admission (Section 5.3, footnote 2).** A strawman anomaly detector built
  by collecting signatures of *normal* workloads is rejected because "malicious workloads
  can easily bypass this by doing something normal."
- **Page-table decoupling (Section 4.2).** Rather than branch-checking a per-process flag
  in every hook, Hi-Res duplicates the kernel text pages, no-ops the hooks in the
  original, and points a monitored process's kernel text mapping at the hooked copy —
  adapted from Kurmus and Zippel's split kernel, but implemented via page tables rather
  than runtime dispatch. This required disabling the jump-label / static-key API, which
  patches kernel text at runtime and alerts on mismatch; the authors call that a stopgap.
- **Performance (Section 6, Tables 6 and 7; Linux 5.10, Ryzen 9 3900X, 128 GB, Ubuntu
  20.04, gcc 9.4.0).** For *trusted* (unmonitored) processes, page-table decoupling alone
  is close to vanilla — Apache 35,687 → 31,306 requests/second — while the "if" check
  costs far more (→ 6,269). Object tracing dominates either way (→ 5,340 with decoupling,
  5,386 with the "if" check) because the per-byte object shadow is an interval tree with
  O(log n) insertion, which the authors say overshadows the benefit of no-oping. For
  *monitored* processes, Apache falls to 1,653.55 requests/second with `access_ip` alone,
  1,185.62 with `alloc_ip`, 1,135.13 with both, and 1,022.50 with both plus `callstack`;
  PostgreSQL TPS falls from 493 to 183–202. Network- and disk-intensive workloads degrade
  **up to 98%** because those are syscall-dense and the monitor traces kernel activity;
  pure-memory benchmarks (openssl, 7-Zip, TensorFlow, bcopy, memory read/write) barely
  move.
- **Memory (Section 6).** 78 MB for the global address-to-object mapping after boot; a
  further 638 MB of new objects after an LMbench run under the trace-only policy; 112,993
  unique features occupying about 10 MB, held in a 32 MB hash table.
- **Inherited blind spots (Sections 3.2, 4.2, 4.4).** Memorizer hooks the KASAN runtime
  and so misses accesses KASAN does not instrument — those with no chance of a
  memory-safety error. Memorizer records access *frequency* only, never temporal
  sequencing, because tracking ordering is prohibitively expensive. Hi-Res additionally
  forgoes kernel activity with no process context (interrupt handlers), does not trace
  page allocation or the buddy allocator's own operation, and loses early-boot objects
  because initialization is delayed until the buddy allocator is ready.
- **Threat model (Section 2).** The attacker has arbitrary code execution in an untrusted
  process and interacts with the system through the OS ABI; all trusted processes are
  assumed benign and free of vulnerabilities; hardware-based techniques such as Meltdown
  are out of scope. The monitor is started for a process by a custom syscall requiring no
  capability.
- **The deck's framing, which the paper does not carry.** The slides describe Hi-Res as
  defining "a runtime language over memory use", lifting traces into "behavioral grammars"
  where "valid programs = stable grammar; exploits = violations", surfacing violations "as
  syntactic outliers", and being "not anomaly detection — semantic enforcement." The paper
  itself builds a detector it calls anomaly-based, scored by a ratio against a threshold,
  and defines no grammar anywhere.

## Generalizes

Little, and none of it about input handling. What transfers:

- **A detector built by observing traces of the thing it protects is a monitor modelling
  the target's computation**, which is the shape the corpus already warns against. The
  paper supplies its own counter-argument in one line: the anomaly form is bypassable by
  acting normally.
- **Detector resolution has to match the granularity of the thing being detected.** The
  DirtyPipe-versus-`df` comparison is a clean instance: two coarse invariants (no illegal
  userspace access, no canary corruption) hold identically for both, and only object-level
  access context separates them. Where a proposed control's observation granularity is
  coarser than the distinction it is meant to draw, it cannot draw it, whatever its
  thresholds.
- **Adding context features buys discrimination and cost together, with diminishing
  returns.** Hi-Res's own conclusion is that after `syscall` the additional features are
  marginal, while Table 7 shows each one costing throughput. That trade is general to
  detector design and worth stating when someone proposes richer features as the fix for a
  false-positive rate.
- **Calibration for anyone proposing runtime exploit detection in place of fixing the
  recognizer.** Hi-Res sits at the strong end of what such a monitor can see — complete
  object-granular kernel memory access with allocation site and call stack — and it still
  costs up to 98% on syscall-dense workloads, was validated against five exploits and
  eighteen workloads, and concedes mimicry. The two numbers to demand of any such proposal
  are the benign false-positive rate measured on production traffic and the overhead on
  the workload's actual syscall profile.

## Specific

Essentially all of the mechanism, and all of the results:

- Memorizer lineage, KASAN-based compile-time instrumentation, the three-level
  byte-granular address-to-object hash table, page-table decoupling of kernel text, the
  jump-label API conflict, the buddy-plus-slab allocator, syscall index as a feature.
- The five exploits (CVE-2022-0185, CVE-2022-0847, CVE-2022-2639, CVE-2021-3490,
  CVE-2021-31440), the eighteen normal workloads, and every number in Tables 2 through 7.
- Weighted-Jaccard-with-IDF as the similarity metric and |N \ O| / |N| as the anomaly
  score are ordinary choices reported here, not results.
- The kernel setting itself: the whole approach requires source and compile-time
  instrumentation of the protected code, which is available for a monolithic open-source
  kernel and generally not for the components a langsec audit looks at.

## Audit actions

Few, and all conditional on the target being a runtime monitor rather than a parser:

- **If the target is an EDR-style or in-kernel runtime monitor, ask for two numbers before
  anything else:** the benign false-positive rate measured on the deployment's own
  traffic, and the overhead measured on the deployment's own workload mix. Hi-Res's zero
  false positives come from 23 and 95 trials respectively, which is a very wide confidence
  interval around zero, and its overhead is negligible on memory-bound work and
  catastrophic on syscall-dense work — so a single "overhead" figure quoted without the
  workload is meaningless.
- **Ask what the monitor cannot see, and get the list from its instrumentation rather than
  its documentation.** Here the blind spots follow mechanically from implementation
  choices: accesses KASAN does not instrument, ordering (only frequency is kept),
  interrupt context, page allocation, early-boot objects. Every trace-based monitor has
  such a list and it is derivable the same way.
- **When a project offers runtime detection as the answer to a recognizer finding, say
  what it does and does not replace.** A detector reduces nothing about the input language
  reaching the vulnerable code; it adds a second component that must agree with the first
  about what constitutes malice, plus its own attack surface — and here, a custom syscall
  requiring no capability.

## Rules

Rule 2 only in the negative sense that a detector is not a recognizer: Hi-Res observes
what the kernel does with input rather than deciding whether the input belongs to a
language, so it can report that something went wrong but cannot prevent processing before
recognition. Rule 1 is untouched — nothing here weakens any input language or any
recognizer. The paper's abstract and the deck invoke weird machines as motivation, but the
work does not characterize one: no instructions, state, primitives, bound or observables
are identified, which is exactly the checklist `weird-machines.md` requires before the
term earns its place in a report.

## Limits

- **Five exploits, eighteen normal workloads.** Every accuracy claim rests on that. The
  signature detector's confusion matrix is 95 trials; the anomaly detector's is 23. "No
  false positives" over 90 and 18 negative trials bounds the false-positive rate very
  loosely, and no confidence interval is given.
- **The anomaly detector was tested on the workloads it was trained from.** Section 5.3
  states the detector "is driven by a single normal profile" and is then tested by
  "running the 18 normal workloads which it was built from and the 5 exploits." The
  per-syscall analysis does hold out one trial of each normal workload, but the
  prototype's Table 4 is not an out-of-distribution result, and no unseen benign workload
  is evaluated anywhere.
- **The exploits are known, public, and were used to build the signatures.** The
  signature-based results are by construction a test of matching, not of generalization;
  the paper offers no evidence a signature transfers to a variant of the same exploit.
- **Mimicry is conceded and not evaluated.** Footnote 2 states the bypass in one line, and
  no evasion experiment appears. The threat model also assumes every trusted process is
  benign and free of vulnerabilities, which removes the obvious evasion route from scope.
- **Overhead is prohibitive for the interesting workloads.** Apache at 1,022–1,654
  requests/second against a vanilla 35,687, PostgreSQL at 183–202 TPS against 493, and up
  to 98% degradation on network- and disk-intensive work. The authors' framing — "not
  terrible overhead" in the deck — is not supported by their own Table 7 for anything
  syscall-dense.
- **Object tracing defeats the paper's own optimization.** Page-table decoupling is close
  to vanilla in isolation, but once object tracing is on, decoupling and the "if" check
  perform the same, because the interval-tree shadow dominates. The mechanism contribution
  is real but its benefit does not survive the workload it exists for.
- **The prototype is unsound as a deployed system in named ways.** The jump-label / static
  key API is disabled outright, which the authors call something to fix by hooking the
  livepatch API instead. Memorizer's monotonically growing memory footprint is described
  as eventually panicking the kernel; Hi-Res improves the allocator but reports 638 MB of
  new objects after a single LMbench run, and gives no steady-state or long-running
  figure.
- **Nothing is measured about real attacks in the wild.** No base rate, no deployment, no
  live traffic, no comparison against any existing detector, and no evaluation of
  detection latency or of what the policy does after it decides.
- **Section 7 is future work and reads as such** — an optimization algorithm to hit a
  performance budget, CWE classifiers, rootkit models, guided fuzzing, and formalizing the
  model as a type system are all proposed, none done. The "behavioral grammar" language is
  aspiration, not result; a broken cross-reference ("Section ??") sits where the overhead
  discussion should be.
- **Scope is a monolithic open-source kernel that can be recompiled with
  instrumentation.** Nothing here applies to a component that cannot be rebuilt, and the
  technique is not demonstrated on anything but Linux 5.10.

## Existing coverage

- `filters-and-detectors.md` already carries every general lesson this paper could supply,
  and carries it better calibrated: that a detector's claim must be stated precisely
  because "overselling it is how this work loses its budget"; that the benign rejection
  rate must be measured on the project's own traffic rather than assumed; that a rule with
  a false positive cost is an availability decision and must be reported as one; that the
  honest framing of a filter's value is Rule 1 — it reduces the input language reaching
  the consumer — and holds independently of any detection rate. Hi-Res supplies neither a
  base rate on real traffic nor a language-reduction argument, so it does not strengthen
  that file.
- `shotgun-parsers.md` states the decisive result directly: a monitor placed in front of a
  vulnerable target to catch exploits "requires the monitor and the target to compute
  equivalently — which trades an undecidable input-validation problem for an undecidable
  equivalence problem, and adds the monitor's own bugs. That is the IDS lesson." Hi-Res is
  an instance of the pattern that passage warns against, and its own mimicry footnote
  agrees.
- `weird-machines.md` uses the term with the three-ingredient test and an explicit
  calibration warning against stretching it. The deck's "runtime language over memory use"
  and "behavioral grammars" are the kind of usage that warning exists to prevent, and the
  corpus should not adopt that vocabulary.
- **Verdict: this does not clear the bar.** It changes no audit action for input-handling
  code. At most it is a calibration data point — the strongest available observation
  granularity, still costing up to 98% on syscall-dense workloads and validated on five
  exploits — usable in one clause where `filters-and-detectors.md` or `shotgun-parsers.md`
  already argues that runtime monitoring does not substitute for a recognizer. Anything
  more would be padding, and the file it would pad is one of the two that most needs to
  stay worth loading.
