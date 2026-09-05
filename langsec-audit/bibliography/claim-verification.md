# Claim verification against the shipped prose

What `tasks/backfill-citations.md` phase 6 asks for, produced as a side effect of phase 2
of `tasks/ingest-papers.md`: the 31 papers the skill already cites were read in full, and
every passage resting on each one was checked against it.

**Nothing in `references/` or `SKILL.md` has been edited.** Both task files are explicit
that a claim-verification pass proposes and never applies. This is the proposal.

107 findings. **Status as of the September 2025 ingest: all of them are closed.** The
serious ones — three outright contradictions, one mathematical error, two internal
contradictions, and the pellet-metaphor misattribution on the skill's signature passage —
were fixed in a dedicated commit series before phase 4. A second pass afterwards, checking
each finding against the passage as it now stands rather than against a commit message,
found nine still open (six in `parser-combinators.md`, two in `grammar-inference.md`, one
in `peg-packrat.md`) plus one secondary-citation slip in `filters-and-detectors.md`; each
was re-verified against its source PDF and fixed. Finding 82, the Dejector construction,
was placed rather than corrected. One scope omission is knowingly left: Bogk section 4
names four further cycle sources beyond the three the tree records, and "the three
*cheapest* cycles" is judged to carry the partiality adequately.

They are not all defects — the last two sections record places where the
tree is *more* careful than its source, and places where a citation is available and
simply was not made. Both are worth knowing before anyone edits.

Judgements use phase 6's vocabulary: **supported**, **overstated**, **misattributed**,
**not found in this source**. Where a fix would depart from the source rather than restore
it, that is said, because it changes who owns the claim.

## How to read the counts

- 3 claims **contradict** their source outright.
- 1 is a **mathematical** error.
- 2 are **internal contradictions** inside the tree — one file against another, and one
  file against a paper it cites itself.
- 4 are **grep failures** in `bibliography/resolutions.md` recorded as absences.
- 5 are **uncited borrowings**, including two passages of `SKILL.md`.
- 3 are places the corpus should **claim** an idea it currently attributes away.

The rest are overstatements, mis-pointings and dropped hedges. One is a pattern rather
than an item: a single source's hedges are deleted consistently across one file, which
wants one editing pass rather than four separate fixes.

## MISATTRIBUTED

1. `format-design.md` L72-79 describes PACKET-IN-PACKET, which is not
   goodspeed-phantom-boundaries-2014's result. It is Goodspeed, Bratus, Melgares, Shapiro
   and Speers, WOOT 2011, summarised in that paper as prior work. The Sources entry credits
   it to the 2014 paper without saying so.
2. `filters-and-detectors.md` L104-107, second clause: describes PolyTracker, not the tool
   the sentence attributes it to. PolyTracker needs an LLVM pass, so "without touching the
   tool" does not carry across the conjunction. Must not drift into an Aldous citation
   either -- same passage, same risk.
3. `grammar-inference.md` L195-210: "on their LARGEST analysed application" INVERTS
   aldous-taint-tracking-2016's own reason for the number. Section 4.1 says Filterize was
   chosen because it had "the smallest number of sources and sinks used", hand-verification
   being impossible elsewhere. The same phrase also appears in
   notes/aldous-taint-tracking-slides-2016.md and should be fixed in both.

## NOT FOUND IN THIS SOURCE

4. `format-design.md` L72-79: the list "802.15.4, Bluetooth, older 802.11". The paper names
   only 802.15.4 and cites Barisani for 802.3.
5. `filters-and-detectors.md` "Disagreement is the stronger signal", as a result of
   anantharaman-polydoc-2023. PolyDoc measures PER-TOOL error/PolyScore co-occurrence and
   never evaluates cross-tool disagreement as a feature. The writer-fingerprinting claim is
   nowhere in that paper.

## OVERSTATED

6. `differentials.md` L133-135: "sit at maximum Hamming distance". The paper offers
   maximum-distance placement as the general expectation for optimal codes and never
   computes this code's minimum distance.
7. `differentials.md` L147: "no specification states it as a security requirement" where
   the paper says "hardly ever".
8. `differentials.md`: "Ambient noise supplies the damage for free" drops the paper's
   qualifier "on a busy band like 2.4GHz".
