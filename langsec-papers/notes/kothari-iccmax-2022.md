# kothari-iccmax-2022

## What it is

Kothari, Anantharaman and Smith (Dartmouth), Hitaj, Mundkur and Shankar (SRI), Li (BAE
FAST Labs), and Diatchki and Harris (Galois) report a three-team DARPA SafeDocs security
review of one clause of a *specification*, not of a codebase: the `calculatorElement` of
iccMAX (ICC.2:2019), the 2019 extension to ICC v4 colour profiles. The calculatorElement
is an embedded stack machine — reverse-Polish operations, eight bytes each (four-byte
signature plus four bytes of operand), reading and writing numbered input, output and
temporary channels, with an if/else and a sel/case/dflt branch construct and a sub-element
invocation that passes arguments on the evaluation stack. It was designed with security
and predictability as explicit goals, documented in a 2020 ICC whitepaper, and
deliberately has no loops and no recursion. The teams captured it independently in PVS, in
ACL2 (via a tabular machine-readable operator description in the style of the Arlington
PDF model), in DaeDaLus, and in Parsley plus Parsley/Rust combinators plus a static
analyzer over the resulting syntax tree, and compared the result against the prose and
against the ICC's own DemoIccMAX reference implementation. The point of the exercise is
what four formalisations disagree about when pointed at the same carefully written
English.

## Claims and figures

Format facts, needed to read the findings (Section III):

- An iccMAX profile is a header, a tag table, and tagged element data. The tag table is a
  four-byte count followed by entries of four-byte signature, four-byte UInt32 offset
  relative to the start of the header, and four-byte UInt32 size. Everything is
  big-endian; elements are padded to a four-byte boundary with at most three NUL bytes.
- `multiProcessElementsType` (MPET) holds a UInt32 count N of processing elements followed
  by a table of N `positionNumber`s — offset and size relative to the start of the MPET
  tag. Processing elements **need not be mutually exclusive: the specification permits
  data to be shared between them** (Section III-D).
- The calculatorElement itself declares UInt16 input channels P, UInt16 output channels Q,
  UInt32 sub-element count E, one `positionNumber` for the main function, and E
  `positionNumber`s for sub-elements. The sum of input, output and temporary channels is
  capped at 65,535, and reserved storage for the data stack "shall be for at least 65 535
  values" (iccMAX-Clause-11.2.1.1).

Findings, all in Section V (Table I lists the seven):

- **The declared resource contract is incomplete (Section V-A).** The element declares its
  input and output channel counts and nothing else. Temporary channel usage, data stack
  size, and computational cost are all determined only by walking the operation stream.
  The authors' recommendation is to declare all three in the encoding so that a
  resource-constrained consumer can decide whether it can afford the element *before*
  validating it, and so a compartmentalised host can size a bounded compartment from the
  declaration; they argue the check stays linear-time because the specification already
  requires a validation pass.
- **The stack bound is stated as a minimum with no maximum (Section V-A2).** 65,535 values
  is a floor on implementations, not a ceiling on programs, and the maximum is therefore
  implementation-defined. Against that, `copy` can increase the stack by large multiples
  of 0xFFFF in a single operation. The asymmetry is explicit: channel access is bounded by
  the encoding at 2*0xFFFF channels per element regardless of operation count (S+T of
  iccMAX-Clause-89), while stack growth is not bounded at all.
- **Terminating is not the same as bounded (Section V-A3).** No loops and no recursion do
  guarantee that every calculatorElement execution finishes, which the authors read as the
  intended anti-DoS property, and they judge that the specification achieves it as stated.
  It buys nothing about *how long*: their template of nested sub-element calls, where each
  f[n] calls f[n-1] twice, executes 2^n operations for a program whose size is linear in
  n. So a bound expressed in terms of program size would constrain almost nothing, and the
  bound worth declaring is a count of executed operations or of floating-point operations.
  The one number that makes this practical: **even though execution time is exponential in
  program size, computing the bound is linear time**, by standard interprocedural analysis
  (they cite Sharir and Pnueli).
