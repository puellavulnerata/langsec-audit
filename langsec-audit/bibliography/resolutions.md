# Resolutions

Phase 3 of `tasks/backfill-citations.md`. Every mention in `mentions.md` gets exactly one
of **resolved** (one index id), **ambiguous** (two or more candidates), or **unresolved**
(no candidate in the index).

**Line numbers are as of the backfill run and have not been maintained.** The September
2025 ingest edited every reference file and split `differentials.md`, so the numbers below
no longer locate the passages they were written against — several rows filed under
`references/differentials.md` describe text that now lives in `references/second-parsers.md`.
The justification text is the durable key: each quotes what the source actually says, which
is what a later reader needs. Re-keying was judged not worth doing, since the numbers go
stale again on the next edit.

Method note: first pages were the basis for phase 1, but resolving 223 mentions against 30
papers on first pages alone would have meant guessing. So a full-text grep index was built
over the corpus (`pdftotext -layout`, searched with fixed strings — no paper bodies were
read into context) and used as a *tiebreaker only*. Every justification below quotes what
the grep actually returned. Where grep found nothing, the mention is unresolved, not
resolved to the nearest plausible paper.

This file has been through one re-run: `underwood-android-shotgun-2016` was added to the
corpus after phase 5 reported `shotgun-parsers.md:122` unresolved, and that row now
resolves.

Nothing outside `index.tsv` was ever cited. A second re-run extended the index to cover
standards documents at the maintainer's direction: 14 RFCs, ECMA-404 and ISO 32000-1 now
have rows, verified against the RFC Editor's bibliographic records and Ecma's own page
rather than written from recollection, and the mentions naming them resolve. The three
CVEs named in prose (CVE-2013-2028, CVE-2002-3092, CVE-2020-10735) are **still
unresolved**, pending a decision on whether that category joins the index too.

## SKILL.md

| line | outcome | id | justification |
|---|---|---|---|
| 37–41 | resolved | `sassaman-postel-patch-2012` | Rule 1 is the third of the patched robustness rules; `format-design.md:11` attributes the same three rules to this paper by name. |
| 44–46 | ambiguous | `sassaman-langsec-tr-2011`, `bratus-shotgun-parsers-2012` | Full-recognition-before-processing is stated in both; nothing in SKILL.md picks one. |
| 48–52 | resolved | `sassaman-langsec-tr-2011` | The TR is where equivalence-undecidability above DCFL is tied to composition; it is also the source `differentials.md:34` names for the differential hierarchy. |
| 122 | unresolved | — | "Chomsky ladder" is textbook vocabulary, not a claim taken from a corpus paper. |

## references/asn1-format.md

| line | outcome | id | justification |
|---|---|---|---|
| 21–22 | resolved | `sassaman-halting-problems-2011` | Contains the causal chain verbatim: "Kaminsky, Patterson, and Sassaman observed that ASN.1 requires a context-sensitive parser, but the specification … is not written in a way conducive to implementing a parser generator, causing ASN.1 parsers to be handwritten." Not present in `langsec-tr`. |
| 27–30 | resolved | `bratus-bugs-to-kill-2015` | Re-checked: that article states it verbatim — "the 'PKI Layer Cake' effort revealed over 20 ways that different SSL/TLS implementations could interpret the same data in the certificate—including the Common Name!" Neither of the two papers previously listed gives a count. |
| 99–100 | resolved | `sassaman-halting-problems-2011` | Re-checked: the article uses both words in one sentence — "the syntactically correctly encoded Bignum unbounded integer, the parser creates a bounded platform-default Fixnum". The earlier search failed on the hyphenated coinage rather than on the words. `langsec-opening-words-2015` states the same case in its X.509 form. |
| 113–116 | resolved | `sassaman-halting-problems-2011` | Re-checked: item 2 of that article's X.509 list, under the name "Null terminators in the middle of an X.509 Name", with the `www.bank.com\0.badguy.com` example. The earlier search looked for "null prefix". |
| 127–129 | resolved | `sassaman-langsec-tr-2011` | `grammar-classification.md:166` names TR2011-709 for the same PKCS#1 attribute-grammar result. |
| 138 | resolved | `sassaman-langsec-tr-2011` | Parse-tree differential analysis is the TR's construction. |

## references/cbor-format.md

| line | outcome | id | justification |
|---|---|---|---|
| 12, 55–56 | resolved | `rfc-8949` | The well-formed/valid line and the duplicate-key security consideration are that RFC's own text. |
| 40–41 | resolved | `rfc-7049` + `rfc-8949` | The ordering rule changed between them, which is the whole point of the passage. |
| 103 | resolved | `rfc-8610` | CDDL is that RFC. |

## references/context-sensitivity.md

