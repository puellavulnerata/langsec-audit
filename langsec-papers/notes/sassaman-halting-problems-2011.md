# sassaman-halting-problems-2011

## What it is

Eleven pages in USENIX `;login:` 36(6), December 2011, by Len Sassaman, Meredith L.
Patterson, Sergey Bratus and Anna Shubina — the short, practitioner-facing statement of
the langsec thesis, published a month after the same group's Dartmouth TR2011-709 and
carrying a note that Sassaman died in July 2011. It is a position piece, not a study: it
sets a three-pronged test a theory of insecurity must pass (explain why known-hard designs
are hard; steer designers away from them; find new 0-day clusters in existing systems),
walks four worked examples down the stack from X.509 to the 802.15.4 PHY, and then states
two principles. Its argument is that a program's inputs form a language, its
input-handling code is a recognizer for that language, and where recognition is
undecidable no amount of checking can correspond to the programmer's notion of validity —
so the checks that are present will be in the wrong places and exploitable.

## Claims and figures

Sections are named, not numbered; the headings below are the article's own.

- **Sidebar, "The Chomsky hierarchy"** (p. 23). The equivalence problem — do two grammars
  produce exactly the same language — is decidable for regular and deterministic
  context-free grammars, and undecidable for every other class. Stated as advice: those
  classes "should be avoided wherever security relies on computational equivalence of
  parser implementations."
- **"A Language Theory Look at Exploits and Their Targets"** (p. 24). The exploit is a
  program executing on a weird machine built from the target's artifacts; the crucial
  observation is that the exploit program is *expressed as crafted input* and is therefore
  processed by the target's input-handling routines, which is why studying those routines
  as recognizers studies exploits and targets together. Same page carries the hedge worth
  keeping: "a provably correct input parser will greatly reduce the reachable attack
  surface — even though it lacks the magical power to make the system unexploitable."
- **"X.509 Parsing"** (p. 25). The causal chain, credited to Kaminsky, Patterson and
  Sassaman's PKI Layer Cake: ASN.1 requires a context-sensitive parser; the specification
  is not written in a form conducive to a parser generator; so parsers are hand-written;
  so their parse trees differ; so the mismatches are vulnerabilities. Two concrete
  instances are given, and only two:
  1. Multiple Common Names in one Name.
     `CN=www.badguy.com/CN=www.bank.com/CN=www.bank2.com/CN=*` passes OpenSSL validation,
     which returns only the first CN, but authenticates both `www.bank.com` and
     `www.bank2.com` for Internet Explorer and all possible names for Firefox.
  2. Embedded NUL in a Name. For `www.bank.com\0.badguy.com`, some APIs see `badguy.com`
     while IE's CryptoAPI and Firefox's NSS see `www.bank.com`; NSS's permissive wildcard
     handling further accepts a certificate for `*\0.badguy.com` for all names.
- **Method note, same section.** The second case was independently found by Moxie
  Marlinspike, and the article draws its methodological point from that: found singly the
  bugs "may look like 'random' bugs and show neither the size of the attack surface nor
  the systematic nature of the implementers' errors" — "the difference is that between
  finding a nugget and striking a gold mine of 0-days."
- **"SQL Parsing and Validation"** (p. 26). SQL was context-free until `WITH RECURSIVE`,
  at which point it became Turing-complete (citing Fetter, OSCON 2009); in some dialects
  triggers and rules reach the same place, an observation the article credits to David
  Fetter. Regular expressions could not validate SQL even while it was context-free. The
  remedy, from Hansen and Patterson's "Guns and Butter": define a safe subset, which "is
  likely to be a very simple language for any particular application accepting user
  inputs," and generate a parser for that subset.
- **"Generalization: Parse Tree Differential Analysis"** (p. 26). Compare the parse trees
  two implementations produce for the same bytes; any difference demonstrates inputs the
  two parse differently. Scope claim: it "applies everywhere where structured data is
  marshalled into a string of bytes and passed to another program unit, local or remote,"
  and "should be a required part of security analysis for any distributed system's
  design."
