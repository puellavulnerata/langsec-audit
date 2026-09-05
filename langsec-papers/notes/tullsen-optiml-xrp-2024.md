# tullsen-optiml-xrp-2024

## What it is

Mark Tullsen, Sam Cowger and Mike Dodds of Galois, with Peter Wyatt of the PDF
Association, report a language design from the DARPA SafeDocs work. Their starting
observation is that SafeDocs asked "what parsing technology writes a secure PDF parser?"
and that this is the wrong question, because real PDF tools are not shaped like a parser.
Borrowing Harel and Pnueli's terms, a conventional parser is a *transformational* system —
bytes in, one monolithic AST out, application code downstream (Fig. 1) — while every
shipping PDF tool is a *reactive* system: a multi-entry-point module the application
queries on demand, reading and parsing the file incrementally as answers are needed (Fig.
2). Their claim is that the shotgun parsers found in these tools are less a failure of
discipline than "a reflection of an unsolved software engineering problem" (§I-A), because
nobody has a principled way to build a correct multi-entry-point parser. The proposal is
LoCo, a three-layer DSL: primitive parsers at the base; XRP (eXplicit Region Parser), a
combinator language in the Reader-plus-Exception monad in which every parser is applied to
an explicit, abstract region and there is deliberately **no `seek` primitive**; and
Optim(l), a language of unordered bindings forming a DAG of computations, parameterized
over any commutative monad `l`. An Optim(l) module compiles to a stateful module exporting
one caching demand function per binding. The worked example throughout is ICC (a tag table
of offsets into tag element data regions); the format the work is aimed at, PDF, is not
implemented. LoCo is at what the authors call the "concept language" stage, implemented as
Haskell quasi-quotes via Template Haskell, with formal semantics deferred to future work.

## Claims and figures

- **Reactive, not transformational** (§I-A). "Actual PDF tools are implemented primarily
  like Fig. 2 and much less like Fig. 1: where the application code reads and parses the
  file on demand and incrementally." Fig. 1 works for programming languages and most
  binary formats; PDF applications do not fit it because PDF is a random-access format
  that by design permits partial and incremental parsing.
- **Random-access format and region** (§I-B). A format whose parsing need not be
  sequential — offsets or locations the parser jumps to. A *region* is a sub-range of the
  input that can or must be parsed out of sequence; its start may be an absolute address,
  a relative address, or statically known. Examples given: ICC, ELF, ZIP, PDF. "We can
  view a sequential format as the degenerate case of a single region format."
- **Parsing projection versus demand-function** (§I-B). A parsing projection parses the
  whole input and then projects out a field. A demand-function returns the same value but
  "may be defined on more inputs than the parsing projection, as it can be non-strict on
  the input" — `getCnt` can parse the tag count while ignoring the tag element data, and
  so is robust against failures in data it did not need. Demand functions are therefore
  "both more efficient and 'more defined'."
- **The correctness criterion offered** (§I-B): "if the parsing projection returns a
  value, then the demand-function must return with the same value." Stated alongside two
  other ideals: minimal computation, and full sharing of computation among demand
  functions.
- **Partiality is wanted, with three examples** (§I-B): `pdftotext` should not fail on a
  minor error in colour metadata; page one should display despite an error in the
  independent definition of page two; metadata should be extractable from a highly
  corrupted file.
- **Cavities** (§I-B). Bytes in no possibly-parsed region: "negative space" that "should
  not be parsed". They waste space, can indicate a format error, or can indicate malicious
  behaviour — holding latent data for a PDF shadow attack, or making the document a
  polyglot member of a second, supposedly disjoint format.
- **Overlapping regions are unspecified everywhere.** "When regions partially overlap, the
  proper behavior is unclear: Are overlaps an error? If so, is a parser required to detect
  and reject them?" Footnote 2: "We are not aware of random access formats where this is
  specified." Footnote 3 gives the general remedy: "format specifications should not
  merely state what is 'in the format,' they should indicate what is required of the
  format producer and what is required of the format consumer." Where that clarity is
  missing, "we now have the possibility of 'parser differentials'."
