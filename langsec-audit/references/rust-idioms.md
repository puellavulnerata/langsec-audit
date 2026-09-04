# Rust parsing idioms

Memory safety is largely given, which makes the langsec questions easier to see rather
than less relevant. The failures are panics, derive-attribute defaults that widen the
accepted language, allocation driven by untrusted length hints, and `unsafe` used to
skip recognition entirely.

## Panics are the availability bug

Rust converts most of C's memory-corruption cases into panics. In a parser reachable
from the network, a panic is the finding:

- `buf[i]` and `&buf[a..b]` panic on out-of-range; `get()` and `get(a..b)` return
  `Option`. A parser that indexes is a parser that aborts on malformed input.
- `unwrap()`, `expect()`, and `unreachable!()` on anything derived from input.
- `usize` subtraction underflows and panics — `remaining - header_len` is the same bug
  as in C with a different ending.
- **Integer overflow behavior differs between profiles**: `overflow-checks` is on in
  debug and off in release, so the same input panics in one build and wraps in the
  other. That is a differential between two builds of the same program, and it means
  the release build has C's arithmetic semantics without C's reputation for them. Use
  `checked_*`, `saturating_*`, or explicit `wrapping_*` where wrapping is intended.
- Slicing a `&str` at a non-character boundary panics; byte offsets from a wire format
  are not character offsets.

## `unsafe` in parsers

Every `unsafe` block on the input path deserves an explicit note in the report:

- `str::from_utf8_unchecked` on wire bytes: the UTF-8 invariant is exactly the thing a
  recognizer should establish, and this asserts it instead.
- `slice::from_raw_parts` with an input-derived length.
- `transmute` or a `#[repr(packed)]` struct laid over a buffer. Taking a reference to a
  packed field is UB even in otherwise safe code.
- `zerocopy` and `bytemuck` are the sound way to do this, but check the derive
  conditions actually hold — padding bytes, enums with invalid discriminants, and
  alignment requirements are where the soundness argument fails. Note also that a
  correct zero-copy cast is still not a parse: it validates layout, not the language.

## The type-driven recognizer

Rust makes the recommended structure idiomatic, so the audit can be concrete about it:
a struct with private fields, no public constructor, and `impl TryFrom<&[u8]> for
Message`. Newtypes for validated strings. `#[non_exhaustive]` so peers cannot construct
one by struct literal. Once that exists, the recognizer boundary is enforced by the
compiler rather than by convention.

The corresponding finding is code that passes `&[u8]` or `&str` around after a
"validation" function returned `bool`. Also flag parsers that return borrowed slices
into the input (`fn parse(&'a [u8]) -> Vec<&'a [u8]>`): zero-copy is safe here, but it
is still raw bytes plus offsets, and it is the same structural finding as
`std::string_view` in C++ and `char *` in C.

## Parser combinators

`nom`, `winnow`, and `combine` are good news; check what the grammar actually says:

- Does the top-level parser require end of input? Without `all_consuming` or an
  explicit `eof`, trailing data is accepted, which is a polyglot invitation.
- `many0` over a parser that can succeed without consuming: recent nom returns an error
  rather than looping forever, but the format-level ambiguity that permits an empty
  match is still the finding.
- `take(n)` with `n` read from the input, and `count(p, n)` likewise — both need a bound
  checked against the remaining input before use, not after.
- Recursion depth in nested combinators is unbounded unless the grammar bounds it.
- Alternatives in `alt` are tried in order, so overlapping alternatives make the
  accepted language depend on their arrangement in the source.

## serde

Most Rust format bugs are attribute defaults:

- Unknown fields are **accepted and ignored** by default. `#[serde(deny_unknown_fields)]`
  is the strict behavior, and its absence is a differential with any stricter peer. Note
  that it does not compose with `#[serde(flatten)]`, so a flattened struct silently
  cannot be strict.
- `#[serde(alias)]` and `rename` create several accepted spellings of one field; each is
  an addition to the accepted language that the spec probably does not mention.
- `#[serde(untagged)]` enums try variants in declaration order and take the first that
  deserializes. The accepted language therefore depends on the order of the variants in
  the source file, and reordering them is a silent protocol change. Prefer an explicit
  tag.
- `serde_json` accepts duplicate keys with last-wins and no way to observe it without a
  custom visitor. `arbitrary_precision` changes number handling for the whole crate.
- Deserializers sized from `size_hint`: `Vec::with_capacity(hint)` on an attacker-chosen
  hint is a memory-exhaustion primitive that shows up in `bincode`, `postcard`, and
  hand-written `Deserialize` impls alike. Non-self-describing formats are worse, because
  the length prefix is all there is. Configure an explicit size limit.

## Strings and lossy conversion

`String::from_utf8_lossy` replaces invalid sequences with U+FFFD rather than rejecting.
That is a normalization step performed inside what looked like a decode, and it creates
a differential with any peer that rejects. `to_lowercase` is full Unicode case folding
and does not agree with ASCII-only lowercasing used elsewhere in the same protocol.

## Casts and I/O bounds

- `as` truncates silently. `len as u32`, `n as usize` on a 32-bit target, `x as i32`
  from a `u32` field. Use `try_into()` and handle the error; every bare `as` on an
  input-derived value is worth listing.
- `read_to_end`, `read_to_string`, and `BufRead::read_line` are unbounded. Wrap the
  reader in `.take(limit)` before parsing, at the point where the limit is a documented
  property of the format.

## Grep starting points

```
# panic sites on the input path
grep -rnE '\.unwrap\(\)|\.expect\(|unreachable!|panic!'
grep -rnE '\[\s*\w+\s*\.\.|\[\s*\w*(idx|i|off|pos)\s*\]'

# unsafe on the parse path
grep -rn 'unsafe' --include='*.rs'
grep -rnE 'from_utf8_unchecked|from_raw_parts|transmute|repr\(packed\)'

# serde strictness
grep -rnE 'deny_unknown_fields|serde\(untagged\)|serde\(alias|serde\(flatten'

# silent truncation
grep -rnE '\bas\s+(u|i)(8|16|32|64|size)\b'

# unbounded reads and capacity from input
grep -rnE 'read_to_end|read_to_string|read_line|with_capacity\s*\('

# does the top-level parser require eof
grep -rnE 'all_consuming|\beof\b'
```

The last one is the most useful single check in a combinator-based parser: no hits
usually means trailing data is accepted everywhere.