- **"IDS Evasion and Network Stack Fingerprinting"** (p. 27). Ptacek and Newsham (1998) is
  read retrospectively as treating stack code as protocol recognizers; target and NIDS are
  a *composed* system, and the NIDS's security contribution is "ad hoc at best (and
  negative at worst, for creating a false expectation of security) unless it matched the
  target in this composition."
- **"Digital Radio Signaling"** (p. 27). Goodspeed et al.'s packets-in-packets: in
  unencrypted variable-frame-length digital radio, ambient noise damaging the preamble or
  Start of Frame Delimiter lets the inner bytes of a crafted Layer 3 payload be received
  as a PHY frame, so an attacker who can influence payloads at Layer 3 and above injects
  frames "without ever owning a radio." The recognizer reading: the finite automaton
  matching the SFD can be tricked into recognizing signaling as data and data as
  signaling.
- **"Defensive Recognizers and Protocols"** (pp. 27–28). Four positive examples:
  Blitzableiter (FX / Recurity Labs) as an armored recognizer for Flash "engineered to
  maximally suppress implicit data and control flows that help turn ordinary Flash parsers
  into 'weird machines'"; Bernstein's ten-years-of-qmail retrospective, from which they
  take avoiding parsing wherever possible, hand-crafting input-handling code for
  efficiency as a dangerous distraction, and UNIX context isolation as a way to enforce
  explicit data flows — noting that Bernstein calls Least Privilege itself a distraction,
  which they answer by updating rather than discarding it; the ATM packet format as a
  regular language, "the same is true for other fixed-length formats"; and JSON as
  "arguably the closest to our recommendation for a higher-layer language," which "needs
  to be context-free (the classic example of this class is S-expressions), but not
  stronger."
- **"Language-theoretic Principles of Secure Design"** (p. 28). A correct protocol
  implementation is defined by a decision problem with two components: "first, whether the
  input is syntactically valid according to the grammar that specifies the protocol, and
  second, whether the input, once recognized, generates a valid state transition in the
  state machine that represents the logic of the protocol. The first component corresponds
  to the parser and the second to the remainder of the implementation."
- **Principle 1, "Starve the Turing Beast"** (p. 29). An input language should be only as
  complex as needed and the parser no more powerful than the language — "if the input
  language is context-free, then the parser should be no more powerful than a
  deterministic pushdown automaton." The report-ready sentence: "An implementation of a
  protocol that exceeds the computational requirements for parsing that protocol's inputs
  should be considered broken." Any increase in the computational strength of input is "a
  grant of additional privilege" and should enter a formal risk assessment. Named the
  Minimal Computational Power Principle, offered as a complement to Least Privilege.
  Stated flatly and without citation: "HTML5 is Turing-complete, whereas HTML4 was not."
- **Principle 2, "Secure Composition Requires Parser Computational Equivalence"** (pp.
  29–30). Any composition that serialises data structures and parses them back relies for
  its security on the components performing equivalent computations on the input language;
  equivalence "becomes UNDECIDABLE starting from non-deterministic context-free
  languages," and that undecidability "essentially precludes construction of efficient
  code testing and/or verification algorithmic techniques and tools." The constructive
  converse: keep the language of messages exchanged between components to the minimum
  power needed.
- **"On the Relevance of Postel's Law"** (p. 30). Postel's advice "maximizes
  interoperability at the unfortunate expense of consistent parser behavior, and thus at
  the expense of security," and is offered as theoretical backing for Geer's "Vulnerable
  Compliance."
- **Conclusion** (p. 31). A forward-looking hardware proposal: reprogram an FPGA to
  provide only the computational model the parsing task requires — a finite or pushdown
  automaton — with hardware-enforced isolation, "starving the potential 'weird machines'
  of such borrowed power."

## Generalizes

