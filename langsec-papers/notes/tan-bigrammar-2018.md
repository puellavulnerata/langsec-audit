# tan-bigrammar-2018

## What it is
Gang Tan's LangSec 2018 talk (33 slides) on joint work with Greg Morrisett: a single
Coq-embedded grammar description from which both a decoder and an encoder are derived, so
the two cannot disagree. The setting is machine-code decoding and encoding for binary
analysis and rewriting, where a decoder turns bits into instruction abstract syntax and an
encoder turns abstract syntax back into bits. The decoder half is the earlier RockSalt
work (PLDI 2012): type-indexed parsing combinators for regular grammars, with a
denotational semantics, a derivative-based interpreter and a DFA-table parser generator,
all proved correct in Coq. The talk's new content is the *bigrammar* — the same DSL with
an invertibility obligation attached to `Map` — plus the engineering report from
retrofitting the existing x86 decoder grammar into one, and measurements against the
hand-written encoder it replaced. The technical details are in the VSTTE 2016 conference
paper and its 2017 Journal of Automated Reasoning version; the code is at
`github.com/gangtan/CPUmodels`.

## Claims and figures
- The decoder DSL is a GADT indexed by the type of the semantic value: `Char`, `Eps`,
  `Zero`, `Cat`, `Alt`, `Map`, `Star`, with a denotational semantics giving each
  constructor a set of (string, value) pairs. Parser correctness is stated as `(s,v) ∈
  [[g]] iff parse g s = Some v` — sound *and* complete against the denotation.
- Two parsers are derived and both are proved in Coq: a derivative-based interpreter
  (Brzozowski 1964, revitalized by Reppy et al. and extended by Might), and a compiler to
  DFA tables with semantic actions, the latter with termination proofs.
- The motivating claim for bigrammars: a decoder and an encoder written separately are two
  models of one format; deriving both from one description lets them share parts and lets
  the pair be related by a round-trip theorem.
- **A parser and its pretty printer cannot in general form a bijection, and the talk gives
  two independent reasons.** *Information loss during parsing*: parsing forgets things —
  the amount of whitespace in source code, and in x86 the fact that one instruction has
  multiple bit encodings — so several input strings map to one semantic value and the
  printer must pick one or enumerate them. *Loose semantic domains*: for uniformity the
  semantic type admits values no input can produce — an x86 instruction's operand type is
  memory, immediate or register, but a specific instruction forbids certain combinations —
  so pretty printing is partial. The talk notes tighter domains fix some cases and in
  general make the abstract syntax messy.
- The two consistency properties that replace the bijection, with `parse : bigrammar T ->
  list char -> option T` and `pretty-print : bigrammar T -> T -> option (list char)`:
  1. If `parse g s = Some v` then there exists `s'` with `pretty-print g v = Some s'`.
     **`s'` may differ from `s`.**
  2. If `pretty-print g v = Some s` then `parse g s = Some v`. **It places no obligation
     when the printer cannot invert `v`.**
- Positioned against related work: Jansson & Jeuring [ESOP 99] and Alimarine et al.
  [Haskell 05] require bijections, which the talk calls too strong; Rendel & Ostermann
  [Haskell 10] require partial isomorphisms with an *explicit* equivalence relation; this
  work uses an *implicit* one — all strings parsing to the same semantic value are
  equivalent. SLED [Ramsey and Fernandez 97] already allowed bidirectional descriptions
  but with no formal consistency requirements or proofs.
- In the bigrammar DSL every constructor but `Map` is reversible unchanged; `Map` takes
  `f1 : T -> U`, `f2 : U -> option T` and a proof that they are invertible with respect to
  the grammar. The invertibility definition is derived from the consistency properties.
- **Retrofitting the existing x86 decoder grammar required changing it in many places**,
  for two reasons: to make invertibility proofs easier, and to make the pretty printer
  efficient. The two named changes are (a) eliminating the forgetful union `||` in favour
  of disjoint sums `Alt`, because union forces the encoder to try each case at runtime to
  see which succeeds, and (b) tightening semantic domains, because non-surjective map
  functions leave values the reverse function must reject at runtime. A third engineering
  problem was proof-checking time: the first version took hours, and special Coq tactics
  and dependent types were needed to bring it down.
- **Size, in lines of Coq**: x86 decoder grammar 2,194; hand-written x86 encoder 2,891;
  combined x86 decoder/encoder bigrammar 7,254. MIPS decoder grammar 342; MIPS
  decoder/encoder bigrammar 1,036. So the bigrammar cost about 1.4× the sum of the two
  separate x86 artifacts, and about 3× the MIPS decoder alone.
- **Speed, generated encoder versus the hand-written one**, encoding whole binaries with
  OCaml extracted from Coq: `tailf` 14KB / 2,020 instructions, 1.19s vs 2.05s; `pwd` 26KB
  / 3,938, 2.50s vs 4.19s; `cat` 46KB / 7,458, 4.99s vs 8.28s; `ls` 103KB / 18,377, 10.73s
  vs 18.92s. The generated encoder is faster in every case, and the manual encoder used
  70% more memory because it used many literal strings during encoding.
- Scope, stated on the future-work slide: this is all *regular* grammars. Going beyond —
  dependent grammars, CFG, PEG — is future work, citing Barthwal and Norrish's verified
  SLR parsing and Jourdan, Pottier and Leroy's translation validation for LR(1). The
  motivation slide cites Godefroid et al. (CACM 2012) for Windows having hundreds of
  file-format parsers with many security-critical bugs.

## Generalizes
The consistency properties are the transferable result, and they are worth stating exactly
because both the naive versions are wrong in ways that produce bugs.