| line | outcome | id | justification |
|---|---|---|---|
| 12–16 | resolved | `highfill-taken-out-of-context-2013` | Slide 4 carries the three tests almost word for word: "Do we need to execute any 'if' logic? Simple: it matches or it doesn't / Harder: it can match multiple different things / Complex: matching depends on other information", beside "Context Dependency: Do you have to have additional information to determine value or meaning?" |
| 21–26 | resolved | `sassaman-langsec-tr-2011` | The mention names TR2011-709 and all five authors. |
| 36–40 | resolved | `grosch-length-fields-2017` | The mention names Grosch, Koenig and Lucks and SPW 2017; the paper's title is the calc-regular length-field result. |
| 42–50 | resolved | `grosch-length-fields-2017` | "the same paper" — accumulator automata are the paper's contribution. |
| 62–68 | resolved | `grosch-length-fields-2017` | Netstrings and the colon-folding argument are the paper's worked format. |
| 69–75 | resolved | `grosch-length-fields-2017` | Closure under concatenation but not union is a calc-regular closure property. |
| 76–80 | resolved | `grosch-length-fields-2017` | Same. |
| 86–89 | resolved | `grosch-length-fields-2017` | The paper reaches Heartbleed by this route: "as the Heartbleed bug shows, this should not be left to human programmers and reviewers". |
| 98–104 | resolved | `grosch-length-fields-2017` | "the same paper"; the paper discusses the leading-zeros rule: "The number N must be written without leading zeros (except for the empty netstring 0:,)". |
| 109–111 | resolved | `highfill-taken-out-of-context-2013` | The deck has the slide "The graveyard of empires" and lists "OpenSSH 3.3 pre-auth, 2002". |
| 122–126 | resolved | `bratus-shotgun-parsers-2012` | The deck lists "BIND 8.2 NXT". |
| 127–130 | ambiguous | `bogk-pdf-coq-2014`, `tullsen-trust-chain-2022` | Indirect `/Length` is central to both. |
| 139–147 | resolved | `bogk-pdf-coq-2014` | The three cycles come out of the Coq termination failure that is the paper's subject. |
| 140 | resolved | `iso-32000-1-2008` | The three cycles are legal under clauses 7.3.8.2, 7.3.10 and 7.5.8 of that document. |
| 165–166 | resolved | `bogk-pdf-coq-2014` | The paper states the figure: "trivial, and spans 500 lines". |
| 172–183 | resolved | `bratus-shotgun-parsers-2012` | The deck carries the OpenBSD "mbuff overflow" material. |
| 205–206 | resolved | `bratus-shotgun-parsers-2012` | "the shotgun-parser talk" is this deck by name. |

## references/differentials.md

| line | outcome | id | justification |
|---|---|---|---|
| 10–12 | resolved | `sassaman-langsec-tr-2011` | The mention names the title, the report number and all five authors. The "later IEEE Systems Journal 2013" aside is corroborated inside the corpus: `goodspeed-phantom-boundaries-2014` cites it as "IEEE Systems Journal, vol. 7, no. 3, pp. 489–500, 2013". |
| 19–21 | ambiguous | `sassaman-langsec-tr-2011`, `bratus-exploit-programming-2011`, `grosch-length-fields-2017` | All three cite the Black Hat 2009 X.509 collision work; none is singled out by the prose. |
| 34–42 | resolved | `sassaman-langsec-tr-2011` | The mention names TR2011-709 for the zeroth/first-order hierarchy. |
| 49–53 | resolved | `sassaman-langsec-tr-2011` | The TR is the only corpus paper naming Clayton: "of using parse tree differentials as oracles appears in Clayton's". |
| 65–68 | resolved | `sassaman-langsec-tr-2011` | The TR argues IDS composition directly: "adding an intrusion detection/prevention system (IDS) to a target known to be susceptible to exploitation." |
| 71–78 | resolved | `sassaman-postel-patch-2012` | The section is named for Postel's law and this is the paper that patches it. |
| 89–93 | resolved | `dabrowski-ecc-ambiguity-2015` | The mention names Dabrowski, Echizen and Weippl; the paper is the barcode decoding-ambiguity study. |
| 101–104 | resolved | `dabrowski-ecc-ambiguity-2015` | Same study. |
| 112–121 | resolved | `dabrowski-ecc-ambiguity-2015` | The error-correction carrying-capacity mechanism is the paper's result. |
| 123–131 | resolved | `goodspeed-phantom-boundaries-2014` | The paper's abstract makes exactly this point about the PHY decoder. |
| 133–143 | resolved | `goodspeed-phantom-boundaries-2014` | The mention names Goodspeed and the 802.15.4 chip-rotation result, which is the paper's subject; the corpus filename `8th-of-a-nybble` is the eighth-of-a-symbol shift. |
| 145–150 | resolved | `goodspeed-phantom-boundaries-2014` | The abstract states it: "An important property implicitly expected … is that SDUs are passed to the next layer only if the encapsulating PDUs … were received exactly as transmitted by the sender." |
| 193–198 | resolved | `bratus-input-frontier-2014` | The article states it directly: the Android Master Key bugs "featured a Java library cryptographic signature verifier and a C++ installer, both of which interpreted the compressed archive—but disagreed regarding its contents." Recorded as unresolved by the backfill run and corrected by the ingest; the passage now lives in `second-parsers.md` and carries the citation. |
| 201–204 | unresolved | — | See asn1-format.md 113–116. |
| 219–222 | ambiguous | `sassaman-postel-patch-2012`, `sassaman-halting-problems-2011` | Bug-compatibility-as-accept-set is argued in both. |
| 277–282 | resolved | `poll-session-languages-2015` | E-passports, state-machine inference and fingerprinting from abnormal-session responses are the paper's own material. |

