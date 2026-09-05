# XML

Read this during Step 2 when XML crosses a trust boundary. XML is the format with the most
CVEs against its parsers of any in common use — Bratus, Patterson and Shubina counted over
600 by 2015, against roughly 60 for JSON — and the reason is structural rather than
incidental: the document type declaration makes XML a format with a macro preprocessor, so
an XML parser is an interpreter before it is a recognizer. They attribute the gap to the
same entity mechanism this file is mostly about.

## The class

The element structure alone is context-free and unremarkable. Everything that raises the
class comes from features layered on top:

- **Entities** are macro expansion. An entity reference substitutes text that is then
  re-parsed, which means the accepted language is defined by a rewriting system rather
  than by the element grammar.
- **External entities and external DTDs** make the language depend on the contents of
  other documents, fetched at parse time, possibly over the network.
- **XSLT is Turing-complete**, so a document in an XSLT pipeline is a program.
- **XInclude** is a second inclusion mechanism with its own processing model, which
  matters because disabling DTDs does not disable it.

Any of these on an untrusted path is a Rule 1 finding — the input language is stronger
than the job needs — before any specific attack is named.

## Entity expansion

Two distinct resource attacks, and the common mitigation only stops one:

- **Nested expansion** (billion laughs): entities referring to entities, expanding
  exponentially in depth. Entity-depth limits stop this.
- **Quadratic blowup**: a single large entity referenced many thousands of times at depth
  one. It defeats a depth counter entirely and needs a total-expansion-size or
  entity-count limit. Check which limit the parser actually implements; a codebase that
  set a depth limit and considers the matter closed has half a fix.

## XXE, and why disabling one flag is not enough

External general entities read local files and issue network requests from the parsing
host, which is file disclosure and SSRF in one feature. Parameter entities are the
subtler route: they can be defined in an external DTD and used to exfiltrate file contents
in the URL of a subsequent request, so the attack works even when the parser refuses to
return entity content to the document.

The reliable posture is to **reject any document containing a DOCTYPE**, rather than to
disable external entity resolution and keep the rest. That is one check with an
unambiguous accept-set, versus a per-parser matrix of feature flags that differ by
library, by version, and by factory class. Where the parser is Java or Python, the
per-library incantations and the safe wrappers are in `java-idioms.md` and
`python-idioms.md`; this file is the reason to want them.

Note also that the entity mechanism is why an XML parser can be a *client*: audit the
egress path from the parsing host, not just the parse.

## Namespaces and canonicalization

The same document can be written many ways: prefix choice is arbitrary, namespace
declarations inherit down the tree, attribute order is not significant, whitespace
handling depends on `xml:space` and on the schema, and character references can replace
literal characters. Two serializations that a processor treats identically are different
byte strings.

Canonicalization (C14N) exists to define one of them, and it has variants — inclusive and
exclusive — that differ precisely in how they treat inherited namespace declarations. Two
components using different variants produce different bytes for the same document, which
matters as soon as anything is signed.

## Signature wrapping

This is the differential worth understanding in detail, because it is the cleanest
real-world instance of the composition rule in the whole tree.

XML Signature identifies the signed content by reference — typically an ID attribute —
rather than by position. An attacker takes a legitimately signed element, moves it
elsewhere in the document (into a header, a comment-adjacent position, an unused
extension point), and inserts their own element where the application looks. The signature
verifier resolves the reference, finds the original element wherever it now lives, and
reports a valid signature. The application then processes the *attacker's* element,
because it navigates by path rather than by reference.

Both components are behaving correctly. They simply disagree about which subtree "the"
element is. This is what broke SAML implementations repeatedly, and the reason the fix is
structural: the verifier and the consumer must be handed the same object, not the same
document. An audit finding here should be written as a composition failure — see
`differentials.md` — and the recommendation is that the code process only what the
verifier returned, never re-query the document afterwards.

## Encoding

The encoding declaration inside the document, the transport's declared charset, and any
byte-order mark can all disagree, and the resolution rules differ between parsers. This
has historically been an XSS filter bypass — a filter reading the document as one encoding
and the browser as another — and it remains a differential wherever a check and a use
parse the same bytes. Decode once, at the boundary, with the encoding fixed by the
protocol rather than sniffed from the content.

## A schema is not a recognizer where it has extension points

The standard advice — validate against the schema — has a condition nobody states, and it
is load-bearing. **XSD extension points void schema validation for anything in an
unrecognised namespace.** An `xs:any` with `processContents="lax"` tells the validator to
check what it recognizes and pass everything else, so an attacker who places content under
a namespace the schema does not know has bypassed validation without violating it.

Lampesberger measured the consequence: **schema validation caught 0 of 78
signature-wrapping attacks**, and reached 50% recall on a SOAP service. A learned
automaton over the same traffic reached full precision and recall with no false positives
— which is not a recommendation to learn your schema, but it establishes that the gap is
the extension points rather than the idea of validating.

Two greps, and they are the whole check:

- `xs:any` and `xs:anyAttribute` in every schema on the input path, with their
  `processContents` value. `lax` and `skip` are findings; `strict` is not.
- Namespace handling in the validator's configuration, because a schema with no extension
  points can still be defeated by a validator that resolves unknown namespaces
  permissively.

Where extension points are required by an interoperability commitment, the accepted
language is the schema *plus everything in any other namespace*, and that is what the
report should say the component accepts. `filters-and-detectors.md` covers what a learned
filter would have to satisfy to close the gap soundly.

## What to recommend

- Reject DOCTYPE. State it as the accept-set change it is.
- Use a schema (XSD or RELAX NG) as the recognizer, and check that validation happens
  before any application access to the tree, not alongside it. Note that schema
  validation itself can fetch external schemas unless that is disabled.
- Bound total expansion size, entity count, element depth, attribute count per element,
  and document size.
- If the format is yours and the payload is data rather than documents, the honest
  recommendation is a weaker format. JSON with a schema, or a binary format with a
  compiler, removes the entire class rather than configuring it off.
- Where XML must be signed, prefer signing the octets at a lower layer over XML Signature,
  and if XML Signature is required, pin the canonicalization variant in the specification.

## Sources

- H. Lampesberger. An Incremental Learner for Language-Based Anomaly Detection in XML.
  LangSec / IEEE SPW 2016 — extension points voiding schema validation, schema validation
  catching 0 of 78 signature-wrapping attacks, and 50% recall on a SOAP service.
- S. Bratus, M. L. Patterson, A. Shubina. The Bugs We Have to Kill. USENIX ;login: 40(4),
  2015 — the CVE counts for XML and JSON, and entities as the context-sensitivity behind
  the gap between them.
