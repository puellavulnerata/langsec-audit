# petullo-ethos-types-2014

## What it is

Petullo, Fei, Solworth and Gavlin describe Etypes, the distributed type system of Ethos, a
clean-slate operating system running on Xen. The premise is that type safety normally
stops at the process boundary: within a program a type system eliminates untrapped errors,
but `read` and `write` on a traditional OS move untyped byte sequences, so every
application must supply its own recognizer and the system has no way to tell whether any
of them agree. Ethos moves recognition into the kernel. Every file and every IPC channel
carries a type; the kernel recognizes all network reads and all file, IPC and network
writes against that type before an application sees or emits a byte. Types are written in
eNotation, a Go-syntax data-description language; `et2g` compiles a set of them into a
self-contained type graph, and `eg2source` generates per-language encode and decode
routines and RPC stubs from that graph for C and Go. Each type's identity is a
cryptographic hash over its syntactic definition *and* the prose annotations attached to
it. Scope is the design, its integration with the filesystem and system-call layer, and a
small evaluation: lines of code against ONC RPC and a mail library,
encode/decode/recognize microbenchmarks against XDR and JSON, and a messaging system
compared with Postfix. This is the paper `petullo-etypes-2015` builds on and refers its
quantitative claims to; read the two together, and that note first for the
mandatory-versus-discretionary framing, which is the more transferable of the two.

## Claims and figures

- Recognition placement (§IV-C): Ethos verifies all network reads and all file, IPC and
  network writes with `recognize`. User-space filesystem *reads* are not re-recognized,
  justified by the design that only the kernel may write local files — which in turn rests
  on filesystem encryption, a TPM and memory protections (footnote 4). The paper calls
  this "a significant savings over application-based recognizers" and describes
  recognition as behaving "analogously to an authorization reference monitor," restricting
  which data an application may read or write rather than which objects.
- Closed type registry (§IV-C): "Ethos accepts only objects whose types exists in the
  system's type graph." The graph lives in the filesystem at `/types`, is loaded at boot
  and reloaded when types are added, and a type may be removed only when nothing
  references it.
- Whole-object I/O (§III): "applications only read and write whole objects, thus
  preventing short or long reads/writes." A write of object `o` either succeeds, if `o` is
  well-typed, or returns an error "without application side effects." Reads are guaranteed
  not to return an ill-typed object.
- **No seek (§IV-C).** Ethos deliberately has no seek within a file. Three reasons are
  given: objects are variable-size so computing an offset to a well-formed sub-object is
  not straightforward; the encoding is not normally visible to applications, which see
  only decoded values; and "errors would not be detectable until the whole file was read,
  complicating error recovery." The third is called out as "particularly troublesome, as
  application effects could be introduced into the system as it reads well-formed offsets,
  only to encounter an ill-formed offset later. At this point, error recovery becomes
  unnecessarily difficult."
- Consequences of no seek (§IV-C, §VII): files are read entire, so file sizes are bounded
  — the maximum Ethos object size is 2³²−1, which is also why a uint32 length suffices in
  the encoding (§IV-G). Large aggregates such as video are a *directory* of files;
  directories and IPC are streaming entities that stream objects rather than bytes, and
  seeking happens at object granularity by computing a filename (Fig. 7 plays or skips
  video frames).
- Semantic type identity (§III-B, §V-C): annotations are prose attached to a type or
  field; they contribute to the type's hash, so two structurally identical types with
  different documented meanings receive different identifiers. Annotations also carry
  *processing invariants* — semantic restrictions the type system does not check, the
  paper's examples being an integer that must increase monotonically and a pointer
  structure that must be acyclic. Those are explicitly left to applications; Fig. 3 shows
  `isATree`, an eL program that walks an object's pointers checking no node is reachable
  twice.
- The residual the paper admits (§V-C): an application can still read an object of type t1
  and write it as structurally identical t2. "This error is unavoidable through Ethos'
  structural recognition alone." Their answers are type-safe application languages and an
  authorization system restricting which types an application may write — not recognition.
- Type hash algorithm (§IV-D, Fig. 5): `typeHash` partitions the type graph into a
  spanning DAG plus back edges, hashes back-edge parents first (`intermediary`) so cycles
  terminate, then collapses forward edges bottom-up, substituting each child's hash into
  the parent's definition. Handles cyclic types with no naming authority.
