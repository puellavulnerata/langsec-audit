# dsilva-correctness-security-gap-2015

## What it is

D'Silva, Payer and Song name the *correctness-security gap*: a compiler optimization that
is formally sound with respect to a language's standard semantics, and correctly
implemented, can still delete or weaken a security property that the source code
implements. The paper does three things. It exhibits hand-constructed C examples in which
standard, formally verified optimizations — dead store elimination, function inlining,
code motion, common subexpression elimination, strength reduction, peephole optimization,
and undefined-behaviour based deletion — destroy a defence present in the source. It
restates compiler correctness as observational equivalence parameterized by an explicit
observation space, formalized as a two-player game between a security analyst and a
compiler writer. It then argues that the gap is caused by the *machine model* used in
correctness proofs and not by the proof technique, by replaying the same game against a
lower-level machine and getting the opposite verdict. Scope is C/C++ on GCC and LLVM.
There is no tool, no corpus, and no measurement of prevalence; Section VI is a research
programme.

## Claims and figures

- Three classes of security weakness introduced by sound optimizations (Section III):
  information leaks through persistent state, elimination of security-relevant code due to
  undefined behaviour, and introduction of side channels.
- **Persistent state** (Section III-A). Dead store elimination removes memory scrubbing;
  both `memset(pwd, 0, sizeof(pwd))` and an equivalent zeroing loop are eligible dead
  stores (Listing 1). The problem is catalogued as CWE-14 and CWE-733, and the authors
  cite GCC bugzilla and LKML threads as evidence that it is disputed rather than settled.
- Function inlining merges caller and callee stack frames, so a secret local to the
  audited callee lives for the caller's lifetime (Listing 2). The consequence the paper
  draws is the general one: where a developer uses function boundaries — and hence stack
  frames — to separate trust domains, inlining dissolves the boundary, because the
  compiler never agreed to respect it.
- Code motion can hoist `secret = 0xFBADC0DE` out of `if (priv)` and rewrite the guard as
  `if (!priv) secret = 0` (Listing 3), so the assignment that the check was protecting now
  happens unconditionally.
- **Undefined behaviour** (Section III-B). `int size = nrelems*sizeof(int); if (size <
  nrelems) exit(1);` — signed overflow is undefined, so the compiler may delete the
  overflow check (Listing 4). CVE-2009-1897 is named as an exploitable Linux kernel
  instance. GCC and Clang warn on some but not all undefined behaviour.
- **Side channels** (Section III-C). CSE collapses a deliberately balanced `else` branch
  from three multiply-adds to one multiply-add and a multiply (Listings 5–6); strength
  reduction turns one branch into a shift and constant-folds the other to a literal
  (Listings 7–8); peephole optimization does the same at instruction level. The summary
  claim: "If code is written with a specific timing cost model in mind, almost every
  optimization, and the three presented in particular, will destroy the timing guarantees
  in source code."
- The mitigations are argued to be inadequate rather than merely awkward (Section III
  preamble): `volatile` requires the developer to take an adversarial view of the
  compiler, is widely misunderstood, and is itself miscompiled (citing Eide and Regehr);
  `#pragma optimize("", off)` and inline assembly are coarse-grained and unportable;
  disabling optimization outright costs about 5x (Section I-B, figure cited from [38], not
  measured here), and the source-to-source side-channel countermeasure they cite carries
  about 5x time and 3x stack overhead (Section VII).
- **Correctness as observational equivalence** (Section IV). An observation space is a
  pair `(vis, obs)`; a compiler is correct iff `P` and `Comp(P)` are observationally
  equivalent under it. The load-bearing remark: "The choice of observation is typically
  left implicit in the literature, and we shall see that making it explicit is
  insightful."
- **Four defects of the source machine** (Section V-A), the C abstract machine with states
  `GEnv × Stack × Mem`. It is Harvard-shaped, separating control from data, while real
  machines are closer to von Neumann and the coexistence of code and data is what exploits
  use. It has an `undef` value that the real machine does not, so an uninitialized read
  returns whatever was in the register or memory. It makes *persistence assumptions* —
  that a deallocated block and a returned frame are gone — which the machine does not
  honour. And it abstracts away load/store detail and uses big-step semantics for
  expression evaluation, which is precisely what a timing argument needs.
- **The methodological result** (Section V-C). Replaying the observational-equivalence
  game for dead store elimination against the source machine gives the compiler writer a
  winning strategy, so DSE is sound. Replaying the same game against an assembler machine
  in which residual memory contents are observable gives the *analyst* a winning strategy.
  Their conclusion: "The gap between correctness and security is not due to a limitation
  of the proof technique used but due to the model used."
- The authors' own placement of the work relative to weird machines (Section I-A): "A
  compiler optimization that introduces a correctness-security gap is one that
  reintroduces into the runtime a gadget the developer presumes to have eliminated." They
  are careful that their abstract machines are *host* machines and are not weird machines.
- Proposed detection (Section VI-B), all unimplemented: run two abstract machines side by
  side, one fully optimizing and one interpreting the source, and compare memory snapshots
  taken at every transition between regions of different privilege, projected onto the
  attacker-visible state; static detectors would need a model of observational
  equivalence, a family of optimizations, and a model of optimization sites and trust
  boundaries. They state that it is generally undecidable whether a variable or
  computation is security-critical (Section VI-B-2), so detection must be heuristic —
  pattern matching on idioms, detecting security libraries, or pivoting from a "security
  seed" by data flow.
- Proposed language mechanisms (Section VI-C-1): scoped `secure` and `lockstep` keywords,
  the first forbidding transformations that change how data resides in memory, the second
  forbidding all optimization in a region.

