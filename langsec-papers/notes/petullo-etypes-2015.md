# petullo-etypes-2015

## What it is

Petullo and Suh answer two questions left open by Etypes, the mandatory distributed type
system of the Ethos operating system: is it general enough, and is it convenient enough.
Ethos gives every OS object — file, IPC channel, network connection — a type UUID and
refuses any read or write whose bytes are not well-formed for that type, so recognition
happens in the kernel and no user program in any language can opt out. Generality is
argued by exhibiting `bnf2etn`, a compiler that turns a BNF grammar in a relaxed Chomsky
Normal Form into Etypes Notation declarations whose well-formed values are exactly the
valid syntax trees of that grammar. Convenience is argued by example: a calculator RPC
client and server, and an HTML-like markup language HYPER, with the generated construction
routines shown beside Java/renderSnake. This is a follow-on to the 2014 Ethos types paper,
which holds the implementation details and the only quantitative claims. There is no
evaluation here — no performance numbers, no code-size measurement, no user study, no
security testing.

## Claims and figures

- **The three properties** (Section I): every Ethos object has a declared type; Ethos
  forbids programs from writing ill-formed data to an object; Ethos forbids programs from
  reading ill-formed data from an object. Both directions, enforced in the kernel.
- **The layering argument** (Section I), the paper's sharpest audit-relevant sentence:
  because Etypes lives in the operating system, "programs cannot avoid its protections, no
  matter which programming language specifies them. This is in contrast to input-language
  verifiers whose present layering leaves them discretionary (e.g., Thrift and Protocol
  Buffers)." Also contrasted: language-level document type systems such as XDuce, and
  type-safe operating systems that require every program to run in one runtime
  (Singularity, JX).
- **The type inventory** (Table I): integers (`intX`/`uintX`, X in 8/16/32/64), bool,
  float32/64, pointer, array of fixed length `n`, tuple of arbitrary length, string,
  dictionary, struct, tagged union, `Any`, and RPC. Wire format eCoding is little-endian;
  lengths are 32-bit; UUIDs are byte arrays; a tuple, string or dictionary is encoded as
  `length ‖ values`.
- **The discriminator rule** (Table I footnote), the one concrete recognizer detail in the
  paper: a union's tag is a uint64 on the wire, but decoding throws an error if the tag is
  greater than or equal to the number of fields in the union, and the encoder will not
  generate an invalid tag. Both halves are stated.
- **The transformation** (Section III, Rules 1–3). An identifier on the left of two or
  more productions becomes a tagged union with one field per production. An identifier on
  the left of exactly one production becomes a type synonym. Two or more variables on the
  right of a production become a struct with one field per right-side identifier, named by
  concatenating the field names. Figures 1–2 work an arithmetic-expression grammar;
  Figures 6–7 work HYPER; the slides restate the rules with smaller examples.
- **The correspondence claim** (Section III, stated as an iff on slide 14): data is
  well-formed with respect to the eNotation `N = bnf2etn(G)` if and only if it represents
  a valid parse tree under `G`. Consequently "Etypes rejects invalid syntax trees and thus
  no process can receive one from or produce one for another process." Asserted; there is
  no proof in the paper.
- **The CNF cost** (Section II). With `|G|` the sum of `|Aα|` over productions, the most
  space-efficient known conversion to CNF produces grammars of size `O(|G|²)`, citing
  Lange and Leiß. `bnf2etn` therefore accepts a relaxed form, `X0 ::= X1,…,Xn`, with no
  uniqueness requirement on the `Xi` and the left-side variable permitted on the right
  (Section III) — which is why the HYPER grammar in Figure 6 reads naturally.
- **Terminals are types, not characters** (Section III). What look like terminals in the
  input BNF (`uint64`, `bool`, `string`) are references to types Etypes already knows. The
  information a text grammar carries in a keyword like `while` is carried in Etypes by the
  union tag. So the output is not a recognizer for the format's *text*; it is a type whose
  values are the format's syntax trees.
- **Accidental context-sensitivity** (Section III), the reusable design claim. Some
  protocols are context-sensitive for reasons that a redesign removes, and the paper gives
  two worked replacements. An object's type UUID replaces HTTP's MIME-type delimiter
  fields, which is an in-band marker. And Etypes replaces HTTP chunked encoding with
  encodings in which each "chunk" is a valid type with a self-evident length, one element
  of a larger tuple, array or dictionary — citing CVE-2002-0392 and CVE-2013-2028 as
  chunked-encoding vulnerabilities. A weaker second claim: arrays and tuples "provide
  features resembling some of those found in context-sensitive languages", because the
  length rides in the encoding rather than in a field the grammar must relate to a later
  element.