- **Branches may have different stack effects, and that is what makes validation hard
  (Section III-E).** iccMAX permits the two arms of a conditional to consume and produce
  different numbers of stack elements. The consequence appears in every implementation:
  SRI's PVS `parseOperation` carries a *minimum and maximum* incoming stack size rather
  than one value, and the Parsley/Rust static analyzer tracks min and max across `if`,
  `if-else` and `sel` rather than enumerating branches. The paper names WebAssembly as the
  contrasting design — the same stack machine shape and the same quick-validation goal,
  but stack signatures on branching operations, which are simpler to validate and give
  more precise bounds.
- **Nested conditionals: the operation count is ambiguous (Section V-B1).** `if 5` says
  five operations belong to the block. Whether operations inside a *nested* `if` count
  toward the outer five was not evident from the prose. The team first implemented an
  entire if-else block as a single instruction; the ICC experts' intended reading is that
  each operation inside a block counts individually, so if the inner condition fails only
  one operation executes, not five.
- **Missing type mappings and missing operators (Sections V-B2, V-B3).** Clause 11.2.1.5
  says the `curv`, `mtx` and `clut` operators "require that the indexed sub-element has
  the appropriate type" without saying which type; `calc` was omitted from the list
  entirely. Separately, the DemoIccMAX sample profiles use four operators — `fJab`,
  `tJab`, `fLab`, `not` — that appear nowhere in the specification.
- **The reference implementation and the specification disagree about a field's width
  (Section V-B4).** The specification gives sub-element invocation a four-byte index.
  DemoIccMAX writes it as two two-byte fields with the second always zero. Files are
  already in circulation and vendors are already building on DemoIccMAX, so the working
  group's options are to amend the specification in several places (invalidating extant
  data) or to accept both readings as an ordered disjunction — a differential written into
  the standard on purpose.
- **Exceptional floating-point values are a differential generator (Section V-B5).** The
  format borrows +INF, -INF and NaN from IEEE 754 but leaves computation *on* them
  implementation-defined. The authors read the intent as confining divergence to
  exceptional outputs — one implementation may yield [1.0, 2.0, +INF] where another yields
  [1.0, 2.0, -INF], but neither should yield [4.0, 5.0, 6.0] against the other's [1.0,
  2.0, 3.0]. Branching defeats that, because the conditional compares the top of stack
  against 0.5: for `x := -1.0/0.0; if x then output(1.0) else output(2.0)`, an
  implementation producing NaN outputs 1.0 and one producing -INF (as IEEE 754 requires)
  outputs 2.0. The numeric results diverge, not only the exceptional ones.
- **Two spec-internal inconsistencies caught only by formalisation (Section V-B6).** The
  `flip` operator's prose says it acts on S+1 elements while the stack-argument and
  stack-result columns of the same table (iccMAX-Table-96) show S+2. And the operations
  field of the function encoding (iccMAX-Table-86) is given a length of 8 where it should
  be 8N. The authors are explicit that ACL2 and PVS caught the first *because the stack
  effect had to be written as a formula* and the ambiguity the English tolerated had no
  formal counterpart.
- **Off-by-one encodings buy nothing and cost overflow guards (Section VI).** Stack
  operations encode selectors S and T as UInt16 but act on S+1 and T+1 elements, so every
  implementation needs integer-overflow guards for no stated benefit.
- **Tool results.** PVS: a recursive-descent parser/analyzer for the element, checked for
  numeric overflow/underflow, termination and type correctness, with executable Common
  Lisp and C generated from it; validating sub-element positions and sizes produced **over
  200 proof obligations, most trivially discharged**; channel-access validity was *not*
  checked. Parsley/Rust plus the static analyzer detected the deliberate stack overflow
  and underflow malformations in the ICC working group's own test profiles. Parsley gained
  two features from the exercise: per-view inherited attributes on the `map-views`
  combinator, and mutually recursive functions, needed because the conditional operations
  make the one-sweep stack-effect check mutually recursive.
