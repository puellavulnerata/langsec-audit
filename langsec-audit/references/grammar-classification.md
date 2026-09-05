# Grammar classification

Read this during Step 2. The goal is to place each input format on the ladder, place the
code that recognizes it on the same ladder, and report the gap between them.
`context-sensitivity.md` covers the rung most real formats land on.

## Why the class is the whole argument

| Class | Automaton | Validity decidable? | Equivalence of two recognizers? |
|---|---|---|---|
| Regular | Finite state machine | Yes, linear time | **Decidable** |
| Deterministic context-free | Deterministic pushdown automaton | Yes, linear time | **Decidable** (containment is not) |
| Nondeterministic context-free | Nondeterministic pushdown automaton | Yes, O(n³) | Undecidable |
| Context-sensitive | Linear bounded automaton | Yes, but intractable | Undecidable |
| Recursively enumerable | Turing machine | **No** | Undecidable |

Two lines matter. The first sits under nondeterministic context-free: below it you can
establish that two implementations accept the same language, above it you cannot, so
differentials can only be searched for, never ruled out. The second sits under
recursively enumerable: an unrestricted input grammar means malicious input can make the
parser fail to halt — a syntactic denial of service — or perform arbitrary computation
outright.

The parenthesis in the deterministic context-free row is the one that bites in practice.
Two implementations at that rung can be shown equivalent, but you cannot decide whether
one accepts a subset of the other — which is exactly the question a validator sitting in
front of a consumer poses. There is one way around it, and it works by not asking the
question: derive the validator's grammar from the consumer's by deleting rules, so
containment holds by construction. `format-design.md` gives the construction.

Every unambiguous context-free grammar is deterministic. The converse does not hold, so
this is an implication and not an equivalence — but it is the direction that matters here,
because its contrapositive is the one you use: a grammar you cannot show unambiguous may
be nondeterministic, and nondeterminism is what pushes a format across the first line.
Ambiguity is therefore not a cosmetic defect. Determining whether an arbitrary
context-free grammar is unambiguous is itself undecidable, which is an argument for
writing the grammar in a form whose class you know by construction rather than
discovering the class of one you already wrote.

Two qualifications on the table, both of which come up in real classification arguments.

**A class is a worst case, not a prediction.** "Context-sensitive" in the table means the
general case is intractable; particular context-sensitive languages are not.
Length-prefixed formats are the instance that matters — provably not context-free, and
still recognizable in linear time by a finite automaton with counters. Report the class,
then report the machine the format actually needs, because the second is what the code
gets compared against. `context-sensitivity.md` has the construction.

**Parse time and decidable agreement are separate axes.** The table reads as a single
ladder on which everything worsens together. It is not one. Parsing expression grammars —
the formalism under most combinator libraries — are parseable in linear time for *every*
grammar, and yet emptiness and equivalence of two PEGs are both undecidable. "We can parse
it fast" is therefore no evidence that two implementations can be shown to agree, and Rule
3's differential hunt stays open even where the recognizer is provably linear.
`peg-packrat.md` covers the formalism.

**Bounding a field does not lower the class in any useful sense.** ASN.1 caps a length at
2^1008 − 1, which makes the set of well-formed encodings finite and therefore regular.
True, and worth nothing: the automaton is astronomical, no tool builds it, and the
recognizer anyone actually writes is the one for the unbounded language. The same answer
disposes of "our nesting depth is capped, so it's regular" and "the field is only 16
bits." Classify by the machine the recognizer has to be.

## A rung the table does not name

Between deterministic context-free and regular sits a class the Chomsky table has no row
for and which is the right target for a format you control: the **visibly pushdown**
languages. The defining property is a partition of the alphabet — every token is a *call*,
a *return*, or *plain* — fixed in advance, so the stack discipline is visible in the token
stream rather than decided by the parser. What that buys is what the table's rightmost
column is about: visibly pushdown languages are closed under intersection and complement,
and their equivalence is decidable, which is exactly the property Rule 3 needs and which
nondeterministic context-free does not have.

The Step 2 test is decidable by inspection, which is unusual enough to be worth stating:
**can you tell, from a token alone, whether it opens a construct, closes one, or
neither?** If yes, the format is a candidate. If the same token sometimes opens and
sometimes closes, it is not, and that is a concrete thing to report about a format the
project controls.

