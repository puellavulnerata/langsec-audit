# chandler-protobuf-inference-2025

## What it is

Jared Chandler (Dartmouth), *Automatic Schema Inference from Unknown Protobuf Messages*,
LangSec / IEEE SPW 2025. Protobuf's wire format carries a field number and a three-bit
wire type per field and nothing else, so a reverse engineer holding captured messages can
see which fields exist but not whether each is required, optional or repeatable.
Chandler's algorithm recovers exactly that missing piece — what he calls the *arity*
constraints — by counting how many times each field number occurs in each message of a
collection, then reading three tests off the resulting occurrence matrix. Where a field's
wire type is length-delimited, the algorithm recurses into its values as a fresh message
collection and recovers nested subformats the same way. The implementation is a Python
tool, FUBOTORP, which emits a protobuf 2.0 schema. Evaluation is on synthetic collections
with known ground truth, four real-world protobuf datasets, and one 86 MB file of unknown
format from a public forum post.

Three assumptions are stated up front (Section 2): the messages all adhere to a single
schema; they are unencrypted and error-free; and every field of the schema appears at
least once somewhere in the collection.

## Claims and figures

**The three tests, and the asymmetry between them (Section 3.3).** For each field number,
build an occurrence vector holding the number of occurrences in each message. Then:

- OPTIONAL(X) = ∃x ∈ X, x = 0 — some message omitted the field.
- REPEATED(X) = ∃x ∈ X, x > 1 — some message carried it more than once.
- REQUIRED(X) = ∀x ∈ X, x ≠ 0 — no message omitted it.

Chandler calls the first two **formal** and the third a **heuristic**, and states the
reason precisely: "once they are satisfied by a collection of messages, no additional
message can refute or negate them, and the underlying schema must have these constraints."
REQUIRED can always be refuted by the next message. His summary: "once a field is optional
or repeated it will remain so, while a required field only holds for the data so far."
Table 2 walks a four-message sequence in which field 2 goes required → required+repeated →
optional+repeated and field 3 goes required → optional → optional+repeated as messages
arrive.

**Arity inference is DFA refinement (Section 3.3, Figure 5).** OPTIONAL adds ε transitions
between states; REPEATED adds self-loops. The construction is illustrated message by
message.

**Recursion is nearly free (Section 3.5).** Subformat values are serialized as complete
protobuf messages and satisfy the same assumptions, so when a field's wire type is
length-delimited the algorithm treats that field's values as a message collection and runs
itself. If a schema comes back, the field's type becomes that subformat; otherwise it
stays `bytes`.

**The output syntax cannot express what was inferred (Section 3.3).** Protobuf's
`repeated` implicitly means zero or more, so it cannot be combined with `required`; a
field observed always present *and* sometimes repeated has no faithful proto2 spelling.
Chandler suggests emitting the full constraints as annotations.

**Synthetic evaluation (Section 4.2, Table 3).** Layouts of 1, 2, 3, 5, 10 and 20 fields,
with all permutations of the three arities for layouts of three fields or fewer, 100
collections per layout. Optional fields were included with probability 0.50; repeated
fields were generated uniformly with 0 to 9 repetitions, giving a 0.10 probability of
omission. Accuracy is perfect for every layout at **10 messages or more**. Below that it
degrades with field count: at a single message the averages are 0.80 (1 field), 0.74 (2),
0.70 (3), 0.64 (5), 0.61 (10) and 0.54 (20); at five messages, 0.99, 0.98, 0.99, 0.97 and
0.93. The most common error is an optional field inferred as required, followed by
repeated fields inferred as optional or required.

**Real-world datasets (Section 4.3).** GLYPH (three map-glyph files, 10–129 KB), VECTOR
(five vector-tile files, 52–358 KB), GRPC (two messages, 66 and 179 bytes), MTA (six
gRPC-web messages from the Metropolitan Transportation Authority realtime feed, 24–128
KB). All four inferred schemas parsed their input with no errors. Against ground truth the
errors are all in the same direction: GLYPH's `fontstack` was inferred required rather
than repeated because each message carried exactly one; GRPC's `Format` field 3 and
VECTOR's `Format_A` field 5 were inferred required rather than optional because they were
present in every message. Nested structure came out right in every case.

**MTA is the scale result.** Ground truth defines 28 message formats nested up to six
layers deep; from six messages FUBOTORP recovered **22 message formats** and the
accompanying hierarchy. Many ground-truth optional fields and several subformats were
never observed, so the inferred schema has gaps in its field numbering. Chandler notes
that protobuf does not require sequential field numbers but that schemas in practice use
them, so **a gap tells a reverse engineer where an unobserved field is**.

**Out-of-band verification (Section 4.3).** Validating the reference schemas against the
data with `protoc` found that some `fontstack` submessages in GLYPH omit the `range` field
that the reference schema marks required. Chandler's reading is the citable one:
protobuf's wire format is designed so a deserializer can skip fields at will, so "data
divergence may only be discovered if and when a field is deserialized," and "a complete
schema is not needed to deserialize a subset of fields, only a schema which is complete
relative to that subset." He kept the divergent data in the evaluation on the grounds that
these are the conditions real reverse engineering happens under.

