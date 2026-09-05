# bogk-pdf-coq-2014

## What it is

Andreas Bogk (HERE) and Marco Schöpl (Humboldt-Universität) report an attempt to write a
formally verified PDF parser in Coq, using Coq as a dependently typed functional language
with code extraction rather than only as a proof assistant. They got two things and not
the third: a parser-combinator library whose termination is machine-checked, and a parser
for a subset of PDF sufficient to recover the object structure and extract stream bytes;
not a parser for the format. The result that made the paper is negative and is the reason
it is cited: the termination obligations they could not discharge corresponded one-to-one
with PDF constructs that are legal under ISO 32000-1 and that hung every reader they
tried. Four sections — introduction, parser combinators in Coq (§2.1 the failed attempt,
§2.2 the dependent-type solution), parsing PDF (§3), conclusion (§4).

## Claims and figures

- **Coq rejects the natural Kleene star, and is right to (§2.1).** `Fixpoint` requires
  structural induction on an argument or an equivalent measure; their `many'` has neither.
  The counterexample is `many' match_epsilon`, where `match_epsilon` succeeds consuming
  nothing and the loop never makes progress. They take the rejection as information:
  "we're getting a form of correctness validation out of this behaviour of Coq."
- **Step-indexing was available and refused (§2.2).** A fuel argument makes any recursion
  structurally decreasing and "even matches practical constraints of computation, like the
  finite amount of RAM." They rejected it because it "seemed a bit arbitrary, and it
  essentially also shadows real problems of non-termination."
- **The dependent-pair parser type (§2.2).** `sublist l' l` is defined *inductively*, not
  computationally, "to make proofs easier later", and means l' is l with a non-zero number
  of leading elements removed. The parser type is then
  `forall l : list ascii, optionE (T * {l' : list ascii | sublist l' l})`: the remaining
  input together with a proof that it is strictly shorter. `sequential` builds the
  composed proof with `sublist_trans`, and `many_helper` is accepted with
  `{measure List.length xs}`.
- **Two consequences fall out of the type (§2.2).** `parser_nil_none` proves in six lines
  that every parser returns `NoneE` on empty input — "we can't have ε in our parser
  universe" — and `many` is one-or-more, never zero-or-more. Optionality is re-expressed:
  "X preceded by zero or more whitespace" becomes "either an X, or one or more whitespace
  followed by an X". They report finding an equivalent construction in every instance they
  needed, within their subset.
- **Where the PDF proof stopped (§3).** A stream object's `/Length` may be a direct
  integer or an indirect reference to another object, so parsing one object can require
  first parsing another. That recursion is the one they could not show terminating.
- **Three cyclic constructions, with the PDF source given (§3).** Object 6 whose `/Length`
  is `6 0 R`, its own reference; objects 7 and 8 whose `/Length` fields name each other;
  and two cross-reference tables, at offsets 2342 and 4223, whose trailers each name the
  other in `/Prev`. All are permitted by ISO 32000-1 clauses 7.3.8.2, 7.3.10 and 7.5.8.
- **A single file with all of them hung every reader tested (§3, abstract).** Neither the
  number of readers nor their names is given. Footnote 2 adds that some, "such as Acrobat
  Reader, have since been fixed."
- **The fix and its cost (§3).** Remember the file offsets at which a parse of an object
  or an xref table is already in progress; error on re-entry at an offset with an
  unfinished attempt. "The correctness proof for this construction was non-trivial, and
  spans 500 lines."
- **The cycle list is explicitly incomplete (§4).** They name four more sources they did
  not explore: the offset and reference primitives generally, links from older generations
  of objects to newer ones, incorrect backlinks from pages to their parents, and
  overlapping structures — because file offsets are arbitrary, objects can be parts of
  each other, or overlap each other or the cross-reference tables.
- **The verdict on the exercise (§4).** "Extremely hard"; even termination, "our very
  limited form of correctness", becomes "tedious and frustrating", and they attribute this
  to the specification: PDF "defines a language that is not context free, and which
  contains constructs that are legal according to specification, but which have no
  meaningful representation which can be parsed." The closing recommendation is that
  format designers make specifications complete and unambiguous, admit no unparseable
  constructions, and show the language is context-free.

