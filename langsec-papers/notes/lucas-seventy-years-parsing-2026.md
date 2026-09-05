# lucas-seventy-years-parsing-2026

## What it is

Lucas, Anantharaman and Smith (Dartmouth and Narf Industries) systematize the language
classes that seventy years of parsing practice has produced but that a Sipser-based theory
course does not cover, place them in one hierarchy with proof sketches, tabulate their
decidability, closure, runtime and construct-expressing properties, and then classify
eleven real formats and survey ten parsing tools against the result. The classes covered
are finite, regular, Dyck-k and finite Dyck-(k,m), visibly pushdown, LL(k), LR(k), context
free, parsing expression grammars, calc-regular, finite concatenation, context sensitive,
and Turing complete. Four tables carry the practical content: decidability of equality,
structural equivalence and emptiness per class; closure under union, intersection,
negation, concatenation and Kleene star; recognition and validation runtimes; and which
classes can express five constructs found in real formats — the length field, the reverse
length field, seek, skip and heredoc. The authors state that their proofs are sketches
"lacking mathematical rigor" and that all follow directly from cited results; the
contribution is collection, uniform notation, and a map of what is still open. Because
several cells are open questions that will close, the results are maintained in a git
repository rather than only in the paper.

## Claims and figures

- **Decidability (Table 1).** Equality of two grammars is decidable for Finite, Regular,
  VPGs, LL(k) and LR(k); undecidable for CFLs and PEGs; open for FC. Emptiness is
  decidable through CFLs and undecidable for PEGs and FC. **Structural equivalence — do
  two grammars produce the same parse tree, not merely accept the same strings — is
  decidable for CFGs even though language equivalence is not** (Section 5.1.2, citing
  Paull and Unger 1968). It is also decidable for Regular, VPGs, LL(k) and LR(k). It is
  marked N/A for FC, which produces no parse tree, and for PEGs, where the authors say the
  notion of a parse tree is "muddled" because the same data can be consumed by a
  nonterminal, ignored by an And construct, and then consumed again, so different
  formalisations of the question give different answers.
- **Closure (Table 2).** VPGs are closed under union, intersection, negation,
  concatenation and Kleene star — with union, intersection and concatenation holding only
  when the two grammars share the same pushdown alphabet, and the authors noting that with
  different call/return partitions the result is likely not a VPG at all. CFLs are not
  closed under intersection or negation. LL(k) is *anti*-closed under negation: the
  complement of an LL(k) language is never LL(k). PEGs are closed under union,
  intersection and negation, with concatenation and Kleene star open — they are closed
  under the greedy star. CalcReg is not closed under union.
- **Runtimes (Table 3).** Recognition against validation of an offered parse: LR(1) O(n) /
  O(n); CFLs O(n³) / **O(n)**; CSGs O(2ⁿ) / O(2ⁿ); PEGs O(n) / O(n); CalcReg O(n) / O(n);
  FC O(2ⁿ) / polynomial. The gap for CFLs is Chomsky-Schützenberger — verifying a parse of
  a context-free grammar reduces to intersecting a Dyck language with a regular expression
  — and the authors note the corollary that for any CFG there is a VPG that verifies its
  parses.
- **Constructs (Section 5.4, Table 4).** Five constructs, formally defined: LEN(L,D,f) =
  {xy | x ∈ L, y ∈ D, f(x) = |y|}; REVLEN = {yx} with the same condition; SEEK(O,D,f)
  parses D at *absolute offset* f(x) rather than at the current position; SKIP(O,D,f) =
  {xyz | f(x) = |y|}, which reduces to LEN(O,Σ*,f) followed by D; and HEREDOC(M,D) =
  {xyx}. Context-free grammars express none of the five. Context-sensitive grammars
  express all five, assuming the integer function is computable in linear space.
  **Calc-regular expresses length and skip but not seek** — it cannot maintain an
  unbounded number of counters over the same string — **and not heredoc**. PEGs express
  the reverse length field under a big-endian encoding only; length, seek, skip and
  heredoc for PEGs are open, and the authors think heredoc unlikely given PEGs' difficulty
  with palindromes. FC expresses heredoc (Theorem 5.1, proved in the paper); its status on
  the other four is open.
