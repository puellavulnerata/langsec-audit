# sassaman-langsec-tr-2011

## What it is

Dartmouth College Computer Science Technical Report TR2011-709, 25 November 2011, 31
pages, by Sassaman, Patterson, Bratus, Locasto and Shubina. It is the long-form statement
of the langsec argument and the source most of the corpus's vocabulary descends from. Two
parts. Part I (Sections 2–8) applies decidability results from formal language theory to
two problems: safely accepting input in one component, and two components interpreting the
same message identically. Part II (Sections 9–12) restates the same conclusions as
informal design principles for protocol designers, developers and auditors, and says
explicitly that a reader who wants the recommendations may skip Part I. The method is
argument plus worked examples, not measurement: SQL validation via subgrammars (§5.1),
PKCS#1 proved context-sensitive and given an attribute grammar (§5.2), X.509 attacked by
parse tree differentials (§6), and IDS/NIDS composition analysed as a grammar-matching
problem (§7).

## Claims and figures

**The ladder and what is decidable on it (§3.1, Figure 1).** A parser must be at least as
strong as the input language, since a weaker automaton cannot decide a stronger language.
Equivalence of two recognizers is decidable for regular and deterministic context-free
languages — the shaded region of Figure 1 — and undecidable from nondeterministic
context-free upward. Containment, `L(G) ⊆ L(H)`, is undecidable even for deterministic
context-free grammars, "except for a particular construction detailed in [22]", which is
the Dejector subgrammar construction of §5.1. Recursively enumerable input grammars are a
security risk in a specific sense: "malicious input could cause its parser to fail to halt
— a syntactic denial of service — or perform arbitrary computation."

**The rubric (§3.1).** "Use a sufficiently strong parser for an input language, but no
stronger", which the report says is echoed in the W3C's Rule of Least Power.

**Three parser properties (§3.1, after Lamport).** Soundness is a safety property — a
sound parser accepts only strings in its language. Completeness is a liveness property — a
complete parser accepts every string in its language. Termination is a safety property — a
terminating parser halts on every string presented to it, in the language or not.

**Ambiguity and determinism (§3.1).** "All unambiguous context-free grammars are
deterministic", cited to [23]; the equivalence problem for deterministic CFGs is decidable
while containment is not, cited to Sénizergues [9]; and deciding whether an arbitrary CFG
is unambiguous is undecidable, cited to Floyd [31]. Also: a dangling-else grammar is
nondeterministic context-free at best, and if the shift-reduce conflict is resolved
without braces or an alternate syntax the resulting grammar is not context-free at all.
PostgreSQL, SQLite and MySQL all use LR grammars, so their query languages are
deterministic context-free.

**Cross-element dependency (§3.1).** "Any grammar in which the value of an element in the
string influences the structure of another part of the string is at least
context-sensitive", cited to Cui, Kannan and Wang's Discoverer [24] — the report states
the rule, it does not originate it. The instances given are HTTP's `Content-Length` and
IPv4's IHL and Length fields.

**Undecidable formats (§2, footnote 2).** Well-specified input languages are in the main
decidable, with named exceptions: XSLT, HTML5+CSS3 (undecidable by virtue of implementing
Rule 110), and PDF, partly through embedded JavaScript.

**The encoder/decoder model (§3.2).** Exploitation is characterized as finding `E(M)` with
`D(E(M)) ≠ M`. Source and destination equivalence is testable only if the automata are
weak enough; at nondeterministic context-free and above it is undecidable. Explicitly out
of scope: cases where `D(E(M)) = M` but two destinations act differently, which the report
calls divergent program semantics.

**Injection and its defenses (§4.1).** All injection leverages a weak boundary between
control and data channels. Five defense categories are named: escaping, tainting,
blacklisting, programmatic abstraction (control channel via an API, user input confined to
the data channel), and parse tree validation. Example 2 is HTTP parameter pollution: RFC
3986 observes that query components often carry `key=value` pairs but specifies nothing
about their syntax or semantics, `form-urlencoded` became the de facto encoding for both
GET query strings and POST bodies, and duplicate-key precedence is left to implementer
discretion — which lets an attacker override user-supplied data and bypass filters.

