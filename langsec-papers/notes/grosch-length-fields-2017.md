# grosch-length-fields-2017

## What it is

Norina Marie Grosch, Joshua Koenig and Stefan Lucks (Bauhaus-Universität Weimar), "Taming
the Length Field in Binary Data: Calc-Regular Languages," SPW 2017. A theory paper about
the construction that appears in nearly every binary wire format: a field of flexible size
F sent as the pair (|F|, F). Three contributions. First, a pumping-lemma proof that
length-prefix languages are not context-free, worked on Bernstein's netstrings. Second, a
new language class — **calc-regular** — defined by extending regular expressions with a
value-oracle that reads a number from the input and a matching operator that consumes
exactly that many symbols, or that many words. Third, the machines: finite-state automata
with **accumulators**, in three types, with the relationships between them and with the
Chomsky hierarchy worked out. The paper closes with a sketched EBNF-based meta-language
for specifying such formats, worked examples for netstrings, nested netstrings, PNG chunks
and MessagePack, and an appendix surveying twenty-one data serialization formats by which
notation they use. No parser generator was built.

## Claims and figures

**Netstrings are not context-free (Theorem 2, Section III).** A netstring is a decimal
length, a colon, exactly that many bytes, and a final comma; `11:HELLO WORLD,`. The proof
pumps `9^m : letter^n ,` and shows the pumped length prefix grows geometrically while the
pumped body grows arithmetically, reducing to `A² − 2A + 1 = 0` with the only solution
`10^|u| = 1`, contradicting `|u| ≥ 1`. Remark 3 gives the scope:

- (a) generalizes to any base B ≥ 2, replacing the `999…9` prefix by `DDD…D` for the
  largest digit;
- (b) the order of digits in the length representation does not matter;
- (c) the trailing comma does not matter;
- (d) **the proof does not apply to a length field with an upper bound.** A length-prefix
  language with a maximum length is finite, hence theoretically context-free and possibly
  regular. The paper gives ASN.1's bound as N ≤ 2^(8·126) − 1;
- (e) it nonetheless makes practical sense to parse such languages as calc-regular, by
  analogy with arithmetic expressions capped at N bracket pairs — the language is regular
  and the corresponding FSM would be "absurdly large."

Section I and the roadmap state that the proof generalizes to count-prefix notation as
well as byte-length notation.

**Calc-regular expressions (Definition 6, Section IV).** Three new notations: `r.f` reads
a word from L(r) and computes a value f(x) with a *value-oracle* f; `t₁#f` reads a word of
length exactly f(x); `t₂^f` reads the concatenation of f(x) words. Netstrings are
`((digit+):).decimal letter^decimal`. The class is built from prefix-free regular base
cases by concatenation and bracketing only — **union and Kleene star are not in the
definition** except inside a regular subexpression.

**Prefix-freeness (Section IV-B) and why it is a design requirement, not a technicality.**
Subexpressions must be prefix-free so the machine never has to read past the end of a
field and back up before it can call the value-oracle. Hence netstrings fold the colon
into the number: the expression is `((digit+):).decimal`, and the oracle ignores the
non-digit. The failure case is stated sharply: `digit+ digit+` is a well-defined but
**ambiguous** language, because parsing `123` gives no way to decide whether the two
numbers are (12, 3) or (1, 23). The paper notes that classical formal-language theory
hides this by assuming a terminating ⊥ symbol, and that calc-regular expressions
deliberately do not assume one.

**The value-oracle is part of the language (Section IV-D).** "A calc-regular language L(r)
depends on both r and the value-oracles… Changing a value oracle would change the language
L(r), even without changing the expression r." Typical oracles are decimal notation and
big- or little-endian binary.

**Calc-FSMs (Section V).** A Type-1 calc-FSM is a nondeterministic FSM with k
accumulators. An accumulator starts in *string state* holding ε; `store` appends the
current input symbol. On the first `dec`, `count` or zero-comparison the stored word is
replaced by its numeric value via the oracle and the machine enters *numeric state*, where
`dec` and `count` decrement by one and **reject if already zero**. A word is accepted only
if the machine ends in a final state **and every accumulator is zero**. Type-2 is the
deterministic restriction. Type-3 carries calc-regular expressions on its edges with no
accumulator statements and at most one transition into and out of each state.

