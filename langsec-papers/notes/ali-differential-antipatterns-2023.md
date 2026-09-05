# ali-differential-antipatterns-2023

## What it is

Sameed Ali and Sean W. Smith (Dartmouth), *A Survey of Parser Differential Anti-Patterns*,
LangSec / IEEE SPW 2023. A root-cause survey of eighteen published parser differentials,
sorted into eight anti-patterns and mapped onto the phase of the software lifecycle each
originates in — specification design, software design, implementation, user interaction
(Figure 2). The selection criterion is stated in Section I and matters: these are bugs
whose root cause could be established with confidence from public information,
deliberately capped in number per category, functioning as representatives of a pattern
rather than as a census. The second half is the part that changes anything. Ali and Smith
use the collection to argue that the parse-tree-differential model from Sassaman,
Patterson, Bratus and Locasto's TR2011-709 is too narrow in four ways — its premise about
where the crafted input lies, its linear notion of order, its restriction to syntax, and
its silence about intermediate forms — and propose replacements, including a decidability
result that qualifies the standard "equivalence is undecidable" line the corpus leans on.

## Claims and figures

**The eight categories (Section III).** Table I maps each of the eighteen examples onto
the categories, and the paper is explicit that a single differential usually belongs to
several.

- **A. Programming bugs.** *Android Master Key #1* (Freeman): the APK local file header
  carries a variable-length extra field whose length sits in the fixed header. Android's
  C++ extractor and Java verifier read it differently because the verifier reads the
  length as a **signed** 16-bit integer; a large enough value wraps negative, and at −3
  the verifier computes the data section as beginning three bytes before the end of the
  name field (Figure 3). The verifier therefore verifies bytes the extractor never
  extracts. *Psychic Paper* (Siguza, 2020): the invalid XML comment `<!--->`. After `!--`,
  one iOS parser advances the pointer by three characters and so never reads `->` as a
  terminator; a second advances by two, reads the second `-` twice, and sees both `<!--`
  and `-->`. Regions that are comments to one parser are content to the other, and iOS
  carries entitlements in XML. *PKI Layer Cake OIDs*: an X.509 common name is an
  OID/string pair, the OID an unbounded integer; a large enough value wraps in some
  consumers so the pair reads as the common name. Leading zeros in an OID are significant
  to some parsers and dropped by others.
- **A, and worth its own line.** OpenSSL treats leading zeros in an OID as significant
  when parsing but **omits them in its textual representation**. An application that
  shells out to OpenSSL to render ASN.1 as ASCII and then parses that ASCII sees as one
  OID two the library held distinct.
- **B. Ambiguous delimiters (truncation).** Stated formally: given input *w*, one parser
  acts correctly while another sees *w* as *w₁w₂* and parses only the prefix *w₁*.
  *exTropia WebStore* (2000): a Perl web application checked that the requested path ended
  in `html`, treating `%00` as an ordinary character, while the underlying `open` treated
  it as a string terminator and returned `/etc/inetd.conf`. *IE URL spoofing* (2003): the
  parser deciding what site name to display stopped at `%00`; the parser deciding what to
  fetch did not. *PKI Layer Cake* "early null terminators": a CA issues for
  `www.bank.com[NUL].badguy.com` read as `badguy.com`, and the browser displays
  `bank.com`.
- **C. Higher-order.** *Zoom XMPP stanza smuggling* (Fratrić, 2022). Root cause is UTF-8:
  a first byte beginning `1110` announces a three-byte character, but the two following
  bytes do not begin `10`. One XML parser consumes all three as a single character; the
  other reads three single-byte characters. Where an XML tag boundary lands on such a
  sequence, one parser sees one stanza and the other two. The libexpat fix
  (CVE-2022-25235) was a missing validation check. Two things Ali and Smith add: the
  server's XML layer *regenerates* the malformed UTF-8 on the way out and forwards it, so
  the flow is not a one-directional chain; and the crafted input is not in the target
  language at all — both parsers accept a superset and disagree inside it.
- **D. Canonical-form conversion.** *TMUI RCE*, CVE-2020-5902 (F5). Apache httpd as
  reverse proxy left `;` in the path when normalizing; Tomcat treated everything from `;`
  to the next `/` as path parameters and removed it before normalizing and executing.
  Figure 5 labels the two normalized forms L1 and L2 and states the finding as L1 ≠ L2 —
  the differential is between the two *intermediate* words, not between the two parse
  trees.
- **E. Semantic differentials, by ignoring semantics.** *GitLab file upload*. The Go
  reverse proxy was configured to rewrite PUT requests; the Ruby on Rails backend honoured
  an HTTP method-override header ("verb tunneling"), so a POST carrying the override
  passed the proxy unrewritten and was executed as a PUT. Both parsers build the same tree
  and differ in what the tree means. The paper's conclusion is the sharp one: "Parser
  differentials of this kind would not be detected by checking if the parse trees
  generated by the parsers are identical."