## references/filters-and-detectors.md *(merge into existing Sources)*

| line | outcome | id | justification |
|---|---|---|---|
| 37–40 | resolved | `anantharaman-polydoc-2023` | The paper reports exactly this family: "Running the file command on these files confirms that these files are PE32+ executables". Already cited. |
| 44–48, 50–54, 65–70 | resolved | `anantharaman-polydoc-2023` + `shepard-error-ontology-2020` | The corpus study and the taxonomy it classifies against. Already cited. |
| 104–107 | resolved | `anantharaman-polydoc-2023` | The paper traces parsers under `bpftrace` and cites PolyTracker for taint tracking. Already cited. |
| 119–120 | resolved | `anantharaman-polydoc-2023` | The paper's first page introduces "werewolf files". New draw — clause to be extended. |

## references/format-design.md

| line | outcome | id | justification |
|---|---|---|---|
| 11–20 | resolved | `sassaman-postel-patch-2012` | The mention names Sassaman, Patterson, Bratus and 2012, and the paper is the patch. |
| 32–37 | resolved | `rfc-1122` | The enumerated-header-field example of laudable tolerance is that document's own. |
| 57–59 | resolved | `sassaman-halting-problems-2011` | Re-checked: "SQL was context-free until the introduction of the WITH RECURSIVE clause, at which point it became Turing-complete". The phrase is hyphenated across a line break in the PDF's text layer, which defeated a fixed-string search. |
| 72–80 | resolved | `goodspeed-phantom-boundaries-2014` | The SFD/preamble latch at the PHY is the paper's mechanism. |
| 100–108 | resolved | `goodspeed-phantom-boundaries-2014` | Ossmann and Spill's "Unambiguous Encapsulation — Separating Data and Signaling" is reference [6] of this paper; it is the only route by which the corpus carries the ICBLBC remedy. |
| 110–119 | resolved | `dabrowski-ecc-ambiguity-2015` | Parity as carrying capacity is that paper's mechanism. |
| 121–127 | ambiguous | `sassaman-langsec-tr-2011`, `sassaman-halting-problems-2011` | Ambiguity-as-a-protocol-property is argued in both, in near-identical wording. |
| 137 | resolved | `rfc-761` | The formulation named in the passage is that document's. |
| 144–148 | resolved | `sassaman-postel-patch-2012` | The paper's central recommendation. |
| 152–164 | resolved | `sassaman-postel-patch-2012` | The paper contains the phrase: "input validation or sanity checking become boundaries of competence". |
| 173–177 | ambiguous | `sassaman-langsec-tr-2011`, `sassaman-halting-problems-2011` | Both discuss Bernstein's qmail retrospective in the same words ("We find several momentous insights in these"). |
| 191 | unresolved | — | The DER-over-BER move is stated in no corpus paper grep reached. |

## references/grammar-classification.md

| line | outcome | id | justification |
|---|---|---|---|
| 9–22 | ambiguous | `sassaman-langsec-tr-2011`, `sassaman-halting-problems-2011` | The decidability table's content is in both. |
| 24–28 | resolved | `sassaman-langsec-tr-2011` | The TR treats determinism and ambiguity: "The context-free grammars form two disjoint sets: deterministic and non-deterministic … All unambiguous …". |
| 32–37 | resolved | `grosch-length-fields-2017` | Length-prefixed formats recognized in linear time by counter automata is that paper's result. |
| 39–45 | resolved | `ford-peg-2004` | The paper states both: linear-time parsing for every PEG, and undecidability of emptiness/equivalence. |
| 47–49 | unresolved | — | The 2^1008 cap appears in no corpus paper. |
| 56–60 | ambiguous | `sassaman-langsec-tr-2011`, `sassaman-halting-problems-2011` | The class-mismatch predictor is argued in both. |
| 69–72 | resolved | `sassaman-langsec-tr-2011` | The TR makes the connection explicitly: "'an input language, but no stronger' — is echoed in the W3C's 'Rule of Least Power'". |
| 74–77 | resolved | `highfill-taken-out-of-context-2013` | Slide 4 of the deck: "Sufficiently complex input is indistinguishable from executable byte code." |
| 158–160 | unresolved | — | Kaitai Struct is not in the index. |
| 161–165 | resolved | `hallberg-hammer-ics-2016` + `couprie-nom-2015` | Hammer's purpose-built-for-langsec framing is the deck's; nom in Rust is Couprie's paper. |
| 166–168 | resolved | `sassaman-langsec-tr-2011` | The mention names TR2011-709. |

