# lampesberger-xml-learner-2016

## What it is

Harald Lampesberger's single-author paper on learning an XML document language from valid
traffic and using the learned automaton as a validating monitor in front of an XML-based
service. The problem it starts from is that XSD validation, the standard first-line
recognizer for XML, can be made to accept anything: an extension point (`xs:any`, usually
with `processContents="lax"`) tells the validator to skip validation of a qualified
element when no schema for that element's namespace is in its search space, so an attacker
who picks an unused namespace can place arbitrary content there and the document still
validates (Section 1.2). Extension points are best practice for loose coupling and are
present in the standard schemas for SOAP, XMPP and SAML. The paper's alternative to schema
hardening is grammatical inference: two automaton models for mixed-content XML — a
datatyped XML visibly pushdown automaton (dXVPA) and a character-data XVPA (cXVPA)
optimised for streaming — plus an incremental learner that builds one from positive
examples, algorithms for inferring datatypes from text content, and operations for
unlearning a poisoned example and sanitizing the model. Evaluated on four datasets, two
synthetic and two recorded from an Apache Axis2/Rampart web service the author wrote and
then attacked.

## Claims and figures

- Extension points void the recognizer (Section 1.2). With `processContents="lax"`, if no
  schema for a qualified element at an extension point is in the parser's search space,
  validation of that element is skipped. Choosing a random namespace therefore places
  arbitrary content in a document that remains schema-valid.
- XML is above context-free in practice (Section 1.2). Identity constraints — `ID`,
  `IDREF`, `IDREFS`, and XSD's `unique`, `key`, `keyref` over text and attribute values —
  introduce self references; cyclic and sequential references turn a finite tree data
  model logically into an infinite one, and checking these constraints costs enough index
  construction or repeated traversal that, in the paper's words, "constraints are not
  properly checked at all."
- Countermeasure survey, all with a defeat (Section 1.3.2). Security policies are costly
  to check and Gruschka and Iacono showed a wrapping attack on Amazon EC2 satisfying them;
  Rahaman et al.'s inline document-characteristics element is circumventable if a single
  header element is unsigned; the filtered-view verification of Gajek et al. and
  Somorovsky et al. requires changing the business logic; FastXPath falls to namespace
  injection when namespaces are not explicitly defined in the XPath expression; Jensen et
  al.'s schema hardening needs every supported schema known in advance, generating one
  unified hardened schema is computationally hard, and validation slowed significantly in
  their experiments.
- cXVPA gives single-pass text checking (Theorem 1, Section 2.2.2). A dXVPA in a given
  state facing a text event may have to buffer the text and test it against every
  candidate datatype, O(|text|·|T|). Because the mixed-content restriction leaves at most
  one successor state reachable by internal transitions, that set of datatype transitions
  collapses into one predicate over the union of the lexical spaces; lexical spaces are
  regular and regular languages are closed under union, so the predicate decides in one
  pass and linear time.
- Learner properties (Theorem 3, Section 2.4.5). The learner is incremental, set-driven,
  consistent, conservative and strong-monotonic, and identifies a subclass of 1-pass
  preorder typeable (1PPT) mixed-content XML. Consistent means every learned example is
  accepted; conservative means the hypothesis is kept until contradicted; strong-monotonic
  means the language only grows with each example. The learned dXVPA is always
  deterministic because of the k-l-local restriction, so acceptance is linear in document
  length.
- Generalization is by locality (Section 2.4.3, and 2.4.1 for the basis). States are named
  by a pair of a typing-context string and a left-sibling string; two states are merged
  when they agree on the l-local typing context and k-local left siblings. Without
  merging, every event stream prefix gets its own state and the automaton accepts only the
  documents seen. The basis is Martens et al.'s 1PPT result that the ancestor-sibling
  string suffices for deterministic typing, and that XSD's Element Declaration Consistency
  and Unique Particle Attribution restrictions are tighter than 1PPT needs.
