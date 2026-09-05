# jakoby-calc-context-free-2021

## What it is

Jakoby, Leuther and Lucks (Bauhaus-Universität Weimar) extend Grosch, Koenig and Lucks's
calc-regular languages upward. They define "calc-context-free" languages — a superset of
context-free and length-prefix languages — argue that most practical data serialisation
languages are in it, and give a transformation that turns a length-prefix word into a
context-free one so that existing context-free specification, analysis and parsing tools
apply. Four algorithms are presented: a two-way log-space transducer plus a
nested-container verifier (O(N²)), a stack-augmented one-way version (linear time), and a
streaming variant that emits brackets matching the input's nesting. They also sketch
calc-EBNF, an EBNF extension with guards over variables read from earlier fields and a
container stack. The paper is an extended abstract with proof sketches; there is no
implementation and no evaluation.

## Claims and figures

- **A serialisation parser is an online algorithm and this forces prefix-freeness**
  (Section I(a) and footnote 1). Textbook parsing hands the parser a word and tells it
  where the input ends; a DaSeL parser reads from a stream and must accept without reading
  past the last byte of `w`. Consequently no word in a length-prefix DaSeL can be a proper
  prefix of another, and the empty word is not in the language. Lemma 5 states this for
  the paper's `Lcount(ℓ,d)`.
- **The separator is a formal convenience, not a requirement** (Section I(b), footnote 5).
  Bencode and netstrings really do delimit the header with a colon; protobuf and ASN.1's
  encoding rules do not, but their headers are self-delimiting byte by byte. Footnote 5
  gives the explicit reduction: pair each symbol with a flag saying whether it is the
  header's last symbol and double the encoded length, producing an equivalent language
  with an explicit separator. Results therefore cover both shapes.
- **Length-prefix and count-prefix are distinct patterns and formats mix them** (Figure
  2). A count prefix gives the number of items in a container rather than the number of
  bytes. Protobuf uses length prefixes for strings and count prefixes for containers, and
  the algorithms carry the two as distinct stack tags (`L`/`S` versus `C`).
- **String-free subsets are a classification diagnostic** (Section I(e)). Strip the
  variable-length leaf strings and ask what is left. Bencode's containers use brackets
  (`l` and `d` opening, `e` closing) with no length prefix, so Bencode's string-free
  subset *is* context-free — and not regular, because nesting is unbounded. ASN.1's
  encoding rules length-prefix containers as well as strings, so ASN.1's string-free
  subset is still a length-prefix language and still not context-free. Protobuf's is not
  context-free either: if it were, so would be the sub-subset in which all container items
  have constant size, and there a count prefix converts to a length prefix, contradicting
  Grosch et al. Footnote 8 records a reviewer asking for a practical format needing the
  full power of calc-context-free rather than being context-free or TLV-only; the answer
  offered is Bencode.
- **Complexity placement** (Section III). Theorem 1: if the non-nested substrings of a
  length-prefix language come from a deterministic context-free language, the whole
  language is in **logDCFL**; if from a context-free language, in **logCFL**. Theorem 2:
  if the non-nested substrings are regular, the language is in **L**. Lemma 4: if |h| ∈
  Θ(log ℓ(h)) then `Lcount(ℓ,d) ∉ DSpace(o(log N))` — logarithmic space is *necessary*, by
  an excursion argument modelled on the standard proof for `{aⁿbⁿ}`. Footnote 6 notes
  logCFL equals the class solvable by uniform AC¹ circuits with constant-fan-in AND gates,
  and the full paper places a restricted calc-context-free class in AC¹.
- **The nested container condition** (stated before Lemma 8) is the compact correctness
  criterion: `w = h # c` satisfies it iff either `d(h) ≠ C` and `|c| = ℓ(h)`, or `d(h) =
  C` and `c = w1…w_ℓ(h)` where every `wi` satisfies it recursively. Both conditions are
  equalities, at every level. Algorithm 2 accepts exactly the strings satisfying it.
