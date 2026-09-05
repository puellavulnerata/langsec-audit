# menon-retrofit-parsing-2018

## What it is
Menon, Hauser, Shoshitaishvili and Schwab (USC ISI and Arizona State) present a
preliminary system that finds and then patches string-handling bugs in the input-parsing
routines of closed-source binaries, aimed at IoT and PLC firmware where the source does
not exist and re-implementation is not an option. Three anti-pattern templates stand in
for a vulnerability model; detection runs in two phases, a lightweight static pass over a
control-flow graph and a data-dependence graph to nominate candidates, then angr symbolic
execution of the resulting program slice to confirm or refute each one; mitigation inserts
the missing size check as trampoline gadgets written into the padding bytes compilers
leave between functions, so no existing code reference has to move. Evaluated on binaries
of known-vulnerable versions of the libopt option-parsing library and the PHP interpreter.
The framing is post-development: the authors accept that the parser is ad hoc, that its
grammar was never written down, and that a formalization "tends to dissuade programmers,"
and set out to make the sites less exploitable rather than to build a recognizer. The
companion deck is the same work with three additions, noted below.

## Claims and figures
- **Three anti-patterns (Section 2).** *Unconstrained input buffer size* (C1 ∧ C2): a
  user-derived source reaches `strcpy`, `sprintf` or another size-blind variant with no
  check. *Attacker-controlled size* (C1 ∧ C3): a size-taking variant such as `strncpy`,
  `snprintf` or `memcpy` is used, but its size argument is user-derived and unsanitized.
  *Unchecked termination condition* (C1 ∧ C4): a function that does not guarantee NUL
  termination — `memcpy`, `strncpy`, `copy_from_user` — is followed by one that assumes
  it, such as `strlen` or `simple_strtoul`. A site is a candidate when C1 ∧ (C2 ∨ C3 ∨
  C4). The prototype implements only the first two (Section 2.5).
- **Ground-truth CVEs.** CVE-2003-0390: libopt's `opt_atoi` passes a user string to
  `sprintf` into a 1024-byte stack buffer (Figure 1). CVE-2015-3329: PHP's
  `phar_set_inode` `memcpy`s into a `MAXPATHLEN` buffer using `fname_len`, copied
  unsanitized from the caller of `phar_parse_zipfile` (Figure 2). CVE-2011-2534: the Linux
  netfilter `clusterip_proc_write` copies `PROC_WRITELEN` bytes into a `PROC_WRITELEN+1`
  buffer without terminating it and then calls `simple_strtoul` (Figure 3).
- **Detection mechanics (Section 2.1).** String functions are located from dynamic linking
  information, which survives stripping; copy functions are treated as sinks; def-use
  chains give a backward slice from each sink's source and size parameters to the first
  user-input function, or to the topmost caller's parameters if none is found. Destination
  buffer size is recovered heuristically, by assuming the compiler allocates stack buffers
  before other locals for stack-protection reasons and using angr's variable recovery to
  find intervening buffers. For the unconstrained case the slice is then executed forward
  with an input length `li` initialized larger than the destination length `ld`; a
  satisfiable state at the sink proves no check exists, because a correct check would have
  made the path constraint `li ≤ ld` unsatisfiable (Section 2.2).
- **Accuracy (Table 2, Section 2.5).** Static phase: 6.6% false positives, 40% false
  negatives, 1–260 s. Symbolic phase: 0% false positives, 1–400 s. Overall: 0% false
  positives, 40% false negatives, 2–660 s. Separately, the paper states that **the first
  static step alone, which merely pinpoints dangerous functions, produces false positives
  in 43.8% of all cases** — Table 1 has 16 rows of which 9 are ground-truth positive and 7
  are not, so 43.8% is 7 of 16.
- **Every false negative had the same cause.** All five arose from complex data structures
  with multiple levels of dereference, which broke def-use chain recovery; the symbolic
  phase reasoned correctly about each one when the user-input location was supplied by
  hand. One function, `phar_parse_tarfile`, hit state explosion at over 900 s and is
  neither a positive nor a negative result.
- **One new bug.** With the input location supplied manually, the system found a
  previously unreported PHP flaw (Figure 4): a parameter declared `int size` is checked
  only with `if (size >= MAXSIZE-1)` and then passed to `memcpy`, whose prototype takes
  `size_t`, so a negative value passes the check and is widened. Reported to the PHP
  security team; exploitability unconfirmed at publication. The submitted patch adds `size
  > 0`.
- **Mitigation (Section 2.6).** The check goes into the alignment padding GCC's
  `-falign-*` options leave between functions, chained as trampolines, so no existing
  reference is broken. Table 3, over all 104 coreutils binaries on Ubuntu 16.04, gives
  average occurrences per binary of alignment slots: 20.8 at 0–5 bytes, 24.4 at 5–10, 31.5
  at 10–15. The libopt patch used four blocks of 11, 14, 5 and 8 bytes (Figures 5 and 6).
  The paper states the result is "equivalent to `__sprintf_chk`": on violation the program
  calls `exit`.