- **The integer function is a loophole (Definition 2.2 and Section 7.3.2).** A length
  field's integer function is defined as *any* computable function from Σ* to Z ∪ {⊥}, a
  generality adopted so the formalism can cover endianness and text-versus-binary
  numerals. The authors flag the consequence: a class that uses an integer function as an
  oracle can thereby perform arbitrary computation, "it is conceivable that clever
  constructions of length that offload the parsing computation into the integer function
  calculations are able to parse far more interesting languages than those intended," and
  there is very little research on it.
- **Real formats (Table 5, Section 6.1).** Of PNG, ZIP, ELF, PDF, JSON, ASN.1, protobuf,
  IP/TCP, URI, HTTP/1.1 and MIME, only URI is regular, and only JSON and URI are visibly
  pushdown or context free. Everything else needs context sensitivity or a Turing machine.
  ASN.1 is calc-regular. PNG and IP/TCP are calc-regular in *part*, where "Part" means the
  structure parses but the checksum cannot be validated. PDF is "No" even at
  context-sensitive and "Yes*" only at Turing machine, the asterisk being that a PDF may
  embed JavaScript and that requiring the JavaScript to execute without error makes
  validity undecidable outright. Several cells are open, including whether ZIP is
  context-sensitive. The asterisks in the Regular column mark PNG, ZIP, ASN.1 and IP/TCP
  as technically finite, because a length bounded by a `uint32_t` bounds the whole format
  — and Section 3.1 disposes of that move by observing the lookup tables "would have more
  entries than atoms in the universe."
- **Checksums are post-parsing operations (Section 6.1 remark).** Validating a checksum is
  generally beyond a parser's capabilities, so parsers commonly build the parse tree
  assuming the checksum was correct and let the caller verify it independently afterwards.
  A CRC32 is technically parseable by a DFA with O(2³²) states.
- **MIME's multipart syntax requires a variant of the heredoc construct** (Section
  6.1.11), which is why MIME is No in every column below context-sensitive.
- **ABNF captures exactly the context-free languages** (Section 6.2.3), which is why RFC
  grammars are "frequently augmented with English descriptions of additional constraints."
- **DFDL does not support offsets or checksums** (Section 6.2.4). The tool survey also
  covers Kaitai Struct, EverParse (verified combinators in F*/Low*, with encoder-decoder
  proofs that parser and serializer are inverses, emitting zero-copy C), Parsley,
  DaeDaLus, Hammer, nom, Nail and Parsifal. No tool is classified; Section 7.3.1 names
  doing so as future work, with the motivation that otherwise "hours are wasted trying to
  write a grammar with a particular tool only to find it impossible."
- **PEG results worth carrying (Section 4.8).** LR(1) ⊂ PEGs, properly. PEGs are not a
  subset of the context-free languages, since aⁿbⁿcⁿ is a PEG. There is provably no
  pumping lemma for PEGs (Loff, Moreira and Reis), so there is no easy method of showing a
  language is *not* expressible as one. Whether CFLs ⊆ PEGs is open, and the authors think
  it probably false because it would imply linear-time CFG parsing. A remark states that
  PEGs ⊆ CSLs has recently been shown but is not peer reviewed and lives in the
  repository. Footnote 6 gives the reason PEG concatenation is hard: PEGs are
  non-monotonic, so a PEG that recognizes x may reject xy without even consuming x.
- **VPL placement (Section 4.3–4.5).** Regular ⊂ VPLs and Dyck-k ⊂ VPLs, both properly;
  VPLs ⊂ LR(1); and VPLs are incomparable with LL(k) in both directions. The defining
  restriction is a pushdown alphabet partitioning terminals into call symbols (which
  push), return symbols (which pop) and local symbols (which do neither), so a symbol's
  effect on the stack is visible in the symbol itself.
