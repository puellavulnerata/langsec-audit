# wallach-parsers-2025

## What it is

Daniel Wallach (DARPA I2O), *Parsers: The Fractal Attack Surface*, keynote at LangSec /
IEEE SPW, 15 May 2025. A program manager's survey deck, distribution A. Three movements:
an introduction to what a parser is, from four angles (security, formal-language,
serialization, functional-programming); a retrospective on the SafeDocs program and its
outputs; and a short report on two in-flight efforts, V-SPELLS parser extraction and an
LLM-assisted bug hunt against the Open5GS 5G core. It is a tour of work published
elsewhere, not new research, and most of what it covers the corpus already has from the
primary sources. Two things in it are not in the corpus: the Open5GS bug distribution with
its two root causes, and a handful of SafeDocs impact and DaeDaLus performance figures.

## Claims and figures

- **Open5GS zero-days**, from an unnamed collaboration using an LLM to lift a
  specification from schemas, header files and parser code and a fuzzer to strip
  hallucinations out of the lift: 42 bugs across four protocols, 41 confirmed — NGAP 3
  found / 2 confirmed, S1AP 2/2, PFCP 21/21, GTP-v2 16/16.
- **Two root causes, cleanly separated.** The 37 PFCP and GTP-v2 bugs cause stack or heap
  overflow, integer overflow or assertion failure, and the stated root cause is uniform:
  parsing a sub-field, the program "misses the length check of the sub field and directly
  call memcpy". The 5 NGAP and S1AP bugs trigger assertions and crash the server, and
  their stated root cause is "the incorrect order of packet received" — a session-language
  failure, reported as a distinct class from the message-level ones.
- **5G core complexity, measured.** TCP has 8 message types sharing one header; the 5G
  core has close to 300. NGAP alone has 120 message types averaging 20 variants each, so
  roughly 2,400 message variants. Per-protocol table: NGAP 469 RFC pages, 153 parsing
  source files, 2,135 schema files, 120 message types; S1AP 379 / 153 / 1,336 / 98; PFCP
  389 RFC pages, 43 parsing source files, 7,184 field-definition lines, 25 message types;
  GTP-v2 414 / 32 / 4,509 / 31. The deck names two structural features as the reason:
  heavy use of unordered sets of TLV elements, and heavy use of `CHOICE` (called out as
  the ASN.1 analogue of a C union).
- **SafeDocs impact.** The PDF ISO standard is 984 pages; SafeDocs found 100-plus
  ambiguities in ISO 32000-2 and submitted fixes, and over 600 issues in state-of-the-art
  PDF software. The ambiguities are grouped into three named classes with the attack each
  enables: "Frankenstein" objects admitting ambiguous interpretation (information hiding);
  excessive object indirection and dictionary-structure ambiguity such as indirect keys
  (parser exploitation, detection evasion); and ambiguities in permitted object nesting,
  e.g. streams inside arrays (parser exploitation).
- **Arlington PDF model**, as the deck states it: 515 TSV files, one PDF object per file,
  12 columns, over 3,500 rows, over 1,700 assertions using 39 unique predicates, validated
  against a vendor's proprietary model and over 10^6 files of extant data. Explicitly
  designed for no-code access — eBay's TSV utilities and ordinary Linux CLI — with Python,
  C++ and Java consumption as a secondary path.
- **DaeDaLus**, as the deck states it: about 14K lines of practical formats defined (PDF,
  IccMAX, NITF, DDS, MAVLink); generates C++ and Haskell with an ownership-based memory
  manager; the latest PDF and NITF parsers "tested on billions of documents / 10^3 of CPU
  hours with 0 errors found"; sometimes 3–5x faster than other parser generators;
  externally red-teamed PDF parser; Language Server Protocol support. Named features:
  higher-order parsers, data-dependent binds, and first-class input streams that can be
  bound and parsed more than once. Talos synthesizes valid inputs from the same DaeDaLus
  rules, so "you get a fuzzer for free".
- **IccMAX in DaeDaLus.** ICC colour profiles are ISO 20677:2019. A 2020 flaw in Android's
  ICC profile handling disabled phones when a triggering image was set as the wallpaper;
  SafeDocs explicated the root cause. Working with the PDF Association, the format was
  defined in 537 lines of DaeDaLus; the hard part was that the format is specified using
  complex stream arithmetic, which DaeDaLus expresses in about 10 lines.
