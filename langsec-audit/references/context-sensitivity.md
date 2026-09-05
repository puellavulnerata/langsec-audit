# Context-sensitivity

Read this alongside `grammar-classification.md` during Step 2. Classification tells you
which rung a format sits on; this file is about the rung most real formats land on and
why it is where the bodies are.

## The informal tests

Formal-language vocabulary is not needed to run this check. Three questions, in
increasing order of usefulness. The first two are Highfill, Bratus and Patterson's; the
third is this skill's, and it is the one to reach for first:

1. **Do you need additional information to determine a field's value or meaning?** If
   yes, the format is context-dependent at that field.
2. **Does parsing require executing any conditional logic?** Simple: a field matches or
   it doesn't. Harder: it can match several different things. Complex: which one it
   matches depends on something read elsewhere. The third case is context-sensitivity.
3. **Can each element be validated on its own?** If validity depends on a relationship
   holding across a span of data, no element-local check is sufficient, and every
   element-local check in the code is therefore incomplete by construction.

The formal statement behind all three, from Sassaman, Patterson, Bratus, Locasto, and
Shubina's TR2011-709: any grammar in which the value of one element influences the
structure of another part of the string is at least context-sensitive. Length fields do
exactly that. HTTP's `Content-Length`, IPv4's IHL and total length, and every TLV wire
format qualify, which is why nearly every network protocol in service is
context-sensitive whether or not its designers noticed.

That does not make these formats unusable. It means the recognizer must be built and
audited as one for a context-sensitive language — attribute grammars, semantic
predicates, an explicit second pass — rather than as a loop with bounds checks, and it
means Step 5's differential hunt cannot be closed by argument.

## Length prefixes are not context-free, and that is not the problem

The reflex placement for a TLV or any length-prefixed format is "context-free, roughly."
It is wrong in a way worth knowing. Grosch, Koenig and Lucks (SPW 2017) proved by pumping
lemma that the language of well-formed netstrings — a decimal length, a separator, exactly
that many bytes, a terminator — is not context-free, and the proof generalizes to any
base, any digit ordering, and to count prefixes as well as byte lengths. Length prefixing
is not a decoration on a context-free format. It leaves the class.

The proof needs the length to be unbounded, and the authors say so: bound the field and
the language is finite, hence trivially context-free and possibly regular. That is not the
escape it looks like — `grammar-classification.md` sets out why a bound rarely lowers the
class *usefully* — and the same paper's own answer is that a bounded length-prefix format
is still better parsed as though the bound were not there, for the same reason nobody
builds a finite automaton for arithmetic expressions with at most N bracket pairs.

The useful part is what follows. The same paper shows these languages are recognized by a
finite automaton with a few **accumulators**: registers loaded with a value read from the
input, decremented once per byte consumed, and required to be zero at acceptance. Such a
recognizer makes one pass and carries only its counters, so the cost is the input length
plus the width of the accumulators — the paper proves no complexity bound itself, and note
that an unbounded accumulator makes the state space infinite, so "finite automaton" is
doing work only once the field width is fixed. So "context-sensitive" is not by itself a
verdict of intractability, and an audit that reports one should not go on to report that
the format is beyond recognition. The class these formats occupy is orthogonal to the
Chomsky ladder rather than above it: netstrings are counter-recognizable and not
context-free, matched mixed brackets are deterministic context-free and not
counter-recognizable, and aⁿbⁿ is both.

What this buys the audit is a shape to compare the code against. The correct recognizer
for a length-prefixed format is a counting automaton — one live counter per open
container, decremented as bytes are consumed, checked to be exactly zero at the close.
Code that computes `end = ptr + len` and compares pointers is implementing that automaton
in pointer arithmetic, which is where every bug in the class lives. Ask whether the
counter exists as a value or only as the difference between two pointers, and whether
anything checks it at the close rather than only at the open.

Three conditions the cheap recognizer depends on, each a concrete check:

- **The length field must be self-delimiting.** Fixed width, or terminated by a symbol
  outside the alphabet the length itself is written in. Otherwise the recognizer cannot
  know the length has ended without reading past it and backing up, and
  lookahead-with-backtrack is not the machine it was supposed to be. Netstrings fold the
  colon into the number for exactly this reason. The failure case is sharp: two adjacent
  variable-length numeric fields with no delimiter are *ambiguous*, since `123` reads as
  (1, 23) or as (12, 3) and both readings conform.
