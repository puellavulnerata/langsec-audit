# bangert-nail-2014

## What it is

Bangert and Zeldovich present the initial design and a C prototype of Nail, an *interface*
generator rather than a parser generator: from one parsing-expression grammar it emits the
internal data type, the parser that produces it, and the generator that turns it back into
bytes. The diagnosis is that state-of-the-art parser generators leave three jobs to the
programmer, and each is a place where bugs enter. Semantic actions, which translate the
parse tree into the application's data structure, are hand-written input-handling code and
fail the way input-handling code fails. Structure gets described three times — once as the
grammar, once as the data structure, once as the actions translating between them — so any
two can drift apart. And binary formats carry offset, length and checksum fields that the
grammar languages cannot express, so the programmer writes control code that repositions
the parser's input stream, gets the offset arithmetic wrong, and cannot reuse any of it
when producing output. Nail's three answers: remove semantic actions entirely and derive
the data model from the grammar; invert the grammar to obtain an output generator; and
make length and offset fields first-class "dependent fields" computed by the framework and
hidden from the application. Evaluated on grammars for UTF-16 and a subset of DNS, a toy
DNS server, and a `host(1)` clone.

## Claims and figures

- Motivation (§1): libpng had 24 remotely exploitable vulnerabilities between 2007 and
  2013; even zlib has had input-processing vulnerabilities.
- Two classes of input-processing bug (§2): memory-safety bugs, which mitigations address
  partially; and logic errors, "where application code misinterprets input data," which
  "can occur even in high-level languages that guarantee memory safety" and "are difficult
  to mitigate using existing techniques." Named instances, in footnotes 3 and 4: iOS code
  signing, where the XNU kernel and the user-space code-signing verifier interpret
  executable metadata differently, "so the code signature sees different bytes at a
  virtual address than the executable that runs"; and the Android master key bug, where
  signatures are verified by a Java program that reads the archive's fields as signed
  while extraction is performed by a C program that reads them as unsigned, "allowing one
  to replace files in a signed archive." X.509 is cited via PKI Layer Cake.
- Weird machines as a subclass of logic errors (§2): "implementation side effects or
  underspecified parser behavior leads to a protocol or data format inadvertently becoming
  a Turing-complete execution environment, even though the original grammar did not
  require it," with x86 page tables and ELF symbols and relocations as examples. Nail's
  claim is narrow and worth quoting exactly: it "avoids these problems by having the
  parser precisely match the specified grammar, eliminating under-specified behavior."
- Quoted result (§2), not measured here: "a PDF parser implemented in Coq could eliminate
  over 95% of known malicious PDFs," attributed to Bogk.
- Where parser frameworks actually get used (§2): "the security-critical and
  well-engineered MIT Kerberos distribution uses parser generators, but only for handling
  configuration files." The named exception is Mongrel, whose HTTP grammar was written in
  Ragel and "re-used across all iterations" of several from-scratch rewrites.
- Prior art limits (§2): PacketTypes parses but does not generate output. Hammer "has
  extremely limited support for length fields: it can parse arrays immediately preceded by
  their length."
- **The semantic bijection (§3.1).** "The parser is the generator's inverse, so parsing
  the generator's output will yield the generator's input, but generating the parser's
  output does not necessarily yield the parser's input." The asymmetry is deliberate:
  fields whose syntactic form carries no meaning — whitespace between tokens, arbitrarily
  long padding — are *constants*, are not exposed to the application, and the generator
  picks a default spelling. Nail also "does not preserve the layout of objects referred to
  by their offsets." Only "if the grammar contains no constants and offset fields" is
  there "a proper isomorphism between model and protocol."
- Ordered choice and its generator-side consequence (§3.1): choices are tagged and stored
  in a tagged union, tried in order, first success wins, with backtracking to the start of
  the choice. "Care must be taken that the choices do not overlap, because Nail always
  picks the first successfully parsed choice. If two options overlap, generated output for
  the latter option is not necessarily understood identically by the parser. However,
  actual data formats are usually not ambiguous in this sense."
