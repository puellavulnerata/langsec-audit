# Parser combinators

Read this when the code already uses a combinator library and you need to audit it as one,
and when the audit is about to recommend replacing a hand-written recognizer. The
recommendation in `shotgun-parsers.md` — generate the recognizer from a grammar — usually
lands here in practice, because a combinator library is the form of that advice most
projects will actually adopt.

The slogan from the Hammer/DNP3 work is the right frame for both directions: **start with
a grammar, stay with a grammar.** Most of what follows is about the second half. Teams
write the grammar down, then let constraints leak back out of it.

Read `peg-packrat.md` too, and read it first if the library is Hammer, nom, Parsec or any
other descendant of parsing expression grammars — which is most of them. This file is
about the engineering; that one is about the formalism underneath, and it decides the
termination, ordering and linear-time questions that the engineering cannot.
`verified-parsers.md` has what a verification or generation claim actually asserts, and is
where the scoped-claim questions now live.

## What they are, and the one property that matters

Small recognizers over primitive shapes, composed by combinators — sequence, choice,
repetition — into a parser for the whole format. The security-relevant properties are not
speed or elegance:

- **The code's structure mirrors the grammar**, so a reviewer can point at the code that
  parses a given construct. That is the direct answer to the legibility failure described
  in `shotgun-parsers.md`, and it is why the same class of bug hid in Nginx for eleven
  years and does not hide here.
- **Parsers are deterministic and hold no mutable state.** Same input, same result; the
  input is never modified. That makes each parser independently testable and independently
  fuzzable, which is the property Rusticata leaned on — AFL against individual parsing
  functions rather than the whole program, and the interesting targets were the
  fragmentation and depth-parsing functions rather than the entry point.
- **Recognition is structurally before processing.** Semantic actions run on a successful
  parse. Rule 2 becomes a property of the shape of the code rather than of the author's
  discipline.

The result: the audit can ask "what language does this accept" and get an answer by
reading, which is not true of a hand-rolled state machine.

## Auditing code that already uses them

Do not treat the presence of a combinator library as a clean bill of health. Check:

- **Does the top-level parser require end of input?** Without `all_consuming`, `h_end_p`,
  or an explicit eof, trailing data is accepted and the format is a polyglot host. This is
  the single highest-yield check.
- **Where did the grammar stop and the ad hoc checks resume?** Combinator parsers commonly
  cover the framing and then hand a blob to hand-written code. The recognizer boundary is
  wherever the combinators stop, not wherever the library is imported.
- **What is the parser's output type?** nom-style parsers return *slices of the input*.
  Zero-copy is the point, but a `Vec<&[u8]>` is still raw bytes plus offsets — the
  no-validated-type finding from Step 3, in a library that looks like it solved it. The
  fix is combinators that build a domain type in the semantic action, not ones that return
  spans.
- **Is "incomplete" distinct from "invalid"?** nom's `IResult` has three states — done,
  error, and incomplete-with-a-needed-amount. That distinction is exactly the streaming
  question from Step 3 made explicit in the type system. Where a codebase collapses the
  two, or maps incomplete onto success, a truncated message is accepted as a complete one.
  Where the library has no incomplete state at all, ask how the caller knows.
- **Where does context live?** Genuinely context-sensitive formats need values from
  earlier messages — in TLS, the ServerKeyExchange parameter type depends on the
  ciphersuite from the ServerHello. The honest treatment is an explicit parser context
  associated with the connection and passed to the higher-level parsers. Find that object;
  if the context is a global, or is reconstructed from whatever is in scope, the
  context-sensitivity has escaped the grammar again.
- **Ordering in `choice`/`alt`.** Alternatives are tried in order, so the accepted
  language depends on their arrangement in the source and reordering is a silent protocol
  change. `peg-packrat.md` has the rest: shadowed branches, the factoring identity that
  does not hold, and the rewrite that forces a choice to be order-independent.
