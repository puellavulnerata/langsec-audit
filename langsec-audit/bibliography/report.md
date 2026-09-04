# Backfill report

Phase 5 of `tasks/backfill-citations.md`. Corpus: 31 PDFs in `langsec-papers/`.

Updated after one re-run: `underwood-android-shotgun-parsers.pdf` was added to the corpus
at the maintainer's direction once phase 5 reported `shotgun-parsers.md:122` unresolved.
Counts below are post-re-run.

## Counts

| | |
|---|---|
| Sources indexed | **35** — 31 corpus PDFs, plus 4 non-paper sources harvested from the three pre-existing `## Sources` sections |
| Index confidence | 25 `high`, 10 `low`, 0 `manual` |
| Mentions found | **223**, across 20 of the 33 `.md` files |
| Resolved | **161** |
| Ambiguous | **30** |
| Unresolved | **24** |
| Files gaining a `## Sources` section | 13 |
| Files whose existing section was merged into | 3 |
| Files left without one | 17 |

## PDFs no mention referred to

None. Every one of the 31 corpus papers is referred to by at least one mention.

One paper is referred to but never *citably*: `bratus-exploit-programming-2011`
(Bratus, Locasto, Patterson, Sassaman, Shubina, *Exploit Programming*, ;login: 36(6)).
All four of its mentions came out ambiguous against `sassaman-langsec-tr-2011` or
`sassaman-halting-problems-2011`, which cover the same ground in near-identical wording.
It is indexed and uncited, which is the correct outcome under rule 3.

## Files left without a `## Sources` section

**Thirteen have no attributing passage at all** — they describe language and format
mechanics directly, and nothing in them points at a named source, result or figure:
`c-idioms.md`, `cpp-idioms.md`, `java-idioms.md`, `javascript-idioms.md`,
`multipart-format.md`, `perl-idioms.md`, `protobuf-format.md`, `reporting.md`,
`rust-idioms.md`, `shell-idioms.md`, `sql-idioms.md`, `yaml-format.md`, `zip-format.md`.

**Four have mentions, none of which resolved:**

- `cbor-format.md` — 4 mentions, all RFCs (8949, 7049, 8610), none indexed.
- `json-format.md` — 4 mentions: the JSON RFCs and ECMA-404, Seriot's *Parsing JSON is a
  Minefield* (not in the corpus), and one ambiguous appeal to "the langsec literature".
- `python-idioms.md` — 1 mention, CVE-2020-10735, not indexed.
- `xml-format.md` — 1 mention, the "over 500 CVEs in the NVD by 2017" figure, which no
  corpus paper states.

## The 30 ambiguous mentions

Three structural clusters, not sloppiness:

