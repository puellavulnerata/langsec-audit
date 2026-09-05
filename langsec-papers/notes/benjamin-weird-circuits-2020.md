# benjamin-weird-circuits-2020

## What it is

Thomas Benjamin's LangSec 2020 invited talk for the Perspecta Labs / William & Mary "Weird
Circuits" team (Benjamin, Evtyushkin, Ghosh, Eitel, Elwell), 15 slides. It builds digital
logic out of CPU microarchitectural state rather than out of instructions: a *weird
register* is any microarchitectural artifact with more than one programmatically
manipulable state, a *weird gate* is a code fragment that reads one or more weird
registers and writes another, and a *weird circuit* is a composition of gates. The
demonstration uses three weird registers — the data cache, the instruction cache, and the
branch predictor — to build AND, OR, NOT, NAND, NOR and XOR, then a full adder, then a
round of SHA-1 computed entirely without the CPU's own ADD or XOR instructions. The target
is not input handling; the target is the claim that a reference monitor built from the
architectural specification can see everything the program computes.

## Claims and figures

- The distinction the talk rests on: the architectural layer (instruction set, registers,
  instruction pointer, addressable memory) is documented and formally specifiable, while
  the microarchitectural layer (caches, prefetchers, branch predictors, speculative
  execution) is transparent to programs except through execution time. Shapiro et al.'s
  ELF weird machine and Bangert et al.'s page-fault weird machine are both, the talk
  notes, observable in principle by an architectural reference monitor developed from the
  CPU specification. Weird circuits are not.
- The data-cache weird register has two states, cached and non-cached; it is written by a
  load or a `clflush` and read by timing an access, which destroys the state.
- The weird AND: `cmp $0,var1; je not_taken; mov var2,%rax; nop nop nop; not_taken: nop`.
  Inputs are the branch predictor's training and whether the code is in the instruction
  cache; the output is whether `var2` becomes cached, which happens only under
  speculation, and only when both inputs are 1.
- Load-time distribution for that gate over 160,000 executions with inputs chosen
  uniformly at random: for the three input pairs where the output is 0 the median is 198
  cycles and the mean 218–237; for (1,1) the median is 20 and the mean 22.0. Minima are
  174–176 against 18; maxima reach 48,600 for one 0-case and 32,264 for the 1-case, with
  standard deviations of 322, 109, 106 and 161 respectively.
- Gate accuracies over 100,000 executions each with parameters tuned to balance speed
  against accuracy: W_AND 0.99972, W_OR 0.98256, W_DC_OR 0.93612, W_NAND 0.99996,
  W_AND_AND_OR 0.99746.
- Reliability is bought with two tiers of redundancy: run each gate k times and compare
  the median timing against a threshold to get the logic value, then repeat that n times
  and take a majority vote. The talk notes cryptographic algorithms are the hostile case
  because a single-bit error destroys the output entirely.
- One round of SHA-1 in weird circuits: 26 minutes 44 seconds, timing set size about 10
  and vote group about 5, 4 of 4 runs succeeded with default parameters. Per-gate
  accuracies during that run, after median selection but before the vote: W_AND 9600/9600,
  W_OR 7680/7680, W_NAND 379008/379008, W_AND_AND_OR 907869/907872.
- NAND and NOR are universally composable, so arbitrary circuits are constructible if
  architecturally visible intermediate states are permitted; the team's direction is
  replacing those visible intermediates with further weird circuits. Most SHA-1
  intermediates remained architecturally visible.
- Future work names the re-order buffer, TLB and ALU as further weird-register candidates,
  and observes that some weird circuits have timing distributions that are not bimodal,
  which would be multi-level rather than binary logic.

## Generalizes

Note first where this sits relative to the corpus: [[boddy-emergent-computation-2021]]
makes the same argument formally — that computation crossing an abstraction boundary is
not covered by verifying the layer above it, with Meltdown and Spectre as the motivating
cases — and this talk is the constructive demonstration of it, building working logic
gates rather than leaking data. If either is used, they should be used together and the
formal claim should come from Boddy et al.

One thing generalizes here, and it is a calibration rather than a check. A verification or
monitoring claim is a claim about a model, and every model an input-handling audit reads
stops at some abstraction. This work is the existence proof that useful computation can be
assembled strictly below the lowest layer such a model describes, by a program that at the
architectural level does nothing unusual. So "the parser is verified" and "we monitor what
the process does" both remain narrowings of Step 6 rather than closures of it, and the
reason is not only the three gaps `weird-machines.md` already names — it is also that the
layer beneath the model is a substrate.

The redundancy result generalizes a little further: a weird machine does not need to be
reliable to be usable, because error tolerance can be bought with repetition and voting at
a cost in time. An auditor tempted to dismiss an emergent machine as too flaky to program
should price the repetition instead.

## Specific

Everything else. The weird registers are x86 microarchitectural structures; the gate
constructions depend on speculative execution and on branch-predictor training; the timing
thresholds and accuracies must be determined empirically per CPU series, which the talk
states. None of it is driven by untrusted input to a parser, and none of it is reachable
by the read-only inspection the skill's steps perform.

## Audit actions

Effectively none. This changes no question an auditor of input-handling code asks, no
grep, and no measurement. Its only usable output is a sentence available when a report has
to answer "the parser is verified, so Step 6 is closed": a proof or a monitor covers the
abstraction it was written against, and computation below that abstraction has been
demonstrated to be both real and composable.

## Rules

Rule 1, distantly: microarchitectural optimizations are computational power the
architecture does not document and therefore does not price. Nothing here bears on Rule 2
or Rule 3.

## Limits

- No untrusted input anywhere. The attacker in this model already runs code on the
  machine; the work is about what that code can hide, not about how it got there.
- Accuracy is per-gate and measured under favourable conditions; W_DC_OR at 0.93612 is the
  weak one and no composed circuit's end-to-end error rate is reported except through the
  single SHA-1 round.
- The SHA-1 result is one round, not the full algorithm, took nearly 27 minutes, and kept
  most intermediate values architecturally visible — so the claim "entirely weird" applies
  to the operations and not to the state.
- Parameters are CPU-series-specific and must be found empirically; no portability claim
  is made, and no CPU model is named on the slides.
- No detection or mitigation is proposed. The talk names future work and stops.
- Slides carry a Perspecta Labs confidentiality footer and a public-release statement;
  they are an invited talk, not a peer-reviewed paper, and there is no accompanying paper
  in the corpus.

## Existing coverage

[[boddy-emergent-computation-2021]] covers the cross-abstraction argument and is the note
to build on. `weird-machines.md` covers the three ingredients, where machines hide, error
paths as the entrance, the output tape, and — most relevantly — "Verification is not
immunity", which already argues that a proof covers a model and names three places the gap
opens: the memory model forgot something (with CompCert's missing bit-field algebra as the
example), the logic does not count resources, and the policy permits code and data to mix.
A fourth item, that the model stops at an abstraction boundary with a working substrate
beneath it, would sit in that list; the file does not currently say it. The "Calibration"
section already warns against over-reaching, which is the right posture for this material.