Almost everything in it is written as general principle rather than as a result about one
format, and this is the paper the corpus's framing comes from: inputs as languages,
input-handling code as recognizers, exploitation as computation on a weird machine
programmed by input, computational power as privilege, and secure composition as parser
equivalence. Four items in particular carry beyond their examples:

- The two-component decision problem — grammar first, then state machine — is a general
  decomposition of "is this message acceptable," and is the reason a message-language
  audit and a session-language audit are the same question asked twice.
- "Computational power is privilege" as an extension of Least Privilege, with the
  practical corollary that a strength increase is a privilege grant that belongs in a risk
  assessment rather than in a design discussion about expressiveness.
- Parse tree differential analysis wherever structured data is serialised and handed to
  another unit, explicitly including local IPC and library boundaries, not just network
  peers.
- The monitor-versus-target composition argument: a detector's contribution is negative
  unless it matches the target's recognition, because the pair is a composed system
  subject to Principle 2.

## Specific

- The X.509 examples are specific to certificate Common Name handling and to the browser
  and library versions of 2009; the browser behaviours named (IE, Firefox/NSS, OpenSSL)
  are not current facts.
- `WITH RECURSIVE`, triggers and rules are SQL-specific routes across the decidability
  boundary; the *shape* — one clause moving a whole language up a class — generalizes, the
  clause does not.
- The packets-in-packets mechanism is specific to unencrypted, variable-frame-length radio
  with an in-band SFD.
- ATM as regular and JSON as the context-free recommendation are claims about those two
  formats; the generalizable part is "fixed-length formats are regular" and "recursive
  object encodings need context-free and no more."
- The FPGA proposal is specific to a hardware research direction and has no evaluation.

## Audit actions

- State the format's required recognizer class and the implemented recognizer's class, and
  where the second exceeds the first quote the article's test: an implementation exceeding
  the computational requirements for parsing its protocol should be considered broken. It
  is a sharper phrasing than "over-powered" for a report a maintainer has to act on.
- Treat any proposed increase in input-language strength as a privilege grant and demand
  it be recorded in the same place other privilege grants are recorded.
- Split the acceptability question in two — syntactic validity against the grammar, then
  validity of the induced state transition — and name which component owns each. Where one
  component owns both, that is the finding.
- Where a component is a monitor, filter or IDS rather than a consumer, report that its
  value is bounded by how exactly it matches the target's recognition, and that matching
  is undecidable above deterministic context-free.
- Where an audit turns up several parser bugs in one subsystem, decide and say whether
  they are instances of a class; the article's own claim is that reporting them singly
  conceals both the size of the attack surface and the systematic nature of the error.
- For a format under design, the weakening moves the article names outright: fixed-length
  fields give a regular language; a recursive object encoding needs context-free and
  nothing stronger.
- Where an application must accept a Turing-complete language from users, the
  recommendation is a defined safe subset with a generated recognizer, not a better
  filter.

## Rules

All three, and this is one of the two papers the skill's rule statements come from.

- Rule 1 is Principle 1 verbatim, including the phrase "computational power is privilege"
  and the two-sided form (weaken the language; weaken the parser to match).
- Rule 2 is present as the two-component decision problem and in the recognizer/processor
  reading, though the article never states "full recognition before processing" as a
  slogan — the Postel patch and the BruCON deck are the sources for that wording.
- Rule 3 is Principle 2, with the boundary stated as "starting from non-deterministic
  context-free languages," which is the same line as the skill's "above deterministic
  context-free."

## Limits

- A position piece with no measurement anywhere. No corpus, no experiment, no evaluation,
  no base rate. Every empirical claim is reported second-hand from another paper.
- The X.509 material is a summary of PKI Layer Cake and gives **no count** of the
  divergences found — two examples, described as "just two examples of the many problems."
  Any figure for how many ways implementations interpret a certificate does not come from
  here.