- **parseLab** (Lockheed Martin ATL): from a protocol specification file giving message
  fields, data types and constraints, plus a parser-toolkit generator module, it generates
  a syntactic parser (Hammer is the supported back end), generates both valid and invalid
  binary packet data for specification-guided fuzzing, and generates unit tests. The
  transition work extends it to hardening legacy sensors speaking X11 by generating
  parsers from Google Protocol Buffers `.proto` specifications, and to "validating the
  serialized data to include constraints without deserializing the data first."
- **PolyTracker** is described as instrumenting a C/C++ parser to output a map from each
  input byte to the parser functions that touched it. **PolyFile** does deep byte-level
  inspection for polyglot and "schizophrenic" files, built on TrID and Kaitai Struct
  definitions.
- **V-SPELLS phase 3** is trying to help a developer extract a parser from an existing
  program even when the parsing logic is spread across many locations, and the BAE/Purdue
  team asked whether the same machinery finds parser bugs.
- **Teaching observations** from a Rice sophomore course where students wrote a JSON
  parser in two weeks: Java's regular-expression engine ran out of memory matching
  individual strings larger than 10KB where Flex worked; the Apache Commons string
  library's escaping failed a simple fuzz test; students who looked ahead more than one
  token were slow and incorrect; JSON cannot represent NaN or ±Infinity, JSON can express
  integers larger than the host's int, and duplicate keys are undefined.
- **The 80% figure is hedged in the deck itself**: hand-written parsers in C or C++ are
  "(allegedly)" the source of 80% of CVEs, with no citation.

## Generalizes

**Message-type count and variant count are a first-pass complexity measurement for any
protocol, and the TCP comparison is the way to make it land.** 8 message types on one
header versus roughly 2,400 variants is the argument for why a 5G core needs a generated
recognizer and a TCP stack does not. Where a protocol's message inventory is large,
counting it is cheap and it is the number that justifies everything else in the report.

**Unordered TLV sets plus `CHOICE` is the shape that defeats element-local validation.**
Both features move the meaning of an element outside the element: order carries no
information so nothing constrains what may follow, and a union means the element's type is
decided elsewhere. Either one alone makes "each element is checked where it is read"
incomplete by construction.

**The two root causes are the two rules, and they should be reported separately.** A
missing length check before a `memcpy` on a sub-field is processing before recognition
completes at the message level. An assertion reachable by receiving packets in the wrong
order is the session language, and it produces a crash in code with no memory-safety
defect at all. A report that files both as "input validation bugs" loses the fact that
they have different fixes.

**An assertion in a protocol handler is a denial of service with a session-language
cause.** Five of the 42 bugs are exactly this. Asserts are usually read as developer
hygiene rather than attack surface; reachable-by-ordering makes them a finding.

**A specification that generates its own test inputs costs nothing extra.** Talos from
DaeDaLus rules and parseLab's valid/invalid packet generation are the same idea: once the
grammar exists as an artifact, the generator for conforming and non-conforming input is a
second consumer of it. Where a project has a machine-readable format description and hand-
written test vectors, ask why.

**Validating serialized data against constraints without deserializing it first** is a
recommendation shape worth having a name for: it keeps the recognition decision ahead of
any object construction, rather than building objects and then checking them.

**Combinators do not carry static semantics.** The deck's stated reason for SafeDocs
preferring DDLs over bare parser combinators is that combinators are powerful but "don't
shield a (possibly non-programmer) format expert from creating unsafe semantic actions
(which are needed to validate formats!)". The syntax is expressed declaratively and the
semantic checks are arbitrary host code sitting inside it.

## Specific

The Open5GS per-protocol file and line counts. The 5G protocol stack's particular layering
(NR/RRC in the RAN; NGAP, SCTP, PFCP, GTP in the core; 5G-AKA and IPsec for security). The
ICC tag table and its stream arithmetic. The Arlington model's column layout and predicate
count. DaeDaLus's specific feature list and performance claims. parseLab's Cameo/MBSE
integration and its X11 transition target. The Rice course anecdotes, which are
observations from one instructor over five years with no measurement attached.

## Audit actions

- On any telecom or ICS core: count message types and, where a message type has variants,
  count variants, before reading code. Then say which of the resulting cells the
  specification covers. - Where a format uses unordered TLV sets or a `CHOICE`/union
  discriminator, state that element-local validation is incomplete by construction and go
  looking for where the cross-element check lives. - Grep for `memcpy`, `memmove` and
  their equivalents taking a length read out of a sub-field, and check the length against
  the bytes remaining in the enclosing element, not against the buffer. This was the
  single stated root cause of 37 of 42 bugs in a real 4G/5G core. - Grep for `assert`,
  `ogs_assert` and equivalents in protocol message handlers and ask, for each, whether it
  is reachable by message ordering. If it is, it is a session-language finding and a
  remote crash, not a debugging aid. - Where a DDL or machine-readable format description
  exists, ask whether the toolchain can emit test inputs from it, and whether anyone is
  using that rather than hand-written vectors. - Where an image, document or printing
  pipeline handles embedded ICC profiles, treat the profile as its own format with its own
  tag table of offsets and lengths. Android was bricked by one in 2020. - Do not cite the
  "80% of CVEs" figure. The deck hedges it and gives no source.

