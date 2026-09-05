# torrey-walther-hardware-2017

## What it is
A four-page research report from Torrey, Bridgman and Tuzel (Assured Information Security)
on Ristretto, a compiler-and-runtime toolchain meant to strip computational power out of
ordinary C/C++ programs without rewriting them. An LLVM pass marks every function that
provably halts — no looping construct, or only loops in the Walther recursion class. At
runtime, when such a region is reached, the JIT hoists the loop into an anonymous function
in a temporary module, computes a narrower iteration bound from the live induction
variable, and unrolls it; Intel Processor Trace then watches the unrolled region and kills
the process on any branch to a lower address. The intended effect is that an attacker who
reaches a protected region is confined to forward-only execution regardless of how they
got there — return-oriented programming, stack overflow, or wholesale code injection. This
is the third paper in the authors' line after Crema (`torrey-crema-2015`) and Moka
(`torrey-moka-2016`), and it is explicitly preliminary: the system is described in the
future tense and no end-to-end evaluation exists. Two measurements stand in for one: a ROP
chain search constrained to ascending gadget order, and Intel PT tracing overhead on a
CPU-bound loop.

## Claims and figures
- **The Moka base rate, restated in Section II-A from the authors' 2016 report:** only
  **11.2% of loops in the Linux 4.4 x86 kernel were not provably terminating**, and those
  cluster in event-dispatch, UI and scheduling loops. A footnote records that the count
  includes every scheduler though only one is active. The authors expect application code
  to contain fewer such loops still, and take this as evidence that a restricted
  computational environment is broadly applicable rather than a niche.
- **Ropper study (Section IV-A-1).** Targets: statically linked libc and dynamically
  linked `mysqld` (200–245 MB depending on architecture) on Linux; Microsoft's `cmd.exe`
  and Cygwin's `bash.exe` on Windows. Attacks: `execve("/bin/sh")`, `mprotect`, and
  `VirtualProtect`. Each tested in 32- and 64-bit modes. Unrestricted, Ropper found at
  least one valid chain in **every** case. Modified to accept only chains whose gadgets
  appear in ascending memory order, it found **no chain for any attack × target ×
  architecture**.
- **Intel PT overhead (Table I).** 5.02% at 900,000,000 iterations (5.2523 s untraced,
  5.5164 s traced) and 4.81% at 1,800,000,000 (10.5108 s, 11.0167 s), ten runs each, on a
  π power-series loop deliberately written inefficiently. The loop was traced but not
  unrolled and backward branches were not blocked, so this measures tracing alone.
- **Stated weaknesses (Section IV-A-2).** The regions Ristretto cannot classify as
  Walther-recursive are the complex ones, "a likely vulnerable target due to their
  complexity," and once an attacker is inside one no checks apply at all. The authors' own
  adversarial test suite includes self-modifying code that alters loop semantics during
  execution and cross-modifying multithreaded code as designed bypasses. JIT unrolling of
  a loop with a very large bound — a timer loop is the named example — may make memory use
  or performance untenable, with a proposed partial fix of splitting the unrolled body and
  permitting a fixed number of backward branches.
- **The reduction is attack-class agnostic (Section III-C).** Because enforcement is on
  branch direction rather than on any exploit mechanism, the same power restriction
  applies to ROP, to stack overflow, and to code injection that rewrites the protected
  region outright. Returns to a caller at a lower address are accommodated by recording
  the expected return address when the trace starts.
- Loops marked for unrolling are frequently ones whose static bound is `MAX_INT` and which
  only become narrow with runtime values (Section III-A). The hoist into a separate
  anonymous module exists specifically to stop the JIT caching machine code compiled for
  one iteration count and reusing it when the bound differs (Section III-B).

## Generalizes
- **The base rate is the durable content.** If roughly one loop in nine in an operating
  system kernel needs power beyond provable termination, and those cluster in dispatch and
  scheduling, then an unbounded loop in input-handling code is anomalous rather than
  ordinary, and the burden of justification sits with the code. `c-idioms.md` already
  tells an auditor to look for the depth counter and treat its absence as the finding;
  this is the argument for why that is a finding rather than a preference, with a number
  behind it.
- **Termination is a per-function, mechanically checkable property, and the check is
  cheap.** `grammar-classification.md` already names termination as one of three parser
  properties worth reporting separately. A compiler pass that marks provably-halting
  functions turns that from an assertion into a measurement over a whole tree, and the
  complement — the functions it cannot prove — is a defensible audit priority list.
- **It classifies the recognizer's computational power, not the input language's.** SKILL
  Step 2 asks for both. Walther recursion is a usable name for the floor of the recognizer
  side: a function guaranteed to halt on *every* input, not only on the ones the format
  admits. That distinction matters because a parser's denial-of-service surface is the
  inputs outside the language, which is where hand-written recognizers stop being careful.
- **The inversion in the coverage is the more important generalization.** An automatic
  power restriction protects only the code it can prove things about, and the code it
  cannot prove things about is the code most likely to be exploitable. Any recommendation
  of the form "enable the analysis and protect what it can protect" inherits that
  inversion, and the report should state which side of it the parser falls on. This is the
  same shape as the taint tool whose sanitiser list is its own accept-set in
  `shotgun-parsers.md`.
