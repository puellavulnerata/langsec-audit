# bosman-srop-2014

## What it is

Bosman and Bos (Vrije Universiteit Amsterdam) introduce Sigreturn Oriented Programming
(SROP), a weird-machine exploitation technique built on the UNIX `sigreturn` system call.
The file filed under `slides/` is the full IEEE S&P 2014 paper, not a deck. When a UNIX
kernel delivers a signal it saves the interrupted user context — every register, the stack
pointer, the instruction pointer, the flags, a pointer to the FPU state — as a `struct
sigframe` on the process's own stack, and `sigreturn` restores the process from that
frame. The kernel keeps no record of the signals it delivered, so it cannot tell a frame
it wrote from one an attacker wrote: "there is no way of telling whether a sigreturn is
legitimate" (Section V-D). Anyone who controls the stack and can reach a `sigreturn`
gadget therefore chooses the entire next CPU state. The paper demonstrates the technique
in three applications — a portable exploit of the Asterisk web server, a stealthy
backdoor, and an iOS system-call proxy that bypasses Apple's code signing — and proves
SROP Turing-complete by compiling brainfuck onto a chain of signal frames. It covers 32-
and 64-bit x86 and ARM across Linux, Android, FreeBSD, OpenBSD and Mac OS X / iOS, and
closes with mitigations.

## Claims and figures

- **The signal frame is an unauthenticated serialized CPU context read back off the
  stack** (Sections IV, V-D). The kernel saves the context on the process stack on signal
  delivery and reloads it on `sigreturn` with no bookkeeping, so a forged frame is
  indistinguishable from a real one. Figure 2 gives the exact x86-64 frame layout.
- **A single gadget is the whole precondition, and on several systems it is at a fixed
  address** (Sections V-B, VI-B, Table I). Unlike ROP, "SROP really only needs to know the
  location of a single gadget, namely, the call to sigreturn." Table I lists
  fixed-location `sigreturn` or `syscall & ret` gadgets on Linux i386 (`[vdso]`), Linux <
  3.11 ARM (`[vectors]` at `0xffff0000`), Linux < 3.3 x86-64 (`[vsyscall]` at
  `0xffffffffff600000`), FreeBSD 9.2, OpenBSD, Mac OS X and iOS.
- **The vsyscall page was a fixed gadget farm** (Section VI-D, Figures 3–4). The
  `[vsyscall]` page held `syscall & ret` sequences at addresses identical in every
  process. Deprecated in Linux 3.1; the replacement assembly file still "always generates
  the same binary", so the remaining `syscall & ret` gadgets have stable addresses. The
  authors note a patient attacker could jump into the low bytes of the wall-clock time
  field the kernel keeps in that page.
- **A portable exploit across three distributions from one payload** (Section VI-F).
  Against Asterisk's unbounded stack allocation bug (CVE-2012-5976), the same exploit
  worked on Debian Wheezy, Ubuntu LTS 12.04 and CentOS 6.3, "almost exactly the same"
  code; the only difference was the gadget address on CentOS. The weakest-precondition
  x86-64 variant needs only: stack pointer on attacker data with NUL bytes allowed, some
  control over RAX (must be 15), control of RIP, knowledge of any one writable page,
  native vsyscall, and a known file descriptor the attacker feeds. Code identity and load
  address need not be known.
- **The bootstrap is a chain of syscalls where each syscall's return value selects the
  next** (Section VI-E, Figure 5). `sigreturn` (15) sets up a `read` (0) into the writable
  page; the chosen read lengths make RAX land on `syncfs` (306, a no-op on a socket) and
  back on `read` (0) and then `sigreturn` (15), because "the kernel does not change [the
  registers] during the execution of a system call" except RAX, which holds the byte
  count.
- **The backdoor hides all logic in data** (Section VII, Figure 6). A chain of signal
  frames executing blocking syscalls — `inotify` to watch a trigger file, `clone` to fork
  an automaton state onto a new stack, `accept`/`alarm` for the connection — implements a
  state machine with no injected shellcode, so "even a complete memory dump of the process
  will not reveal any backdoor instructions."
