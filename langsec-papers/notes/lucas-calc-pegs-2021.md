# lucas-calc-pegs-2021

## What it is
Lucas, Liu, Anantharaman and Smith's research report on adding an explicit length-field
construct to parsing expression grammars, and on parsing the result without the
data structures packrat needs. The paper defines Calc-PEGs — ordinary PEGs plus one
production form `A <- LEN(L, D, f)`, where `L` recognizes the length field, `f` decodes
what `L` consumed into a non-negative integer *n*, and `D` must recognize exactly the *n*
following characters as a standalone string. Recognition is done not by packrat but by
Loff, Moreira and Reis's *scaffold automata* model: a finite state machine plus a table
with one row per nonterminal, where entry `A[i, j]` records how many characters
nonterminal *i* consumes on the last *j* characters of the input. The length construct
requires one such table per input position, so the software algorithm is O(n²) time and
space; because the tables are mutually independent, an FPGA can fill them in parallel and
recover O(n) time at O(n²) space. The tool is Pegmatite, which compiles a BNF-style
grammar to C, with a VHDL back end so a router can recognize packets in hardware. The
paper is explicitly a status report: 1703 lines of library code, no format
implemented end to end, no evaluation performed (Section IV).

## Claims and figures
- Calc-PEG length construct, in three steps (Section III-A): recognize and consume `L`;
  decode with `f`, failing if the consumed bytes are not in a form `f` accepts; require
  *n* further characters to exist and require `D` to recognize exactly those *n*
  characters as a standalone string. On success the construct consumes `|L| + n`
  characters — that is, all *n* whether or not `D` consumed them all.
- The scaffold table is `k × (n+1)` for a grammar with *k* nonterminals in PEG normal
  form; `LEN` is the only operator that reads across tables (Section III-B).
- Complexity: length-field-free grammars need one scaffold, O(n) time and space; with
  `LEN`, O(n²) time and space in software, O(n) time and O(n²) space on an FPGA where the
  independent scaffolds fill simultaneously (Section III-C).
- Whether a forward length field is expressible in plain PEG is open (Section II-C). The
  authors conjecture it is not, but exhibit a PEG for the *reversed* form
  `{aⁿ x [n]₂}` — a data run followed by its binary length — in Figure 1, and note PEGs
  are not known to be closed under reverse. They describe the grammar as "extremely
  convoluted"; it needs six auxiliary nonterminals to count off powers of two.
- The scaffold model parses right to left: the last byte received is processed first and
  the first byte last, so the parser cannot start until the whole input has arrived
  (Section IV). The authors name reversing the grammar as the unimplemented fix that
  would let recognition run at line speed.
- Prior Hammer-based parsers for IoT protocols added latency on the order of
  milliseconds, which is the stated motivation for going to hardware (Section I).
- `seek` (read an address, require the bytes at that offset to match a nonterminal) and
  `repeat` (read a count, require that many occurrences) are named as constructs
  real formats need and no mainstream parsing formalism has (Section IV-d). Seek can be
  added to the scaffold model under practical assumptions; repeat has resisted. DNS is
  the named repeat-field example (Section VI-b).

## Generalizes
The length construct's semantics are the transferable content, and they are stricter than
what most hand-written parsers implement. Three properties are worth carrying to any
length-prefixed format:

- **The length delimits, and the delimitation is checked.** `D` must recognize exactly
  *n* characters *as a standalone string*, with the input beyond the field invisible to
  it. A recognizer that hands its sub-parser the rest of the buffer and merely hopes it
  stops at *n* is implementing something weaker; the difference shows up whenever the
  inner element under-runs or over-runs its declared span.
- **Under-consumption is an error, not slack.** Because `LEN` consumes *n* regardless of
  what `D` consumed, the construct is silent about the case where `D` accepts a prefix of
  the *n* bytes and leaves the rest. That gap is exactly the interior trailing-data
  question that `peg-packrat.md` raises for the top level — the end-of-input requirement
  applies once per length-delimited region, not once per message.
- **Decoding the length is a recognition step with its own failure mode.** `f` is
  permitted to reject, so "these bytes are not a well-formed number" and "this number is
  too large for the remaining input" are separate rejections before any data is read.
  Code that does `n = atoi(...)` or `n = ntohs(...)` without a canonical-form check has
  merged them and lost the first.

Two audit-usable facts about formalism power also generalize. Forward length fields are
plausibly outside PEG, so a claim that a grammar file "is a PEG" does not survive the
first length-prefixed field: whatever implements that field is an extension the
formalism's guarantees do not cover. And the constructs the paper cannot supply — seek
and repeat — are precisely the offset chains and count-driven repetitions that
`trust-chains.md` and `context-sensitivity.md` treat as the dangerous shapes, so their
absence from parsing formalisms is a general statement about where generated recognizers
stop and hand-written code starts.