- **Motivation (Section I).** Three CVEs in 2021 in ICC profile parsers — CVE-2021-30926,
  CVE-2021-30942, CVE-2021-30917 — left iOS and macOS versions open to arbitrary code
  execution from a crafted image carrying an embedded ICC profile.

The companion slide deck adds an outcome the paper does not report: the ICC revised the
specification in response, adding a metadata structure after the operator table that
declares sub-element position and count, maximum stack size, variable size, and the
maximum number of operations on a code path, plus per-operation costs — the resource
contract, adopted. The same slide records that the floating-point wording was changed to
say arithmetic *should* (not shall) fully implement IEEE 754, which is weaker than what
Section V-B5 asks for and does not close the differential.

## Generalizes

- **An embedded computation should declare its resource requirements in the artifact, and
  validation should check the declaration.** This is the paper's transferable idea and it
  is more specific than "bound your resources": the bound is a *declared field in the
  format*, statically checkable in linear time against the code it describes, so a
  consumer can refuse an element before parsing it and a sandbox can be sized from the
  declaration rather than from a guess. Any format with an embedded VM, expression
  language, or bytecode has this option, and almost none take it.
- **Termination is not a resource bound.** "No loops, no recursion, therefore safe" is a
  claim about halting only. Nested call structure gives exponential work from linear
  program text with no unbounded construct anywhere. The corollary is the useful half:
  where the call graph is acyclic, the cost bound is computable in time linear in the
  program even though the cost itself is exponential, so the check is affordable.
- **Branches that disagree about their stack effect force every validator into interval
  arithmetic.** Wherever a format's control constructs allow arms with different effects
  on a shared resource — stack depth, cursor position, channel count — an exact static
  check is impossible and implementations must track min and max, which is both more code
  and looser bounds. Requiring the arms to agree is a cheap format-level fix; WebAssembly
  is the existence proof.
- **A count field over nestable items is ambiguous until the specification says whether it
  counts immediate or transitive items.** The `if 5` case is generic to every
  length-of-block, number-of-children and item-count field in a nestable structure, and
  the two readings give different parses of the same bytes.
- **When the reference implementation and the specification disagree, the de facto format
  is what the reference implementation emits**, and once files exist the standards body's
  choices are to break them or to standardise the disjunction. Both outcomes are
  differentials; the second is one with a paper trail.
- **Formalisation is a specification-review technique with a distinctive yield.** Prose
  can hold an inconsistency between a sentence and the table beside it indefinitely; a
  stack effect written as an arithmetic formula cannot. Several of the findings here are
  reachable by no other means than someone being forced to write the rule down twice.
- **Bound the parse to a window.** Parsley's *views* — a sub-buffer named by an offset and
  size, with the cursor checked against the view's bounds on every parsing operation, and
  no copying of the underlying buffer — are the discipline the paper generalises as
  "parsing should be limited via buffers" (Section VI). Every offset-and-size pair in the
  format becomes a view, and a parse aimed by a bad offset cannot then run off into
  whatever else is in the file.
- **Elements should appear in the order their table lists them, without gaps or overlaps**
  (Section VI). The paper ties disordered, overlapping or gapped element layouts to
  specification errors, specification-parser differentials, polyglots and exfiltration.

## Specific

- The channel model — numbered input, output and temporary channels, temporary channels
  zeroed per invocation and not passed between MPET elements, the stack as the argument
  and return medium for sub-element invocation — is iccMAX's, and the specific numbers
  (65,535 channels, 65,535 stack values, 2*0xFFFF addressable channels, eight-byte
  operations) do not transfer.
- The four missing operators, the `flip` S+1/S+2 slip, the 8-versus-8N field length, and
  the DemoIccMAX two-byte index are iccMAX defects, useful as instances of general shapes
  and not as facts about anything else.
