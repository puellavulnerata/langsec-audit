# Python parsing idioms

Memory safety is not the failure mode here. The failures are an input language that is
accidentally Turing-complete, resource exhaustion, silent type coercion, and library
defaults that differ from the specification the code claims to implement.

## Deserialization that is code execution

The input language is Python itself. This is the strongest finding category in the
language and outranks anything else in this file:

- `pickle`, `marshal`, `shelve`, `dill`, `joblib`, `jsonpickle` — all execute
  constructor and reduce machinery chosen by the input. There is no safe way to
  unpickle untrusted data, including HMAC-then-unpickle, because the HMAC only moves the
  trust question, it does not weaken the language.
- `yaml.load` without an explicit `SafeLoader`. `yaml.safe_load` is the fix.
- `eval`, `exec`, `compile`. `ast.literal_eval` is not code execution but is still a
  parser for a non-trivial language: deeply nested literals exhaust the stack and long
  integer literals hit the conversion cost below.

## XML

`xml.etree.ElementTree` expands internal entities, so billion-laughs applies.
`xml.sax` and `lxml` will fetch external entities and DTDs depending on configuration,
which is XXE. `defusedxml` exists precisely because the standard-library defaults are
wrong for untrusted input; recommend it by name rather than describing a hardening
recipe.

## Integer conversion cost

`int(s)` on an attacker-supplied decimal string is quadratic in CPython. Since the fix
for CVE-2020-10735 there is a 4300-digit default limit (`sys.set_int_max_str_digits`),
present in 3.11 and backported to earlier maintenance releases. On anything older, or
where the limit has been raised, `int(untrusted)` is a denial of service. The same cost
applies to `str(n)` on a large int, which is easier to overlook because the input looks
like it was already validated.

## The `re` module

- **Anchoring.** `re.match` anchors only at the start; `re.search` anchors nowhere.
  `re.fullmatch` is usually what a validator wants.
- **`$` is not end-of-string.** It also matches immediately before a trailing newline.
  `re.match(r'^\w+$', 'admin\n')` succeeds, so a validated identifier can carry a
  newline into a downstream line-oriented protocol. Use `\Z`. This is a differential
  generator, not a style point — report it as one.
- Catastrophic backtracking with no timeout facility.
- `re.MULTILINE` and `re.DOTALL` change what `^`, `$`, and `.` mean; check the flags
  against the intended language, not the intended example.

## `json`

- Accepts `NaN`, `Infinity`, and `-Infinity` by default, none of which are JSON. Pass
  `parse_constant` to reject them.
- Duplicate keys are silently resolved last-wins. Any peer that resolves them
  differently is a differential; use `object_pairs_hook` to detect and reject.
- Integers are unbounded, so a value that round-trips in Python will not round-trip
  through a peer using 64-bit or IEEE754 doubles.
- Nesting depth is bounded only by the recursion limit, which raises `RecursionError`
  rather than returning a parse failure — check that the handler catches it, since it is
  not a subclass of `ValueError` like the other JSON errors.

## Text, bytes, and normalization

- `bytes.decode(errors='ignore')` and `errors='replace'` silently alter the input. Any
  validation performed on the decoded form is validation of a different string than the
  one the peer sees. Decode strictly, and reject.
- Unicode normalization is a canonicalization step and therefore a differential surface:
  NFKC folds fullwidth and ligature forms together, `str.lower()` and `str.casefold()`
  differ, and both are locale-independent in Python while the peer's may not be.
  Normalize before validating, never after, and do it exactly once.
- `str` versus `bytes` confusion at the boundary means a check written for one type
  silently passes on the other, or raises where the caller treats an exception as
  rejection of a different kind.

## Duck typing at the trust boundary

A validator that assumes `str` and receives a `dict` from `json.loads` does not fail
closed; it does something else. The Python form of the recognizer boundary is a schema
layer that produces a type nothing else constructs — `pydantic`, `attrs` with
validators, or a `dataclass` with a single `from_bytes` classmethod and no other way in.

If `pydantic` is in use, check the version and mode: v1-style coercion turns `"1"` into
`1`, `1` into `"1"`, and `"true"` into `True`. Coercion is a differential engine. v2
strict mode, or explicit `StrictStr`/`StrictInt`, is what to recommend.

## Paths, archives, and URLs

- `os.path.join(base, user)` returns `user` outright when `user` is absolute.
  `pathlib` does the same with `/`. Normalize and then check containment with
  `Path.resolve()` and `is_relative_to`, in that order.
- `zipfile` and `gzip` have no decompression limits: zip bombs are just supported input.
- `tarfile` extraction writes wherever the archive says unless an extraction filter is
  set. `filter='data'` (PEP 706) is available from 3.12 and becomes the default later;
  on anything older it must be passed explicitly.
- `urllib.parse` disagrees with browsers, with `curl`, and with most proxies about
  userinfo, backslashes, and IDN. SSRF filters written against `urlparse` and enforced
  by something else are differentials by construction.

## Grep starting points

```
# input language is Python
grep -rnE '\b(pickle|marshal|dill|jsonpickle)\.(load|loads)|yaml\.load\s*\(|\beval\s*\(|\bexec\s*\('

# XML without defusedxml
grep -rnE '\b(xml\.etree|xml\.sax|xml\.dom|lxml)\b'

# unanchored or newline-tolerant validators
grep -rnE 're\.(match|search)\s*\(' 
grep -rnE "r?['\"]\^.*\\\$['\"]"

# lossy decoding
grep -rnE "errors\s*=\s*['\"](ignore|replace)['\"]"

# archive extraction
grep -rnE '\.extractall\s*\(|ZipFile\(|tarfile\.open'

# untrusted int conversion
grep -rnE '\bint\s*\(\s*\w*(data|body|arg|param|field|input)'
```