9. `grammar-inference.md`: "the analysis became tractable" overstates a 4-to-6-of-12
   improvement with half the corpus still timing out at 24 hours. And "the more precise
   analysis was also the faster one" is a single application under one of two tracking
   modes.

## SECONDARY CITATIONS PRESENTED AS PRIMARY

10. "werewolf files" -- anantharaman-polydoc-2023 credits Carmony et al. and Jana and
    Shmatikov.
    **DONE.** Both the prose and the PolyDoc Sources entry now credit Carmony et al. and Jana and Shmatikov.

## SCOPE OMISSIONS WORTH ADDING TO THE PROSE

11. anantharaman-polydoc-2023's benign comparison is a DIFFERENT CORPUS.
12. Its "well-formed implies benign" bucket is 22 files out of 58,906 -- the prose should
    carry the denominator.

## VERIFIED SOUND (recorded so a later run does not re-check)

- goodspeed: two orbits, Hamming distance <= 4, no error indication, no shared symbols.
- aldous: the 62.5% / 73.7% figures; zero-false-negatives-by-construction.
- polydoc: 58,906; 22 well-formed of which 1 malicious; 188/2,068; ~35% mutool, majority
  caradoc uncategorized.

## From p02

### CITATION PRECISION: the tree cites "Ford" for results not in the paper it points at

13. ford-packrat-thesis-2002 contains NONE of the PEG-formalism results the tree cites
    "Ford" for -- no `a* a`, no well-formedness/completeness, no `EndOfFile <- !.`, no
    closure properties, no undecidable equivalence. It never uses the word "PEG". Those are
    ford-peg-2004 (POPL). Any Sources entry or prose pointing the formalism at the thesis
    is aimed at the wrong one of the three Ford items in the corpus.
14. The 301/695 figures in the tree are ICFP's (ford-packrat-icfp-2002), not the thesis's,
    whose numbers are 646/297/441 over three parsers. TRAP: 301 RECURS IN THE THESIS AS A
    STANDARD DEVIATION, so a later "correction" checked against the thesis would produce
    nonsense. Leave the attribution pointing at ICFP.

## OVERSTATED, continued

15. `weird-machines.md` L87-89 drops bratus-input-frontier-2014's own hedge -- "for all
    practical purposes Turing-complete" became "is Turing-complete" -- and calls DWARF's VM
    a "stack machine", a word the paper never uses. The primary source is Oakley and Bratus
    (WOOT 2011), not in the corpus, so this is a SECONDARY citation.
16. `peg-packrat.md` "It cannot stream" is firmer than the thesis's S7.5 "warrants further
    study", though S3.3.3 does carry the operational claim.
17. `peg-packrat.md`'s iterative-combinator passage OMITS Ford's own caveat that the
    problem "is not necessarily serious in practice", because lazy evaluation never
    computes the tail cells. His actual objection is UNPREDICTABILITY, and Chapter 5
    measured the affected parsers as still growing linearly. As written, the prose is
    harder on the construct than its own source is.

## CITATIONS AVAILABLE BUT NOT MADE (the opposite problem)

18. `bibliography/resolutions.md` files BOTH the page-fault/descriptor-table machine AND
    the Android Master Key bugs under "genuinely outside the corpus". Both are stated in
    bratus-input-frontier-2014. Two unresolved mentions have an available citation.
19. `differentials.md` L189-198 is a near-paraphrase of that paper's "There Can Be No Chain
    of Trust in Babel" section with NO Sources entry for it.

## CONFIRMED ABSENT (supports an existing report item)

20. `asn1-format.md`'s "over twenty distinct ways" figure is not in
    bratus-exploit-programming-2011 either. Confirms report.md item 7.

## From p04 -- includes the most serious finding so far

### CONTRADICTS ITS SOURCE

21. `context-sensitivity.md`: "MessagePack stays inside it by giving str16, str32 and
    array16 distinct leading type bytes" SAYS THE OPPOSITE OF grosch-length-fields-2017
    Section VIII-D, where that exact union VIOLATES Constraint 12 and is named as the case
    a FUTURE RELAXED DEFINITION ought to admit. The audit advice built on it -- tag your
    alternatives -- is the paper's own observation and survives; only the "stays inside"
    clause has to go.

### NOT FOUND IN THIS SOURCE, continued

22. `context-sensitivity.md`: "linear time in constant extra space" is not in
    grosch-length-fields-2017. It proves no complexity bound, and Lemma 10 notes the state
    space is INFINITE once there is an accumulator.
