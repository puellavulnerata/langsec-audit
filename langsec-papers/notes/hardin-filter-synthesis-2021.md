# hardin-filter-synthesis-2021

## What it is

Hardin and Slind (Collins Aerospace) describe the message-filter half of the DARPA CASE
program's "security-enhancing architectural transformations": rather than fix a legacy
parser, insert a synthesized, formally verified well-formedness filter on the channel in
front of it. The system is modelled in AADL; a wizard inserts an empty filter component,
its accepted language is specified at a high level, and the toolchain compiles that
specification to a table-driven recognizer, synthesizes code through a verified compiler
(CakeML, or Restricted Algorithmic C with ACL2 for hardware/software co-design), wraps it
for insertion on a CAmkES/seL4 IPC channel, and produces a proof connecting the
specification to the binary. Three specification languages are worked through — regular
expressions, context-free grammars, and Contiguity Types for self-describing messages — on
one running example, a UAV coordinate message between a ground station and a flight
planner. The companion slide deck carries the contiguity-type semantics and formalization
status that the paper defers to Slind's separate ITP 2021 paper.

## Claims and figures

- The toolchain is five steps (Section I): compile the well-formedness specification to a
  table-driven DFA by instantiating a general compilation theorem in HOL4; synthesize
  matching code by proof-producing synthesis; generate an I/O wrapper for automatic
  insertion on an IPC channel; produce a proof covering **both liveness and safety**, that
  the component lets through exactly the specified messages; emit binary, RTL, or both.
- The filter contract is explicitly two-sided (Section I): "only messages that are
  well-formed are further processed by the system, **and that no well-formed messages are
  dropped**."
