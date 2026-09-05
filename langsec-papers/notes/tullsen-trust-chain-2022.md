# tullsen-trust-chain-2022

## What it is

Tullsen and Harris (Galois) with Wyatt (PDF Association), LangSec / IEEE SPW 2022, funded
under DARPA SafeDocs (HR001119C0073, HR001119C0079). A case study in formalizing the part
of PDF parsing that happens *before* there is a document object model to check anything
against: locating the header and trailer, parsing each cross-reference section, merging
the incremental updates into one cross-reference map, and turning that map into an object
map. The specification is executable Haskell — monadic parsers over a state consisting of
the file and a mutable read location, with an explicit seek primitive — structured as a
"well-founded sequence of staged computations over semantic values" rather than one
recursive dereference loop. The paper's arguments are (1) that pre-DOM processing cannot
be given a context-free definition and has been under-studied relative to DOM-level
attacks; (2) that a staged formulation is preferable to the dynamic one production readers
actually use, on termination and coverage grounds; and (3) that the shape recurs in any
format built on file offsets, with ICC colour profiles as the second worked example.
Producing the definition raised eight issues against ISO 32000, listed in Table I.

## Claims and figures

**The trust chain, six stages (Sec. III-A, Fig. 5).** Stage 1: find and parse the header
and the trailer, yielding the version and the offset of the last cross-reference section.
Stage 2: find and parse each cross-reference section / incremental update. Stage 3:
compute the XRef map of the final document by accounting for each update's edits. Stage 4:
transform the XRef map into an object map, in three substages that each parse the file —
4.1 parse uncompressed objects, 4.2 decode stream bytes and pre-process object streams,
4.3 resolve Type 2 references into object streams. Stage 5: validate the candidate DOM
semantically. Stage 6: render. Stages 1–4 are "pre-DOM" and are the paper's subject. The
chain property is stated plainly: "a flaw in one layer of the trust chain causes every
higher layer to be untrustworthy," and "the integrity of the DOM cannot be verified
independently of verifying all earlier stages."

**Locating the file and the trailer (Sec. III-B, IV-C).** `%PDF-x.y` need not be at offset
zero — preamble bytes such as an HTTP header, HTML or XML are common — and every file
offset in a PDF is measured from the `%` of the header, not from the start of the physical
file. The trailer is found by seeking to end-of-file, locating `%%EOF`, parsing
*backwards* for the **last** `startxref`, and reading the ASCII decimal after it. Two
magic numbers appear in the specification with different provenance: 1024, the window in
which the header is sought, which "is not in the ISO standard, but comes from an earlier
Adobe implementation note and many years of legacy," and 5000, the distance back from EOF,
which "stems from an acknowledgment that implementations often just seek to n bytes from
the end of the file (e.g, 5000) and search forwards from there: caveat, they need to
return the last found startxref, not the first found." Backwards parsing "is unnatural for
data definition languages as well as many programming languages; this is a proven source
of parser differentials," and the paper cites CVE-2022-25641 with the PDF Association's
`dual-startxref.pdf` test file.

**The two cross-reference dialects (Sec. II-A).** Conventional tables: `xref` keyword,
subsection lines of two ASCII integers, then one fixed 20-byte line per object — ten ASCII
digits of byte offset, space, five digits of generation number, space, `n` or `f`, then an
end-of-line sequence sized to make the entry exactly 20 bytes. Cross-reference sections
are "the only section in PDF where comments are expressly prohibited." Cross-reference
streams (PDF 1.5) replace the table with a stream object, are usually compressed, and move
the trailer dictionary's key/value pairs into the stream extent dictionary — so the
pre-DOM parser has to "trust" that dictionary before it has a DOM. Object streams hold
indirect objects inside a compressible stream keyed by object number and in-stream byte
offset; if object streams are used, cross-reference streams must be too. Hybrid-reference
files carry both dialects "to support parsers unaware of PDF 1.5"; the paper does not
address them and cites its own ISO issue arguing they should be deprecated.

**Linearization (Sec. II-A).** Must occur within the first 1024 bytes; is invalidated by
any incremental update, "and must therefore be checked and ignored"; and because not all
parsers support it, "it is a known form of 'parser differential by design.'" The paper's
implementation safely ignores it.