- Constant combinators (§3.2): choice and repetition may be applied to constants, so that
  a grammar can accept any number of spaces, or either encoding of an x86 NOP. Nail names
  the consequence: "constant combinators are the generator dual of ambiguous choice
  combinators in the parser, because they lead to ambiguities in the generator."
- Dependent fields (§3.3): length and offset fields are written with a leading `@`, must
  appear before their use, and "are not exposed in the data model, but instead are
  transparently computed. This frees the developer from checking that these fields are
  correct (for input) or having to keep their values in sync with the rest of the data
  structure (for output)." `n_of` evaluates a parser exactly n times. The offset
  combinator moves the parse position, invokes the inner parser and restores the position;
  the generator emits offset-referenced structures after the main structure and patches
  the offsets. During generation the dependency field is filled with a placeholder,
  overwritten when the first combinator that determines it runs, and validated by any
  later combinator that uses it.
- Why offsets are hard for conventional tools (§3.3): in principle "a finite automaton can
  count a bounded integer, and we can feed the (finite) input multiple times to the finite
  automaton," but that is time-inefficient and cumbersome, so "the only currently
  practical way is to add ad-hoc hacks such as changing the input pointer of the generated
  parser on the fly, as part of the code in the semantic action for the offset field."
- **The checksum escape hatch (§3.3).** Checksums and cryptographic signatures depend on
  the external representation. "While it would be possible to extend our constraint
  language to be powerful enough to support such constructs, we would essentially be
  building a separate, Turing-complete language that has all the same pitfalls existing
  programs have." So Nail instead offers `raw_depend`, which calls an application-supplied
  function over a raw byte range — and says plainly: "Because this feature compromises
  Nail's security guarantees, it should only be used in limited circumstances and with
  carefully prepared checksum functions."
- **Two-pass parsing (§4).** "A generated Nail parser makes two passes through the input:
  the first to validate and recognize the input, and the second to bind this data to the
  internal model," because "our goal is to perform as little computation as possible
  before the input has been validated." The first pass writes an append-only trace of
  integers holding only the branch information: at each choice, which alternative
  succeeded and the trace length when it began; at each repetition, how many times the
  inner parser succeeded; at each variable-size constant parser, how much input it
  consumed. Backtracking in the input does not backtrack the trace, so trace offsets can
  key a packrat memo table.
- Allocation discipline (§4): two arenas per parsed input. One holds intermediate results
  and is released and zeroed when parsing completes; the other holds the result and is
  freed by the programmer. Only fixed-size blocks come from `malloc`.
- Cost of the alternative (§4): "Hammer solves this problem by storing a full abstract
  syntax tree. However, this abstract syntax tree is at least an order of magnitude larger
  than the input, because it stores a large tree node structure for each input byte and
  for each rule reduced."
- Bootstrapping (§4): a superset of the grammar language is implemented in 100 lines of
  Nail, feeding about 1,000 lines of C++.
- Programmer effort (§5): Hammer ships a toy DNS server of 683 lines excluding the
  framework, of which 52 lines are grammar; "most of this code is taken up with custom
  validators, semantic actions, and data structure definitions." Nail's equivalent is 148
  lines of C and 48 lines of grammar, supporting a zone file format with A, NS, MX and
  CNAME records; the same grammar plus 98 lines of C gives a `host(1)` clone. djbdns, the
  closest comparison in intent, is about 10,000 lines of C by sloccount.
- What the grammar left out (§5): the DNS grammar does not support label compression, so
  the `host` clone "will occasionally reject valid real-world DNS responses." The
  prototype grammar also omits the authority and additional sections.
- Stated adoption cost (§6): "the design of the grammar dictates the internal structure of
  the software. This makes changing grammars or adding Nail to existing software awkward."
  Relational lenses are proposed as a future remedy.

## Generalizes

- **Describing the structure three times is a differential generator inside one program.**
  `differentials.md` counts parsers across a tree; this counts *models* within one
  component — the grammar, the struct or class definition, the hand-written encode path,
  the hand-written decode path. Any two can drift, and nothing detects it.
