# bratus-bugs-to-kill-2015

## What it is

Bratus, Patterson and Shubina's ;login: article (August 2015, vol. 40 no. 4, pp. 4–10):
the langsec argument written for practitioners rather than for a workshop. It has no
study, no corpus and no tool of its own. Its method is an argument in four moves — parsers
are input-consuming machines and therefore live on the automata ladder; Turing and Rice
say we cannot decide the properties we want of the top rung; Hoare's preconditions and
Morris's type theory say what a parser is *for*; therefore keep the input language and the
recognizer low on the ladder — punctuated by a catalogue of named vulnerabilities and
format-complexity comparisons used as evidence. Sections are titled, not numbered, so
citations below name the heading.

## Claims and figures

**"Accidentally Turing-Complete."** Two cases where an intended automaton turned out to be
universal with *no bug and no malformed input*: the Linux dynamic linker's ELF relocation
code, driven by relocation metadata present in every dynamically linked executable, "can
make it carry out any computation at all, as if that code were a virtual machine and the
relocation entries its bytecode" (citing Shapiro et al., WOOT 2013); and the x86 MMU,
whose page-table configuration "can be used to program anything—any Turing-complete
computation" (citing Bangert et al., "The Page-Fault Weird Machine: Lessons in
Instruction-less Computation," WOOT 2013). The article's emphasis is that neither needed a
buffer or integer overflow: "merely well-formed crafted inputs suffice." The slogan
follows, in two clauses: "Any sufficiently complex input format is indistinguishable from
bytecode; the code receiving it is indistinguishable from a virtual machine."