- **calc-EBNF's guard is a pre-check** (Section II). Productions are guarded by booleans
  over globals set from earlier fields; the string production's guard is `cp + ℓ <
  stack-val ∧ t = "string"`, where `cp` is the parser's byte position and `stack-val` is
  the top of a container stack holding each open container's size. Pushing per container
  and popping per completed container "is necessary to determine if a message (string or
  container) inside a container would exceed this container's size limits. Therefore, the
  parser can detect bad messages **before processing any message content**."
- **A redundant terminator is not an authority** (Section II). The optional end-of-content
  byte in rules 2 and 3 — netstrings' trailing comma — "can not be used to determine the
  end of the string, of course, as this shall only be done by considering the length
  prefix value."
- **calc-EBNF's own stated shortcomings** (Section II): global variables plus a global
  mutable stack "can be a heavy burden for practical implementations"; and protobuf's
  external schema file, which is what decides whether a nested object is a string or a
  container, "could not be handled by the current specification." The formalism assumes
  the header itself carries type and length.
- "All calc-context-free DaSeLs we are aware of can be parsed with a lookahead of 1 and
  using top-down parsing with the LL technique" (Section II).
- **Algorithm 4** streams: it reads symbol-wise, writes as soon as possible, and emits "("
  whenever something is pushed and ")" whenever something is popped, so the output stream
  is context-free with brackets that mirror the input's nesting (Section III). Algorithm 3
  runs in O(N·t_s), linear under a uniform cost measure with constant-time stack
  operations.
- **The security argument** (Section I(d)): the design point is that a weaker machine
  means less attack surface, and the result is that a length-prefix format costs only a
  logarithmic-space wrapper over context-free machinery. So "length-prefix is not
  context-free" is not a reason to abandon the cheap class or to hand-roll a parser.
- **Open problems** (Section IV): for two calc-context-free specifications `L` and `L'`,
  the decidability of emptiness, unambiguity, `L = L'` and `L ⊆ L'` is unknown. The
  suggested practical step is implementing Algorithm 4 as a wrapper in front of an
  existing parser generator such as yacc.

## Generalizes

**Prefix-freeness is a property to test of any serialization format.** Because the reader
must decide acceptance without reading past the end, a well-designed length-prefix format
admits no valid message that is a proper prefix of another valid message. Where a format
does admit one, a truncated message *is* a well-formed message and no reader can tell —
the framing and truncation differential class, with a one-line test.

**The container-stack check belongs at the child's header, not at the close.**
`context-sensitivity.md` already says the correct recognizer for a nested length-prefixed
format is a stack of counters. This paper supplies the guard, `cp + ℓ < stack-val`, and
the point that it is evaluable *before any of the child's content is consumed*. That makes
the existing advice two-sided: at the open, check that the declared child fits inside the
parent's remaining bytes; at the close, check that the parent is exactly consumed.

**Both checks are equalities.** The nested container condition says `|c| = ℓ(h)` or
exactly `ℓ(h)` children, at every level. A parser that stops when it runs out of items but
leaves bytes, or runs out of bytes with items outstanding, accepts a superset of the
format. "Did not exceed" is the wrong comparison and is the common one.

**Length prefix and count prefix are different machines.** A recognizer that decrements
bytes where the format counts items — or vice versa — is the wrong automaton for that
container. Enumerate which of the two each container in a format uses; protobuf uses both.

**The string-free subset tells you what tooling can do the structural work.** If stripping
the leaf strings leaves a context-free language, an ordinary context-free parser handles
the structure and the strings need only a thin wrapper. If it does not — ASN.1, protobuf —
the counting machinery has to run over the whole structure, and a context-free parser
generator will not carry it.

**A length-prefixed format is not beyond cheap tooling, and the wrapper is small.** The
practical form of the result is a streaming transducer that emits a bracket on every push
and pop, in front of an ordinary context-free parser. For a project facing a TLV format
with no usable generator, that is a concrete architectural recommendation and a better
answer than hand-written recursive descent over lengths.

**The state requirement is genuinely logarithmic.** Lemma 4 says no fixed-size register
set suffices for arbitrarily large inputs. A format whose lengths are bounded by a 32-bit
field is fine; one with unbounded length encodings needs state that grows with the input,
which is a resource fact to carry into any embedded or hardware implementation.

**Equivalence of two length-prefix specifications is not known to be decidable.** For
deterministic context-free languages, `grammar-classification.md`'s table says equivalence
is decidable, and an auditor can in principle appeal to that. For calc-context-free the
question is open, so Rule 3's differential hunt stays open here by ignorance rather than
by proof — a distinction worth stating precisely rather than collapsing into
"undecidable".

## Specific

The internals of Algorithms 1–4, the excursion argument behind Lemma 4, the logCFL/AC¹
circuit characterization, and the exact notation of calc-EBNF are theory rather than audit
actions. Bencode's particular `l`/`d`/`e` bracket alphabet matters only for the
string-free-subset example.

## Audit actions

