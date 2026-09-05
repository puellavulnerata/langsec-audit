# dsilva-gap-slides-2015

## What it is

The 39-slide LangSec 2015 deck for Vijay D'Silva, Mathias Payer and Dawn Song's "The
Correctness-Security Gap in Compiler Optimization". The paper carries the formal treatment
and is noted separately as `dsilva-correctness-security-gap-2015`; that note governs where
the two disagree. The deck's argument runs in four moves: compilers are trusted (opening
on Thompson's Turing lecture), a formally verified and correctly implemented optimization
can nonetheless introduce a security bug absent from the source, this happens because
correctness is preserved with respect to an abstract machine that omits everything an
attacker observes, and the fix direction is correctness proofs parameterized by the
machine and the attacker.

## Claims and figures

- The motivating question is put three times and answered once: "Can a formally verified,
  correctly implemented compiler optimization introduce a security bug not present in the
  source?" — YES. That is what the authors name the correctness-security gap. The
  follow-up question, "How prevalent is the problem?", is asked and left open.
- The taxonomy of gap-producing optimizations, given as a 3×3 table: **memory
  persistence** — dead store elimination, function call inlining, code motion; **side
  channels** — common subexpression elimination, strength reduction, peephole
  optimizations; **language specifics** — undefinedness in C/C++, memory model issues,
  synchronization issues.
- Dead store elimination is shown on the canonical case: a password-checking function
  whose final `memset(Password, 0, sizeof(Password))` is removed because the buffer is
  dead. The deck reproduces GCC bugzilla 8537 from 2002 and the reporter's mail quoting
  GCC's own bug criteria back at the maintainers — the disagreement, not just the bug, is
  the exhibit.
- Function call inlining: a `getPWHash()` written under an explicit comment that it
  assumes a trusted execution environment, inlined into a `compute()` whose comment says
  it assumes no such thing. The callee's locals end up in the caller's frame and the
  isolation the comment described was never enforced by anything.
- Side channels are illustrated from real source: the OpenSSL Whirlpool `wp-mmx.pl`
  comment weighing a 16KB table against a 4KB one and choosing the smaller partly to
  "mitigate the hazard of side-channel leakage similar to AES cache-timing" — a security
  decision taken in source that a compiler is free to undo. Common subexpression
  elimination is shown on a `crypt` example where three identical `2*15+3` computations in
  the else branch collapse to one `tmp` and a multiply, changing the branch's profile
  relative to the then branch.
- Undefinedness is shown on Linux's `tun_chr_poll`, where `struct sock *sk = tun->sk;`
  precedes `if (!tun) return POLLERR;`, so the compiler is entitled to delete the null
  check as dead. The check is in the source and not in the binary.
- The formal observation, stated plainly across three slides: compiler correctness proofs
  show that the *behaviour* of the code is the same before and after a transformation;
  behaviour is some observable aspect of execution, typically state; and execution is
  defined with respect to a hypothetical abstract machine. The worked example is `int b =
  a; b++; return b;` against `return a + 1;`, equivalent in the abstract machine and not
  equivalent once the model keeps the call stack, because one leaves `b:6` in a residual
  frame and the other leaves `y:5`.
- The consequence slide is the sentence to carry: "Attackers reason about details
  (residual state, timing, etc.) not modelled by the abstract semantics machine.
  Correctness guarantees do not preserve security because those exploits are not even
  possible in the machine used in proofs."
- A companion diagram separates the compiler writer's world (source program, compiled
  program, abstract machine, runtime machine, optimizations and correctness) from the
  attacker's (execution environment, OS, architecture, exploits and vulnerabilities), and
  a later slide sharpens it: the same proof technique is used throughout, and it is the
  *models* that differ.
- Future directions: test for the gap across the taxonomy; build new formal machine models
  (source, IR and assembler semantics machines; timing, memory-hierarchy and power
  machines); and parameterize correctness proofs over (optimization, machine, attacker) so
  that the question becomes "is the code before and after optimization equivalent from the
  viewpoint of an attacker observing the machine?" A final slide gestures at weak memory
  models, litmus tests, fence insertion and "correctness modulo memory".
