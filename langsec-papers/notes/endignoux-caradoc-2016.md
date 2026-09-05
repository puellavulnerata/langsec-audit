# endignoux-caradoc-2016

## What it is

Endignoux, Levillain and Migeon (École Polytechnique, EPFL, ANSSI) attack PDF at the
level below where the PDF security literature usually starts: not JavaScript, embedded
objects or features, but the syntax and file structure that every higher analysis is
built on. Three pieces of work. They hand-craft malformed and ambiguously-specified
files and diff six PDF readers on them, uncovering crashes, CPU exhaustion and rendering
divergence. They then define a restricted PDF — an LR(1) grammar plus structural rules
that make a file parseable linearly, without consulting the cross-reference table — and
a type checker that infers each object's type from its position in the object graph
rather than from any tag on the object. Finally they implement both in OCaml as Caradoc
(ANSSI-FR/caradoc, open source) and run them over 10,000 real-world files. The stance is
explicitly whitelist rather than blacklist: propose a subset that can be reliably parsed,
rather than enumerate the unsafe parts.

## Claims and figures

**Reader divergence (Section 4).** Six readers tested — Adobe Reader, Evince, Foxit
Reader, SumatraPDF, and the viewers embedded in Chrome and Firefox — the authors noting
the list is not exhaustive. Across 17 tested syntactic and structural features (Figure 9):
at least one reader crashed on 4; at least one exhausted all CPU on 3; readers were
mutually inconsistent on 12; behaviour was non-conforming with respect to the standard on
13. Individual results:

- **Outline cycles (4.1).** The document outline is a tree stored as a doubly-linked
  list with parent back-pointers. Ill-formed outlines containing cycles made most readers
  loop indefinitely on at least one file. The authors' verdict is against the format: the
  intended structure is a tree, neither the data structure nor the implementation notes
  enforce it, and a flat array of children would have been both more appropriate and
  easier to parse.
- **Duplicate dictionary keys (4.2).** The specification says keys shall be unique. None
  of the tested software reported an error; all of them bound the key to the second value.
- **Name escapes (4.2).** `#xx` denotes a byte by hex code. When `#` is not followed by
  two hex digits the escape is invalid, but most readers do not report it, and the
  standard does not say what to do — the authors note in a footnote that one could reject
  the character, the name, the object, or the file. `/Foo#7/Bar` is read by some readers
  as one name and by others as two, which let them build a file with totally different
  interpretations across readers.
- **Generation numbers (4.3).** When no object matches the object/generation pair, some
  readers discard the generation number and match on object number alone. Generation
  numbers must lie in 0..65535, yet with `7 -2 R` referring to `7 -2 obj` most readers
  recognized the target. 65535 is reserved for free objects; used for an in-use object,
  some readers reported a deleted object and others resolved the target.

**No generated parsers in the field (4.4, Discussion).** The authors found no open-source
PDF parser relying on lexer and parser generators; every implementation is ad hoc. The
ISO specification describes the format in English prose and supplies no BNF.

**Reconstruction is licensed but not specified.** The companion deck quotes ISO
32000-1:2008 annex C.2 directly: "When a conforming reader reads a PDF file with a
damaged or missing cross-reference table, it may attempt to rebuild the table by scanning
all the objects in the file." The standard permits the recovery path in one permissive
sentence and defines none of its behaviour, which is why the restricted format rejects
rather than rebuilds. The deck also cites over 500 vulnerabilities reported against Adobe
Reader since 1999, from cvedetails.com.

