# bieschke-automated-encoders-2017

## What it is

Tobias Bieschke, Lars Hermerschmidt, Bernhard Rumpe and Peter Stanchev (RWTH Aachen and
AXA), "Eliminating Input-Based Attacks by Deriving Automated Encoders and Decoders from
Context-Free Grammars," SPW 2017. McHammerCoder generates a matched parser and unparser
from a single grammar, and — the new part relative to the group's earlier work, where the
encoding had to be written into the grammar by hand ([[hermerschmidt-unparsers-2015]]) —
*derives* the encoding the unparser must apply from the grammar itself. The grammar
language is MontiCore's, extended with binary symbols, offsets and named length fields;
the generated parser is built on Hammer. Evaluated on a binary DNS request grammar
differentially against Bind, and on a reduced HTML/JavaScript grammar against three web
application scanners.

## Claims and figures

- The four conditions the paper works from (Section III): valid input and output are
  defined by a deterministic context-free grammar; the parser rejects everything outside
  that language; the program uses only the parts of the parse tree meant to vary; and for
  every parse tree `t`, `parse(unparse(t)) = t`. The fourth is called the *parsing
  round-trip* and is the paper's subject.
- Encoding correctness properties, taken from coding theory (Section III): *uniquely
  decipherable*, one decoding per encoded message; *instantaneous*, no encoded word
  appearing as a prefix or suffix of another; and *secure*, meaning every keyword the
  lexer could misinterpret for a given token type is encoded, "including pre- and
  postfixes of the keywords."
- **The keyword-parts argument (Section V), which is the paper's sharpest result.** Three
  parse-tree leaves holding `foo<`, `p>bar<` and `/p>fuu` contain no keyword between
  them, and unparse to `foo<p>bar</p>fuu`, which reparses into a different tree because
  `<p>` and `</p>` are keywords of the language. An escaper that escapes whole keywords
  is therefore unsound; every substring a keyword can be split into must be encoded too.
- The derived encoding scheme (Section V-A). Extract the keywords and all their parts;
  extract the *free symbols*, those a token rule permits; form the *usable symbols* per
  token type by removing any free symbol that is or begins a keyword there. Choose two
  usable symbols, one as an escape symbol; number every keyword and keyword part; write
  each number in binary over the two symbols. One encoding is generated per token type,
  because "it is seldom the case that one encoding is able to fit in all possible contexts
  of a given language without causing vulnerabilities." Each generated encoding is then
  checked to confirm it still parses as the token type it is for; if not, another symbol
  pair is tried, and if no pair works, no encoding exists under the scheme. For the
  languages tested a valid encoding was found whenever a token had at least two usable
  symbols. Listing 6 gives the 22 rules generated for a six-keyword reduced HTML grammar,
  each a seven-symbol sequence over `A` and `B`.
- The checker and the encoder/decoder asymmetry (Sections V-A and V-B, Figure 1). A node
  needs encoding only if it fails to reparse as its own token type, or contains the escape
  symbol, or contains a keyword part; so the encoder runs selectively, but the decoder
  runs on every token because it cannot know which were encoded. That forces the escape
  symbol to be encoded unconditionally: their example is `<p>ABBBBAB</p>`, where the data
  node decodes to `<p>` and produces "an injection caused by the decoder itself."
- Decode exactly once (Section V-B). If the decoder decodes as often as it finds a match,
  `<p>ABBBBAB</p>` becomes `<p><p></p>`, which is not the original tree and breaks
  bijectivity. Encoding and decoding must each be applied exactly once and in the same
  rule order; decoding uses a sliding window the width of an encoded word, because a naive
  replace-all decodes the encoding of `<b>AA` to `<bAB/p>`.
- Binary grammar extensions (Section IV-A): `uintX`/`intX` for 8, 16, 32 and 64 bits;
  `ubitsX`/`bitsX` for any width from 1 to 64; value and range constraints written
  `uint8[5 .. 20]`; byte-order suffixes `.LE` and `.BE` with a settable default (little-
  endian if unset); and binary rules that reinterpret a bit sequence as a typed value.
- Offsets (Section IV-A), declared as a linear function `m·x + b` over the parsed value
  and interpreted as a number of bits, with the base being the start of the input, the end
  of the input (selected by the sign of `m`), or the offset value's own position when
  marked `local`. ZIP is the motivating example: a directory at the end of the file
  pointing back into it.