Three defects push a format off the rung, and all three are recognizable in a grammar:

- **Multi-token delimiters** — Ada's `END IF`, where the closing construct is two tokens
  and neither alone is a return.
- **An opening delimiter reached only through a nonterminal**, so whether a token opens
  depends on context rather than on the token.
- **Non-nesting constructs** that cross rather than nest.

Jia and Tan report 241 of 396 ANTLR grammars converting automatically, about 61%, with the
rate falling as grammars grow. The calibration matters more than the rate: **the
complexity is conserved, not removed.** Any context-free grammar converts given an
arbitrary tagger, so a conversion is only worth something if the tagger is simple — and
the tagger, normalizer or tokenizer that assigns the partition is **part of the
recognizer** and is itself a differential site. A pipeline that tags then parses has two
components that must agree (`differentials.md`).

Read this rung alongside the wider systematization in the corpus: the classes below and
around context-free proliferated long after the Chomsky hierarchy, and a format sitting
awkwardly on the table is often sitting exactly on one of them.

## Classify the recognizer too

The predictor of exploitable bugs is not the language's class on its own; it is the
**mismatch** between the language's class and the computational power of the code
recognizing it. A weaker automaton cannot decide a stronger language, so the missing
power gets made up ad hoc, in the processing code, one special case at a time — which is
the shotgun parser arriving by another road.

Record both per input and report the gap:

- **Language class**: what the format requires.
- **Recognizer class**: what the code implements. A hand-rolled scanner with boolean
  flags is a finite state machine. Recursive descent is a pushdown machine. A loop that
  follows offsets is a general machine no matter how it is written.

The rubric is to use a parser sufficiently strong for the input language but no
stronger — the same instinct as the W3C's Rule of Least Power. Under-powered recognizers
accept and reject inconsistently at the edges. Over-powered recognizers hand the
attacker computation they did not need to be given; see `weird-machines.md`.

Computational power is privilege. Treat any increase in the input language's strength as
a grant of privilege to whoever sends the input, and account for it the way you would
account for any other privilege grant. The ICS talk puts the first half of this as a
slogan — sufficiently complex input is indistinguishable from executable byte code — and
Bratus, Patterson and Shubina supply the half that matters here: the code receiving it is
indistinguishable from a virtual machine. Classifying the input language without
classifying the recognizer tells you only half of what the pair is capable of.

Recording the recognizer's class is easier said than done, and there is one mechanical way
to approach it. Torrey and Miodownik's Moka work uses LLVM passes to classify functions by
the computational power they actually use — provably-halting, or not — over the Linux
kernel. Two things from it are method rather than result, and both transfer:

- **The denominator must be reachability from the trust boundary**, not lines of code and
  not a CPU profile. A function that is 90% of the binary and unreachable from untrusted
  input is not 90% of the problem.
- **"Undecided" is a required third bucket.** A classifier that reports only "bounded" and
  "unbounded" is hiding its own coverage, and the undecided pile is where the complex
  parsers land.

Their companion result gives the base rate that makes this worth doing: only **11.2% of
loops in the Linux 4.4 x86 kernel were not provably terminating**, and they clustered in
dispatch, UI and scheduling code. That turns "this input path has no depth bound" from a
stylistic objection into an anomaly — most loops in a large real codebase *are* provably
bounded, so the ones that are not stand out. Their own honest caveat generalizes: an
automatic power restriction covers only what it can prove things about, and what it cannot
prove things about is the complex parser.

## Vocabulary for the report

Three parser properties worth naming precisely, because "the parser is correct" hides
which one is missing:

- **Soundness**: it accepts only strings in the language. A failure here is an
  over-permissive recognizer, and it is the one that gets exploited.
- **Completeness**: it accepts every string in the language. A failure here is an
  interoperability bug that becomes a differential once someone fixes it.
- **Termination**: it halts on every input, in the language or not. A failure here is a
  denial of service, and it is only guaranteed below the top rung.

## The parsing library is inside the trust boundary