**The restricted format (Section 5.1).** Targeted at LR(1) so it can be fed to Menhir or
yacc/bison; built with ocamllex and Menhir. Files must parse linearly from the start,
so: no incremental updates, no linearization, no object streams. Comments are removed,
because they hold arbitrary bytes and are what polyglot constructions live in. The six
PDF whitespace characters are cut to four — space, tab, LF, CR — the authors singling out
NUL as a character an implementation may confuse for an end-of-string marker even though
they found no error attributable to it. Generation numbers are forced to zero. Every
object must be used except object 0, and object numbers must form a single contiguous
range from zero. Cross-reference positions must point at the corresponding objects, and
`/Length` must equal the byte count between `stream` and `endstream`. Encoded stream
content may not contain PDF keywords such as `endstream` or `endobj`, which defangs
parsers that scan for the keyword instead of honouring `/Length` (Wolf's result); the
restriction costs nothing because rewriting through a filter such as `/ASCIIHexDecode`
removes them.

The grammar difficulty worth recording: `[1 2 R]` is a one-element array holding a
reference and `[1 2]` is a two-element array of integers, so after reading two integers
the parser does not know whether it is mid-reference. Non-trivial rules discriminate the
two, and the problem is confined to arrays because that is the only context in which a
sequence of integers is allowed.

**Type checking (Section 5.2).** PDF's `/Type` attribute is optional in most cases, so
the type of an object cannot be read off the object; it has to be inferred from the
context in which the object is used. Caradoc does a breadth-first traversal of the object
graph from the trailer, propagating type constraints through references; each object is
unknown, inferred, or checked, and a conflicting constraint or a non-compliant object
stops the algorithm and rejects the file. Complexity is linear in the number of edges.
Where a child could be either of two types — page or page-tree node — the object is
inferred as a sum type resolved at checking time, which works without backtracking
because a discriminating attribute (a name, integer or boolean) always exists: `/Type` is
`/Page` for a leaf and `/Pages` for an internal node. The type vocabulary is basic types,
enumerated types, classes (dictionaries with named mandatory and optional attributes),
homogeneous arrays, optional arrays (a lone `/Filter` may be written bare or as a
one-element array), tuples, arrays of tuples (name trees flatten pairs into a
one-dimensional array), and homogeneous dictionaries.

The limit of the formalism is stated: page dimensions may be *inherited* from an ancestor
in the page tree, so the attribute is mandatory for the page but optional on every
individual object, and a local algorithm cannot check it. The authors' two options are to
mark it optional and validate the path constraint separately, or to amend the
specification so the rule is locally checkable.

**Corpus results (Section 6).** 10,000 files gathered from a search engine, one query per
randomly chosen English dictionary word; the authors name the biases themselves (correct
files are likelier to be indexed, documents skew English, the engine may favour
high-quality content). Version spread across the whole range 1.0–1.7, with 1.4 at 32.2%,
1.5 at 23.6%, 1.3 at 19.7% and 1.6 at 15.6% (Figure 13); most files hold between 50 and
300 objects (Figure 14).

- The relaxed parser read 8,993 of 10,000; 478 were encrypted and 529 had unrecovered
  syntax errors (Figure 12).
- Direct validation: the strict parser accepted **1,465** files, of which **536**
  type-checked, and graph checking found no error in any of those (Figure 15).
- Why the rest failed the strict parser (Figure 17): incremental updates **64%**, object
  streams **35%**, free objects **29%**, encryption **5%**; **76%** of files used at least
  one of them. Update counts per file (Figure 16): none 36.2%, one 43.1%, two 18.3%,
  three 1.3%, four 0.4%, five or more 0.8%.
- Normalization — the relaxed parser plus a rewriter that drops objects unreachable from
  the trailer and renumbers contiguously — recovered **8,993 of 10,000** files into the
  restricted format (6.3).
- After normalization (Figure 19): **1,429** files type-checked and **1,391** produced a
  type error; graph checking found no error in 1,427 of the 1,429, so **2** files had
  graph-level defects (6.5). Both were outline structures: in one, every outline node
  named the root as its `/Parent`; in the other the list was singly linked, `/Next`
  present with no `/Prev`.
- Type coverage: 165 types including 108 classes, chosen by working up from LaTeX-produced
  files and then adding widespread types seen in the corpus. In the majority of files the
  types of more than 90% of objects were inferred (Figure 18, over 7,597 files).
- Filters in use over the 8,993 (Figure 20): `/FlateDecode` 98.2% (the only one Caradoc
  supports), `/DCTDecode` 49.5%, `/CCITTFaxDecode` 14.2%, `/ASCII85Decode` 5.4%,
  `/LZWDecode` 3.5%, `/JBIG2Decode` 2.7%, `/JPXDecode` 2.6%, `/ASCIIHexDecode` 1.0%,
  `/RunLengthDecode` 0.1%.

**Why benign files fail type checking (6.4, Discussion).** Two causes traced, neither
malicious. The 14 predefined fonts have a set of additional attributes the specification
requires be all present or all absent, and files were found carrying only some. And
misspellings: `/Blackls1` with a lowercase L for `/BlackIs1` with a capital i, and
`/XObjcect` for `/XObject` — the authors observe that the specification is itself
distributed as a PDF set in a sans-serif face in which the two letters are hard to tell
apart. Version-conditional type constraints were not checked at all, because readers
implement features without checking the declared version.

**Ad hoc extensions (6.3).** Files were found declaring in-use objects at offset zero
rather than using the free-object syntax; the bug was common enough that the relaxed
parser gained an option to accept it. Other such options exist; the authors did not try
to correct every mistake.

**Against the blacklist tools (Section 8.1).** JHOVE's PDF-hul module checks
well-formedness syntactically and some document-level criteria, but treats non-supported
structures as valid by default. The authors built an ill-formed file that crashed some
readers and which PDF-hul nonetheless reported "well-formed and valid." Caradoc flags
non-supported types as suspicious by default.

**On prior verified work (Section 4).** Bogk and Schöpl's Coq PDF parser forbade
recursive update structures by registering the positions of tables already explored, at a
cost of 500 additional lines of proof; their parser handled only a basic subset of the
syntax and validated neither compression nor relationships between objects.

## Generalizes

- **The cost of a defined subset is a measurable quantity, and you should measure it
  before recommending one.** Caradoc's Figure 17 is the template: for each construct the
  subset excludes, what fraction of real artifacts use it. Their answer — 76% of files
  used at least one forbidden construct, incremental updates alone accounting for 64% —
  is what turned the design from "deploy the strict parser" into "deploy a normalizer in
  front of the strict parser." The recommendation to recognize a subset is not usable
  until this number exists for the project's own traffic.
- **Normalize in an untrusted stage, validate in the trusted one.** The architecture is a
  relaxed reader that rewrites into the restricted language, running in an isolated
  environment — the authors suggest at a network boundary — followed by a strict validator
  that is the only component anyone has to trust. The property the normalizer must have
  and cannot easily be given is semantic non-destructiveness; see Limits.
- **Where an element's type comes from its position rather than from a tag on it,
  element-local validation cannot type anything.** A pass that iterates the object list
  and checks each object against its declared type is checking a declaration the format
  does not require and does not enforce. The validator has to traverse from a root and
  propagate constraints inward. Ask which shape the code has.
- **A partial type model silently stops traversing.** An `any` placeholder for an
  unimplemented type terminates the walk at that node, so everything reachable only
  through it is never examined. The reportable quantity is therefore the *fraction of
  elements actually typed*, not the pass/fail verdict — Caradoc reports over 90% for most
  files, which is also an admission that under 10% went unchecked.
- **Whether an unmodelled construct defaults to valid or to suspicious is the whole
  security property of a structural validator.** Two tools with the same coverage and
  opposite defaults return opposite verdicts on the same file, and PDF-hul returning
  "well-formed and valid" on a file that crashes readers is the demonstration.
- **Choose representations whose well-formedness is locally checkable.** A tree encoded
  as a doubly-linked list with parent pointers requires a global consistency pass, admits
  cycles, and hangs naive consumers; a flat array of children makes the tree structural.
  This transfers to any format expressing a tree, a DAG or an ordering through mutual
  references.
- **An inherited attribute defeats per-element rules.** A requirement that can be
  satisfied by any ancestor is not a property of the element, so either the rule is
  restated as a path property with its own pass, or the format is changed so it becomes
  local.
- **Ambiguity from juxtaposition with no discriminator.** A reference written as
  `int int R` inside a context where bare integers may also appear means the meaning of a
  token depends on lookahead. It is tractable here only because the ambiguity is confined
  to one production. The general form is the discriminator rule: tag alternatives with a
  fixed marker read before the operands.
- **Structural type errors have a substantial benign base rate.** 1,391 of 8,993
  normalized files failed type checking, and the causes traced were specification
  non-compliance and typos, not attacks. Any detector keyed on structural type errors
  inherits that rate.
- **A specification distributed as rendered prose generates parser-visible divergence.**
  `/BlackIs1` became `/Blackls1` because the reference is typeset in a sans-serif face.
  This is an argument for a machine-readable model of the format as the artifact of
  record.

## Specific

- The particular restrictions: no incremental updates, no linearization, no object
  streams, four whitespace characters, comments stripped, generation numbers pinned to
  zero, contiguous object numbering from zero, no PDF keywords inside encoded stream
  content.
- The `#xx` name-escape ambiguity and the three generation-number behaviours; the
  `[1 2 R]` versus `[1 2]` array ambiguity. All facts about PDF's concrete syntax.
- The filter-usage and version distributions, the update-count distribution, and the
  object-count range.
- The outline's doubly-linked-list encoding, and the specific graph defects found.
- Which six readers were tested.
- `/Length` versus scanning for `endstream`.

## Audit actions

- When recommending a defined subset for any format, produce the Figure 17 table for the
  project's own corpus: per excluded construct, the fraction of real inputs that use it,
  and the union. Report the union as the rejection rate the recommendation costs.
- Where a strict recognizer would reject too much, look for the normalize-then-validate
  split rather than loosening the recognizer, and then ask the two questions that split
  raises: does the normalizer run somewhere its compromise is contained, and what
  evidence exists that it is semantically non-destructive?
- Find the code that decides an object's type. If it reads a declared type field, check
  whether the format requires that field — in PDF it usually does not — and whether the
  declaration is cross-checked against the object's contents.
- For a structural validator, find its default for constructs it does not model, and
  report the default as a finding in its own right. Grep the type or schema table for a
  catch-all entry and see what the walker does when it hits one.
- Measure and report the fraction of elements the validator actually visited, not just
  its verdict. A validator with a placeholder type has unvisited subgraphs by
  construction.
- Grep for readers that locate the end of a variable-length blob by scanning for its
  terminator keyword rather than using the declared length, and for the reverse; where
  both exist, that is the differential.
- For any format encoding a tree or DAG through mutual references, ask where the cycle
  check is. `most readers looped indefinitely` is the observed consequence when it is
  absent.
- Where a validation rule can be satisfied by an ancestor rather than the element, check
  that a separate pass evaluates it; a per-element check will pass files the rule forbids
  and fail files it permits.
- Diff a panel of readers on hand-crafted structural malformations rather than on random
  mutation. Seventeen targeted features produced disagreement on twelve.

## Rules

- **Rule 1.** The restricted grammar is the weakening move applied to a format the
  project does not control: strip the constructs that force the recognizer to be stronger
  (the offset table, the update chain, nested object streams) so that the remaining
  language is linearly parseable and generator-friendly.
- **Rule 2.** The whole architecture is full recognition before processing at artifact
  level — syntax, then type, then graph, with rejection at each — and the type and graph
  passes are the part everyone omits. The `any` placeholder is the honest statement of
  where recognition stops.
- **Rule 3.** The reader-divergence results are Rule 3 evidence: duplicate keys, name
  escapes and generation numbers are three places where the specification does not fix
  the meaning and every implementation chose for itself.

## Limits

- **The corpus is not a random sample and contains no malware.** 10,000 files from
  single-word search-engine queries, with the biases the authors name. Nothing in the
  paper is a detection result, and none of the malformation counts can be read as
  distinguishing malicious from benign files.
- **The reader panel is six, chosen non-exhaustively.** Figure 9's counts are per tested
  *feature* and phrased as "at least one reader," so they give no per-implementation rate
  and no denominator for an individual reader.
- **The type model is incomplete and the paper says so**: 165 types, no JavaScript, no
  multimedia, no logical document structure, no version-conditional constraints, and only
  `/FlateDecode` among nine filters. The 1,391 type-check failures therefore mix model
  gaps with genuine file defects and cannot be split by the data given.
- **"Type checked" does not mean "fully examined."** Inference stops at `any`, and
  objects reachable only through such a node were never traversed.
- **Normalizer non-destructiveness is unproven.** It was checked manually, on a restricted
  set of files, by opening them in readers and comparing the rendering. The authors claim
  "good confidence," not correctness, and there is no automated equivalence check.
- **Graph checking yielded 2 findings in 8,993 files.** That is a statement about benign
  data only; it is not evidence about the checker's yield on crafted input, and it is not
  a base rate for graph defects generally.
- **No performance numbers**, no false-positive analysis against an operational
  deployment, and no proof that the grammar is unambiguous — the target is LR(1) and the
  grammar is fed to Menhir, but the paper prints neither the grammar nor its conflict
  status, pointing at the repository instead.
- **The uncovered bugs are described, not identified.** They were reported to Adobe PSIRT
  (tickets 3939–3942) and Poppler (bug 91414) and were under review; no CVEs are claimed.
- Results are against PDF as of ISO 32000-1:2008 and readers as of 2016. The
  generation-number and duplicate-key behaviours in particular are a 2016 snapshot.

## Existing coverage

- `pdf-format.md` already names Caradoc — as the strict end of the PolyDoc tool panel —
  but does not cite this paper. It covers incremental updates and `/Prev` chaining,
  hybrid-reference files, cross-reference reconstruction, the two cross-reference
  dialects, `/Length` as an indirect reference, the acyclic edge sets including outline
  `/Next` and `/Prev`, the ten stream filters, and the parser-versus-validator
  distinction — asserting without a figure that "a PDF tool matching the specification
  exactly would reject a large fraction of real-world documents," which is exactly the
  claim Caradoc's Figure 17 quantifies. It also already records that a declared `/Type`
  and an object's contents can disagree. One correction it can take: that file says "ISO
  32000 does not define this at all" of reconstruction, and annex C.2 does mention it —
  permissively, in one sentence, defining nothing, which is a sharper way to make the same
  point.
- `trust-chains.md` (The last stage is a graph validator) has the four rule shapes —
  required fields, referent type permitted, value constraints, acyclicity — and the
  recommendation to generate them from a machine-readable model. Caradoc's contribution
  on top is the inference direction when the format supplies no tag, and the coverage
  measurement when the model is partial.
- `format-design.md` (What to recommend, items 2 and 6) already recommends making
  cross-references opaque and tagging alternatives with a discriminator read before the
  operands; the outline-as-array critique and the sum-type resolution are instances.
- `filters-and-detectors.md` (Malformation is a signal with a base rate; Disagreement is
  the stronger signal) covers the benign-base-rate and panel-disagreement arguments;
  Caradoc supplies a second, independent benign base rate for structural *type* errors,
  and the PDF-hul default-to-valid example, which that file does not have.
- `context-sensitivity.md` (The informal tests, question 3) is the general statement that
  Caradoc's inherited-attribute case instantiates; `differentials.md` covers duplicate
  keys only through the format files.
- Duplicate keys are treated in `json-format.md`, `yaml-format.md`, `cbor-format.md`,
  `python-idioms.md`, `javascript-idioms.md`, `rust-idioms.md`, `lua-idioms.md` and
  `grammar-classification.md` (which recommends forbidding them rather than defining a
  precedence rule) — but nowhere for PDF.
- Parser generators are discussed in `parser-combinators.md` and `peg-packrat.md`;
  neither records the finding that no open-source PDF parser used one.