- Length fields (Section IV-A) are *named*, and the scoping rule is that every length
  field name is unique and the data fields it governs must be subrules of the rule that
  declares the length. That is what stops a parser being asked to use a length it has not
  yet parsed. The authors note that length fields "allow even more complex language
  definitions than offsets," and that Hammer's own length-prefix combinator only covers
  the case where the data immediately follows the length.
- Parse tree, not AST (Section IV-B). MontiCore's AST drops data the application does not
  need — whitespace being the example — which makes unparsing ambiguous, so McHammerCoder
  unparses from the parse tree instead.
- DNS evaluation (Section VI). 60,000 valid and invalid DNS requests generated by
  PeachFuzzer produced no crashes or hangs. Roughly 20% of them were accepted by Bind,
  used as the mature reference implementation, and for every generated request the
  generated parser accepted exactly when Bind accepted and rejected exactly when Bind
  rejected.
- HTML/JavaScript evaluation (Section VI). A web application produced its output through
  the generated unparser and was attacked with ZAP at insane strength with the reporting
  threshold set to low, IBM AppScan, and FuzzDB. ZAP reported no injections; AppScan
  reported an MHTML cross-site scripting finding the authors judge a false positive
  because the application serves XHTML; all FuzzDB XSS and XML attack strings were
  encoded and prevented. Several format-string strings were not encoded but were rejected
  by the unparser with stuff-in stuff-out disabled, and were encoded with it enabled.
  Comparing the parse tree that was unparsed against the tree recovered by parsing the
  output showed no difference for any attempt.
- Cost (Section VI). The HTML/JavaScript grammar generated 21 encoding rules with
  stuff-in stuff-out disabled and 65,485 with it enabled. Encoding a 49-byte HTML message
  took 14.41 ms with the 21 rules and decoding added 0.17 ms; with SiSo enabled the same
  message took 253.92 ms to encode and 158.58 ms to decode.
- SiSo, self-criticized (Section V-B). Generating an encoding for symbols the grammar does
  not use at all makes arbitrary data survive the round-trip, but then "the PT contains
  data that is not defined within the grammar and therefore probably unexpected by the
  developer of the receiving program. This is contradictory to the LangSec approach of
  rejecting unexpected input within the parser and puts the burden of correctly handling
  such data again onto the developer."
- Open problem (Section VII): parser differentials. The derived encoding is correct
  against the McHammerCoder parser for the same grammar and says nothing about a different
  parser — a browser, say — reading the same message. The authors name solving this as
  what would "provide interoperability of the encoding with existing parsers."

## Generalizes

**Output construction is recognition's mirror and takes the same treatment.** The check
`parse(unparse(t)) = t`, run over trees the program assembles with attacker-controlled
data in the leaves, is a different test from the round-trip idempotence already in
`differentials.md`, which starts from an input the parser accepted. This one starts from a
tree the program built, which is where injection lives.

**Escaping must cover keyword substrings, not keywords.** Directly checkable against any
hand-written escaper: for an HTML-emitting one, does it handle `<`, `>`, `</`, `<p`, `p>`
and the rest of the closure, or only the characters someone thought of? The failure mode
is adjacency — two fields each holding a fragment that concatenates into a keyword at the
boundary — which is invisible to any per-field review.

**A decoder that runs unconditionally is a parser, and it can create structure that was
never sent.** Wherever data passes through a decode step on the way in, ask what happens
to content that already looks encoded, and whether the decode can run twice. Decoding once
and decoding to a fixed point are different languages, and "decode while anything still
matches" is never right.

**Encoding and decoding must apply the same rules in the same order, with a window.**
Replace-all is not the inverse of replace-all.

**An AST that discards separators, whitespace or ordering cannot be unparsed
unambiguously.** Any signing, re-emission or proxying path that reconstructs output from
an AST has already lost information the receiving parser will use. Parse tree in, parse
tree out.

**Scoping a length field to the subtree of the rule that declares it** is a discipline any
format or IDL can adopt, and it is what makes a length parseable in one pass without
forward references. It is the design-side answer to the non-local length-value problem.

**Differential evaluation against a mature reference implementation, verdict by verdict,
is a reusable evaluation shape** — and reporting the fraction the reference accepted (20%
here) is what makes an agreement number mean anything.

## Specific

The two-symbol binary encoding, the escape-symbol search loop and the generated tables are
McHammerCoder's, as is the MontiCore syntax (`binary`, `offset`, `.L{name}`/`.D{name}`,
`.LE`/`.BE`). The timing numbers are one 49-byte message, one grammar, one Java
implementation, and mean nothing beyond the SiSo-to-non-SiSo ratio. The scanner outcome is
about one web application built specifically to be unparsed through the tool.