- **Does the linear-time claim survive the code?** Combinator libraries are usually
  advertised as linear, and the guarantee has specific preconditions — no parser state, no
  unmemoized repetition, bounded input. `peg-packrat.md` lists them.
- **Lengths and counts are still where the bugs are.** Fuzzing the DNP3 work with AFL
  found resource exhaustion driven by length fields **in Hammer itself**, since fixed, and
  directed tests found an integer overflow in count fields. Note where each landed: the
  framework removes the memory-corruption class, not the arithmetic class, and the
  framework is itself a parser someone has to have got right. See
  `context-sensitivity.md`.

Language-specific combinator checks — `many0` on a non-consuming parser, `take(n)` with an
input-derived `n`, unbounded recursion depth — are in `rust-idioms.md`.

## Termination as a type obligation

The libraries in the field make progress a property you check. It can instead be a
property you cannot violate, and the contrast is worth knowing because it tells you what
the checkable version leaves on the table.

Bogk and Schöpl's Coq parser puts a dependent pair in the result type:

```coq
Definition parser (T : Type) :=
  forall l : list ascii, optionE (T * {l' : list ascii | sublist l' l}).
```

A parser does not return the remaining input; it returns the remaining input *together
with a proof that it is strictly shorter*. `sequential` composes two such proofs by
transitivity, so the obligation is discharged once inside each combinator rather than at
every use site, and the measure needed to accept a recursive `many` then falls out of the
type.

Two consequences, which are also what the guarantee costs:

- **No parser for the empty string is expressible.** Not discouraged — the type has no
  inhabitant that consumes nothing, and this is provable in a few lines. The star-loop
  condition in `peg-packrat.md` becomes something you cannot write down, rather than
  something an analysis has to be remembered and run to rule out.
- **`many` is one-or-more, never zero-or-more.** Optionality has to be re-expressed:
  "optional whitespace then X" becomes "X, or one-or-more whitespace then X". Every such
  construct in their PDF subset had an equivalent form, which is the useful data point
  when someone objects that the discipline is unworkable.

**Step-indexing is the anti-pattern, and it is what most codebases have.** A fuel counter,
a maximum recursion depth, or an iteration cap makes any recursion trivially well-founded,
which is exactly why it is both the standard workaround and the standard hardening
recommendation. What it buys is that the process survives. What it costs is the evidence:
a format that admits genuinely non-terminating parses and a format that merely nests
deeply now fail identically, with the same generic error, and the structural defect stops
being visible to anyone. When Step 3 finds a depth or iteration limit, ask what it stands
in for — a bound documented in the specification, or a termination argument nobody could
make. Only the first is the "bound that is a documented property of the format" that Step
7 asks for.

The method transfers without a theorem prover: **a proof obligation you cannot discharge
is an attack you have not written yet.** Their cyclic-reference PDF (see
`context-sensitivity.md`) came out of failing to show termination for object parsing,
where a stream's `/Length` may be an indirect reference to another object that must be
parsed first — so parsing one object recurses into parsing another — and then asking what
a counterexample would have to look like. Walk each recursive parse function on the input
path, try to state the quantity that decreases at every step, and where you cannot state
one, construct the input that exploits it.

## Complexity shifting: where the grammar leaks

The most transferable finding from the DNP3 work is a question to ask of the
*specification*, not the code: where does syntax spill out of the grammar?

