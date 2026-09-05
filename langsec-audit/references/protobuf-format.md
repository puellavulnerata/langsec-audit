# Protocol Buffers

Read this during Step 2 when protobuf or gRPC crosses a trust boundary. Protobuf is a
schema-first format with a compiler, which removes the hand-written-parser problem that
dominates ASN.1. What it does not remove is that the wire format is far less
self-describing than it looks, that absence and default are the same thing, and that the
encoding is deliberately non-canonical.

## The wire format carries less than the schema does

A field on the wire is a varint key — field number plus a three-bit wire type — followed
by a value. That is all. Field *names* are not transmitted, and the wire type does not
determine the type:

- Wire type 2 (length-delimited) covers `bytes`, `string`, every nested message, and every
  packed repeated field. These are mutually indistinguishable without the schema, so a
  `bytes` field can be reinterpreted as a nested message and vice versa. Where two
  components hold different `.proto` files, they read the same octets as different
  structures with no error anywhere.
- Signed and unsigned integer types share wire type 0, and `int32`, `int64`, `uint32`,
  `sint32` and friends interpret the same varint differently. Reading a value written as
  one type through a field declared as another produces a wrong value, not a parse error.
- Non-minimal varints are representable — a small number padded with continuation bytes —
  and implementations differ on whether they accept them. This is the same class as BER's
  non-minimal lengths in `asn1-format.md`.
- A negative `int32` is sign-extended and encoded in ten bytes. A value exceeding the
  declared width is truncated by most implementations rather than rejected.

The audit consequence: **the schema is part of the grammar and is not on the wire.**
Reusing a field number after deleting a field silently reinterprets old messages; the
`reserved` keyword exists to prevent this and its absence in a schema with a history of
deletions is a finding.

## Absence and default are the same value

In proto3 a scalar field equal to its default is not serialized. So a receiver cannot
distinguish "not set" from "set to zero" for a plain scalar — the same collapse as Lua's
`nil` and JavaScript's `undefined`, but here it is the wire format's doing. Explicit
presence returned with `optional` in 3.15; message-typed fields and `oneof` have always
had it. Anywhere authorization or defaulting logic depends on whether a field was present,
check which presence semantics the field actually has.

Proto2's `required` is the mirror-image trap: `ParsePartialFromString` and its equivalents
skip the required-field check entirely, and a required field added on one side makes every
message from the other side unparseable. That is why the practice was abandoned; where it
survives, it is a compatibility failure waiting on a schema change.

## Duplicates and repetition

- A non-repeated **scalar** appearing twice resolves last-wins. A non-repeated **message**
  appearing twice is *merged* field by field. So duplicate handling depends on the field's
  type, and a validator that inspects the first occurrence disagrees with a consumer that
  sees the merged result.
- Repeated fields must be accepted in both packed and unpacked form regardless of what the
  schema declares, so every repeated field has two wire representations.
- Deprecated group encoding (wire types 3 and 4) is still parseable by most runtimes.

## Unknown fields and the intermediary problem

Unknown fields are preserved and re-emitted — dropped in proto3 releases 3.0 through 3.4,
restored in 3.5, so the behaviour depends on the runtime version. Preservation is good for
compatibility and makes any component that forwards a message it does not fully understand
a **carrier** between the two peers that do. A gateway that validates what it recognizes
and passes through what it does not is not a filter; it is a differential with itself in
the middle. Where a component's job is to enforce policy, it must clear unknown fields or
reject on their presence, and the report should say which.

## There is no canonical serialization

This is the most consequential fact in the file and the one most often assumed away.
Protobuf does not guarantee that the same message serializes to the same bytes across
languages, across library versions, or across builds. Map field ordering is unspecified.
Unknown fields are re-emitted in unspecified order. The deterministic-serialization option
that exists in some runtimes guarantees stability only within one binary — explicitly not
across implementations.

Therefore **signing a protobuf message means signing the received octets**, carried
forward unchanged, or it means nothing. A system that serializes, signs, transmits,
parses, re-serializes, and verifies has a signature that fails intermittently in
development and can be made to verify over a different message in production. See
`differentials.md`.

## Resource bounds

- **Recursion depth**: nested messages nest arbitrarily. Runtimes ship a default limit —
  around 100 in the C++ implementation — and it is configurable, so check what it is set
  to rather than assuming the default holds.
- **Total size**: a length-delimited field header can declare a length far larger than the
  remaining input. Implementations that preallocate from it turn a short message into a
  memory-exhaustion primitive; this is the `size_hint` finding in `rust-idioms.md` in
  another spelling.
- gRPC adds its own framing — a one-byte compression flag and a four-byte big-endian
  length before each message — so there are two length fields governing the same bytes,
  and compression on that layer reintroduces a decompression ratio to bound.

## Validation the runtime may or may not do

- **UTF-8 in `string` fields** is required by proto3 and enforced by the C++ and Java
  runtimes; other implementations warn or ignore. A field that one peer rejects as invalid
  UTF-8 and another accepts is an accept-set difference in the middle of an identity
  field.
- **`google.protobuf.Any`** carries a type URL and opaque bytes: the type of the payload
  is determined by a value inside the message. That is an open type, exactly as `ANY
  DEFINED BY` is in ASN.1, and it is a dispatch on unvalidated input against a registry
  that differs between peers. Treat the set of resolvable type URLs as an allowlist and
  report its absence.
- **The canonical JSON mapping** is a second serialization with its own rules — `jsonName`
  versus field name, 64-bit integers as strings, well-known-type special cases. A
  gRPC-JSON gateway therefore runs two parsers over the same schema, which is a
  differential surface by construction.

## Validation is complete only relative to the fields your schema names

Skip-tolerance has a consequence for validation that is easy to miss. A component
validates the fields its own schema declares; unknown fields are skipped without
inspection. So two components with different schemas over the same bytes do not disagree
at parse time — they disagree **only when one of them deserializes a field the other
ignored**, which may be much later and in a different process.

Chandler found deployed data violating a reference schema's `required` marker with nothing
erroring anywhere, for exactly this reason. The audit questions:

- **Which schema version does each component hold?** The set of fields a component
  validates is the set it declares, and the union across components is not validated by
  anyone.
- **Where does an unknown field get re-emitted?** A component that preserves and forwards
  what it did not inspect is a carrier between two components that do inspect it — the
  intermediary problem above, arriving from the validation side.
- **When is a field first deserialized?** That is when a divergence surfaces, and it is
  the point to which any claim of "we validate this" is actually anchored.

## What to recommend

- Set depth and size limits explicitly rather than inheriting runtime defaults.
- `reserved` for every deleted field number and name.
- Sign octets, never re-serializations.
- Constrain `Any` to an allowlist, or replace it with a `oneof`, which is a closed
  enumeration and decidable.
- Validate the semantic constraints the schema cannot express — ranges, cross-field
  relationships, string formats — in a layer that produces a domain type, since a parsed
  protobuf message is still a structurally-valid container of arbitrary values.

## Sources

- J. Chandler. Automatic Schema Inference from Unknown Protobuf Messages. LangSec / IEEE
  SPW 2025 — validation being complete only relative to the fields a schema names, with
  deployed data violating a reference schema's `required` marker silently; and the
  monotone/refutable split for any description derived from observed messages
  (`grammar-inference.md`).