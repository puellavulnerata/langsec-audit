# ali-microparse-2022

## What it is

Sameed Ali and Sean Smith (Dartmouth), *A Secure Parser Generation Framework for IoT
Protocols on Microcontrollers*, LangSec / IEEE SPW 2022. This is the finished version of
the work-in-progress noted in [[ali-verified-parser-generator-2021]] — same authors, same
motivation (the SweynTooth BLE link-layer parser bugs), same Clojure parser description
language, same Frama-C verification, same Ubertooth One deployment, same 5% firmware-size
result, same hand-crafted nRF52840 attack evaluation. Read that note first; most of what
is generalizable here is already in it. Two things changed, and both matter more than the
paper treats them as mattering. The language, now named Microparse, gained a fifth
construct: CASE, which selects a payload grammar from the value parsed by a preceding TAG.
That is exactly the OR-with-predicates gap the 2021 paper named as the reason it had not
described the actual shape of BLE LL. And the code generation strategy changed: instead of
one generic verified simulator executing a grammar encoded as data, the compiler now emits
straight-line C that calls a small library of verified per-construct functions.

## Claims and figures

- **CASE is the new construct** (§2.1, §2.3). `gen-case` takes a TAG construct and a
  dictionary mapping tag values to the parsers to run for each. It "captures the
  dependencies within a grammar such as partial grammars which are conditioned on the
  parsed result of another field," and also expresses optional fields (Figure 4).
- **CASE compiles to nothing verified** (§3.1, Figure 8). The paper is explicit: "The
  gen-case of Microparse does not correspond to any function in the C code. Instead this
  Microparse function results in a switch statement in the C code," conditioned on the
  integer the tag parser returned, with the per-tag payload parsers inlined in the arms.
  The other four constructs each map to a Frama-C-verified library function (`tag_cons`,
  `len_cons`, `repeat_cons`). The construct that carries the format's context sensitivity
  is the one with no verified counterpart.
- **The verified perimeter moved, and shrank** (§3.1, §4, §5). In the 2021 design one
  generic simulator was verified and every grammar rode through it as data, so the proof
  was grammar-independent and covered execution of any emitted FSM. Here the deployed
  artifact is generated C — a sequence of calls, `if`s and `switch`es — and the proof
  covers only the callees. Nothing verifies the emitted control flow, and the compiler is
  still unverified. The paper presents this as readability and debuggability improvement:
  "The code is simple and easy to understand as well as it only has function calls to the
  parsing functions and simple if and case statements only."
- **Why the change was made** (§5). Same starting point as 2021 — the FSM encoded as a
  global struct of transition tuples was too large for 16 KB — but a different fix. Rather
  than the implicit binary-tree state labelling of 2021, the compiler now emits
  per-construct function calls, "still equivalent to a large FSM but these smaller
  functions are much more efficient to execute for a resource constrained device."
  Write-once registers still collapse states (Figure 7).
- **The LEN check is exact-consumption** (§3.1). `len_cons` "ensur[es] the number of bytes
  in the len field is exactly the same as the remaining bytes in the input," and halts on
  mismatch. Not "at least *n* bytes available" — exactly *n* remaining, which rejects
  trailing data by construction and bounds the automaton's remaining transitions to the
  value read.
- **The readability figure the PDL is justified by** (§6.2): for an *n*-bit length field,
  a regular expression for the LEN construct requires 2ⁿ repetitions of a nearly identical
  subexpression, one per possible length. The class is regular either way; the encoding is
  what nobody can read or review.
- **The bound is still assumed, not derived** (§1, §2.2): finite maximum length values are
  what make the FSM construction available at all, "albeit a very large one," and the
  justification is that most binary formats cap packet size.
- **Same numbers as 2021** (§6.1): 5% firmware image growth on the Ubertooth One (ARM
  Cortex-M3, 16 KB RAM); malformed packets from an nRF52840 carrying invalid tag values,
  oversized lengths, truncated packets and out-of-grammar packet types were all rejected;
  parsing is O(n), one bit or byte per transition (§3.2). Frama-C annotations assert
  termination, non-zero input buffer, valid array elements, and no writes to non-local
  memory (§4).
- **Deployment shape** (§6.1): "The packet is processed if the validator accepts the
  packet." The validator gates the raw `uint8_t` array; the firmware then reads the PDU
  type, length and payload itself.
- **Availability** (§Availability): `github.com/microparse/microparse` and
  `github.com/microparse/ubertooth`.

## Generalizes

Most of the generalizable material is in [[ali-verified-parser-generator-2021]] — the
small-bound refinement to "bounding a field does not lower the class usefully," the
alphabet-no-coarser-than-the-smallest-field rule, write-once registers versus free
counters, enumerated tag values belonging inside the recognizer, surface syntax as a
property of the grammar artifact, and retrofitting a costed recognizer in front of
unpatchable firmware. Three things are new or sharpened here.

**When a verified generator gains the construct that carries the format's context
sensitivity, check whether the new construct is inside the proof.** It was not, here. The
progression is worth recognizing as a pattern rather than as a fact about Microparse: the
constructs a formalism verifies first are the ones that are easy to verify — fixed-width
fields, enumerations, counted repetition — and the dependent construct, the one where a
value read from the input decides how the rest is read, arrives last and arrives as
generated glue. Ask which constructs of a DSL have verified runtime counterparts and which
compile to host-language control flow, and expect the answer to correlate with which ones
are context-sensitive.