- Named attack classes addressed (§V-A, §V-B, §V-C): the context-free equivalence problem,
  citing Jana and Shmatikov's chameleon files (a detector and an extractor disagreeing
  about an archive), server/browser disagreement in XSS defence, and multiple X.509
  parsers. Injection, addressed by forbidding unstructured communication — shell commands
  and database queries are distinct types transmitted as eCoding, "equivalent to an
  abstract syntax tree," which the paper compares to prepared statements but calls more
  general. Semantic-gap attacks: Buccafurri's Dalí attack, where one file is
  simultaneously a valid PDF and a valid TIFF so a signatory produces a certificate with
  two meanings.
- Signing (§V-D): `sign(dirFd, fileName)` is a system call, so keys are isolated from
  applications. Because a directory holds objects of exactly one type, a process
  authorized to sign in one directory "cannot accidentally (or maliciously) sign a
  forbidden certificate type (i.e., meaning)."
- Code size (§V-E, Table III): Etypes totals 6,160 lines — libetn 1,278 C, et2g 826 Go,
  eg2source 1,407 Go plus 2,320 template plus 329 YACC — against ONC RPC's 25,848
  (libtirpc 15,105, rpcbind 5,264, rpcgen 5,479), "less than 25% the size of ONC RPC, even
  though it supports both C and Go." Replacing the hand-written kernel RPC code with
  generated code added 1,124 and removed 1,778 lines, a net reduction of 654, and "ensures
  all of the system's RPCs implement formally specified grammars." libetn, et2g and
  eg2source enter the TCB as a result.
- What the code replaces (Table IV): libcamel's MIME parser is 13,381 lines, its SMTP
  client 1,487, POP3 2,958, and libxml2 136,362. eMsg specifies "the equivalent of SMTP
  and IMF using only dozens of lines of eNotation."
- Performance (§V-F, Figs. 9–10; 4.2 GHz AMD FX-4170): C Etypes encoding runs
  0.136–22.823× XDR with a geometric mean of 0.985, decoding 0.180–33.084× with a
  geometric mean of 0.995 — parity, not a speedup. Recognition alone is 1.375–9.568×
  faster than C Etypes encoding. JSON is slowest, attributed to runtime type
  introspection. eMsg beat TLS-configured Postfix at all three message sizes after eMsg's
  overhead was inflated to match Postfix's 1,229 bytes.
- Encoding density (§IV-G): eCoding is implicitly typed, so type information is on the
  wire only for unions and the `any` type. An `any` costs a 64-byte type hash before the
  value.
- Mandatory recognition, and its state at the time of writing (§VII): "It is already not
  possible to evade the OS' conformance checks. Currently, programmers are discouraged
  from directly using Ethos' low-level systems calls; a future implementation will
  eliminate this access, forcing the use of Etypes' encode/decode routines." So the
  recognizer cannot be bypassed, but the generated encode/decode wrappers around it could
  still be, and closing that was future work.
- Legacy formats (§IV-C, §VII): "Ethos cannot directly support legacy protocols such as
  HTTP." The remedy is a protocol proxy running on the second OS on the same host,
  speaking both eCoding and the legacy protocol; an HTTP proxy had been begun. The
  conclusion concedes that "the greatest advantage of parsing over Etypes-style typing is
  that parsing can recognize legacy protocols."

## Generalizes

- **The no-seek argument is the strongest transferable item.** Random access into a
  structured artifact means the reader commits effects on the basis of earlier offsets
  that parsed cleanly, and discovers a bad offset later, with no defined point to roll
  back to. The Ethos authors treat that as sufficient reason to delete the operation from
  the system call interface rather than to harden its users. That is Rule 2 versus random
  access stated as a design decision, and it applies to every format with an offset table
  or cross- reference section, however the code is written.
- **Streaming at object granularity rather than byte granularity.** Where an artifact is
  too large to recognize entire, Ethos splits it into whole objects that each can be, and
  moves seeking up to the object index. That is a concrete shape for the streaming case:
  the unit of recognition and the unit of random access are made the same thing, and no
  later element can reinterpret an earlier one because each is independently typed.