`parse (serialize v) = v` is achievable and is the property most projects test. `serialize
(parse s) = s` is **not** achievable in general, and the two reasons Tan gives are present
in nearly every format an audit meets: the parser discards information (whitespace,
non-minimal encodings, ordering, padding, the choice among synonymous encodings), and the
in-memory type admits values no input produces. What is achievable instead is the weaker
pair: every value the parser produces can be printed to *something*, and everything the
printer produces parses back to the value it came from. The gap between "printed to
something" and "printed to the bytes we received" is exactly where signature verification,
deduplication, caching keys and byte-comparison security checks break — it is the
`differentials.md` re-encoding problem given its precise formal shape and its cause.

**Loose semantic domains are the second generalizable finding and the more actionable
one.** When the type the parser returns is a superset of the parser's image, two things
follow. Downstream code must handle values the parser can never emit, so its handling of
them is untested and unspecified; and any other code path that *constructs* that type by
hand — a builder, a test helper, a message forwarded from another subsystem, a
default-initialized struct — can construct a value that has no wire representation, which
the serializer must then either reject at runtime or encode as something else. That is a
differential between two producers of the same type, inside one program, with no second
parser in sight.

The design answer generalizes too, and it is stronger than the one already in the corpus:
where a codebase has both a reader and a writer for a format, deriving both from one
description makes their agreement a property of the artifact rather than of testing. The
cost is real and is measured here — roughly 1.4× the code of the two separate artifacts,
plus an invertibility obligation that forces changes to the grammar itself. The obligation
is the informative part: a grammar written only for parsing tolerates constructs
(forgetful choice, non-injective semantic actions, over-wide result types) that a grammar
written for both cannot, and those are precisely the constructs where a hand-written
encoder and decoder drift apart.

## Specific
x86 instruction decoding is a regular language — instructions are bounded in length —
which is why the whole verified apparatus works and why the DFA-table compilation is
available. Nothing here has been carried above regular. The specific x86 examples (the
`INC` alternatives, the 16-bit-versus-32-bit immediate with `opsize_override`) are
illustrations of the union and loose-domain problems, not results. The line counts and
timings are for these two instruction-set descriptions in Coq with OCaml extraction, and
the encoder comparison is against one particular hand-written encoder whose slowness is
partly attributed to its use of literal strings.

## Audit actions
- Where a codebase both reads and writes a format, ask what keeps the two in agreement.
  One description generating both is the strong answer; a shared test corpus is the weak
  one; nothing is the common one. Report "the writer is a second model of the format" as a
  structural finding, not a testing gap.
- Ask which round-trip property the project believes it has. `parse(serialize(v)) = v` is
  cheap and says nothing about inputs; `serialize(parse(s)) = s` is what canonicality
  claims need and is unattainable for any format with synonymous encodings. Determine
  which one the security argument actually depends on.
- Enumerate what the parser discards. For each format, list the input distinctions that do
  not survive into the in-memory type; then find every place the program re-serializes and
  compares, signs, hashes or caches, and check that the discarded distinctions did not
  matter there.
- Check whether the parsed type is exactly the parser's image. Grep for constructors of
  the parsed type outside the parser, and for enum or union types whose combinations the
  format forbids but the type permits. Each is a value that can exist in memory and not on
  the wire; ask what the serializer does with it and what downstream code assumes about
  it.
- In a combinator-based recognizer, treat a forgetful or ordered choice — one that
  discards which branch matched — as a place where the writer cannot recover the reader's
  decision. Tan's fix, a disjoint sum that keeps the branch tag in the result type, is a
  concrete recommendation.
- When a project rejects a generated recognizer on performance grounds, this is a
  counterexample worth citing: the encoder generated from the verified description beat
  the hand-written one on every binary measured and used 70% less memory.

## Rules
Rule 3, squarely: the encoder and decoder are two components that must agree about what a
byte string means, and the bigrammar makes the agreement structural rather than tested.
Rule 2 secondarily, through loose semantic domains — a type that can hold values no input
produces is not a type that "can only hold valid input", which is the Step 3 question.

## Limits
Regular grammars only. There is no result here for context-free or context-sensitive
formats, and the talk lists that as future work. The proofs are of consistency between the
derived decoder and encoder plus soundness and completeness against the denotational
semantics of the grammar — they say nothing about whether the grammar matches the Intel or
MIPS manuals, which is exactly the layer where a decoder differential would live. The
retrofit experience shows the discipline is not free and not transparent: an existing
grammar had to be rewritten in many places, and the first proof attempt took hours to
check. The performance comparison is a single pair of implementations on four binaries and
should not be generalized into "generated encoders are faster". Nothing in the deck
reports a bug found, in x86 decoding or anywhere else.

## Existing coverage
`differentials.md` already has the round-trip tests as *tests* — "round-trip idempotence"
and "byte-level canonicality" — and its structural fix already says that where a second
implementation is unavoidable "the two must be generated from a single grammar". What it
does not have is why `serialize(parse(s)) = s` fails in general, the weaker pair of
properties that is actually provable, or the notion of a loose semantic domain.
`parser-combinators.md` covers combinator libraries, `peg-packrat.md` covers ordered
choice, and neither treats the encoder direction at all; `parser-combinators.md`'s "what
is the parser's output type" check is close to the loose-domain point but asks about raw
slices rather than over-wide domain types. `asn1-format.md` has the BER/DER
multiple-encodings-of-one-value problem, which is the information-loss case in a specific
format, and `format-design.md`'s weakening list already recommends fixing one canonical
encoding per value and rejecting the others. What none of them state is Tan's general
result: that the printer's inverse is unattainable whenever the parser discards anything,
and that the honest replacement is the two one-sided properties.