**Incremental updates (Sec. II-A, III-B, IV-D, IV-E).** Unlimited in number and type;
later updates may undo earlier ones by restoring freed objects; object numbers need not be
sequential and skipped numbers are assumed free, "although the standard does not state
this explicitly." Each update's trailer must duplicate all previous keys; `/Size` "must be
one greater than the largest object number allocated," and objects numbered above it "are
defined to be the special PDF null object" — but "it is not completely clear from the
standard when we apply the 'greater than Size' bound," which is one of the eight ISO
issues. Updates are chained backwards by `/Prev`. The specification's
`parseAllIncUpdates'` carries an `IntSet` of **offsets** already visited and errors on
"recursive incremental updates"; the paper says much of that function "is dedicated to
ensuring that potential loops in the Prev offsets do not cause the definition to lose
well-foundedness."

**Merge order is a choice with consequences (Sec. IV-E).** "We've observed implementations
processing the updates from last to first and well as first to last. Either could work,
but we choose to process from last to first because it can be a lazier (and more
efficient) approach that could do less parsing of xref entries." `mergeUpdate` parses
("thaws") only the entries whose object IDs are not already in the accumulated map. The
paper lists further `validate` checks the stage *could* carry and its specification does
not: prohibit double frees, updates of non-free objects, updates that do not increment the
generation number, frees of non-existent object IDs, and offsets in an update that point
outside that update's own body region. "Given that some of the properties may be
indicators of shadow attacks or PDFs that are otherwise suspicious, Stage 3 is thus
critically important as a stage for security validation."

**`/Length` must be resolvable at top level (Sec. IV-F).** Stage 4.1 cannot finish parsing
streams, because a stream's `/Length` may be an indirect reference to an integer. Stage
4.2 resolves it: "If a claimed reference to an integer is not bound in the DOM, then the
document is not a valid PDF: all indirect values bound to `Length` keys must be at the
document's top level." The dynamic implementation "would for instance allow a `Length` to
be stored in an `ObjStm` stream as long as an infinite loop wasn't detected" — a concrete,
named differential between the two shapes.

**Cavities (Sec. II-B).** "In some, but not all, cases the end of an object can be known a
priori, but in the most common case of conventional cross-reference tables, only forward
parsing can determine the end of an object. This gives rise to a phenomena we call
cavities where not every byte in a PDF file is parsed. Such cavities can be used to hold
data in an alternate format giving rise to polyglots, or potentially to hold shellcode
that might be naïvely loaded into memory." Cross-reference streams, by contrast, do
pre-determine object ends. Sec. IV-F notes that stage 4.2's output "are sufficient for
computing document cavities," and Sec. II-C adds the other places arbitrary data rides:
"in comments or strings, in freed or unreferenced objects."

**Writer requirements nobody checks (Sec. II-B).** "some explicit pre-DOM requirements in
the PDF standard refer to bytes before a given byte offset and that parsers are highly
unlikely to check. Our investigations reveal that these requirements are effectively
'writer requirements' (unparsers) to support better file reconstruction and recovery in
the event of later data corruption. However if these requirements are never checked or
enforced then it is possible to use them as attack vectors."

**Reconstruction (Sec. II-B).** On failure, "PDF parsers will typically silently attempt
to recover by reconstructing the cross-reference table information. This is not defined by
the PDF file format standard so ad-hoc algorithms are used. Typical reconstruction
algorithms parse from the start of a PDF file, searching for indirect PDF objects (`x y
obj ... endobj`) at the start of lines. This can clearly result in ambiguous
reconstruction of a PDF DOM and is highly likely to lead to parser differentials."

**Permissive features observed in open-source PDF parsers (Sec. II-C).** Five, listed
without counts: 19- and 21-byte cross-reference entries accepted in place of the required
20, "due to additional white space or incorrect line endings"; errors in byte offsets to
indirect objects and to objects inside object streams; errors in `startxref` offsets;
incorrect trailer data such as `/Size`, "inducing implementation-dependent decisions"; and
"terminating pre-DOM processing prematurely (i.e. not processing all incremental updates
and being susceptible to Shadow Attacks)."