- **Turing-completeness by compiling brainfuck** (Section IX, Figure 8). Three registers
  (PC, memory pointer P, an 8-bit adder A) are modelled as file descriptors open on
  `/proc/self/mem`; `lseek` does the arithmetic; instruction dispatch reads the next
  opcode into a dispatch frame's stack pointer. Conditional jumps are implemented by
  reading the byte at P into the high byte of the `lseek` file-descriptor argument so a
  non-zero value makes the seek target a non-existent fd and fail — a failed syscall as
  the branch primitive. The automaton rewrites its own future signal frames.
- **The proposed fix is to make the frame recognizable, not merely present** (Section X).
  Embed a kernel-supplied secret in each delivered frame and check it on `sigreturn`
  (canary-like, and canary-weak against a leak); better, a MAC over the whole frame; or a
  per-process counter of in-flight signal handlers that `sigreturn` decrements, killing
  the process if it goes negative (with stated complications for `clone`/`fork` and
  lightweight threads). The authors argue the ABI should not treat a hand-built frame as
  legitimate: "the only legitimate way of calling sigreturn seems to be when user space
  has been set up by the kernel to call it."
- **Explicit scope statement** (Section X): "sigreturn oriented programming by itself is
  not an exploitable vulnerability. Similar to ROP, it is an exploitation method that can
  be used in the event of a vulnerability."

## Generalizes

- **A serialized state blob that a component writes and later reads back from a location
  the attacker can also write is processing before recognition, unless the reader can
  distinguish its own output from a forgery.** This is SROP's core, one level up from
  signals: the kernel deserializes a full CPU state and acts on it with no check that it
  is the state the kernel serialized. The same shape recurs in session resumption tokens,
  serialized continuations, saved-game and checkpoint blobs, hidden form fields, and any
  "stateless" design that hands the client its own state to return. The audit question is
  the one the paper's mitigation answers: can the reader tell a value it produced from one
  an attacker produced, and does it check before acting?
- **Authentication is the missing recognizer here, and a canary is a weak version of it.**
  The mitigation ladder — secret, then MAC over the whole frame, then a counter — is
  exactly the corpus's "authentication is not recognition" run in reverse: the frame
  carries no authenticator, so its accepted language is every CPU state, and the fix
  narrows that language by requiring proof of origin. A secret compared field-by-field
  falls to a leak; a MAC over the entire serialized structure is the honest form.
- **A failed operation used as a branch primitive is a weird-machine instruction.** The
  conditional jump built from a deliberately-invalid `lseek` fd is a clean instance of the
  corpus's point that error and resynchronization paths are how weird states are entered:
  here the error path is not an entrance, it *is* the conditional. When auditing, an
  operation whose success/failure is steered by attacker-controlled data and then observed
  is a branch, whatever it looks like.
- **Turing-completeness confirmed by construction is a data point, not the bar.** The
  paper is another worked example that a metadata-driven state machine with persistent
  state, sequencing and input-controlled branching reaches full computation;
  `weird-machines.md` already says Turing-completeness is not the reporting threshold.

## Specific

- Everything mechanical is about UNIX signal delivery, the `sigreturn` ABI, and the
  specific gadget locations in Table I. Those addresses and the vsyscall/vectors-page
  facts are 2014-era and several are explicitly mitigated (vsyscall emulation on x86-64,
  `sigreturn` removed from the ARM vectors page); do not cite them as current.
- The register-preservation trick (RAX carries the byte count, all other registers survive
  a syscall) is the x86-64 System V calling convention, not a general property.
- The `/proc/self/mem`-as-registers and `lseek`-as-arithmetic construction is
  Linux-specific.
- The iOS three-gadget enumeration and the code-signing bypass are Apple-platform
  specifics.
- The Asterisk exploit is CVE-2012-5976; the "portable across three distributions" result
  is a property of that bug plus non-PIE gcc layout (data section after code at a fixed
  offset), not of SROP in general.

## Audit actions

- Wherever a component serializes its own state and later reads it back — a resumption or
  continuation token, a checkpoint, a saved context, a hidden field, a cookie carrying
  application state, any "stateless server" that round-trips state through the client —
  check that the reader authenticates the blob as its own before acting on any field in
  it. An unauthenticated round-tripped state blob is the SROP shape: the reader's accepted
  language is every value the structure can hold, and the fix is a MAC over the whole
  serialized structure, not a validity check on individual fields. This is a Step 3
  finding (recognition, specifically origin, must complete before processing), and the
  corpus's "authentication is not recognition" applies with the sign flipped — here
  authentication is precisely the recognition that is missing.
