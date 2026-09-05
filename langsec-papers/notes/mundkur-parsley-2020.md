# mundkur-parsley-2020

## What it is

A DARPA-funded research report (Mundkur, Briesemeister, Shankar of SRI International;
Anantharaman, Ali, Lucas, Smith of Dartmouth) describing the design of Parsley, a
declarative data format definition language, and the pipeline intended to compile
specifications into verified parsers. The premise is that grammars for common data formats
— ELF and PDF are the named examples — are context-sensitive and heterogeneous in a way
programming-language grammars are not, and that existing DDLs (DFDL, PADS) cannot express
the constructs those formats contain. Parsley's answer is a PEG core with an attribute
grammar for context, a constraint system for data dependency, a module system for nested
grammars, and a total functional expression sublanguage underneath all three. §2 is the
language design, §3 the processing pipeline, §4 three case studies (MAVLink, ELF, PDF), §5
related work. It is a design paper: nothing in it is evaluated, and much of it is written
in the future tense.

## Claims and figures

- **Two sublanguages (§2).** A *grammar* sublanguage — PEG primitives and combinators plus
  the attribute system — and an *expression* sublanguage used in attribute updates and
  constraints, which is strongly typed, polymorphic, has user-defined types and functions,
  and is "a total language by construction, that ensures that recursive and iterative
  computations always terminate." Statements are the only imperative construct and consist
  solely of assignments to synthesized attributes.
- **Why a PEG core (§2).** Two differences from EBNF-over-CFG are named as the reason:
  ordered rather than nondeterministic choice, and syntactic predicates. The choice is
  motivated by "deterministic execution and amenability to formalization", citing Ford and
  the Blaudeau–Shankar verified PEG interpreter.
- **Constraints are guards evaluated before parsing proceeds (§2).** A rule can be written
  `φ r`, where the boolean φ is evaluated before deciding to continue with r; on failure,
  "parsing backtracks to the most recent choice point, and continues with the next
  alternative." Non-terminals carry inherited and synthesized attributes; terminals have a
  default attribute of type byte or byte-string. The Kleene star takes an optional
  context-sensitive bound, `r*e?`, where e is an integer expression limiting the number of
  matches.
- **A module system for nested grammars (§2).** Motivated by two concrete shapes: several
  packet formats composed into one networking stack, and several image and font formats
  nested inside one document format.
- **Offset manipulation is not in the language (§2, "Extensions under development").**
  Only `scan(c)` and `scanR(c)` exist, scanning forward and backward respectively for a
  literal and moving the parse offset to the match. Seeking is under consideration,
  declaratively from the specification or procedurally under application control, and "a
  design challenge is to ensure both types of manipulations are supported and compose
  well." The paper's own framing: "this is one of the most security-critical aspects of
  parsing: ensuring that offsets derived from untrusted data are used in valid ways."
- **The scans are unbounded in the grammar (§2, footnote 1).** "The scans are not
  explicitly bounded", and the footnote adds that they are implicitly bounded by the
  runtime system, which knows the size of the parsing buffer. Bounded scans "should be
  straightforward to introduce if required."
- **The pipeline has two obligations (§3, Figure 2).** The compiler type-checks, checks
  L-attributedness, and generates prover definitions for PVS safety checks — the example
  given is that data-dependent values may index arrays only if suitably constrained — and
  it "flags the use of constructs such as `scan(c)`, which can create the potential for
  polyglot formats." Separately, the generated parser annotates its result with grammar
  metadata constituting a *proof of parse*, re-checked by a generic, grammar-independent
  verifier "simple enough to include in the application itself", which also gives
  tamper-resistance across serialize-deserialize.
- **Why L-attributed (§3).** Attribute computations for network protocols must run on
  partially constructed parse trees, unlike programming-language attribute grammars where
  the whole tree is available. L-attributed grammars — those where attributes to the left
  of the current node are already final — suit top-down PEG processing and ease
  backtracking, "as individual attribute values do not need to be unwound."
