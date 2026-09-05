# Trust chains: formats that tell the parser where to look

Read this during Step 1 whenever an artifact contains offsets, an index, a directory, or a
table of contents — ZIP's central directory, PDF's cross-reference tables, ELF and Mach-O
section and program headers, DWARF's abbreviation and line-number tables, TIFF and EXIF
IFD chains, ISOBMFF sample and chunk-offset boxes, ICC tag tables, glTF buffer views,
filesystem images, database pages, firmware images with a partition table. The property
they share is that **part of the input is a program for the parser**: it does not carry
content, it carries instructions about where content is and how to read it.

`differentials.md` has the composition version of this — a signature and the object it
signs whose locations are computed from container metadata, so verification depends on
every component agreeing about that metadata. This file is about the single
implementation: what the shape does to Rule 2, and how to audit it.

## The chain is not a stack

Step 1 tells you to expect parsers all the way down, and the usual picture is vertical:
framing wraps transport wraps an application unit, each layer handing a payload up. An
index makes a different picture. Stage *n* produces the offsets, lengths, and type tags
that stage *n+1* uses to decide where to start, how far to read, and which parser to call.
The stages form a chain, and the direction of the dependency is not containment but
*aiming*.

The consequence is the sentence to put in a report: **a mis-aimed parse does not produce a
malformed element for validation to catch; it produces a well-formed element the document
does not contain.** Per-element checks — every field type-checked, every length compared
against the buffer, every required key present — are all satisfied by the bytes at the
wrong offset, because "the bytes at the wrong offset" is just some other structure that
happens to be there, or attacker-supplied data chosen to be there. No amount of validation
downstream of a bad index recovers anything, and a report that recommends more per-element
validation against an unvalidated index has not understood the bug.

Rule 2 therefore applies with an ordering: recognition of the index must complete before
anything is aimed by it. The parts of that recognition that get skipped are consistent
across formats.

- **Are index entries checked against each other, or only individually?** Entries that
  overlap, entries that nest improperly, entries whose extents run past the enclosing
  container, entries pointing before the container's start. An entry can be individually
  plausible and jointly impossible.
- **Do two entries point at the same bytes?** Aliasing is legal in some formats — ICC
  permits tag element data to be shared between tags — and where it is legal, one region
  is parsed under two different types by design. Reading that as a type confusion the
  format authorized is this skill's gloss, not Tullsen, Harris and Wyatt's, who report the
  sharing and the unenforced alignment rules without naming it so. Where aliasing is not
  legal, nobody checks.
- **What is the offset relative to?** The physical file, the container's first byte, the
  header, a section, the current record. `context-sensitivity.md` has the general
  treatment; the point here is that the base is itself computed by an earlier stage, so an
  error in the base moves every entry at once and each one still looks fine.
- **Is the index reachable from more than one place?** Chained indexes — PDF's `/Prev`,
  TIFF's next-IFD pointer, linked extent lists, log-structured formats — are graphs, and
  cycle detection is a visited set of *offsets*, not of parsed objects.
- **Is the index authenticated by whatever authenticates the content?** Usually not, and
  the index is the part that decides what the content is.

## Two implementation shapes, and why the choice is auditable

Codebases parsing indexed formats fall into two shapes, and naming which one you have is
usually worth more than any individual finding.

**On-demand.** A `get(id)` or `deref(offset)` function that looks up the index entry,
seeks, parses, caches the result, and returns it — mutually recursive with the element
parser, because parsing an element can require resolving a reference. It is lazy, it reads
only what is needed, and it is what most production readers do. Its costs are structural:
there is no moment at which the reference structure is known and fixed, termination
depends on an ad-hoc loop detector rather than on any property of the input, and *which
elements get parsed at all* depends on traversal order — so two readers of the same file
examine different subsets of it and notice different malformations.

**Staged.** A sequence of passes, each a map over a key set the previous pass produced:
recognize the index, merge or resolve it into a single map, then parse elements, then
decode what needed decoding, then resolve cross-element references. Each pass terminates
without general recursion, each is parallelizable, and at any point you can say exactly
which bytes have been read and which have not.

