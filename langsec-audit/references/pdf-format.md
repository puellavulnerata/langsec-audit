# PDF

Read this during Step 2 for PDF and for anything that ingests, renders, filters, signs, or
scans it. Read `trust-chains.md` first: PDF is the format that shape was named on, and
everything general about staged parsing, index validation, coverage, recovery, and
object-graph rules now lives there. What follows is the part that is actually PDF.

Scale is itself an audit fact. ISO 32000-2:2020 runs about a thousand pages with roughly
5,900 normative "shall" statements, and pulls in 80 normative references that expand to
hundreds when followed transitively. No reviewer holds this in their head, and neither did
the implementers; claims about what PDF requires should cite a clause or a model, not
recollection.

## The chain, concretely

Tullsen, Harris and Wyatt's staging of everything before DOM validation — *pre-DOM* — is
the worked instance to compare a codebase against:

1. Find and parse the header and trailer: version, and the offset of the last
   cross-reference section.
2. Find and parse each cross-reference section, one per incremental update.
3. Combine the updates into a single cross-reference map.
4. Transform that map into an object map: 4.1 parse uncompressed objects, 4.2 decode
   stream data and pre-process object streams, 4.3 resolve references into object streams.
5. Validate the candidate DOM semantically.
6. Render or extract.

Stages 2 through 4.3 each take from an earlier stage the information about where and how
to parse. Draw this graph for the code in front of you and mark which stages are merged;
the merged single-`deref` shape and its costs are in `trust-chains.md`.

## Where the file starts, and how the trailer is found

- `%PDF-x.y` need not be at offset zero — preamble bytes are tolerated — and **all offsets
  in the file are relative to the `%` of the header**, not to the start of the physical
  file. Two components can already disagree about where the document begins.
- The trailer is located by scanning backwards from EOF for the *last* `startxref`,
  parsing the number after it, and checking that `%%EOF` follows. A second `startxref`
  planted earlier splits readers that take the first (CVE-2022-25641).
- The search windows are folklore, not standard, and they have separate origins. The
  thousand-odd bytes allowed for the header comes from an old Adobe implementation note
  and years of legacy, not from ISO 32000; going beyond it is itself a differential. The
  few thousand bytes searched back from EOF for `startxref` is not from that note at all —
  it reflects implementations seeking a fixed distance from the end and scanning forward,
  which is also why they must be careful to take the *last* match. Find both constants in
  the code and record them as part of the accepted language.

## Two dialects, unbounded updates

Cross-reference data comes in two forms. The conventional table is ASCII with fixed
20-byte entries — for which readers tolerate 19 and 21 in the wild, so the fixed width is
not fixed — followed by a trailer dictionary. Cross-reference *streams*, from PDF 1.5, are
compressed binary objects that move the trailer's key/value pairs into their own stream
dictionary, so the parser must trust a stream extent dictionary before it has a DOM to
check it against. Object streams hold ordinary objects inside a compressed stream and
require cross-reference streams when used.

- **Hybrid-reference files carry both**, so pre-1.5 readers and 1.5+ readers see different
  documents. That is a parser differential written into the standard. Linearization data
  has the same character: any incremental update invalidates it, so it must be checked and
  ignored, and a reader that honours it is a second reading of the same file.
- **`/Prev` chains updates backwards**, and nothing forbids a cycle among the chain, among
  `/Length` references, or between the two (`context-sensitivity.md`).
- **Updates add, redefine, and free objects**, and later updates may undo earlier ones.
  Objects numbered above the trailer's `/Size` are defined to be null, but *when* that
  bound applies is not clearly stated, so it is an implementation choice sitting on the
  input path.
- **Merge order is observable.** Processing updates last-to-first lets a reader skip
  entries it already has and parse fewer of them; first-to-last parses all. Two readers
  therefore examine different subsets of the cross-reference data and notice different
  malformations.

## Cavities are structural here, not accidental

With conventional cross-reference tables there is no field giving the end of an object;
only forward parsing finds it. So the format guarantees that not every byte is read, and
PDF is the case where cavity measurement (`trust-chains.md`) has the most to say.
Unreferenced objects, free-list objects, and bytes before the header are all cavities, and
self-extracting and polyglot constructions live in them.

## Reconstruction

When the cross-reference data does not work out, readers rebuild it by scanning for `N M
obj` at line starts. ISO 32000 does not define this at all, so every implementation's
recovery is its own dialect, entered precisely on malformed input. The sharpest grep in a
PDF audit is for the recovery path, followed by the question of whether signature
checking, scanning, and policy run on the same path or only on the strict one.

The parser/validator distinction the audit scope calls for was made explicit in this
format's literature, and the practical consequence is that a PDF tool matching the
specification exactly would reject a large fraction of real-world documents. Whichever the
code is meant to be, say which, and expect the answer to be "parser."

