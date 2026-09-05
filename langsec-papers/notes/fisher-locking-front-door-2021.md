# fisher-locking-front-door-2021

## What it is

Kathleen Fisher's LangSec 2021 keynote, 30 slides, in two halves. The first is a
post-incident review of six parsing-related breaches — Heartbleed, the PPP daemon RCE,
Cloudbleed, Psychic Paper, Equifax, Apache SOLR — each reduced to a named cause, then
aggregated into a four-category taxonomy of input-validation failures. The second is a
survey of the high-assurance parsing toolchain organised as a four-stage pipeline: write a
formal specification, validate the grammar, generate a parser from the specification, vet
the client code. Tools are positioned on a ladder ordered by expressiveness, with the
verified implementations available at each rung and their measured costs. It contributes
no new result of its own; its value to the skill is the incident inventory with numbers,
the verified-tooling inventory with costs, and the two grammar-validation properties,
which appear nowhere else in the corpus.

## Claims and figures

**Incidents.** Heartbleed affected up to 55% of the Alexa Top 1 Million (The Matter of
Heartbleed, IMC 2014). The structural fact, taken from EverParse: `HeartbeatMessage`
carries a variable-length `padding` field with no length prefix in the struct;
`padding_length` is not a struct member at all but is defined semantically as
`TLSPlaintext.length - payload_length - 3`. Fisher's gloss — very unusual among TLS types,
the length of a field depends on non-local data — and EverParse's — the type is not
expressible in QuackyDucky. The PPP daemon flaw spans versions 2.4.2 to 2.4.8, every
release from 2003 to 2020, seventeen years; `eap_request()` and `eap_response()` copy
supplied data without validating its size, triggered by an unsolicited malformed EAP
packet to a client or a server. Cloudbleed: the Ragel error action `$lerr{ ... fgoto
script_consume_attr; }` on `script_consume_attr` omits the `fhold` that the success action
performs, so the pointer steps past the end of the buffer, and the end-of-buffer test used
`==` rather than `<=`. Psychic Paper: iOS encodes entitlements as plists and has *at least
four* plist parsers that differ on erroneous data; the parser queried to vet an app saw an
empty entitlement request while the parser queried to approve actual actions saw a
non-empty list including `task_for_pid-allow`. Fisher notes the Android Master Key bugs
are the same shape. Equifax: 147 million people, a $425M settlement, full RCE with the web
server's privilege; Struts's Jakarta Multipart parser throws on an unexpected
`Content-Type`, `LocalizedTextUtil.findText` builds the error message from the header in
unescaped form, the header is an OGNL expression, and OGNL reaches
`java.core.ProcessBuilder`. Apache SOLR at 7.1 and below: the XML query parser was
configured to permit new DTDs and external entity expansion, the Java default
configuration was the unsafe one, and SOLR reported the errors *after* the attacker's
actions had executed.

**Aggregates.** 80% of CVEs relate to input-validation failures (SafeDocs BAA). The 2020
CWE Top 25 has XSS at #1 and improper input validation at #3. More than 1,000 parser bugs
have been reported for Mozilla products in PDF, ZIP, PNG and JPG (citing Bohemia, LangSec
2021). A study of OpenSSL from January 2015 to June 2016 enumerated 47 vulnerabilities, of
which 13 came from shotgun parsing and 11 from processing invalid input or failing to
reject known-invalid input — more than half the security bugs from parsing (The Seven
Turrets of Babel, SecDev 2016). XML had 850 CVEs against JSON's 96 as of 2017 (Curing the
Vulnerable Parser, ;login: Spring 2017). The SoK: XML parser vulnerabilities table (WOOT
2016) is reproduced whole: thirty parsers across .NET, Java, Perl, PHP, Python, Ruby and
Android scored against a dozen-plus billion-laughs, XXE and SSRF attack classes, with
per-parser vulnerability counts running from 0 to 13. The slide is shown for its breadth;
the individual cells are small and rotated and should be read from the WOOT paper rather
than from the deck.

**The taxonomy of causes**, with incidents mapped onto it. Software design flaws:
processing input before validation, i.e. shotgun parsing (Equifax, SOLR); improperly
handling detected error conditions (Cloudflare, Equifax, SOLR); having more than one
inconsistent parser for the same data (Psychic Paper). Grammar design flaws: excessive
complexity, allowing remote code execution, Turing-complete languages, untagged unions
(Heartbleed, PPP, Equifax, SOLR, PDF). Validator implementation errors: failing to detect
all errors, often length-related (Heartbleed, PPP); permissive processing of invalid input
(Psychic Paper); malleability errors, more than one representation for the same semantic
value, in crypto-related pipelines. Incomplete specifications.