Recommend the staged shape on those grounds rather than on purity, because they are the
grounds a maintainer accepts: it terminates by construction, it makes coverage measurable,
and it turns "did we validate the index" into a question with a yes-or-no answer. The
honest cost is that it reads more of the file than a lazy reader does and it is less able
to tolerate garbage in parts of the artifact nobody asked for — which is a policy change
worth stating, since it is exactly the change from parser to recognizer.

## Locating the index is itself a parse

Indexes commonly live at the end, because writers do not know the offsets until they have
written the content. Finding them therefore means scanning backwards for a marker — ZIP's
end-of-central-directory signature, PDF's `startxref` — and every backward scan has three
parameters nobody standardizes:

- **How far back it searches.** A bounded window is folklore inherited from an early
  implementation; a reader that searches further accepts artifacts another rejects, and
  that is a reproducible differential generated by a constant in someone's source file.
  Find the constant and record it as part of the accepted language.
- **Which match wins** when the marker appears more than once — first found, last found,
  or the first that parses. Markers can occur inside content, inside comments, and inside
  a planted second index.
- **What follows the match.** A trailing comment field of arbitrary length, permitted by
  the format, means the marker is not the end of anything.

Backwards parsing is also the construct grammar formalisms do not express. A
data-definition language has to add an explicit primitive to describe it: Parsley supplies
`scan` and `scanR` — forward and reverse scanning, with no seek at all — and flags uses of
them as polyglot-enabling (`parser-combinators.md`). That is one DDL's design rather than
a survey of the field, so check what the tool in front of you actually offers. In
hand-written code the same construct is a `memchr`, `strstr`, or reverse regex used to
*locate structure* rather than to bound a delimited field; grep for it, and for each hit
ask the three questions above.

## Random access commits effects early

There is a Rule 2 argument against `seek` that the rest of this file's machinery does not
make, and it is worth having because it explains why the staged preference is not merely
tidiness.

Petullo, Fei, Solworth and Gavlin removed `seek` from their operating system's interface
deliberately. The reasoning: a parse that jumps to offsets processes earlier well-formed
objects, and commits whatever effects that processing has, *before* reaching the later
object that turns out to be invalid. Full recognition before processing is unavailable by
construction, not by oversight. Their alternative is whole-object read and write as an
interface property, so a partial object is not a thing the interface can produce.

The audit question is narrow: for each offset-driven parse, what has already happened by
the time a later offset fails — allocation, object construction, a cache write, a log
line, a downstream notification? That list is the cost of random access, and SKILL.md Step
3's streaming caveat is the same argument for sequential data.

## Coverage: the bytes nobody parses

A format whose elements are found through an index has no requirement that the index cover
the file. The unparsed remainder — *cavities* — is space with no semantic interpretation
and no reader, which is precisely what a second format's structures need, and where
naively loaded content sits unexamined. Unreferenced elements, freed elements, and data
before the container's declared start are all cavities. This is `format-design.md`'s
"ignorable space is carrying capacity" in its most literal form: here the space is not
ignorable by design, it is ignorable because nothing ever looks at it.

The audit action is a measurement, and it is cheap. Have the parser record the byte
intervals it actually consumed, union them, and difference against the file length. Report
three numbers as properties of every artifact the system accepts: **covered fraction,
cavity count, largest cavity.** That triple is this skill's construction; what Tullsen,
Harris and Wyatt establish is that the values their stage 4.2 already computes are enough
to derive cavities at all. Overlap between intervals is the second output of the same
instrumentation and answers the aliasing question above. Where the code cannot produce
these numbers, that itself is the finding — a parser that cannot say what it read cannot
support any claim about what an artifact contains.

This generalizes past security triage. Coverage is the honest measure of how much of a
format an implementation actually implements, and a low covered fraction on ordinary files
means most of the artifact is arriving unexamined at whatever comes next.

## Recovery is a second dialect

Readers of indexed formats do not fail when the index is unusable; they rebuild it, by
scanning the whole artifact for things that look like elements. This behaviour is almost
never specified — PDF's cross-reference reconstruction is not defined by ISO 32000 at all
— so each implementation's recovery is its own language, and it is entered **exactly on
the inputs that already failed the primary parse**, which is to say on inputs an attacker
chose.