DNP3's application layer looks context-free when written as
`AppHdr (ObjHdr Object*)*`. That grammar fails to express dependencies the format
actually has — between flags and function code, between function code and
(group, variation), among the range/qualifier fields, and between (group, variation) and
the objects that follow. Those constraints exist, but they live in prose Notes sections
("read requests shall use qualifier code 0x07 and a range field value of 1 for this
object"), and some are never written down at all because they are "obvious."

The consequence is mechanical: a constraint that is not in the grammar cannot be in the
generated recognizer, so it gets implemented somewhere downstream, ad hoc, by whoever
noticed. **Shotgun parsing is the default outcome of a specification whose syntax spills
into its prose.** When auditing a format with a published grammar, diff the grammar
against the prose constraints and report the gap as a finding against the specification,
with the downstream checks as its instances.

Named obstacles, from the same work, to a format being cleanly context-free: packet
lengths, object counts, syntactic error handling, and complex relationships among header
fields. Those four are worth checking against any binary protocol.

## Keeping a length-prefixed format parseable

Length fields are the usual thing that pushes a format out of context-free, and the DNP3
link layer shows a technique worth knowing when the format cannot be changed. Rather than
treating the length as data that drives a loop, generate a parser for each block size in
the format's finite range — CRC'ed blocks of size 1 to 16, extended to parsers for sizes 0
to 255 — and dispatch on the length field to the corresponding parser. A finite
enumeration of lengths is a regular construct. The length stops being an offset the code
computes with and becomes a choice among fixed alternatives, which is exactly the
weakening move `format-design.md` recommends, done without touching the wire format.

## Data-definition languages: the grammar as a separate artifact

A combinator library embeds the grammar in the host language. A data-definition language
keeps it outside, in a file a compiler consumes — Parsley (SRI and Dartmouth, LangSec
2020), DaeDaLus (`github.com/GaloisInc/daedalus`), Nail, PADS, DFDL, Kaitai. Read the
DDL's own manual before auditing anything generated from one, but there are three things
to take from the design of the langsec-adjacent ones even where nobody is adopting a DDL
at all.

**A DDL makes the context-sensitivity countable.** Parsley is a PEG core with an attribute
grammar over it and a constraint system on top: non-terminals carry inherited and
synthesized attributes, and a rule can be guarded by a boolean expression over the
attributes in scope, so the guard runs before parsing continues down that branch. Every
constraint and every inherited attribute in such a specification is one data dependency
the format has, written down. If a DDL description of your format exists, counting its
constraints is the fastest honest answer to Step 2; if you are writing one, the
constraints you cannot express are the finding. Two design details are worth stealing: the
expression sublanguage is total by construction, so no attribute computation can fail to
terminate, and the grammars are L-attributed, which is what makes PEG backtracking cheap —
attribute values to the left are final and never need unwinding.

**The compiler flags what the formalism cannot police.** Parsley's two scan constructs,
`scan(c)` and `scanR(c)`, move the parse offset forward or backward respectively to the
next occurrence of a literal, and exist because formats like PDF require seeking to the
end of the file and searching backwards. The paper notes they are not explicitly bounded.
It is also flagged by the compiler as creating polyglot potential, and its bounds come
from the runtime rather than the grammar. The transferable version is a grep: in
hand-written code, a `memchr`, `strstr` or regex search used to *locate structure* rather
than to scan a delimited field is the same construct with no compiler to flag it. Note
where the search starts, where it stops, and what happens on a second match. The same
tools generate proof obligations for data-dependent values used as indices; where they
cannot be discharged, that is Step 3's question arriving from the other side.

**A proof of parse is a boundary you can check cheaply.** The Parsley pipeline has the
generated parser annotate its result with grammar metadata that a small,
grammar-independent verifier can re-check. That is worth knowing about wherever a parse
result crosses a trust boundary or is serialized and read back: the alternative —
re-parsing on the other side — is a second parser (`second-parsers.md`) and therefore a
differential (`differentials.md`),
and re-validating the tree by hand is a shotgun parser operating on structures instead of
bytes.

**"Verified" is a scoped claim.** Where a combinator or generated parser comes with a
proof, the audit questions — which artifact is deployed, what the equivalence between the
proved one and the shipped one rests on, and what the specification excluded — are in
`verified-parsers.md`, along with what a verification claim asserts and how its perimeter
moves between releases.

## Recommending a rewrite

The pragmatic argument from the VLC and Suricata work is the one to put in a report,
because it is the version that gets accepted:

- **Scope the fix to the parser, not the application.** Parsers are a good rewrite target
  precisely because they are boring: rarely modified, contained in the IO layer, holding
  little state of their own, and not touching application state directly. Replacing one
  function is a proposal a maintainer can evaluate; rewriting the project is not.
- **Say what it does not fix.** A memory-safe parser guarantees memory safety up to its
  interface with the rest of the application. The host code's bugs survive, and if the
  parser hands back slices into a buffer the host owns, the lifetime question crosses the
  boundary with them.
- **A parser generator does not fix an unsafe host language.** Cloudbleed was a bug in an
  HTML parser that *was* built with a generator (Ragel); Chifflier's reading is that it
  was possible because of the unsafe implementation language despite the generator. He
  does not locate the defect further, and neither should a report. Recommend both a
  generator and a safe language, or say which one you are getting.
- Generators from a textual grammar — lex, Ragel — produce good parsers when the format
  fits. Their failure mode is a format the tool's class cannot express, at which point the
  context-sensitive parts get bolted on outside the generated code and you have a shotgun
  parser with a grammar file attached.

## Two adjacent things the audit should recognize

**Accepting invalid values deliberately.** An analyzer or IDS often must not reject: it
needs to see the malformed message in order to report it. The Rusticata TLS parser keeps
`version` as a `u16` rather than an enum and exposes `get_version() -> Option<TlsVersion>`
— so the structural parse succeeds, the invalid value is preserved, and validity is a
separate, typed question that no consumer can skip by accident. That is not a violation of
Rule 2; it is the recognizer boundary drawn one notch differently, and the test is whether
an invalid value can ever be *mistaken* for a valid one. A `u16` with an
`Option`-returning accessor passes. A `u16` that downstream code compares against
constants does not.

**The boundary enforced by something other than convention.** ELFbac, in the DNP3 work,
enforces the recognizer boundary with intra-process memory isolation keyed to ELF
sections. Four rules: only the OS may write to the input buffer, only the parser may read
it, only the main loop may call the OS, and the rest of the application may read parse
results but not raw input. It is worth
knowing this exists, because it is the answer to "the boundary is only a convention" that
does not depend on anyone's discipline. The related property in nom-style parsers is that
they allocate almost nothing and work on the stack, which makes the parsing stage
restrictable at the syscall level — seccomp strict mode permits no allocation at all.

## Generated does not mean agreed

Building the same specification with several parser generators does not produce several
parsers that accept the same language. Levillain, Naud and Rasoamanana measured **four-way
accept-set disagreement** across generated parsers for one specification — so "we generate
it from the grammar" does not close Rule 3, and a report should not let it.

Two actions, both cheap and both worth more than reading the grammar:

- **Measure the descriptive-versus-hand-written line split**, and audit the hand-written
  half first. Every DNS defect they found was there: Nail's C transformation, Parsifal's
  OCaml, Hammer's `act_domain`. The grammar is not where the bugs are; the glue is, and
  the glue is the part nobody counts.
- **Compile the generated code with warnings on and read the integer-conversion
  warnings.** That is where Nail's underflow sat, reachable from `many uint32` over an
  empty file.

## Honest costs

Report these when recommending the change, or the recommendation reads as advocacy. The
first three are Hallberg, Crain, Patterson and Bratus's own list of what went wrong on a
real ICS deployment, which is why they are worth more than a sceptic's guesses:

- The EDSL has a learning curve, and stack traces through a combinator tree are close to
  unreadable. Debugging a failing parse is genuinely harder than stepping a switch
  statement.
- Generic result representations blow up packed structures, so memory use can rise even
  where the parser itself allocates little.
- Sequential alternatives are slower than a table dispatch. Chifflier and Couprie measured
  nom out of the box in the same range as carefully written C parsers, and give a reason:
  combinator code is contiguous and branch-predictable where a switch-based machine jumps
  around. That is a measurement on their grammars, not a guarantee on yours.
- A safe parser linked into an unsafe host still supplies gadgets to an attacker who has
  a bug elsewhere; the process is only as isolated as its weakest component. Chifflier and
  Couprie make the same point about the surrounding build: changing the language is not
  enough on its own, and the hardening flags on the host binary still have to be checked.

## Sources

- O. Levillain, S. Naud, A. T. Rasoamanana. Work-in-Progress: Towards a Platform to
  Compare Binary Parser Generators. LangSec / IEEE SPW 2021 — measured four-way accept-set
  disagreement among generated parsers, every DNS defect in the hand-written half, and the
  integer-conversion warning that exposed one.
- S. M. Hallberg, A. Crain, M. L. Patterson, S. Bratus. The State of Hammer: Ready for
  ICS. LangSec / IEEE SPW 2016 — "start with a grammar, stay with a grammar"; the DNP3
  complexity-shifting finding and its four named obstacles; the per-block-size link-layer
  construction over CRC'ed blocks of size 1-16 extended to 0-255; AFL's length-driven
  resource exhaustion found in Hammer itself and since fixed, against the count-field
  integer overflow found by directed tests; the four ELFbac rules; the honest costs — EDSL
  learning curve, opaque stack traces, generic representations blowing up packed
  structures, sequential alternatives against table dispatch; and ELFbac enforcing the
  recognizer boundary.
- G. Couprie. Nom, a Byte Oriented, Streaming, Zero Copy, Parser Combinators Library in
  Rust. LangSec / IEEE SPW 2015 — parsers returning slices of the input, and the
  three-state `IResult` distinguishing incomplete from invalid. Its benchmarks are against
  Hammer and Attoparsec, not against hand-written C.
- P. Chifflier, G. Couprie. Writing Parsers Like It Is 2017. LangSec / IEEE SPW 2017 —
  Rusticata: fuzzing individual parsing functions, the explicit per-connection parser
  context for TLS, the preserved-but-typed invalid value, the scope-the-fix-to-the-parser
  argument from VLC and Suricata, nom measured in the same range as carefully written C
  with the cache and branch-prediction reason for it, and the host-binary hardening a
  language change does not by itself buy.
- A. Bogk, M. Schöpl. The Pitfalls of Protocol Design: Attempting to Write a Formally
  Verified PDF Parser. LangSec / IEEE SPW 2014 — termination as a type obligation: the
  dependent-pair result type, the inexpressibility of an empty-string parser, `many` as
  one-or-more, and the cyclic-reference PDF that came out of the failed proof.
- P. Mundkur, L. Briesemeister, N. Shankar, P. Anantharaman, S. Ali, Z. Lucas, S. Smith.
  Research Report: The Parsley Data Format Definition Language. LangSec / IEEE SPW 2020 —
  the PEG core with attribute grammar and constraints, the total expression sublanguage
  and L-attributed design, the `scan(c)` and `scanR(c)` constructs with their polyglot
  flag and their lack of an explicit bound, and the proof of parse re-checkable by a
  grammar-independent verifier.
- M. Tullsen, W. Harris, P. Wyatt. Research Report: Strengthening Weak Links in the PDF
  Trust Chain. LangSec / IEEE SPW 2022 — the Haskell pre-DOM specification beside a
  production parser, and what that specification excludes.
- L. W. Li, G. Eakman, E. J. M. Garcia, S. Atman. Accessible Formal Methods for Verified
  Parser Development. LangSec / IEEE SPW 2021 — the ACL2 parser and validator generated
  beside operational C from shared metalanguage expressions, and its stated exclusions.
- S. Bratus, M. L. Patterson, A. Shubina. The Bugs We Have to Kill. ;login: 40(4), 2015 —
  the eleven years the same class of bug survived in Nginx.