- **Alternatives must be tagged.** These languages are closed under concatenation but
  **not under union**, so the union of two formats that are each easy to recognize is not
  necessarily easy. A choice between two length-prefixed constructs that the reader
  resolves by trying one and backtracking has left the cheap class. The property to look
  for is that the alternation is decided before any length is read: MessagePack gives
  `str16`, `str32` and `array16` distinct leading type bytes, so one byte settles the
  branch. Grosch, Koenig and Lucks use exactly that construction to mark the edge of their
  own formalism — an array of either string type falls outside their calc-regular
  definition, which forbids union in a restricted production, and they name it as a case a
  relaxed definition ought to admit rather than as a defect in the format. So a tagged
  alternation is the shape to want even where the class result does not yet reach it. An
  alternation resolved by trial parsing, or by reading ahead past a length field to see
  which branch fits, is the finding.
- **Nesting is a separate power.** Unbounded nesting is not in the class — mixed brackets
  are the counterexample — so a format with both length prefixes and unbounded nesting
  needs a *stack* of counters, not a fixed set of them. Check that the implementation has
  one, that depth is bounded, and that the bound comes from the format rather than from
  whatever the C stack happened to survive during testing.

## The lineage, and what it sharpens

Three papers extend the calc-regular result above, and they are worth reading as one line
of work rather than three findings. Grosch, Koenig and Lucks proved netstrings
non-context-free and gave the accumulator automaton. Jakoby, Leuther and Lucks extend the
class to **calc-context-free**, which admits nesting the earlier definition could not.
Lucas, Liu, Anantharaman and Smith carry the same idea into parsing expression grammars as
**Calc-PEGs**, with a length primitive.

Five things sharpen the checks already in this file.

- **The nesting bound is checkable at the child's header**, before any of the child's
  content is consumed: the child's declared length plus the current position must fit
  inside the value the enclosing accumulator still holds. That converts the
  chain-of-comparisons argument above into a single test at a single point, which is what
  makes it greppable.
- **Both nesting checks are equalities, not inequalities.** At the close of a
  length-delimited region the remaining count must be *exactly* zero, and the child must
  consume *exactly* its declared length. Code that checks `<=` at either point accepts
  trailing bytes inside the region, and every layer above inherits a polyglot host. This
  is the counting-automaton shape and `parser-combinators.md`'s `all_consuming` check
  arriving at the same place from two directions.
- **Prefix-freeness is forced by online parsing**, which gives a differential you can look
  for: if a valid message is a proper prefix of another valid message, a reader that stops
  at the first complete parse and a reader that consumes what is available disagree about
  truncated input. That is a truncation differential and it needs no malformed byte.
- **Count-prefix and length-prefix are different machines.** A count of elements and a
  count of bytes are not interchangeable, and a format mixing them — protobuf does — needs
  both, with the accumulator for one unable to bound the other. Ask which one each field
  is.
- **The string-free subset is a diagnostic.** Strip a format's opaque byte strings and ask
  whether what remains is context-free. Bencode's is; ASN.1's and protobuf's are not, and
  that difference predicts how much of the recognizer can come from a grammar tool.

One caution, because it is easy to overstate and the papers do not: equivalence and
unambiguity of two calc-context-free specifications are **open questions**, not
established undecidable results. Say "not known to be decidable" rather than folding them
into the undecidability argument in `grammar-classification.md`.

Lucas and colleagues also name the two constructs their PEG extension does *not* reach —
`seek` and `repeat`, that is, offsets and count-driven repetition. That is why
offset-bearing formats stay hand-written even in codebases that generate everything else,
and it is the same boundary `verified-parsers.md` reports from the verification side.

## Contiguity: a two-item enumeration

Hardin and Slind's format descriptions carry a useful reduction. A wire format's
context-sensitivity, as far as a filter needs to model it, comes in exactly two shapes:
**an array whose length is a field read earlier**, and **a union whose branch is a guard
field read earlier**. Enumerating a format against those two is a fast first pass, and the
union case carries an obligation worth stating in a report — exactly one guard must be
true. A format permitting two true guards has an ambiguity no amount of care in the reader
fixes.

## The nesting bound is a chain

Where lengths nest, each length is bounded by the bytes remaining in its enclosing
container, and the outermost by the number of bytes actually received. That is a chain of
comparisons, one per level, all of which have to hold before any of them is used.
`8:3:abc,YZ,` is a well-formed netstring containing a netstring; `5:9999:,` is the attack,
an inner length exceeding its container. Heartbleed is the same shape one layer up: a
length inside a record, larger than the record carrying it.

