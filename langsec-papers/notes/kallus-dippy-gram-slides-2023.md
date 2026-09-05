# kallus-dippy-gram-slides-2023

Slide deck for the same work as [[kallus-dippy-gram-2023]]; see `kallus-dippy-gram-2023.md`.
Read for phase 2 and found to add four things beyond the paper: per-package bug and bounty
counts that disagree with the paper's; a bad-IPv6-hostname differential
(`http://[::1]example.com`, where CPython returns host `::1` and everything else rejects);
the configurable output comparators and the minimization-based deduplication scheme, which
are the machinery that makes a differential fuzzer's output triageable; and the authors'
stated intent to propose deprecating CPython's URL parser as a shotgun parser rather than
patch it further. That substance is folded into the main note.