Three things to establish, in this order. Does a recovery path exist, under any of the
names in the repair vocabulary (`differentials.md` has the grep). Which components take it
— a verifier that gives up where a consumer repairs is a filter with a documented bypass.
And does recovery produce a result the rest of the system cannot distinguish from a clean
parse; where it does, recommend that it produce a differently-typed or differently-flagged
result that security-relevant consumers refuse, rather than that recovery be deleted,
which no maintainer will accept.

## The last stage is a graph validator

When elements reference each other by index or ID, the parse result is a directed graph,
and the properties that make it a *valid* artifact are properties of the graph. They
cannot be checked while parsing, because at the moment a reference is parsed its referent
generally has not been. So they are checked afterwards, by someone, or not at all — and
"not at all" is the common case, because the syntax parser looks complete and nothing
announces the missing stage.

Four rule shapes cover most of what specifications require of an object graph, in PDF,
ELF, DWARF, protobuf's `Any`, JSON Schema, and every scene or document format:

- **Required fields present** for the element's declared type.
- **Referent type permitted** for the field the reference appears in — the type of the
  thing pointed at, not of the pointer.
- **Value constraints** on the field itself: ranges, enumerations, lengths, mutual
  exclusion.
- **Acyclicity where the format requires it**, on the specific edge sets that require it.
  `context-sensitivity.md` has why nobody writes this rule down and what it costs to
  enforce.

Locate the code performing each and name it in the report. Where the rules exist in a
machine-readable model of the format, generate the checks from the model rather than
writing them (`grammar-inference.md`); mechanically generated checks over a corpus
reliably turn up violations nobody seeded, because artifacts with defects of this kind
still open and still render, so nothing else finds them. Report a missing graph-validation
stage as a Rule 2 finding at artifact level: a type-correct graph is part of recognizing
the input, and deferring it to consumers means every consumer re-checks or none does.

## When on-demand parsing is the requirement

The preference for staged passes above is the right default and it is not always
available. Tullsen, Cowger, Dodds and Wyatt make the counter-case: for a random-access
format an application often *needs* to answer a question about one object without parsing
the whole artifact — rendering page 400 of a thousand-page document, or reading one
profile out of a container — and a design that forbids it is a design nobody ships.

What makes on-demand parsing defensible, and what to check for:

- **Explicit regions rather than a seek cursor.** The unit of parsing is a named byte
  range with a declared extent, not a position a parser moves to. A seek says where to
  start and nothing about where to stop; a region says both, which is what lets overlap
  and coverage be computed at all.
- **Order-independence stated as a property.** If the result of parsing depends on the
  order demands arrive in, the parser has state the format did not describe. Ask whether
  the demands commute, and treat the answer as a proof obligation rather than a habit.
- **A lax and a checked accessor, with the equivalence condition written down.** Real
  systems have both; the defensible version names the condition under which the fast one
  is allowed to stand in for the slow one, so the condition can be checked rather than
  assumed.

The sharp consequence, and the one to carry into a report: **a demand function is a
differential by construction.** It answers a question about an artifact that the full
parse would answer too, by a different route, and nothing makes the two agree. Every
on-demand accessor is a second parser in the sense of `second-parsers.md`, and belongs in
Step 5's inventory alongside the ones that look like parsers.

## The graph validator has a cost, and a fifth rule shape

The recommendation to add an explicit graph-validation stage has, until now, carried no
bound. Kumar, Harris and Tan supply one: `O(s + nD + n^q + e^q)` over specification size,
node and edge counts and the quantifier depth of the property, with graph construction
dominating in practice and the `n^q` term near-optimal. That is what makes the
recommendation costable — the expensive properties are the deeply quantified ones, and the
audit can ask which ones a project actually needs.

Their fifth rule shape is one this file's four do not cover, and both obvious
implementations of it are wrong. A **required-and-inheritable** field is required on an
object *or* on one of its ancestors. Checking it locally rejects legal documents; checking
it as merely optional accepts illegal ones. The correct check propagates down the ancestor
chain, which means it cannot be done at all until the graph exists — the same argument
this file makes for the validation stage, arriving from the rule side.