- **One recognizer per type across a whole distributed system, with the encoders and
  decoders generated beside it from the same description.** This is the structural cure
  both for N ad hoc recognizers and for the parser-and-its-serializer differential, and it
  does not depend on the OS: any organization that can mandate an IDL and forbid
  hand-written codecs gets the same property.
- **Type identity should cover meaning, not only layout.** Hashing prose annotations into
  the type's identifier means two structurally identical types with different meanings are
  different types on the wire and in the filesystem. Generalizes to schema fingerprinting:
  compute the identifier over field names and documented semantics rather than over the
  layout, and carry it.
- **Structural recognition does not establish meaning, and the paper says so.** An
  application authorized to read t1 can write those bytes as structurally identical t2,
  and no recognizer will object. Useful as a calibration on any claim of the form "we
  validate everything against a schema."
- **Processing invariants as a named category outside the type system** — monotonicity,
  acyclicity, cross-field relationships. Naming them separately, and requiring an artifact
  that lists them, is portable to any schema-first system.
- **Whole-object read and write with no partial success.** An API where a write either
  succeeds entirely or has no application-visible effect, and where short and long reads
  are not expressible, is Rule 2 written into the interface rather than into each caller.
- **Signing parameterized by type rather than by bytes.** If the signing operation takes
  only a buffer, any component allowed to sign can sign any meaning; if it takes a
  type-scoped container, authorization and meaning are bound together.
- **The honest cost travels too.** A system that recognizes only languages it can describe
  cannot speak legacy formats at all, so every one of them arrives through a proxy — which
  is a translator between two languages and therefore the place where the guarantee ends
  and a differential begins.

## Specific

- Everything about Ethos as an operating system: Xen paravirtualization, 39 system calls,
  directories homogeneous by type, `/types` layout and lifecycle, the eL scripting
  language, authorization forbidding applications written in C.
- The assumption that lets user-space filesystem reads skip recognition — that only the
  kernel writes local files, backed by filesystem encryption, a TPM and memory
  protections. It does not hold anywhere else, and without it half the recognition budget
  returns.
- The `typeHash` cycle-breaking algorithm. Of interest only to someone hashing a cyclic
  type graph.
- eCoding wire details: implicit typing, uint32 lengths, one-byte pointer overhead, the
  64-byte `any` prefix, no 32-bit alignment.
- All performance numbers, and the LoC comparisons against ONC RPC and libcamel. They are
  evidence for a general claim but are not portable figures.

## Audit actions

- Where code seeks within an attacker-supplied artifact, ask what has already been
  committed — allocations, state transitions, side effects, partial output — at the moment
  a later offset turns out to be bad. Ethos's answer was that there is no good answer,
  which is why the operation is absent. Report the ones that cannot be answered.
- Ask whether reads at the trust boundary are whole-object. Grep for resumable,
  incremental or partial read APIs, and for any parse entry point that takes a buffer plus
  a "more data coming" flag; each is a place where processing precedes complete
  recognition.
- Ask whether a write or emit path can leave partial effects. A serializer that appends as
  it goes and fails halfway has published a prefix nobody will ever recognize.
- Ask what the schema identity on the wire covers. If two messages with identical layout
  mean different things, find what distinguishes them; if the answer is "context," that
  context is unwritten grammar.
- Check that the encoder and the recognizer derive from one description. Where a project
  has an IDL, confirm the emitter is generated too — a hand-written encoder beside a
  generated decoder is a second model of the format (`differentials.md`).
- Where a type or schema identifier arrives on the wire, check it is resolved against a
  fixed, closed registry rather than accepted because it parsed. Ethos's type graph is
  that registry and the `any` type is dispatch through it.
- List the format's processing invariants — ordering, monotonicity, acyclicity,
  cross-field relations — and find where each is checked. Anything a schema cannot express
  is not checked by schema validation, and this is where graph rules live
  (`trust-chains.md`).
- Check what the signing or MAC API is parameterized by. If it takes bytes, any authorized
  signer can sign any meaning, which is the Dalí shape.
- Where a legacy format enters a typed or schema-first system through a gateway or proxy,
  audit the gateway as a translation between two languages: what it accepts, what it
  emits, and what it does with constructs it cannot represent.
