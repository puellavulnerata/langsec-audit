# levillain-parsifal-2014

## What it is

Levillain (ANSSI) describes Parsifal, a camlp4 preprocessor over OCaml that turns
declarative descriptions of binary formats into parsers. The paper is a tool report, not
an experiment: it explains the design, walks a PNG parser through four increments, gives
three small performance comparisons, and closes with the format and language lessons the
author drew from three years of writing parsers with it. The motivating problem is
analysis rather than production consumption — ANSSI needed to study the EFF SSL
Observatory scan of port 443, and found existing TLS stacks unusable for it because they
were "limited (some valid options are rejected), laxist (they silently accept wrong
parameters) or fragile (they crash on unexpected values, even licit ones)". Three earlier
attempts — Python, C++, and hand-written OCaml — failed on speed, on memory bugs, and on
verbosity respectively. The tool's unit is the PType: an OCaml type paired with `parse`,
`dump` and `value_of` functions, generated from `enum`, `struct`, `union`, `alias` and
ASN.1 declarations, with an escape hatch to hand-written PTypes. Formats described include
TLS, X.509, BGP/MRT, DNS, Kerberos, TCP/IP, TAR, PE, PCAP, PNG and DVI. Parsifal is
BSD-ish open source at `github.com/ANSSI-FR/parsifal`.

## Claims and figures

The three tables in Section 4 are the only numbers, and the author calls them "very
partial comparisons" that "only cover few use cases".

- **TLS certificate extraction**, same author, three implementations of the same task, run
  over a mixed input containing valid TLS and unrelated responses (Section 4.1): C++ 8,500
  LOC / 100 s; hand-written OCaml with a DSL 4,000 LOC / 40 s; Parsifal 1,000 LOC / 8 s.
- **PNG over 63,000 images**, written by the same intern in both languages (Section 4.2):
  C 4,000 LOC / 1.5 h; Parsifal 350 LOC / 4 h. About eleven times less code, about 2.7
  times slower.
- **MRT/BGP**, implementations by different people (Section 4.3): libbgpdump in C 4,000
  LOC / 23 s; an independent OCaml implementation 1,200 LOC / 180 s; Parsifal 550 LOC / 35
  s. The Parsifal replacement took three days to write, and the motivation was that
  libbgpdump "crashed due to complex memory bugs" whose cause they could not determine.
  The author's own reading: "it is sometimes acceptable to pay the price for robustness,
  as in the MRT case."
- **The type should not be able to represent an inconsistent object** (Section 2.3,
  snippets 12–14). The straightforward `struct png_chunk` keeps `chunk_size` and
  `chunk_crc` as fields, so a value can be built whose length or CRC disagrees with its
  data — "useful for fuzzing purpose, but it makes it harder to produce valid values". The
  hand-written replacement PType drops both fields from the type entirely: `parse` reads
  the size, peeks the covered bytes, parses the content, reads the CRC and fails on
  mismatch; `dump` recomputes both. Constructing a chunk then requires only a type and a
  payload.
- **The design choice is stated as a trade** (Section 2.3): "An assumed design choice in
  Parsifal is to simplify the manipulation (parsing and dumping) of valid files when
  possible, even if it makes other use cases (like fuzzing) less accessible." The
  conclusion repeats it — "Parsifal is not meant to write fuzzers" — and Section 6
  contrasts this directly with Scapy, whose goal included forging invalid packets.
- **Good format properties** (Section 5, "On formats"). Simple TLV structures are "very
  easy to parse" and, decisively, "allow for partial parsing (for example when considering
  unknown extensions)". PNG is named as the concrete good example, with the caveat that "a
  strict encapsulation of containers (length, CRC) could further simplify the parsing".
- **Bad format property 1: non-linear parsing.** "To analyse a PE, you have to walk
  through the file using offsets, forwards and sometimes backwards. This is now possible
  in Parsifal, but it is very hard to check properties on such file formats" (Section
  3.4). Section 5 generalizes: "non-linear parsing makes it unnatural to check whether the
  data we parse are in a licit location; this is the case in PE and JFIF formats, the
  latter actually being similar to a filesystem with directories and entries."
- **Bad format property 2: an element whose length is knowable only from a complete opcode
  table.** DVI is "an interesting anti-pattern": a file is a list of `(opcode, detail)`
  commands where the detail *and its length* depend on the opcode, so "it is thus
  necessary, to parse a given file, to at least know the lengths of the DVI commands it
  contains. This clearly is not a desirable property, since it prevents a format from
  being extensible: adding new commands would probably break command alignment in older
  implementations, even if these commands are optional" (Section 3.3).
- **DNS name compression needs a parse context** (Section 3.2). Compressed resource
  records reference domain names by offset from the start of the message, so parsing
  carries a hash table from offset to domain, and dumping carries the mirror-image table
  of offsets already emitted. The paper treats this as an expressivity requirement, not as
  an attack surface.