**Parser is not validator (Sec. III-C, Figs. 6–7).** A validator produces a DOM only for a
valid file and must fail otherwise; a parser must "efficiently, construct the correct DOM
when a valid PDF" and "is willing, if not happy, to accept files beyond the pale of PDF."
"Creating an implementation that perfectly matches the PDF specification is not
particularly useful and would only parse a small fraction of extant PDF files." Each tool
accepts a different cloud of files, for four listed reasons: format redundancies allowing
different choices, non-uniform reading of the standard, different traversal and evaluation
of implicit data structures, and different tolerance of "minor" errors and recovery. The
paper's resolution is one artifact for both roles: the specification is written as lazy as
possible and carries a separate `validate` combinator marking semantic checks "not
necessary to create the DOM but which could detect invalid or inconsistent PDFs."

**Staged (S) versus dynamic (D) (Sec. V-A, Fig. 9).** D merges stages 2–4 into one
imperative algorithm with mutually recursive `deref()` and `parseObject()` over entry
types that "mutate progressively from unparsed/unknown to fully evaluated," and
"implementing `infiniteLoopDetected()` is non-trivial." "In our experience, PDF tools
generally have structure more similar to D than S." D is not equivalent to S: "D
potentially reads less of the input file and accepts more input files. it is naturally
'lax'." S is preferred for two primary reasons — it corresponds to the standard and does
so obviously, and "it does not use general recursion, so it is obvious that S algorithm
terminates on all inputs" — and four secondary ones: conceptual comprehensibility, the
non-obvious fact that stages 2–4 can keep each object identifier's evaluation state
consistent across passes, "We know exactly what is and isn't parsed, regardless of the
order in which one traverses the xref," and "It is intrinsically parallelizable due to the
extensive use of map-like combinators." The honest cost is stated too: D "is nicely lazy
if the PDF tool doesn't need to deref every object identifier, even more lazy than S."

**Signatures break the staging (Sec. V-B).** "Digital signatures are just a special case
of an incremental update, and thus any PDF reader will inherently support and process them
as any other incremental update." Validating one "entails identifying at which iteration
of the PDF document the digital signature was applied and then validating the digital
signature in the context of that specific DOM and the objects that were in effect at that
instance in time. This means that later incremental updates must be excluded from that
processing. But this method completely breaks the incremental update abstraction. As we
discussed, stages 2 and 3 handle all the incremental update processing and then the
information is gone as it is unneeded by subsequent stages. This was a reasonable design
decision until 'incremental updates' were unadvisedly repurposed for signatures." A reader
supporting signed PDFs "will need to keep track of the contents of the DOM at each
signature." Adding that "is non-trivial but feasible within the S approach, but it is
unclear to what extent it could be defined within the D approach."

**The DOM is a graph and is deliberately cyclic (Sec. II-B).** "Each PDF object is a
vertex and indirect references between objects form the directed edges. It is specifically
not acyclic as PDF formally defines concepts such as parent references to pages and other
objects. This is different to most XML-based file formats because XML naturally forces
hierarchical relationships via nesting of tags." Also: "The PDF standard defines very few
explicit data integrity relationships for pre-DOM parsing."

**Version cannot be known until after the DOM (Sec. IV-F, IV-G).** The Catalog dictionary
carrying the optional `/Version` key may itself live in an object stream, "so in general
the intended version of the document cannot be determined until this point; it is arguably
unclear if this was intended when defining the PDF standard." The consequence is that
version-dependent checks over stages 1–4 — for instance, that object streams are not used
in a PDF 1.4 or earlier file — cannot be made without threading more information through.

**Attack classes from pre-DOM (Sec. II-C).** Supply-chain attacks generalizing shadow
attacks — a document manipulated so the malicious content activates only later in a
workflow, "possibly after a digital signature is applied or an official approval step."
Parser differentials, which the paper's own formalization "has directly exposed … between
practical PDF parsers." Polyglots, dangerous "in any system or workflow which relies on
different parsers at different stages" — the firewall that scans for type X while later
software reads type Y. And denial of service, called out as newly expensive because of
cloud PDF processing: compression bombs, "cycles in object references, and handling of
semantic errors (invalid stream extent dictionaries) during pre-DOM processing."