The audit action is mechanical. Grep every site that reads a length and ask what upper
bound it was compared against. "The size of the buffer" is the common answer and the wrong
one, because it is a fact about the reader's memory rather than about the input's
structure. "The remaining count of the enclosing container" is right. A parser checking
only against the buffer accepts a nested length overhanging its parent whenever the parent
is not the outermost object, and everything downstream then reads one container's bytes as
another's.

Two notes against trusting a format's reputation. Netstrings were designed and advertised
as immune to this, and the claim holds for *unnested* netstrings only — the moment nesting
is permitted, bounds checking is back and nobody re-read the advertisement. And the same
paper observes that the sample implementation in Bernstein's own netstrings note fails to
reject leading zeros in the length, so the format's canonical-encoding requirement is
absent from the code most implementers copied. A security argument can be sound about a
design and false about every implementation of it, including the designer's.

## Non-local length-value fields

The recurring shape is a length or count in one place governing bytes somewhere else.
The langsec talks call this the graveyard of empires, and the tombstones are familiar:
OpenSSH 3.3's pre-auth challenge-response overflow (2002), OpenBSD's remote ICMPv6
kernel overflow (2007), and DNP3 more or less throughout.

Concrete questions when the audit finds one:

- **How much does the code allocate before it knows how much it needs?** A count field
  read and multiplied before validation is the OpenSSH 3.3 shape: read a count, allocate
  from it, loop reading that many items — with the trailing-bytes check sitting *after*
  the loop. The check existed. It ran too late to matter, which is a Rule 2 violation
  that no amount of correct arithmetic would have saved.
- **Is the length in units the reader agrees with?** Bytes, elements, words, before or
  after decompression, including or excluding the header.
- **Does the length survive a transformation?** BIND 8.2's NXT overflow came from DNS
  name compression: a name can only be checked *after* expansion against offsets into
  earlier parts of the packet, and the expanded length then has to be consistent with
  the buffer that receives it. Two lengths, one before expansion and one after, and a
  subtraction between them.
- **Is the length itself a reference?** A PDF stream's `/Length` may be an integer or an
  indirect reference to another object — `<< /Length 6 0 R >>` — so reading one object
  can require reading a second one first. At that point it is not a length field; it is
  an edge in a graph. The next section is about what lives in graphs.

## Reference cycles

Once one element's parse depends on another element named by ID or offset, the input is a
directed graph and the parse is a traversal of it. Ask the question nobody asks of a
specification: **does anything require that graph to be acyclic?** The answer is almost
always no, because acyclicity was so obviously intended that nobody wrote it down.

Bogk and Schöpl found the three cheapest cycles in PDF by trying and failing to prove
their parser terminated. All three are legal under ISO 32000-1 (7.3.8.2, 7.3.10, 7.5.8):

- an object whose `/Length` is an indirect reference to itself;
- two objects whose `/Length` fields reference each other;
- two cross-reference tables whose `/Prev` fields point at each other — the mechanism that
  exists so that incremental updates can chain back to older tables.

One file containing all three hung every PDF reader they tested in 2014 — a footnote in
their own report adds that some, Acrobat Reader among them, have since been fixed, so
treat the result as a statement about what the format permits rather than as a current
survey of readers. Note what that is not: not a memory-safety bug, not a violation of the
specification, and not something a mutational fuzzer working from valid files is likely to
reach, since the construct is structurally well-formed and semantically empty. The format
admits a document with no meaning, and the only reason that is a hang rather than a
misparse is that there is nothing to misparse it into.

Check for the same shape in any format with in-stream references: symlink loops in
archives, XML external entities and `xsd:include`, JSON Schema `$ref`, ZIP entries whose
extra fields point back into the central directory, DWARF DIE cross-references, ELF
sections describing each other, protobuf `Any` nesting a message that contains it.
`zip-format.md`, `xml-format.md` and `pdf-format.md` have the format-specific versions,
and `trust-chains.md` has the general treatment of graphs built out of offsets and
indexes.

The fix is memoising the traversal: hold the set of offsets or IDs with a parse in
progress, and fail on re-entry. It is a dozen lines, and two things about it belong in a
report. It changes the accepted language, so it is a specification change wearing an
implementation patch's clothes and should be written down as one. And it is expensive to
*justify* rather than to write — the correctness proof for that mechanism, over a subset
of PDF, ran to 500 lines — which is why in practice it gets added per-structure by whoever
hit a particular hang rather than once for the whole object graph. Grep for a visited-set
in one traversal and its absence in the neighbouring ones.