One more component belongs in the classification, and it is the one nobody classifies: the
parser generator or parsing library itself. Paranjpe and Tan stress-tested several with
mutated grammars and found nine bugs across five libraries — including **two LALR
implementations disagreeing about membership for the same grammar**. The grammar was not
ambiguous and the disagreement was not about the format; the libraries were wrong.

The audit consequences are small and sharp:

- **A backend or algorithm switch in a diff is a change to the accepted language.** Lark's
  `parser=` argument, a `%glr-parser` directive, a switch from LALR to GLR "for
  compatibility" — each changes what the program accepts, and none of them looks like a
  parser change in review.
- Where two components use different libraries over the same grammar, that is a
  differential even though the grammar is shared.

Their caveat is worth carrying: none of the nine bugs was shown to be a security bug, and
grammars with semantic actions were not tested. It is a reason to check, not a reason to
report a finding.

## Red flags that raise a format's power

**Any element whose value influences the structure of another part of the input.** The
general case; length fields are the common instance. See `context-sensitivity.md`.

**Offsets or pointers into the stream.** PDF cross-reference tables, ELF section
headers, TrueType tables, ZIP central directories. Once a field names a position, the
input is a graph rather than a string with a parse tree over it: objects can overlap,
alias, cycle, or point outside the data. No grammar formalism recognizes this. You are
writing a machine, and attacker input is its program. The strongest single signal in
this list.

**Type determined by an earlier field.** TLV generally, ASN.1 `ANY`, protobuf `Any`,
tagged unions read off the wire. The grammar for the remainder depends on a value inside
it, which is the definition of context sensitivity.

**Unbounded nesting.** Even where the language is context-free, the implementation has a
finite stack, so the real accepted language is "valid up to some depth nobody wrote
down."

**Embedded languages.** PostScript, JavaScript in PDF, font hinting bytecode, XSLT,
regular expressions taken from input, format strings, WASM. Now the input language is
Turing-complete and validity is undecidable outright. HTML5 with CSS3 is in this
category; HTML4 was not, which is the direction of travel for most formats.

**Duplicated authority.** The same fact stated twice, which valid inputs must keep
consistent: ZIP local headers versus the central directory, `Content-Length` versus the
actual body, a count beside a terminator. Each duplication is a differential waiting for
two implementations to prefer different copies.

**Version or feature flags that change the grammar mid-stream.** The format is a family
of formats and the code accepts their union. Enumerate the union.

**Checksums or signatures over a subset of the stream.** If the authenticated range is
not exactly the parsed range, the remainder is attacker-controlled input that passed a
check it was never covered by.

**Trailing data tolerated.** Ignoring rather than rejecting bytes after the structure
makes the format polyglot-friendly by construction.

**Regular expressions with backreferences or lookaround used as validators.** Not
regular. Catastrophic backtracking, and an accept-set much harder to reason about than
it looks. Check anchoring too. The contrast worth knowing: C's format-string placeholder
syntax *is* regular, and the regular languages are closed under complement, so a
positive validation routine for it is easy to write and easy to prove. Knowing the class
tells you which defenses are available.

## Weakening a format

- One authority per fact. Delete either the length or the terminator, not both.
- Length before content; fixed-width fields where the domain allows.
- No offsets. Nesting expressed structurally, with an explicit depth bound in the spec.
- Canonical encoding required, and non-canonical encodings *rejected* rather than
  normalized. Normalization creates a second representation and therefore a second
  parser.
- Reject trailing bytes.
- Forbid duplicate keys and fields rather than defining a precedence rule.
- One version per stream, negotiated out of band.
- Sign exactly the bytes that get parsed, and parse exactly the bytes that were signed.

## Writing the grammar down

If the format has no specification, the strongest deliverable an audit can produce is the
grammar the code actually implements. Vehicles:

- **ABNF** for text protocols, with generators to produce test input from it.
- **ASN.1** with a real compiler rather than a hand-rolled DER reader.
- **Kaitai Struct** for binary formats — declarative, and it generates readers in several
  languages from one description, which hands you a second implementation to
  differential-test against.
- **Parser combinators over a declared grammar**: `hammer` in C, built for this purpose
  and with bindings for many languages; `nom` in Rust. The value is that the accepted
  language is written in one place and is readable, and that semantic actions give you a
  place to put processing that is structurally after recognition rather than mixed into
  it. `parser-combinators.md` covers auditing and recommending these.