- The specific claim that iccMAX programs always terminate rests on iccMAX having no loops
  and no recursion. It is not a property of stack machines in colour formats generally.
- That the ICC accepted the resource-contract proposal is a fact about one working group
  with an unshipped extension. The paper's own framing — iccMAX is new and not widely
  deployed, which is why review was worth doing now — is the reason it was possible.

## Audit actions

- Where the format under audit embeds a computation, ask what the artifact **declares**
  about its own resource use, and check every declared bound against the code that
  consumes it. Undeclared stack depth, working memory, and operation count are the three
  to name. Where nothing is declared, the finding is that the consumer must execute or
  simulate the program to learn what it costs, which puts the cost decision after the
  commitment.
- Do not accept "it cannot loop, so it terminates" as a resource argument. Ask for the
  worst-case operation count as a function of artifact size. Nested invocation with an
  acyclic call graph is the shape that gives exponential cost with no loop in sight; the
  grep is for a call, invoke or apply operator whose target is an index into a table in
  the same artifact.
- For any conditional or multi-way branch in an embedded program format, check whether the
  arms are required to agree on their effect on the stack or on any other tracked
  resource. If they are not, check that the validator tracks an interval rather than a
  single value — a validator carrying one stack-depth number through a branch is wrong on
  one arm.
- For every count or length field naming a run of following items where those items can
  nest, establish from the specification whether the count is of immediate or of all
  contained items, and check which one the code implements. Disagreement here is a parse
  differential over well-formed input.
- Grep the reference implementation's own sample and test data for constructs the
  specification does not define, and for fields written at a different width from the
  specification's. Operators present in shipped data and absent from the standard, and a
  32-bit field written as 16 bits plus 16 zero bits, are both findings against the pair.
- Where a format admits IEEE 754 exceptional values, find out whether arithmetic *on* them
  is specified. If it is not, and any control-flow construct can branch on a computed
  value, the divergence is not confined to exceptional outputs: report it as a
  cross-implementation differential over ordinary numeric results. A specification that
  says implementations "should" follow IEEE 754 has not fixed this.
- Where the format lets two index entries point at the same bytes — iccMAX permits
  processing elements to share data — that region is parsed under two types by design.
  Check what the code does when the two types disagree.
- When a parse is aimed by an offset-and-size pair, check that the parse is *bounded* by
  that size and not merely started at that offset: a cursor that can advance past the
  declared extent means every later structure in the file is reachable from a mis-aimed
  parse. This is the greppable form of the "limit parsing via buffers" recommendation.
- Where a specification is the artifact under review rather than code, recommend
  mechanising the parts with arithmetic content — stack effects, field lengths, index
  bounds — in whatever tool the project can maintain. The yield to promise is
  spec-internal inconsistency between prose and tables, which is what a formula cannot
  paper over.
- Read a claim that a parser was verified against what it checked. PVS here proved absence
  of overflow, underflow and out-of-bounds access for positions and sizes, and explicitly
  did not check channel-access validity; the paper says so, and an audit that cites the
  verification without the exclusion overstates it.

## Rules

- **Rule 1.** The whole resource-contract argument is Rule 1 applied to computation rather
  than to grammar: an embedded language should be no more expensive than the job needs,
  and the cost should be declared and checked rather than discovered by running it. The
  terminating-but-exponential result is the sharpest statement of why removing loops does
  not by itself weaken a language enough.
- **Rule 2.** The declared contract is what lets a consumer accept or reject the whole
  element before committing any resource to it, which is Rule 2 at the artifact level; the
  view discipline is Rule 2 at the byte level, keeping a mis-aimed parse inside the extent
  the index declared.
- **Rule 3.** The IEEE 754 exceptional values, the DemoIccMAX index width, the nested
  conditional counting, the missing sub-element type mappings and the four undocumented
  operators are all failures of agreement between components that exchange the same bytes,
  and every one of them originates in the specification rather than in code.

## Limits

