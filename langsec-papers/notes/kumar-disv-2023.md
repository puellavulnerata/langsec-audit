# kumar-disv-2023

## What it is

Ashish Kumar and Gang Tan (Penn State) with Bill Harris (Galois) present DISV, a Domain
Independent Semantic Validator: a declarative language for stating the *semantic* rules a
file format's specification imposes on a document as a whole, plus an engine that checks a
file against such a statement. Their premise is that receivers validate syntax and almost
never validate the global obligations the specification also states — the paper's running
example is that an SVG `use` element may reference another `use` or a `symbol` via `href`,
that the referent's attributes are inlined when rendered, and that the specification
therefore requires the reference graph be acyclic, "unfortunately, this property is not
verified by an SVG data receiver", so a cycle sends the renderer into infinite recursion.
The difficulty they identify is that these properties are *global*: no per-element check
discharges them. DISV assumes only that a file encodes a set of objects, each with fields,
some of which are links to other objects, and reduces every such property to a question
about a labelled graph. A format-specific front end converts a file into a JSON
intermediate representation of objects with unique IDs; a specification names a subgraph,
defines attributes and quantifier sets over it, and states properties in the first-order
logic of graphs. Nine properties across PDF, HTML and SVG are demonstrated, including one
that detects a published PDF certification attack.

## Claims and figures

**The three-part specification language (Section IV).** A *graph specification* selects
which objects and links from the IR form the structure, and DISV distinguishes `Tree`,
`Ordered Tree`, `Forest` and `Graph`, checking that the selected structure actually is
what was claimed. *Semantic definitions* introduce attributes — synthesized (computed
bottom-up from children) or inherited (computed top-down from the parent), in Knuth's
attribute grammar sense — and quantifier sets of nodes or of edges. *Semantic properties*
are first-order formulas over those sets, universally and existentially quantified, with
one addition: a `PATH(src, edge_set)` predicate for the nodes reachable from a source,
which buys connectivity-style properties that first-order graph logic cannot otherwise
express.

**Required-and-inheritable, the worked example (Section IV-A, Fig. 3).** PDF designates
keys as "Required" and/or "Inheritable". `Resources` and `MediaBox` are both, meaning a
page-tree leaf satisfies the requirement if the key is defined on the object *or on any
ancestor of it* in the page tree. DISV expresses this as an inherited boolean attribute
per key, initialized at the root by `iskeydefined`, propagated to each child as the
disjunction of the parent's attribute with `iskeydefined` on the child, and asserted
`True` at every leaf. The whole specification is Fig. 3, 32 lines by the deck's tally.

**Architecture (Section III, Fig. 1).** Front ends exist for HTML and SVG; for PDF the
front end is a parser generated from a DaeDaLus definition, DaeDaLus being a format
definition language for data-dependent grammars, whose parse results are converted to the
IR. DISV reads the specification first, extracts the set of keys it mentions, and stores
only those key-value pairs from the file — so the specification determines how much of the
document is even materialized.

**Cost, stated as a formula (Sections V and VII-A).** Total running time is O(s + nD + n^q
+ e^q), where `s` is the specification's size, `D` the number of objects in the input
file, `n` and `e` the nodes and edges of the *selected* graph, and `q` the quantifier
depth of the properties. Graph construction is O(nD) because for each node the algorithm
scans all objects to find its children. Attribute computation is O(n) assuming a constant
number of attributes per node, following the topological order of the attribute dependence
graph. Property checking is O(n^q + e^q), which the authors argue is near-optimal: the
best known algorithm for a first-order graph property with at least three quantifiers runs
in O(n^(q−0.63)), citing Williams and Alman & Vassilevska Williams.