## Generalizes

Progress can be a property of the parser's type rather than a property somebody checks.
The mechanism is general even where the proof assistant is not: an API in which a
sub-parser cannot hand back an unadvanced cursor removes the whole class of empty-body
loops by construction, which is a stronger position than any analysis that has to be
remembered and run.

A termination obligation you cannot discharge is an attack you have not yet written. The
method is stated plainly and transfers to any recursive descent over a graph: name the
quantity that decreases at each step, and where you cannot name one, build the input that
exploits its absence. The counterexample came before the exploit, from the failed proof.

Any format in which an element's extent can be named indirectly has this shape. A length,
an offset, or a size that is itself an object reference means parsing A requires parsing
B, and nothing in the format forbids B from naming A. The two mechanisms here — an element
referring to another for its own length, and a chain of indexes each naming its
predecessor — occur far beyond PDF.

The visited-set fix is a language change wearing an implementation patch's clothes. It
rejects inputs the specification permits, so it belongs in a report as a finding against
the format, and it is expensive to justify rather than to write — which is why in practice
it gets added per-structure by whoever hit one hang.

A tool that refuses to accept your parser is a measurement of the format, not an obstacle.
This is the same move as compiling a grammar to the weakest backend that accepts it.

## Specific

The Coq mechanics: `optionE` as a `Maybe` with an error string, `exist` for constructing
and destructuring the dependent pair, `sublist_trans`, the `{measure List.length xs}`
annotation, and the choice of an inductive rather than computational `sublist`. None of it
transfers to a codebase without a dependent type system, and the paper offers no ordinary
language analogue.

The token model is a `list ascii` held entirely in memory. The termination argument is a
measure on the length of that list, so the technique as presented assumes the whole input
is available and finite — it says nothing about a streaming reader.

The 500-line figure is the cost of one correctness proof for one visited-set mechanism
over one PDF subset in Coq. It is not the cost of writing a visited set, which is a dozen
lines, and it should never be quoted as the cost of the fix.

The particular ISO clause numbers, the `/Length` and `/Prev` spellings, and the specific
three-construction file are PDF.

## Audit actions

- In any parser that recurses through indirect references, ask for the visited set: a set
  of offsets or IDs with a parse in progress, checked on entry and cleared on completion.
  Where one traversal has it and a neighbouring one does not, that is the finding, because
  the mechanism has to be per-object-graph and gets written per-hang.
- The cheap runtime form of the type obligation, for codebases with no proof assistant:
  every loop that calls a sub-parser asserts that the cursor strictly advanced. A parser
  that can return without consuming turns that assertion into the bug report.
- Where a depth limit, iteration cap or fuel counter exists, ask what it stands in for. If
  it stands in for a termination argument nobody could make, the format admits
  non-terminating parses and the cap has hidden that fact rather than fixed it.
- For PDF specifically, the paper's four unexplored sources are a checklist the corpus
  does not currently carry: generation-crossing references, page-to-parent backlinks, and
  overlapping objects — an object that is a subrange of another, or that overlaps a
  cross-reference table. Overlap is a coverage question, not a cycle question, and it is
  where the cavity measurement in `trust-chains.md` and this paper meet.
- Where a formal-methods effort exists in the codebase's history, read what it failed to
  prove, not only what it proved. The abandoned obligations are a list of candidate
  inputs.

## Rules

Rule 1 above all: the input language admits constructions that are legal, structurally
well-formed, semantically empty, and that no recognizer can process — computation the
attacker gets for free from the grammar. Rule 2 secondarily, in two forms: full
recognition cannot complete on an input whose parse does not terminate, and the
empty-string and `many` results are about a recognizer that must always consume before it
acts.

## Limits

- A subset of PDF, never finished, and described by the authors as "only an academic
  exercise". Enough to understand the object structure and extract stream bytes; no
  filters, no content streams, no encryption, no rendering.