- **The deck adds per-class real-world examples the paper does not give**: URI as regular;
  JSON and HTML as VPLs; Lisp and its descendants as LL; JavaScript with required
  semicolons, Pascal and traditional yacc/bison as LR(1); Markdown, some configuration
  files and Perl as context free; ASN.1 as calc-regular; and, as context sensitive, "C
  programs (thank you `typedef`)", CRC32, and most decompression algorithms.

## Generalizes

- **Structural equivalence is decidable for context-free grammars while language
  equivalence is not.** The corpus's Rule 3 says agreement above deterministic
  context-free can only be tested for, never established. That is right about *language*
  equivalence and incomplete about *parse-tree* equivalence: at the context-free rung the
  tree question is decidable. Since the standing instruction is to compare trees rather
  than verdicts, this converts "test for it" into "decide it" — with one hard condition
  attached, which is that the decision procedure takes two grammars, not two programs. A
  hand-written parser is not a grammar, so the value of this result is as an argument for
  generated recognizers: write both sides as grammars and the differential question
  becomes answerable rather than sampled.
- **Visibly pushdown is the class to design toward when a format needs nesting.** VPLs sit
  strictly between regular and deterministic context-free, are closed under union,
  intersection and complement, and have decidable equality — the exact properties Rule 3
  wants and CFLs lack. The restriction that buys them is a format-design instruction
  rather than a parser choice: partition the alphabet so that each token's effect on the
  stack is legible from the token, meaning opening delimiters that always open, closing
  delimiters that always close, and content that never does either. Two cautions belong
  with the recommendation. Closure holds only between grammars sharing one partition, so
  two VPL specifications with different call/return sets do not compose into a VPL. And
  VPLs are incomparable with LL(k), so a VPL design is not automatically parseable by the
  recursive-descent generator already in the project.
- **The length field is not the only construct that leaves the class, and the constructs
  are not interchangeable.** Length, skip, seek and heredoc are four separate capabilities
  with four different costs. The cheap counting recognizer that handles length prefixes
  also handles skip, and handles neither seek nor heredoc. So a classification that stops
  at "length-prefixed, therefore counter-recognizable" is incomplete for any format that
  also carries offsets or delimiter-matched regions: PDF and ZIP cross-reference
  structures are seek, and MIME multipart boundaries and shell here-documents are heredoc.
- **Seek is expressible, but only above the cheap classes.** The corpus currently says
  backwards parsing is a construct no grammar formalism expresses. The accurate statement
  is narrower and more useful: a linear-bounded automaton expresses seek, nothing weaker
  in this survey does, and in particular the calc-regular machinery that makes length
  prefixes affordable stops at the first offset.
- **A length field's arithmetic is part of the format's class.** The formalism admits any
  computable integer function, so "the next four bytes, big-endian" and "a value computed
  from several fields" are not the same construct wearing the same name. Where the integer
  function is nontrivial, the class claim resting on it is void and the computation
  belongs to whoever supplies the input.
- **Checksum verification is downstream of the parse, and that ordering is a Rule 2
  question.** Real parsers cannot check a CRC while parsing, so they build the tree first
  and verify afterwards. Anything that acts on the tree in between has processed input the
  recognizer had not finished accepting. The "Part" cells in Table 5 mark exactly the
  formats where this gap is structural rather than accidental.
- **ABNF is exactly context-free, so every RFC grammar is incomplete above that rung.**
  Every length field, offset, and cross-field relationship in an RFC-specified protocol
  lives in the English prose beside the ABNF, where nothing can check it and nothing can
  generate test input from it. Naming those constraints is a Step 1 deliverable for any
  protocol specified this way.
- **A data-definition language's expressive class is undocumented and decides whether the
  project succeeds.** DFDL supports neither offsets nor checksums. Nobody has classified
  the DDLs against the constructs real formats need, and the paper's own future work is to
  do so. Until then, the check before adopting one is to write the format's hardest
  construct in it first.
- **"The field is bounded, so the language is finite, so it is regular" is true and
  worthless**, and this is a second independent statement of it with the same reasoning
  the corpus already uses.

## Specific