- **Not sound, by the authors' own statement (Section 3).** The approach is agnostic to
  the parser's semantics — it never learns what format is being parsed — and does not
  guarantee correctness; patches are applied conservatively and analysis abandons any path
  it cannot reason about.
- **Deck-only material.** The slides add a motivation the paper omits — WYSINWYX, "what
  you see is not what you execute," citing compiler bugs and XCodeGhost's linking of
  malicious code into executables, as a reason to analyze binaries even when source is
  available. They also carry two figures absent from the paper: "over 170 vulnerabilities
  reported in various parsing mechanisms since 1999," with no source given, and bug counts
  of 2 in a semi-automatic setting and 12 in a fully automated setting, against the
  paper's one.

## Generalizes
The three anti-patterns themselves are not new to the corpus; `c-idioms.md` has all of
them. What generalizes is the measured shape of finding them and the honest limits of the
fix.

- **The error rates of a grep-then-triage workflow, with the direction of each error.** A
  purely syntactic pass over dangerous string calls was wrong 43.8% of the time. Adding
  backward data-dependence analysis cut that to 6.6% but introduced 40% false negatives. A
  path-precise confirmation step removed the remaining false positives entirely and added
  none back. Any auditor who greps for `memcpy`/`strcpy`/`sprintf` and triages by reading
  the surrounding code is running the first two phases by hand and inherits both numbers.
- **A data-flow triage that finds nothing has not established absence.** Two of every five
  real instances were missed, and the misses were not randomly distributed: every one
  landed in code with multi-level dereference and pointer aliasing — which is to say, in
  the code where the parser is doing the most work. The tool's blind spot and the audit's
  priority list coincide. `reporting.md` requires an absence claim to say what backs it;
  this supplies the number and the shape for the commonest form of that claim.
- **A precise confirmation step has a third outcome.** One function in sixteen could not
  be decided at all, at over 900 seconds. Undecided is not clean, and folding it into the
  clean column is how a "checked and found sound" section becomes false.
- **Two-phase triage as a method.** Cheap and imprecise to nominate, expensive and precise
  to confirm, and never the cheap phase alone as a verdict. That structure is what every
  "Grep starting points" block in the idiom files is the first half of, and this paper is
  the measurement of what the first half is worth on its own.
- **Retrofitting a check at a dangerous sink is not building a recognizer.** The patched
  program accepts exactly the same language it did before; it dies at a different point.
  Where a project proposes bounds-check hardening as the answer to a parsing finding, that
  is the reply: it changes the consequence class and leaves the accepted language, every
  differential, and every other downstream consequence of the missing recognizer
  untouched. The paper is explicit that it targets sites rather than parsers, so this is a
  scope statement rather than a criticism of it.
- **Three separate questions at one call site.** Is there a size check at all; if there
  is, is the bound it compares against attacker-derived; and does whatever produced the
  string guarantee termination for whatever consumes it. These are three different bugs
  that look like one, and a review that asks only the first misses the other two.
- **Auditing the binary rather than the source is sometimes the only option and sometimes
  the right one.** Firmware, third-party components and uncooperative vendors force it;
  the deck's WYSINWYX argument says the compiled artifact is the thing that runs even
  where source exists. Two consequences carry: symbols may be stripped but dynamic linking
  information survives, which is what makes library calls findable at all; and stack
  buffer sizes are recoverable only through a heuristic about compiler layout, so every
  size in such a report is an inference rather than a fact.
- **Embedded third-party parsers age in place (Section 3.2).** Proprietary code commonly
  bundles open-source components that are never updated for the life of the product, and
  the upstream project's change log tells an attacker exactly what is exploitable in the
  frozen copy. Identifying which parsers a binary embeds, and at what version, frequently
  settles the question before any code is read.