- **MAVLink (§4.1).** Payloads span 0 to 255 bytes across 18 message types and 91
  commands. The packet carries two integrity mechanisms and an optional third: a 1-byte
  length field covering the rest of the packet, a 2-byte checksum after the payload, and
  an optional 13-byte signature. In the Parsley listing the payload is a Kleene star
  bounded by the length field, `[Byte * $int_of_byte(pll)]`, and both integrity checks are
  *constraints inside the production*: `[crc == compute_checksum(pld)]` and
  `[verify_sig(sig)]`.
- **ELF (§4.2).** "The widths and endianness of the fields of various ELF structures in
  the ELF file are determined only after some initial parsing of the ELF header." Two
  bytes of the 16-byte ident block — class and data — are stored into an `elf_ctxt` record
  of `{endian, wordsize}`, which is then passed as an inherited attribute to every
  subsequent field parser. `ELFInteger16`, `ELFInteger32` and `ELFWord` are each an
  ordered choice whose arms are guarded by constraints on that context, "an idiom similar
  to a switch statement". The ident constraints are class ∈ {1,2}, data ∈ {1,2}, version
  == 1, OSABI in 0x00–0x11; the header constraints include type ∈ [0,4] ∪ {0xFE00, 0xFEFF,
  0xFF00, 0xFFFF}, machine ≤ 100, version ∈ {0,1}, and header size ≥ 52 for ELF32 or ≥ 64
  for ELF64.
- **PDF (§4.3).** Only the core object syntax is specified, and whitespace handling is
  elided from the listing. An `obj_ctxt` of type `map<(int, int), typeof(PDFObj)>` is
  threaded as an inherited attribute; `IndirectObj` constrains the object number and
  generation to be non-negative and then requires `!i.ctxt.contains((n.val, g.val))` — the
  (id, generation) pair must not already be defined. `PDFObj` is an ordered choice over
  the object types.
- **What the related work section claims (§5).** The DDLs surveyed "do not address such
  data constraints", the example being that a PDF page tree object should not have cycles.
  Nail has dependent fields but no constraint expression language; DFDL has "limited
  support for user-specifiable constraints"; PADS uses let-bindings where Parsley uses
  inherited attributes; Yakker's attribute system is absent from its abstract syntax, so
  whether it has synthesized attributes is unclear; Narcissus proves encoders and decoders
  are inverses, which Parsley does not attempt.

## Generalizes

**An integrity check belongs inside the recognizer, as a guard, not after it.** The
MAVLink production is the clean statement of Rule 2 for any checksummed or signed message:
the checksum constraint sits between the payload rule and the end of the production, so a
packet failing it is never a value the rest of the program can hold. The transferable
audit question is the ordering — is anything read out of the packet before the checksum is
verified, and does the signature cover exactly the bytes that were parsed.

**Some fields configure the parse of every later field.** ELF's class and data bytes
decide the width and endianness of everything after them; a version, a character-set
declaration, or a negotiated option does the same elsewhere. Parsley's shape makes the
dependency impossible to lose — the context is an explicit inherited attribute passed to
each field parser, and a field parser that did not receive it cannot compile. Hand-written
code carries the same context in a global, a compile-time constant, or a per-site guess,
and a reader that consults a default where it should consult the parsed value is wrong
only on the files that use the other setting. This is Step 4's negotiated-parameters
question arriving at the message level.

**Uniqueness of an identifier is a grammar constraint, and usually is not enforced.** The
PDF rule refuses an indirect object whose (number, generation) pair is already in the
context. Any format with an id space — object numbers, ZIP central-directory names,
section names, message ids — has the same question, and "first wins", "last wins" and
"reject" are three different languages that two implementations will not agree on by
accident.

**A DDL describes the message language and nothing else.** The paper states the exclusion
as a design decision: Parsley "is not intended to explicitly support aspects not directly
related to parsing, such as specifying protocol state machines for network protocols, or
rendering state for document formats". So a project that adopts a DDL has done nothing at
all about Step 4, and the report should say so rather than crediting the tool with more
than it claims.

**A parsing-only specification builds in a differential.** Serialization "we have left for
later investigation", so the encoder is a second implementation of the same format written
by hand, with no mechanical relationship to the parser. Narcissus is named as the contrast
that proves the inverse property. Ask of any generated parser where the *writer* came
from.

