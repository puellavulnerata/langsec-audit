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
general case is intractable; particular context-sensitive languages are not. Length-prefixed
formats are the instance that matters — provably not context-free, and still recognizable in
linear time by a finite automaton with counters. Report the class, then report the machine
the format actually needs, because the second is what the code gets compared against.
`context-sensitivity.md` has the construction.

**Parse time and decidable agreement are separate axes.** The table reads as a single
ladder on which everything worsens together. It is not one. Parsing expression grammars —
the formalism under most combinator libraries — are parseable in linear time for *every*
grammar, and yet emptiness and equivalence of two PEGs are both undecidable. "We can parse
it fast" is therefore no evidence that two implementations can be shown to agree, and Rule
3's differential hunt stays open even where the recognizer is provably linear.
`peg-packrat.md` covers the formalism.

**Bounding a field does not lower the class in any useful sense.** ASN.1 caps a length at
2^1008 − 1, which makes the set of well-formed encodings finite and therefore regular. True,
and worth nothing: the automaton is astronomical, no tool builds it, and the recognizer
anyone actually writes is the one for the unbounded language. The same answer disposes of
"our nesting depth is capped, so it's regular" and "the field is only 16 bits." Classify by
the machine the recognizer has to be.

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

## Vocabulary for the report

Three parser properties worth naming precisely, because "the parser is correct" hides
which one is missing:

- **Soundness**: it accepts only strings in the language. A failure here is an
  over-permissive recognizer, and it is the one that gets exploited.
- **Completeness**: it accepts every string in the language. A failure here is an
  interoperability bug that becomes a differential once someone fixes it.
- **Termination**: it halts on every input, in the language or not. A failure here is a
  denial of service, and it is only guaranteed below the top rung.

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
recovered from it, from a corpus of traffic, or from a fuzzing run, and which claims each of
those actually supports.

A grammar that exists only in a reviewer's head is the condition the audit is meant to
end.

## Sources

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