**The ladder**, ordered by increasing expressiveness and, generally, decreasing
performance and decreasing confidence in security: regular expressions; regexes with
refinements such as backreferences; CFGs with restrictions; visibly pushdown automata;
LL(1) and LL(k), which admit top-down parsers but forbid left recursion; deterministic
context-free (SLR, LR(k)), which "support decidable equivalence testing" and parse in
linear time with a deterministic pushdown automaton; non-left-recursive CFGs such as
ALL(*); CFGs; context-sensitive grammars; PEGs, using a biased choice operator; and
specialized languages for capturing data dependencies. PEGs and the data-dependency DDLs
are flagged as exceptions to the declining-performance pattern. A second copy of the slide
annotates each rung with the venues at which machine-checked parsers for it exist.

**Verified tools, with costs.** Verbatim: a Coq lexer generator built on Brzozowski
derivatives that formalizes maximal munch for ambiguity resolution, with soundness,
uniqueness, completeness and termination proved, extracted to OCaml; quadratic rather than
linear, still not linear after memoized lexing because Coq's core library has no
constant-time lookup — cite [[egolf-verbatim-2021]], not this summary. CoStar: a Coq
implementation of a functional ALL(*) — the algorithm under ANTLR 4 — accepting any
non-left-recursive CFG, proving soundness, completeness and termination without a fuel
argument, and correctly reporting ambiguity; linear in practice like ANTLR, with average
slowdown against ANTLR running from roughly 4.4x to 52.2x across the JSON, XML, DOT and
Python benchmarks. EverParse: QuackyDucky, an untrusted compiler, translates a C-like TLV
description into the LowParse monadic combinator library; F* tactics prove the generated
parsers safe, correct (parsing inverts serialization) and non-malleable — each message has
a unique binary representation — and KreMLin extracts zero-copy C; applied to every format
in TLS 1.0–1.3, the QUIC record layer, the DICE Measured Boot protocol, a Bitcoin block
format, and roughly 100 formats in the Hyper-V Virtual Switch, with performance
competitive with hand-written code. PDF: PARSEC's two-stage architecture parses syntax and
then validates semantic properties, with a PEG-style ACL2 parser starting at the
unambiguous trailer serving as reference for the operational C parser, and semantic rules
derived from the Arlington PDF DOM, the machine-readable version of the 700-plus-page ISO
32000-2 standard.

**Validating the grammar**, which Fisher says requires systematic testing rather than
verification and requires converting the grammar into parse and print functions first. Two
properties:

- everything printable is parsable — `forall x:A. parse(print x) == Just x`;
- and the grammar admits nothing it should not, which Fisher marks "often overlooked" —
  `forall s:String. case parse s of {Just x -> print x == normalize s; Nothing -> True}`,
  annotated "not easy to generate appropriate strings to test this property".

Approaches named alongside: confirm the grammar is in its declared class,
non-left-recursive, unambiguous and non-malleable; differential-test grammars as Petr4
(POPL 2021) does; systematically generate test cases for a human to judge; and watch for
drift over time as PADS (PLDI 2005) does, which matters more for grammars inferred from
examples or from code.

**Bohemia** (LangSec 2021) applies Equivalence Modulo Inputs to parser *generators*:
semantics-preserving grammar mutations — prune dead productions, add new productions, roll
and unroll productions — with the library then checked to accept the same strings. Nine
bugs across five libraries: Lark 4, Derpy 2, Nearley 1, Happy 1, Earley.rb 1, all infinite
loops or memory exhaustion. It does not test LL or PEG libraries, because those cannot
handle arbitrary context-free grammars. Cite [[paranjpe-bohemia-2021]] for any of this;
the keynote reproduces one table.

**Superion** (ICSE 2019) extends AFL with grammar-aware strategies because AFL trims and
mutates at the bit and byte level and so cannot maintain well-formedness: trimming
eliminates subterms rather than random bytes, and mutation inserts or replaces tokens from
a dictionary and replaces subtrees with alternates drawn from another test program. 21 new
vulnerabilities with 16 CVEs across libplist, WebKit, Jerryscript and ChakraCore.

