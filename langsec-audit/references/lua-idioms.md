# Lua parsing idioms

Read this during Step 7 when the target is Lua. Lua is almost always embedded — in
OpenResty, Redis, HAProxy, Suricata, a game engine, a packet dissector — so two boundaries
matter rather than one: the recognizer boundary inside the Lua code, and the Lua/C
boundary where the host hands bytes in and takes values back. Bugs cluster at the second
one, because each side assumes the other's string and number semantics.

The failures are `load` treating data as code (including unverified bytecode), sandboxes
built out of environments rather than grammars, patterns that are not regexes and are
unanchored by default, `nil` making missing fields silent, and metatables turning a table
read into a function call.

## `load` is the strongest finding, and bytecode is worse than source

The Lua idiom for "read this config" is `load("return " .. data)`, which makes the input
language Lua. That is the `pickle` finding with better ergonomics: `load`, `loadstring`
(5.1 and LuaJIT), `dofile`, `loadfile`, and `require` with an input-derived module name.

The part that gets missed: `load` accepts **precompiled binary chunks** by default, and
the manual is explicit that Lua does not verify them — a malicious binary chunk crashes or
corrupts the interpreter rather than merely executing Lua. So `load(untrusted)` is a
memory-safety finding in a memory-safe-looking language. A chunk beginning with the escape
byte followed by `Lua` is binary. The mitigation is the `mode` argument:
`load(chunk, name, "t", env)` accepts text only. Lua 5.1 and LuaJIT have no mode
parameter, so on those runtimes the check must be done by hand before the call, and
LuaJIT's bytecode format is its own and equally unverified. Report the absence of `"t"`
as its own finding, separate from the code-execution one.

## Environment sandboxes are not recognizers

Passing a restricted `_ENV` (or `setfenv` on 5.1) is the usual "sandbox," and it does not
bound what the chunk can do:

- The string metatable is shared process-wide, so `("").dump`, `("").rep`, and friends are
  reachable from an empty environment unless that metatable was replaced too.
- `string.rep(s, n)` and `string.format` with a huge width are memory exhaustion, and
  nothing in the environment mechanism bounds CPU or allocation. Bounding those needs a
  `debug.sethook` count hook and an allocator limit in the host, not a table of globals.
- Anything reaching `debug`, `string.dump`, `coroutine`, or an `ffi` handle is an escape.

The langsec reading is simpler than enumerating escapes: a sandbox is an attempt to
recognize a Turing-complete input language by restricting the interpreter, which is the
undecidable problem from Step 2. If the data does not need to be Lua, the fix is a data
format with a recognizer — see the subset recommendation in `format-design.md`.

## Patterns are not regular expressions

Lua patterns are their own small language, and the differences are the finding:

- **Unanchored by default.** `s:match("%d+")` matches digits anywhere, so a validator
  written as `if s:match("%d+") then` accepts `"abc123def"`. Anchor with `^` and `$`
  explicitly. Unlike Python and Perl, Lua's `$` is a true end-of-string anchor with no
  trailing-newline exception — one fewer trap, worth confirming rather than assuming.
- `%` is the escape character, not backslash, and `.` still matches any byte. Passing
  input into the pattern argument is pattern injection: `s:find(user)` treats the user's
  string as a pattern. `find` takes a fourth `plain` argument that turns it into a literal
  substring search; `gsub` and `match` have no such option, so the input must be escaped
  with `%%` handling or the call restructured.
- `gsub`'s **replacement** string interprets `%0`, `%1`, and `%%`. A replacement taken
  from input is an injection into the substitution.
- **A table or function replacement that yields `nil` or `false` leaves the match
  unchanged.** This is the rule that makes a broken sanitiser silent rather than loud.
  Costin's example is a one-character-per-key mutation of a correct HTML escaper: all four
  keys in the replacement table gain a leading space, so the table maps `" <"` rather than
  `"<"`,
  while the pattern `[<>&"]` still matches the bare characters. Every lookup misses, every
  match is kept, and `htmlescape` returns its argument untouched. It compiles, it runs, it
  passes a test that only checks the function exists, and it reads correct at a glance.
  Treat any `gsub` with a table replacement as a place where the pattern's character set
  and the table's key set have to be checked against each other by hand, and note in the
  report that this is a shape a hostile commit can wear.
- There is no alternation and no grouped quantifier, so the exponential backtracking
  shapes familiar from PCRE are unavailable — but sequences of `.-` and `%s*` are still
  quadratic on adversarial input, and there is no timeout.
- `%b` and `%f` exist and do things a reviewer reading it as a regex will misread.

**`gsub` returns two values.** `return s:gsub(...)` returns the string *and the match
count*, and `f(s:gsub(...))` passes two arguments. A sanitizing wrapper written this way
silently changes its own arity, which is how a count ends up where a flag was expected.
Wrap in parentheses to truncate to one value.

