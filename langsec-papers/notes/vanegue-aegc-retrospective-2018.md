# vanegue-aegc-retrospective-2018

## What it is
Julien Vanegue's LangSec 2018 talk (21 slides) revisiting the Automated Exploitation Grand
Challenge he posed in 2013, five years on, and scoring progress against it. AEGC
decomposes automated exploitation into five classes — exploit specification, input
generation, state space management, primitive composition, and information disclosure —
and the talk asks which have been solved. It opens by arguing that the DARPA Cyber Grand
Challenge did not solve automated exploit generation, and the scope is memory attacks and
defence specifically. The material is a survey with formal sketches, not new results; the
closing verdict is that automated exploit generation is not solved in 2018 and that people
will claim otherwise.

## Claims and figures
- The five AEGC classes, with the parenthetical glosses Vanegue gives them: **Class 1**
  exploit specification ("sanitizer synthesis"); **Class 2** input generation ("white-box
  fuzz testing"); **Class 3** state space management ("combinatorial explosion"); **Class
  4** primitive composition ("exploit chaining"); **Class 5** information disclosure
  ("environment determination").
- The scorecard at the end: input generation, exploit specification and state space
  management have techniques; **primitive composition and information disclosure have few
  or none.**
- Class 1 is stated as a safety condition `∀a : ∀i : p(i) ⇒ a` against an attack condition
  `∃a : ∃i : p(i) ⇒ ¬a`, with sanitizers (Valgrind, AddressSanitizer, Cachegrind,
  Helgrind) as the practical stand-in for the assertion set. Valgrind is noted as too
  intrusive for exploit development.
- Class 2 is judged done: "by now, input generation is a well-understood problem for
  restricted sequential programs", citing DART/SAGE (Godefroid, Molnar, 2006–), EXE/KLEE
  (Cadar, Dunbar, Engler, 2008–), AFL (Zalewski, 2014–) and later work (Vuzzer, AFLfast,
  AFLgo, 2016–).
- Class 3, combinatorial explosion, with two quantified cases: for i instructions and n
  threads the scheduling graph contains nⁱ states; for i allocations and n allocation size
  bins the heap configuration space contains nⁱ states.
- Data-only attacks as the motivation for heap reasoning: they bypass non-execution
  mitigations (no code injection needed) and control-flow integrity (no code redirection
  needed), and can defeat ASLR where it does not rely on absolute addresses and heap
  metadata protections where it does not rely on metadata corruption. Heartbleed is given
  as the example, lining up chunks in memory to leak private material.
- Two decision predicates for heap safety. Adjacency: `∀x ¬∃y : TGT(y) ∧ ADJ(x,y) ∧
  OOB(x)`, where `ADJ` holds when `base(x)+size(x) = base(y)` or the reverse, `OOB(x)`
  when an out-of-bounds condition exists on buffer x, and `TGT(x)` when x is an
  interesting overwrite target. Distance: `∀x ¬∃y : TGT(y) ∧ DOOB(x) > DIST(x,y)`, with
  `DIST(x,y) = |base(x) − base(y)|` and `DOOB(x)` the maximum offset from x's base that
  can be over-written or read.
- Five stated obstacles to automating heap attacks: do not confuse logical with spatial
  heap semantics (shape analysis versus layout analysis); `ADJ` is too approximate in the
  abstract and requires tracking heap bins finely; `ADJ` is not separable per bin, since
  chunks in different bins can still be adjacent; every allocator has different rules; and
  **heap distance across executions monotonically grows with time**, a problem for
  heap-heavy programs such as browsers.
- Class 4: **"little to no progress on automating chaining in last 5 years."** Chaining is
  named as one of the main techniques in real exploits, with Pinkie Pie's Pwnium 2012
  Chrome sandbox escape given as a worked chain — pre-rendering to load a Native Client
  plug-in, a buffer overflow in the GPU process, impersonating a privileged renderer via
  IPC squatting, an insecure JavaScript-to-C++ interface used to specify an extension
  path, and finally an NPAPI plug-in running outside the sandbox.
- **The intermediate exploit state problem**, Vanegue's coinage here: if a program is a
  function `X ⇒ Y` from initial state to corrupted state, automation must find `∃Z : X ⇒ Z
  ∧ Z ⇒ Y`, and in general a whole chain `Z₁ … Zₙ`. For each step there is not a unique
  candidate — state depends on control predicates — and even along a single path several
  `Zᵢ` may be available. He connects this to the unaccounted intermediate steps in his own
  proof-carrying-code work.
- Class 5: information disclosure has been used in exploits for at least 15 years, split
  into direct leaks (uninitialized memory, out-of-bounds read) and indirect ones (timing
  or other observable quantities). The 2018 hardware leaks are listed as four
  Spectre/Meltdown variants with dates: speculative bound check bypass (Jan 2018), branch
  target buffer (Jan 2018), rogue data cache load (Jan 2018), speculative store bypass
  (May 2018), with Jann Horn's write-up cited and the Spectre v1 code pattern shown.
- The methodological observation on Spectre: **detect effects (cached state), not root
  cause** — non-standard for static analysis, which normally checks invariants;
  traditional black-, grey- and white-box fuzzers are blind to these properties; and
  checking them appears to be beyond compile-time analysis.
- On Rowhammer: none of the discussed techniques would detect it, because it needs a
  probabilistic semantics — "in spirit similar to brute-forcing a password" — and the
  suggested approach is to quantify attack success with the techniques used in
  cryptographic security proofs. Vanegue predicts the flaw will be fixed in hardware and
  counter-predicts that probabilistic memory attacks are not going away.

## Generalizes
Very little of this is about input handling, and the parts that are the corpus already has
from Vanegue's own earlier LangSec paper. Two things do transfer.

The first is a framing for the "what does the attacker get" question: an exploit is a
chain of intermediate states rather than a single step from bug to goal, and the
automation obstacle is that the intermediate states are not uniquely determined. For an
auditor this is the counterpart of the calibration already in the corpus — a machine whose
steps move toward a named target state is exploitable, one that wanders is a crash — and
it supplies the reason automation stalls where a human does not: the human picks the
intermediate states.

The second is the observation that a whole class of problem is detected by effect rather
than by cause. Where a defect is defined by an observable residue (a cached line, a timing
difference, a state left behind) rather than by a violated invariant, the analyses that
check invariants and the fuzzers that watch for crashes are both blind, and detection has
to look at what the run left behind. That reasoning is portable to input handling: a
recognizer that leaves a partially advanced cursor or a half-built object behind on
rejection has no violated invariant to find either.

## Specific
Everything else. The heap adjacency and distance predicates, the five heap-automation
obstacles, the allocator-dependence, the monotonic growth of heap distance in long-running
browsers, the CGC comparison, the Spectre variant list, and the Rowhammer discussion are
all about memory-corruption exploit automation. They do not bear on whether a parser
recognizes its input language before acting on it, and they are outside the audit's scope
as `SKILL.md` draws it.

## Audit actions
Almost none, and this should be said plainly rather than manufactured. The one usable
item:
- Where the audit reports an information disclosure and a corruption separately, check
  whether the first supplies the operand for the second, and report the chain. Vanegue's
  scorecard is the citation for why that composition is the hard part — it is the class
  with least tooling, so a chain a human can see is one no tool will find for you.

## Rules
None directly. The talk is downstream of all three: it concerns what an attacker does
after a recognizer has already failed, not the recognizer.

## Limits
A survey talk with no experiment, no tool, no measurement, and no evaluation. The two heap
predicates are stated as decision problems, not implemented or evaluated. The scorecard is
one researcher's judgement in 2018 with no methodology behind it, and its claim that input
generation is solved is qualified to "restricted sequential programs". The Rowhammer and
Spectre material is a list of published results plus speculation about how they might be
analysed; the predictions are labelled as predictions. Nothing here supports a claim about
any real codebase, and nothing supports a base rate for anything.

## Existing coverage
`weird-machines.md` already carries the substance of Vanegue's LangSec 2014 paper — the
transducer game in which the attacker's output tape is the program's input tape, the
prefix/suffix/non-contiguous-subsequence checklist for interrupted blocks, program proof
aliasing, and the concrete-input-symbolic-heap modelling choice — and it already states,
in "The output tape closes the loop", that an information leak in one message and a
corruption in the next are one finding rather than two. Its "Calibration" section already
carries the converges-versus-wanders distinction that the intermediate-state problem
restates. Heap layout, allocator behaviour, speculative execution, side channels and
Rowhammer appear nowhere in `references/`, correctly: they are not input-handling audit
material. This deck's contribution to the tree is a citation for a point already made, and
nothing else.