- Datatype inference (Section 2.3). A lexical datatype system over the lexically distinct
  XSD datatypes; lexical subsumption yields an antichain of minimally matching datatypes,
  and a preference heuristic over datatype "kinds" drops the semantically least specific.
  `minLex(false) = {language, boolean, NCName}` reduces to `{boolean}`; `minReq({1, 0,
  true, 33}) = {boolean, unsignedByte}`. Datatypes that are lexically indistinguishable
  are excluded outright: `double =lex float`, `NCName =lex ENTITY =lex ID =lex IDREF`,
  `NMTOKENS =lex ENTITIES =lex IDREFS`.
- Poisoning operations (Section 2.5). `unlearn` (Algorithm 8) replays a document and
  decrements the frequency counters, which is sound only for a document actually learned
  earlier. `sanitize` (Algorithm 9) decrements every transition counter and trims what
  falls to zero, on the assumption that hidden poisonings are rare. Sanitization violates
  the consistent, conservative and strong-monotonic properties, and **after a sanitize,
  unlearn is unsound forever**.
- Convergence is measured by mind changes (Definition 12, Section 3.1): the number of
  states and transitions whose counter went from zero to one after learning document w_i.
  Detection performance cannot be measured in deployment; mind changes can, and a long run
  of zero mind changes is the paper's convergence heuristic (Section 3.3.3).
- Datasets (Table 1, Section 3.2). Carsale 50 training / 1000 normal test / 17 attacks;
  Catalog 100 / 2000 / 17; VulnShopOrder 200 / 2000 / 28; VulnShopAuthOrder 200 / 2000 /
  78. Attack categories: XML tampering, high node count, coercive parsing, script
  injection, command injection, SQL injection, XSRF, XML injection, signature wrapping.
  Synthetic sets generated with ToXGene, attacks inserted by hand; the two VulnShop sets
  are recordings of attacks run manually and by WS-Attacker 1.7.
- Schema-validation baseline (Table 2, Section 3.3.1), Xerces 2.9.1: Carsale Pr 100% / Re
  82.35% / FPR 0% / F1 90.32%; Catalog 100 / 76.47 / 0 / 86.67; VulnShopOrder 100 / 50 / 0
  / 66.67; VulnShopAuthOrder undefined, with recall 0%. The prose reading matters more
  than the table: half of VulnShopOrder's attacks are caught by structural violations or
  datatype mismatches, "all Denial-of-Service attacks at extension points pass", and "no
  signature wrapping attack can be identified."
- Learner (Table 3, Section 3.3.2), ancestor-based state naming at k = l = 1: Carsale 100
  / 100 / 0 / 100; Catalog 100 / 82.35 / 0 / 90.32; VulnShopOrder 100 / 92.86 / 0 / 96.30;
  VulnShopAuthOrder 100 / 100 / 0 / 100. Zero false positives in every scenario, and the
  best results come from the simplest parameters. Best parameters found by grid search
  over k, l ∈ {1..5} and two naming schemes.
- The residual false negatives are all in text content (Section 3.3.2). The script and
  command injection attacks that survive put exploit code in text and use CDATA sections
  to hide angle brackets and ampersands from lexical analysis; the inferred datatype
  `normalizedString` admits exactly the characters that would have revealed the attack.
- The two realistic scenarios converge fast for a reason the paper names (Section 3.3.3):
  Java2WSDL generates a language with sequence (member variables) and iteration (arrays)
  productions and no choice, so few examples suffice at small k and l.
- Sanitization can destroy a good model (Section 3.3.4). A hidden poisoning was inserted
  after 10% of training and sanitization run at 75%; in at least one of 15 trials the
  representation was not yet stable, good knowledge was removed, and detection performance
  collapsed until further learning recovered it.
- The companion deck adds one figure the paper does not print: Somorovsky et al. (2012)
  found 11 of 14 SAML implementations vulnerable to signature wrapping. The deck also
  frames the deliverable as an "XML firewall".

## Generalizes