- **Deriving the emitter from the same description as the recognizer is the structural
  fix** for the parser-and-its-serializer differential, and it is the mechanism behind the
  strongest recommendation in `filters-and-detectors.md`: parse, validate, regenerate,
  forward only bytes the filter produced.
- **The direction of the round-trip guarantee is the part to state precisely.**
  parse(generate(model)) = model holds; generate(parse(bytes)) = bytes does not.
  Everything the grammar treats as a constant — whitespace, padding, choice among
  equivalent encodings — and everything located by an offset is normalized away by the
  round trip. That is exactly why regeneration works as a defence and exactly what makes
  it lossy, and it is the honest form of the round-trip idempotence test.
- **Ambiguity has a generator side.** `format-design.md` says ambiguity is a
  whole-protocol property. Nail supplies the mechanical consequence for any component that
  both reads and writes a format: if two alternatives overlap, output produced for the
  later one is read back as the earlier one, by the same program.
- **Length and offset fields should be computed, never assignable.** The general question
  is whether the code that builds a message can set a length or offset field independently
  of the data it describes. If it can, the two can desynchronize, and the audit should
  find the assignment rather than wait for the mismatch.
- **A declarative grammar cannot express a checksum without becoming Turing-complete**, so
  every such framework has an escape hatch into host-language code, and the guarantee
  stops at the hatch. This is the general reason "generated from a grammar" is a scoped
  claim: the scope ends where the grammar hands control back.
- **Recognition strictly before construction, implemented in the allocator.** Two passes
  over a validation trace, with the intermediate arena released and zeroed before the
  result is built, is Rule 2 realized as memory layout rather than as author discipline.
  It is a concrete answer to "where is the recognizer boundary" for anyone building one.
- **Parser frameworks tend to get pointed at the wrong input.** The Kerberos observation
  generalizes to a grep: find the project's grammar files and generated parsers, then
  check whether they sit on the attacker-controlled path or only on configuration and
  command-line input.
- **A grammar that omits a construct rejects real traffic.** Nail's DNS grammar has no
  label compression and therefore rejects valid responses. A generated recognizer
  recognizes a defined subset, the subset is a deliverable, and this is the
  interoperability half of `reporting.md`'s "accepting less than the spec" finding.

## Specific

- Nail's surface syntax: `@`-prefixed dependency fields, `n_of`, `many`, `sepBy`,
  `choose`, `wrap`, `raw_depend`, and the integer constraint forms (`uint8 | 1..3`, `int32
  | [1,255,512]`).
- The trace encoding and the two-arena scheme are implementation choices of this
  prototype, not properties of grammar-driven parsing in general.
- The DNS and UTF-16 grammars and every line-count comparison, including the
  Hammer-versus- Nail toy-server figures and the claim about Hammer AST size.