## references/grammar-inference.md

| line | outcome | id | justification |
|---|---|---|---|
| 19–24 | ambiguous | `curley-posthoc-inference-2016`, `wood-grammatical-inference-2015` | Both papers build on Gold's 1967 result and both state the positive-data negative result. |
| 27–29 | ambiguous | `curley-posthoc-inference-2016`, `wood-grammatical-inference-2015` | Both treat L\* and the query settings. |
| 36–39 | ambiguous | `curley-posthoc-inference-2016`, `wood-grammatical-inference-2015` | Both discuss the MAT and CFG equivalence. |
| 40–45 | resolved | `curley-posthoc-inference-2016` | The paper has a section headed "C. Approximate Fingerprints": "Angluin's series of papers built upon the work of Gold". |
| 54–59 | ambiguous | `curley-posthoc-inference-2016`, `wood-grammatical-inference-2015` | Quantifying over a class is both papers' framing. |
| 61–68 | resolved | `curley-posthoc-inference-2016` + `rfc-3986` | The mention names Curley and Harang; finite thickness and infinite elasticity are that paper's URI argument, resting on RFC 3986 bounding neither length nor structure. |
| 69–71 | resolved | `curley-posthoc-inference-2016` | The paper states it: "used to break the Diffie-Hellman (DH) assumption". |
| 73–76 | resolved | `curley-posthoc-inference-2016` | The LSTM-over-Apache-URIs experiment is the paper's. **Figures need phase 6** — see the report. |
| 89–95 | resolved | `wood-grammatical-inference-2015` | The paper tabulates pattern, regular-pattern and extended-pattern language classes with their membership complexities. |
| 97–100 | ambiguous | `poll-session-languages-2015`, `wood-grammatical-inference-2015` | LearnLib/Tomte belong to the session-learning paper; the automaton-learning framing to the inference paper. |
| 109–111 | ambiguous | `curley-posthoc-inference-2016`, `wood-grammatical-inference-2015` | DFA extraction from a trained network is discussed in both settings. |
| 113–119 | resolved | `wood-grammatical-inference-2015` | The paper runs exactly this: "AFL permutes libjpeg. Rather than initializing the analysis with one or more jpeg images, fuzzing is star[ted] …". |
| 121–128 | resolved | `wyatt-arlington-2021` + `arlington-pdf-model` | The paper is the machine-readable-definition work; the repository is the artifact. |
| 133–136 | resolved | `wyatt-arlington-2021` | Corpus validation and the resulting standard amendment are that paper's results. |
| 137–140 | resolved | `wyatt-arlington-2021` | The TSV-over-DSL decision is that paper's design rationale. |
| 145–147 | resolved | `wyatt-arlington-2021` | The cost and ownership caveats are the paper's own. |
| 173–177 | resolved | `curley-posthoc-inference-2016` | The paper measures against "the Bayes Error Rate (BER)". **Figures need phase 6.** |
| 198–204 | resolved | `aldous-taint-tracking-2016` | The mention names Aldous and Might; the paper states "no information flows in 190 (62.5%) of the 304 source/sink pairs in Filterize". |
| 204–207 | resolved | `aldous-taint-tracking-2016` | The precision/speed result is that paper's optimisation finding. |
| 207–210 | resolved | `aldous-taint-tracking-2016` | Lifting taint bookkeeping out of the state space is the paper's independence result, named in its abstract. |

## references/json-format.md

| line | outcome | id | justification |
|---|---|---|---|
| 4–5 | ambiguous | `sassaman-langsec-tr-2011`, `sassaman-postel-patch-2012` | "the langsec literature recommends" points at no one paper. |
| 16–17 | resolved | `rfc-4627` + `rfc-7159` + `rfc-8259` + `ecma-404` | The lineage the passage enumerates, member by member. |
| 64 | resolved | `rfc-8785` | JCS is that RFC. |
| 99–101 | unresolved | — | Seriot's *Parsing JSON is a Minefield* is not in the corpus. |

## references/lua-idioms.md

| line | outcome | id | justification |
|---|---|---|---|
| 64–71 | resolved | `costin-lua-static-2017` | The mention names Costin; the escaper example belongs to that paper's static-analysis material. |
| 161–173 | unresolved | — | The hosting inventory is plausibly Costin's survey but the prose attributes nothing, and grep did not tie the per-hosting source/sink lists to the paper. Not resolved by proximity. |
| 181–186 | resolved | `costin-lua-static-2017` | The paper contains the construct: "cgilua.handlelp(template .. '.lp') … CGILua code containing a simple local file inclusion vulnerability". |
| 189–193 | unresolved | — | The OpenResty 100-entry truncation default is in no corpus paper. |

## references/multipart-format.md

| line | outcome | id | justification |
|---|---|---|---|
| 43–46 | resolved | `rfc-2231` + `rfc-5987` | The continuation and `filename*` encoding syntax the passage describes is defined by those two documents, which the prose names. Missed in the first phase 2 pass and picked up when the index was extended to standards. |

