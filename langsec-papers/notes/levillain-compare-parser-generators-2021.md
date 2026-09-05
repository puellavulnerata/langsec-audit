# levillain-compare-parser-generators-2021

## What it is

Levillain, Naud and Rasoamanana (Télécom SudParis) report work in progress on a platform
for comparing binary parser generators. Each tool is packaged as a Docker container that
separates the tool's runtime from the format description, so one specification can be
implemented against several tools and run against a shared set of good and bad samples.
Twelve tools are surveyed and six or seven integrated. The intended comparison axes are
sample validation, object interpretation, performance, and robustness under fuzzing; at
the time of writing only sample validation worked. DNS carries the substantive comparison,
because domain-name compression pointers stress every tool's expressiveness. The paper's
own conclusion is about build chains rather than grammars.

## Claims and figures

- Table 1 lists twelve tools with type, activity range and implementation language: BinPAC
  (DSL, C++), Hachoir (helper functions, Python), Haka (DSL, C/Lua), Hammer (parser
  combinators, C), Kaitai Struct (DSL, Scala plus bindings), Nail (DSL, C), Netzob (helper
  functions, Python), Nom (combinators, Rust), Parsifal (embedded DSL, OCaml), RecordFlux
  (DSL, Python/Ada), Scapy (helper functions, Python), Spicy (DSL, C++). Table 2 shows
  only sample validation functional across the integrated set.
- Specifications come in two tiers (Section 2): elementary constructions — a magic number,
  a list of 32-bit integers, a variable-length string — that probe basic expressiveness;
  and realistic ones — DNS, IP, ICMP. A specification is a set of good samples that must
  parse and bad samples that must be rejected.
- The DNS `domain` construct (Section 3.1) is a choice between a length-prefixed label
  with length 1..64, a zero-length end marker, and a compression pointer signalled by the
  top two bits of the first byte (`ptr_magic : uint2 = 3`, `ptr_offset : uint14`).
- The bad-sample set (Section 3.2 and footnote 4) is worth reusing: truncated messages;
  forward pointers, including pointers outside the message; backward pointers whose offset
  is not a valid label boundary; and backward pointers producing loops.
- **Four implementations of one format, four different accept-sets** (Sections 3.2–3.3):
  - Hammer accepts only simple valid requests and does not implement compression at all —
    pointers are ignored, so it **rejects well-formed messages**.
  - Kaitai Struct parses domain names and recognizes a compression pointer, but "does not
    interpret nor validates where the pointer points to."
  - Nail calls an external C function through its transformation mechanism, which solves
    the problem, but the processing happens in a full programming language, so "there is
    much less guarantees on the parser correctness."
  - Parsifal embeds its DSL in OCaml and needs OCaml code for compression; the boundary
    between description and code is less visible than Nail's because both live in one
    file. Its default was lax: invalid pointers were tolerated and preserved in raw form.
    No crash, no loop, and not the expected behaviour.
- Table 3 splits lines of code into descriptive and hand-written parts. Hammer: 105 + 158
  = 263, for a *smaller* subset than the others. Kaitai Struct: 231 + 0 = 231, with
  compression pointers unvalidated. Nail: 39 + 70 = 109, description and code in separate
  files. Parsifal: 130 + 79 = 209, with resource records fully interpreted where the
  others do not. The authors say the figures should be taken with a grain of salt because
  the implementations are not feature-equivalent.
- Bugs found in Nail's DNS implementation, reported upstream with a fix (Section 3.3):
  offsets larger than 256 misinterpreted through an **operator precedence** bug — already
  independently reported three years earlier — and `dnscompress_parse` rejecting forward
  pointers correctly while checking nothing for backward pointers, permitting compression
  loops.