**ICC as the second case (Sec. V-D, Fig. 10).** A 128-byte header, then a tag table: a
4-byte tag count followed by one 12-byte record per tag, each record being the tag
signature, a file offset to the tag element data, and that data's size in bytes. Tag
element data may be reused, "so multiple tags in the Tag Table can refer to the same file
location," and tags must start on 4-byte boundaries, "which means that up to 3 bytes of
padding may be required between Tag element data segments." "However when multiple ICC
parser implementations were tested, many of these file structure requirements were not
being enforced allowing the authors to create fully functional ICC/PDF polyglots without
detection." ICC profiles embed in PDF, JPEG, TIFF and others, and are used standalone by
operating systems and devices. The general claim: "Potentially any file format that
supports random access or relies on file offsets may have a Trust Chain."

**Eight ISO issues raised and acknowledged (Table I).** Mandated indirect reference
requirements not enforced; hybrid-reference PDFs should be deprecated; DSS/DTS incremental
update clarification; explicit file requirements for incremental updates on signed files;
`/XRefStm` description confusing or wrong; xref sub-section line syntax clarification;
`ObjStm` `/Extends` semantics unclear or insufficient; trailer `/Size` described
inaccurately or ambiguously. "several of them have already been addressed by updating
industrial PDF processors."

**How the work actually went (Sec. VI).** Not spec-then-implement. "(1) we implemented a
basic PDF parser; (2) we added features one by one (updating the design often); (3) we
become aware of parts of the PDF Standard that were unclear and incorrect … (4) we wrote
the pre-DOM specification; and finally, (5) we used the specification as a guide to
re-writing some of the subtle parts of pre-DOM processing in our implementation." The
implementation is a full PDF 2.0 parser using DaeDaLus for the primitive parsers and
Haskell above them; it "successfully parses a large number of PDFs in the wild (a high
percentage of which PDFs diverge from the standard in some manner)" and "in most cases
discovers more PDF errors than most PDF tools and readers." The paper concedes the
implementation "is currently closer to the D implementation."

## Generalizes

- **The trust chain as a shape.** Any format where an earlier parse produces the offsets,
  lengths and types that aim a later one; the paper says so explicitly and demonstrates it
  on a second, unrelated format.
- **Staged versus dynamic as an auditable choice**, with the arguments a maintainer
  accepts: termination without general recursion, exact knowledge of what was read,
  parallelizability, and an easy place to hang optional validation — against laziness and
  tolerance as the cost.
- **Cycle detection on a chain of offsets uses a visited set of offsets**, not of parsed
  objects. The specification does exactly this and it is the correct general answer for
  `/Prev`-style chains, next-pointer chains and extent lists.
- **Backward scans have unstandardized parameters** — how far back, which match wins, what
  must follow — and each is a differential generator sitting in someone's source as a
  constant. Applies to any format whose index lives at the end.
- **Parser versus validator as a scoping question** to settle before reading code, with
  the named consequence that a spec-exact implementation rejects most real artifacts. The
  `validate`-combinator resolution — one artifact, semantic checks marked and optional —
  is a transferable design.
- **Recovery is an undefined second language entered on attacker-chosen inputs.**
- **Cavities**: an index-addressed format has no obligation to cover the file, and the
  unparsed remainder is where polyglots and unexamined payloads live.
- **Writer requirements are attack surface.** A requirement that exists to help a future
  recovery tool, that no reader checks, is a constraint an attacker is free to violate.
  This is a general and, in the tree, entirely unused idea.
- **Signatures over an update-structured format break the abstraction that made staging
  clean.** Any format where a signature is expressed as an append has this problem: the
  verifier needs per-append state the parser discards.
- **Formalizing a format finds defects in its standard.** Eight, acknowledged by the
  standards body, from one pre-DOM formalization.
- **Order of merge is observable**, wherever a later layer overrides an earlier one.

## Specific

- Every keyword, structure and figure of PDF: the 20-byte entry, `startxref`, `/Prev`,
  `/Size`, `/Length`, `ObjStm`, Type 2 references, the 1024 and 5000 constants, the nine
  stages' PDF content.