- Cost argument, usable in a report: replacing hand-written codecs with generated ones
  removed a net 654 lines from the Ethos kernel, and a single MIME parser in libcamel is
  13,381 lines. Generating a recognizer is frequently cheaper than maintaining one.

## Rules

Rule 2 above all: whole-object reads and writes, no partial write effects, no seek, and
the explicit reasoning that random access commits effects before recognition can complete.
Rule 3 next: the paper names the context-free equivalence problem as its motivation and
answers it by construction — one recognizer per type for the whole distributed system,
generated with the codecs from a single description, so that agreement is a build-time
property rather than something to be tested for. Rule 1 only obliquely: Etypes does not
weaken any input language, it replaces ad hoc languages with whatever eNotation can
describe, and eNotation's power (pointers, cycles, dictionaries, `any`) is not itself
analysed.

## Limits

- A clean-slate research OS on Xen. Nothing in the mechanism retrofits to POSIX; the
  design depends on the kernel owning all writes and on the filesystem naming types.
- No legacy protocol can be recognized at all. HTTP support is a proxy that had been
  begun, not measured.
- The kernel and libetn are written in C, and the paper concedes C "can have untrapped
  errors even with Etypes." libetn, et2g and eg2source are unverified and in the TCB.
- Skipping recognition on user-space filesystem reads rests entirely on the assumption in
  footnote 4. That assumption, not recognition, is what protects a read.
- Recognition is structural. The paper states plainly that a program can launder data from
  one type into a structurally identical one and that Ethos cannot stop it; the fallbacks
  are language type safety and authorization.
- Processing invariants are checked by nobody in the system. The type system does not, and
  the paper hands them to applications.
- There is no security evaluation: no CVE study, no fuzzing, no adversarial testing, no
  measured reduction in any bug class. The evidence for the security claims is qualitative
  argument plus lines-of-code counts.
- Performance is one machine and one processor family. Encode and decode against XDR are
  parity (geometric means 0.985 and 0.995), not a win; the eMsg-versus-Postfix comparison
  ran over a UNIX socket and required modifying eMsg to add 1,229 bytes of overhead so the
  two matched.
- The whole-object design is affordable only because object size is bounded at 2³²−1 and
  large artifacts are decomposed into directories. A system that must handle single
  artifacts larger than memory does not get this design for free, and the paper
  acknowledges large files are increasingly important.

## Existing coverage

- `protobuf-format.md` already says "the schema is part of the grammar and is not on the
  wire," treats `google.protobuf.Any` as dispatch on unvalidated input against a registry
  that differs between peers, recommends signing octets rather than re-serializations, and
  notes that a parsed message is still a structurally-valid container of arbitrary values
  — which is the same residual Ethos admits in §V-C.
- `differentials.md` covers the parser-and-its-serializer as an implicit second model, the
  trust-chain shape, "a signature only attests to what a parser said the bytes were," and
  format dispatch as part of the filter.
- `format-design.md` has "Authentication is not recognition," and its weakening list
  already says "Remove the offsets and cross-references." `grammar-classification.md`'s
  design list says "No offsets" and "Sign exactly the bytes that get parsed."
- `trust-chains.md` covers the offset-driven chain, coverage measurement, and the graph
  validator that has to exist at the end.
- `filters-and-detectors.md` recommends sharing one grammar or one parser between filter
  and consumer, which is the Ethos design at system scale.
- `SKILL.md` Step 3 has the streaming caveat this paper's no-seek argument supports, and
  Step 1 has "a stage with no failure mode is not a recognizer."
- `petullo-etypes-2015` is the follow-on paper and already has a note in this corpus. It
  carries the mandatory-versus-discretionary recognition argument, output-side
  recognition, the `bnf2etn` grammar-to-type transformation, the discriminator bound, and
  the string-carrying-a-type failure. Everything quantitative in that paper is referred
  back here, so the two notes are complementary: this one holds the numbers, the no-seek
  argument, the whole-object I/O interface and the semantic type identity.
- Not covered anywhere: deleting random access as a design response to Rule 2;
  whole-object read/write as an interface property; type identity computed over documented
  semantics so that structurally identical types differ; and a signing operation scoped by
  type.