- **Attribute grammars** where the format is genuinely context-sensitive; PKCS#1 was
  proved context-sensitive and given an attribute grammar in TR2011-709, and the
  Bleichenbacher signature forgery is what an ad hoc padding check gets you instead.

Where the code is the only artifact there is, `grammar-inference.md` covers what can be
recovered from it, from a corpus of traffic, or from a fuzzing run, and which claims each
of those actually supports.

A grammar that exists only in a reviewer's head is the condition the audit is meant to
end.

## Sources

- X. Jia, G. Tan. C2VPG: Translating Practical Context-Free Grammars into Visibly Pushdown
  Grammars by Order-Based Tagging. LangSec / IEEE SPW 2025 — visibly pushdown grammars as
  a designable class with closure under intersection and complement, the token-alone test,
  the three defects that push a format off it, the 241-of-396 conversion rate, and the
  conservation of complexity into the tagger.
- Z. S. Lucas, P. Anantharaman, S. W. Smith. Seventy Years of Parsing: Theoretical and
  Practical Consequences. LangSec / IEEE SPW 2026 — the wider systematization of classes
  that appeared after the Chomsky hierarchy, and structural equivalence of two
  context-free grammars being decidable where language equivalence is not.
- A. Paranjpe, G. Tan. Bohemia — A Validator for Parser Frameworks. LangSec / IEEE SPW
  2021 — nine bugs across five parsing libraries, including two LALR implementations
  disagreeing about membership for one grammar. None was shown to be a security bug, and
  grammars with semantic actions were not tested.
- J. I. Torrey, J. Miodownik. Research Report: Analysis of Software for Restricted
  Computational Environment Applicability. LangSec / IEEE SPW 2016 — LLVM-pass
  classification of functions by computational power, reachability from the trust boundary
  as the denominator, and "undecided" as a required third bucket.
- J. I. Torrey, M. P. Bridgman, T. Tuzel. Research Report: Hardware-Enforcement of
  Walther-Recursive Program Functions. LangSec / IEEE SPW 2017 — 11.2% of Linux 4.4 x86
  kernel loops not provably terminating, clustered in dispatch, UI and scheduling.
- R. McGeer. Safety to the Weak! Security Through Feebleness. LangSec / IEEE SPW 2016
  (slides) — verification cost as a ladder distinct from the Chomsky ladder; a different
  axis, and the two should not be merged.

- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — every unambiguous
  context-free grammar being deterministic, the W3C Rule of Least Power as the echo of "no
  stronger than the input language", and PKCS#1 proved context-sensitive and given an
  attribute grammar.
- N. M. Grosch, J. Koenig, S. Lucks. Taming the Length Field in Binary Data: Calc-Regular
  Languages. LangSec / IEEE SPW 2017 — length-prefixed formats as provably not
  context-free yet still linear-time recognizable, which is why a class is a worst case
  rather than a prediction.
- B. Ford. Parsing Expression Grammars: A Recognition-Based Syntactic Foundation. POPL
  2004 — linear-time parsing for every PEG beside undecidable emptiness and equivalence,
  the two axes the table collapses.
- D. Highfill, S. Bratus, M. Patterson. Taken Out of Context: Language Theoretic Security
  & Potential Applications for ICS. S4x14, 2013 — sufficiently complex input becoming
  indistinguishable from executable byte code.
- S. Bratus, M. L. Patterson, A. Shubina. The Bugs We Have to Kill. USENIX ;login: 40(4),
  2015 — the second half of that slogan, that the code receiving such input is
  indistinguishable from a virtual machine, which is why the recognizer is classified
  alongside the language.
- S. M. Hallberg, A. Crain, M. L. Patterson, S. Bratus. The State of Hammer: Ready for
  ICS. LangSec / IEEE SPW 2016 — Hammer as a vehicle built for writing the grammar down.
- G. Couprie. Nom, a Byte Oriented, Streaming, Zero Copy, Parser Combinators Library in
  Rust. LangSec / IEEE SPW 2015 — nom as the same vehicle in Rust.
