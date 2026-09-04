# Java parsing idioms

Read this during Step 7 when the target is Java. Memory safety is given; the failures are
deserialization that constructs arbitrary types, library defaults that accept a strictly
larger language than the specification, silent numeric narrowing, and locale-dependent
string operations that make a validator disagree with itself across machines.

## Deserialization is type construction from the input

The strongest finding category in the language, and it outranks everything else here.

- `ObjectInputStream.readObject` on attacker-controlled bytes lets the stream choose which
  classes are instantiated and which `readObject`/`readResolve`/`finalize` methods run.
  The input language is "the transitive closure of gadget classes on the classpath," which
  nobody has enumerated and which changes when a dependency is added. There is no way to
  make this safe by validating the byte stream afterwards, because the construction
  happens during the parse.
  The available mitigation is a JEP 290 `ObjectInputFilter` — set per-stream with
  `setObjectInputFilter`, or globally with `jdk.serialFilter` — allowlisting classes and
  bounding depth, array length, and stream size. Report the absence of a filter as a
  finding in its own right, and an allowlist that is really a denylist as a second one.
- **Jackson polymorphic typing.** `activateDefaultTyping` (and the deprecated
  `enableDefaultTyping`) makes the JSON document choose the concrete class, which is
  `ObjectInputStream` with a nicer syntax. `@JsonTypeInfo(use = Id.CLASS)` on a type
  reachable from untrusted input is the same finding. The safe form is
  `Id.NAME` with an explicit `@JsonSubTypes` registry — a closed enumeration rather than
  an open one.
- The same question applies to XStream, SnakeYAML (`new Yaml()` without
  `SafeConstructor`), Kryo with registration disabled, and any `Class.forName` or
  reflective dispatch on a name derived from input.

## Lookups inside data formats

Log4Shell is the case worth internalizing structurally rather than as a CVE: a *logging*
format acquired an interpreter that performed JNDI lookups and loaded remote classes, so
a string that reached a log call became a program. When auditing, ask of every templating,
interpolation, or "lookup" feature in a data path — logging, config, templating engines
(FreeMarker, Velocity, Thymeleaf, SpEL), expression evaluation in validation annotations —
what its language can reach. A format that can dereference a name is a format that can
fetch, and that is a Step 6 finding as much as a Step 7 one.

## XML defaults are wrong for untrusted input

Every one of `DocumentBuilderFactory`, `SAXParserFactory`, `XMLInputFactory`,
`TransformerFactory`, `SchemaFactory`, and `XPathFactory` resolves entities by default.
That is billion-laughs and XXE, including file reads and SSRF via external DTDs. The
per-factory hardening incantations differ, which is why they get half-applied; look for
`disallow-doctype-decl` set to true, `external-general-entities` and
`external-parameter-entities` set to false, `XMLConstants.FEATURE_SECURE_PROCESSING`, and
`ACCESS_EXTERNAL_DTD`/`ACCESS_EXTERNAL_SCHEMA` set to the empty string. A codebase with
one hardened factory and four defaults is the common finding.

## Numbers

- **`byte` is signed.** `buf[i]` returns −128..127, so `buf[0] == 0xFF` is never true and
  a length assembled without `& 0xFF` on each byte is wrong for half the value space.
  This is the single most common binary-parsing bug in Java.
- **Overflow wraps silently.** No exception, no checked arithmetic by default. Use
  `Math.addExact`/`multiplyExact` on anything input-derived, or `Math.toIntExact` at the
  `long`-to-`int` boundary. `Math.abs(Integer.MIN_VALUE)` is negative, which defeats the
  usual "take the absolute value and index" idiom.
- **Narrowing casts are silent.** `(int) longLength`, `(short) x`, `(char) b`. Each one
  on an input-derived value belongs in the report.
- `Integer.parseInt` throws rather than returning a sentinel — check the caller treats
  the exception as rejection and not as "leave the field at its default." `Integer.decode`
  additionally accepts `0x`, `0`-prefixed octal, and `#`, so it accepts a larger language
  than `parseInt` for the same field.

## ByteBuffer and stream readers

