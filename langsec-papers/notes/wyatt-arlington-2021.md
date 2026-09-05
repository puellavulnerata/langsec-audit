# wyatt-arlington-2021

## What it is

Peter Wyatt (PDF Association, DARPA SafeDocs contract HR001119C0079), "Work in progress:
Demystifying PDF through a machine-readable definition," SPW 2021, dated 5 April 2021.
Fifteen pages. The paper presents the **Arlington PDF Model**: a specification-derived,
machine-readable definition of the whole PDF 2.0 document object model, transcribed
semi-automatically out of the ISO 32000-2:2020 master Word document and then checked by
hand. The argument is that PDF's problems are downstream of a thousand-page prose
specification that each implementer reinterprets, and that what the ecosystem lacks is not
another parser or another corpus but a **ground truth** — "a yardstick which can be used
to describe and assess" the differences between the standard, the extant data, any given
corpus, and any given parser. The model is a set of tab-separated files, one per PDF
object, with twelve columns and a small grammar of declarative predicates. Sections: II
background on file-format specification practice and PDF's history; III related work and
what a machine-readable model lets you ask; IV methodology, data design and the DSL that
was prototyped and rejected; V validation against Adobe's DVA and against extant data; VI
additional benefits; VII future work; IX an appendix listing the ISO defects the model
found. Title note: the embedded `/Title` differs from the rendered title; the rendered
page is authoritative.

## Claims and figures

**The specification is the size of the problem (Section II.C, Table 1).** ISO
32000-2:2020: 1,002 pages, A4, **5,891 "shall"**, 413 "should", **80 normative
references**. Predecessors, for the growth curve: Adobe PDF 1.0 (June 1993) 230 pages; PDF
1.7 (October 2006) 1,310 pages with 389 tables; ISO 32000-1:2008 (July 2008) 756 pages
with 5,474 "shall" and 78 normative references; ISO 32000-2:2017, 984 pages, 5,811
"shall", 91 normative references. The transitive reference count is given separately: "In
PDF 2.0, there are 70 normative references which expands to 210 normative references at
the 2nd level and 806 at the 3rd level, when all nested normative references are
followed." The paper is internally inconsistent on the direct count — 79 in the
introduction, 80 in Table 1, 70 in the Section II.C text — and on the object count (see
below).

**PDF's specification lineage (Section II.C).** Adobe included limited BNF from PDF 1.0
through PDF 1.3 (2000), then removed all of it. ISO 32000-1 came from an 18-month "fast
track" whose primary purpose was converting Adobe's informal wording into ISO requirements
language. ISO 32000-2 took nine years under full consensus, "however a full review and
rewrite of the entire PDF specification was never attempted." PDF has no official
reference implementation, unlike XPS, PPML, PostScript and PCL.

**Specifications are not truths about files (Section II.B, Figure 1).** Quoting Owen:
"Many files are authentically invalid, and their invalidity is something that may itself
be significant." Figure 1 draws four zones and the paper's reading of each is the citable
part:

- The part of the specification that is *unknowingly unimplemented* across every parser
  and writer, and therefore outside the universe of extant data. "Whenever it can be
  identified, it is an area ripe for removal from a specification."
- The universe of all extant files, which lies both inside and outside the specification —
  at least 2.5 trillion PDFs.
- Any arbitrary corpus, which "will undoubtedly miss both samples of extant data
  malformations and areas of the format specification," and in PDF's case will miss entire
  document classes that are not publicly searchable.
- The zone a parser accepts that no writer produces, reached by "accidental and unintended
  permissiveness." Wyatt on that zone: it "is precisely the kind of 'weird machine' zone
  targeted by malicious threat actors!" (The figure labels the zones with circled digits
  that do not survive text extraction, so they are described here rather than numbered.)

The consequence drawn: "results depend on the zones covered and extrapolation of results
may not always be valid," and reproducibility decays as readers and writers change.

**The model (Abstract, Section IV.C, Table 2).** 514 PDF objects, 3,551 keys and array
elements, 40 custom predicates encoding **over 5,000 rules**. One TSV file per object, one
row per dictionary key or array index, twelve columns: Key, Type, SinceVersion,
DeprecatedIn, Required, IndirectReference, Inheritable, DefaultValue, PossibleValues,
SpecialCase, Link, Notes. `*` in the Key column is a wildcard for any key or index; Link
names the TSV files that validate a key's value, which makes the file set a graph.
Predicates all begin with the literal `fn:` (chosen because that string appears nowhere in
the PDF specification), take parameters, nest, and combine with `||` and `&&` only.
Examples given: `fn:IsRequired(fn:SinceVersion(2.0) || fn:IsPresent(Encrypt))`,
`fn:MustBeDirect(fn:IsPresent(Encrypt))`,
`fn:Eval(fn:ArrayLength(Widths)==(@LastChar-@FirstChar+1))`. The object count is stated
three ways in the paper: 514 in the abstract and introduction, "not all 512 objects" in
Section IV.C, 504 at the time of the DVA comparison.