**Types are recovered only as far as the wire carries them (Section 4.3).** `string` and
`bytes` and nested messages share wire type 2, so FUBOTORP reports `bytes`. Varints are
reported as `int32`, so ground-truth 64-bit fields come back 32-bit. Packed repeated
fields were not handled by the deserializer used, which accounts for two of the VECTOR
mismatches.

**Case study, the unknown file (Section 4.4).** An 86 MB file from a forum post yielded a
two-message schema, every field repeated. One field carried a domain-name string in almost
every message and, occasionally, a bytestring that deserializes as a protobuf subformat —
and **no valid protobuf schema is consistent with both**. Chandler concludes the field was
being used for two things, and observes that the consuming code must be trying one
deserialization and falling back to the other. The companion deck labels this slide
"Misusing the field."

**Limitations (Section 6).** Protobuf-specific, though the same idea would carry to any
format whose wire encoding names its fields — Chandler suggests the type field of a TLV
encoding as the stand-in. Requires a single schema; mixed schemas produce conflicting
arity constraints, and detecting that to segment a dataset is future work. Protobuf's
append-only/last-one-wins fields, used mainly in on-disk formats, would be read as
repetitions. Field names cannot be recovered at all, since they are not transmitted.

**Related work (Section 5).** Chandler ties the arity asymmetry to Angluin: both positive
and negative examples are needed to learn a format, and here "correctly inferring optional
and repeated arities requires observing the absence of a field, and the repetition
respectively."

## Generalizes

**Statements about a format inferred from observed data split into two kinds, and only one
kind decays.** This is the transferable core, and it is sharper than the corpus's current
treatment of corpus mining. An *existence* claim about variation — this field can be
absent, this field can repeat, this list can be empty, this header can appear twice — is
established permanently by one observation and cannot be refuted by more data. A
*universal* claim about invariance — this field is always present, this element never
repeats, this value is never negative — is never established by any amount of positive
data and is refuted by the next message. Chandler's word for the second is "heuristic". An
auditor holding any description of a format derived from traffic, from logs, from a
fuzzing corpus, or from a developer's recollection can sort its statements into those two
piles, and all the risk is in the second pile. This applies equally to assumptions written
in code comments and to invariants a downstream consumer relies on.

**Within a self-delimiting format, a field's absence is a negative example that positive
data supplies for free.** Gold's result is about learning a language from strings known to
be in it. But a record-structured message that names its own fields carries, for each
field the schema might have, evidence of that field's absence — the message is a positive
example of the language *and* a negative example about the field. That is why arity is
recoverable here when the general result says learning is not. The precondition is exactly
that the wire format identify its fields independently of a schema; a format whose fields
are positional gives none of this, and neither does one where absence is indistinguishable
from a default value.

**A consumer that reads a subset of the fields validates only that subset.** Chandler's
`protoc` finding is the audit action: real deployed data violated the reference schema's
`required` marker for years, and nothing complained, because no component ever
deserialized that message with the full schema. The general form covers every
skip-tolerant format — protobuf, TLV encodings that skip unknown tags, tag-length-value
containers, any parser that seeks past what it does not recognize. Whatever a component's
schema does not mention is unrecognized, not validated, even when the format's own
specification constrains it, and even when it is not an "unknown" field at all. A
component's guarantee is complete only relative to the fields it names.

**A field carrying two different structures across messages is a finding about the sender,
not a gap in the tool.** Where no single schema fits, the format's type discipline has
been abandoned somewhere and the consumer necessarily disambiguates by trying one
interpretation and falling back to another. That fallback is a detector, it is a parser
with a smaller domain, and every implementation gets to draw the line differently.

**Coverage of variation, not corpus size, is what a derived description needs.** The
10-message figure is a consequence of the paper's generation parameters, and the useful
statement of it is the one behind it: the description is right exactly when the corpus
exercises each optional field's absence and each repeated field's repetition at least
once. Ten messages sufficed because omission had probability 0.5 and 0.1 respectively. A
field optional with probability 0.99 needs far more, and no corpus size guarantees
anything.

**Gaps in a numbering that is conventionally dense mark unobserved features, not absent
ones.** True of protobuf field numbers, of any registry of tag values, and of enumerations
where the wire values are assigned sequentially.

## Specific

Protobuf's particular wire types and the fact that types 2 and 0 each cover several schema
types — already in `protobuf-format.md`. The occurrence matrix and Algorithm 1, the
DFA-refinement illustration, FUBOTORP's implementation and output format, the proto2
syntax restriction that `repeated` cannot combine with `required`, the dataset names and
sizes, and the packed-serialization gap in the deserializer used. The accuracy table's
exact numbers are specific to the paper's generation parameters and to protobuf's
three-arity vocabulary.

## Audit actions

- Sort every claim in any format description derived from observation — an inferred
  schema, a wiki page written from packet captures, a comment saying "this field is always
  set" — into can-happen claims and never-happens claims. Can-happen claims are sound.
  Never-happens claims are unfalsified rather than established, and every one that
  downstream code depends on is a finding unless a schema, a specification or an enforced
  check backs it.