- Theorem 5: every Type-2 machine is a Type-1 machine.
- **Theorem 6: Type-1 is strictly more powerful than Type-2.** `{aⁱbʲcᵏ | i=j or j=k}` is
  accepted by a Type-1 machine (a nondeterministic choice between two deterministic ones)
  and by no Type-2 machine. So unlike ordinary finite automata, nondeterministic
  accumulator machines cannot be determinized. Section V-B calls this "a heavy drawback"
  and restricts the rest of the paper to Type-2 at best.
- Theorems 7 and 8: Type-3 machines and calc-regular expressions are equivalent, via a
  Floyd–Warshall construction. Algorithm 9 converts Type-3 to Type-2. Whether Type-2 is
  strictly stronger than Type-3 is left as a conjecture.
- Lemma 10 is the class's pumping-lemma analogue: with α accumulators bounded to m values
  and |Q| states, more than m^α·|Q| distinct prefixes must collide. The proof notes in
  passing that "if α ≥ 1, the state space of M₂ is infinite."

**Position relative to the Chomsky hierarchy (Section VI, Figure 3).** Calc-regular
languages are a proper superset of the regular languages and, per the conclusion, are
context-sensitive. They are **orthogonal to the context-free languages**, in both
directions:

- netstrings (N) are calc-regular and not context-free (Theorem 2);
- `aⁿbⁿ` (L) is both — the c-RE is `a.cnt b^cnt`, and `a.cnt b#cnt` also works (Theorem
  11);
- **mixed brackets** (M), the deterministic context-free language `S → 0 | (S) | [S]`, is
  not calc-regular (Theorem 13). After reading n opening brackets a calc-FSM must
  distinguish 2ⁿ possible closings; an accumulator can only be decremented one per symbol,
  so some accumulator is left nonzero and the machine rejects.
- `{aⁱbʲcᵏ | i=j or j=k}`, context-free and not deterministic context-free, is not
  calc-regular (Theorem 12).

The paper says the failure to contain the context-free languages is "good news for us,
because otherwise we would have to expect at least cubic run time… and the computational
equivalence problem would be undecidable."

**Section VI's decidability table**, reproduced because it is compact and load-bearing for
the paper's motivation:

| Class | Word problem | Computational equivalence |
|---|---|---|
| Recursively enumerable | undecidable | undecidable |
| Context-sensitive | exponential | undecidable |
| Context-free | cubic | undecidable |
| Deterministic context-free | linear | decidable |
| Regular | linear, O(1) storage | decidable |

**Closure properties (Section VII).** Theorem 14: closed under **concatenation**. Theorem
15: **not closed under union** — `{aⁱbʲc* | i=j}` and `{a*bʲcᵏ | j=k}` are each
calc-regular, and their union is the language Theorem 12 excludes. Kleene star is
conjectured not closed, with the paper explicitly declining to claim a proof.

**Meta-language (Section VIII).** EBNF-based rather than regex-based, so it can later be
extended toward "calc-context-free." Terminals are `%` plus hex or quoted characters; `:=`
marks a *restricted* production, one using the `(r.f) … (t#f)` or `(r.f) … (t^f)` syntax
or containing a restricted nonterminal. Two constraints carry the class:

- **Constraint 10**: a nonterminal may be used on a right-hand side only if defined in an
  earlier production. This forbids recursion, direct or indirect, and is what keeps the
  base regular.
- **Constraint 12**: a restricted production must not use union or Kleene star (and `r+`
  counts as Kleene star).

Worked specifications: netstrings; nested netstrings as `pf-number.decimal, (netstring,
byte*)#decimal, ","`, where the `#decimal` "formally rules out the acceptance of a
netstring whenever the inner netstring exceeds the outer one, as in the attack package
`5:9999:,`"; PNG chunks as `(byte^4).big-endian, chnk-type, byte#big-endian, chksum`; and
MessagePack `str16`, `str32` and an array using count-prefix notation.

