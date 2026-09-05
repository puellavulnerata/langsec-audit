# Ingest report

Phase 7 of `tasks/ingest-papers.md`. Run September 2025, against the complete IEEE LangSec
workshop archive supplied in `$HOME/langsec-papers-incoming/`.

## What came in

| | |
|---|---|
| Corpus before | 31 files |
| Corpus after | **233** — 227 PDF, 4 PPTX, 2 TXT |
| New files copied | 202 |
| Notes written | **233** — 179 full, 54 companion stubs |
| Bibliography rows | 253 (233 corpus + 20 standards documents, marked `-`) |
| Reference files | 32 → **35** |
| Evals | 12 → **15** |
| Deliberately not ingested | 32 videos, 1.97 GB (`langsec-papers/NOT-INGESTED.md`) |

The source tree was not modified. All 254 files in it were SHA-256 hashed before and after
the copy and the lists diffed.

## Method deviations, stated

**Filenames.** The task file asks for `FirstAuthor_VenueYY.pdf`. The archive's own paths
were preserved instead — `spw16/papers/curley-posthoc-inference.pdf`, not
`Curley_SPW16.pdf` — because the repo's own recent commits had just restructured
`langsec-papers/` to mirror the upstream tree, and renaming would have undone that. The
manifest and the bibliography both carry corpus-relative paths as a result.

**Dedup is by content hash**, not by filename, so the same paper appearing under two names
in the archive was copied once.

**The videos are not in the manifest.** They are in `NOT-INGESTED.md` instead. The
manifest is the dedup index; a row there would assert a file the repo does not have, and a
later re-run would read it as already ingested.

## What was written

Three new reference files, each because the material had one thesis and no existing home:

- **`unparsing.md`** — the output side of the boundary, built on Poll's
  processing/forwarding split, Hermerschmidt's context-is-a-grammar-token result, Bieschke
  on keyword-substring closure, and Alata's intent-security theorem. Routed from SKILL.md
  steps 1 and 7; `format-design.md`, `sql-idioms.md` and `shell-idioms.md` point at it.
- **`verified-parsers.md`** — "verified" names a perimeter that moves, over nine sources.
  Took the scoped-claim material out of `parser-combinators.md`. Routed from step 3.
- **`second-parsers.md`** — split out of `differentials.md`, which had grown to hold two
  theses: the catalogue of where differentials hide, and components that are parsers
  without looking like parsers. Verified as a pure move — the word multiset across the
  pair is identical to the original but for 193 words of new framing. Routed from step 5,
  which had already named the seam.

Nineteen existing files gained material. The largest additions went to `format-design.md`,
`grammar-inference.md`, `weird-machines.md`, `trust-chains.md` and `session-languages.md`.

Two scope statements were added to SKILL.md — model output as an attacker-influenced byte
source, and the limits of source review against a physical adversary — and the frontmatter
`description` was later extended to trigger on parsing model or tool-call output, with
relaying explicitly scoped out.

## Files past their size band

All of them, and the band was wrong rather than the files. The task file's 10–16KB topic
band described a tree carrying 31 papers. A compression pass over the five largest files
recovered 820 bytes, 0.5–4% per section and falling, which established that the overage is
material rather than loose prose. The bands were rewritten to the measured ranges: 6–9KB
format and idiom files, 11–16KB for the three large-format files, 16–26KB topic files.

The one file that genuinely wanted splitting was split. No other topic file was found to
hold two theses.

## The claim-verification pass

Reading the 31 already-cited papers in full — requested mid-run, and not part of the
ingest procedure — produced `claim-verification.md`: **107 findings against prose the
skill had already shipped**, including three claims that contradicted their source, one
mathematical error, two internal contradictions, and a misattribution on the skill's
signature passage. This was the highest-value output of the run and it came from a step
the task file does not ask for. **A future ingest should read the already-cited papers
too, not only the new ones.**

All 107 are now closed. The last nine were found by a second pass that checked each
finding against the passage as it currently stands rather than against a commit message —
a check worth repeating, because commit messages overstated what had been fixed and the
`differentials.md` split had silently carried four findings into other files.

## Open questions phase 3 could not settle

None outstanding. The two carried to the maintainer were both decided:

- Whether the frontmatter should name LLM-shaped codebases — **yes**, phrased to name the
  parse rather than the model, so the trigger is the trust boundary.
- Whether to accept the size overage — **yes**, bands widened to match the corpus.

One scope omission is knowingly left: Bogk section 4 names four further reference-cycle
sources beyond the three `context-sensitivity.md` records. "The three *cheapest* cycles"
is judged to carry the partiality adequately.

## Re-running

Idempotent as designed. The manifest prevented re-copying, the notes prevent re-reading.
Two things a re-run should know: `NOT-INGESTED.md` is deliberately outside the manifest,
and cross-references in this tree name *sections*, not just files — a split or a rename
must check them, since two went stale when `second-parsers.md` was created and were not
caught until a later pass.