**How it was built, and why that matters (Section IV.C).** "Pagination artifacts and the
ISO publication process make extracting structured data for all PDF object definitions
from the official ISO PDF publication extremely difficult." The extraction worked because
the *master Microsoft Word document* and its stylesheet were available: macros and
advanced search pulled the 400-plus three-column tables out reliably. A significant number
of PDF objects turned out to be defined inline in prose or by a bare phrase such as "an
array of RGB values" rather than in a table, and "the number of such inline object
descriptions necessary to define the entire PDF DOM was unexpected." One explicit design
rule: "If ISO 32000 was ambiguous then this needed to be directly reflected in a
'specification-derived' grammar!" — no reinterpretation.

**TSV over a DSL (Section IV.E).** An XText DSL prototype was built and rejected. Claimed
DSL benefits: conciseness, syntax highlighting, auto-completion, a richer grammar, and
object hierarchies so a base stream object could be extended rather than repeated. Three
reasons it lost: the grammar was still evolving, so a DSL and its toolchain would both
need constant maintenance; the heavier tooling burdened SafeDocs research use, where "no
team was using Java"; and "the ability to quickly conduct investigations using Linux CLI
and the 'big data' utilities would no longer be possible." Named tooling the format keeps
available: `cut`, `grep`, `sed`, eBay tsv-utils, GNU datamash, native GitHub rendering,
Python and Perl. The author "is still open to considering a DSL in the future."

**Validation against Adobe DVA (Section V.A).** DVA is Adobe's proprietary model behind
Acrobat's "syntax check" preflight, expressed in PDF COS syntax, covering PDF 1.7. After
correcting errors found in Arlington itself, **118 objects out of 504 still carried 623
technical differences** with DVA. Categories: spelling mistakes in DVA key names
(`/GotToRemote` for `/GoToRemote`); undocumented additional types, such as DVA permitting
a dictionary where ISO 32000-1 permits only an array of dictionaries; keys permitted in
objects no PDF specification allows them in; required-versus-optional differences; missing
and undocumented keys; version differences. Two caveats the paper states: errors were
found in **both** models, and "as DVA is only used for Adobe's 'syntax check' preflight in
Acrobat, this does not necessarily indicate that Adobe's PDF parser permits such errors."

**Validation against extant data (Section V.B).** A C++ proof-of-concept compares a file's
objects against the model and reports wrong types, wrong required values, missing required
keys, and direct/indirect violations. "As a direct result of analyzing these reported
errors across a corpus of over 200,000 PDFs, it was noted that **a key** required by all
PDF specifications was almost never present," which was raised with ISO TC 171 SC 2 WG 8
and resulted in ISO 32000-2:2020 being changed to match de-facto practice. Footnote 12
names it: the `/Subtype` key for thumbnail images is now optional. The PoC also caught
writer typos directly, the example given being a `/Type` value of `XObjcect`.

**Self-consistency checks (Section V.C).** The model validates against itself: every
object must be reachable from the trailer by following Link fields, and the same must hold
for the file set of *each* PDF version derived by excluding later-version objects — which
validates the version information in the specification. Isolated vertices show up in the
3D visualisations. Further checks: all streams are indirect references; every dictionary,
array and stream has a Link; DefaultValue and PossibleValues match the declared types; a
key's SinceVersion is no earlier than that of any object it links to; key names and array
indices are unique. "This process identified both data entry errors in the Arlington PDF
Model and inconsistencies in the PDF 2.0 ISO specification that have since been
corrected."

**What the model lets you ask (Section IV.B).** The list is the most transferable part of
the paper:

- Enumerate every valid combination of PDF object types the specification defines, which
  yields every valid **adjacent token pairing** and hence "an optimized full-coverage
  lexical test that ensures token delimiter processing is fully supported only to the
  degree required by PDF and is not more permissive." SafeDocs' "Compacted Syntax PDF"
  test covers all combinations of token and character pairings.