- **A mitigation that kills the process is not a recognizer.** Ristretto's response to a
  backward branch is termination. The accepted language is exactly as wide afterwards as
  before; only the consequence class changed. That is worth saying whenever a project
  offers a runtime mitigation as the answer to a Step 2 or Step 3 finding.

## Specific
Everything about Ristretto as an artifact: the LLVM pass, the hoist-into-anonymous-module
mechanism, the JIT unroller, the Intel PT monitor thread and its Skylake-and-newer
hardware requirement, the synchronization function embedded at region boundaries, the
saved expected-return-address treatment of `ret`, and the 5% tracing overhead. The
forward-only ROP result is specific to gadget chaining as a technique and to Ropper as the
search tool; it is a statement about one attacker toolchain under one constraint, not
about exploitability. The Appendix A π loop and the Appendix B 64-bit libc chain are
illustrations, not data.

## Audit actions
- For every loop on the input path, ask what bounds its iteration count and whether that
  bound is a documented property of the format. The base rate says nearly all loops in
  real systems code can be bounded; the ones that cannot are the finding, and "it
  terminates because the input is well-formed" is not a bound, because malformed input is
  the case that matters.
- Where a compiler toolchain is available, get the list of functions on the input path
  that the compiler cannot prove terminate and use it as the priority order for reading
  code. It is cheaper than reading everything and it produces an ordering that survives
  review.
- When a project offers an automatic mitigation in answer to a parsing finding, ask what
  fraction of the input path it covers and where the uncovered part is. The expected
  answer — that the uncovered part is the complex parser — is itself the finding,
  restated.
- Ask whether the mitigation rejects the input or terminates the process. Only the first
  narrows the accepted language; the second leaves every differential and every downstream
  consequence of the missing recognizer in place, and converts memory corruption into
  denial of service.

## Rules
Rule 1 almost exclusively. The paper is an engineering argument that the computational
power a running program exposes is far above what its components need, that the excess can
be located function by function, and that removing it degrades an attacker's primitives
regardless of how they were obtained. Nothing bears on Rule 2 — Ristretto adds no
recognizer and acts only after a parse has already gone wrong — and nothing on Rule 3.

## Limits
- Explicitly a research report on work in progress. "As this is a research report on an
  on-going effort, the results are not complete." Section III describes the system in the
  future tense throughout; no end-to-end evaluation of Ristretto appears anywhere.
- The 11.2% figure is a static count of loops in the Linux 4.4 x86 kernel, from the
  authors' own prior work, inflated by counting every scheduler when only one runs. It is
  a count of loops, not of code on any input path; no parser or input-handling subsystem
  was measured separately, and no other codebase was measured at all. "Application code
  may have even fewer of such unbounded loops" is a stated expectation, not a result.
- The ROP result measures what one tool could find under one constraint, not what an
  attacker could construct. The paper concedes that JIT unrolling permits limited gadget
  reuse and that most gadgets come from libraries outside the protected function. No claim
  that forward-only execution is unexploitable is made, and none is supported.
- The 5% overhead is Intel PT tracing alone, on one CPU-bound loop, with no unrolling and
  no enforcement. It is a floor for the real cost, not an estimate of it. The case the
  authors flag as potentially untenable — large iteration counts — was not measured.
- Self-modifying code, cross-modifying multithreaded code, and any region whose loops
  cannot be classified are acknowledged bypasses in the authors' own test suite.
- The paper gives no definition of Walther recursion beyond "termination is provable," and
  its reference [10] is garbled: it attributes the title "Security applications of formal
  language theory" to C. Walther in *Artificial Intelligence* 70(1), 1994, which is the
  title of the Dartmouth technical report, not of Walther's work. Anything precise about
  the class has to come from elsewhere.

## Existing coverage
`grammar-classification.md` names termination alongside soundness and completeness as the
three parser properties worth reporting separately, calls a termination failure a denial
of service, and notes it is guaranteed only below the top rung — but offers no way to test
it and no base rate. `c-idioms.md`'s "Recursion and allocation" section asks for an
explicit depth counter and treats its absence as the finding, and SKILL Step 7's
"Resources sized by the input" says the safe form is a bound that is a documented property
of the format; the Moka number is the missing empirical support for both.
`context-sensitivity.md` mentions a PDF finding "found by failing to prove termination"
and the 500-line cost of proving it, which is the closest existing hook for termination as
a measured property. `shotgun-parsers.md` carries the structurally identical caveat that a
tool's verdict is bounded by its own configuration, and its "front it with a validating
recognizer" recipe has the reject-not-rewrite constraint, which is adjacent to but not the
same as the crash-versus-reject distinction. `weird-machines.md` uses the emergent-machine
framing but contains no material on ROP as a technique, on gadget chaining, or on
control-flow mitigations, and its calibration section deliberately sets the reporting bar
well below Turing-completeness. Grepping `references/` for Torrey, Crema, Moka, Ristretto,
LLVM, Intel PT, ROP, gadgets, ASLR or CFI returns nothing: the two earlier papers in this
line are in the corpus and in `index.tsv` but are cited nowhere in the skill.