- **F. Semantic differentials, by semantic ambiguity (duplicate keys).** *Android Master
  Key #2*: ZIP permits two entries with the same name and does not say which wins. The
  Java verifier stored parsed entries in a HashMap (last-wins); the C installer used a
  hash table with linear probing (first-wins). Signature verification and installation
  therefore read different files, and unsigned code installs. The root cause is a **data
  structure choice**, which no grammar records. *JSON*: RFC 8259 §4 says names SHOULD be
  unique, does not require it, and requires conforming input be accepted. *HTTP duplicate
  parameters*: Go's `net/url` documents first-value, Django's `QueryDict` last-value —
  both documented, both deliberate. *Email*: Shen et al. report mail user agents that
  DMARC-verify one `From:` header and display another.
- **G. Human interaction.** Certificate warnings that quote the unverified subject back at
  the user. An HP-reported May 2022 PDF campaign where an embedded .docx was named `has
  been verified. However PDF, Jpeg, xlsx` so the reader's confirmation prompt reads as the
  reader's own prose (Figure 7); the authors note the prompt is not even grammatical, so
  the human parser is "helpfully" correcting the input. Trojan Source (Boucher and
  Anderson). PDF shadow attacks, where the viewer says "signed" and the user cannot
  distinguish signed-then-updated from updated-then-signed.
- **H. Ambiguous specifications.** Underscores in email host names: domain names permit
  them, host names do not (RFC 2181 §11), and an email address parser must satisfy three
  specifications at once. Also GitLab: HTTP/1.1 does not mention method override at all,
  and the frameworks implement it anyway.

**The model revisions (Section IV).**

- **IV-A, why this is hard in practice.** Clearly defined ASTs often do not exist in the
  code, parsers shotgun-parse, and programs are under no obligation to use a standard
  parsing algorithm: "in one parser we observed the command line program grep was used to
  search for a keyword in the given input for the sake of parsing the input." Fuzzers that
  compare parse trees inherit whatever model their authors held, so they miss
  differentials arising in intermediate representations and in data structures.
- **IV-B, the premise is usually false.** "Often, the *w* is outside the language being
  targeted — the parsers accept that which they should reject." Both parsers accept
  supersets, and the differential lives in the superset, not in the specified language.
- **IV-C, order is not a chain.** A problem in P1 can propagate to P2, back to P1, then on
  to a *second consumer* of P2, where it manifests. The authors also name **side-order
  differentials**: one instance borrowing structure from a peer instance — APK borrowing
  ZIP, a format that permits duplicate names, into a protocol whose semantics require
  uniqueness.
- **IV-D, the decidability correction.** This is the most citable claim in the paper. The
  textbook undecidability results concern **weak equivalence**: two grammars accept the
  same language. What parser differentials are about is **structural** (or strong)
  equivalence: the grammars accept the same language *and* generate congruent parse trees
  for every accepted string. Paull and Unger (1968) showed structural equivalence of CFGs
  is decidable — including for nondeterministic CFGs — via the *parenthesized* grammar:
  add two new nonterminals `[` and `]` and replace each rule A → w with A → [w]; two CFGs
  are strongly equivalent exactly when their parenthesized versions are weakly equivalent.
  Reghizzi, Breveglieri and Morzenti observe that parenthesized CFGs are deterministic.
  Composing the two: parenthesize both grammars, obtaining deterministic ones, and test
  weak equivalence, which is decidable there. Failure means either L(G1) ≠ L(G2) or some
  *w* both accept is parsed differently. The authors present this as a decision procedure
  for differentials of the same format and label it future work.
- **IV-E, semantics.** The Chomsky hierarchy concerns syntax. GitLab and the duplicate-key
  cases are invisible to a purely syntactic comparison, so model program input with
  semantically aware grammars; attribute grammars are the named vehicle.
- **IV-F, intermediate languages.** Where a program transforms input into an intermediate
  form before processing it, that form is a language too, and every system in the path
  implicitly assumes a shared understanding of it. Figure 8 extends the differential model
  with a second comparison: unparse each AST into the intermediate language and compare
  those words as well as the trees.

## Generalizes

**Comparing parse trees is necessary and not sufficient.** The corpus's sharpest existing
test — build the same tree, not just return the same verdict — is defeated by two of the
paper's eight categories. GitLab's proxy and backend build the same tree and disagree
about what a header *means*; the two Android APK readers agree on the tree and disagree
because one resolved duplicate keys with a HashMap and the other with linear probing. A
differential test oracle therefore has to compare the value the consumer acts on, not the
structure the parser built, and the two places where structure and value come apart are
(a) semantic rules layered over the grammar and (b) the data structure the parse result is
loaded into. Neither is in any grammar, so neither shows up in grammar-derived tests.