## Audit actions

- Where code builds structured output containing attacker-controlled data — HTML, SQL, a
  log line, a wire message, a filename — find the function that combines them and ask
  whether it escapes keyword *substrings* or only characters. List the format's keywords,
  split each into every prefix and suffix, and check the escaper against that list.
- Recommend the round-trip assertion as a test: build the structure, emit it, reparse it,
  compare trees. A difference is an injection whether or not a scanner calls it one, and
  the comparison is on trees rather than strings.
- Find every decode step on an input path and ask whether it runs on data that may already
  contain its own escape marker, and whether it can run more than once. Grep for loops
  around a decode call and for conditions of the form "while something still matches."
- Where output is reconstructed from an AST rather than a parse tree, ask what the AST
  dropped and whether the receiver's parser is sensitive to it.
- Where a generator or IDL claims to be context-free and supports offsets and length
  fields, say so in Step 2: those extensions are the context-sensitivity of
  `context-sensitivity.md`, and the resulting recognizer is not a pushdown automaton.
- When an escaping or encoding layer is offered as the fix, ask which parser it is correct
  against. The paper's own answer is: its own, and no other.

## Rules

Rule 3 above all. The round-trip condition is the composition requirement written for one
specific pair — the unparser and the parser must agree about the message — and the paper's
own open problem is that agreement with a third parser does not follow. Rule 1 in the
deterministic-context-free requirement, and in the SiSo self-criticism: SiSo makes the
round-trip total by admitting data the grammar does not define, which widens the accepted
language and hands the receiver unrecognized content. Rule 2 only indirectly, through the
requirement that the parser reject everything outside the grammar.

## Limits

- No proof. "Since proving correctness of the generated (un)parser is out of scope of this
  work" (Section VI). The evidence is fuzzing, one differential against Bind, and three
  web scanners.
- The DNS result establishes verdict agreement with Bind on 60,000 Peach-generated inputs,
  about 20% of them valid. It says nothing about inputs Peach does not generate, nothing
  about parse *trees* as opposed to accept/reject verdicts, and it is one format.
- The HTML result is three scanners against one purpose-built application. No scanner
  finding is evidence of absence, and the authors' own AppScan result is a false positive,
  which measures the instrument rather than the system.
- The encoding scheme is not guaranteed to exist. It needs at least two usable symbols per
  token type, and success is reported only "for the languages that were tested."
- Interoperability is unsolved and the authors say so: a message encoded for the
  McHammerCoder parser is not thereby safe for a browser.
- SiSo is a functionality feature the authors themselves identify as against the
  principle, and its cost is large — 65,485 rules, and 253.92 ms to encode 49 bytes.
- Performance figures are single measurements with no variance, no hardware description,
  and no baseline against a hand-written escaper.
- Nothing addresses grammars whose keyword set is large or overlapping, where the
  keyword-parts closure could blow up. The evaluated HTML grammar has six keywords and
  produced 22 encoding rules; the scaling is not characterized.

## Existing coverage

`differentials.md` has round-trip idempotence, byte-level canonicality, and the parse-tree
differential as the frame — all of them starting from an input the parser accepted. The
output direction, a tree the program built and then unparsed and reparsed, is not there,
and neither is the observation that this is the test for injection specifically.

`format-design.md`'s in-band signaling section already ends at "where an escaping rule is
unavoidable, make it part of the grammar and generate its recognizer, never a hand-written
escape function called by convention at each site." This paper is the worked argument for
that sentence, and the keyword-substring closure is the part of it that is not stated
anywhere in `references/`.

`shotgun-parsers.md` myth 2 rejects escaping as string replacement and cites the Reddit
comment bomb; the sliding-window requirement and the decode-exactly-once result are the
mechanism behind that myth and are not spelled out there. `weird-machines.md` carries the
same comment-bomb example as an escaping round-trip turned into a machine.

`context-sensitivity.md` covers non-local length-value fields, "'Offset' is not one word,"
reference cycles and the nesting bound, but has no design rule scoping a length field to
the subtree that declares it. `trust-chains.md` covers offset-directed parsing, where the
declarative linear-function offset is a way of keeping the chain in the grammar rather
than in code.

`parser-combinators.md` and `peg-packrat.md` cover Hammer and Nail, the
grammar-as-artifact argument, and data-definition languages; a generator emitting both
directions from one grammar belongs beside that last section. Grepping `references/`
finds no mention anywhere of unparsers, pretty-printers, or the round-trip property as a
design condition.
