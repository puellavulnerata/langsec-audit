# YAML

Read this during Step 2 when YAML crosses a trust boundary, and read `json-format.md`
alongside it: YAML 1.2 is a superset of JSON, so every JSON accept-set problem is also a
YAML problem, with four more layered on top — type construction from tags, exponential
expansion from aliases, implicit typing that makes a scalar's *spelling* determine its
type, and a specification large enough that no two implementations accept the same
language.

The framing to put in a report: YAML was designed for human authorship. Using it as a
machine-to-machine format means accepting a large, ambiguous input language in exchange
for a convenience that only matters at the moment a human writes the file.

## Tags construct arbitrary types

The strongest finding, and the same one as `pickle`: a tag tells the loader which type to
construct, so the input language is "constructor invocations in the host language."
`!!python/object/apply:`, Ruby's `!ruby/object:`, and SnakeYAML's Java type tags are the
familiar spellings. Anything reachable from untrusted input through a full-schema loader
is remote code execution, and no amount of validating the *resulting* object helps,
because construction happens during the parse.

Every ecosystem has a safe loader, and the finding is the loader choice, not the library:
`yaml.safe_load` in PyYAML, `SafeConstructor` in SnakeYAML, `YAML::XS` gated by
`$YAML::XS::LoadBlessed`, `js-yaml` v4's default `load` (but not pre-v4's). Check the
version as well as the call, since several of these libraries changed which behaviour is
the default, and a migration that kept the old function name kept the old accept-set with
it.

## Anchors, aliases, and merge keys

`&anchor` and `*alias` let a document reference a node defined elsewhere:

- **Expansion.** A chain of aliases each referencing the previous one several times
  expands exponentially — the billion-laughs attack with different syntax. Depth limits
  do not necessarily catch it; total node count is the bound that does.
- **Sharing.** An alias is a reference, not a copy, in many implementations. Two "separate"
  parts of the parsed document are the same object, so mutating one mutates the other.
  Validation that walks the tree and normalizes in place can therefore change a node it
  already checked.
- **Merge keys** (`<<`) splice one mapping into another. They are a YAML 1.1 type absent
  from the 1.2 core schema, so whether they work at all is implementation-dependent, and
  where they do the resulting key set is not visible in the document text.

Forbid all three at the recognizer unless the format genuinely needs them.

## Implicit typing: the spelling is the type

An unquoted scalar's type is resolved from its shape, and the resolution rules differ
between YAML 1.1 and 1.2. Most deployed parsers — PyYAML among them — implement 1.1 while
much tooling assumes 1.2. The consequences are not edge cases:

- `no`, `off`, and `yes` resolve to booleans, so the country code `NO` becomes `false`.
  Implementations vary on whether bare `y` and `n` are included, which is itself a
  differential.
- A leading zero makes an integer octal, so `010` is 8 and a zero-padded identifier
  changes value.
- Colon-separated digits resolve as sexagesimal in 1.1, so `12:30` is 750.
- `1.2` is a float, so a version string loses its meaning; `1.2.3` stays a string, which
  means the *same field* has different types across releases.
- `null`, `~`, and an empty value are all null, so an absent value and an explicit null
  are indistinguishable downstream.

The audit consequence: **a YAML document does not have a schema-independent meaning.**
Any validation performed after loading is validating whatever the resolver decided, and a
peer with a different resolver has a different document. Quote everything that is not
meant to be typed, or use a schema that fixes the type per field before resolution — and
report unquoted scalars on the input path as the ambiguity they are.

## Where the specification exceeds what anyone implements

The 1.2 specification is large, and implementations cover subsets. This produces
divergence that is not attributable to any implementation being wrong:

- **Duplicate keys** are an error per the specification and are accepted last-wins by
  several widely deployed parsers.
- **Multiple documents per stream** are normal YAML: `---` separators mean a "single
  document" load may silently take only the first, while a peer processes all of them.
  Anything appended after a `---` is invisible to a single-document consumer, which is a
  smuggling primitive when two components read the same file differently.
- Indentation, flow versus block style, plain versus quoted scalars, and the handling of
  tabs are all places where implementations differ. The community YAML test suite exists
  to document this; where two components in a system parse the same YAML, it is the
  differential corpus to run against them.

## What to recommend

- If the consumer is a machine, the recommendation is JSON with a schema, and the report
  should say so plainly. Most YAML in machine paths is there because a human wrote the
  first version.
- Where YAML stays, define a **profile**: safe loader, no tags, no anchors or aliases,
  single document, duplicate keys rejected, all scalars quoted or schema-typed. That is a
  recognizable subset — the move `format-design.md` calls recognizing a subset you define
  — and unlike hardening flags it can be stated in the specification.
- Bound document size, node count, and depth. Node count is the one that catches alias
  expansion.
- Where YAML is user-supplied configuration that later becomes another format — Kubernetes
  manifests, CI definitions, templating inputs — the interesting question is what the
  *downstream* consumer does with the resolved values, since the type surprises above
  arrive there silently.