- The prior-work slide is a useful bibliography split into testing (Whalley '94, McKeeman
  '98, McPeak and Wilkerson '03, Yang et al. '11 Csmith, Regehr et al. '12 C-Reduce,
  Taming Compiler Fuzzers PLDI '13) and verification (Goerigk '00, Lacey et al. '02,
  Lerner et al. '05 Rhodium, Leroy et al. '06 CompCert, Tatlock and Lerner '10 XCert).

## Generalizes

The load-bearing generalization is not about compilers. **A verification result preserves
the observables its model contains, and security properties usually depend on observables
the model omits.** Stated that way it applies to every "verified", "proved" or "provably
correct" claim an audit meets, and it gives the report a specific question to ask instead
of a mood: what is the observable relation this proof preserves, and does the attacker's
channel appear in it? A proof over a state machine with no cache, no timing and no
residual stack frames does not cover attacks that read them, and this is a different gap
from the one where many programs satisfy the same proof.

A second, narrower generalization: **source-level intent that the toolchain is not obliged
to honour is not enforcement.** A comment saying a function assumes a trusted environment,
a scrub before a buffer dies, a table size chosen for cache behavior, a check placed after
the dereference it guards — each is a property the programmer believes holds and the
compiler is free to remove. Where an audit finds a security property implemented as a
source-level convention, ask what obliges the compiler to keep it.

## Specific

The C and C++ examples and the undefinedness half of the taxonomy: null-check elimination
after a dereference, memory model and synchronization issues are language-specific. The
memory-persistence and side-channel halves transfer to any optimizing ahead-of-time
compiler. The particular bugs — GCC 8537, `tun_chr_poll`, OpenSSL Whirlpool — are
illustrations, not findings about code anyone still ships.

## Audit actions

- Grep for secret-scrubbing before scope exit: `memset(`, `bzero(`, `memclear` on a buffer
  not read afterwards, without `volatile` and without `explicit_bzero`, `memset_s` or
  `SecureZeroMemory`. Report it as a store the compiler is entitled to delete, not as a
  missing wipe.
- Find null and bounds checks that follow a dereference or a pointer computation on the
  same object. The check may not exist in the binary. `c-idioms.md` already has the `p +
  len > end` form of this; the `tun->sk` before `if (!tun)` form is the same rule at a
  different site.
- When a component is described as verified, memory-safe or constant-time, record what
  machine the claim is stated over and whether the attacker's channel is in it. Put the
  answer in the report next to the claim.
- Where a function is written to hold a secret and clear it, check whether anything
  prevents inlining from spreading its frame into a caller with weaker assumptions — a
  separate translation unit, an attribute, or a process boundary. A comment is not one of
  those.
- Where constant-time behavior matters, ask whether the property is checked on the
  compiled artifact or only reasoned about in source.

## Rules

None of the skill's three rules directly: this is not a claim about input languages,
recognizer boundaries or two components agreeing on a message. Its place is as a
calibration on verification claims, of the kind `reporting.md` already asks for. If a rule
framing is wanted, Rule 3 is the defensible one — the source language's semantics and the
compiled program's behaviour are two components that can disagree about what a program
means, with the toolchain as the composition — but that framing is the note's, not the
authors'.

## Limits

- The deck establishes existence, not prevalence. It asks how common the problem is and
  gives no number, no corpus study and no tool; "test for a correctness-security gap" is
  listed under future directions.
- The formal contribution shown here is a framing — parameterized correctness over
  optimization × machine × attacker — with no proof, no implementation and no evaluation
  on the slides. Anything stronger has to come from the paper.
- The subject is compiler transformations of arbitrary code, not parsers. It bears on an
  audit only where the target holds secrets to scrub, timing to hide, or a check the
  compiler may delete, which is a minority of input-handling code.
- The examples are chosen for clarity and are old; the deck does not claim any of them is
  currently exploitable or currently miscompiled by any shipping compiler version.
- Nothing here says a verified compiler is worse than an unverified one, and a report that
  uses this material to argue against verification has misread it. The claim is about what
  the guarantee covers.

## Existing coverage

Nothing in `references/` mentions D'Silva, dead store elimination, secret scrubbing,
`volatile`, or the correctness-security gap by any name — grep returns no hits.

Adjacent: `c-idioms.md` has "Pointer overflow in the check itself", noting that `if (p +
len > end)` is undefined behavior when `p + len` leaves the object and that compilers
optimize on that assumption. That is one instance of this deck's undefinedness category,
and the file has no general statement of the pattern. `weird-machines.md`'s "Verification
is not immunity" section is the closest thesis in the tree and is a different mechanism:
Vanegue's program proof aliasing says many programs satisfy one proof, while D'Silva says
the proof's observable relation omits what the attacker reads. The two belong side by
side. `reporting.md`'s calibration bullet — record which property a verification claim
covers and over what abstraction — is exactly the rule this sharpens, and currently cites
only `weird-machines.md` and `peg-packrat.md` for it.
