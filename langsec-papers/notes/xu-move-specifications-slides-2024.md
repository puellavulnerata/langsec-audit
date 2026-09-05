# xu-move-specifications-slides-2024

Slide deck for the same work as [[xu-move-specifications-2024]]; see
`xu-move-specifications-2024.md`. Read for phase 2 and found to add one thing beyond the
paper: slide 26 reports that DPN's engineers "try to avoid" global invariants in practice,
"perhaps because they are too abstract (too powerful)" — so the specification form that
carries the most assurance is the one developers most often omit, which is the base rate to
expect when an audit asks for the transition half of a state machine. The deck otherwise
covers the same material, drops the `add1`/`vector::pop` completeness gap entirely, and
renders §5.2's CFSM picture as a diagram: each slice `G[(*, address)]` is an FSM whose
states the state invariants define, and the synchronized updates between FSMs are what the
transition invariants define.
