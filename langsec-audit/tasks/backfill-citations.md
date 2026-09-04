# Task: backfill citations from a corpus of papers

A procedure for Claude Code, run against this skill tree plus a directory of source PDFs. It
recovers bibliographic data from the papers, resolves the informal prose mentions in
`references/*.md` against them, and adds `## Sources` sections in the established format.

Run it as: *"Read `tasks/backfill-citations.md` and carry it out. Papers are in `<path>`."*

## Inputs and preconditions

- A directory of PDFs. Nothing is assumed about filenames.
- This tree, committed and clean. Work on a branch; commit per reference file so every patch
  is a reviewable diff.
- `pdftotext` (poppler-utils) required; `pdfinfo` and `exiftool` optional.

## Rules that hold for the whole task

1. **Never write a citation that is not backed by a row in the index built in phase 1.** Not
   from your own knowledge of the literature, not from a DOI you remember, not from what a
   title implies. A paper that is not in the corpus does not get cited.
2. **Do not modify any prose claim.** This task adds `## Sources` sections and nothing else.
   If a claim looks wrong, record it for phase 6; do not fix it here.
3. **Unresolved is a valid, expected outcome.** Report it. Do not resolve a mention by
   picking the nearest plausible paper.
4. **Do not read whole PDFs in phases 1–5.** First pages only. A full paper is 10–15k tokens
   and there is nothing in the body that these phases need.
5. Stop at each gate marked **REVIEW** and present results before continuing.

## Phase 1 — build the index

For each PDF, extract the first page as text (`pdftotext -f 1 -l 1 <file> -`) and read
authors, title, affiliations, venue and year off it. Cross-check against embedded metadata
(`pdfinfo`, or `exiftool -Title -Author`) but **treat the rendered first page as
authoritative** — embedded `/Title` is wrong often enough to be a hint only, frequently
carrying template boilerplate or the filename of a draft.

Write `bibliography/index.tsv`, one row per source:

    id / filename / authors / title / venue / year / confidence / notes

`id` is a short slug you assign (`tullsen-trust-chain-2022`). `confidence` is `high` where
the first page states all fields, `low` where anything was inferred from context, filename,
or a running header. Where a PDF has no extractable text, mark it `manual` with empty fields
rather than guessing; do not OCR.

Then append rows by hand for sources that are not papers — standards, CVEs, repositories,
talks, tools — with `filename` set to `-`. The three files that already carry `## Sources`
sections cite several of these; harvest them from there.

**REVIEW.** Present the index. Wrong rows here propagate into every later phase.

## Phase 2 — inventory the mentions

Work one file at a time, ideally one subagent per file so that one file's candidates cannot
leak into another's matching. For each `references/*.md` and `SKILL.md`, list every passage
that attributes something to outside work: named researchers, named projects and tools, named
results, specific figures, CVE identifiers, standards, and constructions like "the DNP3 work"
or "the Hammer/DNP3 slogan" that clearly point at a source without naming it.

Output `bibliography/mentions.md`, grouped by file: line number, a fragment short enough to
locate the passage, and what kind of thing is being attributed (a result, a figure, a tool, a
design).

**REVIEW.**

## Phase 3 — resolve

For each mention, produce exactly one of:

- **resolved** — the index `id` it refers to, plus a one-line justification tying the
  mention's specifics to the paper's first page;
- **ambiguous** — two or more candidate ids, listed;
- **unresolved** — no candidate in the index.

Ambiguous and unresolved are outcomes, not failures. Do not break ties by preference,
recency, or fame.

**REVIEW.** Everything ambiguous or unresolved is a decision for the maintainer.

## Phase 4 — patch

For each reference file with at least one resolved mention, append a `## Sources` section at
the end. Use `references/pdf-format.md`, `references/trust-chains.md` and
`references/filters-and-detectors.md` as the format template. Entry shape:

    - A. Author, B. Author. Title. Venue Year — what this file draws from it.

The trailing clause names what the file *uses*, taken from the mention, not a summary of the
paper. Repositories and standards appear as bare identifiers
(`github.com/pdf-association/arlington-pdf-model`, `ISO 32000-2:2020`, `CVE-2022-25641`).
Wrap at 90 columns to match the corpus. Order entries by how much the file leans on them.

Files whose material is not drawn from identifiable outside work get no `## Sources` section.
Do not manufacture one.

Where a file already has a `## Sources` section, merge into it rather than appending a second.
Commit per file, with a message naming the mentions resolved.

## Phase 5 — report

A short summary: sources indexed, mentions found, resolved, ambiguous, unresolved; PDFs in
the corpus that no mention referred to; files left without a `## Sources` section and why.

## Phase 6 — claim verification (separate, optional, expensive)

Only on request, and only for load-bearing claims: passages carrying numbers, attributing a
specific result to specific people, or supporting a recommendation the file makes. One
subagent per paper, reading the full text.

For each selected claim, return: **supported**, **overstated**, **misattributed**, or **not
found in this source**, with the section or page the judgment rests on. Where a claim is
overstated, propose replacement wording as a diff — do not apply it. Claims sharpened across
several editing passes into something the source does not support are the specific thing this
phase exists to catch, and the correct output is a proposal for the maintainer, never a silent
edit.

## Re-running

The task is repeatable as the corpus grows. Phase 1 appends rows for PDFs not already
indexed; phases 2–4 skip mentions already resolved and cited, and pick up new prose. The
index and the mention inventory are the durable artifacts — keep them in the tree.