- **The `seek`-considered-harmful argument** (§III-E). XRP was built by taking a
  State-plus-Exception combinator library and rewriting it as Reader-plus-Exception with
  the region plumbed explicitly through every parser, regions kept abstract behind a
  region algebra. Of the alternative: "an implicit location with some form of overriding
  primitive is inherently stateful and imperative. We'd consider it harmful, similar to a
  goto statement insofar as it precludes any form of local reasoning, any parser is now at
  liberty to 'go seeking' anywhere and as many times as it wants." Their summary: "the
  explicit region approach is pure functional programming, the implicit location approach
  is programming with a mutable global variable."
- **Commutativity is the key design decision** (§III-D). `l` must be a commutative monad —
  `do {a←A; b←B; C[a,b]} == do {b←B; a←A; C[a,b]}` for all contexts — and the payoff is
  that "Optim(l) becomes a deterministic language: the order of demands cannot change the
  results we get from our demand functions." Commutative: Identity (pure), Maybe
  (exceptions), Reader (read-only globals), and combinations. Not commutative: State
  (mutable globals) and IO, though a read-only subset of IO qualifies. Footnote 6: the
  restriction "is enforced by convention, our Haskell based implementation cannot enforce
  it."
- **Optim(l) is deliberately weak** (§III-B). It performs no computation of its own, has
  no control-flow operators, and has no recursion — bindings must form a DAG. The authors
  count this as an advantage: "all data dependencies are statically determinable from the
  syntax of a module definition." Demand on a binding forces every binding it references;
  there is no laziness within a binding.
- **Lazy vectors** (§II-D, §III-C, Fig. 6). Without them, `get_teds` returns the whole
  list and fails if any element fails. With element-wise dependencies between equal-length
  node vectors, `get_teds 1` demands only `teds.1` → `rsTeds.1` → `tbl.1` → `rsTbl.1` →
  `cnt` and `rRest`, so "very little of the ICC file" is traversed. Four primitives:
  `generate`, `replicate`, `map`, `index`; `index` may fail if out of bounds.
- **Region sanity as bindings in the specification** (§II-E, Fig. 7).
  `makeCanonicalRegions` over the parsed regions "ensures no region overlaps with
  another"; `hasNoCavities` applied to the complement of those regions within the file
  region ensures no undue cavities. Fig. 7 adds a `teds_safe` binding beside `teds`: same
  data, one checked and one not, with the condition under which they are equivalent —
  cavity-freedom — written into the specification rather than left as folklore.
- **Alternatives assessed** (§IV-B). The shotgun approach is defensible when the primitive
  parsers are of the `scanf` variety, or when there are few demand functions; "the biggest
  disadvantage here is that correctness is not at all clear, and the parser is not
  localized to a single place in the code where it can be checked for correctness."
  Galois' own DaeDaLus retrofits `seek` and still did not solve the problem: "we then
  realized it's still not solving the 'keep track of the dependencies and cache the
  result' problem, and to do this we were just writing everything by hand, except the
  primitive parsers themselves. Retrofitting needs more than 'seek', it needs to create a
  stateful multi-entry point module; and creating such a module requires knowing the full
  format." Kaitai Struct already generates imperative code with caching demand functions
  and supports regions and writing as well as reading; the claimed differences are real
  programming languages instead of YAML, fewer concepts, lazy vectors, and applicability
  to textual as well as binary formats.
- **Related work** (§IV-C). Zhang, Morrisett and Tan's interval parsing grammars (PLDI
  2023) are the closest formal treatment of region-based parsing; the authors note that
  data-dependent grammar frameworks such as PADS are generally not sufficient to describe
  region-based parsing, and that Kaitai, Nail, DataScript and FlexT describe it in an
  imperative, goto-like way. Nail supports parser and unparser generation but "falls into
  the add a seek primitive language design camp and Nail does not attempt to support
  partial parsing."