- This is a specification review, not a vulnerability study. No exploit, no crash, and no
  measurement of how often any of these constructs appears in real profiles. The three
  2021 ICC CVEs are cited as motivation and are not the authors' findings.
- iccMAX is not widely deployed; the authors say so repeatedly. The available corpus was
  the DemoIccMAX sample profiles, several of which the ICC working group deliberately
  malformed as test cases. There is no wild-corpus base rate for anything here.
- The resource-contract proposal is a proposal in the paper, with the cost argument
  ("linear time, and validation is already required") asserted rather than measured. The
  companion deck reports that the ICC adopted a version of it; neither paper nor deck
  reports a compliant implementation.
- No implementation of the execution-cost bound exists in the paper. The units are left
  open — operations executed, or floating-point operations — and the authors note that
  vectorised operations make per-operation cost vary with the operands, which is precisely
  the part not resolved.
- The DaeDaLus validator deliberately implemented a *stronger* rule than the standard,
  requiring the arms of a conditional to have the same stack effect, on the grounds that
  real profiles would satisfy it. That is an under-approximation adopted for convenience
  and it means one of the four formalisations is not a model of the specification as
  written.
- The teams worked mostly independently, and the paper does not report a systematic
  cross-comparison of what each tool found and missed. There is no claim that the union of
  the four is complete, and no count of what any one of them missed that another caught.
- The four missing operators were discovered because the reference profiles used them — a
  corpus-driven discovery, so it bounds only what DemoIccMAX exercises.

## Existing coverage

- `trust-chains.md` is the closest file and already names **ICC tag tables** in its
  opening list and **ICC's permitted sharing of tag element data** as the worked example
  of legal aliasing being a format-authorised type confusion. Its "chain is not a stack"
  framing, the index-entry cross-checking list, and the staged-versus-on-demand choice
  cover the positional structure of this format; the view/window discipline as an explicit
  recommendation is not there.
- `weird-machines.md` covers embedded VMs and the Interpreter pattern (font hinting
  bytecode, DWARF unwinding, DNP3 object group and variation) and has the calibration
  paragraph about not over-claiming. It does not have the "designed-in, deliberately
  weakened VM still needs a resource contract" case, nor the terminating-but-exponential
  point; its termination material is the note that "a proof of termination is a proof of
  termination and nothing else", which this paper independently instantiates.
- `format-design.md` has the Rule 1 design target, the "ignorable space is carrying
  capacity" section, the error-handling and authentication sections, and a numbered list
  of weakening moves. It has nothing on declaring resource contracts in the encoding, and
  nothing on requiring control-flow arms to agree on their resource effect.
- `parser-combinators.md` already covers Parsley and DaeDaLus by name in its
  data-definition-languages section, including Parsley's attribute grammar, the `scan`
  primitive's polyglot flag, the proof-of-parse idea, and the "verified is a scoped claim"
  checklist — which is exactly the frame for reading the PVS and ACL2 work here. It cites
  Li et al.'s ACL2/Tower PDF work, which is the same machinery the ACL2 team reused here.
  Parsley's *views* are not covered.
- `grammar-inference.md` covers the Arlington PDF model as the transcription case; the
  ACL2 operator table in this paper is the same move applied to a much smaller
  specification, and the file's "keep it in a format that survives ordinary tooling" point
  matches the XML/tabular representation used here.
- `differentials.md` has "duplicated authority", "deciding which language it is", and the
  where-a-second-parser-hides catalogue; `grammar-classification.md` lists embedded
  languages as a red flag. Neither has the floating-point-semantics-left-open case, and
  nothing in the tree currently covers a specification standardising two readings of a
  field on purpose because shipped data uses the wrong one.
- `SKILL.md` Step 7 already names "resources sized by the input" with the safe form being
  "a bound that is a documented property of the format, checked before the resource is
  committed" — this paper is the strongest available worked instance of that sentence, and
  sharpens it by putting the bound in the artifact rather than in the specification.