- **A grammar with a documented skip is not a recognizer.** The general shape is any
  conformance check that can be *bypassed for a region of the input* — an unknown
  namespace, an unrecognised extension, a "lax" or "skip" processing mode, an
  unknown-field tolerance. Within that region the accepted language is everything.
  "Validation is performed" is therefore a weaker fact than an auditor needs; the question
  is what fraction of the document the validator actually constrains, and the answer is a
  property of the schema rather than of the code that calls it.
- **A learned recognizer can be under-approximating by construction, not by hope.** A
  consistent, conservative, strong-monotonic learner never rejects what it has learned and
  its accepted language only grows with training. That is precisely the direction the
  existing "front it with a validating recognizer" recommendation requires — the filter
  must reject strictly more than the parser behind it — and it converts that requirement
  from something an auditor asserts into a property of the learning algorithm that can be
  asked about and checked. Ask which of consistency, conservativeness and monotonicity a
  proposed learner has.
- **Training data on an untrusted path is attacker-reachable, so a learned filter needs
  provenance and reversal.** Per-state and per-transition frequency counters plus the
  ability to replay and decrement one specific example are what make a later-identified
  poisoning removable. The ordering constraint generalizes too: an approximate cleanup
  that prunes by frequency destroys the bookkeeping an exact cleanup depends on, so the
  cheap defence permanently disables the precise one. Any monitor that learns in
  production should be asked which of the two it has and in what order they may be run.
- **Convergence must be measured by something observable in deployment.** Detection rate
  is unmeasurable once deployed because the attacks are not labelled; the rate at which
  the model gains new states and transitions is measurable, and a monitor that does not
  expose it cannot tell an operator whether it has finished learning.
- **A structural recognizer is blind at the leaves.** Where the structure is fully
  constrained and the attack lives inside a permissive leaf type, the remedy is a tighter
  type for the leaf, not more structural power. The failure is diagnosable from the shape
  of the residual false negatives — all of them in text content — which is a useful thing
  to look for in any detector's miss list.
- **Escaping mechanisms defeat lexical analysis before they defeat anything else.** CDATA
  is the XML instance; the general fact is that a construct which removes characters from
  lexical consideration puts them out of reach of every check that operates on the token
  stream.

## Specific

- `xs:any`, `xs:anyAttribute`, `processContents="lax"`, and the fact that SOAP, XMPP and
  SAML standard schemas carry them.
- The XSD datatype lattice, lexical-space subsumption, the specific lexically
  indistinguishable groups, and CDATA unwrapping performed by the parser before the
  monitor sees the text.
- The dXVPA/cXVPA machinery, and the mapping of XML onto a visibly pushdown alphabet:
  `startElement` is the call alphabet, `endElement` the return alphabet, datatypes the
  internal alphabet, with attributes treated as pseudo-elements sorted alphabetically and
  prefixed `@`, and namespace declaration attributes removed (Definition 2).
- 1PPT, and EDC and UPA as XSD's syntactic restrictions for deterministic typing.
- Apache Axis2 1.6.0, Rampart 1.6.0, Xerces 2.9.1, WS-Attacker 1.7, ToXGene, Scala 2.11.7
  and `dk.brics.automaton`.

## Audit actions

- Grep every XSD on the input path for `xs:any`, `xs:anyAttribute`, `processContents`
  (`lax` and `skip`), and `type="xs:anyType"`. Each hit is a region of the document the
  stated recognizer does not constrain. Report the schema and the region, not merely
  "validation is configured".
- Grep for `ID`, `IDREF`, `IDREFS`, `xs:key`, `xs:keyref`, `xs:unique`, and then check
  whether the parser is configured to enforce identity constraints at all. Where it is
  not, those declarations are documentation, and the document's reference graph is
  unchecked.
- Where a monitor, WAF or anomaly detector is learned from traffic, ask four questions:
  what is the false-positive rate on the project's own traffic; is the learner
  under-approximating by construction; can a specific training example be removed after
  the fact; and what does the model constrain about leaf text as opposed to structure.
