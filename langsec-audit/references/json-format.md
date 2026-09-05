# JSON

Read this during Step 2 when JSON crosses a trust boundary. JSON is the best-behaved of
the common formats and is close to what the langsec literature recommends for exchanging
recursive structures — context-free, no stronger. Its problems are almost entirely
accept-set differences between conforming implementations, so it generates differentials
rather than memory corruption.

## The class, exactly

The grammar is context-free. One requirement pushes past that: object names *should* be
unique, which is not a context-free property, and it is the reason duplicate-key handling
is the first thing to check in any JSON deployment.

The specification lineage matters because deployed parsers implement different members of
it. RFC 4627 required a top-level object or array; RFC 7159 and RFC 8259 permit a bare
scalar. ECMA-404 is a separate document covering the same syntax. A component written
against one and a peer written against another disagree about whether `"hello"` is a
document.

## Where implementations legitimately diverge

These are not bugs. The specification permits them, which is worse, because there is no
authority to appeal to when two peers disagree.

- **Duplicate names.** The word is SHOULD, not MUST, so last-wins, first-wins, merge, and
  reject are all conforming. Any two components resolving them differently is a
  differential, and one of them can be made to authorize what the other logged. Detect
  and reject duplicates at the recognizer; most libraries need a callback or a custom
  hook to see them at all.
- **Numbers.** The specification explicitly allows implementations to limit range and
  precision, and points at IEEE 754 binary64 as the interoperable target. So an integer
  past 2⁵³ is lossy *by specification* in any JavaScript-backed peer, and a 64-bit
  identifier that round-trips through a JSON hop is not the identifier that was issued.
  Carry large integers as strings, or accept that they are approximate.
- **Depth.** Unbounded in the grammar. Recursive-descent parsers hit a stack limit and
  the failure often surfaces as something other than a parse error, so the handler's
  catch clause may not cover it.
- **Number spellings near the edge.** Leading zeros, a leading `+`, `.5`, `1.`, and
  `1e999` are invalid or unrepresentable per the grammar, and are accepted or silently
  converted to infinity by a good fraction of parsers.
- **`NaN` and `Infinity`** are not JSON. Python's `json` emits and accepts them by
  default; JavaScript's `JSON.parse` rejects them. Two peers, two languages of the same
  format.
- **Encoding.** JSON exchanged between systems must be UTF-8. A `\uD800`-style lone
  surrogate is expressible in the escape syntax but is not valid Unicode, so what a
  parser produces for it — replacement character, error, or a lone surrogate in the
  string type — differs, and any check performed downstream is checking a different
  string in each case. A leading byte-order mark is not permitted and is skipped by some
  parsers anyway.
- **Key order** is not preserved by most object representations, and is not meaningful in
  the format. Anything that re-serializes and then compares, hashes, or signs is
  comparing a different document.

## Signing JSON

There is no canonical form in the base specification, so a signature over a JSON document
is a signature over *one serialization* of it. Any component that parses and re-emits —
a proxy, a schema validator that normalizes, an ORM round-trip — invalidates it or, worse,
produces a document that verifies under a different reading.

The two workable approaches are to sign the exact bytes and never re-serialize them
(the JWS approach: the signature covers the base64 of the received octets), or to adopt
a canonicalization scheme such as JCS (RFC 8785) and make it part of the specification.
A codebase that signs `json.dumps(obj)` and verifies `json.dumps(json.loads(bytes))` has
the differential built in — see `differentials.md`.

## The recognizer boundary

A parsed JSON document is a tree of maps, lists, strings, and numbers: annotated raw
input with no type. That is the no-validated-type finding from Step 3, and it is why
JSON's safety relative to other formats does not extend past the parse.

The boundary is a schema layer that produces a domain type nothing else constructs. Two
things to check whichever library is in use:

- **Unknown members.** The default in most schema tools is to ignore or strip them
  silently, which is an accept-set difference with any stricter peer, and it means a
  document that was signed with a field the validator dropped verifies against a
  different object than the one processed. JSON Schema's `additionalProperties: false`,
  Pydantic's `extra="forbid"`, zod's `.strict()`, serde's `deny_unknown_fields` are the
  rejecting forms.
- **Coercion.** A layer that turns `"1"` into `1` and `"true"` into `true` is widening
  the accepted language on your side only. Strict modes exist in all of the above; the
  finding is not using them.

## An escape switch whose default appends

One decoder idiom is worth naming because it is invisible in review and produces a
superset quietly. In a `switch` over escape sequences, the `default` arm can either reject
the input or append the character it did not recognize. The second is common, is almost
never commented, and means `\q` decodes to `q` — so the decoder accepts strings the
grammar does not contain, and a producer emitting them will interoperate with this reader
and not with a strict one.

Korkut names it in a verified extraction context; the idiom is general and worth a grep of
any hand-written escape decoder. The question to ask of the `default` arm is whether it
rejects, and if it does not, what the accepted language actually is.

## Bounds to set at the boundary

The specification sets none of these, so the deployment must:

- Maximum document size, before parsing rather than after.
- Maximum nesting depth, as a parser option where one exists.
- Maximum number of members and array elements, since a flat document with a million keys
  passes a depth limit.
- Maximum string length, particularly where strings become allocations downstream.

## Testing for the divergences

This is one of the few formats with a ready-made differential corpus. Seriot's
*Parsing JSON is a Minefield* and the accompanying JSONTestSuite catalogue where dozens of
parsers accept, reject, and crash differently on the same inputs. Where a system has two
JSON parsers on the same path — a gateway and an origin, a validator and a consumer — that
corpus is the test set, and it costs almost nothing to run. Report the absence of such a
test as the gap it is.

## Adjacent surfaces

- **JSON inside another format.** A JSON string in a URL parameter, in a SQL JSON column,
  in a log line, or in a JWT payload is a second parser with its own rules; the database's
  JSON path engine in particular does not share your library's duplicate-key or number
  semantics. See `sql-idioms.md`.
- **JSON5, JSONC, NDJSON, and "JSON with comments"** are different languages. A parser
  configured to accept trailing commas or comments accepts a strictly larger set than a
  peer that does not.
- **Prototype pollution** is a JavaScript consequence of JSON's ordinary key syntax rather
  than a JSON property; see `javascript-idioms.md`.

## Sources

- J. Korkut. From Proof to Practice: Extracting Verified Programs to Modern C++. LangSec /
  IEEE SPW 2026 (keynote) — the escape-switch `default` that appends rather than rejects,
  as an accepted-superset idiom.

- RFC 8259; RFC 7159; RFC 4627; ECMA-404 — the specification lineage deployed parsers
  implement different members of, and the source of duplicate names as a SHOULD and of
  the range and precision latitude.
- RFC 8785 — JCS, one of the two workable ways to sign a JSON document.