## references/parser-combinators.md

| line | outcome | id | justification |
|---|---|---|---|
| 9–10 | resolved | `hallberg-hammer-ics-2016` | Slide 3 of the deck reads "Start with a grammar, stay with a grammar!" |
| 13 | resolved | `hallberg-hammer-ics-2016` + `couprie-nom-2015` | Hammer and nom are each a corpus paper's subject; Parsec is not in the index. |
| 26–27 | resolved | `bratus-bugs-to-kill-2015` | The article carries the figure and the timeline: "…not least those 272 single-character case statements). In 2013, it was foun[d]…". |
| 28–32 | resolved | `chifflier-parsers-2017` | Rusticata is that paper's project; the paper describes AFL against individual parsing functions. |
| 50–54 | resolved | `couprie-nom-2015` | Zero-copy slice returns are nom's design, and the paper's title states it. |
| 55–59 | resolved | `couprie-nom-2015` | The paper shows `IResult` with the `Incomplete` state: "Incomplete ( ) => { ConsumerState::Await (0, …". |
| 60–65 | resolved | `chifflier-parsers-2017` | The TLS parser context is Rusticata's, described in that paper. |
| 73–76 | resolved | `hallberg-hammer-ics-2016` | The deck reports it: "AFL: resource exhaustion in Hammer (→ fixed)". |
| 87–97 | resolved | `bogk-pdf-coq-2014` | The mention names Bogk and Schöpl, and the dependent-pair `parser` type is that paper's. |
| 101–104 | resolved | `bogk-pdf-coq-2014` | Same paper, same construction. |
| 105–108 | resolved | `bogk-pdf-coq-2014` | "their PDF subset" — the paper's subset. |
| 120–125 | resolved | `bogk-pdf-coq-2014` | The cyclic-reference PDF came out of the same failed termination proof. |
| 129–138 | resolved | `hallberg-hammer-ics-2016` | "the DNP3 work" is this deck; DNP3 is its subject. |
| 147–149 | resolved | `hallberg-hammer-ics-2016` | "from the same work". |
| 151–160 | resolved | `hallberg-hammer-ics-2016` | The deck shows the DNP3 link-layer Hammer grammar with `h_int_range(h_uint8(), 5, 255)` on the length. |
| 165–166 | resolved | `mundkur-parsley-2020` | The mention names Parsley, SRI and Dartmouth, LangSec 2020 — the paper's authors and affiliations. DaeDaLus, Nail, PADS, DFDL and Kaitai are not in the index. |
| 171–181 | resolved | `mundkur-parsley-2020` | The paper states both details: a sublanguage "that ensures that recursive and iterative computations always terminate", and L-attributed grammars. |
| 183–192 | resolved | `mundkur-parsley-2020` | `scan` and its polyglot flag are the paper's. |
| 194–200 | resolved | `mundkur-parsley-2020` | The proof-of-parse verifier is the paper's pipeline. |
| 202–208 | resolved | `tullsen-trust-chain-2022` + `li-accessible-formal-methods-2021` | The Haskell pre-DOM specification is Tullsen's; the ACL2 parser beside operational C is Li's. |
| 214–219 | resolved | `tullsen-trust-chain-2022` + `li-accessible-formal-methods-2021` | Both exclusions are stated by their respective papers. |
| 227–233 | resolved | `chifflier-parsers-2017` | VLC and Suricata are that paper's two case studies. |
| 238–241 | unresolved | — | Cloudbleed and Ragel appear in no corpus paper. |
| 249–256 | resolved | `chifflier-parsers-2017` | The Rusticata TLS `u16`/`get_version()` design is that paper's. |
| 258–265 | resolved | `hallberg-hammer-ics-2016` | ELFbac "in the DNP3 work" is this deck. |
| 271–278 | resolved | `couprie-nom-2015` | The honest-costs list, including the benchmark comparison against hand-written C, is the paper's own evaluation. |

## references/pdf-format.md *(merge into existing Sources)*

| line | outcome | id | justification |
|---|---|---|---|
| 8–10 | resolved | `wyatt-arlington-2021` + `iso-32000-2-2020` | The scale figures come from the Arlington paper's account of the standard. Already cited. |
| 16–26 | resolved | `tullsen-trust-chain-2022` | Named in the mention. Already cited. |
| 34–43, 47–68, 72–76, 80–89 | resolved | `tullsen-trust-chain-2022` | The staging, dialects, cavity and reconstruction material is that paper's. Already cited. |
| 39 | resolved | `cve-2022-25641` | Already cited. |
| 93–104 | resolved | `wyatt-arlington-2021` | Generated checks over a SafeDocs corpus are the Arlington work. Already cited. |
| 108–117 | resolved | `wyatt-arlington-2021` + `arlington-pdf-model` | The paper states the Blackhat point: "a recent Blackhat 2020 presentation ([17]) made incorrect statements about the PDF file for[mat]". Already cited. |
| 121–129 | resolved | `anantharaman-polydoc-2023` + `shepard-error-ontology-2020` | Already cited. |
| 133–141 | resolved | `wyatt-arlington-2021` | The Arlington model is what defines the Type 4 subset. Already cited. |
| 142–145 | resolved | `tullsen-trust-chain-2022` | The paper carries "Fig. 10. ICC File Structure" and the ICC-in-PDF trust chain. Already cited — clause to be extended. |
| 148–156 | resolved | `tullsen-trust-chain-2022` | The paper states it: "Supply Chain attacks generalize Shadow Attacks [18]". Already cited. |

