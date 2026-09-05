# tullsen-optiml-xrp-slides-2024

Slide deck for the same work as [[tullsen-optiml-xrp-2024]]; see
`tullsen-optiml-xrp-2024.md`. Read for phase 2 and found to add four things beyond the
paper, all folded into the main note: the multi-entry-point parser drawn as a server whose
client calls an API, with "Safe? All sequences of calls?" asked of it (slide 10); four
observationally equivalent interpretations of one Optim(l) module — lazy, no-caching,
tracing and profiling — with equivalence defined over API calls only and explicitly not over
side effects or cost (slides 33–34); a `dom_lax`/`dom_validated` pair generated from one
specification, and the vision of one codebase yielding either a lazy tool or a full
validator (slides 28–30); and backup slides 41–43 restating the parser-versus-validator
distinction and the "cloud" of non-conforming input each tool accepts.