- Catch subtle prose requirements a reader would miss. The worked case: a Black Hat 2020
  talk claimed object streams may self-reference, when every PDF specification says
  `/Extends` links "form a directed acyclic graph" — a requirement stated in prose and
  missed in Table 16 of ISO 32000.
- Count key-name occurrences across all dictionaries to find overloaded and ambiguous
  names. `/N` occurs in 19 places; finding them by searching the specification for a
  capital N is impractical.
- **Identify objects that require neither `/Type` nor `/Subtype`**, which are the
  candidates for "schizophrenic objects", where one object in a file carries two or more
  distinct logical DOM objects as merged dictionaries. PDF permits this in one situation
  (clause 12.5.6.19); unexpected occurrences "might cause memory management issues (e.g.
  use after free) for PDF software."
- Validate tool output before drawing conclusions from it. `pdffonts` from Poppler and
  from Xpdf disagree; the model shows every path to a font dictionary and hence that
  neither finds fonts that are resources of Type 3 CharProc glyph content streams.
- Reconstruct what an isolated dictionary is from its key names alone, when the keys are
  single letters and searching the prose is hopeless.
- Enumerate all specification-defined name objects and diff that list against a codebase
  or a corpus to see what is implemented and what is present.
- Enumerate all valid references to and from an object — the incoming edges to a vertex of
  the DOM graph.

**Near-miss key detection (Section VI.B).** Combining Arlington's key vocabulary with
Elasticsearch's Term Suggester and Damerau–Levenshtein distance gives the SafeDocs PDF
Observatory "the unique capability to automatically identify malformations in any corpus,"
returning occurrence count and creator/producer metadata per malformation "allowing impact
and attribution to be quickly assessed." Real examples found: `/Type` vs `/type`,
`/Subtype` vs `/SubType`, `/XObject` vs `/XObjcect`, and `/BlackIs1` vs `/Blackls1` —
capital I against lowercase L.

**A complexity metric (Section VI.C).** Tabulating keys and objects introduced and
deprecated per PDF version gives a "net specification growth" histogram. Stated caveat:
"this metric only reflects distinct parser point changes … it does not account for the
'degree of difficulty' required to fully implement the associated business rules." PDF 1.4
introduced the transparent imaging model, the single most significant change to PDF, and
barely registers.

**Terminology that cannot be codified (Section VI.A).** "Meaningful" and "meaningless" are
used normatively and "are not adequately defined" — the examples are "Optional for images
that use the JPXDecode filter, meaningless otherwise" and "meaningful only when the value
of V is 4". By contrast "shall", "shall not" and "ignore" are explicit and codifiable. The
model preserves the exact phrasing with `fn:IsMeaningful` and `fn:Ignore` rather than
resolving it, and the open question is stated: does a "meaningful" key with the wrong
type, or a known type with an unknown value, warrant a warning or a runtime rejection?

**Defects found (Appendix, Table 4).** Roughly thirty ISO 32000-2 issues, split into those
fixed in the :2020 publication and those raised post-publication, tracked at
`github.com/pdf-association/pdf-issues`. Shapes worth noting because they recur in any
standard: a key attributed to the wrong version (`AA` to PDF 1.4 rather than 1.2); a
subtype value never specified at all (projection annotations); two tables giving different
definitions of the same key (`RC` in Tables 172 and 177); "number" used where "integer" is
meant, repeatedly; "string" used where "byte string" is meant; a required/conditional/
optional ambiguity (Type 3 FontDescriptor); "deprecated" without a version.

## Generalizes

- **Transcription is the only method that produces the specification's language.** Every
  other method in `grammar-inference.md` describes some implementation. That makes the
  transcribed model the yardstick that gives "this parser accepts more than the format" a
  truth value, in either direction.
- **Feasibility depends on the source artifact, not the standard.** The extraction worked
  because the master Word document and its stylesheet existed; the published PDF of the
  same standard was "extremely difficult" to extract from. Ask what form the specification
  exists in before recommending this.
- **Keep the model in a format that survives ordinary tooling.** The DSL-versus-TSV
  decision generalises directly: the artifact is queried far more often than it is
  authored, and the people querying it are not the people who built it.
- **Preserve the specification's ambiguity rather than resolving it.** A model that
  quietly disambiguates records someone's reading; one that carries the ambiguity forward
  makes it visible and reportable.
- **A model admits self-consistency checks the standard does not.** Reachability, type
  agreement between declared defaults and declared types, monotone version constraints,
  uniqueness. These find errors in the model *and* in the standard, and cost nothing once
  the model exists.
