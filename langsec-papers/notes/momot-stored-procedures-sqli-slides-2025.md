# momot-stored-procedures-sqli-slides-2025

Slide deck for the same work as [[momot-stored-procedures-sqli-2025]]; see
`momot-stored-procedures-sqli-2025.md`. Read for phase 2 and found to add one thing the
paper does not: a second worked procedure in which the row to update is looked up from the
JWT's subject via `checkUser(jwt)` and the identity column is deliberately omitted from
the copied fields, so the caller cannot reassign their own id — the deck's note that "the
record to access is inferred from the JWT" is the design point, and it is folded into the
main note under Generalizes.