- SPLAT's bridging relation (Section IV-A, equation 1) is `r |= SPEC` defined as `∀recd.
  SPEC(recd) ⇔ encode(recd) ∈ L(r)` — a constraint on record *values* holds exactly when
  the encoded byte string is in the regexp's language. Equation (2) adds the auxiliary
  obligations `∀x. decode(encode x) = x` and `∀x y. encode x = encode y ⇒ x = y`:
  invertibility and injectivity of the encoding, needed in the proof of (1) and "further
  evidence that the component will work properly."
- An admission worth quoting (Section IV-B): "such high-level specification of messages
  ignores important aspects of the wire format such as field order, endianess, and
  packing." Those live in separate meta-data. The value-level contract and the byte-level
  language are two artifacts joined by `encode`.
- Regexp expressiveness (Section IV-B): extended with intervals, they cover many message
  formats, including fixed-repetition arrays and Kleene-star indeterminate repetition;
  they cannot express well-formedness that is context-free or beyond.
- The JSON filter (Section V) is a verified DFA-based maximal-munch lexer feeding the
  Vermillion verified LL(1) parser generator (Lasser et al.), with a hand-written CakeML
  parse-table traverser over a previously verified fixed-size stack; the rules used are
  recorded so the parse tree can be rebuilt. Figure 4 gives the full LL(1) grammar used.
  Realized for "a significant subset of JSON" — Unicode complexities deliberately excluded
  (Section V-C).
- A stated design assumption (Section V, footnote 4): "there is some system-defined
  maximum message size, such that the message to be checked can be held all at once in
  memory." The filter buffers rather than streams, on purpose, and says so.
- Because regexps are opaque, the toolchain incorporates **automated test-case
  generation** and the authors encourage validating synthesized code with generated plus
  hand-written cases (Section I). The proof relates specification to code; the tests are
  what check the specification against intent.
- Contiguity Types (Section VI, Figure 6): base types closed under `Recd (f1:τ1)…(fn:τn)`,
  `Array τ exp`, and `Alt bexp τ1 τ2`. The array dimension and the union guard are
  expressions over **L-values naming earlier fields** — `lval = varname | lval[exp] |
  lval.fieldname` (Figure 7) — where an L-value denotes an offset plus a width into the
  message buffer. Worked examples: `{len : u16, elts : char[len]}`; a version union
  `{versionID : u8, versions : if versionID < 7 then {A:i32,B:u16} else {Vec:char[8]}}`;
  and `{Dims : {rows : u32, cols : u32}, Image : u8[Dims.rows * Dims.cols]}` (deck, p.
  24).
- The classification argument for why this needed a new language (Section VI): "variable-
  length fields clearly aren't able to be described by regular or context-free languages.
  (These language classes encompass repetitions of a fixed or unbounded size, but not
  repetitions of a size determined by parts of the input string.)" Context-sensitive
  grammars could in principle; there is little tool support.
- Value constraints are expressible **inside** the type as a zero-width union (deck, p.
  25): `Assert bexp = Union (bexp, SKIP)(¬bexp, VOID)` with `SKIP = Recd []` and `VOID =
  Union (false, u8)` — "if bexp is true, continue without consuming any bytes, else fail."
  Figure 8 uses it for the UAV coordinate's range constraints.
- Union semantics (deck, p. 27): the meaning of `Union (bexp1,τ1)…(bexpn,τn)` is "if there
  is **exactly one** bexpk that evaluates to true, return the language denoted by τk; else
  return the empty language ∅." `Recd` and `Array` are accumulative: later fields'
  meanings depend on earlier values.
- Five algorithms are wanted over contiguity types (deck, p. 26) — decoding, filtering,
  serialization, test generation, and *learning* a type from accepted/rejected message
  sets. Three exist: `decode : τ → bytes → parsetree`, `filter : τ → bytes → bool`,
  `testgen : τ → bytes list`. Learning is named and unimplemented.
- Formalization status (deck, p. 28): the types, matcher and filter are defined in HOL4
  and **proved to terminate**. The correctness statement `match τ bytes = Some θ ⇒ θ(τ) =
  bytes` and the language theorem `(∃θ. match τ bytes = Some θ) ⇔ bytes ∈ Lang(τ)` are
  given, and "this proof effort is underway" — the language-equivalence theorem was not
  proved at publication.
- The verified-compiler escape clause (Section IX): CakeML's correctness theorem
  "preserves semantics up to the fact that the binary can abort if it runs out of memory.
  Hence liveness becomes 'liveness unless we run out of memory'." Unconditional liveness
  is future work.
- The RAC hardware/software path produced a JSON lexer/parser described as "very
  competitive in speed to JSON parsers generated by non-verified parser generators"
  (Section VII-A) — no figure is given. Validation was by comparing C++-compiled RAC
  output against ACL2.
- Related work positions this against Hammer (C combinators tightly integrated with the
  development language) and Parsley (context-sensitive, nested grammars, PDF — "a much
  more difficult problem"). The standalone-filter emphasis is a consequence of the
  mission: legacy components cannot be modified to host a langsec parser.

## Generalizes

**The filter contract has two directions and the second is usually unstated.** "Rejects
everything ill-formed" is half of it; "drops nothing well-formed" is what makes the filter
safe to insert in front of a system that works. `filters-and-detectors.md` states the
security direction — the filter's accepted language must cover the consumer's — and this
is the availability complement, stated as a proof obligation you can ask a vendor for.

**`encode` is the gap between a constraint on values and a language over bytes, and it is
a differential.** A well-formedness rule written over a record (−90 ≤ latitude ≤ 90) says
nothing about byte strings until field order, endianness and packing are fixed. SPLAT
makes the join explicit and demands that the encoding be invertible and injective. Where
it is not, the filter validated an object the consumer will not reconstruct, and two byte
strings decode to the same accepted record. This is the "validation performed on a decoded
form while processing uses the raw form" differential from Step 5, arriving as a theorem
instead of a code smell — and it is the most transferable thing in the paper.

**Self-describing structure reduces to exactly two constructs, which makes it countable.**
An array whose dimension is an expression over earlier fields, and an alternation whose
branch is a boolean over earlier fields. Enumerate both for a wire format and you have
enumerated its context-sensitivity. That is the same move as counting a Parsley
specification's constraints (`parser-combinators.md`), in a shorter form suited to binary
structs rather than document formats.

**"Exactly one guard true, else the empty language" is a design rule worth recommending.**
Hand-written dispatch takes the first matching branch or falls through to a default;
requiring exactly one makes overlapping guards a rejection rather than a silent choice,
and removes a whole differential class at the cost of nothing but strictness.

**Value constraints belong inside the format description.** Encoding a range check as a
zero-width alternative that either continues or fails puts the check inside recognition
rather than downstream of it — Rule 2 expressed in a specification language. The
recommendation transfers to any DDL, schema or combinator library with a guard construct,
and its absence is why range checks end up scattered in processing code.

**A verified toolchain's claim has an escape clause; find it and print it.** Here it is
"liveness unless we run out of memory". Elsewhere it is the excluded subset ("a
significant subset of JSON", no Unicode), the extracted-rather-than-proved artifact, or a
theorem still underway. This is the same discipline `parser-combinators.md` demands of
verification claims, with three fresh instances.

**Test generation from the specification is independent assurance of the specification.**
A proof establishes that the code implements the spec. Nothing in it establishes that the
spec means what the engineer intended, and regexps and generated tables are opaque to
review. Generating positive and negative cases from the same specification and having a
human read them is the only check on that, and its absence is a finding in any
generate-from-a-grammar deployment.

**Buffering the whole message before deciding is a choice, and writing down the maximum
message size is what makes it sound.** Step 3's streaming rule says processing element k
while k+1 is unread is not full recognition; this paper takes the other branch explicitly
and states the assumption that makes it work. A system that buffers with no documented
bound has taken the branch without paying for it.

## Specific

The CASE toolchain names — AADL, AGREE, JKind, Resolute, OSATE, HAMR, CAmkES, seL4 — are
context, not audit actions. So are HOL4, CakeML, ACL2 and the RAC translation of loops to
tail-recursive functions and structs to functional records, and the FPGA demonstration in
the deck (pp. 19–20). The UAV coordinate bounds are an example. The LL(1) JSON grammar in
Figure 4 is a usable artifact but is a grammar for a subset with no Unicode handling, so
it is a starting point rather than a reference.

## Audit actions

- Wherever a validator checks fields of a *decoded* structure, establish that the decode
  is invertible and injective and that the consumer decodes identically. Otherwise the
  check and the use are over different objects, and two byte strings map to one accepted
  value.
- Ask whether the well-formedness specification fixes field order, endianness and packing,
  or whether those live in separate metadata. A value-level contract plus an unpinned
  encoding is two languages with nothing joining them.
- Ask for both halves of a filter's contract and test the second: does it reject anything
  the consumer would have accepted? A filter that causes an availability regression will
  be turned off, which is the real failure mode.
- Enumerate the format's self-describing constructs as two lists — arrays whose length
  comes from an earlier field, and alternations whose branch comes from an earlier field.
  Report the two lists as the format's context-sensitivity.
- For every discriminated union read off the wire, check what happens when no guard
  matches and when more than one matches. Recommend reject-unless-exactly-one.
- Look for value-range and consistency checks sitting after the parse; recommend moving
  them into the format description so they are part of recognition rather than of
  processing.
- Where a recognizer is generated from a specification, ask whether test cases were
  generated from that specification and reviewed by a human. The proof does not check the
  spec.
- Extract the escape clauses from any verified-toolchain claim: what the excluded subset
  is, which artifact is deployed, and what the compiler theorem does not preserve.
- Where the design buffers the whole message, find the documented maximum message size;
  where it streams a format with back-references or trailing fields, apply Step 3's
  streaming rule.
- Where an inserted filter or monitor is proposed as a fix, note that it is new attack
  surface and ask what connects its intended behaviour to its implementation.

## Rules

**Rule 1** — filter insertion narrows the input language reaching a component nobody can
fix, and the three specification languages are an explicit ladder of chosen power: use a
regexp if the format is regular, a CFG if it is context-free, contiguity types only where
the format is genuinely self-describing. **Rule 2** — buffer, recognize completely, then
forward; assertions inside the type put value checks inside recognition. **Rule 3** — the
`encode`/`decode` obligations are the filter-and-consumer agreement condition written as a
theorem, and the paper's whole architecture is an admission that agreement between a new
filter and a legacy consumer cannot be assumed.

## Limits

- Everything is proved *relative to the high-level specification*. Nothing establishes
  that the specification is the right one; the paper adds test generation for exactly that
  reason and says so.
- The regexp path handles only regular well-formedness. The CFG path handles a
  "significant subset" of JSON with Unicode excluded. The contiguity-type path had only
  termination of the matcher and filter proved; the theorem that `match` accepts exactly
  `Lang(τ)` was underway.
- The end-to-end CakeML claim degrades to "liveness unless we run out of memory."
- Wire-format details — field order, endianness, packing — sit outside the AGREE-level
  specification, and their handling is asserted rather than detailed here.
- The design assumes messages fit in memory. There is no streaming story, so nothing here
  applies to a filter on an unbounded stream.
- The one performance claim ("very competitive") carries no measurement in this paper.
- One worked example, one program's toolchain, no corpus, no comparison against
  alternatives, no vulnerability found or prevented. This is a capability demonstration.
- Composition is future work: the paper does not claim that two synthesized components
  composed together retain their guarantees, only that it intends to demonstrate that
  later.

## Existing coverage

- `filters-and-detectors.md` is the home file: it already has the two-accept-set relation,
  transform-rather-than-inspect, fail-closed, and the filter as the most exposed
  component. What it does not have is the second direction of the contract ("drops nothing
  well-formed") or the idea of the filter as a synthesized artifact with its own
  correctness proof.
- `differentials.md` and `shotgun-parsers.md` both warn against fixing a differential with
  a monitor, because a monitor must model the target's processing. A recognizing filter
  that narrows the language and forwards the same bytes is a different object and the
  distinction should be drawn explicitly wherever this material lands.
- `parser-combinators.md` has "'Verified' is a scoped claim; find the scope" with its four
  questions, which apply to this paper unchanged, and the data-definition-language section
  (Parsley, DaeDaLus, Nail, PADS, DFDL, Kaitai) where contiguity types belong.
- `context-sensitivity.md` and `grammar-classification.md` already carry "type determined
  by an earlier field", length-field context-sensitivity, and the class argument;
  contiguity types are a compact enumeration of exactly those two constructs.
- `grammar-classification.md`'s "Writing the grammar down" lists vehicles — ABNF, ASN.1,
  Kaitai, combinators, attribute grammars — and has room for a self-describing-wire-struct
  entry.
- `json-format.md` covers JSON's class and its divergences, including Unicode and lone
  surrogates, which is exactly the part this toolchain excluded.
- Not covered anywhere: the `encode`/`decode` obligations, architectural filter insertion
  as a transformation, spec-derived test generation as validation of the spec, and the
  exactly-one-guard union rule.