**Format strings are regular (§4.2, Example 4).** C's placeholder syntax is regular, and
the regular languages are closed under complement, so a positive validation routine
admitting only input containing no placeholders is easy to define.

**Dejector's subgrammar construction (§5.1).** Given a set of known-good queries and the
formal grammar of the target SQL dialect, transform the grammar into a subgrammar
containing only the rules needed to produce exactly those queries: delete unused
productions, and delete unused alternatives from retained productions, so `A ::= B|C`
becomes `A ::= C` when only the `C` branch is used. Compile the subgrammar with bison or
ANTLR. The resulting automaton is exact rather than heuristic or approximate, and it
compares an inbound query against all known-good structures simultaneously. Dejector uses
PostgreSQL's own lexer and bison grammar, which couples it to a parser revision but
removes the validator/target grammar mismatch.

**Regular approximations of SQL are unsound (§5.1.1).** Several automata-based validators
model the acceptable query set as a finite state machine, widening the flow graph to a
regular language for tractability. Wassermann et al. justified this by asserting that in
practice no function concatenates a string, a recursive call to itself, and another
string. The report examined the bison grammar generating the PostgreSQL parser and found
**four** such productions: `select_with_parens` and `joined_table`, which contain the
parenthesis-balancing syntax directly; `common_table_expr`, whose right-hand side contains
`'(' PreparableStmt ')'` where a `PreparableStmt` is itself a SELECT, INSERT, UPDATE or
DELETE; and the mutually recursive `a_expr` and `c_expr`, which recognize unary, binary
and arithmetic expressions. `a_expr` productions "appear throughout the PostgreSQL
grammar, and are the grammatical targets of nearly every category of SQLIA, since
user-supplied inputs typically correspond to productions on the right-hand side of an
a_expr."

**Validator/target grammar mismatch (§5.1.2).** Named instances: SQLGuard uses the ZQL
parser, CANDID a standard ANSI 92 parser augmented with MySQL extensions, SQLPrevent an
unspecified ANSI SQL; none provides an equivalence proof between its grammar and the
dialect it validates. The concrete consequence is CVE-2006-2313 and CVE-2006-2314: a
string that an encoding-unaware validator accepts as ASCII or Latin-1 is parsed by a
server using a multibyte encoding (UTF-8, Shift-JIS) so as to terminate a string literal
early.

**PKCS#1 (§5.2).** Theorem 1 proves PKCS#1 context-sensitive: Lemma 1 gives a
linear-bounded automaton with tape length *n* (the modulus size in bits) and states
q0…q67 that consumes `00 01`, a run of `FF`, `00`, a digest-encoding matched as a regular
expression, and then counts down over the hash; Lemma 2 argues via the context-free
pumping lemma that no part can be pumped. §5.2.1 gives the full attribute grammar, with
`Len` and `HashLen` attributes and fixed octet strings for MD2, MD5, SHA-1, SHA-256,
SHA-384 and SHA-512. The motivating attack is Bleichenbacher's 2006 RSA signature forgery
against implementations that do not correctly validate padding.

**Parse tree differential analysis (§6).** Give two implementations of the same
specification identical state and input, treat their decodings as concrete parse trees,
and enumerate the differences. Deviations indicate implementor discretion from
specification ambiguity, or an implementation mistake. The attacker's goal is
`M ≠ D(E(M))` with `M` semantically valid for the source and `D(E(M))` semantically valid
for the destination. The set `{MA ∪ MB | MA ≠ DB(EA(MA)), MB ≠ DA(EB(MB))}` is a **lower
bound** on the vulnerabilities on the composed system's attack surface. The technique is
credited to the authors' own PKI Layer Cake work [8]; the formalization is this report's.