## The DOM

Eight basic object types under ISO 32000 clause 7.3 — boolean, numeric, string, name,
array, dictionary, stream, null. The object graph they form is directed and, as Tullsen,
Harris and Wyatt put it, specifically **not** acyclic, since parent references to pages
and similar back-edges are part of the format's design. The edge sets that must be acyclic
are specific — page-tree `/Kids`, outline `/Next` and `/Prev`, object-stream `/Extends` —
and the graph-validation stage in `trust-chains.md` is what checks them. Two PDF-specific
traps for that stage:

- `/Length` may be an indirect reference, so parsing one object can require resolving
  another, and a self-referential or mutually-referential `/Length` is legal syntax with
  no meaning.
- An object's declared `/Type` and its actual contents can disagree entirely. Li, Eakman,
  Garcia and Atman's worked example is an object declaring itself a structure-tree root
  while carrying every field of a page, reached from a page tree's `/Kids`. Do not assume
  such a defect is silent: they report that a `/Kids` target of the wrong type makes some
  readers display blank pages and Adobe Reader display an error. The point is that the
  disagreement is invisible to a syntax-only parse, not that nothing downstream notices.

## Ground truth: the Arlington model

The Arlington PDF model is a specification-derived, machine-readable definition of the
whole object model — roughly 514 objects, 3,551 keys and array elements, and about 40
declarative predicates encoding several thousand relationship rules, in tab-separated
text. Benchmarked against Adobe's proprietary DVA definition it surfaced a significant
number of technical differences — in both directions, since DVA's own heritage is
undocumented, and DVA drives only Acrobat's preflight syntax check rather than its parser,
so a difference is not evidence about what that parser accepts. Run against a large
corpus it found specific requirements extant writers do not honour, such as the thumbnail
image `/Subtype` key, and the standard was amended to match. Note the scope: Arlington
covers the document object model, not content streams.
`grammar-inference.md` has the general case for models of this kind. For a PDF audit
specifically: generate object-level checks from it, and cite it when asserting what the
format requires — the cautionary example is a Black Hat talk claiming object streams may
self-reference, when `/Extends` has always been required acyclic.

## What a strict subset costs, measured

This file recommends recognizing a defined subset and has not said what that excludes.
Endignoux, Levillain and Migeon measured it on 10,000 real files: **76% use at least one
construct a strict grammar forbids** — incremental updates 64%, object streams 35%, free
objects 29%, encryption 5%. A validator that simply rejects them rejects three files in
four.

That number is why their design is *normalize then validate* rather than validate alone:
an unverified relaxed reader in an isolated stage, producing a canonical form, with a
strict validator as the only trusted component. The relaxed reader is where the risk
concentrates and it should be isolated accordingly — which is the same architecture
`filters-and-detectors.md` prices, arrived at from the format side.

Four things from that work generalize past PDF:

- **Type-by-position.** Where `/Type` is optional, a validator that iterates the object
  list types *nothing* — an untyped object is simply unconstrained. Typing has to come
  from traversal: start at a root and propagate the constraints each edge implies. Any
  format with optional type tags has this property.
- **A partial type model forces a coverage measurement.** If a model types 90% of objects,
  10% were never visited, and that percentage is the honest scope of any claim the
  validator makes.
- **The default for unmodelled constructs is the security property.** A structural
  validator is defined by what it does with what it does not know. PDF-hul called a file
  "well-formed and valid" that crashed readers.
- **Benign failure is the common case.** 1,391 of 8,993 normalized files failed type
  checking, traced to specification non-compliance and typos rather than attacks — the
  base rate a structural rule has to be reported against.

Their limits are firm: a search-engine corpus with no malware in it, a six-reader panel, a
type model incomplete enough to conflate its own gaps with file defects, and normalizer
non-destructiveness checked by eye.

## Malformation as signal

PolyDoc ran nearly 59,000 real-world files through Caradoc, mutool, poppler and pdf-parser
under `bpftrace` and classified the results with the SafeDocs PDF error ontology: only 22
produced no error from any tool, and only one of those carried malware labels.
`filters-and-detectors.md` has what transfers — the association, the benign base rate that
decides whether it is deployable, and the uncategorized-error rate. Two PDF-specific
notes: Caradoc is strict where mutool and poppler reconstruct, so a panel spanning both
ends of that range is what produces disagreement worth acting on; and the "cryptominer"
family in that corpus was a PDF header followed by a Windows PE with no trailer and no
cross-reference table, which is a dispatch question rather than a parsing one.

## Sub-formats and resource bounds