One further generalization worth taking: they reframe a PDF certification defence as an
**ordering property over incremental updates** rather than a property of any single
object. That shape applies to any append-only update log — which update may follow which,
and what a later entry is permitted to change — and it is a session language over the
artifact's history rather than over a connection (`session-languages.md`).

Their evidence is thin and the note should travel: nine hand-written properties, no corpus
run, and no detection rate.

## What to recommend

- **Validate the index as a unit before using any entry from it** — extents in bounds and
  non-overlapping, base offsets resolved once, chain length bounded, cycles refused.
- **One parse, one result object, handed to every consumer.** No component re-opens the
  artifact; re-opening is how the verifier and the user end up looking at different
  documents.
- **Prefer staged passes to on-demand dereferencing** on the input path, and keep laziness
  for paths where nothing security-relevant depends on completeness.
- **Instrument coverage** and treat covered fraction, cavity count, and overlap as
  reportable properties.
- **Segregate recovery** behind a different type or a flag consumers must handle.
- **Add the graph-validation stage explicitly**, generated from a model of the format
  where one exists.

## Sources

- M. Tullsen, S. Cowger, M. Dodds, P. Wyatt. Research Report: An Optim(l) Approach to
  Parsing Random-Access Formats. LangSec / IEEE SPW 2024 — on-demand parsing as an
  application requirement, explicit regions against a seek cursor, order-independence via
  commutativity, the lax/checked accessor pair, and a demand function as a differential by
  construction.
- A. Kumar, B. Harris, G. Tan. DISV: Domain Independent Semantic Validation of Data Files.
  LangSec / IEEE SPW 2023 — the cost model for a graph-validation stage, the
  required-and-inheritable rule shape that both obvious implementations get wrong, and
  certification reframed as an ordering property over incremental updates. Nine
  hand-written properties, no corpus run, no detection rate.
- W. M. Petullo, W. Fei, J. A. Solworth, P. Gavlin. Ethos' Deeply Integrated Distributed
  Types. LangSec / IEEE SPW 2014 — `seek` removed on purpose, because random access
  commits effects on earlier objects before a later one is found invalid, and whole-object
  read and write as the interface property that replaces it.
- T. Ramananandro. EverParse: Secure Binary Data Parsers for Everyone. LangSec / IEEE SPW
  2023 (keynote) — offsets within data named among the constructs generated verified
  recognizers do not currently support, which is what makes "the state of the art does not
  reach this format" citable here. See `verified-parsers.md`.

- M. Tullsen, W. Harris, P. Wyatt. Research Report: Strengthening Weak Links in the PDF
  Trust Chain. LangSec / IEEE SPW 2022 — the trust-chain framing, the
  staged-versus-dynamic comparison, the observation that *potentially* any format relying
  on file offsets *may* have one, argued there over two formats, the unstandardised
  parameters of a backward scan and the Adobe implementation note behind the 1024-byte
  header window, the stage-4.2 values from which cavities can be computed, ICC tag-data
  sharing with its unenforced alignment rules, and recovery as a second dialect entered on
  inputs an attacker chose. The three-number cavity report and the type-confusion framing
  are this skill's.
- L. W. Li, G. Eakman, E. J. M. Garcia, S. Atman. Accessible Formal Methods for Verified
  Parser Development. LangSec / IEEE SPW 2021 — the four rule shapes for validating an
  object graph.
- P. Wyatt. Work in Progress: Demystifying PDF Through a Machine-Readable Definition.
  LangSec / IEEE SPW 2021 — that checks generated from a model of the format turn up
  graph violations nobody seeded, because artifacts carrying them still open and render.
- P. Mundkur, L. Briesemeister, N. Shankar, P. Anantharaman, S. Ali, Z. Lucas, S. Smith.
  Research Report: The Parsley Data Format Definition Language. LangSec / IEEE SPW 2020 —
  the seek-or-scan primitive a data-definition language has to add to express backwards
  parsing, and its compiler flagging that primitive as polyglot-enabling.