- **Ambiguous normative vocabulary is a findable defect.** Grep a specification for words
  that carry a requirement but have no defined test — "meaningful", "appropriate",
  "reasonable", "as needed" — and each hit is a place two implementations will differ.
- **Near-miss identifiers are producer bugs made visible by a closed vocabulary.** Any
  format with an enumerated key or tag set admits edit-distance detection over a corpus,
  and pairing it with producer metadata turns a count into an attribution.
- **Objects whose role is inferred from key presence rather than a type tag** can carry
  two roles at once. That is a general design flaw, not a PDF one.
- **The four zones.** Specification-not-implemented, extant data, the corpus you have, and
  the parser-accepts-but-nothing-writes region. The last is where the weird machines are
  and the third is what every corpus study actually measured.

## Specific

- Every number: 514 objects, 3,551 keys, 40 predicates, 5,891 "shall", 623 DVA
  differences, the 200,000-file corpus, the `/Subtype`-on-thumbnails amendment.
- The twelve TSV columns and the `fn:` predicate grammar are Arlington's design, not a
  general schema.
- The DVA comparison is a comparison of two models of PDF; nothing about it transfers to
  another format, and it says nothing directly about Acrobat's parser.
- The 3D/VR visualisation, the "net specification growth" histogram and its PDF 1.4
  counterexample are PDF-specific illustrations of general points.
- The schizophrenic-object mechanism as described depends on PDF dictionaries merging and
  on clause 12.5.6.19 permitting it in one case.

## Audit actions

- When asserting what a format requires, cite the model or the clause. For PDF, generate
  the object-level checks from Arlington rather than hand-writing them, and treat it as
  the specification of record **for the object model only**.
- Ask what form the specification exists in. A machine-processable master document is the
  precondition for transcription; a published PDF or a scanned standard is not.
- Enumerate the format's valid adjacent-token pairs from the model and test all of them. A
  delimiter handler that accepts a pair the format never produces is accepting more than
  the format, and this is a full-coverage test rather than a sample.
- List the objects whose type is not tagged — no `/Type`, no discriminator field, role
  inferred from which keys are present — and ask whether one object can satisfy two roles
  at once, and what the code does when it does.
- Run edit-distance detection over a corpus against the format's key vocabulary, and pair
  each hit with producer metadata. Then ask the parser what it does with a near-miss key:
  silently ignore, warn, or reject. Silent ignoring means the accept-set is wider than the
  format and the difference is invisible.
- Grep the specification for normative words with no defined test, and treat each as a
  guaranteed differential site.
- Run the model's own consistency checks: every object reachable from the root, declared
  defaults typed consistently with declared types, version constraints monotone along
  every link, identifiers unique.
- Where a corpus study is offered as evidence, ask which of the four zones it can and
  cannot see. A corpus measures the intersection of extant data with whatever collection
  process produced it, and says nothing about the specification-unimplemented region or
  the parser-only region.

## Rules

Rule 1 mostly, and Rule 3 through it. The whole artifact exists so that "the format
requires X" is checkable rather than recalled, which is what makes an
implemented-language-is-stronger-than-the-format finding statable. The adjacent-token-pair
coverage test is a direct Rule 1 instrument: it measures whether the lexer is more
permissive than the format needs. Rule 3 appears in the paper's own diagnosis — the ad-hoc
human reinterpretation of prose "results in multiple distinct parsers and malformed files
… that lead to non-interoperable implementations, parser differentials, and input
vulnerabilities" — and a shared machine-readable model is offered as the way to test for
agreement rather than assume it.

## Limits

- It is a **work in progress**, so titled, dated April 2021, and every count is "currently
  defines". The paper says outright that "not every relationship between objects has been
  captured, which implies the set of declarative functions (predicates) may not be
  finalized" and that "the total number of unique predicates required to encode all object
  and data integrity relationships in ISO 32000 is not known."
- **The model covers the DOM and nothing below it.** File layout, lexical analysis and
  tokenizing are named in Future Work as things it "could be extended to include" — they
  are not in it. Nor are content streams and their graphical operators, nor nested-format
  rules tying a PDF image dictionary's width and height to the embedded image data, nor
  FDF.
- **Arlington does not define the Type 4 PostScript calculator subset.** This is listed
  under Future Work as something a definition "would have helped" with.
- Legacy features from Adobe PDF 1.0–1.7 "have not been methodically captured," so the
  model may not reflect older extant data. PDF subset standards (PDF/A, /X, /UA, /E, /R,
  /VT, /VCR) are not captured. Commonly accepted extensions and well-known malformations
  are not captured. There are no cross-references from the TSV data back into the
  specification.
