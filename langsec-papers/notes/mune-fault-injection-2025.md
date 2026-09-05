# mune-fault-injection-2025

## What it is

The LangSec 2025 keynote by Cristofaro Mune, with Niek Timmers (Raelize), on hardware
fault injection: "The Art of Fault Injection: Weird Machines all the way down". The
argument runs downward through the abstraction stack. Above microarchitecture there are
security boundaries; below it there is physics, and the entire computing model rests on
the assumption that the right logical values are correctly represented at the rising edge
of every clock cycle, everywhere, billions of times a second, every time. Fault injection
— voltage or clock glitching, electromagnetic pulses, lasers, temperature — breaks that
assumption by transferring energy into the device. The keynote's substantive claim is that
the fault model the entire defensive literature is built on, **instruction skipping**, is
wrong: what glitches actually do is **corrupt instruction encodings**, and skipping is
merely the case where the corrupted encoding happens to have no side effects. From that
follows an attack class that gets program-counter control out of any attacker-controlled
data transfer — no memory-safety bug, no parser, no check to target — and against which
every software countermeasure in industrial use is ineffective, because the countermeasure
code never runs.

## Claims and figures

- **The experiment that refutes instruction skipping.** Target code is an unrolled loop of
  1024 `add` instructions, each adding 1, bracketed by a GPIO trigger. Under glitching the
  returned counter values fall into groups that instruction skipping cannot explain:
  responses slightly *above* 0x400 (1024), and responses that are memory addresses. The
  explanation Mune gives, by Occam's razor, is that the glitch corrupts the instruction's
  encoding: values above 0x400 are corruption of the immediate field, values that are
  addresses are corruption of the source register, and values below 0x400 are instructions
  mutated into ones with no relevant side effects — `addi.n a8, a8, 0` is the example.
  "Also all the exceptions can be explained."
- **The conclusion, stated as a slide title**: "Instruction skipping…does NOT exist." The
  softening is on the same slide: it may still exist, but instruction corruption is a
  better explanation, and the "skip" is an instruction corrupted into a NOP-equivalent —
  `orr r0, r0, r0`, `add r0, r0, #0`.
- **Single-bit corruptions turn a load into a PC write.** On ARM32, `ldm r1!, {r3, r4, r5,
  r6}` encodes as `e8b10078`; `e8b18078` — one bit — is `ldm r1!, {..., r6, pc}`. Also
  given: `ldr x0, [sp, #32]` corrupting to `str x0, [x0, #32]`, and `add x0, x1, x3` to
  `add x0, x1, x2`. "Most chips are affected by this fault model… As software is modified;
  any software security model breaks."
- **`memcpy` is the universal target.** "It's everywhere." Software security checks the
  parameters — destination, source, length — and treats the transferred content as not
  security-critical. Under instruction corruption the content is the payload: glitch the
  `stm` inside a copy loop so its destination register list includes PC, and the PC takes
  an attacker-supplied word. The worked example is a USB input buffer copied into a
  command buffer.
- **ARMv8 gives a second, cleaner route.** `RET` (`d65f03c0`) can encode any register
  x0–x30. Google Bionic's libc `memcpy`, copying 16 bytes, leaves source data in x6 and x7
  and does not wipe them before `ret`. Glitching `ret` into `ret x6` or `ret x7` — or
  equivalently glitching `ldr x6, [x1]` into `ldr x30, [x1]` — hijacks PC from data the
  attacker supplied.
- **The recipe** (slide 54): identify data transfers you control; send a sled of pointers
  to your shellcode; glitch during *any* `memcpy`; get PC control. Mune's phrasing: "A
  stack overflow…without SW vulns."
- **Secure boot, defeated before the signature check** (slides 55–57). Flash holds
  payload, then a sled of `img_addr` pointers, then the signature. Glitch during the
  transfer of the pointer sled; PC becomes `img_addr`; control flow is hijacked and the
  software countermeasures — and the signature verification — are never executed. The
  stated key points: "SW-based countermeasures completely ineffective: countermeasures
  code not executed"; the attack "does NOT target checks. Is unrelated to checks location
  (weak locality)"; it "can target ANY data transfer before SW checks"; "very hard to
  protect against. Applicable to FI-resistant targets."
- **What the standard countermeasures assume, and why that is the flaw.** Multiple checks
  assume one glitch is needed per check. Random delays around critical checks assume the
  glitch must hit a specific instruction at a specific time. Both are widely used in
  industry and academia, both reduce the success rate of an attack aimed at a check, and
  neither touches an attack that never goes near one.
- **Two common beliefs named as wrong** (slide 29). "'Software is vulnerable to FI':
  Wrong. Hardware is." And: source code review is widely considered a proper tool for
  spotting FI vulnerabilities, and is not.
- **The observer's challenge** (slide 18). Four nested sets: all faults introduced in a
  system ⊃ faults that *can* be observed ⊃ faults that *are* observed ⊃ faults useful for
  an attack. "Describing all the faults actually introduced in a system is possibly
  infeasible: we need to observe them to identify them. Still, it may be possible to
  formally describe fault models geared toward specific attacks."