23. `grammar-inference.md`: DFA extraction from a trained network is
    curley-posthoc-inference-2016's FUTURE WORK, not its result.
    **DONE.** Now framed as an established line of work that Curley and Harang *propose* for their own network in Section V, with the robustness caveat; the Sources entry says future work rather than result.

### OVERSTATED, continued

24. `context-sensitivity.md`: "Length prefixing... leaves the class" omits Remark 3(d) -- a
    BOUNDED length field makes the language finite. grammar-classification.md L48-53
    already states this correctly and could be cross-referenced.
25. `grammar-inference.md`: "RFC 3986 bounds neither the length nor the structure of
    authority, path, query or fragment" is overstated ON STRUCTURE.
    **DONE.** Now "constrains each component's character classes and shape, but bounds no component's length".
26. `grammar-inference.md`: "Either result alone denies identification in the limit" is
    FAITHFUL TO THE PAPER AND UNSOUND IN IT. Finite thickness and finite elasticity are
    SUFFICIENT conditions; Gold's superfinite result is what carries the conclusion. Fixing
    this means departing from the source, so flag it as our correction.
27. `differentials.md`: the 30% sentence (report.md phase-6 candidate 6) is supported in
    substance, overstated in precision -- dabrowski-ecc-ambiguity-2015 never states which
    correction level any demonstration used. Section IV-C adds a limit the prose omits: the
    finder markers, timing patterns and quiet zone are read BEFORE FEC applies and are not
    protected by it, so the margin is not uniformly usable.

### CLOSED

28. report.md phase-6 candidate 2 is CLOSED: 3.7611 is the character-frequency baseline,
    6.6724 the uniform one. Both correct as used.

## Gaps these three papers reveal (phase 3 material, not corrections)

- Curley Table II DIRECTION: 7.8% recall on bad requests with an ENTIRELY EMPTY Server
  Error column, at 99.5% accuracy. filters-and-detectors.md has base-rate discipline for
  structural detectors and NOTHING for learned ones.
- Grosch: the value oracle is part of the language -- an unrecorded differential source.
  And his appendix surveys twenty-one serialization formats by notation; no format file
  draws on it.
- Dabrowski: SAME-FORMAT (as against polyglot) ambiguity, which differentials.md does not
  cover.

## From p07 -- the signature passage is credited to the wrong talk

### MISATTRIBUTED, continued

29. `shotgun-parsers.md` "The metaphor is load-bearing" (L12-28) is NEAR-VERBATIM slide 5
    of highfill-taken-out-of-context-2013 -- the pellets, "the attacker only has to find
    one gap", "a fuzzer finds the white space between the pellet marks", "a semi-random
    inverse of defining the valid input language". It is currently credited to
    bratus-shotgun-parsers-2012 (BruCON), WHOSE DECK DOES NOT CONTAIN THE METAPHOR. The
    agent checked. This is the skill's signature passage pointing at the wrong source.
30. `shotgun-parsers.md` L189-192 rests on slide 11's "well-governed feature addition",
    uncited.
31. `differentials.md`: "liberal acceptance as the generator of a differential-rich
    ecosystem" is NOT argued in sassaman-postel-patch-2012. That is TR2011-709's
    parse-tree-differential argument. The SECOND half of the same passage IS the Postel
    paper's.
32. `format-design.md`: "boundaries of competence" is footnoted by the Postel paper to
    Bratus and Goodspeed -- secondary citation.
33. `session-languages.md`: "MIDPSSH shipped this way" and `dispatch[255]` come from the
    COMPANION DECK, not poll-session-languages-2015. The paper says 256 pointers and names
    no product.

### A SYSTEMATIC PATTERN, not a single defect

34. The corpus UNIFORMLY DELETES sassaman-postel-patch-2012's hedges:
    - "preferably derived from its explicit grammar (or at least checked against one)"
      became a flat requirement;
    - "usually in regular or context-free classes" lost "usually";
    - "might persist unnoticed for decades" became "persist for decades";
    - "will likely be misinterpreted" became "is misinterpreted".
    This is the failure mode backfill-citations.md phase 6 exists to catch -- claims
    sharpened across editing passes. Worth a single pass over format-design.md rather than
    four separate fixes.

### OVERSTATED, continued

