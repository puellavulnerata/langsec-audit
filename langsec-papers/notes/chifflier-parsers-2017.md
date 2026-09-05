# chifflier-parsers-2017

## What it is

Pierre Chifflier (ANSSI) and Geoffroy Couprie (Clever Cloud) at SPW17, arguing for a
specific, deliberately small intervention: replace individual C parsers inside large
existing C programs with Rust parsers written in nom, without rewriting the host. Two
worked integrations carry the argument — an FLV demuxer plugin for VLC media player, and a
TLS parser wired into the Suricata IDS through a glue layer called Rusticata. The paper
adds a 20-day AFL campaign against the TLS parser and an appendix that reads the LLVM IR
rustc emits, to check that the claimed properties survive compilation. It is an
engineering paper: the security argument is that changing the language and the parsing
style fixes bug *classes*, and the evidence is two shipping integrations plus a fuzzing
run the authors explicitly refuse to call a proof.

## Claims and figures

- **Motivation figures** (Section I). Wireshark had 95 vulnerabilities in 2016 that could
  crash the application or be exploited. More than 500 vulnerabilities on XML parsers are
  listed in the US NVD. Cloudbleed, "caused by a bug in a HTML parser written in C", is
  estimated to impact more than 5 million websites, and "was possible because of the use
  of an unsafe programming language, despite using a parser generator (Ragel)". Security
  tools are a paradox: an IDS implements many protocol decoders in C, so it "is likely to
  have vulnerabilities" and is itself an attractive target.
- **Fuzzing and audits come too late** (Section II.A); automated test suites "catch only
  known (tested) bugs" and are "more compliance testing than security tests". Hardening
  (ASLR, stack protector, grsecurity, Pledge/seccomp/SELinux, containers) "will not fix
  the initial problem: the restricted application manipulating data is still vulnerable".
- **Why hand-written parsers dominate** (Section III.A): "a lot of parser libraries focus
  on textual languages and ignore binary formats, and one can usually get better
  performance by describing the state machine manually". The byte-driven switch machine —
  their example is the Joyent/Node HTTP parser — "is usually written once: any
  modification to the transitions can affect many different parts of the parser, thereby
  introducing bugs".
- **The combinator property** (Section III.B): "the functions must be completely
  deterministic, and hold no mutable state … Calling a parser with the same input always
  gives the same result, and it will never modify the input data." Consequence: each is
  testable and fuzzable alone, "without creating a parser state or loading a complete file
  in memory". And the limit: combinators "are still not enough to write a complete format
  parser, as they will not manage data accumulation" — the surrounding state machine calls
  the parser on available data and either transitions or accumulates more.
- **The interface** (Section III.C). `IResult<I,O,E=u32>` is `Done(I,O) | Error(Err<I,E>)
  | Incomplete(Needed)`, where `Err` carries an error code, a position in the input and a
  pointer to another error, "making a list of errors in the parsing tree". Across the FFI,
  "the C side only needs to understand the three return states". A part of a parser may be
  written by hand if it keeps that signature, which is how context-sensitive fragments are
  handled — "Like the `unsafe` keyword in Rust, we can isolate a dangerous part of the
  code and integrate it in safer code, as long as it follows a contract".
- **Code shape** (Section III.C). nom's output is "very linear code, a long list of
  branches, and the parser state is represented through stack frames between parser
  calls", as opposed to a switch machine "where the current byte indicates the next state
  and where to jump in the code" — more cache-friendly, easier to predict. "In
  measurements, nom can get out of the box a performance in the same range as carefully
  written C parsers", citing the nom benchmarks repository rather than a measurement in
  the paper.
- **Why parsers are the right rewrite target** (Section IV): "They are rarely modified, as
  formats and protocols do not change too often … They are often well contained in the IO
  handling code, do not modify directly the application's state, and hold a very small
  state themselves." And the scope limit: "Rust can only guarantee memory safety up to the
  interface with the rest of the application."
- **The FFI ownership decision** (Section IV.A and VI.B.1). `#[repr(C)]` would let C read
  Rust structures directly with no conversion cost, and Rusticata deliberately does not do
  that: Rust structures are stored in C as **opaque pointers with accessor functions**,
  because direct access "brings back the memory problems described in this article, for
  example if one side accesses an object freed by the other". Slices returned to C carry
  only a pointer and a length; the Rust side never owns the data.
- **Build integration is most of the work** (Section IV.B): static library, dynamic
  library emulating a C one, or object files linked by the host's tooling. VLC ended up
  with the third, to fit autotools and libtool.