**Order of differentials (§6.2.1).** Zeroth order: two implementations of the same
protocol, two steps — encode, decode. First order: two implementations of two *different*
protocols with a transformation between them (ASN.1 → HTTP), three steps — encode,
transform, decode. "The construction extends recursively."

**X.509 null terminator (§6.1, Example 5).** A CSR with Common Name
`www.paypal.com\x00.badguy.com`; the CA's decoder reads a Pascal-style string and signs
it, a browser's decoder reads a C-style string and sees `www.paypal.com`.

**Differentials as oracles (§6.2).** Two applications beyond code audit. First,
fingerprinting: an attacker can precompute a codebook of inputs whose responses partition
an anonymity set, degrading tools like Tor the way Panopticlick's browser identifiers do.
Second, Clayton's attack on British Telecom's CleanFeed filtering system, where TCP
packets carrying a chosen TTL played the proxy's redirection behaviour against
non-interdicted traffic to reveal which IP addresses hosted blocked material — three
protocols (TCP, IP, ICMP) across three parties. "To quote a hacker maxim, 'Composition
Kills'."

**Why monitors do not fix this (§7).** An IDS composed in front of a vulnerable target
must match at least those aspects of the target's input processing that are attack
vectors; without that it does not reduce insecurity and "may in fact increase it by adding
exploitable bugs of its own." Doing so "attempts to convert an input-validation kind of
undecidable problem into a computational-equivalence undecidable problem – hardly an
improvement in the long run." For NIDS, "the only hope of addressing this weakness was
precise matching of each target's session (re)assembly logic by the NIDS." For host-based
systems, Garfinkel's warning that "duplicating OS functionality/code should be avoided at
all costs." System-call sequence models are susceptible to mimicry attacks; enriching the
model makes matters worse — "'more powerful' maps to 'less reliable'." Schneider's work on
enforceable security policies, with Büchi automata terminating executions with bad
prefixes, is named as the closest prior treatment, and the report's proposed next step is
to treat the trace language as an input language to the policy automaton.

**Principle 1 (§10): "Starve the Turing beast."** An input language should be only as
complex as needed and the parser no more powerful than the language; for Internet
engineers, "a parser must not provide more than the minimal computational strength
necessary to interpret the protocol it is intended to parse", and "protocols should be
designed to require the computationally weakest parser necessary." An implementation
exceeding the computational requirements for parsing its inputs "should be considered
broken." Any increase in an input language's strength is a grant of additional privilege
and belongs in a formal risk assessment. This extends Least Privilege into what the report
names the **Minimal Computational Power Principle**: "computational power is privilege."
Named regression: HTML5+CSS is Turing-complete where HTML4 was not.

**Principle 2 (§10).** Secure composition requires parser computational equivalence, which
is undecidable starting from nondeterministic context-free languages, "and therefore
cannot in practice be checked even for differing implementations of the same communication
logic."
The mitigation is to keep the language of messages exchanged between components at the
minimum computational power required to recognize them.

**The decision problem has two halves (§10).** "A correct protocol implementation is
defined by the decision problem of whether the byte string received by the stack's input
handling units is a member of the protocol's language. This problem has two components:
first, whether the input is syntactically valid according to the grammar that specifies
the protocol, and second, whether the input, once recognized, generates a valid state
transition in the state machine that represents the logic of the protocol. The first
component corresponds to the parser and the second to the remainder of the
implementation."

**Weird machines (§9).** The exploit runs on a machine made of unanticipated states and
transitions; Dullien's observation is that this state space "explodes in the presence of
errors and bugs, and of transitions between them caused by crafted inputs." The searchable
source of those states is a programmer believing an input constraint is enforced and
coding to that belief, "actually creating implicit data flows and unexpected control flows
that contribute to the 'weird machine'."