35. `session-languages.md` L130-136 calls the skip-a-step-not-a-weird-machine result "Poll
    and de Ruiter's FINDING". Section V says "We conjecture that..." and "Intuitively,...".
    The never-encountered-any parenthetical is right; the word "finding" is not.
    NB: weird-machines.md's Sources entry ALREADY renders it correctly as an open question.
    The two files disagree with each other; make them agree.
36. `session-languages.md`: the "five places a state machine lives" credited to the paper is
    FOUR -- explicit state variable, program point, OpenSSH's function-pointer array
    (Section III), and "nothing at all" (Section V). BOOLEAN FLAGS ARE THE CORPUS'S OWN
    ADDITION and should be claimed as such, not attributed.
37. `context-sensitivity.md`: the "three informal context-dependency tests" credited to the
    Highfill deck are TWO. "Can each element be validated on its own?" -- the one SKILL.md
    promotes to "the sharpest informal test" -- IS NOT IN THE DECK. It is the corpus's own.
38. `shotgun-parsers.md`: the graveyard-of-empires tombstones carry no detail in the source
    ("OpenSSH 3.3 pre-auth, 2002"), so the citation should not carry the corpus's added
    "challenge-response overflow" / "kernel overflow".

### NOT FOUND IN THIS SOURCE, continued

39. `session-languages.md`: "Equivalence to a specification is decidable" is not in
    poll-session-languages-2015. True automata theory, but Poll never says it, and his
    Section VII warns learned models are only abstractions. Claim it as ours or cite theory.

### UNCITED USES

40. sassaman-postel-patch-2012 underpins two sections that do not cite it: the RFC 1122
    fixed-length tolerance analysis, and the whole ambiguity-is-a-protocol-property section.

### DO NOT PROPAGATE

41. poll-session-languages-2015 mis-attaches the FREAK nickname to CVE-2014-6593. The tree
    does not repeat it and must not start.

## From p06

### OVERSTATED ON MATURITY (a category of its own)

42. `parser-combinators.md` L190-192 asserts Parsley's PVS index proof obligations as an
    EXISTING CAPABILITY where mundkur-parsley-2020 S3 says "we are developing" them. The
    whole section reads as describing a working system; the paper is explicitly work in
    progress. This is the shape most likely to embarrass an audit that recommends the tool.
43. `peg-packrat.md` L31: alternatives "commute exactly when their match sets are disjoint".
    ford-peg-2004 S3.7 proves disjointness only SUFFICIENT, not necessary.
44. `peg-packrat.md` L52-54: the star-loop condition "declares such grammars to handle no
    input at all". The S3.3 theorem is scoped PER INPUT STRING.
45. `trust-chains.md` L100-102: "no grammar formalism expresses" and "the langsec DDLs flag"
    are broader than mundkur-parsley-2020 supports -- it speaks only of Parsley.

### MISATTRIBUTED, continued

46. `parser-combinators.md` L194-196 and its Sources entry credit Parsley with the
    grammar-independent proof-of-parse verifier. S3/S5 say it BUILDS ON Blaudeau and
    Shankar, CPP 2020.
47. `parser-combinators.md` L122-124 says the cyclic-reference PDF "came out of failing to
    show that `many` terminated over indirect object references". bogk-pdf-coq-2014 never
    names `many` there: S3 attributes the failure to object-parsing recursion induced by an
    indirect /Length, while `many` is the S2.1 problem over token lists. Misattributed in
    detail, SUPPORTED IN SUBSTANCE.
    **DONE.** Now attributes the failure to object parsing recursing through a stream `/Length` that is an indirect reference, which is what section 3 describes; `many` is no longer named.
48. `peg-packrat.md` L105-107: "which the context-free languages do not have" is true and
    standard but NOT IN ford-peg-2004. Claim as standard theory, not as Ford.
    **DONE.** The union/intersection/complement closure is Ford's and is attributed to him; the contrast with the context-free languages is marked as standard theory.

### NAMING SLIPS

49. `parser-combinators.md` L183-185 says "`scan` ... forward or backward". Parsley has TWO
    primitives, scan(c) and scanR(c).
    **DONE.** Both `scan(c)` and `scanR(c)` are named, in prose and in Sources, with the paper's note that they carry no explicit bound.
50. `trust-chains.md` L101 says "seek or scan". PARSLEY HAS NO SEEK.