**The MessagePack limitation (Section VIII-D), which is the paper's own frontier.** An
array holding strings that may be *either* `str16` or `str32` requires the union `a-str :=
(str16 | str32)`, which **violates Constraint 12 and cannot be written in the
meta-language.** Removing the constraint would admit languages "which we do not know how
to parse efficiently," referring back to Theorem 6, and the paper says "we do not consider
this approach advisable." What it does say is that MessagePack identifies these constructs
by distinct leading type bytes (`%D9`, `%DB`, `%DC` in its examples), that "the union of
such calc-regular languages should be easy to parse," and that relaxing — not removing —
Constraint 12 to admit tag-disjoint unions "may be an interesting research direction to
explore, in the future."

**Unlimited nesting (Section VIII-E).** Most serialization languages support arbitrarily
deep nesting; Constraint 10 forbids modelling it, and "calc-regular languages almost
always fail when it comes to unlimited nesting, cf. Theorem 13." Footnote 8 gives the
exception: set a = `(` and b = `)` and `aⁿbⁿ` is calc-regular. So nesting of a *single*
container type is in the class; nesting where the closer must match *which* opener was
seen is not. Defining "deterministic calc-context-free languages" is named as future work.

**Two remarks on the PNG example.** "The CRC-check is not part of our language definition.
A PNG-chunk can be rejected due to a CRC-failure, even if it is syntactically correct."
And `byte^4` is constant length and therefore trivially prefix-free.

**Heartbleed as the motivating bug (Section I-A).** A heartbeat package is a type field, a
length ℓ, a challenge of length ℓ, and padding; the bug was the absent bounds check, so a
short packet with a large ℓ returns almost ℓ bytes of B's memory. The paper's emphasis is
process rather than arithmetic: the bug "had been introduced into the OpenSSL sources by a
programmer, survived an independent code-review by one of the core maintainers, and made
it into version 1.0.1," and took two years to find — "this should not be left to human
programmers and reviewers." Section VIII repeats the point about its own tool: the
specification does not make Heartbleed go away, but "if we use an automated tool to turn
the specification into a parser, we have to take care only once, when implementing the
tool."

**Netstrings' security claim (Section I-B).** Bernstein motivates netstrings by security
and claims "it is very easy to handle netstrings without risking buffer overflow." The
paper: "This is true for unnested netstrings. But for nested ones, the need for bounds
checking is back." Netstrings can be nested, and lacking type fields the receiver must
know the nesting depth in advance. The heartbeat example encodes as `8:3:abc,YZ,`; the
attack as `5:9999:,`. Separately: N must be written without leading zeros except for the
empty netstring `0:,`, a unique encoding is "security-wise beneficial," and "even the
sample code from [Bernstein], which we would consider the reference implementation, fails
to reject netstrings with leading zeros."

**Critique of attribute grammars (Section I-E).** Underwood and Laib's 2012 chunk-based
file format work used attribute grammars whose attribute rules are C fragments. The
paper's objection is threefold: Turing-equivalent attribute rules are overkill for the
simple structure these formats have, they violate the least-power principle from Sassaman
et al., and the approach is bound to one programming language and generates only the
*receiver's* code — "a declarative approach might also be useful to generate or at least
verify the sender's code."

**Appendix survey.** Twenty-one serialization formats classified by notation — LPre
(length-prefix), CPre (count-prefix), EPost (end-postfix) — for strings and for
containers:

| Format | Strings | Containers | | Format | Strings | Containers |
|---|---|---|---|---|---|---|
| Apache Avro | LPre | CPre | | GVariant | EPost | EPost |
| ASN.1 | LPre | LPre | | JSON | — | EPost |
| Bencode | LPre | EPost | | KMIP | LPre | — |
| Binn | LPre | CPre | | MessagePack | LPre | CPre |
| BSON | LPre | LPre | | Netstring | LPre | — |
| Cap'n Proto | EPost | EPost | | OGDL | end-postfix | — |
| CBOR | LPre | EPost | | OpenDDL | — | EPost |
| Colfer | LPre | — | | smile | LPre | EPost |
| D-Bus | LPre+EPost | LPre | | s-expression | EPost | EPost |
| Fast Infoset | LPre | LPre | | thrift | LPre | LPre |
| google protobuf | LPre | LPre | | XDR | LPre | CPre |

The conclusion drawn: most such languages use length- or count-prefix notation and are
thus not context-free. The appendix also notes that a count prefix gives no byte bound —
"if the sizes of the elements are not known in advance, the number of the elements does
not allow to compute the number of bytes to store the container" — and that decimal length
representations, netstrings' apparent oddity, avoid endianness issues and ease
interoperable implementations, with human readability useful for debugging. Early
FORTRAN's Hollerith constants (`11HHELLO WORLD`) are a netstring with `H` as the separator
and no terminator.