## Specific
The angr pipeline, the def-use chain recovery, the stack-buffer-sizing heuristic and its
dependence on compilers placing buffers before other locals, the libopt and PHP targets,
the padding-byte trampoline technique and Table 3's coreutils padding statistics, the
15-byte alignment slot budget (a property of GCC's `-falign-*` on x86), the patched
assembly in Figures 5 and 6, and the `__sprintf_chk` equivalence, which is glibc's. The
requirement for a dynamically linked binary with intact linking information is specific to
that deployment choice; statically linked binaries and raw blobs are named as needing
function-recognition techniques the paper does not implement.

## Audit actions
- Where a grep for dangerous string functions is the entry to the audit, expect fewer than
  three in five hits to be real and say so. Do not report grep output; report what
  survived data-flow reasoning, and name the reasoning.
- When a finding is "no instances found," name the analysis and its blind spot. If the
  method was data-flow reasoning over a binary, or over C with nested structures, the
  honest form is that instances involving multi-level dereference would not have been
  found.
- At each dangerous call reached from input, ask the three questions separately: is there
  a size check; is the bound attacker-derived; and does a preceding copy guarantee
  termination for a following function that assumes it.
- Check the signedness of every size parameter that reaches a `size_t` API, and check that
  the bound test constrains both ends. The paper's new bug is exactly `int size` tested
  only with `>=` against an upper bound and then widened, which is `c-idioms.md`'s
  promotion and truncation rule with a live instance behind it.
- When auditing a binary: use the dynamic linking table to find library string functions
  even in a stripped image; treat every recovered stack buffer size as a
  compiler-dependent inference; and expect heap destination buffers to be outside what any
  of this can size.
- Inventory the third-party parser libraries a binary embeds and their versions before
  reading any code around them.
- When a mitigation is offered as the remedy, ask whether it rejects the input or
  terminates the process, and ask for the false-positive rate of the inserted check on
  benign input. A check that kills the process on a legitimate long input is a new
  availability bug.

## Rules
Rule 2 principally. All three anti-patterns are processing — a copy — performed before or
without any accept/reject decision about the input's size or its termination, and the
retrofit's insertion of a check immediately ahead of the sink is per-site shotgun-parser
patching by construction. Rule 1 secondarily and only by implication: the abstract's
account of why this code exists — that formalizing the grammar "is not always a
straightforward process and tends to dissuade programmers," so parsers are written ad hoc
— is the format-side half of the same finding. Rule 3 only through the third anti-pattern,
which is the terminator-versus-length differential occurring inside a single process.

## Limits
- Preliminary work. The prototype implements two of the three templates. The evaluation is
  16 functions across two programs, both selected because they were already known to be
  vulnerable, and the PHP rows are explicitly "a reduced subset of the functions in the
  PHP interpreter, due to time constraints."
- Every accuracy figure rests on that sample: 43.8% is 7 of 16 rows, 6.6% and 40% are of
  the same order of magnitude of evidence. They are indicative of the method's shape, not
  population estimates, and no confidence interval is offered or possible.
- Ground truth was established by the authors manually inspecting their own tool's output.
- The 0% symbolic-phase false-positive rate excludes the function that hit state
  explosion, which Table 1 marks as neither positive nor negative.
- The new PHP bug required a human to supply the user-input location; the fully automatic
  pipeline did not find it. The deck's "12 new bugs in a fully automated setting" appears
  in neither document with targets, method, or confirmation, and nothing supports it.
- Exploitability of the new bug was not confirmed.
- Stack destination buffers only. The sizing heuristic assumes a compiler that allocates
  buffers before other locals and fails on binaries not built that way; heap sizing is
  named as future work requiring a more accurate memory model.
- Dynamically linked binaries with intact linking information only.
- No firmware was analyzed. IoT and PLC deployment is the stated motivation and future
  work; the two evaluated programs are ordinary Linux userland software.
- The patching side is unmeasured. There is no runtime evaluation of the patched binaries,
  no false-positive rate for the inserted checks on benign input, and no performance
  figure beyond the expectation that cache misalignment costs will be "negligible in
  practice." A binary with no alignment padding has nowhere to put the trampolines, and
  static reassembly is offered only as future work.
- The system never learns what format is being parsed. Nothing here can find an
  over-permissive grammar, a differential, or a session-level flaw; it finds memory-safety
  bugs at string-handling sites that happen to sit inside parsers.

## Existing coverage
`c-idioms.md` already carries all three anti-patterns. Its "Length arithmetic" section
covers the attacker-controlled-size case, and its "Integer promotion and truncation"
bullet is precisely the signed-`int`-into-`size_t` bug of Figure 4; "Terminator and length
duality" covers `strncpy` not NUL-terminating and a `(ptr, len)` buffer handed to a C
string API; "Standard library edges" covers functions taking `char *` with no length; and
the grep block already lists `memcpy|memmove|strcpy|strcat|strlen|sprintf|alloca` with the
instruction to treat a high, dispersed count as a structural finding. What that file does
not have is any figure for how often those greps are wrong, in which direction, or where
the misses cluster. `shotgun-parsers.md` has the structurally identical caveat that a
taint tool's sanitiser list is its own accept-set and that one bad entry turns suppressed
findings into false negatives, and its "front it with a validating recognizer" recipe
carries the reject-not-rewrite constraint — adjacent to, but not the same as, the
crash-versus-reject distinction, which is about in-place hardening rather than a front
end. `reporting.md` requires an absence claim to name what backs it and routes to
`grammar-inference.md`'s approximation-direction section for which tools can support one.
`differentials.md` holds the NUL-termination differential, with X.509 as the classic
instance. `trust-chains.md` mentions firmware images only as an example of an
offset-chained format. Nothing anywhere in `references/` addresses auditing binaries:
grepping for stripped binaries, dynamic linking, symbolic execution, angr, decompilation,
firmware analysis or WYSINWYX returns nothing, and `SKILL.md`'s frontmatter allows
`strings`, `nm`, `objdump`, `readelf` and `xxd` without any reference file telling an
auditor what to do with them.