- **The demuxer's two roles** (Section V.A): decide whether it can parse the stream at all
  — "Media players will usually test a few demuxers on a file, then use the one that
  recognized the file" — and then, per packet, report stream, codec, presentation time and
  where the encoded bytes are. FLV: a file header then a list of audio, video or metadata
  packets, 12 audio and 9 video codecs. The `flavors` parser declares each packet header
  separately so each is independently testable and so "the parser will typically only see
  the header's part of the input, and let the calling code handle the encoded data". The
  Rust plugin reads a header into a stack-allocated array, parses it, then asks libvlccore
  for a block of the size just parsed; "there is no need to reparse the data afterwards".
- **TLS motivation** (Section VI.A): "Amongst the 51 vulnerabilities in 2014, 15 are
  directly related to memory safety violations, and 3 to certificate parsing"; Heartbleed
  as "a buffer overflow in an unimportant feature"; BearSSL, written recently and
  carefully, still had the same kinds of issues.
- **Invalid values preserved, not rejected** (Section VI.A, Listings 7 and 8). `version`
  is a `u16`, not an enum, with `get_version() -> Option<TlsVersion>`: "malicious data can
  be invalid, and so invalid values must be accepted by the parser, but detected as
  invalid … In case of error, the invalid value is still accessible."
- **Parser context for context-sensitive fields** (Section VI.A): "the type of the
  Diffie-Hellman parameters, in the ServerKeyExchange message, depends on the ciphersuite
  from the ServerHello message. Because of that, some variables are extracted and stored
  in a parser context, associated to every connection, and passed to higher-level parser
  functions."
- **The fragmentation nesting, stated in full** (Section VI.A.b): "in addition to
  classical IP fragmentation and TCP chunks fragmentation, TLS defines an application
  layer fragmentation, combined with the concatenation of multiple messages. In short, one
  or more TCP chunks can contain one or more TLS records, each of them containing one or
  more TLS messages. A message can be split across multiple records, and a record can be
  split in multiple TCP chunks." The design that answers it is two-step: "one to ensure we
  have enough data for a record, and the second to parse a record knowing it is complete."
  Listing 10 shows the reassembly: if nothing is buffered, parse the arriving slice
  directly (zero-copy); otherwise take the buffer, extend it with the new data, and parse
  the concatenation.
- **The TLS parser contains no `unsafe`** and "does not decrypt the session nor perform
  cryptographic operations" (Section VI.A.b).
- **The session automaton** (Section VI.A.c). Two forms were tried — a graph with
  transitions keyed on message type, versus listing all transitions and returning the new
  state by pattern matching — and the second was kept. "the entire state machine,
  including cases like not presenting a server certificate or anonymous Diffie-Hellman
  negotiation, is **less than 100 lines**". It is "a function taking the previous state
  and the received message, and returning the new state, or an error for an invalid
  transition, for all unknown cases"; Listing 11 ends `_ => Err(InvalidTransition)`.
- **The IDS calibration** (Section VI.A.c): if the state machine is implemented wrongly,
  "the consequences are very light: it would only result in a state detected as invalid,
  that is a false positive."
- **Thread safety** (Section VI.B.3). Suricata creates the threads on the C side, so "the
  Rust functions are not aware of these threads"; `unsafe` is confined to reading and
  writing the per-thread buffers Suricata allocates, and the parsing functions "do not
  store any context and are all reentrant".
- **The replacement parses more than what it replaced** (Section VI.C.1): "The Rust TLS
  parser does in fact much more than the C version, because it is able to deeply parse the
  structures, while the C version only read a few fields, and for example is not able to
  decode the TLS extensions. This allows to write more elaborate rules for the IDS, like
  detecting the use of small Diffie-Hellman parameters."
- **Benchmarks** (Section VI.C.2), single Core i5, 2 cores with hyperthreading:
  `bench_tls_rec_certificate` 247 ns/iter (±54), `clienthello` 579 (±102), `serverdone`
  146 (±18), `serverhello` 193 (±10), `serverkeyexchange` 145 (±1); and "the ability to
  parse a complete handshake in a time in the order of a millisecond". Against Suricata's
  C TLS parser "the speeds were still very similar", though the comparison was judged "not
  very relevant" because the C parser has fewer features.
- **Allocation** (Sections VI.C.2 and VII): nom "uses almost no heap allocation and stores
  as much as possible on the stack", which bounds memory and avoids allocator latency, and
  makes seccomp strict mode usable — "this mode allows only 4 system calls and forbids
  memory allocations".