## Generalizes

**Length prefixing leaves the context-free class.** This is the correction to the reflex
placement of TLV formats, and it holds for any base, any digit order, with or without a
terminator, and for count prefixes as well as byte lengths — provided the length is
unbounded.

**Leaving the class is not the problem.** The class is a worst case; the machine the
format actually needs is a finite automaton with a few counters. An audit that reports
"context-sensitive" and then reports intractability has drawn the wrong conclusion.

**The recognizer's shape is a counting automaton.** A counter loaded from the input,
decremented per unit consumed, rejecting on decrement-below-zero, and **required to be
exactly zero at acceptance**. That end-state check is the part implementations skip. Code
computing `end = ptr + len` and comparing pointers is the same automaton written in
pointer arithmetic, which is where the bugs are.

**Length fields must be self-delimiting.** Fixed width, or terminated by a symbol outside
the alphabet the length is written in — the prefix-freeness requirement. Two adjacent
variable-length numeric fields with no delimiter are ambiguous, full stop, and no
implementation can be correct about them.

**The grammar alone does not determine the language; the integer-decoding function is part
of it.** Two implementations agreeing on the structure and differing on endianness, on
leading zeros, on signedness, or on whether a length counts the header accept different
languages while appearing to share a specification. That is a differential hiding inside
an agreement.

**Alternation must be decided before any length is read.** The class is closed under
concatenation and not under union, so a choice between two cheap-to-recognize length-
prefixed constructs is not itself cheap. A leading tag byte that decides the branch keeps
the cost down; trial parsing with backtracking does not.

**Nondeterminism is not free here.** Unlike ordinary finite automata, accumulator machines
cannot be determinized — Type-1 is strictly stronger than Type-2 — so "add a counter to
the regex engine and let it backtrack" is a genuinely more expensive machine and not an
implementation detail.

**Nesting is a separate power from length prefixing, and matched nesting is a third.**
Repeated nesting of one container type is still counter-recognizable (`aⁿbⁿ`); nesting
where the closing token must match which opening token was seen is not, and needs a stack.
So the audit question is not "does it nest" but "must the reader remember *which*
container it is closing."

**A checksum is not a grammar constraint.** An artifact can be syntactically valid and
rejected on integrity, and the two rejections are different events with different
meanings. Anything reporting "parse failure" that conflates them is losing information.

**Generate the writer, not only the reader.** A declarative format specification can
produce, or at least verify, the sender's code; a specification whose semantics live in
target-language code fragments can only produce the receiver's.

**A count prefix is not a length prefix.** A count bounds the number of elements and says
nothing about bytes, so a count-prefixed container cannot be skipped or bounds-checked
without parsing every element in it.

**A security argument can be sound about a design and false about every implementation of
it, including the designer's.** Netstrings' overflow-immunity claim holds unnested and
fails nested; its canonical-encoding rule is absent from its own reference implementation.

## Specific

Netstrings themselves, the Hollerith-constant history, the PNG chunk layout and its four
critical chunk types, MessagePack's `%D9`/`%DB`/`%DC` type bytes, and ASN.1's 2^(8·126) −
1 length bound. The proof machinery — the specific pumping construction, the
Floyd–Warshall conversion of Type-3 to Type-2, Lemma 10's counting argument — is internal.
The meta-language syntax is explicitly a sketch and should not be recommended as a
notation to anyone; it has no implementation.

## Audit actions

- For any length-prefixed format, ask whether **the counter exists as a value** or only as
  the difference between two pointers, and whether **anything checks it at the close**
  rather than only at the open. Decrement-below-zero and nonzero-at-end are the two
  rejection conditions the machine has; find both in the code.
- Grep every site that reads a length and ask **what upper bound it was compared
  against.** "The buffer size" is a fact about the reader's memory; "the bytes remaining
  in the enclosing container" is a fact about the input. Nested lengths need the second.
- Check whether every length field is **self-delimiting**: fixed width, or ended by a
  symbol not in the length's own alphabet. Two adjacent variable-width numeric fields is a
  finding on its own.
