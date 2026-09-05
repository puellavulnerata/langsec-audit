# alata-junid-slides-2026

Slide deck for the same work as [[alata-junid-2026]]; see `alata-junid-2026.md`. Read for
phase 2 and found to add three things the paper does not: an SMTP running example in place
of the paper's SQL one, in which the blank inside `MAIL FROM:<□>` admits a completion that
injects an entire additional `RCPT TO:` command; the explicit claim that injection is one
problem across interpreted languages, formats and protocols rather than a SQL phenomenon;
and the correctness result restated as two security properties — if an injection exists
the generated grammar generates it, and if the grammar generates a string that string is a
valid injection — with proof of absence named as an intended use. All three are folded
into the main note.
