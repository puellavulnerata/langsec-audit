# patterson-state-of-hammer-2015

## What it is

Five slides by Meredith Patterson (Upstanding Hackers) giving a status report on the
Hammer parser-combinator library at LangSec 2015: what shipped since the last report, what
it was being pointed at, teaching material, and what was next. There is no argument and no
result; it is a project update, and the 2016 successor deck `hallberg-hammer-ics-2016` —
already mined into `parser-combinators.md` and `peg-packrat.md` — supersedes most of it.

## Claims and figures

- All backends complete: packrat, GLR, LALR, LL(k), regex.
- New combinators: `h_endianness`, `h_aligned`, `h_put_value` and `h_get_value`,
  `h_permutation`, and `h_bind` — the last annotated "(continuations!)". Plus generating
  functions, described as enumerative combinatorics.
- Grammars written: network protocols (pcap, Ethernet/IP), and DNP3, under the slogan "if
  you must eat an elephant, make it a big one", with "long-range data dependencies" named
  as what made DNP3 hard.
- "Tie knots!" — connecting formal grammars and algebraic topology, pointing at Hirsch,
  Patterson, Sandberg and Vejdemo-Johansson, "More ties than we thought", PeerJ CS, May
  2015, listed later under attack surface quantification and exploration.
- Teaching material: a 13-part Hammer Primer series at
  github.com/sergeybratus/HammerPrimer.
- Next: ALL* as the default backend, bindings for Lua, Haskell and Rust,
  profiling/optimisation, and a testing framework for protocol grammars.

## Generalizes

One thing, and it is a one-line extension of a caveat the corpus already states.
`peg-packrat.md` treats Hammer's choice of backends as a classification oracle — if the
grammar compiles under `PB_REGULAR` the format is regular by construction — and then warns
that `h_attr_bool` hangs an arbitrary predicate off a parser, invisible to the backends,
so a grammar that compiles under `PB_LALR` tells you its combinator structure is LALR and
nothing about the predicates. `h_put_value`/`h_get_value` and `h_bind` are the same escape
hatch by two other routes: the first stores a value during a parse and reads it back
later, which is precisely the cross-element dependency that puts a format above
context-free, and the second is monadic sequencing, where the rest of the grammar is a
function of what was just parsed. A grammar using either has data dependencies the backend
classification does not see. The audit instruction is the file's existing one, with three
more names attached: count them, read them, and treat each as syntax that escaped the
grammar.

The DNP3 line — "long-range data dependencies" as what made it hard — is the same
complexity -shifting finding the 2016 deck states properly and `parser-combinators.md`
already carries.

## Specific

Everything else: the release status, the primer, the roadmap, and the library's binding
list, all of it about Hammer at one moment in 2015 and superseded.

## Audit actions

- When auditing a Hammer grammar and using backend compilation as a classification oracle,
  grep for `h_attr_bool`, `h_put_value`, `h_get_value` and `h_bind` before believing the
  answer. Each carries structure the backend did not check.
- `h_put_value`/`h_get_value` pairs are the greppable signature of a cross-element
  dependency in a grammar that otherwise looks context-free — useful in Step 2 as evidence
  for the classification rather than against it.

## Rules

Rule 1, and only through the oracle: a grammar whose declared class is contradicted by its
predicates and value-passing gives a classification that understates the recognizer's
power.

## Limits

- A five-slide status report. Nothing is measured, nothing is evaluated, and no claim is
  supported by anything but the speaker's report of the project state.
- The roadmap items (ALL* default, more bindings, testing framework) are plans as of May
  2015 and should not be cited as facts about Hammer today.
- The combinator names are given without semantics; the reading of
  `h_put_value`/`h_get_value` and `h_bind` above is the obvious one for combinator
  libraries, and the deck does not document them. Verify against Hammer's own
  documentation before putting it in a report.
- The algebraic-topology thread is a pointer to a separate paper and is not developed
  here.

## Existing coverage

Heavily covered by the successor. `peg-packrat.md` has the
backend-as-classification-oracle section with the full backend list, the bit-orientation
point, `h_length_value` as the counting automaton off the shelf, and the `h_attr_bool`
caveat this note extends; `parser-combinators.md` has "start with a grammar, stay with a
grammar", the DNP3 complexity-shifting finding and its four named obstacles, the
per-block-size link-layer construction, and the fuzzing results;
`grammar-classification.md` cites the 2016 deck for Hammer as a vehicle built for writing
the grammar down. All three source the 2016 deck, not this one. Grep finds no mention
anywhere of `h_put_value`, `h_get_value`, `h_bind`, `h_permutation`, `h_endianness` or
`h_aligned`.

**Verdict: clears the bar for one sentence** — extending the existing `h_attr_bool` caveat
in `peg-packrat.md` to name the value-passing and binding combinators — and for nothing
else.