- **Two models offered.** The Fault Injection Reference Model: Activate → Inject (attack
  technique) → physics manipulation → Glitch (parameters) → hardware vulnerability → Fault
  (fault model) → digital/computational effects → Exploit → Goal. And a fault propagation
  model after Yuce, Schaumont and Witteman (2018) — Physical → Circuit → microarchitecture
  → software instructions → execution — which Mune extends with a **Subsystem** layer
  (OTP, JTAG, CPU, RNG) because attacks on non-CPU subsystems do not fit a CPU-centric
  model. The cited instance is Raelize's "Breaking SoC Security by Glitching OTP Data
  Transfers" (Hardwear.io USA 2022).
- **Data outlives its scope** (slide 52). Attacker data lingers in registers across
  function boundaries; even once logically out of scope it remains available, so an attack
  may succeed at a later point in the execution flow than the transfer itself.
- **Non-executable memory does not close it** (slide 58). With PC control a ROP chain
  starts; multiple glitches can be combined when sufficiently separated in time; useful
  gadgets include jumping to any infinite loop at a convenient location, or re-entering
  `memcpy` to transfer the payload repeatedly.
- **Four open questions** (slides 60–63): is instruction skipping a proper subset of
  instruction corruption, and can an experiment settle it; can attacker data be
  distinguished from good data during a transfer *without any knowledge of the data
  structure*; can PC control be shown obtainable on all architectures by corrupting a
  limited number of instructions, and would sanitising registers as they go out of scope
  limit the opportunity, at what cost; and how many other fault models are missing — could
  one formally describe, for a single function and attacker-controlled data, all the ways
  to obtain PC control, and could an ISA be designed (Hamming distance in instruction
  encoding) to make instruction corruption much harder.
- **The closing framing** (slide 65): "FI makes data-based attacks possible on software,
  without any parser being involved. Languages and systems are typically not designed to
  withstand recent fault injection attacks."
- Earlier deployments of the technique are named: privilege escalation from user to kernel
  in Linux (BlueHat v17), bypassing encrypted secure boot (BlueHat IL 2019), and taking
  control of an AUTOSAR ECU (escar USA 2019).

## Generalizes

**Where a physical adversary is in the threat model, source review cannot establish the
recognizer boundary, and the audit should say so in Scope rather than imply otherwise.**
This is the finding an auditor can act on. Every conclusion the skill reaches — full
recognition completes here, this type can only hold valid input, nothing acts on the input
before the accept decision — assumes the instructions execute as written. Instruction
corruption breaks that assumption without touching any of the artifacts an audit reads. So
for an embedded target with an attacker who has physical access, the honest report says:
the recognizer boundary is enforceable against a remote adversary and not against a local
one, and the second case needs hardware analysis this audit did not do.

**Do not credit a software fault-injection countermeasure as a defence.** Double-checking
a comparison, re-reading a flag, and inserting random delays around critical code appear
in embedded codebases and read like diligence. Mune's result is that they defend against a
fault model that does not describe what glitches do, and that the attack they miss reaches
PC control before any of them executes. If an audit encounters such code, the correct note
is that it raises the cost of one attack shape and does nothing about the general one —
not that the code is "FI-hardened".

**The content of a data transfer is security-relevant even when the transfer is content-
agnostic.** The standing assumption in review is that a copy is safe once the destination,
source, and length are checked; what is being copied is the caller's problem. This inverts
that. On an FI-exposed target, any `memcpy` of attacker-controlled bytes is an
exploitation primitive whose payload is the *contents*, and a sled of pointers is a valid
exploit against a program with no memory-safety bug at all. Where an audit inventories
attacker-controlled byte streams in Step 1, that inventory is also the list of
fault-injection targets.

**Data outliving its scope is a real exposure, and register hygiene is a recommendation
with a name now.** Bionic's `memcpy` leaving copied words in x6 and x7 across the `ret` is
not a bug by any software criterion, and it is the whole attack. The transferable audit
question is narrow and answerable: does attacker-controlled data remain in callee-saved or
temporary registers, or in stack slots, after the function that handled it returns? Mune
poses clearing them as an open question with an unmeasured cost, so this is a question to
raise, not a fix to demand.

**The weird machine here is one level below the ones the skill hunts, and the ingredients
still hold.** The instructions are glitches, the interpreter is the instruction decoder,
and the state is whatever the registers hold. It is worth knowing that the framing extends
this far down, and worth resisting the temptation to import it: this is not accidental
programmability in a parser, and describing it in a report about input handling would be a
category error unless physical access is genuinely in scope. The one substantive borrowing
is the closing observation — a data-driven attack with no parser in it at all — which
marks the boundary of what a langsec audit can claim to cover.

**Your fault model is bounded by your instrumentation, and so is every threat model
derived from observation.** The four nested sets — faults introduced, observable,
observed, useful — are a clean statement of a general problem. An empirically derived
model of what an attacker can do describes the subset your measurement apparatus could
see, and the gap between that and reality is invisible by construction. The same shape
appears wherever a corpus, a fuzzing run, or a set of collected traffic stands in for the
space of possible inputs.