## "Offset" is not one word

From the OpenBSD mbuf analysis, and worth making a standing check: when a codebase says
offset, does it mean a position in the packet or a position in the buffer? These
coincide exactly when one packet is one buffer. Under fragmentation, chained buffers,
scatter-gather I/O, or any copy that moves data, they do not, and a function that takes
an offset from a caller using the other convention is a bug that reads as correct in
both files.

Grep for offset-taking functions on the input path and check each caller against each
callee's meaning. Note also the OpenBSD mechanism itself: packets held in chains of
buffers, headers parsed into memory one at a time, buffers copied and modified in place
depending on what earlier buffers in the chain contained. That is context-sensitivity
implemented as mutation, which is the hardest variety to audit.

## Anti-patterns to name in the report

- **Speculative parsing with rollback.** Parsing forward until the packet "makes sense"
  and discarding allocations if it doesn't. Every step before the decision is processing
  before recognition, and the rollback path is a weird-machine entrance (see
  `weird-machines.md`).
- **Element-local checks defending a non-local invariant.** A bounds check on each field
  cannot establish that the fields sum correctly. If the report finds a dense collection
  of local checks and no place where the global relationship is verified, say that.
- **Type-and-variation dispatch.** A field naming a type and another naming a variation,
  together selecting how to read what follows, is the Interpreter pattern embedded in
  the wire format. Treat it as such and go to `weird-machines.md`.

## Design guidance to recommend

- Make elements validatable on their own wherever the domain allows it.
- Avoid requiring validation of relationships that span multiple elements.
- Where a relationship is unavoidable, verify it in one place, in the recognizer, before
  anything downstream sees any part of the input.

The blunt version from the shotgun-parser talk is worth keeping in mind while auditing:
the more context you need, the worse your position. Format complexity is not a neutral
design choice; it is a commitment to a class of bug that testing does not eliminate.

## Sources

- A. Jakoby, J. Leuther, S. Lucks. Formal Language Theory for Practical Security —
  Extended Abstract. LangSec / IEEE SPW 2021 — calc-context-free languages, the
  header-time nesting check, both nesting conditions as equalities, prefix-freeness forced
  by online parsing, the count-prefix versus length-prefix distinction, and the
  string-free subset as a diagnostic. Equivalence and unambiguity there are open, not
  decided.
- Z. S. Lucas, J. Y. Liu, P. Anantharaman, S. W. Smith. Research Report: Parsing PEGs with
  Length Fields in Software and Hardware. LangSec / IEEE SPW 2021 — Calc-PEGs, the
  three-part decomposition of a length-prefixed field, and `seek` and `repeat` named as
  the constructs the extension does not reach.
- D. S. Hardin. Formal Synthesis of Filter Components for Use in Security-Enhancing
  Architectural Transformations. LangSec / IEEE SPW 2021 — contiguity types as a two-item
  enumeration of a wire format's context-sensitivity, and the exactly-one-guard-true
  obligation on unions.

- N. M. Grosch, J. Koenig, S. Lucks. Taming the Length Field in Binary Data: Calc-Regular
  Languages. LangSec / IEEE SPW 2017 — the pumping-lemma proof that netstrings are not
  context-free, the accumulator automaton that recognizes them, the finiteness of any
  bounded-length variant, the three conditions that keep the cheap recognizer available,
  non-closure under union, and the leading-zeros defect in the canonical netstrings
  implementation.
- S. Bratus, M. L. Patterson. Shotgun Parsers in the Cross-Hairs. BruCON 2012 — the BIND
  8.2 NXT case, the OpenBSD mbuf analysis, and "the more context you need, the worse your
  position."
- A. Bogk, M. Schöpl. The Pitfalls of Protocol Design: Attempting to Write a Formally
  Verified PDF Parser. LangSec / IEEE SPW 2014 — the three cheapest reference cycles in
  PDF, found by failing to prove termination, and the 500-line cost of proving the
  visited-set fix correct.
- D. Highfill, S. Bratus, M. Patterson. Taken Out of Context: Language Theoretic Security
  & Potential Applications for ICS. S4x14, 2013 — the first two informal
  context-dependency tests, and the length-value graveyard of empires. The third test,
  element-local validity, is this skill's own.
- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — that a grammar in
  which one element's value influences another part of the string is at least
  context-sensitive.
- ISO 32000-1:2008 — clauses 7.3.8.2, 7.3.10 and 7.5.8, under which all three PDF
  reference cycles are legal.
