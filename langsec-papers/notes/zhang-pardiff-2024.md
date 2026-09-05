# zhang-pardiff-2024

## What it is

An invited-talk deck (61 slides) in which Xiangyu Zhang (Purdue) presents his group's
V-SPELLS line of work on recovering protocol formats from parser source code by static
analysis, and on using the recovered formats to find differentials. Two published systems
are covered: **NetLifter** (Shi, Shao, Ye, Zheng and Zhang, CCS 2023), which lifts a
network protocol implementation to a precise format specification, and **ParDiff** (Zheng,
Shi, Liu, Xu, Yu, Liu, Wei and Zhang, OOPSLA 2024), which lifts two implementations of the
same protocol and diffs them. The central move is that a parser's **path condition**
already contains the format: which byte indices are combined into one value gives field
boundaries and endianness, and the constraint over that value gives the field's semantics.
A path condition in disjunctive normal form maps directly onto a BNF with one alternative
per disjunct and the conjuncts as assertions on it. ParDiff then converts each lifted
specification into a symbolic finite automaton whose transitions are ordered by
constrained buffer index, and runs a synchronized bisimulation between two such automata
to find where they diverge and to localize each divergence to a statement.

## Claims and figures

- **Observation 1: a path condition implies both syntax and semantics** (slides 26–32).
  Syntax means endianness and field boundaries — how a message is partitioned into fields.
  Semantics is split into high level (does a field represent a length?) and low level
  (single-field constraints and cross-field constraints). The worked example is three
  lines: `int16_t length = pkt[1] << 8 | pkt[0]; if (length != 10) return ERROR; return
  SUCCESS;` yields path condition `pkt[1]pkt[0] == 10`, from which the syntax is
  "little-endianness, first two bytes is a field" and the semantics is "the first field is
  length, which must equal 10."
- **Observation 2: a path condition converts to BNF** (slides 33–39). For a parser
  branching on `pkt[0]` and asserting on a value derived from `pkt[1]`, the condition
  `(pkt[0] = 0 ∧ pkt[1] + 1 = 0) ∨ (pkt[0] ≠ 0 ∧ pkt[1] - 1 = 0)` becomes two productions
  `pkt₁ → pkt[0] pkt[1]` and `pkt₂ → pkt[0] pkt[1]`, each carrying its own asserts, with
  `pkt → pkt₁ | pkt₂`. Named local variables in the code become the nonterminal names, so
  the recovered grammar reads with the programmer's field names.
- **Challenge 1: path explosion; solution: localized path sensitivity** (slides 40–44). A
  parser handling `pkt[0..2]` and then `pkt[3..5]` with the same structure has 16 paths of
  length 4 over the whole buffer, but 4 paths of length 2 for each half; analysing the two
  ranges independently and concatenating their grammars gives `pkt → pkt[0..2] pkt[3..5]`.
  The reduction is possible only where the byte ranges are genuinely independent.
- **Challenge 2: disordered path conditions; solution: a reordering algorithm** (slides
  45–52). The order in which code constrains bytes need not be the order the bytes appear
  in the message: `{ (pkt[7] = 0 ∧ pkt[6] + 1 = 0) ∨ (pkt[8] ≠ 0 ∧ pkt[6] - 1 = 0) } ∧
  pkt[5] = 0` has to be reordered into `pkt[5] = 0 ∧ { (pkt[6] + 1 = 0 ∧ pkt[7] = 0) ∨
  (pkt[6] - 1 = 0 ∧ pkt[8] ≠ 0) }` before it reads as a left-to-right grammar. The two
  alternatives then turn out to have different lengths — one covers `pkt[6] pkt[7]`, the
  other `pkt[6] pkt[7] pkt[8]`.
- **Why an SMT solver is not enough** (slide 53). "Directly using SMT Solver to check if
  [spec₁] ≠ [spec₂] cannot precisely locate difference." Two named consequences: it is
  hard to locate the bug in source code, and it cannot find multiple bugs. Hence the
  automaton construction and the bisimulation, which walk the two specifications in
  lockstep and yield a per-divergence trace that localizes to a statement.
- **ParDiff results** (slide 17): "Found 41 logical bugs in mature real-world protocol
  repos," where a logical bug is defined as a "missing- or incorrect-implementation of
  protocol format specifications."
- **NetLifter results** (slide 14): using the lifted format to constrain a protocol fuzzer
  so it stops generating packets that die at the first length check gave a branch-coverage
  improvement of **20% to 260%** over the baselines and found **53 zero-days, including
  CVEs**. The motivating code is `if (packet[0] != packet_length) { return ERROR; }`
  sitting in front of all the business logic.
- **The case for static over dynamic** (slides 18–25). Most existing format reverse
  engineering — AutoFormat, Tupni, Polyglot, Reformat, Dispatcher, Gopinath et al. FSE'20,
  Höschele and Zeller ASE'16 — is dynamic and "imprecise due to approximation". Static
  analysis has high coverage, "does not rely on any inputs", and has rich code
  information; its challenge is achieving precision despite static approximation.