- The 623 DVA differences are against a PDF 1.7 model, so an unquantified share of them
  are legitimate PDF 1.7-to-2.0 changes, which the paper expected. Errors were found in
  both models. And DVA drives preflight, not Acrobat's parser.
- The extant-data validation found **one** requirement no writer honoured, not a class of
  them, and the 200,000-file corpus is described only by size — no provenance, no sampling
  method, no error rates.
- The PoC comparison tool is a proof of concept and flags legacy files falsely where PDF
  2.0 made previously optional font keys required, pending version-aware checking.
- The paper reports no measurement of what the model cost to build. It gives no
  person-hours or elapsed time anywhere.
- Internal inconsistencies: 79/80/70 normative references, 514/512/504 objects. Cite Table
  1 and the abstract, and expect the body text to disagree.

## Existing coverage

Two files draw on this paper: `references/grammar-inference.md` (the transcription method,
lines 121–147, and the Sources entry at 248–253) and `references/pdf-format.md` (the scale
figures at 8–12, the Arlington section at 106–117, the Type 4 remark at 138–141, and the
Sources entry at 187–189). `references/trust-chains.md:201` carries a Sources entry too.
`bibliography/index.tsv` also records `arlington-pdf-model` as a separate row for the
repository itself, and cites this paper as the corroborating source for the ISO
32000-1:2008 publication date.

**Supported.**

- pdf-format.md:8–10, the scale figures. Table 1 gives 1,002 pages, 5,891 "shall", 80
  normative references for ISO 32000-2:2020. "Hundreds when followed transitively" is the
  paper's 210 at the second level and 806 at the third — the tree could simply give those
  numbers, which are sharper and equally short.
- pdf-format.md:108–111 and grammar-inference.md:123–127, the model's size and shape: 514
  objects, 3,551 keys and array elements, about 40 predicates, several thousand rules
  ("over 5,000" in the abstract), tab-separated text, extracted semi-automatically from
  the ISO source tables and then manually checked. All from the abstract and Section IV.C.
- pdf-format.md:112–113 and grammar-inference.md:133–136, corpus validation producing a
  standard amendment. Section V.B, including the "de-facto specification" framing.
- pdf-format.md:115–117, the Black Hat talk claiming object streams may self-reference
  against `/Extends` being required acyclic. Section IV.B, verbatim in substance.
- pdf-format.md:93, nine basic object types. Section II.D.
- grammar-inference.md:130–132, the model as a yardstick that is not an approximation in
  either direction. Section II.B uses the word "yardstick" itself.
- grammar-inference.md:137–140, the DSL evaluated and rejected for tab-separated text
  because of ordinary tooling. Section IV.E. Two small softenings worth noting: the tree
  gives two of the three reasons and omits the first (maintaining a DSL *and* its
  toolchain against a still-evolving grammar), and the paper's position is "remains in
  TSV, still open to a DSL in the future" rather than a flat rejection.
- grammar-inference.md:141–143, generating per-object checks from the model rather than
  hand-writing them. Section V.B's PoC and the tree's own recommendation at
  pdf-format.md:178–179.
- grammar-inference.md:146, "only available where a specification exists in a
  machine-processable source." Section IV.C, strongly — this is one of the paper's
  clearest points and the tree states it well.

**Misattributed.** One, and it is the most consequential finding here.

- **pdf-format.md:140–141, "the Arlington model tells you what the subset is."** The paper
  says the opposite. Section VII, Future Work: "Arlington also does not define the small
  subset of PostScript defined for PDF Type 4 PostScript calculator function streams. Such
  a definition would have helped identify that [the Black Hat talk] uses invalid Type 4
  PostScript, while also assisting implementations reduce their 'attack surface' by
  replacing unnecessary full PostScript interpreters with optimized minimal
  implementations." The second half of the tree's sentence — a minimal Type 4
  implementation being far less surface than a general PostScript interpreter — is
  supported and is exactly the paper's own argument. The first half asserts a capability
  the model explicitly does not have, and an auditor who follows the reference will find
  nothing. Proposed replacement: "…far less surface than a general PostScript interpreter;
  the Arlington model does not define that subset, and its authors name defining it as
  future work precisely so implementations can shrink to it."
  `bibliography/mentions.md:222` already flags this fragment as a result-kind attribution
  to check.

**Overstated.**