**"When Programs Crash, Where Do Their Proofs of Correctness Go?"** Hoare's P {Q} R is the
frame; the exploiter's question is what Q computes when it gets P' ≠ P. Proof-carrying
code is sound only when the code runs within its specification (citing Vanegue, SPW 2014);
language-level guarantees can be broken by the runtime (Jaeger, Levillain, Chifflier) or
by compiler optimization (D'Silva, Payer, Song). All three are corpus papers.

**"Types to the Rescue."** The parser is a *constructor*: "The parser eliminates strings;
it introduces other objects of types that have to do with the program's semantics. The
rest of the program assumes that these objects are well-typed; the parser is their
constructor that builds them from the strings it consumes." Morris's 1973 "Types Are Not
Sets" supplies the reason the rest of the program cannot re-check: "[The programmer] could
begin each operation with a well-formedness check, but in many cases the cost would exceed
that of the useful processing." From this the article draws **the two flavours of parser
bug**, which is its most reusable contribution:

1. the parser, instead of rejecting invalid input, "provides an attacker with a virtual
   execution engine for exploits" — and this "often occurs whenever the parser allocates
   and copies memory based on a value in user input it has neither fully parsed nor
   checked for consistency";
2. "the objects it constructs are not the type expected by the rest of the code" — the
   named instances being ASN.1/X.509 integer overflows, where "instead of the
   syntactically correctly encoded Bignum unbounded integer, the parser creates a bounded
   platform-default Fixnum," and the Apache and Nginx chunked-encoding bugs.

**"Format Foibles, Protocol Peeves."** The exploiter's syntactic triage: variable-length
fields over constant-length ones, and "several-length fields that must agree for the
message to be valid up the ante." The stated mechanism is precondition accumulation — "the
more context a parser must keep to correctly parse the next element of the message, the
more likely it is to get it wrong."

- IP options: parsing bugs froze or crashed the Raptor (CVE-1999-0905) and Gauntlet
  (CVE-1999-0683) firewalls in the 1990s, resurfaced as CVE-2005-0048, and again as the
  "Darwin Nuke" kernel panic CVE-2015-1102 in Mac OS 10.10.2. The consequence: "the
  Internet de facto converged on the simpler constant-width IP header, a regular
  language—not by standard, but by a 'rough consensus of firewalls.'"
- IPv6 undoes the gain with chains of variable-length, nestable extension headers.
  "concerned ASes filter and drop up to 40%(!) of certain kinds of IPv6 packets," and
  newer RFCs limit permitted header order and combinations (the figure and the RFC point
  both cited to Gont et al., `draft-gont-v6ops-ipv6-ehs-in-real-world-02`, 2015).
- X.509 under BER: "the 'PKI Layer Cake' effort revealed over 20 ways that different
  SSL/TLS implementations could interpret the same data in the certificate—including the
  Common Name!" — so a CA signing an innocuous-looking CSR can mint a certificate browsers
  read as a high-value domain. The article's explanation is class-based: "establishing
  equivalence of parsers is in fact a problem that becomes undecidable beyond a certain
  syntactic complexity, which X.509 significantly exceeds." Recommendation: DER or another
  canonical encoding rule over BER, with the caveat that "complexity is the dark energy of
  the Internet: once created, it never goes away."
- TLS parser bugs of 2014–15 as a set: Heartbleed CVE-2014-0160, the GnuTLS Hello bug
  CVE-2014-3466, Microsoft Secure Channel CVE-2014-6321.
- XML versus JSON as a complexity comparison: entities "introduce context-sensitivity to
  XML" and the format has "over 600 associated CVEs"; JSON, "whose syntax would be
  context-free except for the requirement that its dictionary keys be unique, scores only
  about 60 CVEs; anecdotally, JSON parsers seem to be ahead of the game."
- Regex validation of nested markup is called out as the classic error, made "by both
  novice Web developers and the designers of anti-XSS protections in IE 8." HTML5 + CSS3
  is Turing-complete (Fox-Epstein) and CSS alone suffices to exfiltrate passwords
  (Heiderich et al., scriptless attacks).

**"Building a Secure(r) Parser."** The caveat that makes hand-written recognizers
auditable: "it should be clear from the code what kind of valid input any given part of it
expects, and what syntactic construct it is responsible for parsing." The counterexample
is Nginx's HTTP header parser — "2300+ lines of C code, 57 switch statements, 272
single-character case statements" — which in 2013 was found to parse chunked-encoding
chunk lengths into negative signed integers for large hexadecimal values (CVE-2013-2028),
"exactly the same issue that was discovered for Apache in 2002 (CVE-2002-3092). It took
over 11 years to find that bug in Nginx—and if you try looking through Nginx's
`ngx_http_parse.c` to find where the chunk length is actually parsed, you will see why."
The stated remedy is parser-combinator style, with Hammer named as the C demonstrator.

**"Can We Verify Our Way Out of This Mess?"** Verification helps "only if we co-design
data formats and code that parses them," because the parser is what establishes the
preconditions the rest of the proof needs; CompCert is the example, verified from the
abstract syntax tree upward with the parser outside the proof (quoting Koprowski and
Binsztok).

**"Where Are We Now?"** "We are still in the Stone Age of parsing." Parser generators are
treated as a niche rather than a necessity; "Verified parsers are extremely rare; a
majority of parsers are pwned-by-design, not least those we use in our cryptography."
Blaming developers for failing to validate input "may be blaming the victim," since
"syntactically complex, context-sensitive protocols may in fact require the programmer to
solve undecidable problems to create secure programs."

## Generalizes

- **The two flavours of parser bug.** Format-independent, and the more useful half is the
  second: a parse that succeeds on well-formed input and constructs an object of the wrong
  type is a parser bug even though nothing was malformed. Pairs with the first flavour's
  concrete trigger — an allocation or copy sized from a value that has not been fully
  parsed and consistency-checked.
- **Parser-as-constructor, with Morris's cost argument for why downstream cannot
  re-check.** This is the theoretical backing for the "make a type that can only hold
  valid input" recommendation, and it transfers to any language with a type system.
- **Both clauses of the bytecode slogan.** The first clause classifies the input; the
  second classifies the *receiver*, which is what turns the slogan into an audit action.
- **Legibility as a property of hand-written recognizers**, with detection lag as its
  measurable cost. Eleven years between two instances of the same bug in two projects is
  the evidence.
- **Syntactic triage.** Rank input surfaces by variable-length fields, and above those by
  fields whose lengths must agree with each other. Stated as exploiter folklore, explained
  as precondition accumulation.
- **Deployment-level subsetting.** The language a format's consumers actually receive can
  be narrower than the standard permits, because middleboxes converged on a subset. IPv4
  options is the completed case; IPv6 extension headers the case in progress. The general
  form — the deployed language is set by the filters in front, not by the standard — is a
  question worth asking of any format an audit scopes.
- **Undecidability of parser equivalence above a syntactic complexity threshold** as the
  reason a differential hunt can never conclude.
- **Verification is worth what the co-design is worth.** Ask of any proof in scope whether
  it starts at the bytes or at the AST.

## Specific

- The Nginx figures describe `ngx_http_parse.c` as of 2013–15; they are not a claim about
  hand-written parsers in general, only about that one's illegibility.
- The XML-600 / JSON-60 comparison is a mid-2015 snapshot with no stated counting method,
  no database named, and no normalization for deployment or age.
- "Rough consensus of firewalls" describes IPv4 option handling in 1990s–2000s deployment.
  The 40% IPv6 figure is second-hand from an IETF draft, is scoped to "certain kinds of"
  packets, and reflects 2015 measurement.
- The claim that JSON requires unique dictionary keys is stronger than the standard: RFC
  8259 makes uniqueness a SHOULD. `json-format.md` already has this right, and the
  article's framing should not be imported over it.
- Hammer is recommended by two of Hammer's authors.

## Audit actions

- For every parser finding, say which flavour it is: an execution engine handed to the
  attacker, or a well-typed-looking object of the wrong type. The two have different fixes
  and the second is routinely written up as "not a real bug."
- Grep the input path for allocations and copies whose size comes from an input field, and
  for each ask whether that field was fully parsed and cross-checked before the size was
  used. This is the article's stated trigger for flavour one.
- Apply the legibility test to any hand-written automaton: pick a field the format defines
  and try to point at the code that parses it. Failure is a reportable structural finding
  on its own, ahead of any bug it is hiding, and detection lag is the consequence to
  state.
- Rank the input surface before reading it: constant-length fields, then variable-length,
  then sets of length fields constrained to agree. Read in reverse order.
- Ask what the deployed language is, not just the standard one. Enumerate the firewalls,
  proxies, WAFs, load balancers and scanners in front of the component and what they
  already refuse; where they have converged on a subset, recommend recognizing that subset
  explicitly rather than inheriting a de facto policy that any bypass silently widens.
- For any BER-family format, recommend a canonical encoding rule (DER or equivalent) and
  say what is being given up if it is refused.
- Ask of every correctness claim in scope — proof-carrying code, a verified compiler, a
  type-safety argument — whether it covers the parser or begins at the parsed
  representation. CompCert is the citable example of the latter.

## Rules

Rule 1 throughout: the whole article is an argument that computational power granted to
the input is privilege granted to the sender, and the bytecode/VM slogan is the compact
form. Rule 2 via parser-as-constructor: the parser must complete recognition and hand
downstream a well-typed object, because Morris's cost argument says downstream will not
re-check. Rule 3 via parser-equivalence undecidability above a syntactic threshold, with
PKI Layer Cake's twenty-plus readings of one certificate as the worked instance.

## Limits

- No original measurement. Every figure is quoted from another source or asserted from
  experience; the article is a position piece and should be cited as one.
- The CVE counts have no methodology, no database named and no date beyond August 2015.
  They support "XML's parsers have been attacked an order of magnitude more than JSON's";
  they do not support a per-parser or per-deployment rate.
- The 40% IPv6 figure is second-hand, qualified ("certain kinds of"), and from a draft.
- It does not claim regular or context-free parsers are safe — only that these are the
  classes in which computation can be predicted and equivalence established.
- It says nothing about session languages, nothing about how a grammar is distributed or
  maintained, and nothing about the cost of adopting a parser generator in an existing
  codebase. The "Stone Age of parsing" diagnosis is not accompanied by a migration path.
- The Nginx criticism is about legibility, not about hand-writing: the article explicitly
  allows a hand-coded finite automaton, subject to the legibility caveat.

## Existing coverage

### What the skill draws from it

`references/shotgun-parsers.md` is the only file naming it in a `## Sources` block (lines
227–229). Four other passages rest on it without naming it.

- **`shotgun-parsers.md:101–112`**, the "hand-coded automaton whose grammar is not
  legible" red flag, is this article's Nginx paragraph rebuilt as an audit action, with
  the 2300 lines / 57 switches / 272 case labels, CVE-2013-2028, CVE-2002-3092 and the
  eleven-year gap. **Supported** against "Building a Secure(r) Parser" in every
  particular. The tree adds "Detection lag is the cost of an illegible recognizer, so
  report it as a finding about the code's structure rather than waiting to find the bug it
  is hiding" — a fair reading of "if the expected valid input is not intelligible from the
  code, finding bugs in it can take forever," though the phrase "detection lag" is the
  tree's. `bibliography/ resolutions.md` records CVE-2013-2028 and CVE-2002-3092 as
  unresolved because they are not index rows; both are printed in this article, so the CVE
  numbers themselves are corpus-attested even if the CVEs are not separate sources.
- **`SKILL.md:153–157`**, Step 3: "A parse can also succeed on well-formed input and
  construct the wrong thing — an unbounded ASN.1 integer landing in a platform-width int,
  a hexadecimal chunk length becoming a negative signed value — which is a parser bug even
  though nothing was malformed." **Supported**, and this is the article's flavour-two
  paragraph with both of its examples, in its order. It carries no attribution and does
  not appear in `bibliography/mentions.md`'s SKILL.md table at all. Proposed remedy: no
  wording change, but the passage should be recorded as a draw on this article.
- **`asn1-format.md:90–100`**, "INTEGER is the canonical wrong-type bug," says outright
  that "the mismatch is the second flavour of parser bug from Step 3" — so the file
  already depends on a two-flavour taxonomy whose source is this article and which is
  stated nowhere in the tree. **Supported**; the taxonomy is worth writing down once, in
  `shotgun-parsers.md` or Step 3, rather than being referred to as an established fact.
- **`grammar-classification.md:77`**, "the slogan from the ICS talk is that sufficiently
  complex input becomes indistinguishable from executable byte code," is **misattributed
  by omission** rather than wrong: the S4x14 deck does carry the first clause, but this
  article is the published, citable version *and* carries the second clause, which the
  tree drops. The second clause — "the code receiving it is indistinguishable from a
  virtual machine" — is the half that maps onto the very next thing that file asks for,
  classifying the recognizer. Proposed wording: "…is indistinguishable from bytecode, and
  the code receiving it from a virtual machine," with this article cited beside the deck.
- **`cbor-format.md:85–86`** and **`asn1-format.md:99`** both use the phrase
  "Bignum-to-Fixnum," which `resolutions.md` marks unresolved with the note "No corpus
  paper uses 'Bignum-to-Fixnum'." **That is now wrong.** This article uses both words in
  the same sentence: "instead of the syntactically correctly encoded Bignum unbounded
  integer, the parser creates a bounded platform-default Fixnum." The phrase is this
  article's, and both mentions resolve to it.

### Three open citations this article closes

Independent of the passages above, and worth flagging for whoever next touches
`bibliography/`:

1. **`asn1-format.md:27–30`**, "the PKI Layer Cake work found over twenty distinct ways
   that SSL/TLS implementations could interpret the same certificate." `resolutions.md`
   marks this ambiguous, noting that "neither states the 'over twenty' count on any page
   grep reached." This article states it exactly, including the Common Name emphasis.
2. **`weird-machines.md:96–98`**, page tables and descriptor tables "shown to compute
   without executing any instructions," marked unresolved. This article carries the MMU
   result and cites Bangert et al.'s "instruction-less computation" by that name.
   `weird-machines.md:86`, relocation and symbol tables, has the same secondary support
   here (Shapiro et al., WOOT 2013).
3. **`xml-format.md:4`**, "the format with the most CVEs against its parsers of any in
   common use — over 500 in the NVD by 2017," marked unresolved with "The NVD CVE count is
   in no corpus paper." This article gives "over 600 associated CVEs" as of August 2015 —
   a *larger* count at an *earlier* date, so the two figures cannot both be counting the
   same thing. Either the tree's figure has a source outside the corpus that should be
   named, or it should be replaced by this article's, which comes with a useful companion
   (JSON at about 60) and an explicit hedge.

### What the skill does not draw from it, and could

- **Subsetting by deployment.** "Rough consensus of firewalls" — IPv4 options effectively
  removed from the deployed language by middleboxes, and IPv6 extension headers heading
  the same way with up to 40% of certain packets dropped — has no home in the tree.
  `format-design.md`'s "recognize a subset you define" is the closest, and it treats the
  subset as something the auditor proposes; this article's point is that a subset may
  already exist as deployed policy and can be made explicit at low cost. It is also the
  counterweight to `filters-and-detectors.md`, which treats filters as a liability: here
  the filter fleet is a de facto grammar, and the danger is that nothing wrote it down.
- **The exploiter's syntactic triage.** Ordering an input surface by variable-length
  fields and by mutually-constrained length fields is a cheap reading order that nothing
  in `SKILL.md`'s Step 2 or `format-design.md` currently gives.
- **The verification/co-design point.** `parser-combinators.md` and
  `grammar-classification.md` recommend generated recognizers; neither says that a
  correctness proof over the program is worth nothing if the parser sits outside it, and
  CompCert-verified-from-the-AST is the memorable instance.
- **Morris's cost argument** for why the rest of the program cannot re-check. `SKILL.md`
  Step 3 asks for "a data type that can only hold valid input"; this is the reason it has
  to be a type rather than a convention, and it is a 1973 citation rather than an
  assertion.
- **"Blaming the victim."** The claim that context-sensitive protocols can require solving
  undecidable problems, so a developer failure is a format failure, is the framing
  `reporting.md` needs when a finding lands on someone's code but the fix is the format's.