From the companion deck, and not in the paper:

- **The multi-entry-point parser is a server with a session language** (slide 10). The MEP
  parser is drawn as a server and the application as a client over an API — `get_toc`,
  `get_file1` for ZIP; `get_root`, `get_metaData`, `get_version`, `get_page_1` for PDF —
  and the questions asked of it are "Safe? All sequences of calls? Easy to use? Ad hoc
  design for each format? The dreaded 'shotgun parser'!"
- **Four interpretations of one Optim(l) module, observationally equivalent** (slides
  33–34): `OptimLazy` (cached, no action repeated), `OptimNoCaching` (no thunks, pure
  code), `OptimTracing` (lazy, logs all demands), `OptimProfiling` (lazy, counts all
  demands). Equivalence is "defined in terms of API calls. Not in terms of optimality,
  side-effects, or etc." The tracing and profiling interpretations are coverage and demand
  instrumentation obtained by changing an interpreter rather than the specification.
- **One source, lax parser and full validator** (slide 28, and the PDF vision on slides
  29–30). A `dom_lax` binding and a `dom_validated` binding that gates it on `isValid`, in
  the same module: "Modularity: core, minimal parser is decoupled from validation code";
  "`dom_lax` & `dom_validated` are equivalent (modulo …)"; "lazy actions essential to
  making this work." The stated goal is one codebase generating either an efficient tool
  where "only required bytes parsed, required constraints checked" or a validator where
  "all bytes parsed, all constraints checked."
- **Backup slides 41–43** restate the parser-versus-validator distinction — a validator
  produces a DOM only for valid input and must fail otherwise; a parser must efficiently
  construct the correct DOM for valid input — and add the "cloud" picture: tools differ
  because "redundancies in format allow for different choices", "tools in practice allow
  'minor' errors", and a tool "may traverse & evaluate implicit data structures
  differently"; the specification goal is to "encompass any reasonable & correct cloud".

## Generalizes

**On-demand parsing is frequently a requirement of the application, not a lapse by the
programmer.** The corpus already treats the shotgun pattern as often a response to an
unrecognizable format. Tullsen and co-authors add a second generator with the same shape:
an application that must answer many small questions about a large artifact without
reading all of it has no off-the-shelf way to do that correctly, so the parsing disperses
into the application. This changes what an auditor recommends. Telling a PDF or ZIP tool
to buffer and fully recognize first is telling it to stop being the tool it is; the
recommendation that survives is to make the demand graph explicit — one place that names
every entry point, the dependencies between them, and what each one reads.

**An implicit parse position is a mutable global, and every `seek` is a `goto`.** This is
the transferable form of the XRP design. A parser whose position can be overridden
mid-parse supports no local reasoning about which bytes any function reads, and therefore
no static answer to "what did this parse cover?" The audit question is not whether seeking
happens — in a random-access format it must — but whether the byte range each parse
operates on is a value the code passes explicitly and cannot exceed, or an ambient cursor
any callee may move. The first form makes coverage, overlap, and containment checkable;
the second makes them unanswerable, which is why `trust-chains.md`'s coverage measurement
is hard to retrofit.

**Order-independence is the property that keeps a lazy reader from being a differential
with itself.** `trust-chains.md` records the hazard — which elements get parsed at all
depends on traversal order, so two readers of the same file examine different subsets.
Tullsen names the property that removes it: the per-element computation must be
commutative, meaning read-only access to the input, failure by exception, and no mutable
shared state or IO. That is a concrete thing to check in any lazy or memoizing reader. If
resolving an object writes to an interning table, a decode cache keyed on mutable state, a
"seen" set that changes behaviour rather than merely terminating recursion, a global error
accumulator consulted later, or a shared file cursor, then the value a demand function
returns depends on what was demanded before it — and the API's callers, not the file,
decide what the document says. Caching results is not the hazard; caching plus impurity
is.

