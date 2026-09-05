# huntsman-geometry-2020

## What it is
Huntsman and Robinson's conceptual paper (arXiv 2001.04952, LangSec / IEEE SPW 2020, DARPA
SafeDocs) proposing that goal-directed file transformations — "eliminate unsafe syntax",
"convert to a normal form", "parsimoniously patch a known vulnerability" — be modelled as
motion in a principal bundle: a base space X of semantically distinct files carrying a
distance, a group G of invertible syntactic transformations acting on the fibers over it,
and a connection splitting every move into a "vertical" component that is syntactic and
invertible and a "horizontal" component that is semantic and generally not. Section III
generalizes bundles to fibrations so that lenses and Grothendieck fibrations fit the same
picture, and surveys dissimilarity measures — tree edit distance on ASTs, sequence metrics
on parser traces, an order metric on parser-error ontologies, a categorical Wasserstein
metric on quivers — that could supply the geometry. The paper is explicitly a framework
and not a tool or a study: §IV concedes that "even slightly nontrivial examples are
intractable to explicitly analyze with this framework" and states that its purpose is to
inform the engineering of transformation frameworks. There is no implementation, no
corpus, no measurement and no evaluation; the only worked calculation is an ASCII toy in
§II-B2.

## Claims and figures
- **A repair is two transformations composed, and only one is reversible** (§I). The
  paper's motivating example is that `pdftk` will produce a valid PDF from a malformed
  file with an abbreviated header and missing data about both the length of the page
  content stream and the cross-reference table, while simultaneously rewriting "abstractly
  irrelevant details of concrete syntax such as whitespace." Huntsman and Robinson model
  this as the composition of an explicitly invertible syntactic transformation with a
  non-invertible semantic one, and argue the two should be separated and the syntactic one
  recorded. The pdftk behaviour is cited from §2 of Whitington's *PDF Explained*, not
  measured here.
- **Sugar-neutrality** (§II-A): syntactic sugar — variant spellings of a token, `case` or
  `elseif` in source — "should be accommodated and potentially preserved in a file at the
  outset of a transformation, but ... should not be introduced during a transformation."
  Slide 20 of the companion deck states it as: transformations should handle sugar but not
  introduce or eliminate it. The paper's route to enforcing this is normal forms, citing
  Pombrio and Krishnamurthi's "sugaring is a compilation process."
- **Invertibility by ancillae** (§I, worked on slides 17–20): each atomic edit records its
  own inverse in-band. The example is the invalid PDF delimiter `objend`, transformed as
  `objend` ⇒ `objend % objend -> endobj` ⇒ `endobj % objend -> endobj`. PDF comments open
  with `%` and end at an end-of-line marker outside strings or content streams (ISO
  32000-2 §7.2.4). Footnote 5 credits P. Wyatt for the observation that `objend` is
  invalid but "can be seen on occasion in the wild."
- **Format redundancy is the size of a CST equivalence class** (§II-A): the set of
  concrete syntax trees corresponding to one abstract syntax tree "carries both
  group-theoretical and language-security theoretical significance, as it indicates
  redundancy in a format." Slide 23 names PDF's xref table as the example, parenthetically
  "(which nobody trusts)."
- **Where invertibility is lost in a parse pipeline** (§II-B3): parsing to a CST is
  invertible if it is actually performed; parsing directly to an AST, or transforming a
  CST to an AST, is "obviously very far from invertible"; the AST-to-DSG step is generally
  invertible or can be made so with minor annotations. A *derived syntax graph* is the AST
  cross-linked with semantic edges — for PDF, indirect objects joined to their xref byte
  offsets and trailer data; for a compiler, the control flow graph (Fig. 4).
- **The engineering recommendation** (§II-B3): manipulate the DSG compositionally —
  restructure, decompose, locally perturb — then unparse it back to the AST, because only
  the local ASTs need be compared for the geometry, and AST edit distances are far cheaper
  than DSG ones.
- **Checksums obstruct normalization; cross-references do not** (§III-A, slides 38–39):
  simple structural dependencies such as cross-references can be handled with a derived
  graph, but "complex structural dependencies such as checksums can obstruct ad hoc
  solutions" for transforming to a normal form. Lenses are offered as the principled
  compositional alternative that transports a modification to a file into its normal form,
  with the note that lenses have been synthesized only "at small scale" from
  specifications and translation examples (Miltner et al., Maina et al.).
- **Cost of the metrics** (§III-C1, footnote 18): the best known tree edit distance on
  rooted labeled ordered trees is cubic (Demaine et al.), a strongly subcubic algorithm is
  unlikely to exist (Bringmann et al.), and edit distance on DSGs would be considerably
  more expensive than on ASTs.
- The stated purpose of normalization (§III-A) is to produce "simpler, unambiguous (i.e.,
  not polyglot or schizophrenic) files"; slide 3 states the motivation as "input ambiguity
  = vulnerability."

## Generalizes
Four things hold beyond PDF and beyond this formalism.

**A repair pass is two transformations and only one is reversible.** Splitting an edit
into the part that re-spells concrete syntax and the part that invents or deletes semantic
content is a distinction any normalizer, sanitizer or recovery path can be held to. It is
the sharper version of a point the corpus already makes about recovery: the finding is not
merely that a repair path exists, but that its cosmetic and its content-inventing edits
are bundled, so a before/after diff cannot tell you which changes were semantic.