**Totality as a deliberate power cap.** The expression sublanguage is total by
construction so that no constraint or attribute computation can fail to terminate. That is
Rule 1 applied to the recognizer's own auxiliary language rather than to the input format
— worth recognizing as a design move wherever an escape hatch (a callback, a predicate, an
embedded scripting language) is added to a grammar.

## Specific

The Parsley surface syntax and standard library — `Int8`, `Int16LE`, `$int_of_byte`,
`option`, the `<ctxt = ...>` inherited-attribute initializer — and the abstract syntax of
Figure 1. PVS as the prover, the planned Rust code generator, and the `format.ply` /
`format.info` pipeline artifacts.

The ELF ident field values and the header constraint ranges are an ELF checklist, not a
general one. The MAVLink field layout, the 18 message types and 91 commands likewise.

L-attributedness is Parsley's design choice, made because it eases PEG backtracking. What
generalizes from it is the underlying question — what does a backtrack have to undo
besides the cursor — not the property name.

The claims in §5 about Nail, DFDL, PADS and Yakker are the authors' reading of those
systems in 2020, not measurements, and should not be repeated as facts about those tools
today.

## Audit actions

- For every checksum, MAC or signature on a message, establish the order: is verification
  a step of recognition, or a step that happens after fields have already been read out?
  Name the first read of any payload field and check it is downstream of the verification.
- Enumerate the fields that configure how later fields are read — endianness, word size,
  version, character set, a negotiated extension — and then check every later reader
  against them. A `#ifdef`, a global, or a hard-coded little-endian read in a format that
  declares its endianness is the finding, and it is invisible on the test corpus.
- Where a format has an identifier space, find the code that populates the id-to-object
  map and read the collision case. Silent overwrite, silent skip, and rejection are three
  languages.
- Count the constraints and inherited attributes in any DDL description of the format;
  that count is the format's data-dependency count and answers Step 2 faster than an
  argument. (Already recommended in the tree.)
- If a project has adopted a DDL, ask separately about the session language and the
  serializer. The DDL covers neither, and both are where the second parser lives.
- Where an unbounded search primitive exists — `scan`, `memchr`, `strstr`, a reverse regex
  — ask what bounds it. Parsley's own answer is that the runtime bounds it by buffer size,
  not the grammar, which is exactly the situation in hand-written code with no compiler to
  flag it.

## Rules

Rule 1 — the constraint and attribute counts make the format's context-sensitivity
countable; the total expression sublanguage caps the recognizer's own computational power;
the compiler's polyglot flag on `scan` marks the one construct that escapes the formalism.
Rule 2 — constraints are evaluated before parsing continues down a branch, and the MAVLink
checksum and signature guards are recognition, not post-processing. Rule 3 — the proof of
parse re-checked by a small grammar-independent verifier is a way to cross a trust
boundary without a second parser; the absent encoder is a differential the design creates.

## Limits

- **Work in progress throughout, with no evaluation of any kind.** "We present our ongoing
  work"; the safety properties are being developed; the parsing automaton is being
  defined; the Rust code generator is planned. No performance numbers, no corpus, no bug
  found, no generated parser measured against anything.
- **No complete grammar for any format.** PDF is "the core PDF object syntax" with
  whitespace elided, ELF is the ident block and file header, MAVLink is one packet. The
  paper never claims Parsley can express all of PDF or ELF; it says it is "attempting to
  use it to capture more data formats, in order to gauge the extent to which existing data
  formats can be specified".
- **Nothing is claimed proved.** The PVS safety checks and the proof-of-parse verifier are
  described as the pipeline's design. The proof-of-parse technique is not Parsley's — the
  paper says it builds on Blaudeau and Shankar's formalized PEG parsing and its
  independently verifiable parse results.
- **Bounded computation is an aspiration.** "A crucial requirement is to ensure that the
  computation performed by the parsing automaton is bounded and well-characterized … We
  are attempting to provide formal guarantees that this will be the case." No such
  guarantee is offered in the paper.
- **Offsets and seeking are not in the language**, and how they should compose with
  backtracking is stated as an open design challenge. Nothing here supports a
  recommendation about how a parser should handle a reposition.
- **Serialization, protocol state machines, and rendering state are all out of scope**,
  the first by deferral and the last two by design.