**A demand function is more defined than the whole parse, and that is a differential by
construction.** The paper is explicit that this is the desired behaviour, and for text
extraction it is. The security consequence follows directly and the paper does not draw
it: every demand function is an accepting recognizer for a *larger* language than the full
parse, so any consumer that reaches a decision through a demand function is deciding about
a document the recognizer might reject. Ask, for each entry point, whether a
security-relevant consumer uses it — a signature check, a policy filter, a content
scanner, an ingest gate — and whether that consumer is willing to accept input the full
parse would refuse. Fig. 7's `teds`/`teds_safe` pair is the pattern to recommend: two
entry points for the same data, one lax and one gated on the whole-artifact conditions,
with the equivalence condition stated.

**The offered correctness criterion is silent exactly where attackers operate.** "If the
parsing projection returns a value, the demand-function must return the same value"
constrains behaviour only on inputs the full parse accepts. On inputs where the full parse
fails — malformed, truncated, adversarial — the criterion says nothing at all, and those
are the inputs on which the demand function is used and on which its answer is the only
answer anyone gets. Any project adopting a "lazy path agrees with the strict path" test
obligation should be asked what its lazy path returns for input the strict path rejects.

**Whole-artifact conditions belong in the format description, not in an instrumentation
pass.** Non-overlap and cavity-freedom in Fig. 7 are ordinary bindings computed from the
regions the specification already names, which means the parser can report them without
being modified and the checked accessor can be derived rather than bolted on.
`trust-chains.md` asks for covered fraction, cavity count and largest cavity as measured
properties; the design point here is that where regions are explicit values, those numbers
are a function of the parse rather than an external experiment, and the tracing and
profiling interpretations from the deck get them by swapping an interpreter.

**Specifications should state producer obligations and consumer obligations separately.**
Footnote 3's point generalizes to every format review. A specification that says only what
is in the format leaves undefined what a consumer must do with overlapping regions,
cavities, or elements no index mentions — and undefined consumer behaviour is where
implementations diverge without any of them being wrong. When auditing a format the
project controls, the finding is the missing half; when auditing against someone else's
specification, the missing half predicts where the differentials are.

**Partial parsing is not cheaper than full parsing to get right.** "Creating such a module
requires knowing the full format" is the sentence to reuse against "we only parse the
parts we need, so we don't need a grammar." To know that reading field X does not require
reading region Y, you need the dependency structure of the whole format; a partial parser
built without it is guessing which dependencies it can skip.

**Restricting the computation language buys determinism and parallelism.** Giving up state
and IO inside the parsing language is a Rule 1 move made voluntarily by a tool author, and
it purchases order-independence, safe caching, and statically known non-dependencies that
permit parallel parsing. It is a usable example when arguing that a weaker recognizer
language is not merely safer but structurally more capable.

## Specific

The Haskell embedding is entirely specific: Template Haskell quasi-quotes, the `[optimal|
… |]` and `<| … |>` delimiters, XRP's `@!`, `@!-`, `@$$` and `appSRP` operators,
`pManySRPs`, `getSubRegion`, `regionIntoNRegions`, `region_width`, and the `Vec<a>`
lazy-vector type with its `generate`/`replicate`/`map`/`index` primitives. So is the ICC
running example — the four-byte tag count, the tag table of (signature, offset, size)
entries, the tag element data regions. The DAG restriction is specific to Optim(l) as it
stands and does not describe random-access formats in general: PDF's object graph is not
acyclic, and the paper does not say how a cyclic reference structure would be expressed.
The comparison points — what DaeDaLus, Kaitai Struct and Nail do and do not do — are true
of those tools at the time of writing. The name LoCo ("Location Constraints") and the
layering into three DSLs are the paper's own coinages and there is no reason to carry them
into a report; "explicit regions", "demand function", "multi-entry-point parser" and
"order-independence" say everything an audit needs.

## Audit actions

- Determine which shape the reader has before anything else: does the application call one
  parse and get one result, or does it call `get_*` entry points against a module that
  reads the file as it goes? Name the entry points. A reader of the second kind has an API
  surface that is part of the input language's attack surface.
