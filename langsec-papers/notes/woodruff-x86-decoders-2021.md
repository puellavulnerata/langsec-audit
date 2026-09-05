# woodruff-x86-decoders-2021

## What it is

William Woodruff, Niki Carroll and Sebastiaan Peters (Trail of Bits, George Mason, TU
Eindhoven), LangSec / IEEE SPW 2021. MISHEGOS is a differential fuzzer for x86-64
instruction decoders. The problem is that instruction decoding is the first parse in every
disassembler, sandbox verifier, JIT, antivirus engine and binary translator, and the
x86-64 instruction language is large and irregular enough that no software decoder
implements it exactly; the hardware decoder is the only ground truth for semantics, and it
is not available as an oracle for invalid instructions because validity is host-relative.
The method is to run seven to nine independent software decoders in parallel over the same
candidate byte string, with *no* hardware or reference decoder anywhere in the loop, and
use majority consensus among the peers as the oracle. Inputs come from a novel mutation
strategy: build a 26-byte "maximal instruction candidate" that structurally
over-approximates a valid instruction — structured prefixes, REX and opcode, random
ModR/M, SIB, displacement and immediate — then slide a 15-byte window through it one byte
at a time, so early windows are plausibly structured and later ones are progressively
random. Results are grouped into cohorts (one input, K decoder outputs) and analysed by a
pass pipeline modelled on LLVM's pass planner.

## Claims and figures

- **The taxonomy (§II-A).** Three error kinds, with Table I examples: *over-supporting*,
  accepting an invalid candidate (DynamoRIO decodes `662e4d0f37` as `getsec` where the
  expectation is INVALID); *under-supporting*, rejecting a valid one (Capstone rejects
  `f30f38de18`, `aesenc256kl xmm3, zmmword ptr [rax]`); *mis-supporting*, accepting a
  valid candidate with the wrong length or semantics (libopcodes reads `66650f85df03e6d2`
  as `gs jne 0x3e5` where the expectation is `jnz 0xffffffffd2e603e7`).
- **Exhaustive search is affordable for fixed-width ISAs and not otherwise (§II-B1, Table
  II).** At an optimistic 1 million tests/second: ARMv7 has N=4, |L| = 4.29e9, complete in
  2.98 days; z/Architecture N=6, |L| = 2.81e14, 1.95e5 days; x86-64 N=15, |L| = 1.33e36,
  9.27e26 days — the paper puts it at roughly 2.54e24 years for one decoder. Variable
  length is what destroys it, and the paper notes that failure to compute the correct
  length misdecodes every *subsequent* instruction through misalignment.
- **Prior structured fuzzing looks in one direction only (§II-B2).** CPU-assisted fuzzing
  and FLEECE's inferred structural fuzzing both search for valid instructions decoders
  report invalid, and do not search for invalid instructions decoders report valid. The
  paper judges the second case of equal interest given the spread of binary translation
  and emulation.
- **The "golden decoder" oracle is rejected on evidence (§II-C).** Intel XED, the closest
  thing to a public reference, has a history of erroneous decodings. Paleari et al.'s
  N-version disassembly keeps a hardware decoder as the Nth source and therefore cannot
  separate over-support in a decoder from instructions the particular host CPU does not
  implement. FLEECE re-assembles each decoder's pretty-printed output to compare, which
  demands heavy normalisation and uses one of its own targets (libopcodes) via the GNU
  assembler.
- **Campaign (§IV).** Seven decoders — libopcodes 2.30, Capstone, DynamoRIO, XED, Zydis,
  bddisasm, Iced, at pinned 2021 commits — over 4 hours on 8 dedicated physical cores of
  an Intel Xeon Gold 6140: 130,574,092 cohorts, 39,715,068 after deduplication, 228
  million decoder outputs per hour. Udis86 and fadec were excluded for lack of maintenance
  and obscurity.
- **Status discrepancies (§IV-1).** 15,359,832 cohorts where at least one decoder
  disagreed with peer consensus about *validity*; 17,503,244 unique discrepancies, 1.14
  per cohort. Shares: libopcodes 57%, Capstone 22%, DynamoRIO 19%, and the remaining 2%
  across bddisasm (137,316), XED (48,933), Iced (48,942), Zydis (12,365).
- **Size discrepancies (§IV-2).** 3,423,953 cohorts where at least one decoder disagreed
  about instruction *length*; 6,108,755 discrepancies, 1.78 per cohort. Shares: libopcodes
  54%, DynamoRIO 41%, then Capstone (328,527), bddisasm (3,461), XED (1), Iced (1), Zydis
  (0). Manual review found the bddisasm, XED and Iced size discrepancies were all false
  positives produced by libopcodes over-supporting instructions that do not exist.