- The proofs, the containment diagram, the per-class formal definitions and the list of
  open questions are the paper's own contribution and change nothing in an audit by
  themselves.
- Finite concatenation is a logic imported from database theory with no parsing tool
  behind it; its practical interest here is confined to expressing heredoc and failing to
  express aⁿbⁿ.
- Dyck-(k,m) appears in this hierarchy largely because recurrent-neural-network language
  generation theory needed it, and is not a class any format is written in.
- The result that PEGs express the reverse length field only under a big-endian encoding
  is restated from Lucas, Liu, Anantharaman and Smith's 2021 SPW paper, not established
  here.
- Table 5's cells are the authors' reading of eleven specifications with no stated method,
  and "HTTP/1.1" means requests only.

## Audit actions

- **In Step 2, record which of the five constructs the format uses alongside its class**:
  length, reverse length, seek (a field that relocates parsing to an absolute position),
  skip, and heredoc (a delimiter carried in the data and matched again later). Each names
  a different machine the recognizer has to be, and a format with seek or heredoc is not
  covered by the counting-automaton argument that makes length prefixes affordable.
- **Where a format carries a checksum or signature, establish where verification sits
  relative to the parse and to any action taken on the parse tree.** Real parsers verify
  after parsing; the report should say what ran in between, because that is processing
  before recognition completed.
- **Where a length is computed rather than read — units other than bytes, an added offset,
  a sum across fields, a value derived from another length — record the arithmetic.** The
  format's classification rests on that function, and an arbitrary one voids any claim
  that the format is cheaply recognizable.
- **Where the project controls the format and needs nesting, recommend a visibly pushdown
  design** and say what it buys: equality of two recognizers becomes decidable, and the
  class is closed under intersection and complement, which is what makes a filter's
  covering relation checkable rather than merely testable. Say also what it costs: one
  fixed partition of the alphabet, and no composition with a specification that partitions
  differently.
- **Where two parsers must exist, ask for both as grammars and say why.** Structural
  equivalence of two context-free grammars is decidable; structural equivalence of two
  programs is not a question anyone can ask. This is the strongest available argument for
  generating both readers from one description.
- **Do not propose a parse-tree differential test against a PEG or combinator parser as if
  the oracle were well defined.** The notion of the parse tree is not settled on the PEG
  side, and PEG equivalence is undecidable, so the test degrades to sampling — which is
  what `differentials.md` already recommends, but the report should not claim more.
- **For an RFC-specified protocol, extract the ABNF and then enumerate the constraints the
  surrounding English adds.** Everything above context-free in the protocol is in the
  prose.
- **Before recommending a data-definition language, check it expresses the format's
  hardest construct.** DFDL is named in the paper as supporting neither offsets nor
  checksums.
- **Refuse the finite-therefore-regular argument** and give the reason: the automaton has
  more states than the universe has atoms, and the recognizer anyone writes is the one for
  the unbounded language.

## Rules

Rule 3 is where the paper bears hardest. The decidability table confirms the corpus's
framing — equality decidable at LR(k) and below, undecidable for CFLs and PEGs — and adds
two things to it: visibly pushdown languages as a decidable class strictly above regular,
and structural equivalence as decidable for context-free grammars where language
equivalence is not. Rule 1 gets the construct table, which is the machinery Step 2 uses to
say what machine a format actually requires, plus the integer-function loophole as a route
by which a format can be stronger than the class it is nominally in. Rule 2 is touched
only through the observation that checksum validation is a post-parsing operation, which
puts a verification step structurally after the parse it is supposed to gate.

## Limits

- **This is a systematization, not a study.** No implementation was examined, no code
  audited, no measurement taken. Every claim is about formalisms, and none of them says
  anything about any parser's actual accepted language.
- **The proofs are explicitly sketches** — "lacking mathematical rigor" in the authors'
  own words — and all are said to follow directly from cited work.
- **Many of the interesting cells are open.** PEGs' relationship to the context-free
  languages, to the context-sensitive languages and to four of the five constructs is
  unresolved; FC's relationship to Regular, CalcReg and PEGs is unresolved; whether ZIP is
  context-sensitive is marked "?". Anything built on an open cell is built on nothing.