**Every normalization step is a language, and it needs its own differential test.** The
corpus already lists canonicalization gaps as a place a second parser hides. Ali and
Smith's contribution is the test that follows: name the normalized form, treat it as an
intermediate language, and compare the *words in it* produced by each component from the
same input. F5's proxy and backend both parsed the URL correctly and both normalized it;
the difference was entirely in what the two normalizers emitted. Round-trip and
tree-comparison oracles miss this by construction because they never look at the
intermediate word.

**Strong equivalence of context-free grammars is decidable, and that is the equivalence
parser differentials are about.** This qualifies the first line of the ladder table in
`grammar-classification.md`, whose "equivalence of two recognizers" column is stating weak
equivalence. Where a project has, or can be induced to write, context-free grammars for
the two components, tree agreement is a decidable question via the parenthesized
construction even when the grammars are ambiguous. The recommendation this supports is one
the corpus already makes for other reasons — write the grammar down, in a formalism with a
known class — and it now has a second payoff: a mechanical agreement check between two
written grammars, not just a fuzzing campaign.

**The crafted input is normally outside the specified language.** Differential search
aimed at the declared grammar is aimed at the wrong set. The productive target is the
superset each implementation accepts around the specification, which is where the Zoom
UTF-8 case, Psychic Paper and the null-terminator family all live. Mutation from valid
seeds finds these; sampling from a written grammar does not.

**Higher-order flows loop, and they branch.** Enumerating transformation points as a
linear pipeline misses the Zoom shape, where a difference is introduced at layer 1,
carried up to layer 2, re-emitted downward at layer 1 by an unparser, and only manifests
at a *second* consumer of layer 2. The audit action is to draw the graph of encode/decode
hops including the return path, and to check every consumer of each intermediate form
rather than only the one at the end.

**A format borrowed from a peer brings its ambiguities and not its owner's assumptions.**
Side-order is a real shape whether or not the name survives: APK is ZIP, JAR is ZIP, OOXML
is ZIP, and each borrows a container that permits duplicate names into a protocol that
assumes uniqueness. Whenever one format is layered on another, list the guarantees the
borrower assumes and check each against what the lender actually promises.

**Two implementations that document contradictory behavior are still a differential.**
Go's first-value and Django's last-value for repeated query parameters are each documented
and each intentional; the vulnerability exists at the seam. "It's documented" is not a
disposition.

**A rendering step that a program then re-parses is a parser differential site.** The
OpenSSL OID case is the clean instance: leading zeros are significant to the parser and
absent from the text it prints, so any pipeline of the shape parse → render to text →
re-parse loses a distinction the first parse made. This is more grep-able than most
differentials — look for subprocess invocations of a tool that prints a structure, and for
`str()`/`format`/`to_string` on a parsed object whose output is fed to another parser.

**Human interaction is a differential the report should name as one.** Where a decision is
made by a person on the basis of a string the program renders, the person is a second
parser with its own grammar, and attacker-controlled bytes reaching that string is the
same finding shape as attacker-controlled bytes reaching a second decoder. The concrete
question: which parts of a security prompt are attacker-controlled, and can they be made
to read as the program's own words.

## Specific

The individual CVE numbers and vendor names; the Zoom architecture diagram; the F5 proxy
and Tomcat path-parameter rule, which is an HTTP-specific quirk; the `<!--->`
byte-counting detail in the two iOS XML parsers; the `%00` cases, which belong to the
terminator-versus-length material the corpus already has; the eight-category taxonomy
itself, which is a presentation device rather than an audit procedure, and whose
categories the paper says are not mutually exclusive.

## Audit actions

- Build the differential oracle over the **value the consumer acts on**, not the parse
  tree. Where two components are compared, compare after semantic interpretation: the
  resolved header, the selected duplicate, the dispatched method — not the tree that
  preceded it.
- For every key-value structure crossing between components, find the **data structure**
  each loads the parse into, and read its duplicate policy out of the library rather than
  out of the format specification. Java `HashMap` and a C hash table with linear probing
  disagree, and nothing in the format says which is right.
- Enumerate the **intermediate forms**: canonicalized URLs, normalized paths, decoded
  strings, re-serialized structures. For each, name the components that produce it and
  compare the *words* they produce from the same input. Where the canonical form has no
  written definition, that is the finding, at the same rank as a format with no grammar.
- Grep for pipelines of the shape parse → render → re-parse. A subprocess call to a tool
  that prints a parsed structure, or a `to_string` whose result feeds another parser,
  discards whatever distinctions the printer does not preserve.