- **Triage yield (§IV-3).** Two analyses targeted XED against a consensus of bddisasm,
  Zydis and Iced. `xed-overaccept` produced 58,808 discrepancies and *zero* errors in XED
  — all were multi-byte NOP ranges that only XED and Iced decoded consistently, so the
  consensus was wrong. `xed-underaccept` produced 100 discrepancies, reduced by manual
  review to 3 genuine mishandled instructions: XSTORE (VIA), MONTMUL (VIA), SPFLT (Intel
  L10M/KNC), all acknowledged by XED's maintainers.
- **Deduplication is the unsolved part (§V-A1, §V-A2).** The sliding strategy produces
  large volumes of nearly identical results differing only in operands and immediates,
  hard to deduplicate automatically, so human analysis remains essential. Analysis
  throughput, not fuzzing throughput, was the bottleneck that kept the campaign to 4
  hours.
- **Consequences (§I, §V-A4).** Decoder errors are motivated as antivirus false negatives
  (fail-safe on undecodable instructions, or undetected misdecoding), sandbox escapes
  where the sandbox's decoder differs from hardware, JITs emitting exploitable machine
  code from wrong semantics, and binary translators converting benign machine code into
  exploitable code on the target — the last stated as speculation. Domas's schizophrenic
  binaries, malicious on hardware and benign under emulation, are cited as a form of
  format schizophrenia harder to mitigate than ordinary emulator detection, and
  semi-automatic generation of them with MISHEGOS as the gadget finder is listed as future
  work.

## Generalizes

The over-/under-/mis-support taxonomy is a clean vocabulary for accept-set disagreement in
any format: over-support accepts more than the language, under-support rejects what the
language permits, and mis-support accepts the right string and builds the wrong tree. The
third is exactly the parse-tree differential, and the campaign demonstrates why the
distinction pays: status disagreements are verdicts and size disagreements are structure,
and it was the structural comparison that caught the libopcodes and DynamoRIO misdecodings
— the cases where every decoder said "valid" and they disagreed about what.

Peer consensus is a usable oracle when no ground truth exists, and this is the general
answer to "we have no reference implementation, so we cannot difference." It comes with
its own failure mode, demonstrated rather than hypothesised: the entire 58,808-result
`xed-overaccept` finding was the consensus being wrong, and Table V labels both "erroneous
consensus" and "split consensus" cases. A majority vote over a panel is a differential
between the panel and the language, not a specification.

The triage yield is the number to carry into any recommendation to run differential
testing. Four hours of fuzzing produced 17.5 million discrepancies; one targeted analysis
gave 100 candidates and 3 real bugs, another gave 58,808 candidates and none. Disagreement
rate is not defect rate, and the ratio depends on the peer set and on which analysis you
run, not on the fuzzer.

A decoder embedded in a scanner, a sandbox verifier, a JIT or a translator is a filter in
the sense that the requirement is a relation between its accept-set and the hardware's,
and every place they differ is a bypass. That framing transfers to any pipeline where one
component decides and another executes over the same bytes.

The exhaustive-search arithmetic transfers to any input language with a bounded element:
compute |L| and divide by the achievable test rate before assuming exhaustive verification
against a reference is out of reach. It is affordable at the fixed-width end.

The sliding-window strategy transfers to any variable-length self-delimiting element:
over-approximate one element structurally, then present every window of maximum element
length. It manufactures a corpus graded from structured to random without needing a
grammar, and it exercises the length computation specifically, which is the field whose
error propagates to the next element.

## Specific

The 26-byte maximal candidate, the 1-to-15-byte instruction bound, and the
prefix/REX/opcode/ModR/M/SIB/displacement/immediate split that decides which fields get
structured and which get random values are x86-64 facts. So are the named decoders and
their discrepancy shares, which describe those 2021 versions.

Host-relative validity — validity and semantics depending on CPU vendor, feature
availability, operating mode and virtualisation context — is peculiar to x86-64 among the
ISAs tabulated, and it is the reason a hardware decoder cannot serve as a general oracle
here. Alternative encodings (`89h D8h` and `8Bh C3h` both meaning `mov eax, ebx`; legacy
and VEX encodings of the same SIMD operation) are an x86 fact, though "one meaning,
several encodings, and a decoder must accept all of them" is the general canonicality
question.

The worker C ABI and the LLVM-style pass framework are engineering, not findings.

## Audit actions