### DROPPED CAVEATS THAT CHANGE A BASE RATE

51. bogk-pdf-coq-2014 footnote 2 -- "some, such as Acrobat Reader, have since been fixed" --
    is nowhere in the tree, so `context-sensitivity.md` L147 reads as a CURRENT base rate
    for a 2014 measurement.
52. That paper's S4 explicitly says its cycle list is PARTIAL, naming four further sources
    the tree does not record: generation-crossing references, page-to-parent backlinks,
    overlapping objects, and the offset/reference primitives generally.

## From p09

### AN INTERNAL CONTRADICTION IN THE TREE'S OWN NUMBERS

53. `xml-format.md` L4's unresolved "over 500 CVEs in the NVD by 2017" CONFLICTS with
    bratus-bugs-to-kill-2015's "over 600" as of August 2015 -- a LARGER count at an EARLIER
    date. They cannot be counting the same thing. Resolve what each counts before either is
    cited.

### NOT SUPPORTED

54. `session-languages.md` L95: "A value settled THREE MESSAGES EARLIER". In
    tse-session-protocols-2017 the window scale is agreed in packets 1-2 and the failure is
    at packet 8. The paper says "three-step handshake", not three messages.
55. `pdf-format.md` L93: "Nine basic object types" is ISO 32000 clause 7.3, not
    tullsen-trust-chain-2022. NB the "explicitly not acyclic" clause beside it IS verbatim
    Tullsen and is currently credited to Arlington -- both halves of that sentence point at
    the wrong source, in opposite directions.

### NOT FOUND IN THIS SOURCE, continued