**Defensive precedents (§11).** Blitzableiter (Felix Lindner, Recurity Labs) as an armored
recognizer for Flash, "engineered to maximally suppress implicit data and control flows
that help attackers construct malicious computations"; protocol normalization to remove
ambiguity and excessive computational power as a close correlate; and Bernstein's qmail
retrospective, from which the report takes three insights — avoid parsing whenever
possible, hand-crafting input handling code for efficiency is a dangerous distraction, and
UNIX context isolation primitives are a way of enforcing explicit data flows. Bernstein
names Least Privilege itself as a distraction; the report argues it should be updated
rather than discarded. §10.2 proposes going further, to hardware that reconfigures an FPGA
to expose only the automaton class the parsing task requires.

## Generalizes

Nearly all of it. The report is deliberately format-independent: the ladder, the
decidability boundaries, the rubric, the soundness/completeness/termination vocabulary,
the cross-element-dependency rule, the two-halves decomposition of the correctness
decision problem, the parse-tree-differential technique and its order hierarchy, the
argument against monitors, and both design principles are stated over arbitrary input
languages and hold for any format or protocol.

Two constructions generalize past their examples and are worth naming as such. The
subgrammar construction is not about SQL: it is the general way to obtain a filter whose
accepted language is contained in a consumer's, given the consumer's grammar. And the
first-order differential — two protocols with a transformation between them — is the shape
of every gateway, transcoder and serialization boundary, not only ASN.1-to-HTTP.

## Specific

The PostgreSQL production names (`select_with_parens`, `joined_table`,
`common_table_expr`, `a_expr`, `c_expr`) are a fact about one grammar at one revision,
though the finding they support — that a regular approximation of a real SQL grammar is
unsound at exactly the productions user input lands in — is what transfers. The PKCS#1
attribute grammar's octet strings are specific to those six digest algorithms.
CVE-2006-2313/2314 are PostgreSQL-specific instances of a general validator/target
encoding mismatch. Dejector's coupling to a specific PostgreSQL parser revision is a
property of that implementation choice, not of the construction. The CleanFeed TTL
mechanics are specific to that system.

## Audit actions

Things in this report that would change what an auditor does and are not in the tree:

- **Cut the accepted subset out of the consumer's own grammar.** Where a component filters
  or constructs input for a stronger downstream language, the subgrammar construction of
  §5.1 gives containment by construction — delete unused productions and unused
  alternatives from the *target's* grammar and generate a recognizer from what remains —
  which is the one route to `L(filter) ⊆ L(consumer)` the report allows past the general
  undecidability of containment (§3.1). Recommend it wherever the tree currently says
  "recognize a subset you define."
- **Ask which grammar the validator uses.** §5.1.2 is a checklist item: a validator built
  on a different grammar from the component it protects has an unproven equivalence
  obligation at its centre. Sharpen it with the encoding case — CVE-2006-2313/2314, where
  the validator assumed a single-byte charset and the server did not.
- **Refuse regular models of strong languages, with the citation.** The four PostgreSQL
  productions are a concrete refutation of the "in practice nobody writes recursive
  concatenation" assumption that regular-approximation tools rest on. Any tool modelling
  an accepted query or command set as an FSM is over-permissive, and the report says
  where.
- **Duplicate-key precedence across input channels.** HTTP parameter pollution (§4.1,
  Example 2) is an accept-set decision that RFC 3986 does not make, and it spans query
  string and body. The tree covers duplicate keys for JSON, CBOR and YAML and has nothing
  on the HTTP parameter case; there is no `http-format.md` for it to live in.
- **Name the defense category.** Escaping / tainting / blacklisting / programmatic
  abstraction / parse tree validation is compact report vocabulary that says immediately
  which of the five a codebase chose and which it could have.
- **Differentials as a fingerprinting and deanonymization capability** (§6.2). For systems
  with an anonymity or unlinkability requirement, an attacker's differential codebook
  partitions the user set. Nothing in the tree treats a differential as a privacy finding.
- **A policy mechanism's trace language is an input language** (§7, on Schneider). Where a
  system enforces a policy over sequences of events, the automaton's acceptance of those
  traces is a recognition problem with a class, which is the session-language argument
  arriving from the policy side.

## Rules

All three, and the report is the origin of the skill's framing for two of them.

