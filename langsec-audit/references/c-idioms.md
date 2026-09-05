# C parsing idioms

Read this during Step 7 when the target is C. For C++, read this file first and then
`cpp-idioms.md`; everything here applies unchanged. These are the mechanisms by which
a structural weakness — no recognizer, or a language too strong for the code — becomes
memory corruption. Report each one anchored to the structural fact above it.

## Length arithmetic

The dominant source of parser bugs, and the reason bounds checks that look correct
aren't.

- **Unsigned wraparound in subtraction.** `remaining = len - hdr_len` where `len` is
  attacker-controlled and both are unsigned yields a huge value when `len < hdr_len`.
  Every `len - k` in a parser needs a prior `len >= k`.
- **Pointer overflow in the check itself.** `if (p + len > end)` is undefined behavior
  when `p + len` leaves the object, and compilers optimize on that assumption; the
  check can be deleted. Write `if (len > (size_t)(end - p))`.
- **Integer promotion and truncation.** A `uint16_t` length compared against an `int`,
  a `size_t` assigned to an `int`, a signed char sign-extended from a wire byte. Check
  the types of both sides of every bounds comparison, not just the expression shape.
- **Multiplication before the check.** `count * elem_size` overflows before anyone
  compares it to the remaining input.
- **Signed overflow anywhere.** Undefined, and reachable from input.

## Bounds check placement

- Check-then-advance, never advance-then-check. `p += n; if (p > end)` has already
  formed an out-of-range pointer.
- Every read of `n` bytes needs its own check against the current cursor, not a check
  performed once at function entry against a length that the function then walks past.
- A check inside a loop must use the current remaining length, not the original.

## Struct casts over wire buffers

`hdr = (struct proto_hdr *)buf` is not a parse. It is an assertion that the wire layout
and the compiler's layout coincide, and it carries alignment assumptions, padding
assumptions, endianness assumptions, bitfield ordering that the standard leaves
unspecified, and a strict-aliasing violation. From the audit's point of view the
important finding is not any one of those: it is that the recognizer boundary does not
exist here, because the cast performs no recognition at all. The structural fix is a
reader that copies field by field with explicit endianness conversion and per-field
validation, producing a native struct that downstream code can trust.

## Terminator and length duality

- A buffer carried as `(ptr, len)` in one layer and passed to `strlen`, `strcpy`,
  `printf("%s")`, or any C string API in another is a differential inside one process.
- Embedded NUL bytes in a length-prefixed field are the classic instance; see
  `differentials.md`.
- `strncpy` does not NUL-terminate on truncation. `snprintf` return value is the length
  that *would* have been written, not what was.

## Recursion and allocation

- Recursive descent over input-controlled nesting exhausts the stack. ASN.1, JSON, XML,
  and any TLV format with containers all admit this. Look for an explicit depth counter
  passed down the recursion; if there isn't one, that is the finding.
- `malloc` sized from an untrusted field, with or without a multiplication overflow.
- `alloca` and VLAs sized from input: no failure mode, just stack corruption.
- Allocating before validating the length field is processing before recognition, even
  when the arithmetic is correct — a 4 GB length field that allocates and then fails is
  a denial of service that a recognizer would have rejected first.

## Partial-failure state

- A parse that fails halfway leaves a partially initialized struct. Does the caller
  free it, reuse it, or read from it? Does the cleanup path free fields that were never
  assigned?
- `goto err` chains that skip an initialization but not its corresponding free.
- Error codes that callers ignore, and functions that signal failure by returning a
  pointer that is sometimes valid-but-empty.
- A cursor left advanced past a failed element, so the next iteration resynchronizes at
  an attacker-chosen offset.

## Parse-twice hazards

Any code that parses the same buffer more than once — validate then process, or scan
for a length then read the contents — must guarantee the buffer is immutable between
passes and that both passes use the same reader. Shared memory, `mmap`ed files, and
buffers reachable from another thread break the first guarantee; two different readers
break the second.

## Standard library edges

- `sscanf`, `atoi`, `strtol`: overflow behavior, `errno` conventions that callers don't
  check, `%s` with no width, locale-dependent parsing.
- `memcmp` for authentication comparisons (timing, and it is not what you want anyway).
- Functions taking `char *` with no length: the accepted language is "whatever the
  caller happened to have."

## Count the reads per byte

Where the input buffer stays writable by another party while the parser runs — shared
memory, a DMA target, a kernel reading a userspace pointer, a driver reading a device —
validation and use are two separate reads and the bytes can change between them. The
classic name is a double fetch; the useful framing, from EverParse's guarantees, is
**double-fetch freedom**: read each byte at most once, so the decision is about a logical
snapshot rather than about whatever the memory held at each access.

That converts a vague hazard into something greppable. Look for a field read to validate
it and read again to use it: `hdr->len` checked and `hdr->len` used, a `copy_from_user` of
a header followed by a second `copy_from_user` of the same region, a length compared and
then re-read inside a loop. The fix is to copy once into a local, validate the local, and
use the local.

Two notes. This is a correctness property independent of whether the arithmetic is right —
a parser with perfect bounds checks and two reads per field is still wrong here. And it
does not apply where the buffer is private to the parser, so establish which case you are
in before reporting it. `verified-parsers.md` has the property as generated recognizers
state it.

## Grep starting points

```
# wire field reads — count the sites; a real recognizer has few, in one file
grep -rnE '\b(ntohs|ntohl|ntohll|be16toh|be32toh|le32toh|get_u?int(8|16|32|64))\b'

# subtraction on lengths
grep -rnE '\b\w*(len|size|count|remaining)\w*\s*-\s*'

# pointer-overflow-shaped bounds checks
grep -rnE '\+\s*\w+\s*[<>]=?\s*\w*(end|limit|max)'

# struct casts over buffers
grep -rnE '\(\s*(const\s+)?struct\s+\w+\s*\*\s*\)\s*\w*(buf|data|p|ptr)'

# unbounded copies and string APIs inside parsers
grep -rnE '\b(memcpy|memmove|strcpy|strcat|strlen|sprintf|alloca)\b'

# depth limiting — the interesting result is no hits in a recursive parser
grep -rniE '\b(depth|nesting|recursion_limit|max_depth)\b'
```

Treat a high count on the first pattern spread across many files as a structural
finding in its own right: the wire format is known to the whole program, which means
the whole program is the parser.

## Sources

- T. Ramananandro. EverParse: Secure Binary Data Parsers for Everyone. LangSec / IEEE SPW
  2023 (keynote) — double-fetch freedom stated operationally as reading each byte at most
  once, making validation a decision about a logical snapshot.