- The ICC tag-table geometry — 128-byte header, 4-byte count, 12-byte records, 4-byte
  alignment — is ICC's.
- The `SEEK` type, the `P` monad, the `.|.` alternation and the Haskell notation are
  presentation. The paper says so: "there is nothing in the format definition that
  requires the specific language of combinators to be employed."
- The claim that comments are prohibited only in cross-reference sections is a PDF quirk.

## Audit actions

- Draw the stage graph for the code in front of you and mark which stages are merged.
  Where stages 2–4 are one `deref` loop, name it as the D shape and use the paper's four
  consequences rather than an aesthetic argument.
- Find the loop detector. If termination rests on an ad-hoc cycle check inside a recursive
  dereference rather than on the shape of the algorithm, say so, and check that the
  visited set holds offsets rather than object identifiers.
- Find the constants: the header search window, the backward scan distance, and whether
  the scan takes the first or last match. Record them as part of the accepted language.
- Ask whether the index is parsed lazily. If entries are thawed on demand, then which
  entries get parsed — and therefore which malformations get noticed — depends on merge
  order and traversal order, and two readers of the same file will disagree.
- Ask which validity checks exist only as comments or are absent: double frees, updates of
  non-free objects, generation numbers that do not increment, frees of non-existent IDs,
  and new-object offsets pointing outside the update that declares them. The paper names
  these as shadow-attack indicators and does not implement them.
- Grep for early exit from the update walk. "Terminating pre-DOM processing prematurely"
  is on the paper's own list of observed permissive behaviours and is the direct enabler
  of shadow attacks.
- Look for requirements the format states for *writers* that no reader checks, and treat
  each as an attack vector rather than as a documentation curiosity.
- Where a signature is expressed as an append, ask whether the verifier reconstructs the
  state as of that append, and whether the renderer is handed that state or re-derives its
  own.
- Where the code must trust a dictionary or descriptor before it has a validated model to
  check it against — PDF's stream extent dictionary is the instance — name that as the
  point where the chain has no floor under it.

## Rules

Rule 2 above all, with an ordering attached: recognition of the index must complete before
anything is aimed by it, and the paper's six stages are the ordering written down. Rule 3
in two places: the parser/validator distinction with its cloud of per-tool accepted
languages, and the concrete S-versus-D differential over `/Length` inside an object
stream. Rule 1 in the paper's opening argument — pre-DOM PDF "cannot be done with
context-free grammars and weaker formalisms," so the format has already spent power it
need not have, and the seek primitive is the extra strength made explicit.

## Limits

- **Pre-DOM only.** Stages 5 and 6 are out of scope by declaration. Nothing here supports
  a claim about DOM validation, rendering, text extraction or JavaScript.
- **The specification is not a reference implementation.** It "excludes the primitive
  parsers as well as excludes some of the more tedious code," and its concision is partly
  owed to "ignoring some 'engineering' aspects (e.g., informative error messages,
  recovery, etc.)."
- **`pIncUpdate_XrefStream` is `notImplementedYet`** in the printed specification, so the
  more complex of the two dialects is specified only by description. Hybrid-reference
  files are excluded entirely; linearization is ignored; signatures are processed but not
  validated.
- **No proof and no verification.** This is a formalization in Haskell, not a mechanized
  proof. Termination of S is argued from absence of general recursion, not proved. No tool
  is verified against the specification; testing implementations against it is stated as
  an objective, not a result.
- **No corpus study and no base rates.** The paper says so directly: "To date, there has
  not been a comprehensive analysis of PDF file structure faults in extant data caused by
  defects in PDF writers, due in part to a lack of tooling that comprehensively reports
  all variations from the standard." The five permissive behaviours in Sec. II-C come from
  reading open-source parser code, with no tool named and no count. The ICC finding is
  "multiple ICC parser implementations were tested" with no number, no names and no
  methodology.
- **"Potentially … may."** The generalization to other formats is hedged in the source:
  "Potentially any file format that supports random access or relies on file offsets may
  have a Trust Chain." One second format was examined.
- **No cavity measurement.** Cavities are defined and their computability from stage 4.2
  is asserted. There is no measurement, no covered-fraction figure, and no metric
  definition.
