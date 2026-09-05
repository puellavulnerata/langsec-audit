# couprie-nom-2015

## What it is

Geoffroy Couprie's SPW15 paper introducing `nom`, a byte-oriented, streaming, zero-copy
parser combinator library in Rust. The motivation is VideoLAN's: at VLC, "almost all the
reported vulnerabilities are related to demuxers, the network, video and audio format
parsers" (Section I), which Couprie attributes both to hand-written C and C++ and to the
formats themselves — "they are all very different, have unspecified bugs, undefined parts
in their specs, and common (but unspecified) practices that must be followed." The paper
is a design description plus a small MP4 benchmark, written against Rust 1.0.0-alpha
(January 2015). It makes no security claim of its own beyond the language's: there is no
fuzzing, no property-based testing and no proof, all three of which appear in Section VI
as future work. Roughly half the text is Rust exposition that has since dated.

## Claims and figures

- **The three-state result** (Section IV.A, Listing 2). `IResult<I,O>` is
  `Done(I,O) | Error(Err) | Incomplete(Needed)`, with `Needed = Unknown | Size(u32)`.
  `Incomplete` is the parser asking for more input, and that request propagates through
  every combinator up to whatever is feeding the data. This is the type-level distinction
  between "invalid" and "not yet complete".
- **Zero copy is slice-returning** (Sections II.C, IV.A). A Rust slice is a pointer and a
  length; recognizers return sub-slices of their input and never copy. "Note that data is
  never copied."
- **A recognizer with no error case is expressible and shipped.** Couprie's `alpha`
  (Listing 3) returns `Done(b"", input)` when every byte is alphabetic and never returns
  `Error` at all: "For a simple function matching alphabetic characters, we do not need to
  return any errors."
- **Two kinds of streaming** (Section IV.B). Push parsing is source-driven, stateless,
  "fast, not smart", implemented by the `Producer` trait. Pull parsing is
  consumer-driven, decides whether it needs more input, supports seeking, and "will more
  closely represent a protocol's state machine" — the `Consumer` trait, whose
  `ConsumerState` is `Await(consumed, needed) | Seek(consumed, SeekFrom, needed) |
  Incomplete | ConsumerDone | ConsumerError(Err)`.
- **The named difficulty of streaming** (Section IV.B): "recognizing the difference
  between a parsing error and incomplete data, and encoding it in the state machine."
- **Zero copy stops at reassembly** (Section IV.B): "This is the part where the zero copy
  claim gets complicated. If new input must be added to the current buffer it requires a
  reallocation, which will slow the parsing. And parsing again the whole buffer will waste
  a lot of time."
- **Most parsers will not answer "how much more"** (Section IV.B.1). `Incomplete(Needed)`
  was chosen over an Attoparsec-style closure (the borrow checker rejected the captured
  data) and over two separate fields (macro compilation became too slow with four fields
  to match), precisely so that "parser developers can ignore the value with pattern
  matching on `Incomplete(_)`". Couprie describes returning a size as "a special case that
  most parsers will not handle".
- **Implementation states in excess of the specification's** (Section IV.B.3): "we are not
  limited to parser states indicated in the specification of a protocol or format. By
  making multiple intermediary state, we can avoid parsing large parts of the data
  multiple times if the input buffer is not large enough."
- **Switch-based state machines are bypassable** (Section IV.B.3), in the same paragraph
  and stated as known: "while switch-based state machines are easy to implement, it is
  known that they make it easy to bypass parser states", citing the SKIP-TLS attack and
  the mono patch that fixed it.
- **No termination guarantee** for the planned state-machine API (Section IV.C.3): "Of
  course, we make no guarantee about the function terminating."
- **Producers can seek and can be re-chunked** (Section IV.B.2), with the reason given as
  "after header parsing, the state machine will often know how much more data it needs" —
  a read size derived from the input.
- **Unit-test questions for a primitive recognizer** (Section III): what happens if the
  byte is outside the ASCII range, if the input array is empty, and if the input array is
  larger than requested.
- **Grammar-shaped code** (Section III): "the way recognizers are used tends to produce a
  code architecture matching closely the grammar, making it easy to review and modify."
  Combinators are "well suited to implement context-free grammars, although with less
  capacity at error recovery than common parsers."