- Ask whether the container-overflow check happens at the child's header, before its
  content is consumed, or only afterwards. The form to look for is "declared child length
  plus current position against the enclosing container's limit."
- Check that the close condition is an equality. The container's bytes must be exactly
  consumed, or its item count exactly reached. Report "at most" comparisons as accepting a
  superset.
- Ask whether one valid message can be a proper prefix of another. If yes, a truncated
  stream parses as a complete message and no length check will notice.
- For each container in the format, record whether its prefix is a byte length or an item
  count, and check the code implements the matching machine for each. Mixed formats are
  the norm.
- Where the type/length distinction is not in the header but in an out-of-band schema,
  note that the schema is part of the grammar and is not on the wire; the recognizer
  cannot decide container-versus-string without it, and neither can any specification of
  the format alone.
- Where a format carries both a length prefix and a redundant terminator, find which one
  the code trusts to end the field, and whether the two are cross-checked. Trusting the
  terminator is a second authority for one fact.
- Where a project has a nested length-prefixed format and no usable generator, recommend a
  streaming wrapper that converts nesting to brackets and feeds a context-free parser,
  rather than a hand-written recursive descent over lengths.
- Do not claim that two length-prefix specifications can be shown equivalent. The decision
  procedure available for deterministic context-free languages does not extend here, and
  whether one exists is open.

## Rules

**Rule 1** primarily: the classification of length-prefix formats, the machine they
actually need, and the explicit argument that they do not need a linear-space or
unrestricted machine — so an implementation stronger than a log-space wrapper over a
pushdown machine is over-powered. **Rule 2**: prefix-freeness and online acceptance are
Rule 2 at the framing layer, and the container-stack guard is the concrete instance of
checking before processing content. **Rule 3**: the open decidability of equivalence and
unambiguity for calc-context-free specifications bounds what a differential hunt can
conclude.

## Limits

- Extended abstract. Lemmas 4, 7, 8 and 9 have proof sketches; the circuit-complexity
  result is deferred to a full paper not included here.
- The results are about recognizing *nesting structure*. They assume an oracle that reads
  a header and returns its type `d(h)` and length `ℓ(h)`, that both are computable in
  logarithmic space, and that |h| ∈ O(log ℓ(h)). Where real header parsing is harder than
  that — or, as the paper concedes for protobuf, needs an external schema — the
  assumptions do not hold and calc-EBNF cannot express the format.
- No implementation, no benchmark, no corpus, no vulnerability. Algorithm 4 as a yacc
  wrapper is a proposal.
- Algorithm 3's linear time holds under the uniform cost measure with constant-time stack
  operations; otherwise a factor s(|w|) applies.
- calc-EBNF is described by its own authors as "far from being the end product", with
  global variables and a global stack acknowledged as impractical.
- Heartbleed appears as an illustration in the introduction and Figure 1. Nothing in the
  paper analyses it or claims the construction would have prevented it.
- Emptiness, unambiguity, equivalence and containment for calc-context-free languages are
  open questions the paper raises, not results it delivers.

## Existing coverage

- `context-sensitivity.md` is the direct predecessor: it carries the Grosch/Koenig/Lucks
  pumping-lemma proof that netstrings are not context-free, the accumulator automaton
  recognizing them in linear time and constant extra space, the three conditions (self-
  delimiting length, tagged alternatives, nesting needing a stack of counters),
  non-closure under union, the nesting-bound chain with `8:3:abc,YZ,` and `5:9999:,`,
  Heartbleed as the same shape one layer up, and the netstrings leading-zeros defect. This
  paper is the sequel and cites the same source.
- `grammar-classification.md` has the class/decidability table, "a class is a worst case,
  not a prediction" citing the same predecessor, "type determined by an earlier field",
  and "duplicated authority" — which the redundant-terminator point instantiates.
- `protobuf-format.md` already says the schema is part of the grammar and is not on the
  wire, and that wire type 2 covers bytes, strings, nested messages and packed repeated
  fields indistinguishably. Jakoby et al. reach the same fact from the classification side
  and add that it is what defeats a purely in-band specification of the format.
- `asn1-format.md` covers TLV nesting and unbounded depth.
- `format-design.md` has the weakening ladder and one-authority-per-fact.
- Not covered anywhere: prefix-freeness as a consequence of online parsing, count-prefix
  versus length-prefix as distinct machines, the string-free-subset diagnostic, the
  logDCFL/logCFL placement and the necessity of logarithmic space, the check-at-the-open
  formulation of the nesting bound, and the transform-to-context-free wrapper as a
  recommendation.