**Graph construction dominates, and precision is what makes it cheap (Section VII-A, Figs.
7 and 8).** For page-tree inheritance, `n, e << D` and observed time is linear in `D`; for
the HTML head-reference property, `n ≈ D` and the observed behaviour is quadratic in `D`.
Fig. 8(a) breaks down the HTML table-nesting property and shows the majority of execution
time is spent finding the graph structure rather than checking the property. Fig. 8(b)
compares two specifications of the same HTML paragraph-nesting property and shows that
replacing a loose graph selection with a tight one cuts the time substantially. Their
conclusion: "a more precise definition of an input graph would result in a much smaller
running time."

**The nine properties (Section VI, Table I).** PDF page-tree inheritance (Tree, inherited
attributes); PDF faulty-permissions attack (Graph, node and edge quantifiers); HTML head
element referenced at most once (Tree); HTML unique refstrings (Tree, synthesized
attributes); HTML nesting order of table elements (Tree, the one property using
existential as well as universal quantification); HTML paragraphs cannot be nested
(Forest, no semantic definitions at all); SVG `Title` is first child (Ordered Tree); SVG
references in `defs` (Tree, edge quantifiers); SVG no use-use circularity (Tree, node and
edge quantifiers). The companion deck adds the size of each specification: 13 to 38 lines,
most under 20.

**A certification attack as an ordering property (Section VI, Fig. 6).** A certified PDF
carries a permission level in the `P` entry of its certification's `TransformParams`: P1
allows no modification, P2 allows only form filling and digital signing, P3 allows all
incremental updates, and a document may carry at most one certification. Mainka, Mladenov
and Rohlmann's shadow attacks and Rohlmann and colleagues' certification work showed
readers accepting modifications outside the stated level. DISV expresses the defence
directly: identify the cross-reference section of the originally certified document, then
require that no `Annot` object appears after it when the permission is stricter than P3,
and no `Form` XObject appears after it when it is stricter than P2. The property needs no
edges — it is an ordering constraint over all objects in the file.

**Implementation (Section VII).** About 4,600 lines of C++, of which roughly 1,000 find
the graph structure and 2,000 verify properties.

**Positioning against prior tools (Section II).** Li and colleagues' ACL2 work, Wyatt's
Arlington model, Adobe's DVA, the veraPDF model and Levigo's DSL are all PDF-specific and
support a restricted property set. Navarro and colleagues' Graph Navigational Logic cannot
reason about values assigned to nodes. Silver, the attribute grammar system, expresses the
attribute-based properties but not the first-order graph-logic ones. DISV's claim is
expressiveness across formats, not coverage of any one.

## Generalizes

- **A format specification states obligations that no element-local check can discharge,
  and receivers routinely check none of them.** Three unrelated formats here, and the same
  five shapes recur: acyclicity of a reference set, uniqueness of an identifier,
  reachability or containment (referenced elements must live under `defs`), ordering
  (`Title` must be the first child, nothing may appear after the certifying update), and a
  required field satisfiable by an ancestor. That list is directly usable as a checklist
  against any format whose parse result is an object graph.
- **"Required and inheritable" is the sharpest small case of Rule 2 at artifact level.**
  Both obvious implementations are wrong. Checking that the key is present on the element
  rejects valid documents; assuming it is present accepts documents where it is nowhere,
  and the consumer then defaults, crashes, or renders something the document does not
  contain. The correct check is a propagation over the ancestor chain — an attribute
  computation, not a predicate — and it cannot run until the whole tree is parsed. The
  pattern is everywhere once named: CSS and HTML inheritance, XML namespaces and
  `xml:lang`, protobuf field defaults, configuration file includes, ELF and DWARF
  attribute inheritance.
- **A graph-validation stage has a cost model, and the cost is quantifier depth.** O(n^q)
  with a near-optimality argument means a property quantifying over three objects is
  superquadratic in the size of the selected graph. Adding a semantic validator on the
  input path therefore adds a denial-of-service surface, and the bound that matters is on
  the graph the specification selects rather than on the file size.
- **Selecting the subgraph precisely is what makes the stage affordable.** Construction is
  O(nD) and dominates; the measured difference between a loose and a tight selection of
  the same property is large. Anyone adding this stage should be told to name the objects
  and links the property needs rather than building the document's whole object graph
  first.
