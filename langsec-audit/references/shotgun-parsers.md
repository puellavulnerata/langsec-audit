# Shotgun parsers

Read this during Step 3. "Shotgun parser" is Rule 2 stated from the code's side rather
than the input's: full recognition before processing says *when* the accept/reject
decision must complete; shotgun parsing describes what a codebase looks like when it
doesn't. Same finding, two framings — use whichever the reader will act on.

The definition, from Bratus and Patterson's BruCON 2012 talk and the follow-on work with
Hirsch: input data checking and handling interspersed with processing logic. They call it
the deadliest of the patterns.

## The metaphor is load-bearing

The image, from Highfill, Bratus and Patterson's ICS talk, is a shotgun's spread. Checks
are pellets, scattered across the program. Have a dense enough collection of them and you
will hit most things — but the attacker only has to find one gap. That asymmetry is the
whole argument, and it explains why adding more checks feels like progress and isn't:
tightening a spread is not the same as aiming.

It also explains what fuzzing is doing. A fuzzer finds the white space between the pellet
marks; it is a semi-random inverse of defining the valid input language. Two consequences
worth putting in a report:

- A codebase where fuzzing keeps producing new findings in the same subsystem is
  producing evidence of a shotgun parser, not evidence that the fuzzer is good. Say so,
  and stop treating each finding as a separate defect.
- A correct recognizer is what makes fuzzing unproductive, because there is no white
  space left to find. That is the argument to make when someone proposes more fuzzing as
  the remediation.

## The decomposition to measure against

    input → RECOGNIZER → (contract) → PROCESSOR

The recognizer handles untrusted input and enforces the expectations all subsequent code
depends on. Paranoia there is appropriate; it is the job. The processor gets the work
done and is permitted to be less paranoid, because the contract holds.

The contract is what goes missing. When it is implicit — a convention, a comment, a
habit — the processor cannot rely on it, so it either re-checks (defensively,
inconsistently) or doesn't (the vulnerability). Ask of any codebase: what is the
contract, where is it written, and what type expresses it? "The recognizer guarantees X"
with no artifact naming X is a shotgun parser with good intentions.

The test when recommending a refactor: after extracting a recognizer you should be able
to *delete* the downstream checks. If they can't be deleted, the contract isn't real yet.

## Symptoms

- Validation predicates inside handler and processing functions rather than in one place.
- Default or fallback values substituted mid-processing when a field looks wrong. Most
  often mistaken for robustness. A fallback is a silent acceptance: it enlarges the
  accepted language, and the enlargement is written down nowhere.
- The same property checked in several places — nobody trusts the contract — or in none,
  because everybody assumed someone else did.
- The same field re-read from the raw buffer downstream instead of from a parsed
  structure. Re-reading means the parsed structure isn't authoritative, so it isn't the
  contract.
- A check that exists but runs too late. OpenSSH 3.3 read a response count off the wire,
  allocated from it, looped reading that many strings, and *then* called the
  trailing-bytes check. The check was there and correct. Its position is the bug.
- "Sanity checks" deep in the call graph. The name is a tell; sanity is what a recognizer
  establishes once.
- Error handling that continues rather than rejects, including resynchronization and
  skip-this-element loops.

## Special cases are the diagnostic

The sharpest single heuristic in the BruCON material: a special case in input-handling
code is one of exactly two things.

1. **A feature of the input language** that nobody wrote into the grammar — in which
   case it belongs in the grammar and in the recognizer, and its absence from the
   specification is a finding.
2. **A violation of the syntax-semantics boundary** — processing logic that leaked into
   parsing, or parsing that leaked into processing — in which case it should not exist.

Walk every special case on the input path and assign it to one bucket. There is no third
bucket, and the exercise usually produces both the grammar gaps and the layering
violations in one pass.

That boundary matters because, in practice, boundaries between layers of abstraction
become boundaries of programmer competence. Whoever wrote the parsing side and whoever
wrote the processing side each assumed the other handled it.

## Code smells, and what they mean here

Code smells are hints, not certainties; pragmatism says look deeper rather than report
the smell. But on the input path they point somewhere specific — a problem with the data
design rather than the code:

- **Enormous input-handling functions.** OpenBSD's `ip6_input` runs to hundreds of lines.
  The usual reading is a violation of one-responsibility, and the usual fix is to split
  the function. The langsec reading is better: you'd expect one layer of the network
  stack to be one layer of abstraction, but a layer's *syntax* and its *semantics* are
  two different abstraction levels, and a function doing both will resist every attempt
  to tidy it until they are separated.