- **Benchmark** (Section V, Tables I and II). Workload: read an MP4 file, parse the
  filetype header and walk all the other boxes; late-2013 MacBook Pro, quad-core 2.3 GHz
  i7; small.mp4 (375 kB) and bigbuckbunny.mp4 (5.3 MB), ns/iter.
  Without compiler optimizations: hammer 32807 (±91) / 28115 (±82); attoparsec 1699 (±137)
  / 1601 (±105); nom 9619 (±1538) / 9083 (±2193).
  With optimizations: hammer 32424 (±47) / 26523 (±77); attoparsec 1548 (±74) / 1476
  (±69); nom 240 (±56) / 195 (±69).
- **Memory** (Section V): the nom parser process stays at 760 kB while continuously
  parsing both files, the attoparsec one at 7.5 MB — "much less than the size of the
  files, since it only manipulates slices, and does not load the data unless it is
  needed."
- **Ease of writing** (Section V): "Of the three tested parsers, the easiest to write was
  the attoparsec one, then the nom one, then hammer."

## Generalizes

- Incomplete-versus-invalid as a distinction the *type* carries rather than the caller
  remembers. Any streaming recognizer in any language has this decision to make, and the
  paper names it as the hard part rather than a detail.
- Push versus pull streaming as two architectures with different security properties: one
  cannot refuse data, the other decides when it has enough.
- Zero copy holding only while the message fits in one buffer. Reassembly costs a copy,
  and naive reassembly costs a re-parse of everything already seen.
- Implementation states introduced to avoid re-parsing. Any streaming implementation may
  have more states than the protocol does, and those extra states are in no specification,
  no session-language comparison and no state-fuzzing alphabet derived from the spec.
- The switch-over-states shape as bypass-prone, with SKIP-TLS as the named instance.
- A read size taken from a just-parsed header is input-derived resource sizing, whether it
  lands in an allocation or in the I/O plumbing.

## Specific

- Everything about Rust 1.0.0-alpha: macros as the only route to generic combinators,
  `FlatMap`/`FlatMapOpt` traits implemented per `<O,N>` type pair, explicit lifetime
  annotations everywhere, the garbage collector's removal into a library.
- The `Producer`/`Consumer` traits and `ConsumerState`, which later nom does not have.
- The macro spellings of the era: `tag!`, `opt!`, `chain!`, `alt`. The paper never names
  `many0` or `many1`.
- The benchmark numbers, which are one MP4 box-walking workload on one machine against
  2015 versions of two other libraries.

## Audit actions

- **Find the reassembly loop and ask where the parse restarts.** When a combinator parser
  returns `Incomplete`, does the caller append the new chunk and re-parse from offset 0 of
  the accumulated buffer? Couprie names both costs — the reallocation and "parsing again
  the whole buffer" — and an attacker who chooses chunk sizes turns the second into
  quadratic work. Grep for a buffer that grows across reads beside a parse call whose
  start offset is always the buffer's beginning.
- **Separate protocol states from buffering states.** For a streaming implementation, ask
  which states exist because the protocol has them and which were added so that earlier
  bytes need not be re-parsed. The second kind is invisible to every model derived from a
  specification, and it is where a session-language comparison silently stops applying.
- **Name the switch-over-states shape as bypass-prone and cite SKIP-TLS.** The skill lists
  five places a state machine can live and rates dispatch tables and flags as shotgun
  parsing; the plain `match state` in a consumer is the form Couprie warns about, and the
  warning comes with an exploit family attached.
- **Ask whether any primitive recognizer can fail.** `alpha` returning `Done(b"", input)`
  is the combinator-library instance of the skill's own Step 1 rule that a stage with no
  failure mode is not a recognizer.
- **Check the read size after a header parse.** A `Needed::Size` or a reconfigured chunk
  size computed from a length field is Step 7's "resources sized by the input" arriving in
  the transport plumbing rather than in a call to `malloc`.
- **Use the three questions on each primitive recognizer's tests**: byte outside the
  expected range, empty input, input longer than requested.
- The memory figures (760 kB against 7.5 MB) are the citable form of the zero-copy
  argument when a report has to justify recommending a slice-returning parser.

## Rules

Mostly **Rule 2**, in its streaming form: `Incomplete` versus `Error` is exactly the
"accept-or-reject on the whole input" question made explicit in a type, and Couprie names
encoding that distinction in the state machine as the hard part. The extra intermediary
states and the switch-bypass observation are Rule 2 at the session level. **Rule 3**
through SKIP-TLS — two implementations disagreeing about which message sequences are
permitted. **Rule 1** only weakly: combinators are described as suited to context-free
grammars, so whatever the format needs beyond that goes into a hand-written function
outside the grammar.

## Limits

- No security evaluation of any kind. Fuzzing (random and state-machine-aware) and
  property-based testing are listed as future work in Section VI, not performed. The
  safety argument is Rust's, made from the language's design rather than from measurement.