- **Security policies over an append-only update log are ordering properties on the object
  graph.** "Nothing of kind K may appear after point P, where P and the permitted kinds
  are read out of the document itself" covers PDF certification, and equally any format
  with incremental updates, journals, amendments or signed prefixes. Expressing it
  declaratively is what makes it checkable at all, since no streaming parser can evaluate
  it.
- **An external validator is a filter, and inherits the filter's obligation.** DISV
  validates its own IR, produced by its own front end. Whatever that front end does not
  represent is unvalidated, and whatever the receiver accepts but the front end rejects is
  outside the guarantee. The relation in `filters-and-detectors.md` applies unchanged.
- **Attributes require an acyclic structure, so the checks that need attributes cannot run
  on the general object graph.** DISV permits attributes only on trees and forests. In
  practice this means an inheritance-style property has to be stated over a selected
  acyclic subgraph, and the selection itself becomes a claim that has to be checked —
  which DISV does, by verifying the structure matches the declared graph type.

## Specific

- The DISV specification syntax: `Tree:`/`Ordered Tree:`/`Forest:`/`Graph:`, `Source Def`,
  `Recursive Child Def`, `Semantic Definitions:`, `Semantic Property:`, `iskeydefined`,
  `REFSTRING`, `PATH`, `ancestor`, `parent_field`, `ochild_field`, and the typed predicate
  variants `inn`/`ins`/`eqn`/`eqs`.
- PDF's `Resources` and `MediaBox` as the required-and-inheritable keys, the
  Catalog/Pages/Page structure, and the certification permission levels P1/P2/P3 stored in
  `TransformParams.P`.
- The SVG rules (`use`/`symbol` circularity, referenced elements under `defs`, `Title` as
  first child) and the HTML rules (head descendants referenced at most once, unique
  refstrings, table element nesting, no nested paragraphs).
- The DaeDaLus-generated PDF front end and the JSON IR shape.

## Audit actions

- For each format in the input stack, extract from the specification the obligations that
  are not element-local — acyclicity, uniqueness, reachability, ordering, required-and-
  inheritable, referent type — and ask, for each, which function checks it. Expect the
  answer to be none for most of them, and report the missing stage rather than the
  individual properties.
- Where the format has inheritable or defaulting fields, find the code that resolves them
  and check which of the three behaviours it implements: element-local presence check (too
  strict), assumption of presence (unsound), or an ancestor walk. Then check what the
  ancestor walk does when the chain is cyclic or the parent pointer disagrees with the
  child list.
- Where a graph-validation or semantic-validation stage exists or is being recommended,
  ask its complexity in the number of objects and the quantifier depth of its rules, and
  where the bound on graph size is enforced. Recommending the stage without the bound
  trades a correctness problem for an availability one.
- Where a security decision depends on document ordering — signed before, modified after —
  check that "before" is computed from the same structure the consumer uses to decide what
  to display, and that the check runs over all objects rather than over the ones the
  consumer happened to resolve.
- Where a validator runs outside the consumer, difference the two front ends' accept sets
  before believing the validator's verdict, and ask what the system does with a file the
  validator could not parse at all.
- Where the format has a machine-readable model available (Arlington for PDF), prefer
  generating the element-local checks from it and reserve a tool of this kind for the
  global properties the model cannot state.

## Rules

- **Rule 2, at artifact level, is the core of it.** These properties cannot be evaluated
  during a single parsing pass, because at the moment a reference is read its referent has
  not been; deferring them to consumers means every consumer re-checks or none does. A
  syntactically valid document that violates them is exactly the case of a parse that
  succeeds and constructs the wrong thing.
- **Rule 1.** A format whose syntax permits a cyclic reference graph where its own
  specification requires acyclicity is stronger than the job needs. The recommendation is
  to weaken the format or recognize a subset; validating after the fact is the fallback
  when the format cannot be changed.