## references/peg-packrat.md

| line | outcome | id | justification |
|---|---|---|---|
| 5 | resolved | `hallberg-hammer-ics-2016` + `couprie-nom-2015` | As parser-combinators.md:13. |
| 11–16 | resolved | `ford-peg-2004` | Prioritized choice is the paper's defining construct. |
| 31–36 | resolved | `ford-peg-2004` | The paper gives the complement identity `L(G0) = VT* − L(G1)` and the undecidability theorems. |
| 38–42 | resolved | `ford-peg-2004` | The distributivity asymmetry is the paper's. |
| 49–50 | resolved | `ford-peg-2004` | Verbatim in the paper: "The expression 'a* a' for example can never match any string." |
| 52–54 | resolved | `ford-peg-2004` | The star-loop condition is the paper's well-formedness clause. |
| 59–64 | ambiguous | `ford-peg-2004`, `ford-packrat-thesis-2002` | Left recursion is treated in both; the thesis devotes a section to it. |
| 66–73 | resolved | `ford-peg-2004` | The paper states both theorems: "It is undecidable whether an arbitrary grammar is complete" and "A well-formed grammar G is complete", the latter reached "by applying the above rules iteratively until we reach a fixed point". |
| 89–92 | resolved | `ford-peg-2004` | Ford's own PEG-syntax grammar and its `EndOfFile` rule are in that paper. |
| 104–107 | resolved | `ford-peg-2004` | Closure under intersection and complement, and the non-context-free reach, are the paper's theorems. |
| 114 | unresolved | — | `h_butnot`/`h_difference`/`h_xor` appear in no corpus paper. |
| 128–132 | resolved | `ford-peg-2004` | As grammar-classification.md:39–45. |
| 142–146 | ambiguous | `ford-packrat-icfp-2002`, `ford-packrat-thesis-2002` | Both name ANTLR and Parsec in the same sentence about limited backtracking. |
| 150–155 | resolved | `ford-packrat-icfp-2002` | The paper states the figures: "the fully monadic parser uses 695 bytes of live heap per byte of input, while the hybrid parser uses only 3[01]". **See phase 6 note on "two Java parsers".** |
| 157–161 | ambiguous | `ford-packrat-icfp-2002`, `ford-packrat-thesis-2002` | Both list incremental and interactive parsing as open. |
| 163–172 | ambiguous | `ford-packrat-icfp-2002`, `ford-packrat-thesis-2002` | ICFP'02: "building a new result matrix each time the parsing state changes … stateful packrat parsing may be impractical"; the thesis has the same discussion. |
| 174–181 | resolved | `ford-packrat-thesis-2002` | The thesis has the section "4.2.2 Rewriting Iterative Rules" and the Pappy generator ("A Pappy Parser Specification for Java"); the ICFP pearl has no such generator chapter. |
| 183–188 | ambiguous | `ford-peg-2004`, `ford-packrat-icfp-2002` | Backtracking over semantic actions is implicit in both, stated outright in neither. |
| 190–206 | unresolved | — | The Hammer backend set (`PB_REGULAR`, `PB_LL`, `PB_LALR`, `PB_GLR`, `h_compile`) is in no corpus paper; the Hammer library itself is not in the index. |
| 210–216 | resolved | `hallberg-hammer-ics-2016` | Bit-orientation is on the deck's first slide (`h_bits(4, false)`); the deck's DNP3 grammar uses the length-value construction. |
| 218–222 | resolved | `hallberg-hammer-ics-2016` | The deck's DNP3 grammar uses `h_attr_bool(…, validate_crc)` and `h_attr_bool(…, validate_len)` — predicates hanging off the grammar. |

## references/python-idioms.md

| line | outcome | id | justification |
|---|---|---|---|
| 32 | unresolved | — | CVE-2020-10735 is not in the index. |

## references/session-languages.md