- **The motivation** (slide 22): "Formal formats are not available. Many works like
  FrameShifter [USENIX Security '22] still rely on manually built formats."
- **The summary claim** (slides 58–59): static analysis for protocol format reverse
  engineering with "High Recall (Coverage): Close to 100%", "High Precision: Close to
  100%", "High Efficiency: < 1min", and "Parser differential can be achieved by ordered
  SFAs and synchronized bi-simulation."
- **Future work** (slide 60): domain-specific analysis over lifted models rather than
  general program analysis, applied to smart contracts and robotic vehicle modelling, with
  "LLM based lifting" named as a route.

## Generalizes

**Static lifting from parser source is a sixth way to recover a grammar, and it produces a
different artifact from the five already catalogued.** `grammar-inference.md` enumerates
corpus mining, automaton learning, sequence models, fuzzing, and transcribing the
specification, each with its approximation direction. Reading the accept-set out of the
code's path conditions belongs in that list, and its properties are distinct: it needs no
inputs at all, so it is not bounded by any corpus or by a harness's alphabet; it recovers
field names from local variables, which none of the dynamic methods do; and its errors
come from static approximation rather than from unobserved traffic. Its direction is not
clean — the path-condition extraction is meant to cover all paths, but the localized
path-sensitivity factoring and the reordering step both trade precision for tractability —
so a report using such an artifact has to say which way each approximation ran, and the
deck does not.

**The way a parser assembles bytes into a value *is* the field boundary and the
endianness, and this is readable by hand.** Zhang's Observation 1 is a mechanized version
of something an auditor can do while reading code. The set of buffer indices appearing in
one expression is a field; the shift pattern is the endianness; the comparison the result
feeds is the constraint. This turns Step 1's "name the format and the artifact that
defines it" into something that has an answer even when the answer is "none — defined only
by this code", because the code's expressions *are* the definition and they can be
transcribed. It also gives a way to check a written specification against an
implementation without any test input: transcribe the byte-index expressions and compare
the field table.

**Counting the disjuncts counts the alternatives, and counting the conjuncts counts the
context-sensitivity.** A path condition in DNF has one disjunct per accepted shape and one
conjunct per constraint. That is a mechanical answer to two Step 2 questions the corpus
already asks — how many alternatives does this format really have, and how many
cross-element relationships are there — and it makes both auditable in a hand-written
parser by reading the branch structure and the assertions rather than by reasoning about
the format in the abstract.

**A parser factors into independent byte ranges or it does not, and which one it is
decides almost everything.** The localized path-sensitivity trick works precisely where
disjoint regions of the message constrain each other not at all. That is the same property
the skill's sharpest informal test asks about — whether each element can be validated on
its own — arriving from the analysis side. Where the factoring works, each region is
separately recognizable and the format is closer to the weak end of the ladder; where
every branch can affect every later byte, no factoring exists, the analysis explodes, and
so does any attempt to validate element-locally.

**A parser's constraint order is not the format's field order, and the gap is auditable.**
The reordering algorithm exists because real parsers check `pkt[7]` before `pkt[5]`. Two
things follow for an audit. Any check on a later byte performed before an earlier one
means the parser is not consuming the message left to right, which rules out streaming
recognition and means the whole message must be buffered — worth confirming against what
the code actually does with partial input. And a re-ordered constraint set is where a
check can end up guarding the wrong branch after a refactor, because nothing in the source
records that the order was significant.

**Asking an SMT solver whether two parsers differ answers the wrong question.** Slide 53
is the most immediately usable sentence in the deck for report-writing. An equivalence
query returns one witness, cannot enumerate the disagreements, and cannot say which line
produced one. Where a project proposes to establish that two implementations agree by
encoding both and asking a solver, the response is that a satisfying assignment is not a
bug list, and that a structure walked in lockstep — automata, grammars, or two staged
parsers compared stage by stage — is what yields localized, multiple findings. This is
`differentials.md`'s "compare parse trees, not verdicts" one level up: compare the two
accept-sets *structurally*, not by asking whether they are equal.

**A recovered format makes a fuzzer stop wasting its budget on the first length check.**
The NetLifter framing is worth carrying into recommendations: where fuzzing a protocol
implementation yields poor coverage, the usual cause is a validity gate near the entry
point that almost every random mutation fails, and the fix is to give the generator enough
of the format to get past it. The 20–260% branch coverage figure is the evidence that this
is worth doing, though it is a range over unnamed baselines and targets.

## Specific

The path-condition extraction, the localized path-sensitivity factoring, the reordering
algorithm, the symbolic finite automaton construction ordered by constrained buffer index,
and the synchronized bisimulation are ParDiff's and NetLifter's, and the deck refers to
the papers for all of them ("refer to our paper for details" appears twice). The scope is
network protocol parsers written in C and analysed through LLVM; nothing is claimed about
file-format parsers, textual formats, or parsers in memory-safe languages. The definition
of a "logical bug" as a missing or incorrect implementation of a format specification is
this work's, and it presupposes a specification to be missing from.

## Audit actions

- When a hand-written binary parser has no written grammar, transcribe it from the code's
  own expressions: for each branch, the buffer indices combined into one value are a
  field, the shift pattern is the endianness, and the comparison is the constraint. The
  result is the accepted language, in the format's own field names, without running
  anything.
- Count the branches on message content and the assertions over multiple fields. The first
  number is how many message shapes the parser accepts; the second is how
  context-sensitive the format is. Both are Step 2 answers and both are countable.
- Check whether the parser's constraints factor into independent byte ranges. If they do,
  say which, and each range is separately validatable. If they do not, element-local
  validation is incomplete by construction and the report should say so.
- Look for constraints applied out of message order — a check on a later field before an
  earlier one. It means the parser is not a left-to-right recognizer, so streaming is not
  available, and the ordering dependence is undocumented.
- Where a validity gate sits at the entry point and fuzzing coverage is poor, recommend
  supplying the generator with the format rather than more fuzzing time.
- Where someone proposes to prove two parsers equivalent with a solver, ask how the result
  will be turned into a list of located findings. One counterexample is not a bug list,
  and an unsatisfiable query over an approximated encoding is not a proof of agreement.
- Where two implementations of one protocol exist in scope, recovering both accept-sets
  and comparing them structurally is available as an approach; `differentials.md` treats
  the comparison and this is where the inputs to it come from.

## Rules

**Rule 3** is the target: ParDiff exists to find where two implementations of one protocol
disagree, and the 41 bugs are exactly that. **Rule 1** through the recovered artifact — a
lifted BNF plus constraints is a statement of where on the ladder the implemented language
actually sits, and the number of disjuncts and cross-field constraints is the measurement.
**Rule 2** only indirectly, through the observation that constraint order in the code need
not be message order.

## Limits

- Slides for two published papers, not a paper. Every method claim points at CCS 2023 or
  OOPSLA 2024; the deck states the ideas and shows the reductions on three-line examples.
- **The headline evaluation numbers are unquantified on the slides.** "Precision close to
  100%, recall close to 100%, under one minute" appears as a summary bullet with no table,
  no benchmark set, no baseline, and no definition of what precision and recall are
  measured against. Do not quote those figures.
- "41 logical bugs" and "53 zero-days" are counts without a denominator: no statement of
  how many repositories or protocols were analysed, how many candidate differences were
  triaged, or what the false-positive rate was. The 20–260% coverage improvement is a
  range over unnamed baselines.
- A "logical bug" is defined relative to a format specification, and the motivation slide
  says formal formats are not available. What the found bugs were measured against is not
  stated on the slides.
- The approach is scoped to network protocol parsers analysed statically from source.
  Nothing addresses binary-only targets, formats with random access or offsets, recursive
  or self-describing structures, or parsers whose behaviour depends on negotiated session
  state — the last of which the same group's later PARVAL work names explicitly as the
  case where parser isolation breaks.
- Localized path sensitivity is a soundness trade: analysing byte ranges independently and
  concatenating discards any constraint that crosses the boundary. The deck does not say
  what happens when the ranges are not independent, and defers to the paper.
- The lifted format describes the implementation, not the protocol. Everything
  `grammar-inference.md` says about what an inferred artifact is good for applies: its
  value is comparison, never authority.

## Existing coverage

- `grammar-inference.md`, "What each method actually produces", lists corpus mining,
  automaton learning, sequence models, fuzzing and specification transcription. **Static
  lifting from parser source is not among them**, and it has different properties from all
  five — no input dependence, field names recovered, approximation from the analysis
  rather than from the corpus. Its "Which direction the approximation runs" section names
  sound static analysis as the over-approximating case generically but does not describe
  this method.
- `differentials.md`, "Testing for disagreement", offers round-trip idempotence,
  byte-level canonicality, differential fuzzing and accept-set diffing. Lifting two
  implementations and bisimulating their automata is a static route to accept-set diffing,
  and the reason a bare SMT equivalence query is not a substitute is not stated anywhere
  in the tree.
- `context-sensitivity.md` has the informal tests and the cross-element-relationship
  counting; the DNF reading gives a mechanical way to perform both against a hand-written
  parser.
- [[zheng-parval-2025]] is the same group's later LLM-based work and already sits in the
  corpus; it uses NetLifter's LLVM-based identification of parsing-relevant instructions
  to establish its own ground truth, so the two notes should be read together — PARVAL
  diffs code against an RFC, ParDiff diffs code against code.
- `session-languages.md` is where the negotiated-state limitation belongs, and nothing in
  this deck bears on session languages at all.
- `filters-and-detectors.md` is unaffected; this is analysis tooling, not a filter.

**Clears the bar.** Two durable additions: static lifting as a grammar-recovery method
with its own approximation profile, and the reason a solver equivalence query does not
produce a bug list. The by-hand version of Observation 1 — read the field boundaries and
endianness out of the byte-index expressions — is usable in any audit of a hand-written
binary parser.
