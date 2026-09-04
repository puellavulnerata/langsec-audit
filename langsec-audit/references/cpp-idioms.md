# C++ parsing idioms

Read `c-idioms.md` first. Every arithmetic, bounds, and terminator hazard there applies
unchanged to C++ — the standard library hides some of them and adds none of the
guarantees. What follows is what is additional in C++.

## Views that outlive their bytes

`std::string_view`, `std::span`, and range views are non-owning. A parser that returns
them is returning offsets into the input under a nicer type. Two consequences, one
practical and one structural:

- Dangling: the view outlives the buffer it points into, or the buffer is `resize`d,
  reused for the next packet, or was a temporary (`sv = std::string(x)` binds to a dead
  temporary). Check the lifetime of the backing store against every returned view.
- Structural: `parse() -> std::vector<std::string_view>` means the recognizer boundary
  does not exist. Downstream code holds annotated raw bytes, and every consumer must
  re-establish for itself that the annotations are trustworthy. This is the same finding
  as `char *` + length in C, and it should be reported as a structural finding, not a
  lifetime nit.

Iterator and pointer invalidation is the same failure by another route: parsing into a
`vector` that reallocates while iterators into it are live, or a `string` crossing the
short-string-optimization boundary.

## The good pattern, so the report can name it

The C++ form of a recognizer boundary is a type whose invariants are established by
construction and cannot be bypassed: private members, no default constructor, and a
single `static std::expected<Message, ParseError> parse(std::span<const std::byte>)`.
Enum-class tags rather than integers, `std::variant` for genuinely alternative shapes,
and no accessor returning a view into the original buffer. When the audit recommends a
structural fix in C++, this is what it is recommending.

## Casts over wire buffers

`reinterpret_cast<const proto_hdr *>(buf)` carries every C problem — alignment, padding,
endianness, unspecified bitfield layout — plus one the standard is stricter about: no
object of that type exists at that address, so the read is undefined regardless of
alignment. `std::bit_cast` for trivially copyable types, or `std::start_lifetime_as`
in C++23, makes it defined. Neither makes it a parse. The finding is still that no
recognition happens here.

A templated `template <class T> T read(cursor &c)` that `memcpy`s `sizeof(T)` spreads
that layout assumption across every instantiation, in whatever translation units use it.

## Exceptions and partial state

- A throw partway through a parse leaves a partially constructed object. RAII covers
  this only when ownership is actually expressed by types; raw `new` or a member set in
  a later step is not covered.
- A parse function marked `noexcept` that can throw calls `std::terminate`. Check the
  conversion functions it calls, not just its own body.
- `std::stoi` and friends throw `std::invalid_argument` and `std::out_of_range`, and
  also **ignore trailing characters**: `std::stoi("123abc")` returns 123. A validator
  built on `stoi` accepts a strictly larger language than it looks like it does.
- `std::from_chars` is the correct tool: no locale, no allocation, no exceptions, no
  leading-whitespace skip, and it reports the end pointer so the caller can require that
  the whole field was consumed. Recommend it explicitly.

## Streams

`operator>>` skips leading whitespace, is locale-dependent, and signals failure only in
the stream's state. `is >> x` without checking `is` afterwards leaves `x` zeroed on
failure in C++11 and later, so a malformed field silently becomes 0. `while (is >> x)`
versus a check on `eof()` versus `fail()` is a common source of a parser accepting
truncated input as complete.

`std::getline` with no maximum reads until the delimiter or memory runs out.

## `std::regex`

Treat it as unusable at a trust boundary: backtracking with no time bound, a recursive
implementation in libstdc++ that overflows the stack on long inputs, and ECMAScript
grammar by default, which is not the grammar the specification you are implementing
uses. If a validator is built on it, that is a finding in itself. See the regex notes in
`grammar-classification.md` for why a backreference-capable regex is not a regular
recognizer.

## Sizes and containers

- `.size()` is unsigned. `v.size() - 1` on an empty container is enormous, and the
  bounds check downstream compares against it happily.
- `operator[]` is unchecked; `.at()` throws. Parsers that index with an input-derived
  value need one or the other deliberately, not by habit.
- `resize()` or `reserve()` from a length field is an attacker-controlled allocation,
  and `reserve` on a huge value throws `length_error` rather than failing gracefully.

## Deserialization libraries

- Boost.Serialization and cereal reconstruct arbitrary registered types from the
  stream. The input language is "constructor invocations," which is the C++ analogue of
  `pickle`. Anything reachable from untrusted bytes here is a top-severity structural
  finding, not an implementation one.
- protobuf: `ParsePartialFromString` skips the required-field check. Unknown fields are
  preserved and re-emitted, so a component that forwards a message it does not fully
  understand becomes a differential carrier between the two peers that do.

## Grep starting points

```
# views and spans escaping a parse
grep -rnE '\b(string_view|span)\b.*\b(return|->)' 

# casts over buffers
grep -rnE 'reinterpret_cast\s*<[^>]*\*>\s*\(\s*\w*(buf|data|p|ptr)'

# conversion functions that accept trailing garbage or throw
grep -rnE '\bsto(i|l|ll|ul|ull|f|d|ld)\s*\('

# stream extraction without a state check on the next line
grep -rnA1 '>>\s*\w+\s*;'

# regex at a trust boundary
grep -rnE '\bstd::regex\b|\bregex_(match|search)\b'

# input-derived allocation
grep -rnE '\.(resize|reserve)\s*\(\s*\w*(len|size|count|n)\b'
```
