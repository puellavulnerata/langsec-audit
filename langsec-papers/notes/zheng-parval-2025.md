# zheng-parval-2025

## What it is

Mingwei Zheng, Danning Xie and Xiangyu Zhang (Purdue), *Large Language Models for
Validating Network Protocol Parsers*, LangSec / IEEE SPW 2025. The problem is the gap
between a protocol standard written in English and a parser written in C: nobody can diff
them, so nobody does. PARVAL is a four-stage LLM pipeline that mechanizes both sides into
one formalism and diffs them. Stage 1 walks data and control dependencies out from a
manually named entry parsing function and refactors the scattered parsing logic into a
standalone module with the signature `bool parse(uint8_t *buf, size_t len)` — accept or
reject, nothing else. Stage 2 lifts that module into a format specification (CodeSpec)
written in the 3D data-description language, refining it against symbolic positive and
negative test cases executed on the module itself. Stage 3 lifts the RFC into DocSpec in
the same DSL. Stage 4 diffs the two and a human triages the differences into
implementation bugs and specification defects. Built on AutoGen with Claude 3.5 Sonnet at
temperature 0, Tree-sitter for AST retrieval, and EverParse as the 3D syntax checker.
Evaluated on exactly one protocol: BFD (RFC 5880) as implemented in FRRouting stable/8.4.

## Claims and figures

- **Stage 1, parser isolation (Section 4.2.1).** The isolated module achieves 100%
  precision and 100% recall against a manual annotation of the original parser, itself
  aided by NetLifter's LLVM-based identification of parsing-relevant IR instructions. The
  same section states the condition that makes this work and the condition that breaks it:
  BFD packet parsing does not depend on runtime context, so the isolated module accepts
  exactly what the original did; "for protocols influenced by configuration or negotiation
  state, isolation may unintentionally broaden or restrict accepted inputs."
- **Stage 2, code to spec (Section 4.2.2, Table 1).** CodeSpec contains 11 field names, 11
  field types and 4 field constraints, all at 100% precision and recall against a manual
  ground truth built from the isolated module.
- **Stage 3, RFC to spec (Section 4.2.3, Table 2).** DocSpec contains 37 field names
  (100%/100%), 37 field types (97.3% precision, 97.7% recall) and 15 field constraints —
  **100% precision but 58.3% recall.** The stated reason is that many constraints in an
  RFC are implied rather than written. The authors draw the asymmetry themselves: because
  the extracted constraints are precise, an implementation failing to enforce one is very
  likely a real bug.
- **The 37-versus-11 gap.** The RFC's format has 37 fields; the implementation's has 11.
  Bugs 2 through 7 say what the difference is: the whole optional Authentication Section.
- **Stage 4, the diff (Section 4.2.4, Table 3).** 36 discrepancies — 21 field-type, 15
  constraint. 34 confirmed true, 2 LLM extraction errors, a 5.6% false positive rate.
- **Root causes (Section 4.4, Table 5).** Of the 34, 32 are implementation bugs and 2 are
  RFC defects. Grouped by root cause they are 7 unique bugs (Table 6), 5 previously
  unknown: flag M should always be 0; the Authentication Present (A) flag is never
  checked, so the optional Authentication Section is never handled; and five separate
  missing validations, one for each of the Simple Password, Keyed MD5, Meticulous Keyed
  MD5, Keyed SHA1 and Meticulous Keyed SHA1 authentication section formats.
- **The two RFC defects (Table 7),** both previously undocumented: RFC 5880 nowhere states
  explicitly that Detect Mult must not be 0, nor that Length must be at least 24.
- **End-to-end check (Section 4.3, Table 4).** CodeSpec compared against a ground truth
  built from the *full* BFD implementation rather than the isolated module: 100% precision
  and recall on all three counts.
- **Manual effort (Section 4.5).** About 10 minutes to identify the entry parsing
  function; Stages 2 and 3 fully automated; about 20 minutes to triage the 36
  discrepancies.