- For each entry point, ask what it reads and what it does not. Where the answer cannot be
  given, the code cannot support any claim about what an artifact contains.
- Grep for the seek construct in whatever spelling the codebase uses — `fseek`, `lseek`,
  `Seek`, `seek(`, `.position =`, `pos =`, `setpos`, `withParseRegion`, `mmap` plus
  computed pointers — and for each hit ask whether the byte range the subsequent parse may
  touch is bounded by a value passed in or by nothing.
- Check the per-element parse for impurity: writes to shared tables, caches, counters,
  visited sets that affect results rather than only terminating, global error state, a
  shared cursor or file handle position. Any of these makes the result of a demand
  function depend on the order of demands, and the sequence of API calls then belongs in
  the audit as a session language (Step 4) rather than being assumed irrelevant.
- Test order-independence directly where the code allows it: demand the same field from a
  fresh reader in several different orders and diff. Divergence is a differential inside a
  single implementation and is far easier to argue than a cross-implementation one.
- Enumerate the consumers of each lax entry point and flag any that reaches a security
  decision — signature verification, policy allow/deny, scanning, ingest — through an
  accessor that succeeds on artifacts the full parse would reject.
- Where a lazy accessor and a checked accessor both exist, find the stated condition under
  which they agree. Where none is stated, that is the finding; recommend the Fig. 7
  pattern of a gated accessor whose gate names the whole-artifact conditions.
- Ask what the code does with overlapping regions and with bytes in no region. If the
  specification does not say, expect implementations to differ and say so; if the code has
  no answer, it has not decided, and the default answer is silently permissive.
- When a project proposes to test a lazy path against a strict path, ask what the
  obligation says about inputs the strict path rejects. Usually nothing, and that is the
  exposed set.
- Against a format the project controls, check whether the specification states producer
  obligations and consumer obligations separately, and treat the missing consumer half as
  a format-design finding.
- Refuse the argument that a partial parser needs less of the format's grammar than a full
  one. Knowing which dependencies can be skipped requires the whole dependency structure.

## Rules

**Rule 2** is the centre, and the paper argues against it for the tool case: a demand
function deliberately produces a result before, and often without, recognizing the whole
input, and the authors defend this as what users want from `pdftotext` and a page
renderer. The useful reading is not that Rule 2 is wrong but that its scope must be stated
per consumer — Fig. 7's `teds_safe` and the deck's `dom_validated` are Rule 2 restored on
the path that needs it, from the same specification that provides the lax path.

**Rule 3** twice. The lax and the full path are two recognizers over the same bytes and
the paper supplies their agreement condition only on inputs both accept; and unspecified
behaviour for overlapping regions is named in §I-B as the direct cause of parser
differentials, with the producer/consumer split in footnote 3 as the fix at the
specification level.

**Rule 1** in the commutativity restriction: making the parsing language a Reader-plus-
Exception monad rather than State-plus-IO is choosing the weakest computation language
that still does the job, and the determinism, safe caching, and parallelism that follow
are what that weakness buys.

## Limits

- LoCo is at the "concept language" stage by the authors' own description. Formal
  semantics is future work; a standalone compiler is future work; the implementation is
  Haskell quasi-quotes plus a toy ICC implementation.
- **PDF, the motivating format, is not implemented.** "An excellent stress test of LoCo
  would be to use it to implement a PDF parser" is listed under future work. Every claim
  about PDF in the paper is motivation, not result.
- Optim(l) has no recursion and no control flow; bindings must form a DAG. Object graphs
  with cycles, chained cross-reference sections, and reference resolution that can revisit
  an element are outside what the paper shows working, and it does not address them.
- Commutativity of `l` is enforced by convention only; the implementation cannot check it.
  A specification written in this system can therefore still be order-dependent, and
  nothing will say so.