- The bootstrapping arrangement (Nail's grammar parsed by Nail, with a Lemon fallback).

## Audit actions

- Where a component both reads and writes a format, ask whether the writer derives from
  the same description as the reader. If it does not, treat it as a second parser, name it
  in the differential inventory, and differential-test the pair.
- Test the round trip in the direction that is supposed to hold: parse(generate(model)) ==
  model over generated models. Do not assume generate(parse(bytes)) == bytes, and if
  anything in the system depends on that — re-signing after a parse, forwarding a
  "normalized" copy, comparing a hash before and after — that dependence is the finding.
- Count how many times the format's structure is described in the tree: grammar or schema
  file, struct or class definition, encoder, decoder, validation table, test fixtures.
  Report the count; each pair beyond the first can drift.
- For every length and offset field, ask whether application code can assign it. Grep for
  writes to length and offset members outside the serializer, and for any API that lets a
  caller pass a length alongside the buffer it describes.
- In any grammar-driven or schema-driven parser, enumerate the escape hatches into host
  code — checksum callbacks, custom predicates, foreign actions, `raw_depend`-style hooks
  — and for each, record what bytes it reads and whether it runs before or after
  validation completes. The framework's guarantees do not cover them.
- Ask what the parser allocates and when. Anything allocated from an input-derived size
  before recognition completes is both a Rule 2 violation and a resource-exhaustion path;
  the Nail shape — a scratch arena released before the result is built — is the version to
  recommend.
- Check whether the project's parser generator sits on the untrusted path. A grammar file
  used only for the config parser while the network path is hand-written is a finding
  about where the effort went.
- For a generated parser, ask what the grammar left out, and name the omitted constructs
  in the report as the boundary of the accepted subset.
- Where a format's alternatives are tried in order, check that no two overlap. Overlapping
  alternatives make the accepted language depend on source order and, in anything that
  also emits, make the program unable to read back its own output.

## Rules

Rule 2 is the spine: two-pass recognition with nothing but branch bookkeeping recorded
before validation completes, an intermediate arena zeroed and released before the result
is constructed, and the removal of semantic actions so that no application code can run
mid- parse. Rule 3 next, and in an unusual place — the two parties that must agree are the
parser and the generator *inside one program*, plus the several hand-written descriptions
of the same structure that Nail collapses into one. Rule 1 appears as the design method
rather than as an audit target: Nail "reduces the expressiveness of its grammar language
by removing semantic actions," and refuses to make its constraint language strong enough
to express checksums precisely because that would make it Turing-complete. Both are the
weaken-the-tool move applied to the specification language itself.

## Limits

- Initial design and prototype. Offsets are designed but "the current prototype only
  implements lengths"; `raw_depend` "is not implemented in the current prototype."
- No security or performance evidence at all: "we do not yet have meaningful performance
  or security metrics." Every security claim in the paper is an argument from
  construction.
- The evaluation is two grammars — UTF-16, and a DNS subset without label compression,
  authority or additional sections — plus a toy DNS server and a `host` clone. The djbdns
  comparison is an intention, not a measurement: "we expect that it is possible to build a
  feature-par version with Nail that is an order of magnitude smaller and intend to do
  so."
- The weird-machine claim covers only under-specified parser behaviour. It says nothing
  about weird machines in application code operating on the model, nothing about a grammar
  that is itself over-powerful, and nothing about the generator side.
- C only; C++ data models and a packrat backend are "under development." The current
  parser is straightforwardly top-down, so nothing here supports a linear-time claim.
- Ordered choice means the accepted language depends on the order of alternatives, and
  Nail does not check for overlap. Its defence is the empirical remark that "actual data
  formats are usually not ambiguous in this sense."
- The 95%-of-malicious-PDFs figure is quoted from a talk, not reproduced.
- Retrofitting is acknowledged as awkward, because the grammar dictates the application's
  internal data structures. A recommendation to adopt this shape should carry that cost.

## Existing coverage

- `parser-combinators.md` is the closest file and already covers Hammer, nom and Parsec,
  the data-definition-language family (Nail appears there only as a name in a list), Bogk
  and Schöpl's Coq termination work, Parsley's `scan` primitive and its compiler flagging
  polyglot potential, "verified is a scoped claim; find the scope," and the recommend-a-
  rewrite argument. It does not cover the three-descriptions redundancy, the generator
  side of ambiguity, the direction of the round-trip guarantee, or dependent fields hidden
  from application code.
- `peg-packrat.md` covers ordered choice, shadowed alternatives, semantic actions running
  on abandoned paths, and memoization — the parser half of Nail's choice discussion, but
  not the generator half.
- `differentials.md` names "a parser and its serializer, which encodes an implicit second
  model of the format," the round-trip idempotence test, the Android master key bugs, and
  signature-coverage mismatch. Nail supplies the fix for the first and the exact statement
  of what the second can and cannot show.
- `filters-and-detectors.md` recommends "parse the artifact, validate it, and *regenerate*
  it from the validated parse" as its strongest and most expensive recommendation. Nail is
  the mechanism, and its constants-and-offsets caveat is the missing precision.
- `shotgun-parsers.md` refactoring recipe 5 recommends generating the recognizer from a
  grammar and already notes that semantic actions run after a successful parse.
- `context-sensitivity.md` covers length fields as the source of context-sensitivity;
  `format-design.md` covers ambiguity as a protocol property and "Ignorable space is
  carrying capacity," which is the security reading of Nail's constants.
