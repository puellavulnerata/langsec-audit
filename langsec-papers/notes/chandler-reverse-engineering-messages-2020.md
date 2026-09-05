# chandler-reverse-engineering-messages-2020

## What it is

Jared Chandler and Kathleen Fisher (Tufts), LangSec 2020, 15 slides. The problem is
recovering the structure of a binary message format from a set of example messages and
nothing else — the analyst's situation with captured malware traffic or equipment whose
specification is lost. The method fixes a small vocabulary of serialization *design
patterns*, searches for a composition of them that explains every message in the sample
simultaneously, recurses on the bytes left unexplained, and rejects any candidate that
would index past the end of any message. The hypothesis space is explored by iterative
deepening. Evaluation is on formats synthesized from the same pattern vocabulary, plus one
botnet command-and-control corpus. DARPA and AFRL funded; explicitly work in progress.

## Claims and figures

- Scope, stated on the second slide: binary messages with variable-length fields. Tags,
  delimited data, and long-distance dependencies are named as related problems and
  excluded.
- The pattern vocabulary, four entries: length-value `L · BYTE[L]`; variable quantity of
  fixed length `Q · (BYTE^K)[Q]`; variable quantity of variable length `Q · (L ·
  BYTE[L])[Q]`; and type-length-value `Q · (T · L · BYTE[L])[Q]`.
- The fitting procedure: apply a single pattern to *all* messages at once; recurse on the
  leftovers; if the pattern indexes off the end of any message, try a different pattern. A
  hypothesis that survives every message is a success.
- Synthetic evaluation, built by permuting design patterns (the example given is `LV ·
  VQVL · VQFW4`), serializing 100 messages per permutation, running the inference, and
  comparing the inferred pattern with the generating one: 16,500 test cases with random
  values gave 99.9% accuracy; 1,434 test cases with values drawn from real network traffic
  gave 99.37% ("How does our approach perform?").
- Botnet C&C commands: two inferred formats are reported for the same corpus — `BYTE,
  BYTE, BYTE, VQFL, TLV` and `BYTE, BYTE, BYTE, VQFL, BYTE, BYTE, LV, BYTE, LV` — over
  messages carrying a constant, a message type, quantities, a type/length/value group, and
  domain-name strings.
- The stated difficulty for a human: bytes at the same offset do not always come from the
  same field or the same type across messages, and real messages run to hundreds or
  thousands of bytes (a 311-byte example is shown as a hex block).
- Next steps named: widen the pattern vocabulary via a protocol taxonomy, parallelize, add
  guided search heuristics.

## Generalizes

The hypothesis space is the transferable part. Those four patterns are close to the whole
framing vocabulary of binary wire formats, so an auditor holding a format with no written
grammar can work region by region and ask which of the four it is: length-value,
type-length-value, count-then-fixed-width, or count-then-variable. Writing that down is a
first draft of the grammar, and it is diffable against the code. A region that fits none
of the four is the interesting finding: its structure is carried by something outside the
framing — an offset, a length from another layer, a checksum, a version, a value from an
earlier message — which is a Step 2 result rather than a gap in anyone's tool.

"Bytes at the same offset are not the same field" is the operational statement of why
offset-based validation of a variable-length format is unsound. It is the same fact
`context-sensitivity.md` argues from language class, reached from the analyst's side and
easier to say to a developer.

The refutation rule transfers directly to reading a parser: a framing hypothesis that runs
past the end of the buffer is *refuted*, not clamped. Code that clamps a length to the
remaining buffer has converted a refuted parse into a successful parse of something no
sender sent.

Everything the method produces is corpus mining, so the under-approximation caveats in
`grammar-inference.md` apply unchanged: the result is a description that every observed
message satisfies, and valid messages nobody happened to send are missing from it.

## Specific

Binary, variable-length, undelimited, tag-free outside the TLV pattern, and free of
long-distance dependencies — the deck says so on its second slide. Text protocols and any
format with file offsets or a directory are out of scope by construction, which is most
document formats. The accuracy figures are specific to formats that the tool's own pattern
grammar generated.

## Audit actions

- When Step 1 finds a binary format with no written grammar, name each region's framing in
  these four terms before reading the parsing code, and treat any region that fits none of
  them as the place where the format's data dependencies live.
- For every length or count field in the parser, determine whether an over-long value is
  refused or clamped. Clamping is the accept-more direction and is a Rule 2 finding.
- Where the framing of a region depends on something other than its own preceding bytes,
  route it: within the message to `context-sensitivity.md`, across messages to
  `session-languages.md`.
- Recommend this class of tooling only with the direction of approximation attached: a
  format inferred from captured traffic is usable as an enforcement whitelist in front of
  the real parser and is not usable as a specification.

## Rules

Rule 1 — the point of naming the framing pattern is to place the format on the ladder,
which is what Step 2 needs. Rule 2 secondarily, through refute-rather-than-clamp.

## Limits

- Everything measured is measured against formats the tool's own vocabulary generated. No
  real protocol was inferred and scored against its published specification, and the
  botnet case reports no ground truth.
- Two different formats are reported as inferred for the same botnet corpus, so the method
  returns a set of consistent hypotheses rather than an answer. The deck does not say how
  many survive in general, how they are ranked, or how an analyst chooses.
- Tags, delimited data and long-distance dependencies are excluded, so nothing here
  addresses offsets, cross-references, or any format whose later bytes reinterpret its
  earlier ones.
- Accuracy is measured against the generating pattern, not against any security property
  of a parser built from the result.
- No statement of how many sample messages are needed; the synthetic runs used 100 per
  format and the deck does not vary that.

## Existing coverage

`grammar-inference.md` covers corpus mining thoroughly — the positive-data-only setting
and Gold's result, the under-approximating direction, the pattern-learner traps (a pattern
cannot be longer than the shortest input string; regular patterns give polynomial
membership where general patterns give an NP-complete test), the sub-language hypothesis,
and the rule that a learned recognizer is a second parser. It has nothing on a fixed
serialization-pattern vocabulary for binary framing, and nothing addressed to the
analyst's per-region question. `context-sensitivity.md` covers length prefixes and has
"'Offset' is not one word". `format-design.md` covers in-band signaling. SKILL.md Step 1
already routes the no-written-grammar case to `grammar-inference.md`.