- No measurements of any kind: no performance numbers, no corpus, no comparison against
  existing readers, no bug found, no exploit. The assessment section is the authors'
  judgement, including their admission that "LoCo can feel a little complicated", that
  explicit regions make the code "less readable" and "more tedious to write", and that
  "even the authors can find writing explicit regions in XRP irksome at times."
- The claim that PDF tools are mostly built like Fig. 2 is an assertion from the authors'
  SafeDocs experience, with no survey behind it.
- Cavity and overlap checking is presented as available library functions in their own
  system. There is no data on how often real artifacts contain cavities or overlaps, and
  no base rate, so nothing here supports treating a cavity as evidence of malice; the
  paper says only that a cavity can indicate a format error or malicious behaviour.
- LoCo generates readers only. Encoders, unparsers and bidirectionality are future work,
  so nothing here bears on round-trip or write-path questions.
- Nothing in the paper addresses what a demand function should do when the artifact is
  adversarial, beyond noting that region checks are expressible. The security argument in
  the Generalizes section above is drawn from the paper's own definitions and is not made
  by the authors.
- The deck's "observational equivalence" of the four interpretations is defined over API
  calls only, explicitly excluding side effects and cost, so it says nothing about timing,
  memory, or resource-exhaustion behaviour.

## Existing coverage

- `trust-chains.md` is the closest fit and already contains the on-demand versus staged
  comparison, its costs (no fixed moment at which the reference structure is known, ad-hoc
  loop detection, subset-of-file depending on traversal order), the cavity definition, the
  covered-fraction/cavity-count/largest-cavity triple, and "prefer staged passes to
  on-demand dereferencing … and keep laziness for paths where nothing security-relevant
  depends on completeness." Tullsen and co-authors are the counterweight to the staged
  recommendation and the design for making that retained laziness defensible: explicit
  regions, static dependencies, commutativity, and a checked accessor derived from the
  same description. The seek-as-mutable-global argument and the order-independence
  property are not in the file.
- `pdf-format.md` cites the same authors' 2022 pre-DOM staging and carries "cavities are
  structural here, not accidental." The 2024 work is the same group arguing that the
  staged picture is not how the tools are actually built.
- `parser-combinators.md` flags Parsley's `scan` primitive as polyglot-enabling and gives
  the hand-written grep for it, and has "'Verified' is a scoped claim; find the scope."
  XRP's refusal to add `seek` at all is the same concern answered by a design choice
  rather than a warning, and the DaeDaLus admission — that retrofitting `seek` onto a
  generator still leaves the dependency-tracking and caching to hand-written code — is a
  concrete limit on what recommending a DDL buys for a random-access format. Neither is in
  the file.
- `shotgun-parsers.md` has "the format is usually implicated too": shotgun parsing as a
  response to an unrecognizable format. This paper adds a second generator — the
  application shape — and the sentence for it: correctness is unclear and the parser is
  not localized because nobody has a way to write a correct multi-entry-point parser.
- `SKILL.md`'s scope section already carries the parser-versus-validator distinction and
  the "cloud of non-conforming input" around a format, which the backup slides restate.
- `filters-and-detectors.md` lists coverage and cavities among structural features with a
  near-zero benign base rate, and notes that cavities are meaningless for streaming
  formats.
- `format-design.md` has "ignorable space is carrying capacity"; footnote 3's
  producer-obligations-versus-consumer-obligations point is adjacent to it and is not
  currently stated there.
- `grammar-classification.md` mentions Kaitai Struct as a declarative binary-format tool;
  the comparison in §IV-B is the first material in the corpus on what Kaitai does for
  random-access formats specifically.
- Not covered anywhere: the reactive-versus-transformational framing, the
  multi-entry-point parser as an API with a session language, parsing projection versus
  demand function and the "more defined" property, order-independence as a correctness
  property for lazy readers, commutativity as the condition that delivers it, the
  equivalence condition between a lax and a checked accessor, and Zhang, Morrisett and
  Tan's interval parsing grammars as the formal treatment of region-based parsing.