- The prediction that the approach "should reveal clusters of potential 0-days in network
  stacks, starting at the top, and descending through the middle layers to its very
  bottom, the PHY layer" is a hypothesis the four examples illustrate, not a result.
- Blitzableiter, qmail, ATM and JSON are cited as examples of good design with no
  evaluation of any of them; the JSON recommendation predates the divergent-parser
  literature the corpus now carries and should not be read as a claim that JSON parsers
  agree.
- "HTML5 is Turing-complete, whereas HTML4 was not" is asserted with no citation and no
  argument. The tree's more careful "HTML5 with CSS3" should not be back-attributed to
  this sentence.
- The authors state outright that they cannot review the formal-methods literature
  relevant to their argument, and refer forward to TR2011-709. Where the two disagree in
  detail, the TR is the long form.
- The Chomsky sidebar is a teaching summary. It asserts DCFL equivalence is decidable
  without citing Sénizergues and says nothing about containment.

## Existing coverage

Cited once in the tree, in `references/asn1-format.md:149–152`, for the
Kaminsky–Patterson–Sassaman causal chain. That is a large undercount of what actually
rests on it.

**What rests on this paper.**

- `SKILL.md:41–44`, Rule 1. Attributed in `SKILL.md:280–282` and in
  `bibliography/resolutions.md` to `sassaman-postel-patch-2012`. The claim is
  **supported** here too, and in the more quotable form: Principle 1 (p. 29) is where
  "computational power is privilege" is spelled out as the Minimal Computational Power
  Principle, and both halves of the skill's rule — weaken the language, and keep the
  parser no stronger — are stated as a two-bullet pair for "Internet engineers." The
  Postel patch is not a wrong citation; this is a second, independent one.
- `SKILL.md:48–51`, Rule 3. **Supported.** Principle 2 (pp. 29–30) states the boundary as
  "starting from non-deterministic context-free languages," which is exactly the skill's
  "above deterministic context-free," and states the consequence the skill draws — that
  agreement can only be tested for, since undecidability "precludes construction of
  efficient code testing and/or verification algorithmic techniques and tools."
- `SKILL.md:53–56`, the sentence splitting Steps 3 and 4. **Supported, and essentially
  verbatim** from the "Decidability matters" paragraph on p. 28: syntactic validity per
  the grammar corresponding to the parser, then a valid state transition in the protocol's
  state machine corresponding to the remainder of the implementation.
  `bibliography/mentions.md` does not list this passage as an attributing mention at all,
  so it has never been considered for citation. It is the single most load-bearing uncited
  draw from this paper.
- `references/asn1-format.md:20–30`, the causal chain. **Supported**, closely following
  the article's paragraph. The adjoining figure at lines 27–30 — "over twenty distinct
  ways that SSL/TLS implementations could interpret the same certificate" — is **not found
  in this source**; the article gives two examples and no count, and `resolutions.md:39`
  already records that neither candidate paper states it. That figure still needs a source
  or needs to lose its number.
- `references/asn1-format.md:113–116`, the null-prefix attack. `resolutions.md:41` records
  this as **unresolved**, "appears in no corpus paper's text." That is wrong: it is item 2
  of this article's "X.509 Parsing" section (p. 26), with the example name and the
  divergent behaviours of CryptoAPI and NSS. The grep index missed it because the article
  never uses the phrase "null prefix"; it says "Null terminators in the middle of an X.509
  Name." The prose's framing — "validating as one name and displaying as another" — is a
  **narrower** gloss than the source, which describes two APIs seeing two different names,
  and also drops the NSS wildcard consequence (`*\0.badguy.com` accepted for all names).
- `references/grammar-classification.md:9–22`, the decidability table. `resolutions.md`
  marks this ambiguous between this article and the TR. **Supported** here: the sidebar
  states the decidable/undecidable split at exactly the line the table draws. Lines
  17–19's gloss — below the line you can establish agreement, above it differentials can
  only be searched for — is the article's own advice about relying on computational
  equivalence.