The right-to-left dependency is also general to the technique rather than to this tool:
any recognizer built on the scaffold model requires the whole input before it can begin,
which for Step 3 is the convenient direction — full recognition before processing is
forced by the algorithm rather than maintained by discipline — and which is the same
property `peg-packrat.md` records for packrat.

## Specific
Everything about Pegmatite as an artifact: the 1703-line library, the BNF input notation,
the C and VHDL back ends, the O(n²) space figure, the pipelining and TCP-reassembly plans.
The scaffold table layout, the PEG normal form the tool compiles to, and the per-operator
table-filling rules are implementation detail of this parsing algorithm and bear on
auditing Pegmatite output, which no one currently has. The Figure 1 reversed-length
grammar is a curiosity demonstrating that non-trivial counting is possible in a PEG; it is
not a recommendation and the paper does not offer it as one.

## Audit actions
- Where a codebase parses a length-prefixed field, check the three sub-steps separately:
  is the length itself recognized (canonical form, no leading zeros, width bounded), is
  the count checked against the bytes remaining in the *enclosing* region, and is the
  inner element parsed against a view limited to exactly those bytes.
- After an inner element completes inside a length-delimited region, check what happens to
  unconsumed bytes inside the region. Silently skipping to the region's end is the common
  behavior and it makes the interior a place to hide data a second reader will see.
- Where a project uses a PEG toolkit or a combinator library and the format has length
  prefixes, ask which construct implements the prefix and whether the toolkit's
  linear-time and well-formedness guarantees cover it. In Hammer this is `h_length_value`;
  in a hand-rolled grammar it is usually a semantic action, which per `peg-packrat.md` is
  outside the analyzable grammar entirely.
- Where a format needs offsets or counts — seek and repeat in this paper's terms — expect
  those to be hand-written even in a codebase that generates the rest of its parser, and
  audit the hand-written part as the shotgun-parser remnant it is.
- Where a recognizer is claimed to run at line speed on partial input, ask whether the
  algorithm can start before the last byte arrives. Packrat and scaffold parsing cannot; a
  design that reassembles first has moved the reassembly into the trusted path and that
  reassembler is itself a parser.

## Rules
Rule 2 principally: `LEN`'s semantics are full recognition of a delimited region before
anything inside it is used, and the scaffold algorithm's need for the whole input makes
"recognize first" a property of the machine. Rule 1 secondarily: the paper is an argument
that the weakest formalism able to express real binary formats still needs a construct
beyond PEG, which is a statement about how much power a format's length fields demand.
Nothing here bears on Rule 3.

## Limits
This is a research report with no evaluation. No format is implemented in Pegmatite; MQTT
and ASN.1-based formats are named as in progress (Section IV). The VHDL back end is
described as under construction — the paper says PEG primitives exist in VHDL and that
Pegmatite "will generate" invocations of them. No performance number for the generated
hardware appears anywhere; the only measured quantity in the paper is the 1703-line
library size, and the millisecond Hammer latency is cited from prior work rather than
measured here. The evaluation questions in Section IV are stated as plans.

The claim that forward length fields are not in PEG is an explicit conjecture, not a
proof; the paper says the question is open with no clear answer. The `LEN` construct is
therefore justified by the absence of a known encoding, not by a separation result. The
Figure 1 grammar is for one specific reversed language over a two-symbol alphabet and
does not generalize to a construct.

Well-formedness is inherited from PEG and required: the scaffold technique terminates
only for well-formed grammars, and the paper notes there exist PEGs that are neither
well-formed nor left-recursive. Left recursion remains unhandled. Nothing is verified —
the paper contrasts itself with Blaudeau and Shankar's PVS packrat interpreter and with
EverParse precisely on the point that those verify and this does not.

## Existing coverage
`peg-packrat.md` covers the PEG formalism in depth: ordered choice, well-formedness as
decidable against undecidable completeness, the end-of-input default, predicates raising
the class, packrat's linear time and the four things that void it, and the fact that
packrat cannot stream. It cites Ford, Hallberg et al., and Couprie, not this paper.
`context-sensitivity.md` already carries the length-field material at length — Grosch,
Koenig and Lucks's netstrings result, the counting-automaton shape a length-prefixed
format's recognizer should have, self-delimiting length fields, alternatives needing tags,
nesting needing a stack of counters, and the nested-length-overhanging-its-parent chain
with `5:9999:,` as the attack. `grammar-classification.md` names offsets and counts as red
flags and cites the same Grosch paper for "not context-free yet linear-time recognizable".
`parser-combinators.md` covers combinator engineering including the streaming/incomplete
distinction. The bibliography (`index.tsv` line 148) already records this paper and its
lineage from `grosch-length-fields-2017`; `lucas-top-down-peg-scaffold-2024` is the
follow-on slide deck. No reference file mentions hardware recognizers, VHDL, FPGAs,
scaffold automata, or the seek/repeat gap.