- **Blinded data** (Section III), the honest boundary condition. For OS-level recognition
  to work, programs must not blind their outputs: an encrypted or compressed output does
  not appear in its expected form and would be rejected by the recognizer. Ethos resolves
  this by performing encryption in the operating system, so the kernel still sees
  cleartext; compression is proposed as a similar service.
- **What Etypes deliberately does not do** (Section III, "Specialized type systems"): no
  linear types, no dependent types, no union types in the subtyping sense. An Etypes
  pointer graph built with pointers "might contain cycles or aliases, and neither Etypes
  nor many programming languages' type systems provide a way to prevent this." Those
  checks are left to program logic.
- **Why convenience is a security property** (Section IV). A programmer who declares a
  string type that in fact carries an encoding of another type gets the string recognized
  and nothing about the encoded value: "Ethos could verify the validity of these strings,
  but would be unable to check the encoded data they bear." The whole convenience argument
  exists because this bypass is always available.
- The claim that Etypes reduces input-handling code refers the tens-of-thousands-of-lines
  figure to the 2014 paper; no number is measured here (Section IV). Figures 8 and 10
  place the generated `mkOrdList` nesting beside Java/renderSnake and argue there is
  little difference in programming complexity.
- **The residual cost** (Section IV). Tree-walking code like Figure 9's `printOL` must be
  written for each type, with a `default: panic("Ill-formed") // Ethos prevents` arm. The
  authors say this is always the case when processing syntax trees, and that eNotation's
  benefit is removing lexical analysis and parsing, not tree walking.
- **The scope statement**, made twice and worth quoting when citing this paper (Section
  III and Section V): "We did not design Etypes to directly represent string-based
  to-be-parsed languages such as HTML"; "a program which currently uses HTML would have to
  be rewritten to instead make use of eCoding syntax trees"; and "we are not concerned
  with encoding existing network protocols using Etypes, but rather with showing Etypes is
  expressive enough to specify replacement protocols."

## Generalizes

- **Mandatory versus discretionary recognition.** The question — can any code path in this
  system reach the bytes without going through the recognizer? — is askable of any
  architecture, and for Thrift, protobuf, JSON Schema, and every in-process validator the
  answer is yes, by calling the layer below. This is the note's most transferable idea and
  the skill's Rule 2 currently has no vocabulary for it: it asks where the recognizer
  boundary is, not whether the boundary can be walked around.
- **Recognition on the output path, enforced.** Ethos rejects ill-formed writes as well as
  ill-formed reads. Most systems validate on read and never on write, and a component that
  emits a message no conforming sender could have produced is a differential source that
  is invisible from the reading side. This is `hermerschmidt-unparsers-2015`'s claim
  arriving from the other direction; the two papers agree and should be placed together.
- **The string-carrying-a-type failure.** A schema that declares a field as an opaque
  string or byte array, where the value is in fact a nested document, means the recognizer
  covers the outer format only and the inner one is recognized nowhere. Entirely general:
  protobuf `bytes` and `Any`, a JSON string containing JSON, an XML text node holding
  base64, a database column holding a serialized blob, a header carrying a structured
  value. Auditable by grepping the schema for string and bytes fields and asking, per
  field, what parses the contents.
- **Context-sensitivity is often accidental**, and the two named replacements are concrete
  moves an auditor can recommend: an out-of-band type identifier instead of an in-band
  delimiter, and self-describing framed elements of a container instead of a length prefix
  that the reader must relate to what follows.
- **A discriminator must be bounded by the number of defined alternatives, on both sides**
  — the decoder rejects an out-of-range tag, the encoder cannot produce one. That is
  exactly the check a shotgun parser omits, and the union-tag footnote states it cleanly.
- **The transformation rules as a design pattern rather than a tool.** A production with
  alternatives is a tagged union; a production with a sequence is a struct; a grammar so
  encoded makes "these bytes are a valid parse tree" a type-checkable property. That is
  the precise argument for why an IDL beats an ad-hoc wire format, and it survives the
  fact that nobody runs Ethos.

## Specific

Ethos, eNotation, eCoding, `bnf2etn`, `et2g`, `eg2source` and their file conventions are
system facts with no deployment. The resolution of the blinding problem — put encryption
in the kernel so the recognizer still sees cleartext — is available only to a design that
owns the whole stack, and stating it as a recommendation elsewhere would be dishonest. The
C and Go language bindings and the concrete eCoding layout (little-endian, 32-bit lengths)
are likewise particular.

## Audit actions

- Ask of the recognizer under audit: **can any code path reach the bytes without it?**
  Name the API that bypasses it and the call sites that use it. A validator a caller may
  skip is discretionary, and the report should say so rather than treating the validator's
  existence as the answer.
- Check whether anything recognizes the **output**. Most systems do not. A component that
  can emit a message no conforming sender could produce is a differential generator, and
  the finding is available without finding a specific malformed emission.
