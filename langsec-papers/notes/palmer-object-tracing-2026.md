# palmer-object-tracing-2026

## What it is

Imani Palmer, Edmond Rogers and Rob Adams (Information Trust Institute, UIUC), LangSec
2026, DARPA HARDEN. A method-and-framing paper arguing that low-level interfaces — kernel
allocators, drivers, runtimes, systems libraries — are recognizers whose accepted language
is not carried by bytes at all, but by the state, identity and lifetime of runtime
objects. The proposal is to reconstruct execution as one history per object over a
three-symbol alphabet Σ = {alloc, access, free}, treat each history as a word, and call
the set of histories the implementation admits in practice the *realized interface
language* L_I. A history admitted by L_I that should not belong to the interface's
intended object language is a recognition error. Instrumentation is Memorizer 2.0 LTS, a
tracing infrastructure inside the Linux kernel: hooks in the SLUB allocator
(`slab_post_alloc_hook`, `slab_free_hook`) and the page-level paths in `page_alloc.c` for
allocation and destruction; KASAN's `__asan_load*` and `__asan_store*` compiler
instrumentation plus shadow-memory mappings to attribute each dereference to an allocated
object; global atomic counters for ordering; traces exported through debugfs. Evaluation
is two Linux kernel CVEs, 2024-57947 and 2024-41010, read through the model.

## Claims and figures

- **The model** (Section III-A). Definition 1, an object history h_o = ⟨e1..en⟩ over Σ,
  ordered by execution time. Definition 2, the realized interface language L_I ⊆ Σ*, the
  set of object-event sequences accepted in practice. Definition 3, a recognition error is
  an observed history in L_I that should not be in the intended object language. Under
  this reading use-after-free is acceptance of a history with an event after a terminal
  one, and double-free is acceptance of a history containing an invalid repeated
  destruction.
- **The motivating word** (Section III-B): the intended language is `alloc → access* →
  free` and the forbidden word is `alloc → free → access`. The paper's point is that at
  the call level the final access looks well formed — right interface shape, an object
  that was once valid — and only at the object level is it an over-acceptance.
- **Object identity is the storage region, not the pointer** (Section III-E). Accesses
  reached through registers, pointer arithmetic or aliases resolve to the same object, so
  the analysis is insensitive to how an address was computed. The stated cost is that the
  alphabet does not distinguish reads from writes and assigns no source-level labels —
  initialization, validation, handoff, teardown are all just `access`.
- **Trace record fields** (Section IV-A-3): `alloc_ip`, `pid`, `access_ip`, `obj_va_ptr`,
  `size`, `alloc_index`, `free_index`, `free_ip`, `alloc_type`, `command`, `slabname`. The
  worked example is a 256-byte `kmalloc-256` object allocated by `sshd`, `alloc_index`
  10045, `free_index` 10089, with a later access whose position falls beyond the free
  index — a `free → access` suffix.
- **Ordering** (Section IV-A-2) is by global atomic counters recorded as `alloc_index` and
  `free_index`, in one of two modes: serial mode, a strictly increasing counter
  incremented per allocation; or time mode, the kernel's `jiffies` counter.
- **Comparable objects** (Section V-D) are objects sharing allocation site (`alloc_ip`),
  allocator or slab class, command or process context, and where appropriate size. Within
  such a class the dominant recurring history is the empirical baseline, and sharply
  diverging histories are the candidates. The paper is explicit that this is a proxy used
  because no formal grammar of the interface exists in advance.
- **Four analytic categories** (Sections V-E through V-H): over-acceptance; invalid
  continuation past a terminal state; abnormal lifetime structure, whose significance is
  stated as comparative rather than absolute; and state confusion through
  indistinguishable histories, where the recognizer stops separating "already destroyed"
  from "still live".
- **CVE-2024-57947** (Section VI-B). The live allocation footprint over serial time has
  three phases: low-activity and bursty from 0 to 1.6×10⁶, a sharp transition at about
  1.6-1.7×10⁶, then a dense high-variance steady state from about 1.7×10⁶ to 2.2×10⁶
  before teardown. Fragmentation summary over the same workload: 757,467 allocations,
  1,604,278,616 bytes total, average allocation size 2117.95 bytes, size coefficient of
  variation 28.9070, duration coefficient of variation 14.5342, average lifetime 2247.41
  time units. The paper reads this as *structural* over-acceptance — no single forbidden
  event, but a regime in which the population of accepted histories changes shape.
- **CVE-2024-41010** (Section VI-C): 233 double-frees detected, appearing across multiple
  processes including `systemd-udevd` and `systemd-journal`. Read as a direct
  terminal-state violation: the recognizer collapses "already destroyed" and "eligible to
  destroy".
- **The cross-case claim** (Section VI-D) is that the same per-object representation
  exposes two analytically distinct shapes of over-acceptance — the sharp one, a forbidden
  word with a witness, and the diffuse one, a change in the distribution of accepted
  words.
- The paper states its own genre plainly (Sections VI, VI-F): case studies rather than a
  benchmark, "not proposing a classifier for memory bugs", analytical rather than
  exhaustive.

## Generalizes

The central framing — an object's create/use/destroy lifecycle is a session language, and
use-after-free is over-acceptance in it — is already the corpus's position. What the paper
adds beyond restating it:

- **The unit of analysis is the per-object history, not the operation.** The audit
  question becomes "what word did this interface accept for this object", which has a
  witness, rather than "is this pointer valid here", which does not. A double-free count
  reported as one fact about the recognizer ("termination is not final") is a better
  finding than the same count reported as N defects.