## Specific

Everything technical is specific to hardware fault injection: the glitch techniques, the
encodings, the ARM32 `ldm`/`stm` and ARMv8 `RET` register fields, the Bionic `memcpy`
sequence, the Xtensa test harness, the FIRM stages, and the pointer-sled recipe. None of
it transfers to a remote-input threat model, and the ISA-design and register-sanitisation
questions are for silicon and toolchain designers, not for an auditor of input-handling
code.

## Audit actions

- Establish in Scope whether a physical adversary is in the threat model. If yes, state
  that the audit's conclusions about the recognizer boundary hold only against a remote
  adversary, and that hardware fault injection defeats them independently of anything in
  the source.
- Where an embedded codebase contains double-checked comparisons, redundant flag reads, or
  deliberate random delays around security decisions, record what they are for and do not
  count them as fault-injection resistance. Note that they address the
  instruction-skipping model and that the current understanding is instruction corruption.
- Where a data transfer moves attacker-controlled bytes on a device with physical
  exposure, note it as a fault-injection target in its own right, separately from anything
  about the parser downstream. The parameter checks are irrelevant to that exposure.
- Ask whether attacker-controlled data persists in registers or stack slots after the
  handling function returns. Raise it as an open question; the cost of clearing it is not
  established.
- Where a signature or secure-boot check is the security argument for accepting an
  artifact, note that on an FI-exposed device the check can be bypassed by hijacking
  control flow before it runs, so "the image is signed" is a claim about a remote
  adversary only. This is the hardware version of the skill's existing point that
  authentication is not recognition.
- Where a threat model or fault model is presented as empirically derived, ask what the
  instrumentation could observe, and treat the unobservable region as unmodelled rather
  than absent.

## Rules

None of the three, directly. The keynote's own point is that this attack class involves no
parser: the bytes reach the instruction decoder through a physical channel rather than
through a recognizer, so there is no input language to weaken, no recognition to complete,
and no two components to disagree. The nearest connection is a **limit on Rule 2** — full
recognition before processing is a property of the program as written, and instruction
corruption makes the executed program different from the written one, so the rule's
guarantee is void against this adversary. That limit belongs in a report's Scope section
rather than in a finding.

## Limits

- Slides only, and largely a synthesis of the authors' consulting and conference work
  rather than a study. No paper accompanies it in this corpus.
- The refutation of instruction skipping rests on **one experiment on one target** — an
  unrolled `add` loop, apparently on an Xtensa core — with the results presented as
  grouped response values in charts whose data does not survive text extraction. No
  counts, no rates, no per-parameter breakdown, and no repetition on other architectures
  is reported. Mune poses "can experiments be designed to actually prove/disprove" the
  subsumption claim as an open question, so the deck does not consider it settled either.
- "Most chips are affected by this fault model" is asserted with no population, and "which
  bits can be controlled, and how, depends on the target".
- Success rates are given for nothing. There is no statement of how many glitch attempts
  are needed, how reproducible the PC-control attacks are, or what equipment they require.
- The Bionic `memcpy` example is a single library at a single version, and the register
  numbers depend on the compiled code.
- The claim that software countermeasures are "completely ineffective" is scoped to this
  attack class; the deck also says those countermeasures do reduce success rates against
  the attacks they were designed for.
- Nothing here concerns parsing, formats, protocols, or input languages, and the keynote
  says so outright. Every use of it in an audit is a scope statement or a calibration, not
  a finding.

## Existing coverage

- `weird-machines.md` is the only file that touches this territory, and only in passing:
  it lists "hardware-adjacent structures interpreted by the machine itself, including page
  tables and descriptor tables, which have been shown to compute without executing any
  instructions." Nothing in the tree discusses fault injection, physical adversaries, or
  the possibility that the executed instruction stream differs from the written one.
- `SKILL.md`'s Scope section tells the auditor to fix which byte streams are attacker-
  controlled and where they cross the trust boundary. It does not ask whether the
  adversary has physical access, and that is the one place this keynote argues a question
  is missing.
- `SKILL.md` Step 3 already has "Authentication is not recognition"; the secure-boot
  bypass is the hardware instance of the same sentence and needs no new machinery to
  state.
- `reporting.md`'s Scope section — "what was examined, what was not, and what was assumed"
  — is where the physical-adversary caveat belongs; the file does not currently name it as
  one of the assumptions to state.
- `grammar-inference.md`'s approximation-direction material is the closest analogue to the
  observer's challenge: both are about what an empirically derived model can and cannot
  support. The fault-model version is a sharper statement of the same idea and is not
  needed to make the point the file already makes.
- Nothing in the tree covers embedded or bare-metal targets specifically; there is no
  `firmware-idioms.md` or equivalent.

**Clears the bar narrowly, as scope and calibration rather than as technique.** Two things
an auditor would do differently: ask whether a physical adversary is in scope and say what
that voids, and refuse to credit software fault-injection countermeasures as hardening.
The substance of the keynote is hardware security and is outside what this skill audits.