- Grep the schema or IDL for `string`, `bytes`, `Any` and equivalent opaque fields, and
  ask per field what parses the contents and where. Each is a recognizer boundary the
  schema does not cover, and the schema's existence conceals it.
- For every discriminator, tag or type field: is it bounded by the number of defined
  alternatives on decode, *and* is the encoder incapable of producing an out-of-range
  value? Report the missing half.
- Where a format is context-sensitive because of an in-band delimiter or a chunked
  encoding, ask whether that context-sensitivity is essential or accidental, and offer the
  two concrete replacements above. This is a "what would weaken it" answer for SKILL.md
  Step 2, which asks for one and does not always have one to give.
- Establish where recognition happens relative to decryption and decompression. A payload
  that is encrypted or compressed when it passes the recognizer has not been recognized,
  and the report should say what was recognized in between.

## Rules

**Rule 2 primarily**, and it sharpens Rule 2 in a way the skill does not currently state:
full recognition before processing is worth little if a program can decline to invoke the
recognizer. Mandatory versus discretionary belongs beside "where is the recognizer
boundary". The second Rule 2 sharpening is that the rule has an output side.

**Rule 1**: the argument that certain protocols' context-sensitivity is accidental, with
two worked replacements, is a direct instance of weakening the input language.

**Rule 3** lightly: exchanging typed parse trees rather than text is a composition remedy
— both sides derive their recognizer from one type graph — but it works by not shipping
text at all, and it inherits the usual caveat for anything above deterministic
context-free rather than escaping it.

## Limits

- **No evaluation of any kind in this paper.** No performance numbers, no code-size
  measurement (the lines-of-code claim is referred to the 2014 paper), no user study
  behind the convenience argument, no security testing, no deployment. Convenience is
  argued by placing two code fragments side by side.
- **Generality is shown for context-free grammars only, and only for their syntax trees**
  — not for parsing the existing textual languages. The paper says twice that Etypes was
  not designed to represent string-based to-be-parsed languages such as HTML, and that an
  existing HTML program would have to be rewritten. Citing this paper as evidence that a
  format can be "made context-free" would misread it.
- **The iff correspondence is asserted, not proved.** There is no theorem and no proof,
  only the three transformation rules and worked examples.
- **The CNF blowup is real**: `O(|G|²)` in general, mitigated but not eliminated by their
  relaxed normal form, whose expressiveness relative to strict CNF is asserted rather than
  characterized. Further relaxation is listed as future work.
- **Well-formed means "a valid parse tree", not "safe to process".** By the authors' own
  statement, an Etypes pointer graph may contain cycles and aliases and nothing in the
  type system prevents it. No bound on depth, size, repetition or recursion follows from
  the type, so the resource-exhaustion and cyclic-reference findings are untouched.
- **Recognition covers only what the type declares.** Value ranges, cross-field
  relationships, and every semantic constraint remain program logic, and Etypes says
  nothing about them. The `default: panic("Ill-formed")` arm is still written by hand in
  every tree walker.
- **Blinding is an unresolved gap outside Ethos.** Any system where the payload is
  encrypted or compressed before the recognizer sees it gets nothing from this design, and
  the Ethos answer does not transfer.
- The "discretionary" criticism of Thrift and Protocol Buffers is about **layering, not
  about the quality of their recognizers**, and must be reported that way.

## Existing coverage

SKILL.md Step 3 already asks whether there is a data type that can only hold valid input
and whether it is the type the rest of the code assumes, and Step 7 lists "no validated
type" as one of the three recurring failures. What is absent is the
mandatory/discretionary axis — the question of whether the boundary can be walked around —
and the output side of the same question.

`protobuf-format.md` covers the opaque-payload problem for one format in detail: wire type
2 means a `bytes` field can be reinterpreted as a nested message and vice versa, and
`google.protobuf.Any` "carries a type URL and opaque bytes: the type of the payload is
attacker-controlled", with the recommendation to allowlist it or replace it with a
`oneof`. Petullo's version is the general statement of that file's specific finding.

`context-sensitivity.md` and `format-design.md` cover length fields, in-band delimiters
and weakening a format; `format-design.md`'s ordered list already begins "Remove the
length-value dependency" and "put the length out of band", which is where the
MIME-delimiter and chunked-encoding replacements land. `multipart-format.md` covers MIME
delimiters directly; chunked encoding appears in `multipart-format.md`,
`format-design.md`, `cbor-format.md` and SKILL.md Step 4. `parser-combinators.md` covers
generating recognizers from a grammar.

Nothing in the tree covers OS-level or otherwise mandatory recognition, and nothing treats
output-side recognition — the same gap `hermerschmidt-unparsers-2015` identifies. The
corpus holds the predecessor paper as `petullo-ethos-types-2014`, which carries the
implementation details and the lines-of-code figure this paper cites; read it before
placing anything from here.