- AFL, on one core of an Intel Core i5 at 2.90 GHz in one-hour sessions, was applied to
  the two C-based tools. Against Nail it rediscovered the known problems and showed the
  authors' first loop-avoidance patch was incomplete. Against Hammer it produced several
  assertion failures and a segmentation fault, reported with a proposed fix; the segfault
  was in `act_domain`, the semantic action interpreting domain names after the raw parse,
  and was a typo in a loop index (`i` for `j`). The paper notes explicitly that the bug
  "does not lie in the description part ... but in the 'code' part."
- **The two-line specification that hangs** (Section 3.4): `target = { x many uint32 }`,
  compiled by Nail and applied to an *empty file*, "will loop for a very long time,
  because of an integer underflow in a generated function." Turning on compiler warnings
  over the generated C produced the expected generated-code noise plus "many warnings
  regarding possibly dangerous integer conversions and comparisons."
- The conclusion drawn (Section 3.4): "a good parser generator should not only offer
  guarantees and expressiveness at its source, but also all the way down the build chain."
- Perspective named and not executed (Section 3.3): use one tool to generate samples and
  test them against the other tools, to find interpretation differentials directly.

## Generalizes

**The escape hatch is where the bugs are, and every generator has one.** In all four DNS
implementations the defect — or the declined feature — sat in the hand-written part:
Nail's external C transformation, Parsifal's inline OCaml, Hammer's `act_domain` semantic
action. The only implementation with zero lines of hand-written code, Kaitai, is also the
only one that validated nothing about the pointer; it declined the problem rather than
solving it badly. This turns `parser-combinators.md`'s "the context-sensitive parts get
bolted on outside the generated code" from an observation into a measurement: count the
descriptive lines and the hand-written lines separately, and audit the second set first.

**Ask which construct forced the escape hatch, because that is the Step 2 finding.** Here
it is the compression pointer — a field naming a position — which is precisely the
construct `grammar-classification.md` calls the strongest single signal and says no
grammar formalism recognizes. Four independent formalisms all punted on the same
construct, which is empirical support for that claim rather than an argument for it.

**A generator's guarantees stop at the code it emits.** The Nail integer underflow and the
wall of integer-conversion warnings are the second instance of the Cloudbleed/Ragel point
already in the corpus, and they come with an action nobody takes: compile generated code
with full warnings and read the arithmetic ones. Generated code is expected to be noisy,
so warnings on it are routinely suppressed, and the underflow was sitting in the
suppressed output.

**Test the degenerate inputs against a generated parser.** A two-line specification and an
empty file produced a hang. That is the star-loop condition from `peg-packrat.md` arriving
from a code generator rather than a PEG, and the empty input is the cheapest test case
there is and the one most often missing from a sample set.

**"Generated from a grammar" does not close Rule 3.** Four tools, one format, four
accept-sets: one rejects valid messages, one accepts invalid ones, and two check with
hand-written code that was wrong in two different ways. This is a measured differential
among parsers all built the way the corpus recommends, and it belongs in any report that
recommends a generator.

**The bad-sample taxonomy for in-stream references is reusable.** Truncation; forward
references; references outside the artifact; references to a position that is not a valid
element boundary; reference cycles. That list applies unchanged to PDF `/Prev` chains, ZIP
central-directory offsets, ELF section pointers and DWARF DIE cross-references.

**A tolerant default is a finding even when nothing crashes.** Parsifal preserved invalid
pointers in raw form: no hang, no crash, and an accept-set larger than the
specification's, with a raw value reaching downstream code.

## Specific

The particular tool set and its 2021 activity ranges age quickly. The LoC figures are not
a fair comparison and the authors say so, since the implementations differ in coverage —
Hammer's is a smaller subset, Parsifal's interprets resource records the others skip. The
platform's Docker mechanics are engineering. One author is Parsifal's main developer,
which they disclose, and the tool selection is admittedly biased by the authors'
experience.

## Audit actions

- Where a parser is generated from a grammar file or DSL, measure the split between
  declarative lines and hand-written escape-hatch code. Audit the hand-written set first,
  and report its size as the honest measure of how much of the format the formalism could
  not express.
