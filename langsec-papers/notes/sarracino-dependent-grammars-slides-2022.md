# sarracino-dependent-grammars-slides-2022

Slide deck for the same work as [[sarracino-dependent-grammars-2022]]; see
`sarracino-dependent-grammars-2022.md`. Read for phase 2 and found to add nothing of
substance beyond the paper — the motivating example, the syntax, the bind semantics, the
derivative walkthrough on `"xy"`, the netstring case study and the Coq-is-too-slow
admission are all in the paper at greater length. One caution rather than an addition: the
deck's opening slides label a parser "in which the value of parsed data influences the
future parsing action" a **shotgun parser** and equate that with dependent parsing,
crediting a Meredith Patterson slide on MPEG CVEs. That is not the corpus's use of the
term — in `shotgun-parsers.md` a shotgun parser is validation smeared across processing
code, not a recognizer with a data dependency — so do not import the deck's phrasing.