- Where both components have (or can be given) context-free grammars, recommend a **strong
  equivalence check** via the parenthesized construction rather than a fuzzing campaign,
  and say that tree agreement is decidable there even for ambiguous grammars. Where they
  do not, say that recovering the grammars is the work, and that this is why the check is
  not routine.
- Aim differential search at the **superset**, not the specification: mutate accepted
  inputs toward malformedness rather than sampling from the declared grammar. Every case
  in this paper where both parsers accepted the input had them accepting something
  invalid.
- Draw the encode/transform/decode graph including **return edges** and check every
  consumer of every intermediate form, not only the endpoint.
- For every format layered on a container format, list what the outer format permits that
  the inner protocol assumes away — duplicate names, ordering, trailing data — and check
  which component enforces it.
- Where a security decision is presented to a person, mark which bytes of the prompt are
  attacker-controlled and ask whether they can be made to read as the application's own
  text.

## Rules

Rule 3 throughout: the paper is entirely about components that must agree and do not, and
its IV-D result changes what can be said about establishing that agreement. Rule 1 by way
of IV-B: the accepted superset, not the specified language, is the input language whose
power matters. Rule 2 only indirectly, through the shotgun-parsing observation in IV-A.

## Limits

- It is a survey of eighteen selected examples, not a census, and the authors say so.
  There are no base rates: nothing here supports a claim about how common any anti-pattern
  is, which categories dominate, or what fraction of differentials the eight categories
  cover.
- Selection is by "root cause could be ascertained with confidence from publicly available
  information," which biases toward differentials that were written up in detail — that
  is, toward high-impact bugs in widely deployed software with public post-mortems.
- The decidability result is about **grammars, not implementations**. It requires two
  context-free grammars in hand; recovering a grammar from a hand-written parser is
  exactly the problem Section IV-A says is intractable in practice. The authors label the
  application future work and say it would be "likely made messier" by the superset
  problem. No implementation, no experiment, and no complexity figure for the resulting
  weak-equivalence test is given.
- Structural equivalence demands **congruent parse trees**, which is stricter than
  agreement on the meaning a consumer extracts. Two grammars that bracket the same spans
  differently but yield the same semantic reading would fail the check. The paper does not
  discuss this false-positive direction.
- The result is stated for context-free grammars. Nothing is claimed for the
  context-sensitive constructs most real binary formats need, and nothing for PEGs, whose
  equivalence is undecidable by a different route.
- The proposal to use attribute grammars for semantic differentials is a suggestion with
  no worked example, no tool, and no evaluation. Likewise the intermediate-language
  extension of Figure 8: it is a diagram, not a technique with results.
- Several root causes are reconstructed from third-party writeups and vendor advisories
  rather than from the code — the Zoom analysis rests on a Black Hat talk and a libexpat
  pull request, the F5 analysis on an NCC Group post.
- No new vulnerabilities are found and no tool is built. The contribution is conceptual.

## Existing coverage

- `differentials.md` is the bulk of it, and covers, already: parse-tree comparison as the
  sharp test with the X.509 collision work as the demonstration; the zeroth/first-order
  hierarchy from TR2011-709; Postel's law as the generator of accepted supersets;
  canonicalization gaps as a place a second parser hides, with percent-encoding, Unicode
  normalization and overlong UTF-8 named; terminator-versus-length confusion with the
  X.509 null-prefix attack as the instance; duplicate fields with JSON keys, HTTP headers
  and query parameters named and "pick one and check every consumer picks the same one";
  specification ambiguity as a finding against the format; the Android Master Key bugs
  under trust chains as a Java verifier and a C++ installer disagreeing;
  proxy-versus-origin and HTTP request smuggling; re-serialization as a second model of
  the format; and accept-set diffing that names the gap between declared and implemented
  language in both directions.
- `grammar-classification.md` has the ladder table whose equivalence column IV-D
  qualifies, the statement that differentials can only be searched for above deterministic
  context-free, and attribute grammars named as the vehicle for genuinely
  context-sensitive formats.
- `zip-format.md` and `trust-chains.md` carry the ZIP duplicate-name and
  signature-coverage mechanism behind Android Master Key.
- `python-idioms.md`, `javascript-idioms.md`, `rust-idioms.md`, `lua-idioms.md` and
  `yaml-format.md` each carry a duplicate-key resolution default for their ecosystem;
  `json-format.md` and the SKILL's Step 7 list duplicate keys as a library default to
  check.
- Not present anywhere: strong versus weak equivalence and the parenthesized-grammar
  decidability result; semantic differentials as a category that defeats tree comparison;
  intermediate languages as objects to compare in their own right; side-order borrowing;
  non-linear higher-order flows; the render-and-re-parse pipeline; human interaction as a
  differential site; and the OpenSSL OID leading-zero asymmetry. Those are the increment.