- `references/grammar-classification.md:74–76`, "Computational power is privilege."
  **Supported**, Principle 1, and currently sourced to nothing in that file's `## Sources`
  list. The adjacent slogan at line 76–77 is correctly credited to the S4x14 ICS deck.
- `references/grammar-classification.md:112–114`, "HTML5 with CSS3 is in this category;
  HTML4 was not." The HTML5/HTML4 contrast is this article's (p. 29). The tree's version
  adds "with CSS3", which makes the claim *more* defensible than the source's bare "HTML5
  is Turing-complete" — a rare case of prose being more careful than its origin. Do not
  back-attribute the tree's wording to the article, and do not cite the article's bare
  form.
- `references/format-design.md:57–60`, SQL context-free until `WITH RECURSIVE`.
  `resolutions.md:111` records this **unresolved** — "No corpus paper reaches `WITH
  RECURSIVE`." Wrong for the same mechanical reason: the article's text layer hyphenates
  it as "WITH RECUR-SIVE" across a line break, so a fixed-string grep could not hit it.
  The passage is **supported** in full, including the triggers-and-rules qualifier the
  tree reproduces, which the article credits to David Fetter.
- `references/format-design.md:173–177`, the qmail recommendation. `resolutions.md:120`
  marks it ambiguous between this article and the TR. **Supported** here: avoiding parsing
  first, and hand-crafting input-handling code for efficiency as a dangerous distraction,
  both appear on p. 28.
- `references/format-design.md:178–183`, "recognize a subset you define" with SQL as the
  canonical case, and `references/sql-idioms.md:94–101`, the structural recommendation.
  **Supported**: this is Hansen and Patterson's remedy as the article reports it,
  including the claim that the per-application subset is usually very simple. Neither file
  cites it.
- `references/shotgun-parsers.md:193–211`, front-ending a stack with a validating
  recognizer, and its third constraint — that a monitor modelling a target's computation
  trades an undecidable validation problem for an undecidable equivalence problem. Sourced
  to the TR. **Supported** here as well, by Principle 2 plus the Ptacek–Newsham reading on
  p. 27. The Blitzableiter sentence at lines 196–198 is **supported specifically by this
  article** — the phrase "armored recognizer" and the suppression of implicit data and
  control flows are its wording — and `shotgun-parsers.md`'s `## Sources` does not list
  it.
- `references/differentials.md:55–69`, do not fix a differential with a monitor.
  **Supported**; the article's NIDS paragraph is the historical half of that argument.
- `references/differentials.md:71–79`, Postel's law as the generator of differentials.
  **Supported** by the "On the Relevance of Postel's Law" section, though the Postel patch
  is the fuller treatment and the right primary citation.
- `references/format-design.md:72–108` and `weird-machines.md`'s in-band signaling
  material. The packets-in-packets result is correctly sourced to Goodspeed's own paper;
  this article's summary adds nothing the primary does not have.

**Judgements.** Nothing in the tree that rests on this paper is overstated *against* it,
with one exception and two bookkeeping errors. The exception is the "over twenty distinct
ways" figure in `asn1-format.md`, which this paper does not support and which the
bibliography already flags. The bookkeeping errors are `resolutions.md:41` (null-prefix,
recorded as in no corpus paper — it is in this one) and `resolutions.md:111` (`WITH
RECURSIVE`, recorded as in no corpus paper — it is in this one, hyphenated). Both are
artefacts of the fixed-string grep method, and both are fixable by citation alone.

**What the tree does not draw from it and could.** Listed in Audit actions above; the
three that would change an audit are the "should be considered broken" formulation for a
Step 2 finding, the explicit instruction to record a strength increase as a privilege
grant in a risk assessment, and the nugget-versus-gold-mine framing for `reporting.md` —
that reporting parser bugs singly conceals both the size of the attack surface and the
systematic nature of the error, which is the argument for `shotgun-parsers.md`'s "build a
taxonomy rather than a list" and is currently made there without it.