- **Section 5 is explicit** that PARVAL offers no soundness or completeness guarantee and
  that both specifications are LLM output requiring inspection.

## Generalizes

**The specification and the implementation are two grammars, and the diff between them is
an audit.** The corpus already tells an auditor to separate what the specification permits
from what the implementation accepts. What Zheng et al. add is the operational form: put
both into one formalism and diff mechanically. The move that matters is that the
*document* side can be mechanized too. `grammar-inference.md` currently has one instance
of that — the Arlington PDF model, months of expert time — and treats it as the yardstick
both approximations are measured against. PARVAL is the same move at a different cost
point, and with a measured quality: near-perfect on structure, 58.3% on constraints.

**The two sides fail in opposite directions, and that gives the report a direction to
argue in.** A doc-derived spec systematically *under*-constrains, because RFC constraints
are often implied. So a discrepancy of the shape "the document states a constraint the
code does not enforce" is high-confidence — the extracted constraints were 100% precise —
while the *absence* of discrepancies proves nothing at all, since 41.7% of the document's
constraints never reached the diff. Any recommendation built on this method has to state
that asymmetry or it overclaims.

**"Can the parsing logic be written as `f(buffer, length) -> accept/reject`?" is a
diagnostic question, and both answers are informative.** This is `shotgun-parsers.md`'s
extract-the-recognizer test asked as a question rather than as a refactor, and the paper
reports it succeeding by machine on a real codebase. The interesting half is the stated
failure condition: it works only where parsing does not consult runtime state. Where you
cannot write that signature — because the parser reads a negotiated option, a
configuration value, or a connection's history — the message language is not a function of
the message, and that is a Step 4 finding about the session language, arriving from an
unexpected direction.

**An optional, flag-gated sub-structure that the implementation silently omits is a whole
sub-language nobody recognizes.** Six of the seven bugs are this one shape: the A flag
gates an Authentication Section with five alternative formats, the implementation neither
validates the flag nor recognizes any of the five, and the bytes go unexamined. The
general check is two-part and applies to every optional section in every format — is the
gating flag validated, and does the gated structure have a recognizer at all.

**A constraint the code enforces and the document does not state is a defect in the
document.** Detect Mult ≠ 0 and Length ≥ 24 are real requirements of BFD that RFC 5880
never writes down. Two of 34 discrepancies landed here. An auditor running any
spec-versus-code comparison should expect a minority of findings to be against the
specification, and should report them as such rather than reconciling them into the code's
favour.

**Differential testing against sibling implementations cannot find a bug they all share;
the specification is the independent oracle.** This is the paper's own argument for
existing (Sections 1 and 6.1) and it is a genuine gap in how `differentials.md` frames the
technique, which is implementation-versus-implementation throughout. Where every
implementation descends from one prose standard, comparing them to each other tests
nothing about the standard.

## Specific

BFD and RFC 5880; FRRouting stable/8.4; C. The 3D language and EverParse as the target DSL
and syntax checker. AutoGen, Tree-sitter, Claude 3.5 Sonnet at temperature 0. The specific
bug list and the two RFC defects. The 10-minute and 20-minute effort figures, which are
for a protocol with an 11-field implemented format. The claim that a parser's accepted
language survives isolation, which the paper ties to BFD's lack of runtime dependence.

## Audit actions

- Ask whether the format's written standard has ever been mechanized and whether the
  implementation's accepted language has. Recommend both, in one formalism, and a diff.
  The honest cost: the document side is cheap and lossy, the code side needs the parser to
  be isolable, and a human still triages every difference.
- Apply the isolation test by hand before recommending any refactor. Try to state the
  parsing logic as a function of buffer and length alone. Where it consults a socket, a
  negotiated option, or a configuration value, name what it consults — the message
  language depends on session state, and `session-languages.md` is where that goes.
- Enumerate the fields the specification defines against the fields the code reads. A
  large gap is not automatically a bug, but each unread field is either a sub-language the
  implementation drops silently or a constraint nobody enforces; say which, per field.