- **Deeply nested conditionals** on the input path. Each nesting level is usually a
  context dependency that the format imposed and the code is discovering at runtime.
- **A comment conceding that more checks are needed here.** Treat as a confession and
  audit that path first.
- **A hand-coded automaton whose grammar is not legible from its structure.** A parser
  may be hand-written and still be a recognizer, but only if it is clear from any given
  part of the code which syntactic construct that part is responsible for and what valid
  input it expects. Nginx's HTTP header parser is the counterexample: 2300-odd lines of C,
  57 switch statements, 272 single-character case labels, and inside it a chunk-length
  parse that produced negative signed integers for large hexadecimal lengths
  (CVE-2013-2028) — the identical bug Apache had in 2002 (CVE-2002-3092). It took eleven
  years to find, and the reason is legibility: nobody could point at the code that parses
  a chunk length. Detection lag is the cost of an illegible recognizer, so report it as a
  finding about the code's structure rather than waiting to find the bug it is hiding.
  Parsers whose code resembles the grammar of their inputs — generated, or written in a
  combinator style — do not have this failure mode.

## A quantitative handle: tainted path length

When the audit needs evidence rather than assertion, measure how far untrusted data
travels before it is fully recognized. Trace each entry point to each use and record the
path length up to the point where recognition completes. Short paths mean a recognizer
exists and the rest of the program works on validated objects; long paths mean checking
has been smeared across the call graph.

This was operationalized on Android applications by Underwood and Locasto, who recorded
tainted path lengths per application and normalized them against an upper bound on the
interprocedural control-flow graph's diameter — the sum of per-method diameters, not the
application's size, which was only their sampling cutoff. Even a rough version — count of
functions between entry point and deepest input-derived read — turns a stylistic objection
into a number.

Carry their scope with the number, because it bounds what the number can settle. Spread
relative to size is explicitly a *necessary but not sufficient* condition for a shotgun
parser, so a long path is a candidate to examine rather than a finding. The correlation
between long paths and the pattern is named in the paper as work still to be done. And
their own headline result runs the reassuring way: every application's average path was
under 30% of its graph diameter and most were under 5%, which is both the base rate that
makes "long" mean anything and a reason to expect the measurement to exonerate more code
than it implicates. Report the distribution, not one path.

Read a taint tool's output for what it is, though. Every such tool needs a list of
functions it will treat as sanitising, because establishing whether a given function
actually sanitises is, in Costin's phrasing, non-trivial by pure static approaches — and
that list arrives by configuration rather than by analysis. The verdict is therefore "no
flow reaches a sink except through something on the list" — the list is the tool's
accept-set, and one function on it that does not do its job turns every finding it
suppresses into a false negative. The silent `gsub` escaper in `lua-idioms.md` is the
worked example. Whether a flow is exploitable at all depends further on the sink's
language at runtime, since the same reflected string is an injection in an HTML context
and inert in a plain-text one, and where the content type is computed rather than literal
no static answer exists. Ask for the sanitiser list alongside the report; auditing it is
faster than auditing the code it exonerates.

Two measurements from the other direction complete the picture, and both are cheap where a
call graph already exists. **Coverage** is the fraction of paths from an entry point to a
sensitive operation that pass through the guard — the shotgun-parser question asked about
the *operation* rather than about the data. **Proximity** calibrates how far a claim like
"this check guards that operation" survives: Lu and colleagues measured precision
collapsing from about 75% at two call levels to about 52% at three. Beyond a couple of
frames, co-occurrence of a check and a use is not evidence that one governs the other —
they name the false-positive generator *shadow*, and it is worth naming in a report,
because a reviewer's intuition that "the check is right there" degrades faster than the
intuition expects.

Their Java permission machinery is dead — `SecurityManager` has been removed from the
platform — so take the graph properties and leave the mechanism.

## What a grep-and-triage pass is worth

Every "Grep starting points" section in this skill recommends a workflow whose error rate
it never states. Menon, Hauser, Shoshitaishvili and Schwab measured it on binaries, and
the numbers calibrate the whole method.

A **syntactic pass** over dangerous string-handling calls — the grep — was wrong 43.8% of
the time. Adding **data-flow triage** cut that to 6.6%, which is the result everyone
expects. The number nobody expects is the other one: the data-flow pass introduced **40%
false negatives**, and *every one of them* landed in code doing multi-level dereferencing.

Two consequences, and the second is the one to carry:

- A grep alone is roughly a coin-flip per hit, so the triage is the work and should be
  budgeted as such.
- **A data-flow pass that finds nothing has not established absence**, and its blind spot
  coincides with the code an audit should be most worried about. Pointer-chasing input
  handling is exactly where the interesting bugs are and exactly where the tool goes
  quiet. Where a project cites a clean static-analysis run, ask what the analysis does
  with nested dereferences before accepting it.

The same paper supplies a calibration for retrofits: **a retrofit that terminates the
process is not a recognizer.** It changes what happens after the bad input is accepted;
the accepted language is unchanged, and so is every differential against another consumer.

## Three myths to refuse

Auditors meet these as the claimed defense. Name them and reject them:

1. **Input sanitization** — that bad content can be suppressed in the input to make it
   safe. Safety is a property of the input *as a language*; only recognition establishes
   it.
2. **Escaping as string replacement** — that escaping is find-and-replace over
   characters. Correct escaping is a language property, and only recognition assures it.
   The Reddit comment bomb came from an escaping scheme that round-tripped characters
   through MD5 to avoid double-escaping, combined with a markdown feature that inflated
   variables later.
3. **Sanitizing input plus output** — that filtering both ends closes the gap. It reduces
   to the halting problem. IE8 shipped regex rewriting of server responses to suppress
   XSS and made safe sites vulnerable; the recommended fix became a header switching it
   off.

## Rejecting and rewriting are not the same recommendation

The IE8 case above is often read as "a front end must never rewrite". That reading is too
broad, and this skill now carries evidence on both sides, so the distinction has to be
drawn rather than left to whichever file the reader opens first.

What failed in IE8 was **rewriting the byte stream without parsing it**: a regular
expression over a response, applied by a component with no model of the language it was
editing, which therefore changed the meaning of documents it had not understood. That is
not a front end at all — it is a second, weaker parser making edits, and it fails for the
reasons in `differentials.md`.

Rewriting **from a fully parsed and validated representation** is a different operation.
The artifact is parsed, the parse is validated, and the bytes forwarded are the ones a
writer regenerated from the validated structure — so what leaves is in the writer's
language by construction, and the original bytes are discarded rather than edited.
`filters-and-detectors.md` has that recipe measured, and its costs are substantial.

The test to apply, and the sentence to put in a report:

- **Does the rewriter have a parse?** If it is editing bytes it did not parse — a regex
  over a response, a substitution in a header, a patched length field — it is the IE8
  shape and the finding stands.
- **Is the output regenerated or edited?** Regeneration from a validated structure is
  defensible. An in-place edit preserves everything the rewriter did not understand,
  including the parts an attacker chose.
- **Which language does the output belong to?** If nobody can name it, the rewriter has
  invented a dialect and the consumers will disagree about it.

So: reject if you can, regenerate if you must, and never edit what you have not parsed.

## The format is usually implicated too

The specimens in these talks were complex software written by experts, with subtle
pre-authentication remote-code-execution bugs in core protocol stacks — BIND, OpenSSH,
OpenBSD's IPv6 path — and the recurring cause was the complexity of the underlying data
format rather than incompetence at the keyboard.

So shotgun parsing is frequently a *response* to an unrecognizable format, not a lapse.
Nobody writes a clean recognizer for a language that cannot be cleanly recognized, so the
checks disperse. When Step 3 finds the pattern, return to Step 2 and ask whether Rule 1
is also being violated. Report the pair when it is a pair: the format admits no clean
recognizer, therefore the code has none.

## Building a taxonomy rather than a list

When the same shape recurs, the deliverable is the shape. Group findings by mechanism,
describe the generator, then list occurrences beneath it. Thirty findings that are six
mechanisms is a report of six findings, and saying so is what makes it actionable rather
than a backlog.

## Refactoring recipes

1. **Extract the recognizer.** One place, total. It consumes bytes and returns either a
   validated value or a rejection — never a partially valid one.
2. **Make the contract a type**, unconstructible except by the recognizer, so it is
   enforced by the compiler or the constructor rather than by discipline. The
   per-language idiom files say what this looks like in C, C++, Python, and Rust.
3. **Delete the downstream checks.** This is the step that proves the refactor worked.
4. **Remove the fallbacks.** Reject instead. If a fallback is genuinely required by the
   specification, it belongs in the grammar and the recognizer, not the processor.
