# langsec-audit

A Claude Code skill that audits input-handling code as language recognition. It identifies
the input languages a codebase accepts, classifies them, locates the recognizer boundary,
and looks for shotgun parsers, parser differentials, and weird-machine surface, rather than
reviewing input handling as a search for isolated memory-safety defects.

The skill is read-only: it may read, glob, grep and run read-only shell commands, and it
produces its report in the transcript. It does not edit code.

## Layout

    SKILL.md              the workflow — scope, then seven steps, then the report
    references/           topic and format files, read on demand from the steps
    evals/evals.json      prompt-and-expectation pairs for regression-testing the skill
    tasks/                maintenance procedures, run by pointing Claude Code at them
    LICENSE

`SKILL.md` is loaded whenever the skill triggers; everything in `references/` is loaded only
when a step routes to it. Files there fall into three groups: topic files driving a step
(`shotgun-parsers.md`, `differentials.md`, `weird-machines.md`, `trust-chains.md`, and so
on), `<format>-format.md` for a specific wire or file format, and `<language>-idioms.md` for
the implementation language in front of you.

Reference files cite their sources in a `## Sources` section where the material comes from
identifiable published work. The convention is newer than the corpus, so older files still
cite informally in prose; `tasks/backfill-citations.md` is the procedure for closing that
gap against a directory of the source papers, and for re-running as the corpus grows.

Nothing in `tasks/` or `evals/` is loaded when the skill runs.

## Installing

Copy or symlink the directory into `~/.claude/skills/`:

    cp -r langsec-audit ~/.claude/skills/

## Evals

`evals/evals.json` holds prompts paired with what a good response covers. They are
prompt-only: the file paths some prompts mention are illustrative, and the `files` arrays are
empty, so the evals test framing and coverage rather than findings against fixtures.

## Licence

2-clause BSD; see `LICENSE`.