- **Unknown content gets a typed representation rather than a guess or a failure**
  (Sections 2.1 and 2.2). A `union` takes a default constructor — `UnparsedChunkContent`
  holding the raw string — so an unrecognized chunk type yields a value that says so. The
  `safe_union` container provides the same fall-back when a parse function raises, and
  `length_constrained_container (AtMost 80)` puts a length bound in the description rather
  than in code.
- **Language claims** (Section 5, "On the language"): garbage collection makes "double
  frees, buffer overflows" impossible, immediately qualified by footnote 6 — "this alone
  is far from perfect, since we may avoid arbitrary execution but not a fatal exception".
  Pattern-matching exhaustiveness checking is singled out as the feature that catches
  unhandled cases.
- **Related work assessments** (Section 6). Scapy was tried first and rejected for speed
  and for Python's weaker guarantees. binpac (the Bro DSL) compiles to C, "which does not
  offer the same guarantees as OCaml", and an external preprocessor makes it hard to
  hand-write the parts that need hand-writing. Parsec is judged to be "essentially used to
  parse LL[1] grammars, which does not always fit binary formats".

## Generalizes

- **A validated type should not carry a field whose value is derived from its other
  fields.** The PNG chunk rewrite is the clean statement of it: length and CRC are not
  data, they are consistency claims about data, and keeping them as fields makes an
  inconsistent value constructible. Removing them makes the invariant hold by
  construction, checks it once at parse and re-establishes it once at dump. This applies
  to any format with a length prefix, a checksum, a count, a total, or a duplicated field,
  in any language with a type system — it is the "make the contract a type" recipe with
  the sharper requirement that the type be *exactly* the non-derived content.
- **Whether invalid values must be representable is decided by what the code is for, and
  the two answers exclude each other.** Parsifal chose easy manipulation of valid files at
  the cost of fuzzing and forging; Scapy chose the opposite. An analyzer, IDS or format
  converter needs the malformed message; a consumer does not. The audit form: establish
  which the code is before judging its representation choices, and report a mismatch
  between purpose and representation as the finding.
- **The test for a good extension point is whether an implementation that does not know an
  element can find its end.** TLV passes and DVI fails, and the failure is total rather
  than gradual — no partial parsing, no forward compatibility, and every new optional
  element is a differential between an old and a new implementation. Where the length of
  an element is recoverable only from a registry the recognizer must hold complete, the
  recognizer's accepted language is its version of that registry.
- **Non-linear parsing is the property that makes locality checks unnatural.** Levillain's
  version of the point is an independent tool-builder's confirmation, arrived at from the
  cost of implementing it rather than from an attack: once the parse offset is computed
  from the data, "licit location" stops being a property the description can express, and
  PE and JFIF are named as formats where that happens.
- **Declarative descriptions cost throughput and save code, in bounded amounts.** The
  three tables give real, if small, numbers to put beside a recommendation to adopt a
  generated parser: 4x to 11x less code, and a throughput cost that was a 2.7x loss in one
  case and a win in the other two.
- **A back-reference by offset forces the parser to carry a context, and the serializer to
  carry its mirror image.** DNS compression is the example; anything with back-references,
  dictionaries or string tables has the same requirement, and the two contexts are two
  places that can disagree.

## Specific

- Everything about PTypes, camlp4, the `enum`/`struct`/`union`/`asn1_struct` keywords and
  the grammar in Appendix A is Parsifal's own and transfers no further than "a DDL exists
  for this".
- The performance numbers are for these six programs on these inputs. They are not a
  benchmark of OCaml, of declarative parsing, or of Parsifal against anything else.
- The claim that a garbage collector makes buffer overflows impossible is about
  OCaml-the-runtime, and the paper's own footnote limits it to arbitrary execution.
- The PNG walkthrough's specifics — chunk layout, the `iCCP` 80-character name bound, the
  `IHDR` field list — are PNG.
- The related-work judgements on Scapy, binpac and Parsec are 2014 assessments of those
  tools' state and of what ANSSI needed; none is a general claim about parser combinators
  or about Python.

## Audit actions

- For every type produced by a parser, list its fields and ask which are derived from
  others — a length, a count, a size, a checksum, a CRC, an offset, a total, or a copy of
  a field held elsewhere. Each one is a place where a value can be constructed
  inconsistent with itself, and every consumer then either re-checks it or trusts it. The
  recommendation is to drop derived fields from the type and recompute them at
  serialization.
- Ask what the code is for before judging whether it should preserve invalid values. If it
  analyzes, forwards or converts, a typed representation of "invalid" or "unparsed" is
  correct and the finding is its absence; if it consumes, the finding is its presence.
- For each extension point or unknown-element policy, check that the element's extent can
  be determined without consulting a type registry. Where the length lives in the registry
  rather than in the element, report that the format admits no partial parsing and that
  every future extension is a differential with existing implementations.