- The API between application and parsing library is named as unresolved and as likely to
  differ between streaming network formats and document formats — so nothing here says how
  a generated parser should be integrated.

## Existing coverage

Two files rest on this paper and both cite it in `## Sources`.

`parser-combinators.md`, "Data-definition languages: the grammar as a separate artifact"
(lines 162–200), carries the bulk: Parsley named with its affiliations and year (165–166),
the PEG core with attributes and constraint guards (171–174), the total expression
sublanguage and L-attributedness (178–181), the `scan` primitive with its polyglot flag
and runtime-supplied bounds plus the `memchr`/`strstr` grep that transfers it (183–192),
the index proof obligations (190–192), and the proof of parse re-checked by a
grammar-independent verifier (194–200). `trust-chains.md`:100–105 reuses the scan material
for backwards parsing, with its own Sources entry at 205–207.

Checking the prose against the paper:

- **Supported.** `parser-combinators.md`:171–174 — the PEG core, inherited and synthesized
  attributes, and a boolean guard that "runs before parsing continues down that branch"
  are §2 almost verbatim.
- **Supported.** `parser-combinators.md`:178–181 — the total expression sublanguage (§2)
  and L-attributed grammars easing backtracking because attribute values to the left are
  final and need no unwinding (§3).
- **Supported, with a naming slip.** `parser-combinators.md`:183–185 says "Parsley's
  `scan` primitive, which moves the parse offset forward or backward". There are two
  primitives: `scan(c)` forward and `scanR(c)` backward (§2). The audit action is
  unaffected, but a later run that quotes `scan` as the backward search will be quoting
  something that does not exist. Same slip in `trust-chains.md`:101, which says "an
  explicit seek or scan primitive" — Parsley has no seek; seeking is listed as an
  extension under consideration.
- **Supported.** `parser-combinators.md`:185–187 — the polyglot flag and "its bounds come
  from the runtime rather than the grammar" are §3 and footnote 1 exactly.
- **Overstated on maturity.** `parser-combinators.md`:190–192, "The same tools generate
  proof obligations for data-dependent values used as indices". §3 says the compiler
  generates prover definitions and then "We are developing the safety properties that can
  be used by a theorem prover (PVS in our case) to verify that the Parsley specification
  is a 'safe' grammar." The design is as described; the capability is not reported as
  existing. The sentence would be honest as "are designed to generate proof obligations".
  This is the general shape of the section's one weakness: the Parsley material reads as a
  description of a working system, and the paper is a research report on work in progress.
- **Supported, with the credit in the wrong place.** `parser-combinators.md`:194–196, the
  proof of parse re-checked by a grammar-independent verifier, is §3 — including the
  serialize-deserialize motivation the prose then uses. But §3 and §5 both say Parsley is
  building on the approach of Blaudeau and Shankar's verified packrat parser interpreter
  (CPP 2020); the technique is not Parsley's contribution. The Sources entry at 302–305
  attributes it to Parsley without qualification.
- **Overstated relative to this source.** `trust-chains.md`:100–102, "Backwards parsing is
  also the construct that no grammar formalism expresses. A data-definition language has
  to add an explicit seek or scan primitive to describe it, and the langsec DDLs flag uses
  of that primitive as polyglot-enabling." This paper supports the narrower claim: Parsley
  added `scan`/`scanR` because PDF requires searching backward from the end of the file,
  and the Parsley compiler flags `scan(c)` as creating polyglot potential. It says nothing
  about other DDLs' flagging behaviour, and makes no universal claim about grammar
  formalisms. If the plural and the universal are supported, it is from another source.
- **Not found in this source.** `parser-combinators.md`:174–178, "Every constraint and
  every inherited attribute in such a specification is one data dependency the format has,
  written down … counting its constraints is the fastest honest answer to Step 2." This is
  the tree's own inference and is framed as advice rather than as a Parsley result, which
  is right. Only worth noting so that nobody later attributes the counting method to the
  paper.

What is in the paper and nowhere in the tree: the MAVLink checksum-and-signature-as-guards
example, the ELF endianness-and-wordsize context as an inherited attribute, the PDF (id,
generation) uniqueness constraint, the explicit exclusion of protocol state machines, and
the deferral of serialization. Those are the Audit actions above.