## Numbers and coercion

- Arithmetic coerces strings but comparison does not: `"10" + 1` is 11, while
  `"10" == 10` is **false**. A field parsed as text and compared against a numeric
  constant silently fails the check; the same field used arithmetically silently passes.
  Decide which representation the recognizer produces and convert once.
- `tonumber` returns `nil` rather than raising, and accepts `0x` hex, leading and trailing
  whitespace, and exponent notation. `tonumber(field)` used without a `nil` check gives an
  error much later, at a point where the caller may treat it as a different failure.
  Overflow yields `math.huge` rather than an error.
- Lua 5.3 and 5.4 have distinct integer and float subtypes; 5.1, 5.2, and LuaJIT represent
  everything as a double, so integers past 2⁵³ lose precision. A value that round-trips on
  one runtime does not on another.
- Table keys: `t[1]` and `t["1"]` are different keys, which is how a JSON object with
  numeric-looking string keys parses into something no lookup finds.

## Tables, `nil`, and metatables

- **`nil` terminates.** `#t` is only defined for sequences without holes; on a table with
  a gap it may return either border. A length check on an input-derived table is therefore
  not a length check, and `ipairs` stops at the first missing index while `pairs` does
  not.
- **A missing field reads as `nil`, not an error.** `data.is_admin` is falsy whether the
  field was absent, misspelled in the code, or genuinely false. Absence and falsity are
  the same value, so a schema layer that distinguishes them is the recognizer boundary — a
  table straight out of `cjson.decode` is the Lua spelling of the no-validated-type
  finding.
- **`pairs` order is unspecified**, so re-serializing a parsed table does not round-trip
  byte-for-byte and any signature over the re-serialized form is a differential.
- **Metatables make indexing a function call.** `__index`, `__newindex`, `__eq`, `__lt`,
  `__concat`, `__len`, and `__tostring` all run code during operations that read as data
  access. If a table can arrive from a deserializer that sets metatables, then validation
  code that indexes it is running attacker code — the Lua analogue of prototype pollution.
  `rawget`, `rawset`, `rawlen`, and `rawequal` bypass them; use those in the recognizer,
  and confirm the parser never attaches a metatable to parsed data.

## JSON and other decoders

`lua-cjson` is the common one and its defaults are worth checking rather than assuming:
duplicate keys resolve last-wins with no way to observe it, `decode_invalid_numbers`
accepts `NaN` and `Infinity` by default, depth is bounded (default 1000) but the limit is
configurable and sometimes raised, and an empty table is ambiguous between array and
object on re-encode. `cjson.safe` returns `nil, err` where `cjson` raises — a codebase
mixing both has two different rejection paths.

## Strings hold NUL; the standard library does not

A Lua string is length-counted and may contain zero bytes. Every standard-library function
that ends up handing libc a path or a command line passes a NUL-terminated pointer
instead. So the truncation is not something an embedding host has to get wrong — it is
reachable from pure Lua, through `io.open`, `io.popen`, `os.execute`, `os.remove`,
`os.rename`, `loadfile`, `dofile`, and `require`.

That defeats the most common validation idiom in the language, which is concatenating a
suffix to constrain what a name may refer to. `io.open(name .. ".txt")` with a `name`
ending in a percent-encoded NUL opens the file without the extension; `cgilua.handlelp(t
.. ".lp")` does the same and then executes the result. Prefixing a directory fails for a
simpler reason — `io.open("/tmp/" .. name)` is traversal on its own, no NUL required.
Neither the prefix nor the suffix is a check; both are string concatenation standing where
a recognizer should be. Reject `\0` explicitly in any input-derived name and validate the
*resolved* path rather than the fragment.

## The Lua/C boundary

- **Lua strings carry an explicit length and may contain NUL bytes**, but `lua_tostring`
  hands C a NUL-terminated pointer. Host code that uses `strlen` on it sees a truncated
  string while the Lua side sees the whole one. That is terminator-versus-length confusion
  across a trust boundary, and it is the highest-value thing to look for in an embedded
  deployment — see `differentials.md`.
- `lua_tolstring` converts a number on the stack **in place**, which invalidates an
  in-progress `lua_next` traversal.
- `lua_tointeger` and friends return 0 on a non-number rather than raising;
  `luaL_checkinteger` raises. A host binding that uses the non-checking form has no
  rejection path.
- In LuaJIT, an `ffi` block is `unsafe`: `ffi.cast` over a buffer, and `ffi.string(ptr)`
  without a length, which uses `strlen`. Every `ffi` use on the input path belongs in the
  report.

## The web hosting variants

OpenResty is the one most people mean, but server-side Lua arrives through at least four
distinct hostings, each with its own tainted-source API. Step 1 should name which one:

- **`ngx_lua` / OpenResty**, under Nginx: `ngx.req.get_uri_args`, `get_post_args`,
  `get_headers`, `ngx.var.*`; sinks `ngx.say`, `ngx.print`, `ngx.redirect`,
  `ngx.header.*`.