**Sugar-neutrality is a checkable property of a transformer.** A transformation must not
emit a construct it was not given. This is stronger and cheaper to test than "the output
is valid": collect the construct vocabulary of the input and of the output and difference
them; a construct appearing only in the output means the transformer widened the language
on its own initiative, and downstream readers now see something no sender sent.

**Format redundancy is a countable quantity.** For a given abstract value, how many
distinct byte encodings does the format permit? That number is the differential surface,
and it applies to any format with more than one spelling of a fact — BER's non-minimal
lengths, JSON's number forms, XML's namespace prefixes. Asking for it is more useful than
asking whether a format is "ambiguous."

**The shape of a cross-element dependency decides whether normalization is tractable.**
Pointer-like dependencies (offsets, cross-references, IDs) can be normalized by rewriting
a graph and re-deriving them. Derived-value dependencies (checksums, digests, signatures)
cannot, because changing anything upstream invalidates them and recomputing them destroys
the authentication they existed to provide. This is a useful triage question before anyone
recommends "normalize the input."

## Specific
The bundle, connection, fibration, moduli-space and Grothendieck material is mathematical
scaffolding, and the paper concedes it does not compute. The ASCII toy of §II-B2 — the
alphabet {0, 32..126}, cyclic shifts, and the observation that changing the atomic
vertical step from a unit shift to a shift by 31 makes delete-and-reinsert stop being
optimal — is a demonstration that the formalism has content, not a technique. PDF's `%`
comment syntax as the ancilla carrier, the `objend`/`endobj` example, the
Zhang–D'Hollander hammock-graph control-flow normal form and the structured program
theorem, and the Wasserstein-metric-on- quivers proposal are all format- or
domain-specific and transfer nothing on their own.

## Audit actions
- When the code under audit repairs, normalizes or sanitizes rather than rejecting, split
  its edits into two lists: those that only change the spelling of something already
  present, and those that supply, delete or recompute content. Report the second list as
  the accepted-language change it is — a document leaving that stage was not sent by
  anyone.
- Ask whether the transformer can emit a construct absent from its input. A "yes" is a
  finding independent of whether the output is valid, because it means the output language
  is not a subset of the input language and the pair is a differential.
- Count the format's distinct encodings of one abstract value where the format is under
  the project's control, and report the count in Step 2 as a concrete measure of
  redundancy.
- Before recommending normalization, classify the format's cross-element dependencies. If
  they are pointers, a normalizer is feasible; if any of them is a checksum, digest or
  signature, say what happens to it and expect the answer to be that normalization and
  authentication cannot both be preserved.
- Where a pipeline goes bytes → CST → AST → graph, note where it stops being invertible.
  Any design that re-serializes for comparison, signing or verification needs the CST, and
  a parser that goes straight to an AST cannot support one.

## Rules
Rule 3 principally: a normalizer sits between two components and its output language must
be one both agree on, and the paper's whole subject is what a transformation does to that
agreement. Rule 1 secondarily, in the "eliminate nondeterministic syntax" goal — the point
of a normal form is a weaker accepted language. Rule 2 only obliquely: the paper's
transforms run over an already-parsed representation and say nothing about the recognizer
boundary.

## Limits
No implementation, no corpus, no measurement, no evaluation of any format. The paper does
not claim otherwise; §IV states that the framework's own examples are intractable to
analyze explicitly and that its value is conceptual. The pdftk behaviour is quoted from a
book. The invertibility requirement, which is the paper's central engineering claim, is
imposed by the choice of mathematical model rather than derived from a security argument;
footnote 3 concedes monoidal fibrations might circumvent it and slide 37 answers only
"maybe, but trading simplicity for generality is not a good start." The ancilla technique
is shown on exactly one PDF delimiter and is silent about the consequence of writing
input-derived text into an in-band comment field, which is itself an in-band signaling
hazard the paper does not consider. Lens synthesis is cited as achieved at small scale by
others; nothing is synthesized here. Nothing in the paper claims that any transformation
preserves a security property, and there is no threat model for the transformer itself.

## Existing coverage
`format-design.md` already states the strongest form of the normalization recommendation —
"Canonical encoding required, and non-canonical encodings *rejected* rather than
normalized. Normalization creates a second representation and therefore a second parser" —
and its "one authority per fact" rule is the design-time version of this paper's
redundancy observation. `filters-and-detectors.md` recommends transforming rather than
inspecting, parsing and *regenerating* from the validated parse so that cavities and
dialect quirks do not survive the round trip, and names sharing one grammar between filter
and consumer. `trust-chains.md` has "Recovery is a second dialect" — a repair path is
unspecified, is entered exactly on inputs an attacker chose, and should produce a
differently-typed result — plus the cavity measurement and the graph-validator stage that
this paper's DSG corresponds to. `differentials.md` and `json-format.md`,
`protobuf-format.md`, `xml-format.md`, `lua-idioms.md` all carry the
sign-the-bytes-never-the-re-serialization rule, which is the checksum obstruction from the
other side. `shotgun-parsers.md` recipe 6 already says a front-end must reject and not
rewrite, citing the IE8 response-rewriting mistake. Nothing in the tree currently states
sugar-neutrality, the two-part decomposition of a repair edit, or the
CST-equivalence-class redundancy measure. No reference file mentions bundles, fibrations,
lenses, connections, derived syntax graphs, or tree edit distance.