## Rules

Rule 2 chiefly, and in both of its scopes: the PFCP/GTP-v2 bugs are message-level
recognition that never completed, and the NGAP/S1AP bugs are session-level. Rule 1 in the
5G complexity argument and in the SafeDocs "prose → structured data" framing — the
recommendation is to weaken and mechanize the format, not to harden the reader. Rule 3 in
the Arlington model's validation against a vendor's proprietary model, and in PolyFile's
polyglot detection.

## Limits

- This is a program-manager survey deck. It reports other people's results without
  methodology, and the 5G work is entirely unattributed — no authors, no venue, no paper.
  Every figure in the 5G section is citable only to the keynote. - 3 + 2 + 21 + 16 = 42
  bugs found, but the text says "5 functional bugs are in NGAP (3) and S1AP (2)" while the
  table confirms only 2 of the 3 NGAP bugs. Cite found-versus- confirmed as separate
  numbers or neither. - The Arlington figures here disagree with the primary source
  already in the corpus: 515 TSV files against roughly 514 objects, over 3,500 rows
  against 3,551 keys, 39 predicates against about 40, and over 10^6 files of extant data
  against a 200,000-plus file corpus. `pdf-format.md` already carries Wyatt's numbers;
  prefer those. - "Billions of documents / 10^3 of CPU hours with 0 errors found" is a
  testing claim, not a verification claim, and the deck does not say what counted as an
  error, what the corpus was, or what the oracle was. The red-teaming is likewise asserted
  without scope. - "3–5x faster than other parser generators" is unqualified: no baseline
  named, no format, no measurement conditions, "sometimes". - The teaching observations
  are anecdotes about specific library versions in an unstated year. The Java regex memory
  failure at 10KB and the Apache Commons fuzz failure are not claims about current
  versions of either. - The Open5GS pipeline used an LLM to lift the specification and a
  fuzzer to remove hallucinations. Nothing here says how much of the bug yield came from
  the lift versus from ordinary fuzzing, so it is not evidence about LLM lifting. -
  Nothing in the deck is a base rate. There is no denominator for the SafeDocs "over 600
  issues in SoTA PDF software", no count of tools examined, and no severity distribution.

## Existing coverage

- `pdf-format.md` has the Arlington model with Wyatt's own figures, the "generate the
  object-level checks from it" recommendation, embedded ICC profiles as a trust chain
  inside the trust chain, and the SafeDocs error ontology. Everything the deck says about
  Arlington and PDF is there in better-sourced form; the ambiguity taxonomy (Frankenstein
  objects, indirect keys, streams in arrays) and the "over 600 issues in software" figure
  are not. - `grammar-inference.md` has transcription of a specification as the one
  inference method producing the specification's language, worked through on Arlington,
  including the deliberate choice of TSV over a purpose-built DSL for exactly the no-code
  reason this deck gives. - `trust-chains.md` already prescribes the byte-coverage
  measurement — covered fraction, cavity count, largest cavity — that PolyTracker
  implements, without naming the tool. PolyFile appears nowhere in the tree. -
  `parser-combinators.md` names DaeDaLus as a DDL alongside Parsley, Nail, PADS, DFDL and
  Kaitai, has "'Verified' is a scoped claim; find the scope", and covers the generated-
  parser recommendation and its honest costs. It has no performance numbers and does not
  mention Talos or any DDL-driven input generator. parseLab appears nowhere in the tree. -
  `shotgun-parsers.md` is where V-SPELLS' extraction problem lives; the tree does not name
  V-SPELLS. - `session-languages.md` covers the input-enabled state matrix that the
  NGAP/S1AP ordering bugs are instances of, though nothing there frames a reachable
  assertion as the finding. - `asn1-format.md` covers `SET OF` ordering and open types as
  declared context-sensitivity, but does not name `CHOICE`. `context-sensitivity.md`'s
  informal test — whether an element can be validated on its own — is the general form of
  the unordered-TLV point. - `json-format.md` already has NaN/Infinity and duplicate keys;
  `c-idioms.md` has the `memcpy` grep but no worked
  length-check-against-the-enclosing-element rule. Nothing in the tree names 5G, NGAP,
  PFCP, GTP or Open5GS.