- Where any component decodes machine code — a sandbox verifier, JIT, emulator, binary
  translator, YARA-style or AV scanner, coverage tool — name the decoder library *and
  version* in the Step 1 inventory and treat it as a parse site whose accept-set must be
  related to the hardware's, not audited in isolation.
- Say which of the three failure directions matters for the component. A scanner is hurt
  by under- and mis-support (false negatives); a verifier that decides whether client code
  is safe is hurt by mis-support, because it reasons about an instruction the hardware
  will execute differently. The direction determines whether over-permissiveness or
  over-strictness is the finding.
- Where a project already runs several implementations over the same input, recommend
  comparing *structure* — decoded length, field spans, the built object — and not just
  success or failure. In this campaign structural disagreements were rarer than verdict
  disagreements (3.4M versus 15.4M cohorts) and denser when they occurred (1.78 versus
  1.14 per cohort), and that is where the real misdecodings sat.
- When recommending differential fuzzing, state the triage cost with these numbers rather
  than promising bugs: raw discrepancy counts in the millions, and a targeted analysis
  yielding 3 confirmed bugs from 100 candidates while another yielded 0 from 58,808.
- Where an analysis compares one implementation against a consensus of peers, require the
  peer set to be named in the report and treat consensus-wrong results as an expected
  category, not a surprise.
- Where the input language's elements are fixed-width and the alphabet small, ask whether
  exhaustive comparison against a reference has been done; compute |L| over the achievable
  test rate before accepting "the space is too large."

## Rules

Rule 3 principally: this is composition failure between components that must agree about
what a byte string means, measured at scale, with the twist that no component is
authoritative.

Rule 1 secondarily: the size and irregularity of the x86-64 instruction language is what
makes exact agreement unreachable, and the corpus's standard move — recognise a defined
subset rather than harden against the whole language — is what a sandbox verifier that
accepts a restricted instruction set is doing.

Rule 2 marginally: a decoder that computes the wrong length hands the wrong bytes to the
next decode, so recognition failed and processing continued over an object nobody sent.

## Limits

- **There is no ground truth anywhere in this work.** Every large number is a count of
  *discrepancies against peer consensus*, not of defects. The only confirmed defects are
  the 3 XED under-accepts acknowledged by maintainers. Nothing licenses reading 17.5M or
  6.1M as bug counts, and the paper does not.
- Deduplication is unsolved and explicitly so, so the discrepancy counts overcount
  distinct root causes by an unknown factor.
- One 4-hour campaign, seven of nine supported decoders, one machine, versions pinned to
  2021 commits and libopcodes release 2.30. The per-decoder shares describe those versions
  and say nothing about later ones.
- No exploit is demonstrated and no vulnerability is reported in any consumer of a
  decoder. The security consequences in §I are motivation; the binary-translator case is
  marked as speculation and schizophrenic-binary generation is future work.
- The input distribution is synthetic and adversarial by construction. Nothing here
  measures how often decoders disagree on real binaries, so this supports no base rate for
  a detector built on decoder disagreement.
- No claim about architectures other than x86-64 beyond the |L| table.

## Existing coverage

- `differentials.md` has the parse-tree differential ("Compare parse trees, not
  verdicts"), which is the same distinction as status-versus-size discrepancies, and
  "Testing for disagreement" already recommends differential fuzzing and accept-set
  diffing — but it assumes an oracle exists ("if a second implementation of the format
  exists anywhere... use it as the oracle") and has no case for a consensus panel with no
  ground truth, and no triage-yield figure anywhere.
- `filters-and-detectors.md` "Disagreement is the stronger signal" already recommends a
  panel of independent parsers and treats disagreements as the langsec-native detector; it
  has no numbers on what fraction of disagreements survive triage, and the base rates it
  does give are for PDF malformation, not for panel disagreement.
- `filters-and-detectors.md` "The requirement is a relation between two accept-sets" is
  where the decoder-in-a-scanner framing belongs; the file's bypass list (encodings,
  versions, recovery, resource limits, format dispatch) has no entry for "the component
  parses a language the protected consumer executes."
- Nothing in the tree mentions instruction decoders, disassembly, N-version disassembly,
  or format schizophrenia; grep for `schizophren`, `instruction decoder`, `N-version` and
  `disassembl` across `references/` and `SKILL.md` returns nothing.
- Polyglots are covered in `grammar-classification.md`, `zip-format.md`, `pdf-format.md`
  and `trust-chains.md`, but as one artifact in two formats, not as one byte string
  decoded two ways by two implementations of the same language.
