# mundkur-parsley-slides-2020

## What it is

The LangSec 2020 slide deck for the Parsley data description language (Mundkur,
Briesemeister, Shankar, Anantharaman, Ali, Lucas, Smith; SRI and Dartmouth), 19 slides
presenting the same work as the paper at
`langsec-papers/spw20/papers/parsley-langsec2020.pdf`, which is already ingested and cited
in `parser-combinators.md`. Parsley is a DDL whose core is a PEG, with an attribute
grammar over it for context and a total functional expression sublanguage for constraints
and semantic actions, aimed at formats — ELF, OpenDocument, PDF — whose structure is
carried by offsets and long-range dependencies that conventional grammars cannot express.
Most of this note records what the deck adds to the paper's treatment already in the tree,
which is not much; two items are worth keeping.

## Claims and figures

- The motivating gap is stated as two things conventional formal grammars lack: long-range
  context dependency (graph structure in document formats), and any interface to the
  parsing buffer at all (offset manipulation, buffer windowing, transformations).
- Three distinct reasons a parser needs a first-class buffer, enumerated: binary formats
  specify offsets and lengths so the cursor is data-dependent; checksums need windowed
  views over the buffer; and regions may be compressed or encrypted, needing controlled
  transformations of a window ("Issue: No First-class Parsing Buffers").
- The pipeline has two separate obligations, drawn as one figure: a PVS prover establishes
  **safety** properties of the `format.ply` specification itself, while the compiler emits
  both a parser and a `format.info` of generated properties that an independent verifier
  re-checks against a parsed representation to establish **validity** of that particular
  parse ("Overall Parsley Architecture").
- Grammar sublanguage mechanics: inherited attributes `NonTerm (inh: type)` thread context
  down, synthesized attributes `NonTerm {syn: type}` carry results up, and a boolean
  constraint `[expr(attrs)]` may appear between rule elements, rewinding to the last
  ordered choice `;` on failure.
- The ELF fragment is the one worth quoting: the header is parsed into `e`, then
  `[e.ph_offset < ParseBuffer.size($buffer)]` guards, and only then
  `@(ParseBuffer.start($buffer) + e.ph_offset)` repositions the cursor absolutely before
  the program header is parsed. The bound is expressed against the buffer's own size, in
  the same rule as the jump.
- Two open design problems are stated: backtracking in ordered choice requires rewinding
  attribute updates, which is why the grammars are L-attributed; and how backtracking
  should compose with operations on the parsing buffer is not settled ("Design
  challenges").
- PDF fragments given: `Null`, `Comment`, `Boolean`, `Name` with a `normalize_name`
  semantic action, and a `Whitespace (allow_empty: bool)` rule whose two arms are selected
  by `[allow_empty]` and `[!allow_empty]` — a worked example of a boolean-guarded ordered
  choice standing in for a context-sensitive lexical rule.

## Generalizes

Guard-then-jump as a checkable shape. Parsley makes the bound on an absolute reposition
syntactically adjacent to the reposition, and expresses it against the buffer rather than
against a remembered length. That is the pattern to look for in hand-written code: a jump
whose bound is checked somewhere else, or checked against a length that itself came from
the input, is the trust-chain failure in miniature.

Backtracking has more state to unwind than the cursor. Where a parser both backtracks and
manipulates a buffer — narrowing a window, decompressing a region, decrypting in place —
cursor position, window bounds and any applied transformation are three separate pieces of
state, and code that restores only the first will resume parsing the wrong bytes. Parsley
names this as unsolved in its own formalism, which is a good reason to ask the question of
a hand-written parser that does the same thing without noticing.

The three reasons for a first-class buffer double as a checklist for Step 1's record of
what has already happened to the bytes: is the cursor data-dependent, is any range being
covered by a checksum, and is any range being decompressed or decrypted in place.

## Specific

The Parsley syntax and its standard library. The PVS and independent-verifier pipeline is
this project's; the general form — a proof of parse re-checkable by a small
grammar-independent verifier — is already stated in `parser-combinators.md`.

## Audit actions

- For every absolute reposition in a hand-written parser (a `seek`, an assignment to a
  cursor, an index computed from a header field), find the bound that precedes it and
  check two things: that it is checked before the jump rather than after, and that it is
  checked against the size of the buffer rather than against a length taken from the
  input.
- Where a parser backtracks and also windows, decompresses or decrypts, enumerate what the
  backtrack restores. Ask specifically about window bounds and applied transformations,
  not just the cursor.
- If a DDL description of the format exists in any language, count its guards and its
  inherited attributes; that count is the format's data-dependency count and is the
  fastest honest answer to Step 2.

## Rules

Rule 1 — the constraint and attribute counts are the format's context-sensitivity made
countable. Rule 2 — the guard-before-jump discipline, and the backtracking question, are
both about not acting on input before the input is established as valid.

## Limits

- A work-in-progress deck with no evaluation: no performance numbers, no completed grammar
  for any format, no claim that Parsley can express all of PDF or ELF. The examples are
  five small PDF productions, one TLV, and one ELF header jump.
- Nothing is claimed proved. The PVS safety proofs and the independent verifier are
  described as the pipeline's design; the deck says the compiler is "the focus of this
  talk".
- The two design challenges are stated as open, so the deck supports no recommendation
  about how backtracking and buffer operations should interact.

## Existing coverage

Substantially covered already. `parser-combinators.md`'s "Data-definition languages"
section carries the PEG core with attribute grammar and constraints, the total expression
sublanguage, L-attributed grammars as what makes PEG backtracking cheap, the `scan`
primitive and its polyglot flag, and the proof of parse re-checked by a
grammar-independent verifier; the Parsley paper is already a Source entry there.
`peg-packrat.md` already asks whether semantic actions have effects that survive
backtracking. `context-sensitivity.md` covers offsets and non-local length fields;
`trust-chains.md` covers offset-directed parsing as a chain. What is *not* in the tree:
guard-and-jump as a single adjacent shape to check for, and the buffer half of the
backtracking question (window bounds and transformations, not just cursor position).