- **State the alphabet, and state what it cannot distinguish, before drawing
  conclusions.** Palmer's three symbols carry no read/write split and no semantic labels,
  so every conclusion the method can support is about lifecycle shape and nothing else.
  That discipline transfers to any dynamic-analysis recommendation an audit makes, and it
  is the scoping sentence such recommendations usually lack.
- **Where no intended lifecycle is written down, group by provenance and let the dominant
  history stand in for the specification.** Allocation site, allocator class and process
  context are the grouping keys; an anomaly is only an anomaly relative to comparable
  objects. This is corpus mining, and it inherits corpus mining's direction: an
  under-approximation whose deviations are candidates, not findings.
- **Two shapes of over-acceptance, only one of which has a witness.** The sharp shape is a
  forbidden word and can be reported as a finding. The diffuse shape is a claim about a
  distribution over one workload and needs a baseline run before it is worth anything. A
  report that does not distinguish them is overstating half of what it says.

## Specific

Memorizer 2.0 LTS, the SLUB hook names, KASAN's `__asan_load*`/`__asan_store*` and its
shadow memory, `jiffies`, the debugfs export, and `slabname` are Linux-kernel plumbing and
require a kernel you can rebuild and instrument. `alloc_index` and `free_index` are global
counters meaningful only within a single traced execution, so they give no cross-run
comparability. The dispersion statistics and phase boundaries belong to those two
workloads on that instrumented kernel.

## Audit actions

- For any API with a create/use/destroy shape, write the intended object language as an
  expression over its operations before reading the code — `alloc → access* → free` is the
  smallest such language and most real objects have more states — then build the (state,
  operation) matrix Step 4 already requires for a protocol.
- Ask which operations are terminal and whether the implementation makes termination
  final: after the terminal operation, is the handle poisoned, the slot cleared, a
  generation counter bumped, or is it only convention that nobody calls again?
  "Termination is not final" is the wording; a double-free is the evidence.
- Where the codebase already runs a sanitizer, allocator hook or tracer, ask for the
  per-object histories rather than the fault reports. The fault report says a bug
  happened; the history says which word the interface accepted, and that is the finding.
- Group by allocation site and allocator class before comparing lifetimes. An unusual
  lifetime is only unusual against comparable objects.
- Where no lifecycle is written down for an object that crosses a trust boundary, that is
  the session-level form of finding #1 — the same finding Step 4 asks for, applied to an
  object rather than a connection.
- Do not report dispersion statistics as a defect. A size coefficient of variation of 28.9
  or a duration coefficient of variation of 14.5 describes a workload; without a
  non-vulnerable run of the same workload it supports no comparison.

## Rules

Rule 2, at the session level: the object lifecycle is a session language, and the
accept-or-reject decision on the operation has to complete before the operation is
performed. Rule 3 only indirectly — intended versus realized object language is the
specification-against-implementation gap, not two peers disagreeing.

## Limits

- Two case studies, both Linux kernel CVEs, with no detection rate, no false-positive
  rate, no comparison against running KASAN alone, and no claim that the method found
  anything previously unknown. The paper says it is analytical rather than exhaustive and
  is not proposing a classifier.
- The alphabet does not distinguish reads from writes and carries no semantic labels, so
  ownership transfer, initialization phase and interface protocol state are not
  recoverable. Section VI-F says so.
- CVE-2024-57947 produces no forbidden word at all. Its evidence is aggregate dispersion
  and a phase transition — a claim about a workload rather than a witness for a
  recognition error. The paper is candid that the value there is signals and candidates.
- "Abnormal lifetime structure" has no threshold and no base rate. The paper states its
  significance is comparative rather than absolute, which means it cannot be reported as a
  finding on its own.
- The trace-derived L_I is an under-approximation from the executions that were run, so
  the absence of a forbidden word proves nothing about the interface.
- Requires a rebuildable kernel with KASAN and custom allocator hooks. No overhead figure
  is reported, and no artifact or code link is given.
- The CVE case studies do not describe the vulnerable subsystem, the trigger, or the
  mechanism — only the trace statistics. Section VI contains a sentence about what the
  case-study sections "should therefore describe", which reads as unfinished drafting.

## Existing coverage

- `session-languages.md` already states the paper's central claim in one line —
  "Use-after-free is a session-language violation with better branding" — and names "an
  object with an initialize/use/destroy lifecycle" among the interfaces that have a
  session language. SKILL.md Step 4 already generalizes session languages to object
  lifecycles. The framing is not new to the corpus; what could be added there is the
  terminal-state finality question and the object-history-as-word unit.
- `grammar-inference.md` is where a trace-derived accept-set belongs: corpus mining yields
  an under-approximation, safe for enforcement and unusable as a specification, and "Which
  direction the approximation runs" is the section that governs how L_I may be cited.
- `filters-and-detectors.md` has the base-rate discipline that the abnormal-lifetime
  signal is missing.
- `c-idioms.md` asks the free-and-reuse and cleanup-path questions in ordinary code-review
  terms; `trust-chains.md` notes instrumentation answering the aliasing question; neither
  frames either as recognition.
- `yang-hi-res-2025` in `notes/` is the closest neighbour and the paper's own reference
  [11]: the same in-kernel, access-to-object lifting, taken further (read/write and
  syscall context retained) and aimed at exploit detection rather than at recovering an
  interface language. Read that note before placing anything from this one, because the
  instrumentation story overlaps almost entirely. `yang-object-encapsulation-2023` is the
  neighbouring object-graph work from the same research line, and all three cite the same
  Roessler kernel-tracing paper.
- Nothing in `references/` mentions KASAN, allocator instrumentation, object identity, or
  double-free.