Rule 1 is Principle 1 verbatim — minimal computational power, computational power is
privilege, an over-powerful implementation "should be considered broken". `SKILL.md` cites
the Postel patch for Rule 1; the TR states it at greater length and supplies the Least
Privilege parallel.

Rule 2 is §10's decomposition of the correctness decision problem into syntactic validity
(the parser) and a valid state transition (the rest of the implementation), which is
exactly the split `SKILL.md` uses to divide Steps 3 and 4.

Rule 3 is Principle 2 — secure composition requires computational equivalence, undecidable
from nondeterministic context-free upward — together with §6's parse tree differential as
the thing you do instead, and §7's argument that a monitor does not escape the problem.

## Limits

- **Nothing is measured.** No corpus, no experiment, no base rate, no evaluation of any
  proposed technique. Every claim is an argument from decidability plus a worked example.
  Any figure in the tree attributed to this report should be a *count in a grammar* (the
  four PostgreSQL productions) or a *hierarchy* (zeroth/first order), never a rate.
- **The context-sensitive half of parse tree validation is not here.** §5.1, note 5: "our
  examination of the context-sensitive languages has been omitted for space, but is
  available in the extended version", and §8 lists extending parse tree validation to the
  context-sensitive languages via attribute grammars as future work. The PKCS#1 attribute
  grammar is presented, but no validator generated from it.