- Find every place the parse offset is set from data rather than advanced by consumption —
  a seek, an index into a buffer, a `container` at a computed position — and check that a
  licit-location test exists for it. `trust-chains.md` has the treatment; PE and JFIF are
  formats where Levillain found this specifically hard.
- Where a format has back-references by offset, find the parse-side context and the
  dump-side context and check that they agree on the base offset and on what is entered
  into them. DNS name compression is the case to reason from.
- When recommending a generated or declarative parser, state the measured costs rather
  than asserting parity: cite a case where the declarative version was 2.7 times slower on
  63,000 inputs, and one where it was five times faster than an independent hand-written
  implementation in the same language.

## Rules

- **Rule 2**, mainly. Removing derived fields from the type is the recognizer boundary
  expressed as a type rather than as a convention, and the parse-time CRC check is the
  accept-or-reject decision completing before any value exists. The DVI anti-pattern is a
  Rule 2 obstruction at the format level: a recognizer that cannot skip an unknown element
  cannot complete recognition of a document containing one.
- **Rule 1** for the format lessons. TLV is named good because it is weak and partial
  parsing is possible; non-linear parsing and opcode-dependent lengths are named bad
  because they demand more of the recognizer. The `length_constrained_container` and the
  DNS parse context are the two places where the description language must reach above
  context-free, and the paper makes that visible by making it explicit syntax.
- **Rule 3** only indirectly: the "limited, laxist or fragile" characterization of
  existing TLS stacks is a differential observation made in passing, and the DVI
  extensibility point is a differential between versions.

## Limits

- Not a security evaluation. The paper reports no fuzzing of Parsifal-generated parsers,
  no vulnerability found with them, no formal property, and no comparison of accepted
  languages against a specification. "Robustness" throughout means "did not crash on the
  Observatory data", not a verified or measured property.
- The numbers are six programs on three tasks. Two of the three comparisons are the same
  author writing the same functionality twice, which controls for skill and biases toward
  the later implementation; the third compares different authors and is the only one where
  Parsifal did not win on time. The author states both caveats himself.
- Parsifal had been used only for analysis and for standalone sanitizing tools at the time
  of writing; Section 7 lists using it "in more real-world contexts", such as inside IDS
  software, as future work. Nothing here supports a claim about its behaviour as a
  production parser in a consuming application.
- The format lessons in Section 5 are experience, not measurement. "There exists such
  thing as a good or a bad format" is asserted from having implemented them, with PNG, PE,
  JFIF and DVI as the evidence. No population, no frequency, no base rate.
- The PE and JFIF observation is about the difficulty of *describing* those formats in a
  declarative tool. It is consistent with the corpus's account of indexed formats but does
  not itself demonstrate an attack.
- The tool is 2014-era and built on camlp4. Do not represent the implementation as current
  without checking; the transferable material is the design lessons, not the tool.

## Existing coverage

- `parser-combinators.md` has the data-definition-language treatment at lines 161–200,
  naming Parsley, DaeDaLus, Nail, PADS, DFDL and Kaitai; Parsifal appears nowhere in the
  tree. That file's "Honest costs" section already tells the auditor to state the cost of
  recommending a combinator or generated parser and gives nom's benchmark against
  hand-written C; the Parsifal tables are a second, independent, and less flattering
  measurement that belongs beside it.
- `parser-combinators.md` lines 249–259 already cover the Rusticata pattern of preserving
  an invalid value in a typed way so validity is a separate question. Parsifal's
  `UnparsedChunkContent` is the unknown-element variant of the same move, and Parsifal's
  explicit refusal of the fuzzing use case supplies the calibration that the choice
  depends on what the code is for — which `SKILL.md`'s "Scope the audit" already asks in
  the validator-versus-parser paragraph but does not connect to representation.
- `shotgun-parsers.md` refactoring recipe 2 ("Make the contract a type, unconstructible
  except by the recognizer") is the general form; nothing in the tree says the type should
  exclude derived fields, which is the one concrete refinement this paper adds.
- `trust-chains.md` opens on formats that tell the parser where to look and lists ELF,
  Mach-O, TIFF/EXIF IFD chains, ISOBMFF and others; PE and JFIF are not in the list, and
  Levillain's reason for naming them — you cannot express "licit location" — restates that
  file's thesis from the implementer's side.
- `format-design.md` lines 39–56 already give the extension-point test, including "Does
  skipping it require knowing where it ends, and does that come from a field elsewhere in
  the message?". DVI is a worse case than that question anticipates — the extent comes
  from a table, not a field — and is a citable named instance of the criterion failing
  completely.
- `context-sensitivity.md` line 122 mentions DNS only for BIND 8.2's NXT overflow; name
  compression and its parse context are not covered there or in `differentials.md`.
- `grammar-classification.md` lines 157–158 recommend Kaitai Struct and a real ASN.1
  compiler; Parsifal's ASN.1 DER support and its DER-only scope are consistent with
  `asn1-format.md` line 33 and add nothing to it.