- Name the construct that forced the escape hatch. It is almost always an offset, a
  pointer, or a cross-field dependency, and that is the Step 2 classification finding
  rather than a code finding.
- Compile generated parser code with full warnings enabled and read the integer-conversion
  and comparison warnings specifically. Generated-code noise is the reason nobody looks.
- Run the degenerate inputs: empty input, a repetition with zero elements, a container
  declaring zero items, and truncation at every field boundary. A generated parser that
  hangs on an empty file is not an exotic result.
- For any format with in-stream references, build the bad-sample set explicitly — forward
  references, references outside the artifact, references to a non-element boundary, and
  cycles — and check each is rejected rather than tolerated or preserved raw.
- Where two implementations of one format exist, difference their accept-sets over the
  same samples. Where a second implementation can be generated cheaply from a description,
  generating one is the fastest differential test available.
- Check what a tool's default does with a construct it cannot validate: reject, ignore, or
  keep the raw form and pass it on. The third is the one that reads as working.

## Rules

**Rule 2** — the escape-hatch code runs after the declarative parse and performs the
validation, so the recognizer boundary is at the end of the hand-written part, not at the
end of the grammar; and Parsifal's raw-preserved invalid pointer is a half-recognized
value handed downstream. **Rule 3** — four implementations of one format with four
accept-sets, measured rather than argued. **Rule 1** — DNS compression pointers are the
construct that put the format beyond every declarative formalism tested, and the pointer
is a general machine's instruction in a format otherwise cheap to recognize.

## Limits

- Work in progress. Only sample validation was functional across the integrated tools;
  object interpretation, performance measurement and fuzzing were partial (Table 2). **No
  performance numbers are reported at all**, despite performance being a stated axis.
- The tool selection is explicitly non-exhaustive and biased; one author develops one of
  the tools compared.
- The LoC comparison is between implementations that are not feature-equivalent. Nail's
  109 lines and Hammer's 263 do not implement the same thing, and the authors say a fair
  comparison needs implementations matched on accept-set.
- Fuzzing was one hour, one core, AFL, against the two C-based tools only. The absence of
  findings for the other five means nothing, since they were not fuzzed.
- The bugs found are in DNS implementations written for these tools, not a defect rate for
  the tools themselves, and none is claimed to be exploitable. The Hammer segfault and the
  Nail compression loop are both availability-class.
- One format, DNS, carries the whole expressiveness comparison. IP and ICMP appear only in
  basic sample validation.
- The platform compares tools on *these authors' implementations* of a specification. A
  tool scoring badly may have been used badly, and the paper acknowledges wanting
  collaboration with maintainers for that reason.

## Existing coverage

- `parser-combinators.md` carries most of the surrounding argument: "where did the grammar
  stop and the ad hoc checks resume?", the data-definition-language section naming Nail
  and Kaitai, the warning that a generator's failure mode is a format its class cannot
  express so the context-sensitive parts get bolted on outside, "a parser generator does
  not fix an unsafe host language" with Cloudbleed and Ragel, and Rusticata's fuzzing of
  individual parsing functions.
- `grammar-classification.md` lists Kaitai and Hammer as vehicles for writing the grammar
  down and names offsets and pointers as the strongest single signal that raises a
  format's power.
- `peg-packrat.md` has the star-loop condition and empty-matching repetition hangs.
- `context-sensitivity.md` has reference cycles and "does anything require that graph to
  be acyclic?"; `trust-chains.md` has the offset-graph shape and coverage measurement.
- `differentials.md` already suggests a Kaitai-generated reader as a cheap second
  implementation to differential-test against.
- Not covered anywhere: the descriptive-versus-code line-count split as a measurement,
  compiling generated code with warnings on, the DNS-pointer bad-sample taxonomy, and a
  measured four-way disagreement among parsers all generated from descriptions. DNS itself
  is nearly absent from the tree, appearing only in `context-sensitivity.md`'s BIND 8.2
  note and `java-idioms.md`.