**The client-code checklist**, given verbatim as best practice: use one parser for each
type of input, and where multiple are unavoidable check them for equivalence, formally if
possible; ensure client code responds appropriately to every error condition the parser
can signal, possibly via grammar-derived templates; structure client code to avoid shotgun
parsing, validate then process, noting that shotgun parsing may be detectable by static
analysis where input taints spread deep into the control-flow graph without validation
(SPW 2016); and use standard security testing, greybox fuzzing as in AFL and whitebox
fuzzing as in SAGE.

## Generalizes

**Grammar validation is a distinct activity from parser verification, and it has two
directions.** The corpus tests parsers against formats and implementations against each
other; it does not currently ask whether the *grammar artifact* is right. Both directions
are checkable, and Fisher's observation that the second is the neglected one matches the
corpus's own thesis: a grammar that accepts more than the format is exactly the
over-permissiveness the whole skill is about, moved one level up into the specification.
Two neighbouring notes carry the machinery this needs and should be placed with it:
[[hermerschmidt-unparsers-2015]] has the round-trip correctness property for unparsers and
its adversarial extension, which is the first of Fisher's two directions done properly,
and [[rozner-grammar-test-generation-2018]] has grammar-driven test generation, which is
the tooling the second direction demands.
The stated difficulty — generating strings to test the second property — is the honest
cost and belongs with the recommendation.

**The parser generator is a component that can be wrong, and there is a way to test it.**
Semantics-preserving grammar mutation is a differential technique aimed at the tool rather
than at the parser, and it found nine real bugs in five widely used libraries. That
changes the shape of the recommendation "generate the parser from the grammar": the
generator joins the trust chain, and the audit can say so and name the test.

**Deterministic context-free is the rung where equivalence becomes decidable.** The ladder
states it explicitly, which makes it a concrete target when recommending that a format be
weakened: at or below DCF, "these two implementations accept the same language" is a
question with an answer, and above it, it is not. That is Rule 3 with a line drawn on it.

**Verified parsers exist at named rungs and cost measurable amounts.** An auditor
recommending generation from a grammar can now say which rungs have machine-checked
implementations and quote a price — a 4.4x-to-52.2x slowdown against ANTLR for a verified
ALL(*), quadratic instead of linear for a verified derivative-based lexer, competitive
performance for a verified TLV parser generator over a restricted domain. The corpus
values honest costs; these are the numbers.

**Two named incidents carry structure the corpus wants.** Psychic Paper is the clean
instance of a vetting parser and an enforcing parser disagreeing about the same bytes,
with a count attached — four parsers for one format inside one operating system. SOLR is
the clean instance of errors reported after the attacker's actions have already run, which
is Rule 2 violated by the error path itself. Heartbleed's padding field is the clean
instance of a length defined by arithmetic over non-local data rather than by a prefix,
and it comes with EverParse's admission that a production DDL cannot express it.

## Specific

The tool inventory is a 2021 snapshot and will date; the venue annotations on the ladder
are useful for finding the work and not for citing it. The XML parser table is specific to
XML libraries at 2016 and belongs, if anywhere, in the XML file. The Arlington DOM and
PARSEC details are PDF's.

## Audit actions

- Where a project has a grammar artifact — a `.proto`, an ANTLR or ABNF grammar, a Kaitai
  `.ksy`, a DDL description, a JSON Schema — ask whether it has been tested in both
  directions, and expect the answer to cover only the first. The second requires a string
  generator that produces near-misses, and saying so is part of the recommendation.
- Where a parser is generated, add the generator to the inventory of components in Step 1
  and ask what tests it against its own semantics. Nine bugs in five libraries is the base
  rate to quote.
- Ask whether the format sits at or below deterministic context-free. If it does,
  equivalence between two implementations is decidable and a codebase with two parsers is
  leaving a mechanical check unused; if it does not, say that the agreement can only be
  tested for.
- Check that every error the parser can signal has a handler in the client, and check the
  order: SOLR reported the error after the action. In generated parsers, the set of
  signallable errors is enumerable from the grammar, so this is a completeness check
  rather than a hunt.
- Where a length is defined by arithmetic over values outside the field's own container —
  Heartbleed's `TLSPlaintext.length - payload_length - 3` — report it as a non-local
  length and check that the arithmetic is done in a width that cannot underflow.
- Where two parsers exist for one format and one of them makes a security decision about
  input the other will consume, enumerate the inputs on which they disagree. Psychic Paper
  is the case to cite.