- Ask what a learning monitor exposes as a convergence signal, and whether anyone looks at
  it.
- For XML Signature, confirm the verifier hands the consumer the verified subtree rather
  than a boolean plus a document to re-query — the existing `xml-format.md` treatment, for
  which this paper supplies the reason the schema cannot be the backstop.

## Rules

Rule 1 above all: the deployed language is far weaker than the schema permits, and the
schema is stronger than the job needs precisely because of the wildcard, so the
recommendation is to narrow the accept-set to the language actually in use. Rule 2 in the
placement of the monitor — a recognizer that decides on the whole document before the
service processes it — and in the signature-wrapping case, where verification and
processing complete over different objects. Rule 3 in two places: verifier and business
logic disagree about which subtree is "the" element, and monitor and service must agree
about what a document means or the monitor is one more parser in the differential.

## Limits

- Four datasets. Two are synthetic (ToXGene) with hand-inserted attacks; two come from a
  service the author implemented following the Axis2 and Rampart examples, with class and
  operation names deliberately chosen to exceed DTD expressiveness. No third-party corpus
  and no production traffic.
- Attack counts are small — 17, 17, 28 and 78 — so recall figures rest on tens of samples.
  The 0% false-positive rate is over 1000–2000 normal test documents per scenario, which
  bounds the benign rejection rate loosely rather than tightly, and says nothing about
  traffic that drifts after training.
- The fast convergence in the two realistic scenarios is an artifact of Java2WSDL emitting
  only sequence and iteration productions with no choice. The author says so. Do not carry
  the convergence speed to hand-written schemas.
- The learner identifies only a subclass of 1PPT mixed-content XML; anything more
  expressive gets an approximation, and k-l-local merging is what bounds it.
- Explicitly out of scope (Section 5): repetition counts are unbounded, so a
  repetition-count attack is not addressed; Definition 2 imposes alphabetical order on
  attributes that XML treats as unordered, so a consumer sensitive to attribute order is
  not modelled; and the representation captures syntax with no integrity constraints, so
  the ID/IDREF problem the paper opens with is not solved by the learner. Arenas et al.
  are cited for inferring integrity constraints being much harder.
- Known false negatives: script and command injection carried in CDATA under an inferred
  `normalizedString`.
- The poisoning defences rest on assumptions: that hidden poisonings are rare, that an
  expert eventually identifies one so it can be unlearned, and that sanitization is run
  only after convergence — the paper's own experiment shows what happens when it is not.
- "Linear-time stream validation" is a complexity result. No throughput, latency or memory
  figures are reported for the Scala implementation, so nothing here supports a claim that
  the monitor is deployable at a given traffic rate.
- The threat model is an attacker who can read and modify documents in transit and send
  them directly to the service. It assumes the system under observation has
  type-consistent behaviour — for every manifestation of an expected type or datatype the
  behaviour is well-specified — and the approach can only work if attacks are
  syntactically distinguishable from expected types. An attack inside the learned language
  is invisible by construction.

## Existing coverage

`references/xml-format.md` covers signature wrapping in detail as the cleanest composition
failure in the tree, and recommends "use a schema (XSD or RELAX NG) as the recognizer" —
this paper is the argument that the recommendation needs a qualifier, since nothing in
that file mentions extension points, and nothing anywhere mentions identity constraints
raising XML above context-free. `references/grammar-inference.md` covers Gold's
positive-only negative result, the under-approximation/over-approximation direction, and
"a learned recognizer is a second parser"; it has nothing on training-data poisoning,
nothing on learner properties as a guarantee of approximation direction, and nothing on
visibly pushdown automata. `references/filters-and-detectors.md` covers the covering
relation between filter and consumer accept-sets and the benign rejection rate, which is
where the 0% FPR result would land. `references/shotgun-parsers.md` refactoring recipe 6
states the "strictly more restrictive, reject don't rewrite" constraints this learner
satisfies by construction. Nothing in the tree mentions `xs:any`, `processContents`,
XVPAs, mind changes, or poisoning.