## Generalizes

The transferable claim is about verification in general, not about compilers: **a proof of
equivalence is only as strong as the state its model represents, and every verification
result therefore carries an implicit observation space.** Anything outside that space is
unprotected, and the paper's own demonstration is that changing only the model, with the
proof technique held fixed, flips the verdict. That question — what does this proof
consider observable? — applies to a verified parser, a verified kernel, and any "we
generate the recognizer from the grammar" recommendation.

The second transferable claim is narrower and directly operational: a security property
that lives in the *absence* of state — a scrubbed key, two branches deliberately balanced,
a stack frame used as a trust boundary — is not expressible in the source language's
semantics, so nothing that preserves only those semantics will preserve it. It follows
that a check or a scrub found in the source is not evidence that it exists in the
artifact.

The undefined-behaviour class generalizes to any language with an optimizing compiler and
undefined constructs, which for the skill's purposes means C, C++, and Rust's `unsafe`.

## Specific

The particular optimizations, the CWE numbers, the C abstract machine, `volatile`,
`SecureZeroMemory`, `#pragma optimize`, and the x86 assembler machine are C/C++ and
compiled-native facts. Nothing in the paper transfers in this form to a bytecode or
interpreted setting; JITs raise a version of the same question, and the paper does not
treat it. The game-theoretic formalization is a framing device here, not a result an
auditor uses.

## Audit actions

- Treat any bounds, length or overflow check on the input path whose truth depends on
  undefined behaviour as **already deleted**, and settle it against the emitted code
  rather than the source. `c-idioms.md` already carries the parser-shaped instance (`p +
  len > end`); the general rule is the addition.
- Check the build for the flags that decide this: `-fwrapv` or `-fno-strict-overflow`,
  `-fno-strict-aliasing`, `-fno-delete-null-pointer-checks`, and whether UBSan or a
  STACK-style analysis runs anywhere. Their absence is a finding when the parser contains
  arithmetic-shaped checks.
- Where a recognizer or key-handling path zeroes a buffer, check that the zeroing
  survives: `explicit_bzero`, `memset_s`, `SecureZeroMemory`, a `volatile` function
  pointer to `memset`, or an assembly barrier. Grep for `memset(..., 0, ...)` immediately
  before a `return` or at the end of a scope — every hit is a candidate dead store.
- Add one calibration to the audit's own method. SKILL.md Step 3 already says never to
  assume a check exists because it would be sensible; this paper adds that a check you
  *found* may not survive compilation, and that the claim "validation happens here" is
  about the binary, not the file.
- When recommending a verified or generated recognizer, ask what the verification treats
  as observable. Proving the accepted language and memory safety says nothing about
  residual secrets, timing, or stack-frame lifetime. This is a fourth question for the
  list in `parser-combinators.md` under "'Verified' is a scoped claim".
- The cheap differential the paper suggests, reduced to something an auditor can ask for:
  build at `-O0` and at the shipping optimization level and compare whether the
  security-relevant code — the scrub, the overflow check — is present in both objects.

## Rules

Rule 2, at one remove, and this is where the material earns space: full recognition before
processing is a property of the program that runs, and the artifact an auditor reads is
not that program. The finding form is "the recognizer boundary you documented may not
exist in the binary". There is a secondary Rule 3 reading — the developer's semantics and
the compiler's are two components that must agree about what the program means — but the
paper's own framing is closer to `weird-machines.md`: the optimization reintroduces a
gadget the developer believed removed. Do not stretch this into Rule 1; nothing here is
about the input language's power.

## Limits

- **No measurement of anything.** No corpus, no prevalence, no count of affected programs.
  Every example is hand-constructed. The only real-world instances named are CWE-14,
  CWE-733, CVE-2009-1897, and mailing-list threads.
- **No tool and no evaluation.** Section VI is explicitly a proposed research programme.
  STACK is Wang et al.'s, cited as concurrent work.
- The 5x cost of disabling optimization, and the 5x/3x cost of the source-to-source
  side-channel countermeasure, are cited from other papers, not measured here.
- The paper assumes the optimizations are correctly implemented and says so; it is not
  about compiler bugs, and it does not claim any named compiler at any named version
  performs the transformation on the given listing. The claim is that the optimization
  class is *permitted* to, and that formal correctness does not forbid it. Reporting "GCC
  removes your memset" as a finding of this paper overstates it.
- Nothing here identifies which code is at risk. The paper never discusses input handling
  or parsers; the connection to a recognizer boundary is the auditor's to make and should
  be argued, not asserted.
- The mitigation advice is negative — the paper says `volatile` and pragmas are inadequate
  and proposes keywords that do not exist. It supplies no recommendation an auditor can
  give today beyond the platform-specific scrub functions it mentions in passing.

## Existing coverage

`c-idioms.md` already carries the undefined-behaviour instance in exactly the parser form
that matters — the `p + len > end` pointer-overflow check that compilers may delete, and
"Signed overflow anywhere. Undefined, and reachable from input." That is the concrete half
of this paper's Section III-B and it is already placed correctly. `cpp-idioms.md` mentions
optimization only in connection with the short-string boundary.

Nothing in the tree covers dead store elimination, memory scrubbing, `volatile`, side
channels, or the general point that a verification result has an observation space.
`parser-combinators.md` has the closest hook: its "'Verified' is a scoped claim; find the
scope" section asks which artifact is deployed, what the equivalence rests on, and what
the specification excluded — this paper adds that even when the deployed artifact *is* the
proved one, the proof's machine model may not model the machine. `weird-machines.md`
supplies the gadget vocabulary the paper borrows. No file mentions build flags or the
compiled artifact as distinct from the source.
