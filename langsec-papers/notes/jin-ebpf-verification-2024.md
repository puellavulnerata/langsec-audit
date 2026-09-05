# jin-ebpf-verification-2024

## What it is

A DARPA V-SPELLS research report from Trusted Science & Technology on two loosely joined
pieces of in-progress work. The first is a prototype eBPF verifier that runs sound
abstract interpretation first and precise symbolic execution second. PREVAIL converts eBPF
bytecode to its own instructions, instruments assertion checks into the control-flow
graph, and analyses the result over the zone domain in the Crab framework; a new mediator
tool, `prevail2radius`, replays those assertions into Radare2's ESIL as extra conditional
branches to designated failure addresses; Radius2 with the Boolector SMT solver then
explores only the paths PREVAIL flagged, either disproving the violation or producing a
concrete input that triggers it. The second piece, in an appendix, is a design for
user-space-eBPF runtime monitoring: `uprobe`/`uretprobe` hooks on libc functions write
observations into eBPF maps and a plugin daemon analyses them for heap corruption,
deadlock, information-flow policy and signal handling. Neither part is evaluated; the
paper reports two worked examples and a screenshot.

## Claims and figures

- The motivation is stated as a filter problem, not a proof problem (Section I): the
  in-kernel verifier "became a major barrier for developers due to its manifested
  limitations, such as high rate of false positives, lack of both soundness and
  completeness, as well as poor scalability."
- The deployed gate is unsound (Section II-A): the Linux verifier is implicitly
  abstract-interpretation-based and "the Linux eBPF verifier's heuristics-analysis is
  inherently unsound and may also introduce false negatives," citing Vishwanathan et al.,
  CAV 2023. It rejects safe programs *and* accepts unsafe ones.
- Table 1 (Section II-A) is the whole design argument in four cells: abstract
  interpretation is fast with guaranteed termination but has unavoidable false positives;
  symbolic execution has no false positives or negatives but is slow and may not
  terminate.
- What makes eBPF checkable at all is that its language was deliberately restricted
  (Section II-A and deck): a register-based 64-bit VM with no floating point, a 4,096-
  instruction limit per program (programs may be tail-chained), a 512-byte stack, 11
  64-bit registers (9 general, a read-only stack pointer, an implicit PC), about 100
  instructions in 8 classes, no heap, single-threaded, and no direct access to kernel
  memory or APIs — helper functions only.
- Figure 3 is the false-positive mechanism in five instructions: `r1 = r2; if r1 >= 8 goto
  out; r0 += r2; *(u8 *)(r0) = 0`. A non-relational interval domain does not carry the
  relation `r1 = r2`, so after the branch `r1` narrows to [0,7] while `r2` stays [0,
  U64_MAX], and the store is falsely reported out of bounds. Relational domains such as
  zone reduce this class but over-approximation still produces false positives. The
  symbolic stage recovers the path condition `r1 = r2 ∈ [0,7]` and discharges it.