- `ByteBuffer` carries position, limit, mark, and byte order as hidden state. Default
  order is big-endian regardless of platform; `slice()` and `duplicate()` share the
  backing array while carrying independent positions, so two readers of "the same" buffer
  can disagree. A parse that leaves position mid-buffer on a failure path is a partially
  advanced cursor, which Step 3 calls a non-rejection.
- `DataInputStream.readUTF` reads **modified UTF-8**: NUL encodes as two bytes and
  supplementary characters as surrogate pairs, so it neither accepts nor produces standard
  UTF-8. Any wire format that claims UTF-8 and uses `readUTF`/`writeUTF` at one end has a
  differential built in.
- `readLine`, `readAllBytes`, and `Files.readAllBytes` are unbounded. Bound them where the
  limit is a documented property of the format.

## Strings, locale, and normalization

- `toLowerCase()` and `toUpperCase()` without a `Locale` use the default locale. In
  Turkish locales `"TITLE".toLowerCase()` does not produce `"title"`, so a case-folding
  validator passes on the developer's laptop and fails in production, or vice versa. Use
  `Locale.ROOT` explicitly, and treat every locale-sensitive call on the input path as a
  differential between deployments.
- `String.split(regex)` with no limit **discards trailing empty strings**, so
  `"a,b,,".split(",")` has length 2. A field count check written against that is wrong for
  inputs ending in empty fields. `split(regex, -1)` keeps them.
- `Pattern`: `matches()` is fully anchored, `find()` is not anchored at all, and
  `lookingAt()` anchors only at the start. `$` matches before a final line terminator
  unless `Pattern.UNIX_LINES` or `DOTALL` semantics say otherwise — use `\z` for absolute
  end of input, or the same newline-smuggling finding as in Python applies. Catastrophic
  backtracking has no timeout facility.
- Normalize with `java.text.Normalizer` once, before validating, never after.

## URLs, paths, and archives

- `java.net.URL.equals` and `hashCode` perform DNS resolution, so a `Set<URL>` makes
  network calls and two names that resolve alike compare equal. Use `URI` for parsing and
  comparison.
- `URI` and `URL` disagree with each other, and both disagree with browsers and proxies,
  about userinfo, backslashes, and empty hosts. An SSRF allowlist written against one and
  enforced by another is a differential by construction.
- **Zip slip**: `ZipEntry.getName()` is attacker-controlled and may contain `..` or an
  absolute path. Resolve against the target directory and check containment with
  `Path.normalize()` and `startsWith`, before opening the output stream. Also bound the
  entry count and the decompressed size; `ZipInputStream` has no ratio limit.

## The recognizer boundary in Java

The idiomatic form is a `record` with a compact constructor that validates and throws, or
a final class with a private constructor and a static `parse` factory returning a sealed
result type. Fields final, no setters, no public constructor, and no accessor handing back
the original array. Where the code instead passes `byte[]` plus offsets, or a
`Map<String, Object>` straight from a JSON parser, that is the no-validated-type finding.
Bean-validation annotations checked by a framework interceptor are a boundary only where
nothing constructs the object another way; check for that.

## Grep starting points

```
# deserialization
grep -rnE 'readObject|ObjectInputStream|enableDefaultTyping|activateDefaultTyping|JsonTypeInfo|XStream|new Yaml\('
grep -rn 'ObjectInputFilter\|jdk.serialFilter'   # absence is the finding

# XML factories, then check each for hardening
grep -rnE 'DocumentBuilderFactory|SAXParserFactory|XMLInputFactory|TransformerFactory|XPathFactory'

# unsigned-byte and narrowing errors
grep -rnE '\(int\)|\(short\)|\(byte\)|\(char\)'
grep -rnE '\[[a-z]+\+\+\]\s*(==|!=|<|>)' 

# reflective dispatch on input
grep -rnE 'Class\.forName|getMethod\(|newInstance\('

# locale-dependent folding and split semantics
grep -rnE '\.to(Lower|Upper)Case\(\s*\)|\.split\('

# archives and paths
grep -rnE 'ZipEntry|getName\(\)|new File\(.*getName|Paths\.get\('
```