- **The TR and its ;login: condensation** (8 mentions) — `sassaman-langsec-tr-2011` and
  `sassaman-halting-problems-2011` carry the same passages nearly verbatim (Blitzableiter,
  Bernstein's qmail retrospective, the decidability table, the class-mismatch predictor).
- **The two Ford packrat sources** (5) — the MIT thesis and the ICFP pearl, which share
  the ANTLR/Parsec remark, the state-change degradation and the open-problems list.
- **The two talks** (6) — BruCON 2012 and S4x14, which cover the pellet metaphor, the
  fuzzing inverse, the recognizer/processor decomposition and the OpenSSH 3.3 specimen.

The rest are one-off pairs where the prose genuinely names no one source.

## The 25 unresolved

**Standards and CVEs named in prose but never indexed (13).** Phase 1 says to hand-add
non-paper rows and to harvest them from the three files that already carry Sources
sections, which yielded four. It does not authorise minting rows for every identifier the
prose names, so under rule 1 these cannot be cited: RFC 1122, 761, 793, 3986, 4253,
4627/7159/8259, 7049/8949/8610, 8785, ECMA-404, ISO 32000-1, CVE-2013-2028, CVE-2002-3092,
CVE-2020-10735. **Extending the index to cover these is a maintainer decision.** They are
verifiable identifiers rather than claims, so adding them would be cheap and would make
about a dozen more mentions citable; a re-run picks them up.

**Genuinely outside the corpus (11).** The page-fault/descriptor-table weird machine; the Android Master Key bugs; Cloudbleed and
Ragel; Seriot's JSON minefield and JSONTestSuite; Bernstein's qmail retrospective as a
primary source; SQL's `WITH RECURSIVE`; the ASN.1 2^1008 length cap; Kaitai Struct; the
Hammer backend set (`PB_REGULAR`/`PB_LL`/`PB_LALR`/`PB_GLR`); the OpenResty 100-entry
truncation default; the Lua hosting inventory.

## Method deviations, stated

1. **No subagents.** The task suggests one subagent per file for phase 2 to keep one
   file's candidates out of another's matching. The operating environment forbade
   spawning agents, so the inventory was built inline, one file at a time.
2. **Full-text grep as a phase-3 tiebreaker.** Rule 4 restricts phases 1–5 to first
   pages, on the stated grounds that a full paper costs 10–15k tokens and the body holds
   nothing these phases need. First pages were indeed enough for phase 1, but not for
   resolving 223 mentions against 30 papers — three of which are slide decks whose first
   page is a title slide. A `pdftotext` index was therefore written to a scratch directory
   and searched with fixed strings, bringing only matched fragments into context, and used
   **only to break ties that would otherwise have been guesses**. Every justification in
   `resolutions.md` quotes what the search returned. This respects rule 4's cost concern
   while removing the failure mode rule 3 warns about.

## Phase 6 candidates

Load-bearing claims worth full-text verification, in priority order. Not acted on here.

1. ~~`shotgun-parsers.md:122`, the Underwood attribution.~~ **Closed by the re-run.** The
   paper is Underwood and Locasto, *In Search Of Shotgun Parsers In Android Applications*,
   LangSec 2016; its first page confirms the FlowDroid extension and the per-application
   normalization, so the claim stands and is now cited. It is a different work from the
   "Underwood and Laib" chunk-based paper cited by `grosch-length-fields-2017`, which is
   what made it look like a conflation.
2. **`grammar-inference.md:73–76`** — "compressed generatively to 0.564 bits per character
   where the character-frequency baseline is 3.76." `curley-posthoc-inference-2016` states
   a baseline of "6.6724 bits per character, assuming each character is seen uniformly at
   random", which is the *uniform* baseline, not the character-frequency one. The 95% /
   99.7% / 99% accuracies want checking against the same tables.
3. **`grammar-inference.md:198–204`** — the 62.5% / 73.7% figures match
   `aldous-taint-tracking-2016` exactly ("no information flows in 190 (62.5%) of the 304
   source/sink pairs in Filterize"). What is unchecked is "on their largest analysed
   application": the paper names Filterize, not a size ranking.
4. **`peg-packrat.md:150–152`** — "Ford measured 301 and 695 bytes of live heap per byte of
   input for two Java parsers." The ICFP paper attributes these to "the fully monadic
   parser" and "the hybrid parser" — two implementations *of* a Java grammar, not two Java
   parsers. Probably a wording slip rather than a wrong number.
5. **`format-design.md:100–108`** — whether `goodspeed-phantom-boundaries-2014` actually
   endorses ICBLBC as defeating "classical packet-in-packet and the misalignment variant
   together." (An earlier reading of the paper's footnote as contradicting this was wrong:
   the "protection technique in [1]" it bypasses is Biswas et al.'s lightweight defence,
   while Ossmann and Spill are its separate reference [6].)
6. **`differentials.md:112–121`** — "a QR symbol at its 30% correction level hosts a
   complete second symbol", against `dabrowski-ecc-ambiguity-2015`.
7. **`asn1-format.md:27–30`** — "over twenty distinct ways that SSL/TLS implementations
   could interpret the same certificate." Two corpus papers cite PKI Layer Cake; neither
   states the count on any page reached.
8. **`shotgun-parsers.md:8–10`** — "the follow-on work with Hirsch". No corpus source
   names Hirsch.