- Find the **value-oracle** — the function turning bytes into a number — and check that
  both ends of a protocol use the same one. Endianness, decimal versus binary, leading
  zeros, signed versus unsigned, and units are all part of the language definition.
- Ask whether the format **canonicalizes the length representation** and whether the code
  enforces it. Leading zeros are the netstring case; multi-byte-encoded small integers are
  the general one.
- For every alternation in a binary format, ask **what decides the branch, and how
  early**. A leading tag consumed before any length is read is cheap; anything resolved by
  trying a branch and rewinding has left the class and needs to be reported as
  backtracking on attacker-controlled input.
- For nesting, ask whether the reader must remember **which** container it is in. If yes
  it needs a stack, the depth must be bounded by the format rather than by whatever the C
  stack survived in testing, and the bound must be written down.
- Distinguish **count prefixes from length prefixes** in the report. A count gives no byte
  bound, so a count-prefixed container cannot be skipped without parsing it, and any code
  that computes a byte size from a count is assuming a fixed element size.
- Check that **integrity failures and syntax failures are separate outcomes** in the code
  and in the logs, and that a CRC or signature check does not stand in for a grammar
  constraint.
- Where a grammar exists, ask whether **the serializer is generated or checked against it
  too**, or only the parser. A hand-written writer beside a generated reader is a
  differential inside one codebase.
- Use the appendix table to **triage an unfamiliar serialization format**: which of
  strings and containers is length-prefixed, count-prefixed or terminated tells you which
  of these checks apply before any code is opened.
- Answer "our length field is only four bytes, so the language is regular" with Remark
  3(d)–(e): true, the language is finite, and the automaton is astronomical, so the
  recognizer anyone writes is the one for the unbounded language and should be audited as
  such.

## Rules

Rule 1 is the paper's whole motivation — it is an argument that the right machine for a
length field is a finite automaton with counters rather than anything stronger, and its
critique of Turing-equivalent attribute rules in a *specification* is the least-power
principle applied one level up. Rule 2 in the accumulator-zero acceptance condition: the
machine has not accepted until every open container has been closed exactly, which is full
recognition before processing stated as an automaton property, and Heartbleed is what its
absence looks like. Rule 3 in the decidability table's second column, which is why the
paper cares about staying below deterministic context-free, and in the value-oracle
observation, where two parties can share a grammar and still accept different languages.

## Limits

- **The non-context-freeness result requires an unbounded length.** Remark 3(d): with a
  maximum length the language is finite, hence context-free and possibly regular. Every
  real binary format with a fixed-width length field is in that case. The paper's answer
  is pragmatic (3(e)), not formal.
- **No complexity theorem.** The paper claims calc-regular languages are "almost as easy
  to parse as regular languages" and never proves a time or space bound. There is no
  linearity theorem and no space analysis; the accumulators hold unbounded integers, and
  Lemma 10 notes that "if α ≥ 1, the state space of M₂ is infinite." Any claim of "linear
  time in constant space" is an extrapolation, not a citation.
- **No implementation.** No parser generator was written, the meta-language is called
  "quite sketchy" by its authors, and the examples are hand-written.
- **Two conjectures left open**: that Type-2 is strictly more powerful than Type-3, and
  that calc-regular languages are not closed under Kleene star. Theorem 15 proves
  non-closure under union for two specific languages and the paper says explicitly that
  this "does not imply anything for the specific Lᵢ from the definition of the Kleene-star
  operation."
- **The class does not cover most real formats as it stands.** Tagged unions (Section
  VIII-D) and unlimited nesting (Section VIII-E) are both outside it, and both are
  ubiquitous in the serialization formats the paper's own appendix surveys. The paper is
  honest that these are the frontier and proposes relaxations as future work.
- The class is orthogonal to the *context-free* languages specifically. It is a proper
  superset of the regular languages and, per the conclusion, is context-sensitive, so it
  is not orthogonal to the hierarchy as a whole.
- No security evaluation, no corpus, no bug found, no measurement of anything. Heartbleed
  is motivation and the specification sketch is not claimed to prevent it — only to move
  the bounds check into a tool that is written once.
- The appendix table is compiled from a Wikipedia comparison page (January 2017) and
  format documentation, not from implementations, and has gaps (JSON strings, KMIP
  containers, Colfer containers, Netstring containers, OGDL containers, OpenDDL strings).