56. `session-languages.md` L207-211 ("a complete input-enabled state machine is genuinely
    messy to write down... resists generation from a specification"). resolutions.md marks
    it ambiguous between Poll and Tse. TSE ARGUES THE OPPOSITE about their own framework and
    must not carry it.

### OVERSTATED, continued

57. `session-languages.md`: "RFC 793 does not show the three-message FIN-ACK teardown that
    real stacks perform". The paper says only that they had to ADD a transition for it.
58. `trust-chains.md`: the three-number cavity report (covered fraction, cavity count,
    largest cavity) is THE TREE'S OWN CONSTRUCTION. tullsen-trust-chain-2022 says only that
    stage 4.2's values suffice to compute cavities. Good construction -- claim it.
59. `trust-chains.md` / `pdf-format.md`: ICC tag-data sharing as "a type confusion the
    format authorized" is the tree's gloss, not the paper's.
60. `trust-chains.md`: the paper says "POTENTIALLY any... MAY have a Trust Chain", on two
    formats. The tree drops the hedge and the scope.

### PROVENANCE CONFLATED

61. `trust-chains.md` L90-93 and `pdf-format.md` L40-43: the Adobe-implementation-note
    origin belongs to the 1024-byte HEADER WINDOW, not to the backward startxref scan. Both
    files make the same swap.

### CITATIONS AVAILABLE BUT NOT MADE, continued

62. Three open items in `bibliography/resolutions.md` CLOSE on bratus-bugs-to-kill-2015:
    asn1-format.md L27-30 (marked ambiguous -- the article states "over 20 ways... including
    the Common Name" VERBATIM, which also closes correction #20 above);
    asn1-format.md L99 / cbor-format.md L86 (marked unresolved with "No corpus paper uses
    'Bignum-to-Fixnum'" -- the article uses both words in one sentence);
    weird-machines.md L96-98 (marked unresolved -- the article carries the x86 MMU result
    citing Bangert's "instruction-less computation").
63. `SKILL.md` L69-75's validator-versus-parser scoping question is tullsen-trust-chain-2022,
    unattributed.

### TRUNCATED QUOTATION

64. `grammar-classification.md` L77 carries only the first clause of the "input as bytecode"
    slogan and drops "the code receiving it is indistinguishable from a virtual machine" --
    which is the half that maps onto classifying the RECOGNIZER, i.e. the half the file is
    actually about.
65. The two-flavours-of-parser-bug taxonomy that `asn1-format.md` L93 refers to as
    established is stated NOWHERE in the tree.

## From p03 and p05 -- the Rule 1 / Rule 3 sources themselves

### A MATHEMATICAL ERROR

66. `grammar-classification.md` L24-25 and its Sources line say unambiguous CFGs are
    "EXACTLY" the deterministic ones. sassaman-langsec-tr-2011 states only ONE DIRECTION:
    "All unambiguous context-free grammars are deterministic." The converse is false.
    The file's actual ADVICE runs in the direction that is true, so THE FIX IS THE
    CITATION AND THE WORD "exactly", NOT the guidance.

### MISATTRIBUTED, continued

67. `parser-combinators.md` L271-278, the entire "Honest costs" list, is credited to
    couprie-nom-2015 in BOTH its Sources entry AND bibliography/resolutions.md. NONE OF IT
    IS HIS. The EDSL learning curve, opaque stack traces, packed-structure blow-up and
    sequential-vs-table cost are slides 16-17 of hallberg-hammer-ics-2016; "nom benchmarks
    in the same range as hand-written C" is chifflier-parsers-2017 S III.C; the ROP-gadget
    line is that paper's appendix (g). Couprie 2015 benchmarks nom against HAMMER AND
    ATTOPARSEC, not against hand-written C.
68. `peg-packrat.md` L167 attributes "with frequent state changes the algorithm can degrade
    to exponential time and space" to ford-packrat-icfp-2002, which says only "may be
    impractical". The exponential wording IS in the corpus -- in ford-packrat-thesis-2002
    S3.3.2, which the file already cites two lines below. Mis-pointed, not wrong.

### NOT FOUND IN THIS SOURCE, continued

69. `asn1-format.md` L138 and its Sources line: ASN.1 as "the format parse-tree differential
    analysis was invented for" is nowhere in sassaman-langsec-tr-2011, which says only that
    the authors used the technique on X.509.
70. `parser-combinators.md`: the PEG framing and many0/many1 are not in couprie-nom-2015 --
    the words never appear.
71. `pdf-format.md` L102-104: "a defect no renderer complains about" is not in
    li-accessible-formal-methods-2021 and is close to CONTRADICTED -- S V says a bad /Kids
    target makes some readers show blank pages and Adobe Reader show an error.

### OVERSTATED, continued

72. `differentials.md` L49 calls CleanFeed "a national content-filtering system". The report
    calls it BRITISH TELECOM'S.
73. `pdf-format.md` L102-104: "over a SafeDocs corpus" overstates an evaluation that was a
    HANDFUL OF FILES WITH KNOWN SEEDED ERRORS.
74. `parser-combinators.md` L204-206 says the ACL2 parser and validator are "both generated
    from the same metalanguage expressions". ONLY THE SEMANTIC VALIDATOR IS. S VIII states
    the ACL2 parser was HAND-WRITTEN AND HARD-CODED, and the operational C parser is a
    pre-existing Hammer one.
75. `parser-combinators.md` L238-241 on Cloudbleed: "the generator handled the grammar and
    the memory unsafety was in the emitted C". chifflier-parsers-2017 says only that the bug
    "was possible because of the use of an unsafe programming language, despite using a
    parser generator (Ragel)".
    **DONE.** Now states Chifflier's actual reading -- possible because of the unsafe implementation language despite the generator -- and says he does not locate the defect further.
76. `lua-idioms.md`: "a one-character mutation of a correct HTML escaper". Listing 16 adds a
    leading space to ALL FOUR KEYS -- four characters.
77. `lua-idioms.md`: Costin writes "non-trivial to determine ... using pure static
    approaches"; the prose says "not decidable from the source".

### CONFIRMS AN OPEN PHASE-6 CANDIDATE

78. peg-packrat.md L150-152's "two Java parsers" (report.md candidate 4) CONFIRMED WRONG:
    it is two VERSIONS OF ONE Java parser, over 60 Cryptix files.

### COUNT DISAGREEMENT TO SETTLE

79. `pdf-format.md` L93 says NINE basic object types; li-accessible-formal-methods-2021 says
    EIGHT; correction #55 above says the count is ISO 32000 clause 7.3's. Settle against the
    standard, and do not attribute the number to either paper.

### UNCITED BORROWINGS

80. `SKILL.md` L53-56 ("Steps 3 and 4 are two halves of one question") is NEAR-VERBATIM
    sassaman-langsec-tr-2011 S10, while SKILL.md's Sources credits the TR only for Rule 3.
81. `lua-idioms.md` L161-173's four-hosting inventory IS costin-lua-static-2017 (SS III.B,
    IV), currently unresolved, even though the per-hosting API lists mostly are not.

### THE SINGLE LARGEST UNUSED IDEA FOUND IN THIS RUN

82. sassaman-langsec-tr-2011 S5.1, the DEJECTOR SUBGRAMMAR CONSTRUCTION: cutting the
    accepted subset out of the CONSUMER'S OWN grammar is the one route past the
    undecidability of containment. format-design.md, sql-idioms.md AND
    filters-and-detectors.md all recommend "recognize a subset you define" WITHOUT IT.
    **DONE.** format-design.md now carries the construction as its own section, with the
    footnote-8 alternative-distinguishing trap and the parser-revision coupling cost;
    sql-idioms.md carries the SQL-specific evidence (the four recursive PostgreSQL
    productions, the multibyte-encoding CVEs); grammar-classification.md routes to it from
    the containment parenthesis in the class table; filters-and-detectors.md routes to it
    with the direction of its own containment made explicit. Reading the construction as a
    route past undecidable containment is recorded as this skill's framing, not the
    paper's.

## From p08 -- independently CONFIRMS the pellet-metaphor misattribution

83. Correction #29 is CONFIRMED by a second agent working from the other end. The words
    "pellet", "spread", "white space" and "fuzz" NEVER OCCUR in
    bratus-shotgun-parsers-2012. The agent rendered pp. 23, 26, 33, 35, 37, 41 to image and
    checked, because that deck's evidence is in code screenshots rather than the text layer.
    Further: `bibliography/resolutions.md` L290-291 justifies the citation by asserting "the
    pellet-spread metaphor is on both decks". THAT JUSTIFICATION IS FALSE. Fix the
    resolution as well as the Sources entry.

### NOT FOUND IN THIS SOURCE -- verified against images, not just text

84. `peg-packrat.md` L218-222's h_attr_bool caveat is not in hallberg-hammer-ics-2016.
    Neither h_attr_bool nor the validate_crc/validate_len predicates cited in
    resolutions.md L257 appear in the deck's text layer OR in any of its seven image pages;
    the agent checked all of them. The deck shows the SYNTACTIC predicates h_and/h_not,
    which ARE visible to a backend and so do not support the caveat either.
    NOTE: notes/patterson-state-of-hammer-2015.md inherits this error. Its verdict survives;
    its premise does not.
85. `shotgun-parsers.md` L97-98 (deeply nested conditionals as a smell) and
    `weird-machines.md` L128-130 (resynchronisation as a machine step) are not in
    bratus-shotgun-parsers-2012. Mark ambiguous, not resolved.
86. `asn1-format.md` L27-30's "over twenty distinct ways" is not in
    sassaman-halting-problems-2011 either -- it gives two examples and no count. Combined
    with #20 and #62: the phrase is verbatim in bratus-bugs-to-kill-2015 and nowhere else.
    That is where it should point.

### MISREAD

87. `parser-combinators.md` L153-160 misreads hallberg-hammer-ics-2016's link-layer
    construction. "1 to 16 CRC'ed blocks" should be blocks OF 1 TO 16 BYTES, with 0-255 the
    payload lengths the one-byte length field can express. Replacement wording is in the
    note.
    **DONE.** Now "CRC'ed blocks of size 1 to 16, extended to parsers for sizes 0 to 255", matching the deck.

### SCOPE SLIPS

88. `parser-combinators.md` L73-76: slide 14 says AFL's resource exhaustion was in HAMMER,
    since fixed -- not in the DNP3 parser.
    **DONE.** Prose and Sources now say AFL found the length-driven resource exhaustion **in Hammer itself, since fixed**, against the count-field integer overflow found by directed tests.
89. `parser-combinators.md` L258-262 gives three of ELFbac's four policy rules, dropping
    "only the OS may write to the input buffer".
    **DONE.** All four rules, including "only the OS may write to the input buffer".

### THE TREE IS MORE CAREFUL THAN ITS SOURCE (do not "correct" toward the source)

90. `grammar-classification.md` L112-114 is MORE careful than
    sassaman-halting-problems-2011, which asserts bare "HTML5 is Turing-complete". Do not
    back-attribute the tree's hedge to the article, and do not remove the hedge.

### GREP FAILURES IN resolutions.md, NOT ABSENCES

91. resolutions.md L41 records the null-prefix attack as in no corpus paper. It is item 2 of
    sassaman-halting-problems-2011's X.509 section -- missed because the article says "null
    TERMINATORS", not "null prefix".
92. resolutions.md L111 records WITH RECURSIVE as in no corpus paper. It is on p. 26,
    hyphenated across a line break as "WITH RECUR-SIVE", which defeated a fixed-string grep.

### UNCITED BORROWINGS, continued

93. `SKILL.md` L53-56 is essentially verbatim sassaman-halting-problems-2011 as well as the
    TR (#80). That article is cited exactly ONCE in the whole tree (asn1-format.md L149) and
    carries at least ten more passages.

## From p10 -- final batch

### CONTRADICTS ITS SOURCE (second instance, cf. #21)

94. `pdf-format.md` L140-141 says "the Arlington model tells you what the [Type 4
    PostScript] subset is". wyatt-arlington-2021 SAYS THE OPPOSITE: Section VII lists
    defining that subset as FUTURE WORK precisely because Arlington does not.

### THE FILE CONTRADICTS A PAPER IT ITSELF CITES

95. `grammar-inference.md` L26: "Everything that works in practice works because it is not
    in the positive-only setting" is contradicted by wood-grammatical-inference-2015, which
    THAT SAME FILE CITES. Pattern learners are positive-only BY CONSTRUCTION, and the
    paper's Table 3 gives Gold-style positive-data inferability up to context-sensitive for
    bounded-clause EFSs.

### THE MEASUREMENT THE TREE RECOMMENDS DOES NOT MEAN WHAT IT SAYS

96. `shotgun-parsers.md` on tainted path length: "a number that survives a code review
    argument" ignores three things underwood-android-shotgun-2016 states itself. The measure
    is NECESSARY BUT NOT SUFFICIENT; its correlation with the pattern is named as
    UNCONFIRMED FUTURE WORK; and, decisively, FlowDroid's whole-object tainting means a long
    path through VALIDATED data and one through raw bytes PRODUCE THE SAME NUMBER (its own
    Section V.D.4). This is the tree's most-recommended quantitative handle.
97. Same paper, Sources entry: "normalized by application size" is wrong. The normalizer is
    an upper bound on interprocedural CFG DIAMETER (sum of per-method diameters);
    application size is the SAMPLING CUTOFF.
98. The tree omits the base rate that makes "long" mean anything: most paths under 10% of
    diameter, every app's average under 30%, most under 5%.

### OVERSTATED, continued

99. `weird-machines.md` L202: "no complete resource-aware verification system has been
     built". vanegue-weird-machines-pcc-2014 says no complete LINEAR PROOF-CARRYING CODE
     theory or implementation, AS OF 2014.
100. `weird-machines.md` L147: "Vanegue's model" overstates a SKETCH whose semantics the
     paper explicitly calls out of scope.
101. `pdf-format.md`: "requirements essentially no writer honoured" -- the paper reports
     ONE, /Subtype on thumbnails.
102. `pdf-format.md`: the DVA comparison drops the paper's own two caveats (errors in BOTH
     models; DVA is PREFLIGHT, not Acrobat's parser), and the unqualified "yardstick"
     framing ignores that Arlington covers THE DOM ONLY.

### NOT FOUND IN THIS SOURCE, continued

103. `pdf-format.md`: "months of expert time" and "the model needs an owner or it drifts"
     are not in wyatt-arlington-2021. It gives no duration and makes no ownership claim.

### MISATTRIBUTED, continued

104. `grammar-inference.md`: the AFL libjpeg-from-`hello` experiment is ZALEWSKI'S, reported
     by Wood and Harang. Their contribution is the framing.

### UNCITED BORROWINGS, continued

105. `grammar-inference.md` L149-158, the whole "sub-language hypothesis" section, is Wood
     and Harang's -- unattributed AND overstated: it is FUTURE WORK stated in the belief
     voice with no implementation.
106. `weird-machines.md` L230-235, the convergence-toward-a-chosen-final-state calibration
     with all three example final states, is vanegue-weird-machines-pcc-2014 Section III.C,
     unattributed, and drops Vanegue's own concession that THE METRIC REACHES LOCAL MAXIMA.
107. `weird-machines.md` L259-265's session-language extension is the skill's inference, not
     the paper's. Claim it.