- **No performance numbers.** Parallelizability is claimed structurally; nothing is
  measured.
- **The differentials are gestured at, not enumerated.** "Our attempt to formalize PDF's
  pre-DOM has directly exposed differentials between practical PDF parsers," with one
  citation, to CVE-2022-25641.
- Internal slip: Sec. IV-E, titled "Stage 3," opens its discussion of `mergeUpdate`
  variations with "Not only is stage 4's definition complex" — `mergeUpdate` is stage 3's,
  and the paragraph concludes about stage 3. Do not read a stage-4 claim out of it.

## Existing coverage

### What the skill draws from it

Two files cite it in `## Sources` — `references/trust-chains.md` (lines 192–197) and
`references/pdf-format.md` (lines 183–186) — and it is the source of a passage in
`SKILL.md` that carries no attribution. `trust-chains.md` is, in effect, this paper's
generalization written as an audit file, so the coverage is broad. Verdicts:

- **`trust-chains.md:25–32`**, "a mis-aimed parse does not produce a malformed element for
  validation to catch; it produces a well-formed element the document does not contain."
  **Supported** as an inference from Sec. III-A, though the sentence itself is the tree's
  and is sharper than anything the paper says. The paper's version is "Errors that
  percolate into these stages can cause all forms of havoc (parsing wrong or out-dated
  data, etc.)" and the chain claim that a flaw in one layer makes every higher layer
  untrustworthy. The tree's formulation is a strict improvement and is honest; no change
  needed.
- **`trust-chains.md:50–52`**, "cycle detection is a visited set of *offsets*, not of
  parsed objects." **Supported**, and precisely: `parseAllIncUpdates'` carries an `IntSet`
  of offsets. This is the best-evidenced sentence in the file.