- The benchmark is one workload on one machine, and Couprie disclaims it himself: it must
  be "considered with skepticism", he is "not an expert in writing parsers with the other
  solutions", the hammer parser used no specific backend and "had some memory leaks", the
  nom parser used "only the most naive recursive parsing" and therefore loaded all data in
  memory, and "the code has not been profiled".
- Read the shape before the numbers: the 5.3 MB file is parsed no slower than the 375 kB
  one because the work is proportional to the number of boxes, not to bytes. These are not
  throughput figures.
- **There is no comparison against a hand-written C parser here.** The C comparand is
  Hammer, itself a combinator library, and it is the slowest of the three. Any claim that
  nom performs in the range of hand-written C comes from elsewhere.
- `many0` and `many1` are not in this paper.
- The words "parsing expression grammar" and "PEG" do not appear. Ordered choice is
  described operationally ("choosing the first correct result"), and the paper's own
  classification is "recursive descent" and "well suited to context-free grammars".
- The composable state-machine design in Section IV.C.3 is a plan, not an implementation,
  and comes with an explicit disclaimer of termination.
- Everything about the Rust type system, macro system and standard library is at
  1.0.0-alpha.

## Existing coverage

The skill already draws four things from this paper, and one attribution is wrong.

**Supported.**

- `parser-combinators.md:50–54` — "nom-style parsers return *slices of the input* … a
  `Vec<&[u8]>` is still raw bytes plus offsets". Section IV.A and the title. The
  no-validated-type consequence is the corpus's own, correctly drawn.
- `parser-combinators.md:55–59` — the three `IResult` states and the streaming reading of
  them. Listing 2 exactly. The added warning about a codebase collapsing incomplete into
  success is the corpus's, and it is the right consequence of Couprie's own "recognizing
  the difference between a parsing error and incomplete data" (Section IV.B).
- `grammar-classification.md:161–164` and its Sources entry — "`nom` in Rust … the
  accepted language is written in one place and is readable". Section III's
  grammar-shaped-code claim.
- `peg-packrat.md:5` naming nom among PEG descendants is a defensible classification but
  not a citation: see the note under misattribution below.

**Misattributed.** `parser-combinators.md:271–278`, the "Honest costs" list, is sourced to
this paper both in its `## Sources` entry ("the honest costs including the benchmark
comparison against hand-written C, is the paper's own evaluation") and in
`bibliography/resolutions.md`. None of it is from this paper.

- "The EDSL has a learning curve", "stack traces through a combinator tree are close to
  unreadable", "Generic result representations blow up packed structures", "Sequential
  alternatives are slower than a table dispatch" — all four are slides 16 and 17 of the
  Hallberg/Crain/Patterson/Bratus Hammer ICS deck, which lists "sequential tries vs. table
  lookups", "generic data representation blows up packed structures", "EDSL (Hammer)
  learning curve", "Difficult to debug" and "opaque stack traces".
- "nom benchmarks in the same range as hand-written C" is Chifflier and Couprie 2017,
  Section III.C ("In measurements, nom can get out of the box a performance in the same
  range as carefully written C parsers"), and even there it cites an external benchmarks
  repository rather than a measurement in the paper.
- "A safe parser linked into an unsafe host still supplies gadgets" is Chifflier and
  Couprie 2017, appendix item (g).

  Proposed fix: move the Sources credit for that block to `hallberg-hammer-ics-2016` and
  `chifflier-parsers-2017`, and give this paper's Sources entry what it does support —
  slice-returning parsers, the three-state `IResult`, and the honest benchmark caveats it
  actually states (one workload, an unoptimized comparand with memory leaks, an
  unprofiled parser loading all data in memory).

**Not found in this source.** `peg-packrat.md`'s Sources entry credits this paper with
"nom as a PEG descendant, and its repetition combinators". Neither is here: the paper
never uses "PEG" or "parsing expression grammar", and its repetition combinators are not
named — `many0`/`many1` appear in Chifflier and Couprie 2017 (as `many1!`). The PEG
classification is sound; it is the corpus's inference, and citing it to this paper is what
is not.

**Absent from the tree.** Nothing anywhere carries the reassembly re-parse cost, the
push/pull split, the extra-implementation-states admission, the SKIP-TLS switch-bypass
citation, the no-termination-guarantee disclaimer, or the memory figures.
`session-languages.md` is where the middle three belong; `SKILL.md` Step 3's streaming
paragraph states the hazard this paper's Section IV.B is about, without the mechanism.