- The MessagePack type-byte assignments in the paper's examples do not match the
  MessagePack specification's own naming (`%D9` is labelled `str16` there with a two-byte
  length field). Cite the paper's argument, not its byte constants.

## Existing coverage

`context-sensitivity.md` is largely built on this paper and cites it in `## Sources`
(211–215); `grammar-classification.md` cites it too (184–187) and `reporting.md:55–56`
carries its calibration without naming it. `bibliography/resolutions.md` resolves
`context-sensitivity.md` lines 36–40, 42–50, 62–68, 69–75, 76–80, 86–89 and 98–104 to this
id.

What rests on it, checked against the paper:

- `context-sensitivity.md:36–40`, the pumping-lemma result and its generalization "to any
  base, any digit ordering, and to count prefixes as well as byte lengths" —
  **supported**, Theorem 2 with Remark 3(a)–(c) and the Section I roadmap.
- `context-sensitivity.md:39–40`, "Length prefixing is not a decoration on a context-free
  format. It leaves the class." — **overstated by omission.** Remark 3(d) says the proof
  does not apply to a bounded length, and a bounded-length language is finite. The
  sentence is exactly right for netstrings and not for a four-byte PNG chunk length. The
  tree already contains the fix, in `grammar-classification.md:48–53` ("Bounding a field
  does not lower the class in any useful sense… ASN.1 caps a length at 2^1008 − 1"), which
  is Remark 3(d)–(e) restated correctly and with the paper's own ASN.1 number — 2^1008 =
  2^(8·126). A one-clause cross-reference from `context-sensitivity.md` to that paragraph
  would close it.
- `context-sensitivity.md:42–45`, accumulators as "registers loaded with a value read from
  the input, decremented once per byte consumed, and required to be zero at acceptance" —
  **supported**, Definition 7, which also has the reject-on-decrement-below-zero condition
  the sentence omits and which is worth having.
- `context-sensitivity.md:45`, "Recognition is linear time in constant extra space" —
  **not found in this source.** The paper's claim is the weaker "almost as easy to parse
  as regular languages" (abstract, conclusion); it proves no complexity bound, and Lemma
  10 observes the state space is infinite once there is an accumulator. The accumulator
  holds a number up to N, so the honest statement is O(log N) bits per open container.
  Proposed repair: "Recognition costs one pass and one counter per open container, which
  is why the paper calls these languages almost as easy to parse as regular ones."
- `context-sensitivity.md:47–50`, "The class these formats occupy is orthogonal to the
  Chomsky ladder rather than above it: netstrings are counter-recognizable and not
  context-free, matched mixed brackets are deterministic context-free and not
  counter-recognizable, and aⁿbⁿ is both" — **the three examples are supported exactly**
  (Theorems 2, 13, 11, and Figure 3, whose caption is "Orthogonality of calc-regular and
  context-free languages"). "Orthogonal to the Chomsky ladder" is **loose**: the class is
  orthogonal to the context-free languages, but it is a proper superset of the regular
  languages and a subset of the context-sensitive ones, so it does sit on the ladder.
  Proposed repair: "orthogonal to the context-free languages rather than above them." Note
  also that `counter-recognizable` is the tree's rename of the paper's `calc-regular`; the
  mapping is worth keeping recorded somewhere, since the paper's term is what anyone
  searching the literature will find.
- `context-sensitivity.md:52–58`, the counting automaton as the shape to compare code
  against, and `end = ptr + len` as that automaton in pointer arithmetic — the skill's own
  reading, consistent with Definition 7 and not stated by the paper.
- `context-sensitivity.md:62–68`, self-delimiting length fields, netstrings folding the
  colon into the number, and `123` reading as (1, 23) or (12, 3) — **supported**, Section
  IV-B, including the paper's motivation (avoid reading one character past the last digit
  before calling the oracle) and its word for the defect, ambiguity.
- `context-sensitivity.md:69–71`, "closed under concatenation but **not under union**" —
  **supported**, Theorems 14 and 15.
- `context-sensitivity.md:72–75`, "MessagePack stays inside it by giving `str16`, `str32`
  and `array16` distinct leading type bytes, so the alternation is decided by one byte
  before any length is read" — **overstated, and the paper says the opposite about the
  first half.** Section VIII-D presents exactly this MessagePack case as the one it
  **cannot** express: `a-str := (str16 | str32)` "violates Constraint 12," and the paper
  declines to remove the constraint because that would admit languages "which we do not
  know how to parse efficiently." What it does say is that distinct type prefixes mean
  "the union of such calc-regular languages should be easy to parse," and that relaxing
  Constraint 12 to admit them is future work. The audit advice — tag your alternatives so
  one byte decides — is the paper's own observation and is good; the claim that
  MessagePack is therefore inside the class is not. Proposed repair: "A tagged union is
  outside calc-regular as defined — Constraint 12 forbids union in a restricted production
  — but Grosch, Koenig and Lucks single it out as the case a relaxed definition ought to
  admit, because MessagePack's distinct leading type bytes for `str16`, `str32` and its
  array decide the branch before any length is read. An alternation resolved by trial
  parsing, or by reading ahead past a length field to see which branch fits, is the
  finding."
- `context-sensitivity.md:76–80`, "Unbounded nesting is not in the class — mixed brackets
  are the counterexample — so a format with both length prefixes and unbounded nesting
  needs a *stack* of counters" — **supported on the exclusion** (Theorem 13, Section
  VIII-E), and the stack-of-counters conclusion is the skill's own inference; the paper
  says only that "calc-context-free" is future work. One qualification is missing and
  matters for the audit action: footnote 8 exempts single-container-type nesting, since
  `aⁿbⁿ` with a = `(` and b = `)` is calc-regular. What forces a stack is having to
  remember *which* opener a closer must match.