- When fuzzing is the recommendation, say grammar-aware fuzzing: byte-level trimming and
  mutation destroy well-formedness and so never reach the deep code paths.

## Rules

All three. Rule 1 through the ladder and the grammar-design-flaw category (excessive
complexity, Turing-complete languages, untagged unions). Rule 2 through the
processing-before-validation and error-handling categories, with SOLR and Equifax as the
worked cases. Rule 3 through Psychic Paper, through the checklist's "check them for
equivalence, formally if possible", and through the ladder's identification of
deterministic context-free as the rung where that is decidable.

## Limits

- A keynote survey. Every number is cited from other work and none is measured here; each
  should be cited from its source (IMC 2014, SecDev 2016, WOOT 2016, ;login: 2017, ICSE
  2019, LangSec 2021) rather than from these slides. Two of the surveyed works are already
  in the corpus with their own notes — [[egolf-verbatim-2021]] and
  [[paranjpe-bohemia-2021]] — and everything about them belongs to those notes. What this
  keynote uniquely supplies is the incident inventory, the taxonomy, the ladder with its
  decidability line, the grammar-validation properties, and the client-code checklist.
- The 80%-of-CVEs figure comes from a DARPA broad agency announcement, which is a
  programme-justification document, not a study. Treat it as an order of magnitude.
- The 850-versus-96 CVE comparison for XML and JSON is not normalized for deployment,
  parser count, format age or research attention, and the deck does not claim it is.
- The OpenSSL 13/47 and 11/47 figures are one library over eighteen months, categorized by
  the Seven Turrets authors; the categories overlap in principle and the deck does not say
  whether any vulnerability was counted twice.
- The expressiveness-versus-performance ordering is hedged as "generally" on the slide
  itself, and the deck marks PEGs and DDLs as exceptions. Do not quote it as a rule.
- "Support decidable equivalence testing" is stated for deterministic context-free without
  the complexity, which is not small; the deck gives no cost for the check.
- The CoStar slowdown range is read from a bar chart with two series per benchmark; the
  outer values are 4.4x and 52.2x and the intermediate attributions are not legible from
  the slide.
- EverParse's guarantees are stated for tag-length-value authenticated message formats.
  Non-malleability and inverse-of-serialization are properties of that restricted domain,
  and the deck records that QuackyDucky could not express the Heartbeat type.
- The two grammar-validation properties are stated as things to test, not to prove, and
  the second has no method attached beyond "not easy".
- Bohemia's nine bugs are all infinite loops and memory exhaustion — availability, not the
  acceptance differentials one might hope EMI would find — and it does not test LL or PEG
  libraries at all, which excludes most of the tools this skill recommends.
- The verified-parser inventory is a 2021 snapshot with open challenges stated for every
  entry: performance, usability, and integration with client code.

## Existing coverage

Partially covered and mostly not. `shotgun-parsers.md` has the pattern, the symptoms, the
tainted-path-length measurement from SPW 2016, and refactoring recipes, but none of the
incident cases and none of the aggregate numbers — no `grep` in the tree matches
"Turrets", "47", "Equifax", "Struts", "SOLR", "OGNL", "plist" or "Psychic".
`context-sensitivity.md` mentions Heartbleed in one clause as "a length inside a record
exceeding its container" and does not have the padding-field structure or EverParse's
inexpressibility admission. `parser-combinators.md` covers DDLs, "'Verified' is a scoped
claim", Cloudbleed as a generated parser in an unsafe host language, and honest costs, and
its Sources already include the ACL2/PARSEC work — but it has no inventory of verified
parsers by rung and no performance figures for them. `differentials.md` lists "a validator
run at ingest and a processor run later" as a place a second parser hides and has the
Android Master Key case; Psychic Paper is the same shape with a count and is not there.
`grammar-classification.md` has the ladder and "Writing the grammar down" with its
vehicles, but nothing on validating the grammar artifact once written and nothing on
deterministic context-free as the decidability line for implementation equivalence.
`grammar-inference.md` covers fuzzing as language learning but has nothing on
grammar-aware fuzzing as a technique to recommend. `xml-format.md` is the natural home for
the WOOT 2016 table if any of it is used. Among the notes,
[[hermerschmidt-unparsers-2015]], [[rozner-grammar-test-generation-2018]],
[[egolf-verbatim-2021]] and [[paranjpe-bohemia-2021]] all bear on the second half of this
keynote and should be read before deciding where any of it lands.