- For every optional or flag-gated section: is the gating flag validated before dispatch,
  and does the gated structure have a recognizer? Six of this paper's seven bugs are one
  or the other.
- Weight the two directions of a spec/code diff differently. Doc-says-code-doesn't is a
  high-confidence implementation finding. Code-says-doc-doesn't is a specification defect
  and should be reported against the format. An empty diff supports nothing.
- Do not accept "we differentially test against the other implementations" as coverage of
  the specification. Ask what oracle catches a bug all of them share.

## Rules

Rule 2 carries most of the findings: an unchecked A flag is dispatch on an unvalidated
tag, and five unrecognized authentication formats are input that reaches the rest of the
system without any recognizer having decided about it. Rule 3 is the frame of the whole
method — a differential in which one side is the specification rather than a second
implementation. Rule 1 only weakly: the implemented language here is narrower than the
format, which is the safe direction, but it is narrower by accident and written down
nowhere.

## Limits

- One protocol, one implementation, one language, one LLM. BFD is small — a fixed 24-byte
  header, 11 implemented fields, one optional section. Section 5 disclaims generality and
  calls for broader validation.
- No soundness and no completeness. Both specifications are LLM output. The 5.6% false
  positive rate is 2 of 36 on this single protocol and is not a base rate for anything.
- The 100%/100% figures for Stages 1 and 2 are against manually constructed ground truth,
  on a parser the paper says does not depend on runtime context. Section 4.2.1 states that
  isolation can broaden or restrict the accepted language where it does — so the method's
  central step is unvalidated for exactly the protocols where Step 4 matters most.
- 58.3% constraint recall on the document side is a hard floor on what the method can
  find: two fifths of the RFC's constraints never entered the comparison. The method
  cannot support an absence claim.
- Stage 4 is manual. The 20-minute figure is a human sorting 36 differences for one small
  protocol; nothing says how that scales.
- Stage 1's ground truth was established with NetLifter's help, so "100% recall" is recall
  against another tool's notion of a parsing-relevant instruction plus manual annotation.
- The isolated module returns a boolean. Nothing here tests field extraction correctness,
  behaviour on malformed input beyond accept/reject, memory safety, or the session layer.
  A parser that accepts the right set and constructs the wrong value passes every check in
  this paper.
- Restricted to C source and to formats expressible in 3D.

## Existing coverage

- `grammar-inference.md`, "Transcribing the specification," is the nearest thing: the
  Arlington PDF model as semi-automatic mechanization of a prose standard, the framing of
  such a model as the yardstick rather than an approximation, and the honest cost — months
  of expert time, only where the standard is machine-processable, needs an owner or it
  drifts. PARVAL is that move at a radically different cost and quality point, and the
  measured 58.3% constraint recall is the number that file currently lacks for the cheap
  version.
- `grammar-inference.md`, "What an inferred artifact is good for," already lists
  comparison against the specification as the first use, and "Which direction the
  approximation runs" already frames every such artifact as erring in one direction. The
  doc-side under-constraint result is a new instance of that column.
- `shotgun-parsers.md`, "Refactoring recipes" step 1 and the delete-the-downstream-checks
  test, is the extract-the-recognizer move. Not present: that the extraction can be
  automated, or that failing to extract is itself a diagnostic pointing at Step 4.
- `differentials.md` has accept-set diffing that "names the gap between the declared
  language and the implemented one, in both directions," and treats implementation-versus-
  implementation as the technique throughout. Not present: the specification as an
  independent oracle for bugs every implementation shares.
- `reporting.md` already requires separating what the specification permits from what the
  implementation accepts, and calls both directions findings.
- `session-languages.md` is where the negotiated-state case belongs.
- Nothing anywhere in the tree on EverParse, the 3D language, LLM-assisted specification
  extraction, or BFD. `grammar-classification.md` mentions ABNF as a vehicle for text
  protocols and nothing else about mechanized format descriptions.