- **`trust-chains.md:42–45`**, ICC tag-data sharing "is a type confusion the format
  authorized." **Overstated in framing.** Sec. V-D supports that ICC permits multiple tags
  to refer to one file location, and that unenforced structure requirements let the
  authors build undetected ICC/PDF polyglots. It does not connect sharing to type
  confusion, and the polyglot result rests on unenforced requirements generally —
  alignment among them — rather than on aliasing specifically. The audit question ("do two
  entries point at the same bytes?") stands; the phrase "type confusion the format
  authorized" is the tree's interpretation and should be marked as such, or softened to
  "one region parsed under two tags by design."
- **`trust-chains.md:61–81`**, the on-demand versus staged comparison. **Supported**
  throughout, and the four staged properties (terminates without general recursion,
  parallelizable, exact knowledge of what was read, corresponds obviously to the standard)
  and the honest cost (a lazy reader reads less) are all the paper's own, in Sec. V-A's
  own order. The only extension is "so two readers of the same file examine different
  subsets of it and notice different malformations," which the paper supports for the
  D-versus-S comparison ("D potentially reads less of the input file and accepts more
  input files") and for merge order, but does not state as a general claim about two
  readers.
- **`trust-chains.md:86–98`**, the three unstandardized parameters of a backward scan.
  **Supported with one conflation.** "Which match wins" is the paper's `startxref` caveat;
  "how far back it searches" is the paper's 5000. But "A bounded window is folklore
  inherited from an early implementation" attaches the Adobe-implementation-note
  provenance to the backward scan, whereas the paper attributes it to **1024**, the window
  for the *forward* header search; the 5000 is attributed to observed implementation
  habit, not to Adobe. The third parameter — "what follows the match," with ZIP's trailing
  comment field — is not from this paper. Proposed wording: keep the three questions, and
  say the two constants come from different places, one an Adobe implementation note and
  one folklore about how far implementations seek.
- **`trust-chains.md:107–123`**, cavities. The definition, the polyglot and shellcode
  consequences, and unreferenced and freed elements as cavities are **supported** (Sec.
  II-B, II-C, IV-F). The three-number measurement — covered fraction, cavity count,
  largest cavity — and the overlap instrumentation are **not in this source**: the paper
  says only that stage 4.2's values "are sufficient for computing document cavities." The
  recipe is a good one and it is the tree's; the `## Sources` clause "cavity measurement"
  credits the paper with more than it did. Proposed wording for that clause: "cavities as
  a structural consequence of index-addressed parsing, and their computability from a
  staged parse."
- **`trust-chains.md:129–136`**, recovery as a second dialect. **Supported**,
  near-verbatim against Sec. II-B including "not defined by the PDF file format standard."
- **`trust-chains.md:53–54`**, "Is the index authenticated by whatever authenticates the
  content? Usually not." **Supported in substance** by Sec. V-B — a signature is an
  incremental update and the cross-reference data is what shadow attacks mutate — but
  "usually not" is a frequency claim the paper does not make.
- **`trust-chains.md:3–9`**, the opening list of formats with trust chains, and the
  `Sources` clause "the observation that any format relying on file offsets has one."
  **Supported but de-hedged**: the paper says "Potentially any file format that supports
  random access or relies on file offsets **may** have a Trust Chain," on the evidence of
  two formats. The file's list is longer than the paper's evidence; that is fine as an
  audit prompt, but the Sources clause should keep the hedge.
- **`pdf-format.md:16–26`**, the six stages with the 4.1/4.2/4.3 split. **Supported**
  exactly, against Fig. 5 and Sec. III-A.
- **`pdf-format.md:34–43`**, where the file starts and how the trailer is found.
  **Supported** — preamble bytes, offsets relative to the header's `%`, last `startxref`,
  `%%EOF` check, CVE-2022-25641 — with the same 1024/5000 provenance conflation noted
  above: "inherited from an old Adobe implementation note" is stated in the source only
  for the header window.
- **`pdf-format.md:47–68`**, the two dialects and unbounded updates. **Supported**:
  20-byte entries with 19 and 21 tolerated (Sec. II-C), the stream extent dictionary that
  must be trusted before there is a DOM (Sec. III-B), object streams requiring
  cross-reference streams (Sec. II-A), linearization invalidated by updates and ignored
  (Sec. II-A), `/Prev` cycles (Sec. IV-D), `/Size` and the unclear timing of the bound
  (Sec. IV-E), and merge order observable (Sec. IV-E). Two qualifications. The paper's
  explicit phrase "parser differential by design" attaches to **linearization**, not to
  hybrid-reference files; for hybrids the claim that "pre-1.5 readers and 1.5+ readers see
  different documents" is supported only by implication, via the paper's future-work item
  about "ensuring some form of consistency between pre 1.5 readers and 1.5+ readers" and
  its ISO issue asking that hybrids be deprecated. And "first-to-last parses all" is a
  reasonable inference the paper does not state; it says only that last-to-first "could do
  less parsing of xref entries."
- **`pdf-format.md:72–76`**, cavities as structural in PDF. **Supported** with one word
  too strong: the paper says the absence of an object-end field "gives rise to a phenomena
  we call cavities," not that the format *guarantees* not every byte is read. "Bytes
  before the header" as a cavity is an inference — the paper notes preamble bytes are
  tolerated but does not classify them as cavities. The paper also names two cavity
  locations the file omits: comments and strings.
- **`pdf-format.md:80–89`**, reconstruction and the parser/validator distinction.
  **Supported**, including the strong version: "a PDF tool matching the specification
  exactly would reject a large fraction of real-world documents" is the tree's inversion
  of "would only parse a small fraction of extant PDF files."
- **`pdf-format.md:93–96`**, "Nine basic object types; the object graph is directed and
  explicitly **not** acyclic, since parent pointers and similar back-edges are intended."
  `resolutions.md` assigns this range to `wyatt-arlington-2021`. The **acyclicity clause
  is verbatim this paper's** (Sec. II-B, including the parent-reference reason and the
  contrast with XML's nesting), so the passage leans on this source without naming it. The
  **"nine basic object types" count is not in this paper at all** — it lists "integers,
  real numbers, strings, arrays, dictionaries, streams, etc." without counting. Nine is
  ISO 32000 clause 7.3, which the file already cites.
- **`pdf-format.md:99–101`**, indirect `/Length`. **Supported** (Sec. IV-F).
- **`pdf-format.md:142–145`**, embedded ICC profiles. **Supported** (Sec. V-D), including
  reuse permitted, alignment requirements unenforced, and working ICC/PDF polyglots.
- **`pdf-format.md:148–156`**, signatures over incremental updates. **Supported**, and
  this is the most faithful Tullsen passage in the tree — the signature-as-update
  identity, the need to reconstruct the DOM as of that update, and the specific reason it
  breaks the staging (stages 2 and 3 discard which update contributed what) are all Sec.
  V-B's own argument. One wording note: the `Sources` clause reads "the
  signature/incremental-update analysis that shadow attacks generalize," which inverts the
  paper's sentence — the paper says *supply chain attacks* generalize shadow attacks (Sec.
  II-C). Proposed: "…and the signature/incremental-update analysis, which shadow attacks
  exploit."
- **`SKILL.md:69–75`**, "Fix one more thing before reading code: whether this is meant to
  be a validator or a parser… Most production code is the second." **Supported** by Sec.
  III-C and Figs. 6–7, and unattributed; there is no row for it in
  `bibliography/mentions.md`.

### What the skill does not draw from it, and could

- **Writer requirements as attack surface** (Sec. II-B). The idea that a format states
  requirements meant for producers, that no consumer checks, and that are therefore free
  for an attacker to violate, appears nowhere in the tree. It is a general audit question
  — ask a specification which of its requirements are addressed to writers, then ask which
  readers check them — and it belongs in `format-design.md` as much as in
  `trust-chains.md`.
- **The named S-versus-D differential.** `/Length` bound to an indirect reference stored
  inside an object stream: invalid under the staged definition, accepted by a dynamic one
  so long as no loop is detected. `trust-chains.md` argues the two shapes differ; this is
  a concrete input on which they differ, and `differentials.md` has nothing like it.
- **The stage-3 validation checklist** (Sec. IV-E): double frees, updates of non-free
  objects, non-incrementing generation numbers, frees of non-existent IDs, offsets outside
  the declaring update's body region — named by the paper as possible shadow-attack
  indicators, and absent from `pdf-format.md`'s recommendations, which stop at bounding
  and visited sets.
- **Premature termination of the update walk** as an observed, named permissive behaviour
  with shadow attacks as its direct consequence (Sec. II-C). A one-line grep target
  `pdf-format.md` does not carry.
- **The version-after-the-DOM problem** (Sec. IV-F, IV-G): the Catalog's `/Version` may
  live in an object stream, so version-dependent checks over stages 1–4 cannot be made in
  stage order. This is a clean instance of a general shape — a constraint whose parameter
  is only known after the parse it constrains — and the tree has no example of it.
- **Comments prohibited in cross-reference sections only.** A precise, greppable rule that
  `pdf-format.md` does not state, and one of the few pre-DOM integrity constraints the
  standard actually gives.
- **Comments and strings as cavity locations** (Sec. II-C), alongside the unreferenced and
  freed objects `pdf-format.md` already lists.
- **The eight ISO issues and how the work went** (Table I, Sec. VI). Two usable things.
  First, formalizing a format's pre-DOM produced eight acknowledged defects in the
  standard, several already fixed in shipping processors — which is the argument for
  recommending formalization to a team that owns a format. Second, the honest ordering:
  the authors implemented first, hit ambiguity, then wrote the specification, then used it
  to rewrite the subtle parts. `format-design.md` and `parser-combinators.md` both
  recommend writing the grammar down; neither says that discovering you need one is the
  normal path, or that the resulting implementation may still be closer to D than to S,
  which this paper concedes.
- **ICC tag-table geometry.** `trust-chains.md` lists ICC tag tables among the formats
  with a trust chain but gives none of the structure. The 128-byte header, 4-byte count,
  12-byte records of (signature, offset, size), and 4-byte alignment with up to 3 bytes of
  padding are enough to audit an ICC reader directly, and the padding requirement is
  exactly the kind of unenforced constraint that made the polyglots work.
- **DoS as a pre-DOM concern** (Sec. II-C): compression bombs, reference cycles, and
  invalid stream extent dictionaries encountered *before* there is a DOM, with cloud PDF
  processing named as what raised the stakes. `pdf-format.md` has compression bombs; it
  does not place them in the pre-DOM stage where the parser has nothing to check the
  declared sizes against.
