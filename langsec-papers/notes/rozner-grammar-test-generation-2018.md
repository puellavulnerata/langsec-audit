# rozner-grammar-test-generation-2018

## What it is
A short LangSec 2018 talk (19 slides) by Joe Rozner on generating test cases for parsers
from grammars. The setting is a team that reimplemented several dialects of a query
language clean-room, and needs to answer whether their implementation agrees with the
originals. The talk surveys three styles of fuzzing, says why each is a poor fit for that
question, and proposes a library of parser primitives run in reverse as generators, with
multiple grammar frontends so a grammar need not be retranslated per tool. The tool itself
is described only in outline and demonstrated live; there is no evaluation, no bug count,
and no comparison against the alternatives — the last slide lists "functional comparison
between results with traditional fuzzers" as future work.

## Claims and figures
- The situation being tested, stated as five facts: a mostly clean-room implementation of
  complex context-free-ish languages; roughly **35,000 lines of grammar in total, in
  ANTLR**; implemented from documentation that is incomplete, inaccurate and
  contradictory; using radically different parsing algorithms from the original
  implementations; with **no public test cases for most dialects**.
- The questions that situation raises, in the speaker's words: what is correct, can we be
  100% correct, how do we quantify how correct an implementation is, how do we test, how
  do we get better.
- Three sources of test cases considered: request query logs from customers, stand up
  applications and record their queries, generate automatically.
- Instrumentation plus random mutation (AFL is the named example) focuses on path
  exploration and code coverage, has no concept of syntax or semantics, does not
  necessarily cover variations of a specific parse tree, and spends time on irrelevant
  code paths. The talk quotes Zalewski on AFL's own limits: the first JPEG appeared after
  about six hours on an 8-core system; "certain types of atomically executed checks with a
  large search space may pose an insurmountable obstacle to the fuzzer", illustrated with
  a `strcmp` against a magic password; and in practical terms AFL "won't have as much luck
  'inventing' PNG files or non-trivial HTML documents from scratch".
- Instrumentation plus solving (KLEE) still does not care about syntax or semantics, and
  it is not easy to gate off paths that are uninteresting.
- Grammar-based generators (Mozilla Dharma is the named example) produce syntactically
  correct sentences but typically impose their own grammar language and are **mostly aimed
  at regular and context-free text-based languages**.
- The stated requirements for the proposed tool: parser primitives that generate rather
  than parse; multiple frontends so grammars need not be manually translated between
  grammar languages; expressive enough for regular, context-free and context-sensitive
  languages, text and binary; embeddable from any language; composable.
- Future work admits the gaps: a C-compatible API, frontends not yet written, "better
  negation logic", and context-sensitive or introspective generators — so at the time of
  the talk the context-sensitive case was aspiration, not capability.

## Generalizes
Two things hold beyond this team's dialects.

The first is a scoping fact about coverage-guided mutation fuzzing that an auditor can use
as a rebuttal. A fuzzer driven by coverage and mutation cannot synthesize structure it has
never seen, and an atomically checked wide comparison — a magic number, a version string,
a checksum — is a wall it does not climb. So "we fuzz this parser continuously" is
evidence about the region of the input language the seed corpus already reaches, and
nothing about the rest. The honest question to ask of any fuzzing programme is what the
seeds were and which constructs of the format appear in none of them.

The second is the shape of the situation itself, which is a parser-differential generator
in the sense of `differentials.md`: a reimplementation of a language from incomplete,
inaccurate and contradictory documentation, using a different parsing algorithm from the
original, with no shared test corpus. Every one of those five facts is independently
findable in an audit, and together they predict disagreement without anyone reading a line
of the code. The remedy the talk reaches for is also the general one — drive both
implementations from generated inputs and compare — and the requirement it stumbles on is
that the generator must reach beyond context-free if the format has cross-field
constraints.

The third, weaker point is the frontend argument: where a grammar already exists in some
tool's notation, a testing tool that consumes that notation avoids a hand translation, and
a hand translation is a second grammar and therefore a differential of its own.

## Specific
The 35,000-line ANTLR figure, the dialect situation, and the absence of public test cases
are this team's circumstances. Nothing in the deck describes an implemented capability
that can be recommended: the tool is unnamed in the slides, unevaluated, and its
context-sensitive generation was future work.

## Audit actions
- Ask what the fuzzing corpus contains before accepting fuzzing as coverage. Enumerate the
  format's constructs and ask which appear in no seed; those are unfuzzed regardless of
  how long the campaign ran.
- Grep the parser for wide atomic comparisons on input — magic values, fixed signatures,
  version strings, checksum equality — and mark everything gated behind them as
  unreachable by mutation fuzzing without a seed that already passes the gate.
- Where a grammar file exists in the repository (ANTLR, yacc, PEG, Kaitai), use it as a
  generator as well as a recognizer: generate accepted sentences and confirm the code
  accepts them, mutate them and confirm it rejects. This is `differentials.md`'s
  accept-set diffing, and the grammar file is what makes it cheap.
- When a codebase reimplements someone else's language, record the five facts above as a
  finding in their own right, and check specifically whether the two parsing algorithms
  differ in class, since that decides whether the disagreement is bounded or open-ended.
- Where generated tests are offered as evidence of agreement, ask which grammar class the
  generator covers. A context-free generator exercises the skeleton and not the
  cross-element constraints, which is where `context-sensitivity.md` says the
  disagreements are.

## Rules
Rule 3 principally: the whole talk is about establishing, by testing, that two
implementations of one language agree — which is the only thing available above
deterministic context-free. Secondarily Rule 1, in the observation that grammar-based
generators are aimed at regular and context-free text languages, so a format that needs
more than that also needs more testing machinery than exists.

## Limits
No measurements of any kind: no bugs found, no coverage comparison, no throughput, no
evaluation against AFL or Dharma, and the tool is not named or released in the slides. The
AFL characterisation is quoted from Zalewski's blog rather than measured here, and it
describes AFL as of 2014–2018; it should not be cited as a claim about coverage-guided
fuzzers generally, and modern grammar-aware and structure-aware fuzzers are not discussed.
The claim that generated inputs answer "are we correct" is not supported — the talk asks
that question and does not answer it.

## Existing coverage
`grammar-inference.md` covers the opposite direction (recovering a grammar you were not
given) and already says an inferred artifact is good as a test-input generator in both
directions; it does not cover generating from a grammar you do have. `differentials.md`'s
"Testing for disagreement" section already lists accept-set diffing — "generate inputs
from the declared grammar and confirm the code accepts them; mutate them and confirm it
rejects" — which is exactly this talk's proposal, so the method is present.
`shotgun-parsers.md` has the only existing treatment of what fuzzing means, and it is a
different point: that continued fuzzing yield is evidence of a shotgun parser. Nothing in
the tree currently says what mutation fuzzing structurally cannot reach, or that a magic
value is a wall for it — that is the one gap this deck fills.
