# JavaScript parsing idioms

Read this during Step 7 when the target is JavaScript or TypeScript, in Node or in a
browser. The failures are prototype pollution, coercion rules that make two readers of the
same value disagree, TypeScript types that do not exist at runtime, and URL and path
parsers that disagree with every other implementation of the same specification.

## TypeScript types are not a recognizer

`as Foo` is an assertion, not a check, and interfaces are erased at compile time. A
handler typed `(body: Order) => void` receiving `JSON.parse(raw)` has exactly the
guarantees of a plain object: none. This is the no-validated-type finding in its purest
form, because the code *looks* like it has a boundary.

The boundary is a runtime schema — zod, valibot, ajv against a JSON Schema, io-ts — whose
output type is derived from the schema rather than declared alongside it. Two things to
check even when one is present: that the entry point is typed `unknown` rather than the
target type, so the compiler forces the parse; and that the schema is strict, since zod's
default object schema **strips** unknown keys silently rather than rejecting, which is a
differential with any stricter peer. `.strict()` is the rejecting form.

## Prototype pollution

`__proto__`, `constructor`, and `prototype` are ordinary-looking keys in JSON that reach
into the object graph of the whole program. Any recursive merge, `Object.assign` over
parsed input, `lodash.set`/`merge` with an input-derived path, or query-string parser that
builds nested objects is a candidate. The consequence is not just tampering: adding
`Object.prototype.toString` or a property that a later `if (opts.x)` reads turns a data
write into control flow, which makes it a Step 6 finding as well.

Look for the defences rather than the absence of the attack: `Object.create(null)` for
parsed maps, `Map` instead of objects for input-keyed lookups, explicit rejection of the
three key names at the recognizer, `Object.freeze(Object.prototype)` at startup, or Node's
`--disable-proto=delete`.

## JSON

- Duplicate keys are last-wins with no way to observe it except a `reviver`. Any peer
  resolving them differently is a differential.
- Numbers become doubles. Integers past 2⁵³ lose precision silently, so an ID that
  round-trips through JavaScript is not the ID the database issued. There is no bigint in
  `JSON.parse` without a reviver.
- `JSON.parse` rejects `NaN` and `Infinity` — stricter than Python's default here, worth
  noting when the two are peers.
- Nesting depth is bounded only by the stack, and the resulting `RangeError` is not a
  `SyntaxError`, so a handler catching only `SyntaxError` treats a deeply nested document
  as an unhandled failure.
- A `reviver` runs on attacker-shaped keys before your code sees the object.

## Coercion is a differential engine

- `==` performs type coercion; `[] == false`, `"1" == 1`, `null == undefined` are all
  true. Any comparison on the input path that is not `===` is a finding unless it is
  deliberate and commented.
- `Number("")` is 0, `Number(null)` is 0, `Number(" 12 ")` is 12, `Number([5])` is 5.
  An empty field silently becomes a valid quantity.
- `parseInt("123abc")` is 123 — it stops at the first non-digit rather than rejecting, so
  a validator built on it accepts a strictly larger language than it appears to.
  `parseInt("0x10")` is 16 without a radix. Pass the radix, or use `Number` plus an
  explicit `Number.isInteger` check, and require the whole field to be consumed.
- Template literals and string concatenation invoke `toString`/`valueOf` on objects, which
  is attacker-reachable once prototype pollution is in play.

## Regular expressions

- Without the `m` flag, `$` anchors at end of input, so JavaScript does **not** have the
  trailing-newline hole that Python, Perl, and Java have. With `m` it does. Check the
  flags against the intended language rather than assuming either way.
- A regex literal with the `g` flag is stateful: `lastIndex` persists across calls, so a
  shared `const RE = /x/g` used with `.test()` returns alternating results. This produces
  a validator that accepts every other request, which reads as flakiness rather than as a
  security bug.
- Backtracking is unbounded and there is no timeout. A `RegExp` constructed from user
  input is a finding regardless of what it is used for.
- `String.prototype.replace` interprets `$&`, `` $` ``, `$'`, and `$1` in the *replacement*
  string. A replacement taken from input is an injection into the replace operation.

## Node: processes, paths, and buffers

- `child_process.exec` and `execSync` run a shell; `execFile` and `spawn` with an argument
  array do not, unless `shell: true` is passed. Argument arrays still do not protect
  against an argument that begins with `-` being read as an option by the target program.
- `path.join(base, userPath)` does not contain traversal, and `path.resolve(base, abs)`
  returns `abs` outright when the second argument is absolute. Resolve, then check
  `resolved.startsWith(base + path.sep)`, in that order.
- `Buffer.allocUnsafe` returns uninitialized memory; anything returned to a caller without
  being fully overwritten is an information leak. The legacy `new Buffer(n)` form is the
  same hazard with a more inviting name.
- `TextDecoder` replaces invalid sequences with U+FFFD unless constructed with
  `{ fatal: true }`. Validation performed after a lossy decode validates a different
  string than the peer sees.
- The `vm` module is explicitly not a security boundary in its own documentation. Treat
  `vm`, `eval`, `new Function`, and string-argument `setTimeout` as the same finding.
- Deserialization: `node-serialize` and friends execute functions from the payload;
  `js-yaml` before v4 required `safeLoad`, while v4's `load` is safe by default — so the
  finding depends on the version, and the version is worth putting in the report.

## URLs

The WHATWG `URL` class, the legacy `url.parse`, and whatever the proxy or browser in front
of the service uses all disagree about backslashes, userinfo, empty hosts, and unusual
schemes. `url.parse` is deprecated precisely because of this. SSRF allowlists are the
usual victim: the filter parses one way, the fetch parses another. Where a URL crosses a
component boundary, that is a differential to test, not a style question — see
`differentials.md`.

## Grep starting points

```
# assertions standing in for validation
grep -rnE '\bas [A-Z]\w+|<[A-Z]\w+>\s*\(\s*JSON\.parse|@ts-ignore|@ts-expect-error'

# prototype pollution surfaces
grep -rnE '__proto__|\bmerge\(|deepmerge|Object\.assign\(\s*\{?\s*\w+\s*,|_\.set\('

# coercion on the input path
grep -rnE '[^=!]==[^=]|parseInt\([^,)]*\)|Number\('

# stateful or constructed regexes
grep -rnE 'new RegExp\(|/[^/\n]+/[gimsuy]*g'

# shells, paths, buffers
grep -rnE 'child_process|\bexec(Sync)?\(|shell:\s*true|path\.(join|resolve)\(|allocUnsafe'

# eval-family and unsafe deserialization
grep -rnE '\beval\(|new Function\(|require\(.vm.\)|node-serialize|yaml\.load\('
```