- **Only termination was proved.** Nothing is claimed about the correctness of the parse
  against ISO 32000-1, about memory safety beyond what Coq gives, or about soundness or
  completeness against the specification. "Even our very limited form of correctness."
- No performance numbers, no corpus, no CVE, no measurement of how often the constructions
  appear in real files. The claim is about what the format permits, not about what exists.
- "Every single PDF reader we tried" has no count, no list, and a footnote saying some
  have since been fixed. It is a 2014 observation, and quoting it in the present tense
  overstates it.
- The 500 lines is one proof; see Specific.
- The paper does not claim dependent types are practical at PDF scale. It concludes the
  opposite, and blames the specification rather than the method.
- Their `many` being one-or-more "doesn't seem to be a problem" is an observation about
  the constructs their subset needed, not a general result about parser libraries.

## Existing coverage

Two files rest on this paper, and both cite it in `## Sources`.

`parser-combinators.md`, "Termination as a type obligation" (lines 81–125), carries the
whole §2 result: the dependent-pair type quoted verbatim, `sequential` composing by
transitivity, the inexpressible empty-string parser, `many` as one-or-more with the
whitespace re-expression, step-indexing as the anti-pattern, and the
failed-proof-as-attack method. `context-sensitivity.md`, "Reference cycles" (lines
132–169), carries §3: the three constructions, the ISO clauses, the hang, and the 500-line
proof, with the visited-set fix framed as a language change. `pdf-format.md` line 99 notes
that `/Length` may be an indirect reference, without attribution to this paper.

Checking the prose against the paper:

- **Supported.** `parser-combinators.md`:87–97, the type and `sequential`. The Coq quoted
  at 89–92 matches §2.2 exactly, and "a proof that it is strictly shorter" is right
  because `sublist` requires a non-zero number of elements removed.
- **Supported, with one nuance worth knowing.** `parser-combinators.md`:101–104, "No
  parser for the empty string is expressible … provable in a few lines." The printed lemma
  (`parser_nil_none`) proves that every parser errors on *empty input*; the stronger
  property — that no parser can succeed without consuming — is enforced by `sublist` in
  the type, which the paper states as the design intent rather than as a second lemma. The
  prose is right; a later run should not attribute the stronger statement to the lemma.
- **Supported.** `parser-combinators.md`:105–108, `many` as one-or-more and "Every such
  construct in their PDF subset had an equivalent form" — §2.2 says "in all instances, we
  could find alternative constructions that would suffice," and the subset scoping is
  correctly carried.
- **Misattributed in detail, supported in substance.** `parser-combinators.md`:122–124:
  "Their cyclic-reference PDF … came out of failing to show that `many` terminated over
  indirect object references." The paper never names `many` as the function whose proof
  failed over PDF. §3 says "there were some recursive functions that we had a hard time
  showing termination for," and locates the recursion in an object's `/Length` being an
  indirect reference to another object. `many` is the function from §2.1, where the
  difficulty was the empty-matching body over a token list — a different obligation.
  Proposed wording: "came out of failing to show that object parsing terminated when
  `/Length` is an indirect reference".
- **Supported.** `context-sensitivity.md`:139–141 and the three bullets at 142–146; the
  ISO clauses at 140 are exactly 7.3.8.2, 7.3.10 and 7.5.8 as §3 gives them. "The three
  cheapest cycles" is editorial — the paper neither ranks nor claims minimality — but it
  claims no exhaustiveness and so is not wrong. Worth knowing that §4 names four further
  sources the paper did not explore; nothing in the tree records that the list is partial.
- **Supported, with a dropped caveat.** `context-sensitivity.md`:147, "One file containing
  all three hung every PDF reader they tested." Correct, but footnote 2's "some of them,
  such as Acrobat Reader, have since been fixed" is not carried anywhere, and the reader
  count is not in the paper. As written the sentence reads as a current base rate.
- **Supported.** `context-sensitivity.md`:165–166, the 500-line proof, correctly scoped to
  "over a subset of PDF" and correctly contrasted with the dozen lines the fix takes to
  write.