- **The tooling is future work.** §8: automated parse tree differential tools ("akin to
  smart fuzzers") and the compositionally correct verified network stack are both plans.
  Do not cite the report for a tool that exists.
- **Undecidability is about arbitrary grammars in a class, not about a given pair.** The
  report's own §3.1 records that equivalence *is* decidable for two deterministic CFGs,
  and §5.1's construction sidesteps containment entirely. "Can only be tested for" is the
  right reading; "cannot be established for any pair" is not.
- **Lemma 2's pumping argument does not survive either reading.** §5.2 fixes *n*, the
  modulus size, and argues that pumping any part of the string makes it too long or too
  short to be in P — but for fixed *n* the language is finite and therefore regular, and
  over the union across moduli the `FF` run pumps into a valid block for a larger modulus.
  Proof 3 also restates the pumping lemma's side condition as `|wy| ≥ 0` where §3.1 gives
  `|wy| > 0`. The practical claim the corpus draws from §5.2 — that a length relation
  across elements is what puts a padding format above context-free, and that an attribute
  grammar is the vehicle for it — does not depend on this proof.
- **"All unambiguous context-free grammars are deterministic" is stated in one direction
  only**, cited to [23]. The report does not assert the converse.
- The cross-element-dependency rule is quoted from Cui, Kannan and Wang [24], not proved
  here.
- **§7 is an argument against monitors that replicate a target's computation**, not
  against front ends generally. §11 endorses an armored recognizer and protocol
  normalization. A report citing §7 to reject a validating front end has misread it.
- Explicitly out of scope (§3.2): destinations that agree on the decoded message and act
  differently.
- Part I's ordering claim about Dejector — "the first peer-reviewed description" — is a
  claim about publication history, not about the technique's originality; the report names
  three independent discoveries and says Su and Wassermann later arrived at the same
  construction.

## Existing coverage

This report is cited in `SKILL.md` and in seven reference files. What follows is what
actually rests on it, and whether it holds.

**`SKILL.md`**

- Lines 37–43, Rule 1. Sources credits `sassaman-postel-patch-2012`. **Supported** here
  too, and more fully: §10 Principle 1 is the same rule with the Least Privilege parallel
  and the "should be considered broken" verdict. Not a defect; worth knowing the TR is a
  second, longer source for Rule 1 rather than silent on it.
- Lines 48–52, Rule 3, and Sources at 283–286. **Supported** — §10 Principle 2, "becomes
  Undecidable starting from non-deterministic context-free languages", and §3.1 for
  decidability at and below deterministic context-free.
- Lines 53–56, "Steps 3 and 4 are two halves of one question". **Supported**, and it is
  near-verbatim §10: syntactic validity per the grammar is the parser's component, a valid
  state transition in the protocol's state machine is the remainder of the
  implementation's. `SKILL.md`'s Sources does not credit the TR for this, only for Rule 3.
  This is the tree's most load-bearing uncredited borrowing from the report.

**`references/grammar-classification.md`**

- Lines 9–15, the decidability table. **Supported** — §3.1 and Figure 1's shaded region,
  including the parenthetical "(containment is not)" at deterministic context-free, which
  is §3.1's "though the containment problem is not".
- Lines 17–22, the two lines that matter, including "a syntactic denial of service".
  **Supported**, §3.1, verbatim phrase.
- Lines 24–25, "Unambiguous context-free grammars are exactly the deterministic ones", and
  the same wording in Sources at 180–181. **Overstated.** The report states one direction
  only: "All unambiguous context-free grammars are deterministic [23]". The word "exactly"
  adds a converse the source does not assert (and which fails in general — the even-length
  palindromes have an unambiguous grammar and are not deterministic). The *use* the file
  makes of it at lines 24–26 — that ambiguity pushes a format across the determinism line
  — runs in the direction that is true, so the finding is the citation, not the advice.
  Proposed wording: "Every deterministic context-free grammar is unambiguous, so ambiguity
  is not a cosmetic defect: it is what pushes a format across the first line."
- Line 26–28, unambiguity of an arbitrary CFG undecidable. **Supported**, §3.1, cited to
  Floyd.
- Lines 69–72, the rubric and the W3C Rule of Least Power. **Supported**, §3.1, verbatim.
- Line 74, "Computational power is privilege." **Supported**, §10.
- Lines 84–89, soundness / completeness / termination. **Supported**, §3.1, near-verbatim
  including the safety/liveness classification. Not credited to the TR in this file's
  Sources, which names only three items.
- Lines 111–114, embedded languages; "HTML5 with CSS3 is in this category; HTML4 was not".
  **Supported**, §10 and footnote 2 (Rule 110), and footnote 2 also supplies XSLT and PDF.
- Lines 131–136, C's format-string placeholder syntax is regular and the regular languages
  are closed under complement, so a positive validation routine is easy. **Supported**,
  §4.2 Example 4, near-verbatim. Not credited in this file's Sources.
- Lines 166–168, PKCS#1 proved context-sensitive and given an attribute grammar.
  **Supported**, §5.2 and §5.2.1 — with the caveat above about Lemma 2's proof, and the
  scope note that the grammar covers exactly six digest algorithms.

**`references/context-sensitivity.md`**

- Lines 21–26, the cross-element-dependency rule attributed to the five authors, with
  `Content-Length` and IPv4's IHL and Length as instances. **Supported**, §3.1,
  near-verbatim including both examples. One attribution nuance: the report cites Cui,
  Kannan and Wang's Discoverer for the rule, so "from the TR" is where it appears rather
  than where it originates. Sources at 226–228 has the same shape.

**`references/differentials.md`**

- Lines 10–16, the parse tree differential "formalized by" the five authors. **Supported**
  and correctly hedged: §6 credits the technique itself to the authors' PKI Layer Cake
  work [8] and formalizes it here. "Later IEEE Systems Journal 2013" is not verifiable
  from this document; `resolutions.md` records it corroborated by
  `goodspeed-phantom-boundaries-2014`.
- Lines 13–16, comparing trees rather than verdicts. **Supported**, §6: identical state
  and input, decodings as concrete parse trees, differences enumerated.
- Lines 19–21, X.509 as the canonical demonstration. **Supported**, §6.1 and Example 5.
- Lines 34–42, the zeroth/first-order hierarchy with its step counts and the recursive
  extension. **Supported**, §6.2.1, exactly.
- Lines 49–53, Clayton and "composition kills". **Supported**, §6.2, including the three
  protocols and three parties. One scope drift: the file calls CleanFeed "a national
  content-filtering system"; the report calls it British Telecom's, an ISP system. Say
  "a national carrier's content-filtering system" and the claim is exact.
- Lines 55–63, do not fix a differential with a monitor. **Supported**, §7, near-verbatim
  on both halves — the undecidable-for-undecidable trade and the monitor's own bugs.
- Lines 65–68, the NIDS evasion history and matching reassembly semantics. **Supported**,
  §7: "the only hope of addressing this weakness was precise matching of each target's
  session (re)assembly logic by the NIDS". "Normalization" is the file's addition, and §11
  supports it separately.

**`references/asn1-format.md`**

- Lines 127–129, PKCS#1 and Bleichenbacher. **Supported**, §5.2.
- Line 138 and Sources at 147–148, "the format that parse-tree differential analysis was
  invented for" / "ASN.1 as the format parse-tree differential analysis was built for".
  **Not found in this source.** §6.1 says the authors *used* the technique to isolate
  vulnerabilities in X.509; the report nowhere says the technique was invented or built
  for ASN.1. Proposed wording: "the format the technique's first published application
  targeted".

**`references/shotgun-parsers.md`**

- Lines 196–198, Blitzableiter as an armored recognizer suppressing implicit data and
  control flows. **Supported**, §11, near-verbatim. Uncited here — `resolutions.md`
  records it left ambiguous against `sassaman-halting-problems-2011`, which carries the
  same passage.
- Lines 206–211 and Sources at 236–239, the monitor constraint. **Supported**, §7.

**`references/weird-machines.md`**

- Lines 16–18 and Sources at 282–285, Dullien's exploding weird-state space.
  **Supported**, §9, near-verbatim.
- Lines 20–23, implicit data flows and unexpected control flows as the machine's wiring.
  **Supported**, §9's closing paragraph, near-verbatim; `resolutions.md` marks it
  ambiguous against `bratus-exploit-programming-2011`.

**`references/format-design.md`**

- Lines 9–20, the three design rules, credited to the Postel patch. Consistent with §10,
  which states the same content as two principles rather than three rules.
- Lines 173–177, Bernstein's qmail retrospective — avoid parsing where possible, and
  hand-crafting input handling for speed as a dangerous distraction. **Supported**, §11,
  near-verbatim, and this report (or its ;login: condensation) is the corpus source for
  it, since Bernstein's paper is not in the corpus. Uncited in this file's Sources. The
  third insight the report takes from Bernstein — UNIX context isolation primitives as a
  way of enforcing explicit data flows — is dropped, and it is the one that would change a
  recommendation.
- Lines 179–184, "recognize a subset you define, rather than validating the format", with
  SQL as the canonical case. **Supported in substance** by §5.1, but the file omits the
  construction that makes the recommendation actionable and sound: cut the subgrammar out
  of the *target's own grammar*. See Audit actions.

**`references/filters-and-detectors.md`**, lines 9–15: the containment requirement between
a filter's accept-set and a consumer's is exactly §3.1's `L(G) ⊆ L(H)`, which is
undecidable in general with the subgrammar construction as the stated exception. The file
enumerates gaps and never mentions that a construction exists which closes the relation by
building rather than testing. No incorrect claim; a missing one.

**`references/sql-idioms.md`** has no `## Sources` section and no material from §5.1,
§5.1.1 or §5.1.2 — the report's most detailed worked example is absent from the file it
belongs in. Lines 23–27 give the GBK/`addslashes` client-side escaping bypass; the
report's CVE-2006-2313/2314 case is the validator-versus-server form of the same
confusion, and the stronger version for a file arguing that a validator is a second
parser.

No claim in the tree that rests on this report was found to be **misattributed**. Two are
**overstated** (grammar-classification.md:24–25 and its Sources line; asn1-format.md:138
and its Sources line), one drifts in scope (differentials.md:49, "national"), and several
substantial borrowings are uncredited (SKILL.md:53–56; grammar-classification.md:84–89 and
131–136; shotgun-parsers.md:196–198; format-design.md:173–177).
