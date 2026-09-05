# Task: ingest new papers into the skill

A procedure for Claude Code. Given a directory of PDFs outside the repository, it copies in
the ones the repository does not already have, reads them, decides where their material
belongs, and edits the skill accordingly.

Run it as: *"Read `langsec-audit/tasks/ingest-papers.md` and carry it out. New papers are in
`<path>`."*

## Repository layout

    langsec-papers/       the corpus: PDFs, MANIFEST.tsv, notes/
    langsec-audit/        the skill tree — SKILL.md, references/, evals/, tasks/
    bibliography/         index.tsv and mentions.md, shared with backfill-citations.md

Paths below are relative to the repository root. Work on a branch, commit per file touched,
and stop at each **REVIEW** gate.

## The bar for using anything

A paper earns space in the skill when it changes what an auditor would *do* — a question to
ask, a thing to grep for, a measurement to take, a recommendation to make, or a calibration
that stops a bad finding. Papers that are excellent but do not change any audit action are
recorded in the notes and cited nowhere. Erring toward inclusion is the failure mode here:
the skill's value is that a reference file is worth loading, and padding degrades every audit
that loads it.

## Phase 1 — copy in what is new

Deduplicate by content, not by filename. For each PDF in the source directory compute a
SHA-256 and compare against `langsec-papers/MANIFEST.tsv` (columns: `hash / filename /
added / id`). Then:

- **Unknown hash** → copy into `langsec-papers/`, append a manifest row.
- **Known hash, different filename** → do not copy; note it.
- **Unknown hash, existing filename** → copy under a disambiguated name; both stay. Do not
  overwrite or delete anything already in the corpus, ever.

Name new files in the corpus convention — `FirstAuthor_VenueYY.pdf` — derived from the first
page, not from the incoming filename.

Then extract first pages (`pdftotext -f 1 -l 1`) and append rows to `bibliography/index.tsv`
in the format `tasks/backfill-citations.md` phase 1 defines. The index is the single source
of bibliographic truth for both tasks.

**REVIEW.** Present what was copied, what was skipped as a duplicate, and the new index rows.

## Phase 2 — read and take notes, one subagent per paper

Read the full paper. Write `langsec-papers/notes/<id>.md` under this template:

    # <id>
    ## What it is           one paragraph: problem, method, scope
    ## Claims and figures    each result worth citing, with the section it is in
    ## Generalizes           what holds beyond this paper's format or domain
    ## Specific              what is true only of this format and does not transfer
    ## Audit actions         things an auditor could check, grep, measure, or recommend
    ## Rules                 which of the skill's three rules the material bears on
    ## Limits                what the paper does NOT support: scope, exclusions, base rates
    ## Existing coverage     which references/*.md already cover this, from grepping the tree

The **Generalizes / Specific** split is the whole point of this phase and determines phase 3.
The **Limits** section is what keeps a recommendation honest later: a verified parser
verified a subset, a corpus study measured one population, a detection signal has a base
rate. Any of those that the notes omit will be overstated in the prose.

The notes are the durable artifact. Later runs read them instead of re-reading the papers,
so write them for a reader who does not have the PDF open.

**REVIEW.**

## Phase 3 — decide where it goes, before writing anything

Produce a written placement plan and get it reviewed. The rules:

- **Synthesize upward.** Material that applies across formats goes in a topic file, even when
  it was learned from one format. A format file should contain only what is true of that
  format. When something generic is discovered inside format-specific material, extract it —
  creating a topic file if there is enough for one — and leave the format file pointing at it.
- **Prefer editing an existing file.** A new file is justified only when the material fits no
  existing file's thesis, there is enough of it to stand alone, and a step in `SKILL.md` or an
  existing reference file will route to it. A file nothing routes to is never read.
- **Say it once.** Where a passage would duplicate another file, the general treatment stays
  in the topic file and the specific file gets a one-line pointer.
- **Watch the size bands.** Format and idiom files run roughly 6–9KB; the three files for
  formats that are themselves large — `asn1-format.md`, `lua-idioms.md`, `pdf-format.md` —
  run 11–16KB. Topic files run 16–25KB. A format file above its band usually means generic
  material is trapped in it; a topic file above its band usually means it holds two theses
  and wants splitting, which is how `second-parsers.md` came out of `differentials.md`.
  These bands were widened after the September 2025 ingest took the corpus from 31 papers to
  233: the earlier 10–16KB topic band described a tree carrying an eighth of the material,
  and a compression pass over the five largest files recovered 820 bytes, which established
  that the overage is material rather than loose prose. Do not treat the band as a budget to
  trim toward by rewording.
- **New format file** → add the format to the list in `SKILL.md` Step 2, and consider whether
  the frontmatter `description` should name it so the skill triggers on that format at all.

The plan lists, per note: target file, section, whether it is an edit or an insert, what the
routing change is, and what it displaces if anything.

**REVIEW.** This is the gate that matters most; a bad placement is expensive to undo later.

## Phase 4 — write

House style, which the corpus follows and a reader will notice the absence of:

- Dense prose in the second person, addressed to the auditor. Bullets only for genuinely
  enumerable checks, never as a substitute for an argument.
- Every section ends in something checkable — a question to ask of the code, a grep, a
  measurement, a recommendation.
- Frame findings as structural facts and tie them to the three rules, rather than as isolated
  defects.
- State the honest cost of every recommendation. The corpus does this consistently and it is
  why the recommendations are usable.
- Cross-reference other files by filename in backticks. Do not restate what they say.
- Attribute in prose where a result is someone's ("Tullsen, Harris and Wyatt's staging"), and
  add a `## Sources` entry in the format `tasks/backfill-citations.md` phase 4 defines.
- No hedging, no throat-clearing, no "it is important to note". Wrap at 90 columns.

Do not let one paper's vocabulary colonize a file: the skill's terms are the skill's, and a
paper's coinage is adopted only when it names something the corpus could not already say.

Commit per file.

## Phase 5 — consistency check

Mechanical, and all of it should pass before the report:

- every `` `something.md` `` mentioned anywhere resolves to a file in `references/`;
- every file in `references/` is reachable from `SKILL.md`, directly or through another file;
- `SKILL.md` Step 2's format list and Step 7's language list match what exists;
- line widths within the corpus norm;
- `evals/evals.json` parses.

## Phase 6 — evals

Add one or two evals per genuinely new capability, in the existing style: a casual developer
prompt that does not name the concept, and an `expected_output` listing the moves a good
answer makes. An eval that only restates an existing one is worse than none — check the
existing set first. Then re-validate the JSON.

## Phase 7 — report

Per paper: what was taken, where it landed, and what was deliberately left out and why.
Then: new files with their routes, files that grew past their size band, evals added, and any
placement questions that phase 3 could not settle alone.

## Re-running

Idempotent by design. The manifest prevents re-copying, the notes prevent re-reading, and a
paper already ingested contributes nothing new unless its note is edited. Adding papers later
means running phases 1–7 on the new ones only.
