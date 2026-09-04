# Writing the report

Read this before writing anything up, and skim it at the start of a long audit so the
findings get framed correctly the first time. It holds the output structure and the rules
for what belongs in it.

## Structure

```
# LANGSEC audit: <target>

## Scope
What was examined, what was not, and what was assumed.

## Input language inventory
| Input | Entry point | Specification | Language class | Recognizer class |

## Recognizer boundary
Where it is, or that there isn't one. Note any streaming that the format doesn't permit.

## Session language
Where the state machine lives, or that it doesn't exist. Omit this section only when
the input is a single artifact with no history.

## Findings
### F1: <title>   [structural | session | differential | weird-machine | implementation]
- Rule violated: minimal power / full recognition before processing / composition agreement
- Location:
- Reachable input: the byte string, or the message sequence, that gets there
- Consequence: what an attacker gets, computes, or makes two parties disagree about
- Structural fix: what removes the class
- Local fix: what stops this instance

## Checked and found sound
## Open questions
```

The "checked and found sound" section is not filler. Without it a reader cannot tell the
difference between a clean subsystem and one nobody looked at. It is also an *absence*
claim, so say what backs it — see the approximation-direction section of
`grammar-inference.md` for which tools can support one and which cannot.

## Calibration

- Anchor every finding to a concrete input. If you cannot describe the byte string that
  reaches the code, it is a hypothesis; put it under Open questions and label it.
- Prefer one structural finding to five instances of it. List the instances underneath
  the structural finding, not as peers of it.
- Skip generic hygiene — naming, missing `const`, formatting. It dilutes the findings
  that matter and other reviews already cover it.
- Say when an effort cannot succeed. If the format's class puts full recognition beyond
  what any implementation can decide, hardening that parser is spending against an
  undecidable problem. Naming that is part of the job; the recommendation is then to
  weaken the format or to recognize a defined subset, and the report should say which.
  Do not overshoot in the other direction: a class is a worst case, and some
  context-sensitive formats — length-prefixed ones especially — are cheap to recognize.
- Separate what the specification permits from what this implementation accepts. Both
  directions are findings: accepting more than the spec is attack surface; accepting
  less is an interoperability bug that becomes a differential the day someone fixes it.
- Record which property a verification claim covers and over what abstraction. "Verified,"
  "memory-safe," "generated from a grammar" and "provably linear" each close one question
  and leave the others open; `weird-machines.md` has the argument and
  `peg-packrat.md` the specific case of linear time versus decidable agreement.