- `context-sensitivity.md:84–89`, the nesting bound as a chain, with `8:3:abc,YZ,` as the
  well-formed nested netstring and `5:9999:,` as the attack, and Heartbleed as the same
  shape one layer up — **supported**, Section I-B verbatim on both strings and Section I-A
  on Heartbleed.
- `context-sensitivity.md:98–104`, netstrings' overflow-immunity claim holding only
  unnested, and Bernstein's own sample code failing to reject leading zeros —
  **supported**, Section I-B, both quoted almost exactly.
- `grammar-classification.md:33–37`, "Length-prefixed formats are the instance that
  matters — provably not context-free, and still recognizable in linear time by a finite
  automaton with counters" — the non-context-freeness is **supported**; "in linear time"
  carries the same unsupported complexity claim as `context-sensitivity.md:45`.
- `grammar-classification.md:48–53`, the bounded-field paragraph — **supported**, Remark
  3(d)–(e), and it is the only place in the tree that states this correctly. Its `##
  Sources` entry for this paper (184–187) does not mention it; it should, since 2^1008 − 1
  is the paper's number.
- `reporting.md:55–56`, "a class is a worst case, and some context-sensitive formats —
  length-prefixed ones especially — are cheap to recognize" — **supported** as the paper's
  framing, with the same caveat about what "cheap" is licensed to mean.

Nothing found that is misattributed, and no figure wrong. Three claims need repair: the
unqualified "it leaves the class," the linear-time-constant-space complexity claim, and
the MessagePack sentence.

Not in `references/` anywhere, from grepping for CRC, serializer, MessagePack,
count-prefix and the format names: **Theorem 6**, that nondeterministic accumulator
machines cannot be determinized, which is why an alternation resolved by backtracking is a
real cost rather than a style objection; the **value-oracle as part of the language
definition**, which is a differential source the tree has no entry for; the
**count-prefix-gives-no-byte-bound** point (`context-sensitivity.md:120–121` asks whether
the length is in units the reader agrees with, which is adjacent but weaker); the
**CRC-is-not-part-of-the-grammar** distinction (`grammar-classification.md:124–127` covers
checksum *coverage* mismatch, a different issue); the argument for **generating or
verifying the writer** from the same specification; the **decidability table's cost
column** (`grammar-classification.md`'s table has validity and equivalence but not the
O(n³)/exponential parse costs in the paper's form); the **single-container-type nesting
exemption**; and the **appendix survey of twenty-one serialization formats**, which would
be directly usable for triage and which no format file in the tree draws on —
`cbor-format.md` and `protobuf-format.md` exist and neither carries the classification.