- **Rule 3** weakly, through the validator-versus-consumer accept-set relation and through
  the observation that the properties DISV checks are precisely the ones two
  implementations are most likely to differ on, since neither enforces them.

## Limits

- **No corpus evaluation and no detection results.** The faulty-permissions property is
  shown to be *expressible*; the paper never runs it over a set of attack files or reports
  a detection rate, a false-positive rate, or any comparison against an existing checker.
- Nine hand-written properties across three formats, 13–38 lines each. No claim of
  covering any format's specification; for scale, the Arlington PDF model encodes several
  thousand relationship rules over 3,551 keys.
- Attributes are definable only on acyclic graphs — trees and forests. PDF's object graph
  is cyclic by design, so an attribute-based property must be stated over a selected
  acyclic subgraph.
- Well-definedness of attribute definitions is the user's responsibility and is not
  checked: DISV assumes the attribute dependence graph has a topological order. Quantifier
  sets must likewise be written in topologically sorted order. The paper does not say what
  happens when either assumption fails.
- The property logic is first-order over graphs plus `PATH`. Monadic second-order
  properties are named as future work, so anything needing second-order quantification is
  not expressible.
- The front end is assumed correct and is not evaluated. The IR is where the accept set is
  really decided, and a property validated over an IR says nothing about bytes the front
  end misread or discarded.
- Performance appears only as plots; no absolute timings are given in the text. The
  largest input discussed is around 350 kB, itself called out as an outlier.
- The abstract says eight case studies while Section VI and Table I give nine. Read the
  table.
- The comparison against veraPDF, Arlington-derived checks, Caradoc and Silver is an
  argument about expressiveness, not a measurement of coverage, speed or agreement.
- Validation is offline and separate from the receiver. Nothing here says what a receiver
  should do with a violating file, or addresses the cost of running the validator inline.

## Existing coverage

- `trust-chains.md`, "The last stage is a graph validator", is the closest match and
  already carries the argument: these properties cannot be checked while parsing because
  the referent is not yet parsed, so they are checked afterwards by someone or not at all,
  and "not at all" is the common case. Its four rule shapes, cited to Li and colleagues,
  are required fields present, referent type permitted, value constraints, and acyclicity
  where required. DISV is a general-purpose engine for exactly that stage. Not there:
  required-and-inheritable as a fifth shape, the cost model, or the fact that graph
  construction dominates it.
- `context-sensitivity.md`, "Reference cycles", has Bogk and Schöpl's three cheapest PDF
  cycles, the question "does anything require that graph to be acyclic", the visited-set
  fix and the note that the correctness proof for it ran to 500 lines, plus a list of
  analogous constructs in archives, XML, JSON Schema, DWARF, ELF and protobuf. SVG
  `use`/`symbol` circularity is one more instance. The file's opening test — whether each
  element can be validated on its own — and its pointer to attribute grammars as the right
  recognizer shape are the general statement of this paper's premise.
- `pdf-format.md` names page-tree `/Kids` among the edge sets that must be acyclic, covers
  the Arlington model and the recommendation to generate object-level checks from it, and
  has "Signatures over incremental updates", which works through per-signature DOM state
  and shadow attacks. The certification permission levels and `TransformParams.P` are not
  named there, and the ordering formulation of the defence is not either.
- `grammar-classification.md` covers attribute grammars as the vehicle for genuinely
  context-sensitive formats, with PKCS#1 as the worked case. `parser-combinators.md` lists
  DaeDaLus among the data-dependent grammar tools and already states that the rules over
  an object graph — required fields, referent types, prohibited cycles — are a separate
  stage.
- `filters-and-detectors.md` supplies the relation an external validator has to obey.
- `xml-format.md` covers XML's entity-expansion and external-entity problems, not the
  reference-graph properties this paper is about; nothing in the tree covers SVG or HTML
  as formats, and this paper is not enough on its own to justify a file for either.