- **`mod_lua`**, under Apache httpd, with handlers registered by `AddHandler lua-script`:
  `r:parseargs()`, `r:parsebody()`, `r.headers_in`; sinks `r:puts`, `r:write`,
  `r.content_type`. Check the `LuaScope` directive, which decides whether interpreter
  state is shared across requests — a shared scope makes globals a cross-request channel.
- **CGILua**, over CGI or FastCGI: `cgilua.QUERY.*` and `cgilua.POST.*`; sinks
  `cgilua.put` and `cgilua.htmlheader`.
- **Lua-WSAPI** (`wsapi-cgi`, `wsapi-fcgi`): the environment-table interface underneath
  CGILua, also used directly under Lighttpd or anything else speaking CGI.

Two things follow. Each hosting parses the request itself before Lua sees anything, so the
differential questions in `differentials.md` are about the *host's* parser against the
origin's, with the Lua code as neither party. And a codebase supporting more than one of
these has a per-hosting entry point with a shared handler behind it, so a check written
against one API's semantics gets applied to input the other produced.

**Lua Pages** deserve a separate note. A `.lp` file is (X)HTML with Lua between `<?lua`
and `?>`, so the file is two languages in one document and the templating layer is a
second parser over it — the embedded-language red flag from `grammar-classification.md`,
in a file extension. `cgilua.handlelp(name)` *executes* the named page, which makes any
path-controlled include remote code execution rather than file disclosure.

## OpenResty

Most security-relevant Lua parsing lives here, and the truncation defaults are the
finding:

- `ngx.req.get_uri_args()`, `get_post_args()`, and `get_headers()` each stop at 100
  entries by default and **truncate silently** on older versions. The upstream or the
  origin sees arguments the Lua code never did, which is a differential with the Lua layer
  as the blind spot — pass an explicit limit and check the returned error.
- Duplicate headers and args become a table in one position and a string in another, so
  code written for the string case gets a table when the request repeats a parameter.
- `ngx.re` is PCRE, not Lua patterns, with its own option letters: `a` for anchored, `j`
  for JIT, `o` for compile-once. Unanchored is the default here too.
- `ngx.unescape_uri` and the proxy's own decoding are two decoders of the same bytes; the
  canonicalization rules in `second-parsers.md` apply directly.

## Runtime fragmentation

5.1, 5.2, 5.3, 5.4, and LuaJIT differ on integer semantics, `setfenv` versus `_ENV`,
`unpack` versus `table.unpack`, `load` modes, and string-to-number coercion strictness.
Embedded hosts pin different versions, so the same parser accepts a different language
depending on where it is loaded. Name the target runtime in the report's scope section.

## Grep starting points

```
# data treated as code, and bytecode acceptance
grep -rnE '\bload(string)?\s*\(|\bdofile\s*\(|\bloadfile\s*\(|require\s*\(\s*[^"'"'"']'
grep -rnE 'load\s*\([^)]*\)'          # then check for a "t" mode argument

# environment sandboxes
grep -rnE 'setfenv|_ENV\s*=|debug\.|string\.dump'

# unanchored or injected patterns, and the two-value return
grep -rnE ':(match|find|gmatch|gsub)\s*\(' 
grep -rnE 'return\s+\w+:gsub\(|\(\s*\w+:gsub\('

# coercion and unchecked conversion
grep -rnE 'tonumber\s*\(' 
grep -rnE '#\s*\w+\b'                  # length of a possibly-holed table

# metatable-sensitive access on parsed data
grep -rnE 'setmetatable\(|getmetatable\(|rawget\(|rawset\('

# process and file surfaces, and suffix/prefix concatenation standing in for a check
grep -rnE 'os\.execute|io\.popen|io\.open|os\.getenv'
grep -rnE '(io\.open|loadfile|dofile|require|handlelp)\s*\([^)]*\.\.'

# the other hostings' entry points
grep -rnE 'cgilua\.(QUERY|POST|put|handlelp)|r:parse(args|body)|r\.headers_in|wsapi'

# OpenResty limits and decoders
grep -rnE 'get_uri_args|get_post_args|get_headers|unescape_uri|ngx\.re\.'

# LuaJIT ffi on the input path
grep -rnE '\bffi\.(cast|string|new|copy)\b'
```

## Sources

- A. Costin. Lua Code: Security Overview and Practical Approaches to Static Analysis.
  LangSec / IEEE SPW 2017 — the leading-space mutation of an HTML escaper's replacement
  table that leaves `gsub` silently returning its argument untouched, `cgilua.handlelp`
  turning a path-controlled include into code execution, and the four Lua web-hosting
  models. Costin's claim about detecting this statically is that it is "non-trivial ...
  using pure static approaches", which is weaker than undecidability.