- **The fuzzing campaign** (Section VI.C.3). AFL-rust, which fuzzes function inputs rather
  than program input and tracks paths inside functions. The authors note that the most
  interesting targets would normally be functions containing `unsafe`, and since there are
  none, "the most interesting functions are the functions handling the record and message
  fragmentation, and parsing the content in depth". What they ran: the top-level TLS
  record and message parsing functions, four seed vectors (ClientHello, ServerHello,
  Certificate, ServerKeyExchange), 5 parallel processes on a dual Xeon with 6 cores each
  plus hyperthreading, **20 days, 4054 million executions**, no new path after the first
  12 days. "There was no crash during that time, and very interestingly, no hang."
  Followed immediately by "the authors would like to insist on the fact that this is not a
  proof of security."
- **Development experience** (Section VII): "no debugger was used during the development";
  after the learning phase, adding a parser for a new protocol "is just a matter of a few
  hours". Remaining bug classes: "logic or algorithmic errors". Memory corruption is
  prevented "only in the Rust code, under the hypothesis that it is called properly from
  the C code".
- **Appendix: what survives compilation.**
  - Memory model: `struct Foo<'a> { a: u8, b: u32, c: &'a [u8] }` becomes `%Foo = type {
    i8, i32, { i8*, i64 } }` — the same layout C would use, with a slice as a pointer plus
    a size.
  - Zero copy verified in the IR: on the parse, "a new slice is created, but only the
    address and length of data is copied"; the trailing `memcpy` moves the structure into
    the return value and is not a deep copy.
  - Slice access: every index is checked, and an out-of-range index panics ("index out of
    bounds: the len is 1 but the index is 1295"). "Obviously, stopping the program is not
    a very useful behavior, even if that makes at least the program non-exploitable. In
    practice, Rust encourages to use iterators instead of array indices."
  - Integer overflow: checked in debug, **not checked in release** — "in release mode,
    overflow is not checked, and programs are vulnerable to integer overflows/underflows".
    Harder to exploit than in C since they cannot produce a buffer overflow, but "it can
    be used to change to control flow to use a wrong branch of a test". The remedy is the
    `overflowing_<op>` family, and "since it is not automatic, the developer can miss some
    checks".
  - Non-executable memory: on by default. ASLR: supported, `-pie` by default.
  - **Stack protector: not activated for Rust code** (Rust issue #15179). "That also means
    that a Rust library loaded from a C executable will provide ROP gadgets."
  - Immediate binding: not active by default; enabled through `.cargo/config` with
    `rustflags = ["-C","link-args=-Wl,-z,relro,-z,now"]`.

## Generalizes

- The fragmentation statement and its answer. Any protocol where a transport chunking
  layer sits under a record layer sits under a message layer has the same three-way
  independent splitting and concatenation, and the two-step discipline — establish that
  the framing unit is complete, then recognize it — is Rule 2 written as an implementation
  rule.
- Preserving an invalid value in a wide type with an `Option`-returning accessor, for any
  component that must observe malformed input rather than reject it.
- An explicit parser context per connection for fields whose type depends on an earlier
  message.
- A session automaton as a total function over (state × message) returning either a new
  state or an error, with a catch-all rejecting everything not enumerated — and the
  observation that the exhaustive form is small.
- The FFI ownership question: opaque handle with accessors, versus direct field access
  across a language boundary. The second reintroduces the lifetime problem at exactly the
  place no compiler is checking.
- Fuzzing individual parsing functions, with seeds per message type, and choosing targets
  by where buffering and state live rather than at the entry point.
- Replacing a parser changes the accepted language. A replacement that parses *more* is
  not a drop-in, even when that is the point.
- Language-level memory safety and binary-level exploit mitigations are separate axes: a
  safe library in an unsafe process still supplies gadgets.

## Specific

- FLV's structure and the VLC plugin ABI (`vlc_entry_<VERSION>`, `stream_Peek`,
  `stream_Read`, `stream_Block`, libvlccore), rust-bindgen, rusty-cheddar,
  `vlc-module.rs`, and the autotools/libtool object-file workaround.
- Suricata's application-layer registration and the Rusticata proxy shim.
- The nom 2.x macro spellings (`named!`, `do_parse!`, `tag!`, `be_u8`, `be_u16`, `take!`,
  `opt!`, `length_bytes!`, `many1!`) and the `IResult` shape of that era.
- The rustc hardening defaults of 2016–17 — the missing stack protector and the
  non-default immediate binding have both moved since.
- TLS 1.3 draft 18 coverage, including the `Tls13Draft18 = 0x7f12` version constant.

## Audit actions

- **Ask for the framing-completeness step.** For any layered wire protocol: is there a
  step that establishes the framing unit is whole before any step interprets it? Then ask
  how many layers can split and concatenate independently — the paper's TLS sentence is
  the template. The skill states the streaming hazard and has no worked example of the
  discipline that answers it.
- **Treat the reassembly buffer as a fast-path/slow-path differential.** Listing 10 is two
  code paths over the same record: parse the arriving slice directly when nothing is
  buffered, or parse a concatenation when something is. The skill's Step 5 already asks
  for a fast path beside a general path; a reassembly buffer is a specific and greppable
  instance, and it is the one place a zero-copy parser stops being zero-copy.
- **Give `session-languages.md` the recommended form.** It says "an explicit automaton …
  the thing to recommend" without saying what one looks like. This paper gives the shape
  (a total function returning `Result<State, Error>` with `_ => Err(InvalidTransition)`),
  a size (under 100 lines for TLS including anonymous DH and absent server certificate),
  and the alternative that was tried and rejected (a transition graph keyed on message
  type).
- **Ask the FFI ownership question.** Where a parser crosses a language boundary, are
  parsed objects handed over as structures the other side reads directly, or as opaque
  handles with accessors? The paper's reason for choosing the second — one side may access
  an object the other freed — is the finding. Nothing in `rust-idioms.md` or `c-idioms.md`
  frames the boundary this way.
- **Add Rust binary hardening to the idiom file.** NX on by default; ASLR with `-pie` by
  default; **no stack protector**; RELRO/immediate binding off by default and enabled via
  `.cargo/config`. The consequence a report should state is that a Rust parser inside a C
  process still supplies ROP gadgets. The tree states that consequence in one clause and
  gives neither the cause nor the fix.
- **When recommending a rewrite, ask what the new parser accepts that the old one did
  not.** Suricata's Rust TLS parser decodes extensions the C one ignored, which enabled
  new detection rules — a changed accepted language, deliberately. That question belongs
  beside the scope-the-fix-to-the-parser argument the tree already carries.
- **Use the campaign as a template for what a fuzzing claim must state**: target
  functions, seed inputs, parallelism, wall time, total executions, the point at which
  new-path discovery plateaued, and the authors' own refusal to call it a proof. "No hang"
  is a weak empirical termination signal and is worth reporting as the testing counterpart
  to the termination-obligation material already in `parser-combinators.md`.
- **`overflowing_*` is not automatic.** The paper's caveat that the developer can miss
  checks sharpens the existing debug/release arithmetic bullet in `rust-idioms.md` with a
  named remedy and its failure mode.
- Demuxer probing — a player tries several demuxers and uses the first that recognizes the
  file — is a short, concrete instance of the format-identification search already
  described in `differentials.md`.

## Rules

**Rule 2** carries most of the paper: the fragmentation staging, `Incomplete` versus
`Error` at the FFI, the state machine consulted after every message, and the explicit
admission that combinators do not manage data accumulation, so the accumulation logic is
where the rule is won or lost. **Rule 1** appears as a claim about the recognizer rather
than the language — a hand-rolled switch machine makes up missing power ad hoc, and where
context-sensitivity is unavoidable it is quarantined behind the parser signature the way
`unsafe` is quarantined behind a block. **Rule 3** through the per-connection parser
context (two stages must agree on what the ciphersuite implies), the reassembly fast path,
the replaced parser that accepts more than its predecessor, and the IDS's model of an
endpoint it does not control.

## Limits

- The safety claim covers the Rust region only, and only "under the hypothesis that it is
  called properly from the C code". The authors say logic and algorithmic errors remain,
  and that a memory-safe parser does not fix the host.
- The fuzzing is evidence and the authors say it is not proof. It covered the top-level
  TLS record and message parsers with four seeds, on code with no `unsafe`. It says
  nothing about the C glue, about Suricata itself, or about the FLV parser, which was not
  fuzzed.
- The comparison against Suricata's C TLS parser was declared "not very relevant" because
  the two do different amounts of work; "the speeds were still very similar" is the whole
  of it, with no table.
- The benchmarks are microbenchmarks of individual record parses on one machine. The five
  listed parses total roughly 1.3 µs, so the "complete handshake in the order of a
  millisecond" figure is not derived from the table and no method is given for it.
- "In the same range as carefully written C parsers" cites an external repository. The
  paper measures nothing against a hand-written C parser.
- The appendix reads LLVM IR from small hand-written examples on one rustc of the period.
  Its hardening findings are defaults, not properties of the language.
- Nothing here claims a combinator parser is *correct*, only that it is memory-safe and
  structurally close to the specification. The TLS parser has no proof and no reported
  conformance-suite result.
- The IDS calibration — a state-machine error costs only a false positive — is stated for
  a passive monitor. In an inline IPS a false positive drops traffic, and the paper does
  not say so.
- Nothing in the approach bounds recursion, allocation or the accepted language beyond
  what the grammar its author writes says.

## Existing coverage

The skill leans on this paper in `parser-combinators.md` more than on any other Rust
source, plus two bullets in `rust-idioms.md`. Everything checks out except one clause and
one Sources line that belongs to it only in part.

**Supported.**

- `parser-combinators.md:28–32` — deterministic parsers holding no mutable state, and AFL
  against individual parsing functions with fragmentation and depth-parsing as the
  interesting targets. Sections III.B and VI.C.3, close to verbatim. One nuance worth
  keeping straight if this is ever tightened: "the interesting targets were the
  fragmentation and depth-parsing functions rather than the entry point" is the paper's
  judgement about which functions *are* most interesting; what the campaign actually
  selected was the top-level record and message parsers with four message-type seeds.
- `parser-combinators.md:55–59` — the three `IResult` states. Supported here (Section
  III.C) as well as in Couprie 2015; this paper adds that the C side needs to understand
  exactly those three.
- `parser-combinators.md:60–65` — the ServerKeyExchange/ciphersuite dependency and the
  explicit per-connection parser context passed to higher-level parsers. Section VI.A,
  effectively verbatim, including the corpus's conclusion that a global or a reconstructed
  context means the context-sensitivity has escaped the grammar.
- `parser-combinators.md:227–237` — parsers as the right rewrite target because they are
  boring, and safety guaranteed only up to the interface. Section IV, both halves.
- `parser-combinators.md:249–256` — `version: u16` with `get_version() ->
  Option<TlsVersion>` and the reading that this is the recognizer boundary drawn one notch
  differently. Section VI.A and Listings 7–8; the IDS framing is the paper's own setting.
  The added test ("whether an invalid value can ever be *mistaken* for a valid one") is
  the corpus's and is the right one.
- `parser-combinators.md:263–265` — nom allocating almost nothing and working on the
  stack, making the parse stage restrictable under seccomp strict mode. Sections VI.C.2
  and VII. The paper's "only 4 system calls" figure is dropped, harmlessly.
- `parser-combinators.md:277` — "nom benchmarks in the same range as hand-written C".
  Supported by *this* paper, Section III.C, and by nothing in Couprie 2015 (see below).
- `parser-combinators.md:279–280` — a safe parser in an unsafe host supplying gadgets.
  Appendix item (g). The cause the paper gives, the missing stack protector, is not in the
  prose.
- `rust-idioms.md:18–22` — overflow checking on in debug and off in release, read as a
  differential between two builds. Appendix item (d).
- `rust-idioms.md:13–14` — indexing panics on out-of-range. Appendix item (c), which also
  supplies the unused recommendation to prefer iterators over indices.

**Overstated.** `parser-combinators.md:238–241`, on Cloudbleed: "was a parser bug in an
HTML parser that *was* built with a generator (Ragel); the generator handled the grammar
and the memory unsafety was in the emitted C." The first half is the paper's (Section I).
The second half is not: the paper says only that the bug "was possible because of the use
of an unsafe programming language, despite using a parser generator (Ragel)", and says
nothing about where the unsafety sat or that the generator's grammar handling was correct.
Proposed wording: "…that *was* built with a generator (Ragel); the generator did not
prevent the memory unsafety, because the emitted code was C." The paper's ">5 million
websites" figure is unused and would strengthen the passage.

**Misattributed, and this paper is the right home for part of it.**
`parser-combinators.md`'s Sources entry for Couprie 2015 claims "the honest costs
including the benchmark comparison against hand-written C", and
`bibliography/resolutions.md` resolves lines 271–278 to `couprie-nom-2015`. The
hand-written-C comparison is this paper's Section III.C; the learning curve, opaque stack
traces, packed-structure blow-up and sequential-versus-table costs are the Hallberg Hammer
ICS deck's slides 16–17; and the ROP gadget line is this paper's appendix. See
`couprie-nom-2015.md` for the full breakdown.

**Absent from the tree.** The fragmentation nesting and its two-step answer; the
under-100-line total-function automaton and the graph form rejected in its favour; the FFI
opaque-pointer decision; the Rust binary-hardening checklist; the fuzzing campaign's
figures; the observation that the replacement parser decoded more than the parser it
replaced; and the IDS false-positive calibration together with the IPS caveat the paper
omits. The first two belong in `session-languages.md`, the third and fourth in
`rust-idioms.md`, the last in `filters-and-detectors.md`.