**"Verified" can regress between versions of the same toolkit without anyone saying so.**
Moving from an interpreter over grammar-as-data to generated code calling verified
primitives makes the output more readable and moves the emitted control flow outside the
proof. Both papers say "verified"; they do not mean the same thing. Where a project cites
a verification claim, pin it to a version, and re-ask the three questions from
`parser-combinators.md` each time the code generation strategy changes.

**Require exactly *n* bytes remaining at the close of a length-delimited region, not at
least *n*.** `len_cons` is a clean instance: it makes the counter's zero-check at the
close the accept condition, which is the counting-automaton shape from
`context-sensitivity.md` and the `all_consuming` check from `parser-combinators.md`
collapsed into one primitive. Where a codebase checks only at the open, it accepts
trailing data and every layer above it inherits a polyglot host.

## Specific

The BLE link-layer header layout and the PDU value dictionary; Microparse's function names
and Clojure syntax; the `tag_cons`/`len_cons`/`repeat_cons` split; the 2ⁿ figure, which is
about regex ergonomics for binary grammars; the Ubertooth One, Cortex-M3 and 16 KB
numbers.

## Audit actions

- For any generated parser, list the DSL constructs used and, for each, find what it
  compiles to. Constructs that become host-language `switch` or `if` are outside whatever
  verification the toolkit advertises, and they are usually the dependent ones.
- Pin every verification claim to a version and a code-generation strategy. Re-ask which
  artifact is deployed and what the proof covers whenever either changes.
- For every length-delimited region, check the close, not just the open: exactly *n* bytes
  remaining, or at least *n*? "At least" makes the format a polyglot host.
- Where a validator gates raw bytes that the consumer then re-parses, enumerate the two
  parsers' disagreements. Ali's Ubertooth deployment hands the firmware the original array
  on acceptance, so the firmware's own reading of PDU type, length and payload is a second
  model of the format — a Rule 3 obligation created by a Rule 2 fix, and the paper does
  not discuss it.
- A tag field selecting among per-tag payload grammars is type-and-variation dispatch. It
  is a `switch` when the arms are fixed and no state crosses between elements, and it is
  the entrance to `weird-machines.md` when they are not.

## Rules

Rule 1 above all, as in the 2021 paper: the design is a deliberate cap on the recognizer's
power, and the bounded LEN construct is where the ceiling sits. Rule 2 in the deployment.
Rule 3 by omission twice over — the validator and the firmware parse the same bytes
independently, and the paper claims parser equivalence as a benefit of the
language-theoretic approach (§1) without performing any equivalence check.

## Limits

Everything in the 2021 note's Limits section still applies, with these changes and
additions.

- The verification is now weaker, not stronger, than in 2021: the emitted control flow is
  no longer inside any proof, only the callees are. Nothing relates the generated C to the
  Microparse description, nothing relates the Microparse description to the BLE
  specification, and the compiler is unverified.
- The described grammar still covers the header and some payload grammars; the paper says
  the inner sections of payloads are "omitted for brevity" (§2.4). CASE closes the 2021
  expressiveness gap in the language but the demonstrated grammar is still not a complete
  BLE link-layer recognizer, and the accepted language of the deployed validator is not
  stated anywhere.
- The evaluation is unchanged and remains a demonstration: hand-sent malformed packets
  from one transmitter, no count, no fuzzing, no differential test against another BLE
  stack, no false-rejection rate against real traffic, no SweynTooth exploits run.
- The only cost measured is firmware image size (5%). No latency, cycle or throughput
  figure, which matters on a radio path with timing requirements.
- No comparison against Nail, Hammer or EverParse on the same hardware; the claim is only
  that those were not designed for resource-constrained devices.
- Microparse's expressivity is asserted to be no more than an FSM. With CASE inlining
  arbitrary sub-parsers into `switch` arms in emitted C, that is now a claim about the
  compiler's intent rather than a property anything checks.
- The FSM construction depends on a maximum length bound the paper assumes from experience
  rather than surveys or derives from the BLE specification.

## Existing coverage

- [[ali-verified-parser-generator-2021]] is the same work one year earlier and its
  Existing-coverage section applies unchanged: `parser-combinators.md` ("'Verified' is a
  scoped claim; find the scope", the DDL section, the Cloudbleed point),
  `grammar-classification.md` ("Bounding a field does not lower the class in any useful
  sense", "Classify the recognizer too"), `context-sensitivity.md` (the calc-regular
  accumulator construction, which these authors cite and depart from by assuming a bound;
  type-and-variation dispatch as an anti-pattern), `grammar-inference.md`,
  `session-languages.md`, and `shotgun-parsers.md` recipe 6.
- `parser-combinators.md` also already carries the length-dispatch technique from the DNP3
  work — enumerate the finite range of lengths and dispatch, since a finite enumeration of
  lengths is a regular construct — which is the same move Microparse's LEN makes.
- Nothing in `references/` covers embedded or microcontroller targets or resource budgets
  for a generated recognizer; the 2021 note already flags that gap and the 5% figure is
  the same figure.
- This paper's own increment over its predecessor is narrow: the CASE construct landing
  outside the verified perimeter, the verification perimeter shrinking between versions,
  and the exact-consumption LEN check. Everything else is a restatement.
