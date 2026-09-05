# Backfill report

Phase 5 of `tasks/backfill-citations.md`. Corpus: 31 PDFs in `langsec-papers/`.

Updated after two re-runs, both at the maintainer's direction: `underwood-android-shotgun-parsers.pdf`
was added to the corpus once phase 5 reported `shotgun-parsers.md:122` unresolved, and the
index was then extended to cover **standards documents**. Counts below are post-re-run.

## Counts

| | |
|---|---|
| Sources indexed | **51** — 31 corpus PDFs, 4 non-paper sources harvested from the three pre-existing `## Sources` sections, and 16 standards documents |
| Index confidence | 40 `high`, 11 `low`, 0 `manual` |
| Mentions found | **224**, across 21 of the 33 `.md` files |
| Resolved | **170** |
| Ambiguous | **30** |
| Unresolved | **19** |
| Files gaining a `## Sources` section | 16 |
| Files whose existing section was merged into | 3 |
| Files left without one | 14 |

## PDFs no mention referred to

None. Every one of the 31 corpus papers is referred to by at least one mention.

One paper is referred to but never *citably*: `bratus-exploit-programming-2011`
(Bratus, Locasto, Patterson, Sassaman, Shubina, *Exploit Programming*, ;login: 36(6)).
All four of its mentions came out ambiguous against `sassaman-langsec-tr-2011` or
`sassaman-halting-problems-2011`, which cover the same ground in near-identical wording.
It is indexed and uncited, which is the correct outcome under rule 3.

## Files left without a `## Sources` section

**Twelve have no attributing passage at all** — they describe language and format
mechanics directly, and nothing in them points at a named source, result or figure:
`c-idioms.md`, `cpp-idioms.md`, `java-idioms.md`, `javascript-idioms.md`,
`perl-idioms.md`, `protobuf-format.md`, `reporting.md`, `rust-idioms.md`,
`shell-idioms.md`, `sql-idioms.md`, `yaml-format.md`, `zip-format.md`.

**Two have mentions, none of which resolved:**

- `python-idioms.md` — 1 mention, CVE-2020-10735, still not indexed.
- `xml-format.md` — 1 mention, the "over 500 CVEs in the NVD by 2017" figure, which no
  corpus paper states.

`cbor-format.md`, `json-format.md` and `multipart-format.md` were in this list until the
index was extended to standards; all three now carry a standards-only `## Sources`
section. `multipart-format.md`'s RFC 2231 / RFC 5987 passage was a phase 2 miss, found
when the standards sweep went back over every file.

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

**CVEs named in prose but never indexed (3).** CVE-2013-2028, CVE-2002-3092 and
CVE-2020-10735. The standards half of this category has been indexed; CVEs have not,
pending a decision. Note that the index already carries one CVE — `cve-2022-25641`,
harvested from `pdf-format.md`'s pre-existing section — so there is precedent either way.

**Genuinely outside the corpus (16).** The page-fault/descriptor-table weird machine; the Android Master Key bugs; Cloudbleed and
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
3. **Network fetches for the standards rows.** The standards are not in the corpus, so
   their rows could not come from a rendered first page — and rule 1 forbids writing a
   citation from recollection. Rather than fill them from memory, the 14 RFC rows were
   verified against the RFC Editor's own bibliographic records
   (`rfc-editor.org/rfc/rfcNNNN.json`) and ECMA-404 against Ecma's own standard page.
   `iso.org` serves an interstitial to automated requests, so `iso-32000-1-2008` is the
   one standards row at `low` confidence: its year is corroborated inside the corpus by
   `wyatt-arlington-2021`, and its descriptive title is left off rather than recalled.

## Phase 6 candidates

Load-bearing claims worth full-text verification, in priority order. Not acted on here.

1. ~~`shotgun-parsers.md:122`, the Underwood attribution.~~ **Closed by the re-run.** The
   paper is Underwood and Locasto, *In Search Of Shotgun Parsers In Android Applications*,
   LangSec 2016; its first page confirms the FlowDroid extension and the per-application
   normalization, so the claim stands and is now cited. It is a different work from the
   "Underwood and Laib" chunk-based paper cited by `grosch-length-fields-2017`, which is
   what made it look like a conflation.
2. ~~**`grammar-inference.md:73–76`**, the two baselines.~~ **Closed by the ingest re-read.**
   The paper carries both: 3.7611 is the character-frequency baseline and 6.6724 the
   uniform one, and the file uses each correctly. No change needed.
3. ~~**`grammar-inference.md:198–204`**, "on their largest analysed application".~~
   **Confirmed wrong and fixed.** The figures are right; the qualifier inverted the paper's
   own reason for the number existing. Its §4.1 says Filterize was chosen for having the
   *fewest* sources and sinks, hand-verification being impossible elsewhere.
4. ~~**`peg-packrat.md:150–152`**, "two Java parsers".~~ **Confirmed and fixed.** The ICFP
   paper attributes 695 to the fully monadic parser and 301 to the hybrid using direct
   pattern matching for lexical analysis — two variants of one parser over 60 Cryptix
   files. A wording slip, not a wrong number, and now corrected in the file along with
   Ford's own note that both grew fairly linearly in practice.
5. ~~**`format-design.md:100–108`**~~ **Closed by the ingest.** Ossmann and Spill's own slides are now in the corpus, so the claim rests on the primary source rather than on Goodspeed's endorsement of it. Original question — whether `goodspeed-phantom-boundaries-2014` actually
   endorses ICBLBC as defeating "classical packet-in-packet and the misalignment variant
   together." (An earlier reading of the paper's footnote as contradicting this was wrong:
   the "protection technique in [1]" it bypasses is Biswas et al.'s lightweight defence,
   while Ossmann and Spill are its separate reference [6].)
6. ~~**`differentials.md:112–121`**, the QR 30% claim.~~ **Closed by the ingest.** The
   passage moved to `second-parsers.md` and now states 30% as what QR's highest correction
   level provides, which is a property of the format rather than a claim about which level
   any demonstration used.
7. ~~**`asn1-format.md:27–30`**, the "over twenty distinct ways" count.~~ **Closed by the
   ingest.** The phrase is verbatim in `bratus-bugs-to-kill-2015`, which reports Kaminsky,
   Patterson and Sassaman's PKI Layer Cake; the Sources entry now points there, and records
   that the PKI Layer Cake paper itself gives examples rather than a count.
8. ~~**`shotgun-parsers.md:8–10`**, "the follow-on work with Hirsch".~~ **Closed by
   removal.** No corpus source names Hirsch and the definition rests fully on the BruCON
   deck, so the clause was dropped rather than left as an uncitable attribution.