| line | outcome | id | justification |
|---|---|---|---|
| 14–20 | resolved | `poll-session-languages-2015` | The paper's title and thesis: session languages as finite automata. |
| 22–33 | resolved | `poll-session-languages-2015` | Input-enabledness is the paper's term. |
| 35–41 | resolved | `rfc-4253` + `poll-session-languages-2015` | The quoted KEXINIT/NEWKEYS rule and the SSH_MSG_UNIMPLEMENTED instruction are that RFC's; the reading of them as a session-language problem is the paper's. |
| 46–52 | resolved | `tse-session-protocols-2017` | The mention names Tse and Johnson; the SSH/SMB/IMAP/HTTP/SMTP capture run is the paper's evaluation. |
| 55–59 | resolved | `rfc-793` + `tse-session-protocols-2017` | The diagram-versus-prose disagreement is a property of RFC 793; the missing teardown transition is what Tse and Johnson had to add. |
| 65–87 | resolved | `poll-session-languages-2015` | The five implementation shapes are the paper's taxonomy; it discusses OpenSSH's dispatch table directly ("For example, OpenSSH, which is written in …"). |
| 91–96 | resolved | `tse-session-protocols-2017` | The window-scale failure is that paper's finding on its own captures. |
| 113–121 | resolved | `poll-session-languages-2015` | The flaw classes and the e.dentifier2 case are the paper's (de Ruiter's own device work). |
| 130–136 | resolved | `poll-session-languages-2015` | The mention names Poll and de Ruiter. |
| 138–154 | resolved | `tse-session-protocols-2017` | The omniscient-observer collapse of SYN-SENT/SYN-RCVD is that paper's design constraint. |
| 158–162 | resolved | `poll-session-languages-2015` | L\*/LearnLib protocol state fuzzing is the paper's method. |
| 168–171 | resolved | `poll-session-languages-2015` | Peach, SNOOZE and the SIP/802.11/GSM targets are the paper's survey. |
| 182–184 | resolved | `poll-session-languages-2015` | Learned TLS machines are the paper's own results. |
| 194–205 | resolved | `tse-session-protocols-2017` | The tests/effects split is the paper's framework; its code shows `runEffect` applied only after transition selection. |
| 207–211 | ambiguous | `tse-session-protocols-2017`, `poll-session-languages-2015` | Both state the cost of writing a total input-enabled machine. |

## references/shotgun-parsers.md

| line | outcome | id | justification |
|---|---|---|---|
| 8–10 | resolved | `bratus-shotgun-parsers-2012` | Slide 2 of the deck: "'Shotgun parser', the deadliest of patterns / Input data checking, handling interspersed with processing logic". The "follow-on work with Hirsch" had no corpus source and the clause has been dropped; the definition rests on the deck alone. |
| 14–17 | resolved | `highfill-taken-out-of-context-2013` | Corrected: the metaphor is on the ICS deck — "Have a dense-enough collection of checks, and you are likely to hit most things (although the attacker only has to find one miss!)" — and the words *pellet*, *spread* and *white space* do not occur in the BruCON deck's text layer at all. That deck is heavily image-based (102 embedded images), so absence from its text layer is weaker evidence than usual; rendered pages were checked as well. The earlier justification, "on both decks", was wrong. |
| 19–28 | resolved | `highfill-taken-out-of-context-2013` | Same correction; the ICS deck has "Fuzzing tends to find the white space between the individual pellet marks / is the (semi-random) inverse of defining valid input", and the BruCON deck does not. |
| 32–36 | ambiguous | `bratus-shotgun-parsers-2012`, `highfill-taken-out-of-context-2013` | The recognizer/processor decomposition is on both. |
| 58–60 | ambiguous | `bratus-shotgun-parsers-2012`, `highfill-taken-out-of-context-2013` | Both decks list "OpenSSH 3.3 Pre-auth". |
| 68–79 | resolved | `bratus-shotgun-parsers-2012` | The mention names "the BruCON material". |
| 81–83 | resolved | `sassaman-postel-patch-2012` | The paper has the phrase: "input validation or sanity checking become boundaries of competence". |
| 91–96 | resolved | `bratus-shotgun-parsers-2012` | The deck carries the OpenBSD IPv6/mbuf material. |
| 101–112 | resolved | `bratus-bugs-to-kill-2015` | The article carries the figure: "…not least those 272 single-character case statements). In 2013, it was foun[d]…". |
| 106–107 | unresolved | — | CVE-2013-2028 and CVE-2002-3092 are not in the index. |
| 122–125 | resolved | `underwood-android-shotgun-2016` | Added to the corpus in a re-run after phase 5 reported it unresolved. The first page states it: "By extending the FlowDroid framework for static taint analysis, we are able to quantify the spread of untrusted data through 55 applications selected from 15 categories on the Google Play store", with input spread normalized by application size. Distinct from the "Underwood and Laib" chunk-based work cited by `grosch-length-fields-2017`. |
| 127–137 | resolved | `costin-lua-static-2017` | The sanitiser-list argument is routed to that paper's `gsub` example, and static-analysis sanitiser configuration is the paper's subject. |
| 143–154 | resolved | `bratus-shotgun-parsers-2012` | The deck lists both: "The Reddit Comment Bomb, 2009" and "IE8". |
| 158–161 | ambiguous | `bratus-shotgun-parsers-2012`, `highfill-taken-out-of-context-2013` | "these talks", plural, and the BIND/OpenSSH/OpenBSD specimens are on both. |
| 193–198 | resolved | `highfill-taken-out-of-context-2013` | The deck states it: "Debunked: Mongrel, Ruby HTTP parser • Based on Ragel state machines • Turned out to be much better than Apache at throwing out bad web requests; was put before Apache as proxy – for performance boost". Blitzableiter is in `sassaman-langsec-tr-2011` and `sassaman-halting-problems-2011` in identical wording — ambiguous between those two, so it is not cited. |
| 206–211 | resolved | `sassaman-langsec-tr-2011` | The TR's IDS-composition argument. |