- pdf-format.md:112–113, "it found **requirements** essentially no writer honoured". The
  paper reports one: the `/Subtype` key for thumbnail images (Section V.B and footnote
  12). Singular. The parallel passage at grammar-inference.md:136 gets this right — "a
  requirement that essentially no writer honoured" — so the fix is to match it.
- pdf-format.md:111–112, "Benchmarked against Adobe's proprietary DVA definition it
  surfaced hundreds of technical differences." Numerically supported (623 across 118
  objects) but the framing carries an implication the source refuses twice: DVA models PDF
  1.7 and Arlington models PDF 2.0, so some share of the 623 are expected version changes;
  errors were found in both models, not only DVA; and DVA governs preflight, not Acrobat's
  parser. As written the sentence reads as "Arlington caught Adobe out", which the paper
  is careful not to say.
- grammar-inference.md:130–132, the model as "the yardstick both directions are measured
  against," unqualified. True for the object model, which is what the paper delivers. Not
  true for lexing, file layout, cross-reference structure, content streams, filters, or
  the Type 4 subset — all named as absent. pdf-format.md:178 gets this right by saying
  "object-level checks"; grammar-inference.md does not carry the qualifier, and it is the
  file a reader reaches when the format is *not* PDF.

**Not found in this source.**

- grammar-inference.md:145, "this is **months of expert time**." The paper gives no
  duration, no person-hours, and no team size anywhere. The claim is plausible and
  probably true; it is not in this source and should either be dropped, softened to what
  the paper does say ("a semi-automated process combined with significant manual checks
  and edits" by file-format experts, still ongoing at publication), or attributed
  elsewhere.
- grammar-inference.md:146–147, "the model needs an owner or it drifts out of step with
  the standard it was derived from." Not stated. The nearest support is incidental:
  Levigo's competing model "has not been updated in 7 years and the DSL definition for PDF
  is not available" (Section III), which is evidence of exactly this failure mode but is
  not offered as a claim about ownership. If the tree wants the point, cite the Levigo
  observation for it.

**What the tree could still take.** This paper is under-mined relative to how much it
contains. Five items, in order of how much they would change an audit.

- **Near-miss key detection.** Arlington plus Damerau–Levenshtein over a corpus, with
  producer metadata attached to each malformation, is a concrete and cheap audit action
  for any format with a closed key or tag vocabulary — and the follow-up question ("what
  does the parser do with a near-miss key?") is a pure Rule 1 question about accept-set
  width. `/BlackIs1` versus `/Blackls1` is also a homoglyph case, which connects to the
  material in `differentials.md:179`. Nothing in the tree covers any of this.
- **Schizophrenic objects.** "List the objects the format does not require to carry a type
  tag" is a one-line audit action with a stated consequence (merged dictionaries, and the
  paper's own suggestion of use-after-free in the handling code). The general form — a
  role inferred from key presence rather than declared — belongs in `format-design.md` or
  `grammar-classification.md` as a red flag, and the PDF instance in `pdf-format.md`.
- **The adjacent-token-pair coverage test.** Deriving every valid token pairing from the
  model and testing all of them, to establish that delimiter handling is "not more
  permissive" than the format requires, is a full-coverage lexical test rather than a
  sample. It is the sharpest concrete thing a machine-readable model buys and the tree
  does not mention it. SafeDocs' Compacted Syntax PDF test is the named artifact.
- **Ambiguous normative vocabulary as a defect class.** "Meaningful" versus "shall" is a
  clean, portable test for whether a requirement can be codified at all, and the model's
  choice to preserve the ambiguity rather than resolve it is the honest handling. This
  belongs near `format-design.md`'s treatment of specification quality and would give Step
  1's "name the artifact that defines the format" a follow-up question.
- **The four zones of Figure 1**, and specifically the
  parser-accepts-but-no-writer-produces zone being named as the weird-machine region by
  the format's own steward. It is a compact way to say what a corpus study can and cannot
  establish — relevant wherever the tree leans on corpus results
  (`filters-and-detectors.md`, `pdf-format.md`'s PolyDoc paragraph,
  `grammar-inference.md`'s under-approximation section).

Two smaller ones: the **self-consistency check list** for a machine-readable model
(reachability, type agreement, monotone version constraints, uniqueness), which
`grammar-inference.md` could add beside its corpus-validation paragraph since it finds
errors in the standard as well as in the model; and the **net specification growth**
metric, with its stated caveat that counting keys misses implementation difficulty — a
cheap answer to "has this format got worse?" that the tree currently has no way to
address.