- The deck's Example #2 (absent from the paper) is the loop case: `r1 += 0x1; if r1 !=
  0x28 goto LBB0_1`. PREVAIL falsely reports an infinite loop because its invariants are
  over-approximated; a ghost variable is the sound fix and the deck calls ghost variables
  "expensive and hard to deal with." Loops have been permitted in eBPF since Linux 5.3,
  and are what makes plain symbolic execution non-terminating.
- Instrumentation changes the instruction stream (Section III-B): the original fixed
  64-bit eBPF instructions become variable-length ESIL, and a single PREVAIL assertion
  becomes several instructions — a stack-access assertion becomes four, two `mov`s to
  temporaries and two conditional branches for the lower and upper bound.
- The failure encoding is an address range (Figure 5, Section III-B): the prototype
  reserves a low region for assertion-failure program counters, so "PC reached the failure
  range" is the machine-checkable statement of "a security violation is reachable." The
  paper says the initial 1K is reserved; the deck's memory map says 0–511 is the
  symbolic-valued stack and 512–1535 the assertion failures. The two do not agree and
  neither is presented as authoritative.
- Input modelling comes from the type metadata (Section III-B): the prototype parses BPF
  Type Format to build virtual memory in the data range and assigns symbolic values to
  addresses with primitive types; a register in `r1`–`r5` that is not a BTF pointer gets a
  symbolic value directly.
- The one end-to-end result (Section III-C, Figures 7 and 8): PREVAIL's own `ctxoffset.o`
  example overflows at `r1 += 0x8` when `r1 > U64_MAX − 8`, and the prototype produces the
  witness `a = U64_MAX − 7`. The stated value of the symbolic stage is exactly this — the
  concrete inputs "are essential to create effective exploits or to generate efficient
  security patches."
- An admission (Section III-C): the prototype "ignores some PREVAIL assertions. Most of
  the ignored assertions pertain to type checking, which should not cause false
  positives." Covering every instrumented assertion is future work.
- Appendix A: context switching between kernel and user space dominates eBPF runtime
  overhead, which is why the runtime work targets user-space eBPF (rbpf, ubpf, bpftime).
  The claim made for it is that "the user-space eBPF architecture provides the same
  security guarantees as the in-kernel eBPF does," on the basis that bpftime uses PREVAIL
  as its verifier. User-space eBPF can hook only libcalls, via `uprobe`/`uretprobe`.
- Appendix B, Table 2 and Figure 11: hooks on `malloc`/`free` collect caller pid and tid,
  allocation size and address; extra headers and canary tails on heap regions detect heap
  leaks and overflows; `free()` is delayed into a FIFO queue of canary-filled regions to
  detect use-after-free, following DoubleTake.
- Appendix B, Table 3 and Figure 12: hooks on `mtx_init`, `mtx_destroy`, `mtx_lock`,
  `mtx_unlock` build a lock-allocation graph (`t → m` thread waiting, `m → t` mutex held),
  which collapses to a wait-for graph whose cycles are deadlocks; frequent contention on
  one mutex is offered as a live-lock signal.
- Appendix B, Table 4 and Figure 13: hooks on `open`, `close`, `socket`, `sendto`,
  `sendmsg`, `recv`, `recvmsg`, `shutdown` collect file paths with security levels and
  socket protocols and addresses, and policy is *enforced* by calling
  `bpf_override_return()` — the worked policy is that a process which has opened a
  classified file has its subsequent network operations dropped.
- Appendix B, Table 5: a hook on `sigvec` collects signal number, context and stack traces
  via `bpf_get_stack()`, running before the target's own handler.
- The deck maps the monitoring examples to CWEs — double-free 415, multiple release 1341,
  heap leak 244, use-after-free 416, heap overflow 122, deadlock 833, resource starvation
  400, livelock 667 — and records the hooking limitation the paper omits: probes attach to
  "almost any kernel/user-space routine (but not on in-lines or function-like macros)."
- The assurance argument for the monitor is one sentence (Appendix B): "The security
  guarantee of eBPF ensures that these eBPF hooks do not decrease the security of target
  programs."

## Generalizes

**A bytecode verifier is a filter, and its accepted language is the audit object.** The
eBPF verifier decides which programs the JIT and VM may run; it is a recognizer standing
in front of a consumer, and everything in `filters-and-detectors.md` applies to it
unchanged. The cited unsoundness result is the filter/consumer accept-set gap in one of
the most widely deployed gates in existence: the verifier accepts programs whose execution
is not safe. When a codebase submits input to a checker before handing it to an executor —
bytecode, a policy, a query plan, a shader, a WASM module — the pair is the thing to
audit, not the checker alone.

**A constrained execution language is a Rule 1 decision, and every feature added to it is
a Rule 1 regression that has to be paid for in the checker.** eBPF is the rare case where
the designers weakened the language deliberately so a decidable safety check would exist:
no floats, no heap, bounded instructions, bounded stack, no unbounded loops. Then bounded
loops arrived in 5.3, then function calls, and the paper is the bill. The auditable form
is a question to ask whenever someone proposes extending a restricted language: what does
the current checker decide, and can it still decide it after the extension? A capability
added to a sandboxed language is not free even when the sandbox holds.

**Which direction an analysis approximates decides what its verdict means, and the two
directions compose.** Abstract interpretation over-approximates: no false negatives, so
its silence is a sound absence claim and its complaints are not a bug list. Symbolic
execution is exact but may not terminate. The composition in this paper is worth carrying
as a recommendation — use the over-approximating analysis to discharge most paths and to
bound the residue, then spend the precise, non-terminating method only on the residue. The
size of the residue is then the cost estimate, and the report can say what each half
supports.

**An analyzer complaint without a witness input is not a finding.** The paper's stated
payoff for the symbolic stage is that it returns the concrete value reaching the
violation. The same standard belongs in the other direction: where a project's static
analysis output is cited as evidence of a defect, ask which entries carry a reproducing
input and which are possibilities the abstraction could not rule out.

**Instrumenting a program to check it means the checked object is not the deployed
object.** `prevail2radius` rewrites fixed-width instructions into variable-length ones and
expands one assertion into several. Whatever is proved is proved about that expansion, and
nothing in the paper connects the expansion's semantics to the bytecode's. This is the
"which artifact is deployed?" question in a new place.

**Enforcement placed at a library boundary is not a chokepoint.** The access-control
example hooks libc `open` and `socket` and overrides their return values. A direct
syscall, a statically linked binary, a different libc, or an inlined call all miss the
hook — and the deck concedes that probes cannot attach to inlines or function-like macros
at all. A policy gate is only a gate if every path crosses it; the audit action is to
enumerate the paths to the resource and check that the hook set covers them, rather than
to check that the hook set covers the API.

**A monitor whose assurance rests on the checker it is meant to compensate for has a
circular argument.** The paper's first half establishes that the eBPF verifier is unsound;
its second half grounds the safety of injecting eBPF hooks into a target process in "the
security guarantee of eBPF." Naming this shape is generally useful: when a defensive
component is justified by a property of the mechanism it runs on, check whether the same
document elsewhere qualifies that property.

**A monitor that changes what it observes is a modification, not an observation.** Adding
headers and canary tails to heap regions and delaying `free()` into a FIFO changes the
allocator's layout, timing and memory footprint. It may be the right trade, but it is a
change to the program under protection and the report should say so rather than counting
it as passive monitoring.

## Specific

The eBPF VM's parameters — 4,096 instructions, 512-byte stack, 11 registers, no floats, no
heap, helper-function-only kernel access — are what make total analysis feasible here and
transfer to nothing else. So do the toolchain names and their couplings: PREVAIL, Crab,
the zone domain, Radius2, Radare2, ESIL, r2Pipe, Boolector, Z3, BTF, and the specific
memory map. `ctxoffset.o` is one example from one test suite. The CWE list, the libc hook
tables, the wait-for-graph deadlock construction and `bpf_override_return()` are eBPF
plumbing. The kernel-versus-user-space eBPF performance argument is an eBPF deployment
question.

## Audit actions

- Where untrusted code or data passes a checker before an executor consumes it, audit the
  pair. Ask what the checker's accepted language is, what the executor's is, and where
  they differ; a soundness gap in the checker is a bypass, a completeness gap is an
  availability cost that gets the checker weakened.
- Ask whether the checker's false-positive rate is known and who pays it. A gate that
  developers experience as a barrier is a gate under pressure to be loosened, and that
  pressure is a security fact about the system.
- For each static-analysis result offered as evidence, ask whether it carries a
  reproducing input. Separate "proved reachable, here is the value" from "the abstraction
  could not rule it out."
- For each clean result offered as assurance, ask which direction the analysis
  approximates. Only an over-approximating analysis supports an absence claim, and only
  over the property it actually models.
- Where a restricted language is being extended — a new opcode, loops, indirect calls,
  dynamic allocation — ask what the existing checker decides today and whether it still
  decides it afterwards. Report the extension against the checker, not on its own.
- Where analysis is performed on an instrumented or translated form, ask what connects
  that form to the deployed one.
- Where a policy is enforced by hooking an API, enumerate the other paths to the resource:
  direct syscalls, static linking, alternate libraries, inlined or macro-expanded calls.
  Report the enforcement point as bypassable unless every path crosses it.
- Where a defensive component's safety argument cites a property of its execution
  substrate, check whether that property is qualified elsewhere in the same system.
- Where a monitor adds metadata, delays deallocation, or otherwise alters the observed
  program, record it as a modification with its own failure modes.

## Rules

**Rule 1** is the paper's real subject even though it never says so: eBPF is an input
language deliberately weakened until a recognizer for its safety property could exist, and
the verifier's difficulties track the language's climb back up the ladder. **Rule 2** —
the verifier is a full-recognition gate: the whole program is accepted or rejected before
any of it is JIT-compiled or run, which is the design done right. **Rule 3** — the
verifier and the VM must agree about which programs are safe, and the cited unsoundness is
exactly that disagreement; a second instance is the in-kernel verifier beside PREVAIL in
bpftime, two recognizers for one language with no argument that they accept the same set.

## Limits

- A research report on work in progress. No evaluation: no benchmark suite, no timing, no
  false-positive rate measured before or after, no comparison against PREVAIL alone or
  against the in-kernel verifier, no corpus of programs, no bug found in anything real.
- Two examples in total: the constructed five-instruction snippet in Figure 3 and
  PREVAIL's own `ctxoffset.o`.
- The prototype skips some PREVAIL assertions, mostly type checks, by the authors' own
  statement.
- Soundness of the combined pipeline is asserted by inheritance — PREVAIL is sound,
  therefore the pipeline is. Nothing establishes that the Crab-IR-to-ESIL translation
  preserves semantics, and an unsound translation would break the inheritance in both
  directions.
- Non-termination is deferred rather than solved. The deck's answer for loops is to
  symbolically execute them while checking concrete states against a specification; no
  termination argument is given.
- The unsoundness of the Linux verifier is cited from Vishwanathan et al., not measured
  here.
- The runtime-protection half is a design sketch. No implementation is reported as
  complete, no overhead measured, no detection or false-alarm rate given, and the
  verification server, plugins and web front end are all described in the future tense.
- Out of scope entirely: eBPF map semantics as an attack surface, helper-function
  behaviour, JIT correctness, and what happens when two eBPF programs attached to the same
  process interact.

## Existing coverage

- `filters-and-detectors.md` is the closest home: it already has the two-accept-set
  relation, fail-closed, format dispatch as part of the filter, and the filter as the most
  exposed component. It does not have a checker-in-front-of-an-executor instance, and the
  eBPF verifier is the largest deployed one.
- `grammar-inference.md`'s "Which direction the approximation runs" already names abstract
  interpretation as the over-approximating side and states what each direction supports.
  This paper is a worked instance and adds the composition of the two directions.
- `reporting.md` already requires every finding to be anchored to a concrete input and to
  record which property a verification claim covers over which abstraction. The
  witness-input point needs no new prose, only an instance.
- `parser-combinators.md` has "'Verified' is a scoped claim; find the scope" with its four
  questions, including "which artifact is deployed?" — the instrumented-form question is
  that question in a new setting.
- `weird-machines.md` has "Verification is not immunity" and Vanegue's program-proof
  aliasing, which is the stronger and more general version of the gap this paper works
  inside; it also already says a proof of termination is a proof of termination and
  nothing else.
- `differentials.md` and `shotgun-parsers.md` both carry "do not fix a differential with a
  monitor," which is the argument the runtime-protection half runs into.
- SKILL.md Step 3 already says authentication is not recognition and layer boundaries are
  not filters; the libc-hook enforcement point is the same fact about an API boundary.
- Nothing in the tree covers: a restricted execution language as a designed-weak input
  language whose extensions are Rule 1 regressions; a defensive component justified by a
  substrate guarantee the same work shows to be unsound; or a monitor that alters the
  program it observes.