- When an attacker both supplies a structure and can observe or influence which code reads
  it back, treat the read-back as a deserialization entry point, not as internal
  bookkeeping. Grep for `sigreturn` in exploit-facing contexts is not an audit action for
  application code; the generalization — find every place the trust boundary is crossed by
  a structure the same process earlier emitted — is.
- Treat any operation whose success or failure is controlled by attacker data and then
  branched on as a conditional in an emergent machine (Step 6), including syscalls,
  allocations, and lookups deliberately steered to fail. The SROP `lseek`-to-a-bad-fd
  conditional is the template.
- When recommending a canary-style defense (a secret compared field-by-field), state its
  known weakness to an information leak and prefer a MAC over the whole protected
  structure, exactly as the paper's Section X does.

## Rules

- **Rule 2**, at the kernel/userspace boundary: the kernel processes a full CPU context
  without recognizing that it produced it, which is acting on input before an
  accept/reject decision about the input's origin. The mitigations are restatements of
  Rule 2 — make the frame authenticable, refuse to act on a frame the kernel did not set
  up.
- **Rule 1** indirectly: `sigreturn` restoring an arbitrary attacker-chosen CPU state is a
  maximally powerful primitive exposed to whoever controls the stack; the counter-based
  mitigation weakens what the interface will accept.
- Not a Rule 3 paper. The cross-OS portability is a property of a shared design, not a
  differential between two components' languages.

## Limits

- SROP is an exploitation technique, not a vulnerability, and the paper says so (Section
  X). It presupposes an existing memory-corruption bug that yields stack control; nothing
  here supports a finding in code that has no such bug.
- No population or base rate. The evidence is a handful of demonstrations on chosen
  targets; there is no measurement of how often the round-tripped-state shape occurs in
  application code, which is the only part that generalizes to an ordinary audit.
- The transferable material is an analogy — unauthenticated serialized state read back —
  not a method the paper develops for finding that shape. The paper is about the kernel;
  the application-code generalization is the note's, drawn from the mitigation, and should
  be presented as such.
- Many concrete gadget facts are obsolete post-2014 (vsyscall emulation, ARM vectors-page
  change). The mitigations the paper proposed were partly adopted; a current kernel is not
  the kernel described.
- The Turing-completeness proof is an existence result on Linux with `/proc/self/mem`. It
  says nothing about reachability in a hardened or `/proc`-restricted environment.

## Existing coverage

- `weird-machines.md` is the home for all of this. It already lists the three ingredients
  (memory, sequencing, branching), names metadata and error paths as where machines hide,
  states that Turing-completeness is not the bar (lines 244–252), and gives Vanegue's
  transducer-game and prefix/suffix/subsequence checklist. SROP is a clean additional
  instance of the metadata-driven machine, but the ingredient list and the calibration are
  already stated; the paper adds no new category there.
- The one thing not in the tree is the round-tripped-unauthenticated-state shape as a
  named audit target. `SKILL.md` Step 3 says "authentication is not recognition" and lists
  cryptographic operations among the things that must not precede recognition;
  `weird-machines.md` line 114 and the deserialization sections in the idiom files cover
  serialization frameworks that reconstruct types. None of them names the case where a
  component reads back its *own* serialized state from an attacker-writable location,
  which is SROP's structural core and the only part with reach beyond exploit development.
- `differentials.md` (lines 259–263) and `json-format.md` (line 65) treat
  sign-what-you-parse and round-trip idempotence for wire formats; the SROP case is the
  same principle for an internal state blob rather than a wire message, and the
  MAC-over-the-whole -structure recommendation matches `grammar-classification.md` line
  149 ("Sign exactly the bytes that get parsed").
- `filters-and-detectors.md` and `parser-combinators.md` line 265 mention seccomp and
  syscall-level restriction; the backdoor's reliance on a rich syscall repertoire is
  consistent with that but adds nothing to it.