5. **Generate the recognizer from a grammar** where the format permits — see
   `parser-combinators.md` for how to audit one that already exists, what to say when
   recommending one, and the costs to state alongside. In a combinator
   library, semantic actions are the designed place for processing, and they run after
   the parse has succeeded — which puts Rule 2 into the structure of the code rather than
   the discipline of the author. The boundary then also answers "where does this new
   feature go?", which is how it survives contact with maintenance.
6. **Front it with a validating recognizer** when the stack itself cannot be changed.
   There is precedent: Mongrel's Ragel-based HTTP parser turned out to be better than
   Apache at rejecting bad requests and was deployed in front of it — for a *performance*
   win, because throwing out bad input early is cheaper as well as safer. Blitzableiter
   did the same for Flash, as an armored recognizer built to suppress the implicit data
   and control flows an attacker needs.

   Three constraints on that recommendation, though, because the pattern has a failure
   mode:

   - The front end must **reject**, not rewrite. Rewriting is the IE8 mistake above.
   - It must be **strictly more restrictive** than what is behind it, never merely
     different, or the pair is a differential (see `differentials.md`).
   - It must be a **recognizer for the language**, not a detector modelling the target's
     computation. Putting a monitor in front of a vulnerable parser to catch exploits
     requires the monitor and the target to compute equivalently — which trades an
     undecidable input-validation problem for an undecidable equivalence problem, and
     adds the monitor's own bugs. That is the IDS lesson, and it is why "add a WAF" is
     not this recommendation.

## Sources

- J. Menon, C. Hauser, Y. Shoshitaishvili, S. Schwab. A Binary Analysis Approach to
  Retrofit Security in Input Parsing Routines. IEEE SPW 2018 — the measured error rates
  for grep and for data-flow triage, the 40% false negatives clustering in multi-level
  dereferences, and a process-terminating retrofit leaving the accepted language
  unchanged.
- Y. Lu, S. Bae, P. Krishnan, K. R. Raghavendra. Inference of Security-Sensitive Entities
  in Libraries. LangSec / IEEE SPW 2017 — coverage and proximity as graph properties, the
  precision collapse from two call levels to three, and shadow as the false-positive
  generator. Its Java permission machinery no longer exists.
- P. Anantharaman, S. Cheung, N. Boorman, M. E. Locasto. A Format-Aware Reducer for
  Scriptable Rewriting of PDF Files. LangSec / IEEE SPW 2022 — regeneration from a
  validated parse as the defensible form of rewriting, against the response-editing form
  this file rejects.

- S. Bratus, M. L. Patterson. Shotgun Parsers in the Cross-Hairs. BruCON 2012 — the
  definition and the "deadliest of patterns" framing, the special-case heuristic with its
  two buckets and no third, the OpenBSD IPv6 and mbuf material, and the Reddit comment
  bomb and IE8 response-rewriting as the escaping and filter-both-ends myths. The
  shotgun-spread image itself is not in this deck; see Highfill below.
- K. Underwood, M. E. Locasto. In Search Of Shotgun Parsers In Android Applications.
  LangSec / IEEE SPW 2016 — tainted path length as a quantitative handle: FlowDroid
  extended to measure how far untrusted data spreads across 55 Google Play applications,
  normalized against an upper bound on interprocedural graph diameter; the
  necessary-but-not-sufficient scoping of the measure, and the under-30%/under-5%
  distribution that calibrates it.
- D. Highfill, S. Bratus, M. Patterson. Taken Out of Context: Language Theoretic Security
  & Potential Applications for ICS. S4x14, 2013 — the shotgun-spread metaphor itself, with
  fuzzing as the search for white space between the pellet marks; well-governed feature
  addition; and Mongrel's Ragel-based parser proving better than Apache at rejecting bad
  requests and being deployed in front of it for a performance win.
- S. Bratus, M. L. Patterson, A. Shubina. The Bugs We Have to Kill. ;login: 40(4), 2015 —
  the Nginx header parser's 272 single-character case statements and the 2013 chunk-length
  bug, as the cost of an illegible recognizer.
- L. Sassaman, M. L. Patterson, S. Bratus. A Patch for Postel's Robustness Principle.
  IEEE Security & Privacy, March/April 2012 — that boundaries between layers of
  abstraction become boundaries of competence.
- A. Costin. Lua Code: Security Overview and Practical Approaches to Static Analysis.
  LangSec / IEEE SPW 2017 — the sanitiser list as the taint tool's own accept-set, worked
  through the silent `gsub` escaper in `lua-idioms.md`.
- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — why a monitor
  modelling a target's computation is the wrong shape, which is why "add a WAF" is not
  the front-end recommendation.