## references/trust-chains.md *(merge into existing Sources)*

| line | outcome | id | justification |
|---|---|---|---|
| 25–32 | resolved | `tullsen-trust-chain-2022` | The trust-chain framing. Already cited. |
| 42–45 | resolved | `tullsen-trust-chain-2022` | The paper's ICC section ("Fig. 10. ICC File Structure"). New draw. |
| 61–81 | resolved | `tullsen-trust-chain-2022` | The staged-versus-dynamic comparison. Already cited. |
| 86–98 | resolved | `tullsen-trust-chain-2022` | Backward scanning for `startxref` and its unstandardised window. Already cited. |
| 100–105 | resolved | `mundkur-parsley-2020` | "the langsec DDLs flag uses of that primitive as polyglot-enabling" is Parsley's `scan`. **New source for this file.** |
| 107–123 | resolved | `tullsen-trust-chain-2022` | Cavities and coverage. Already cited. |
| 129–136 | resolved | `tullsen-trust-chain-2022` | Reconstruction as an undefined second dialect. Already cited. |
| 155–165 | resolved | `li-accessible-formal-methods-2021` | The four rule shapes. Already cited. |
| 167–173 | resolved | `wyatt-arlington-2021` | Generated checks over a corpus turning up unseeded violations is the Arlington result. **New source for this file.** |

## references/weird-machines.md

| line | outcome | id | justification |
|---|---|---|---|
| 8–11 | resolved | `highfill-taken-out-of-context-2013` | Slide 7 of the deck: "Hypothesis: Machine A has a hidden Machine B inside / Exploit is proof of existence of Machine B". |
| 13–18 | resolved | `sassaman-langsec-tr-2011` | The TR states it: "the set of all possible system states …, which, as Dullien has observed, explodes in the presence of errors and bugs, and of transitions between them". The same slide 7 supplies the reprogramming contrast. |
| 20–23 | ambiguous | `sassaman-langsec-tr-2011`, `bratus-exploit-programming-2011` | Implicit data and control flows as the machine's wiring is argued in both. |
| 39–50 | ambiguous | `bratus-exploit-programming-2011`, `vanegue-weird-machines-pcc-2014` | The memory/sequencing/branching decomposition is not stated as such in either; both supply parts. |
| 58–62 | resolved | `bratus-shotgun-parsers-2012` | The deck lists "The Reddit Comment Bomb, 2009". |
| 63–65 | resolved | `bratus-shotgun-parsers-2012` | The deck names him: "Best ex.: Mario Heiderich". |
| 74–79 | resolved | `hallberg-hammer-ics-2016` | DNP3 group/variation is the deck's format. |
| 87–89 | resolved | `bratus-input-frontier-2014` | The article carries it: "the DWARF format and logic to describe how to unwind the stack … drive the execution of the processing". |
| 96–98 | resolved | `bratus-bugs-to-kill-2015` | The article carries the x86 MMU result: its features "are so rich that the configuration tables it interprets can be used to program anything—any Turing-complete computation", citing Bangert and colleagues. Recorded as unresolved by the backfill run and corrected by the ingest. |
| 128–130 | ambiguous | `bratus-shotgun-parsers-2012`, `vanegue-weird-machines-pcc-2014` | Resynchronisation as a machine step is implied by both. |
| 133–138 | resolved | `vanegue-weird-machines-pcc-2014` | The mention names Vanegue; prefix/suffix/non-contiguous is that paper's formalisation. |
| 147–151 | resolved | `vanegue-weird-machines-pcc-2014` | The transducer-game model is the paper's. |
| 168–171 | resolved | `vanegue-weird-machines-pcc-2014` | "the same paper". |
| 179–185 | resolved | `vanegue-weird-machines-pcc-2014` | Program proof aliasing is the paper's named problem. |
| 193–197 | resolved | `vanegue-weird-machines-pcc-2014` | The CompCert memory-model gap is that paper's example. |
| 198–206 | resolved | `vanegue-weird-machines-pcc-2014` | The resource-logic argument is the paper's. |
| 251–257 | resolved | `poll-session-languages-2015` | The paper reports never having met a weird machine arising from a protocol state machine — the open question this passage flags. |
| 259–265 | resolved | `vanegue-weird-machines-pcc-2014` | The no-added-edges case is the paper's formal definition. |

## references/xml-format.md

| line | outcome | id | justification |
|---|---|---|---|
| 4 | unresolved | — | The NVD CVE count is in no corpus paper. |