- **Ten stream filters** — Flate, LZW, DCT, JBIG2, JPX, CCITT, RunLength, the ASCII pair,
  and Crypt — with uneven support across implementations. Anything one component decodes
  and another cannot is the asymmetry in `filters-and-detectors.md`.
- **Compression bombs** apply in full; a stream's declared length is attacker-supplied, so
  bound the bytes actually produced, during decoding.
- **Embedded interpreters**: JavaScript, font hinting bytecode, and the Type 4 PostScript
  calculator subset used by function streams. A minimal implementation of the Type 4
  subset is far less surface than a general PostScript interpreter, and Wyatt argues for
  exactly that substitution — but note that no machine-readable definition of the subset
  exists to work from. Arlington does not cover it, which Wyatt lists among the model's
  gaps, observing that such a definition would also have caught a file in the literature
  using invalid Type 4 PostScript. If the code under audit ships a full interpreter here,
  the recommendation to narrow it comes with the cost of first writing down what the
  narrow language is.
- **Embedded ICC profiles** carry their own tag table of offsets and lengths, with tag
  data reuse permitted and alignment requirements that implementations were found not to
  enforce — a trust chain inside the trust chain, and the mechanism behind working ICC/PDF
  polyglots.
- **Encryption** makes content opaque to inspection and transparent to the recipient.

## Signatures over incremental updates

A signature is itself an incremental update, and validating one means reconstructing the
DOM *as of that update* and excluding everything appended after it. That breaks the
abstraction the earlier stages depend on: stages 2 and 3 merge updates and discard which
update contributed what, so signature support requires per-signature DOM state the clean
staging deliberately threw away. Shadow attacks live in this gap — the document is
prepared so that permitted later updates change what a viewer shows without disturbing the
signed bytes.

- The byte range signed and the byte range parsed must be the same range, chosen once
  (`differentials.md`, in its strongest form).
- If verification and rendering each open the file independently, the renderer parses from
  the end and sees the latest version while the verifier attested an earlier one.
  Verification should hand the consumer the DOM it validated.
- Ask which version the interface displays, which the signature covers, and whether the
  interface distinguishes "signed" from "signed, then modified in ways the format
  permits."

## What to recommend

- **Recognize a defined subset**: no hybrid-reference files, no linearization, no
  reconstruction on the trusted path, a bounded update chain. `format-design.md` calls
  this recognizing a subset you define.
- **One parse, one DOM**, handed to every consumer; no component re-opens the file.
- **Cross-check the two cross-reference dialects** in hybrid files and reject
  disagreement, or refuse hybrids outright.
- **Bound** decoded stream bytes, object count, update-chain length, object-stream
  nesting, and reference-resolution depth; carry visited sets on `/Prev`, `/Length`,
  `/Kids`, `/Parent` and `/Extends`.
- **Generate the object-level checks from the Arlington model** and treat it as the
  specification of record.

## Sources

- G. Endignoux, O. Levillain, J.-Y. Migeon. Caradoc: a pragmatic approach to PDF parsing
  and validation. LangSec / IEEE SPW 2016 — the 76% figure and its breakdown,
  normalize-then- validate, type-by-position, the coverage consequence of a partial type
  model, and the 1,391-of-8,993 benign failure rate. Search-engine corpus, no malware.

- M. Tullsen, W. Harris, P. Wyatt. Research Report: Strengthening Weak Links in the PDF
  Trust Chain. LangSec / IEEE SPW 2022 — the pre-DOM staging, the staged-versus-dynamic
  comparison, cavities, the embedded ICC profile as a trust chain inside the trust chain,
  and the signature/incremental-update analysis that shadow attacks generalize.
- P. Wyatt. Work in Progress: Demystifying PDF Through a Machine-Readable Definition.
  LangSec / IEEE SPW 2021 — the Arlington model,
  `github.com/pdf-association/arlington-pdf-model`, its DVA comparison and the scope it
  does not cover, including content streams and the Type 4 PostScript subset.
- P. Anantharaman, R. Lathrop, R. Shapiro, M. E. Locasto. PolyDoc: Surveying PDF Files
  from the PolySwarm Network. LangSec 2023 — the malformation-versus-malice corpus study.
- L. W. Li, G. Eakman, E. J. M. Garcia, S. Atman. Accessible Formal Methods for Verified
  Parser Development. LangSec / IEEE SPW 2021 — the semantic rule shapes and the
  ACL2/Tower pipeline.
- A. Shepard. PDF Error Ontology trees for SAFEDOCS, 2020 —
  `gitlab.special-circumstanc.es/andrea/error-ontology`, the error-class taxonomy and
  per-tool regular expressions PolyDoc classifies against.
- ISO 32000-2:2020; CVE-2022-25641 (dual `startxref`).