- **The PEGs ⊆ CSLs remark is unpublished and not peer reviewed**, and the deck's slide
  states it as "PEGs ⊆ CFLs", which contradicts the paper's own Theorem 4.17 that aⁿbⁿcⁿ
  is a PEG and not context free. Neither form should be cited.
- **Table 5 gives no method.** The eleven classifications are the authors' reading of the
  specifications; single rows cover multi-layer formats; HTTP/1.1 means requests only; and
  the entries describe the format, not any implementation of it. A format being "context
  sensitive" says nothing about whether a given parser recognizes it.
- **The tool survey classifies nothing.** Section 6.2 describes ten tools in a paragraph
  each; placing them in the hierarchy is named as future work. The only concrete
  capability claims are that ABNF is exactly context-free and that DFDL lacks offsets and
  checksums.
- **The document is explicitly expected to go out of date** and is maintained at
  github.com/zephyrLucas/parsing_hierarchy, so citing a specific open question dates the
  citation.
- The integer-function observation is a flagged direction for research, not a result: the
  paper gives no construction of a format that abuses it and no example from the wild.

## Existing coverage

- `grammar-classification.md` already carries the class table with decidability of
  equivalence, the two lines that matter, the refusal of "bounding a field lowers the
  class" with the ASN.1 2^1008 example, the "parse time and decidable agreement are
  separate axes" point about PEGs, and offsets as the strongest single red flag. What it
  does not have is a visibly pushdown rung, or the fact that structural equivalence of two
  CFGs is decidable. Its recommendation of ABNF as a vehicle for writing the grammar down
  does not say that ABNF stops at context-free.
- `context-sensitivity.md` is built on the same Calc-Regular paper this one cites and
  already has the pumping-lemma result for netstrings, the accumulator automaton, the
  three conditions the cheap recognizer depends on, and non-closure under union. It does
  not separate seek from skip, and its framing invites the reader to assume the counter
  recognizer covers length-prefixed formats generally; Table 4 here says calc-regular
  cannot express seek at all, which is the sharper statement for any format with an offset
  table.
- `trust-chains.md` says backwards parsing "is the construct that no grammar formalism
  expresses" and notes that a DDL has to add a seek-or-scan primitive for it. This paper
  gives that construct a formal definition and a position: context-sensitive yes,
  calc-regular no, context-free no, PEG open.
- `peg-packrat.md` already covers linear-time parsing beside undecidable equivalence and
  emptiness, closure under intersection and complement, aⁿbⁿcⁿ as a PEG, and the "language
  is what succeeds, not what is consumed" property that the paper's non-monotonicity
  footnote restates. Two things are new: that no pumping lemma exists for PEGs, so
  non-membership cannot be shown the usual way, and that the parse tree is not a
  well-defined object for a PEG, which limits the parse-tree differential test on that
  side.
- `differentials.md` opens with "compare parse trees, not verdicts" and the parse tree
  differential as the sharp form of the problem. Structural equivalence is the decision
  procedure for exactly that question, and the file does not mention it.
- `multipart-format.md` has the boundary as attacker-controlled and the observation that a
  part's length is not known until the next boundary is found — the heredoc construct
  without the name, and this paper supplies the name and the class consequence.
- `filters-and-detectors.md` states the covering relation between a filter's accept-set
  and the consumer's. Closure under complement and intersection is what makes such a
  relation mechanically checkable, and VPLs are the rung where both are available.
- Nothing in the tree currently says what ABNF cannot express, what DFDL cannot express,
  or that checksum verification is structurally a post-parsing step.

**Verdict: clears the bar, for a handful of specific results rather than as a whole.** The
usable material is the decidability of structural equivalence for CFGs, visibly pushdown
languages as a designable class with the properties Rule 3 wants, the four-way split among
length, skip, seek and heredoc with calc-regular's inability to express the last two, the
integer-function caveat, checksums as post-parsing, and ABNF's ceiling. The hierarchy
itself, the open questions and the tool survey change no audit action.