- For each consumer of a skip-tolerant format, list the fields its schema or its parsing
  code actually names. Fields outside that list are not validated, whatever the format's
  specification says about them, and a component that forwards or stores the message is
  passing them on unchecked. Say in the report which subset each component's guarantee is
  relative to.
- Where a component holds a partial schema and a stricter one exists, recommend validating
  against the full reference schema out of band — the divergence protobuf's skip-tolerance
  hides is only visible to something that deserializes everything.
- Where a corpus or capture is being used to justify a whitelist or an inferred grammar,
  ask not how many messages it holds but whether it contains, for each optional element, a
  message omitting it, and for each repeatable element, a message repeating it. Absent
  that, the description over-constrains and the filter will reject valid traffic in
  production.
- Grep for deserialization with a fallback: a `try` around a structured parse whose
  `except` path treats the same bytes as a scalar, a "parse as message, else as string"
  helper, a length-delimited field read two ways. That is one field with two grammars and
  two parsers, and the disambiguation rule is not in any schema.
- In an inferred or reverse-engineered schema, read gaps in the field numbering as
  unobserved fields and say so, rather than presenting the schema as complete.
- Where protobuf schemas are used on disk rather than on the wire, check whether the
  codebase relies on last-one-wins or append-only semantics for a non-repeated field; a
  repetition there is a legitimate encoding that any observer, and any validator counting
  occurrences, will read as a repeated field.

## Rules

Rule 1 primarily: this is Step 1's finding-#1 case — a format with no written grammar —
and Step 2's classification depends on which fields can repeat and which can be absent.
Rule 3 for the subset-schema material and the fallback-deserialization case, both of which
are components disagreeing about what a byte string means. Rule 2 only indirectly.

## Limits

- **Arity only.** Field names are unrecoverable. Types are wire-type approximations:
  `string`/`bytes`/submessage are indistinguishable, all varints come back `int32`
  regardless of the schema's width or signedness, and packed repeated fields were not
  handled. So the inferred schema is a structural skeleton, not a specification.
- **The 10-message figure is conditional on the paper's generation parameters** — optional
  fields present with p = 0.5, repeated fields uniform over 0–9 repetitions. It is not a
  general sample-size rule and the paper says "For other parameter choices our results
  would differ."
- **The real-world evaluation is four datasets of two to six messages each, plus one
  unknown file.** No adversarial or malformed input: assumption 2 requires messages that
  are unencrypted and error-free. Nothing here says how the method behaves on a corpus an
  attacker shaped.
- **"Consistent with the data, no parsing errors" is a weak criterion.** It confirms the
  inferred schema is an under-approximation that fits the corpus; it is not evidence of
  correctness. Where ground truth existed, three of the four datasets contained arity
  errors, all in the over-constraining direction (optional or repeated read as required).
- **Single-schema assumption.** Collections mixing schemas break the method, and detecting
  that automatically is future work.
- **No security claim.** No parser is built from an inferred schema, no differential is
  found, no vulnerability is reported. The tool is a reverse-engineering aid, and the
  paper positions it that way.
- **Not released at time of publication** — "We plan to release FUBOTORP as open-source in
  the near future."
- **Protobuf-specific by construction.** The extension to other self-describing formats is
  suggested, not implemented or evaluated.

## Existing coverage

- `protobuf-format.md` covers most of the protobuf mechanics this paper relies on: the
  wire format carrying less than the schema, wire type 2 covering `bytes`, `string`,
  nested messages and packed repeated fields indistinguishably, signed/unsigned sharing
  wire type 0, the schema being part of the grammar and not on the wire, absence and
  default collapsing in proto3, proto2 `required` as a compatibility trap, packed and
  unpacked forms for every repeated field, and the intermediary problem — a gateway that
  validates what it recognizes and passes what it does not "is not a filter; it is a
  differential with itself in the middle." What it does not say is the mirror of that last
  point: that a component's *known* fields are only the ones its own schema names, so
  validation is complete only relative to a subset, and a `required` field of the
  reference schema can be violated in production without anything erroring. Nor does it
  carry the monotone/refutable split.
- `grammar-inference.md` carries Gold's result and the positive-data-only setting, the
  under-approximating direction of corpus mining, the pattern-learner traps, "which
  direction the approximation runs", the sub-language hypothesis, and Angluin's
  queries-and- counterexamples material. It has nothing on the asymmetry between existence
  and universal claims within positive data, and nothing on coverage-of-variation as the
  requirement a corpus has to meet.
- `chandler-reverse-engineering-messages-2020.md` is the same author's earlier LangSec
  deck on binary framing patterns; its Limits section flags exactly the gap this paper
  fills — "No statement of how many sample messages are needed; the synthetic runs used
  100 per format and the deck does not vary that."
- `differentials.md` covers detectors as parsers with a smaller domain and
  re-serialization as a second model of the format, which is where the
  fallback-deserialization case belongs.

**Verdict: clears the bar.** Three usable increments — the monotone/refutable split for
any observation-derived format description, coverage-of-variation rather than corpus size
as the requirement, and validation being complete only relative to the fields a
component's schema names.
