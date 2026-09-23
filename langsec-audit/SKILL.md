---
name: langsec-audit
description: >-
  Audit input-handling code as language recognition: identify the input language,
  classify its grammar, locate the recognizer boundary, and find shotgun parsers,
  parser differentials, and weird-machine surface. Use whenever the work touches a
  parser, deserializer, decoder, lexer, protocol handler, file-format reader, wire
  struct, state machine driven by untrusted input, TLV or length-prefixed data,
  ASN.1/DER, protobuf, JSON, XML, HTTP, or any code path that consumes bytes from an
  attacker-controlled source — including code that parses, rather than merely relays,
  the output of a language model or a tool call, which arrives from outside the trust
  boundary with nothing upstream of it able to reject. Applies when the request is
  phrased as an ordinary code review, a "does this look right" question, a bug hunt,
  or a request to add a field to an existing format.
allowed-tools: [Read, Grep, Glob, "Bash(rg:*)", "Bash(grep:*)", "Bash(find:*)",
  "Bash(file:*)", "Bash(wc:*)", "Bash(head:*)", "Bash(tail:*)", "Bash(sed -n:*)",
  "Bash(sort:*)", "Bash(uniq:*)", "Bash(strings:*)", "Bash(nm:*)", "Bash(objdump:*)",
  "Bash(readelf:*)", "Bash(xxd:*)", "Bash(git log:*)", "Bash(git diff:*)",
  "Bash(git show:*)", "Bash(git grep:*)", "Bash(git blame:*)"]
disallowed-tools: Edit Write NotebookEdit
---

# LANGSEC audit

Input handling is language recognition: every program that accepts input defines a
language, whether or not anyone wrote the grammar down. Most input-handling
vulnerabilities are not "a missing bounds check" — they are consequences of an
over-powerful input language, a recognizer that never finishes recognizing, or two
components that disagree about what a byte string means. Report memory-safety bugs as
consequences of a structural fact, not as isolated defects: the isolated fix leaves the
generator of the next one in place.

Read-only constrains what you write, not what you may look at. Read, glob, grep and run
the read-only commands in the frontmatter freely, including the grep patterns in the
reference files; every `.md` named below lives in the skill's `references/` directory. The
report goes in the transcript, in the structure and to the standard set out in
`reporting.md`.

## The three rules

Every step tests one of three rules, and every finding should be traceable to one:

1. **The input language must be as weak as the job allows, and the recognizer no
   stronger than the language.** Computational power is privilege, and power exposed to
   an attacker is power available for building a machine out of your program. Steps 2
   and 6 test this.
2. **Full recognition must complete before any processing.** Accept or reject the whole
   input first; only then act on it. Steps 3 and 4 test this, at the message level and
   the session level respectively.
3. **Secure composition requires that the components agree.** Two components exchanging
   messages must interpret them identically, and above deterministic context-free that
   agreement is undecidable, so it can only be tested for, never established. Step 5
   tests this.

Steps 3 and 4 are two halves of one question — do these bytes belong to the protocol's
language? First, are they syntactically valid per the grammar, which is the parser's job;
then, do they induce a valid transition in the state machine, which is the rest of the
implementation's.

Say which rule a finding violates. A finding that violates none is an ordinary
code-review finding and belongs in an ordinary code review.

## Scope the audit

Before reading code, fix and then state in the report: which byte streams are
attacker-controlled and where they cross the trust boundary; whether the target is one
function, one subsystem, or a whole tree; and whether the input is a single artifact or
an ongoing interaction. If acceptability depends on what came before, there is a session
language as well as a message language, and both are in scope.

Fix one more thing before reading code: whether this is meant to be a validator or a
parser. A validator produces a result only for conforming input and fails otherwise; a
parser must efficiently produce the right result for conforming input and, in practice,
accepts a cloud of non-conforming input around it. Most production code is the second.
"This rejects inputs the specification permits" and "this accepts inputs the specification
forbids" are different findings with different fixes, so say which one you are reporting
against.

Two scope statements worth making explicitly, because both bound what this skill can
conclude and neither is a finding.

**A model is an attacker-influenced byte source with no failure mode.** Where the code
calls a language model and parses what comes back, that is input handling:
`JSON.parse(completion)` is a parser over attacker-influenced bytes, and a tool-call
argument is a message in a language somebody has to have written down. No new machinery is
needed — Step 1's no-failure-mode stage, Step 7's no-validated-type,
`context-sensitivity.md` for cross-field schema constraints and the SQL and shell sinks
all apply unchanged. What is different is that nothing upstream can reject, so the
recognizer at the boundary is the only one there is.

Relaying is not parsing, and the distinction is what bounds this. Tokens streamed to a
display, appended to a log, or handed back to the caller unexamined have no recognizer to
audit and no accept-set to compare against — there is nothing here for the skill to say.
The trust boundary is crossed at the point where something reads structure out of those
bytes: a field extracted, a tool name dispatched on, an argument coerced to a type, a
fragment concatenated into a query. Audit that point, not the call that produced the
bytes.

**Source review cannot establish a recognizer boundary against a physical adversary.**
Where the threat model includes fault injection, the instruction stream itself is
attacker-influenced — and corruption rather than skipping is the realistic model, so
countermeasures written against instruction-skipping defend the wrong thing. Say so in
Scope and stop; this skill reads code, and against that adversary the code is not what
executes.

If the code does not consume the input but decides whether something else may — a scanner,
an ingest gate, an IDS, a sanitizer — read `filters-and-detectors.md`. The requirement
there is a relation between the filter's accepted language and the consumer's, not a
property of either one alone.

For a whole tree, enumerate candidate parse sites and present the inventory before going
deep. Auditing whichever file you opened first, without saying so, produces a report that
reads as complete and is not.

## Step 1 — Inventory the input languages

For each attacker-controlled input:

- Name the format and the artifact that defines it: RFC and section, ASN.1 module,
  `.proto`, XSD, Kaitai `.ksy`, or "none — defined only by this code."
- Locate the entry point, meaning the first function to touch unvalidated bytes.
- Record what the code assumes has already happened to those bytes: framed, length-
  checked, decrypted, decompressed, canonicalized. Assumptions inherited from a caller
  are where the interesting bugs live, because nobody owns them. Mark which of those
  stages can fail and which cannot: a stage with no failure mode is not a recognizer, and
  it hands the next layer objects no sender ever sent.
- Record where the data *leaves*, and name the language it lands in. A component that
  builds a query, a command line, a path, a filter expression or a markup fragment is a
  writer as well as a reader, and the failure there is not a parser bug: the back-end
  parses correctly and its functionality is exposed without constraint. Read
  `unparsing.md`. A forwarding sink whose target language nobody has named is the same
  finding as a format with no grammar.

**Key the inventory by recognizer, not by format.** Before filling the table in, sweep the
tree for the format's magic values, tag constants and field names, and give every site
that knows the wire layout its own row, repeating the format in the Input column. A
format-keyed inventory hides implementation duplication, and implementation duplication is
where differentials live. Two rows sharing an Input value are siblings that must agree,
and they are Step 5's first candidates — named here, before Steps 2 through 4 spend the
audit's depth. This is Step 5's sweep run early, so it carries Step 5's caveat: check the
instrument before trusting it to have come back empty, since a clean sweep and an unread
file look identical in the output. Where the siblings implement one job over different
wire languages, no input reaches both and `differentials.md` has the decision diffs that
apply instead.

If a format has no written grammar, that is finding #1, ahead of anything in the code: the
accepted language is whatever the code happens to accept, which nobody has enumerated and
which changes with every patch. Read `grammar-inference.md` before recommending that
anyone recover one from the code, from traffic, or from a fuzzing corpus; the three give
different artifacts and support different claims.

Expect parsers all the way down. A protocol usually stacks several — framing, transport,
an application data unit, object headers inside it — each with its own language and
recognizer. Enumerate the stack rather than naming "the parser": every layer boundary is
where one layer's assumptions about another's output go unstated, and those are the
assumptions worth writing down. Wherever a layer separates signaling from data by a
delimiter, magic value, or in-band marker, ask whether payload bytes can produce that
marker; if they can, that recognizer will sometimes read data as signaling
(`format-design.md`).

Stacking is not the only shape. Where one stage's output decides *where and how* the next
one parses — an offset table, a directory, a length or a version read out of band — the
stages form a chain rather than a stack, and every later stage inherits every earlier
error. A mis-aimed parse does not yield a malformed object for validation to catch; it
yields a well-formed object the document does not contain. Any format with random access
or file offsets has this property, and `trust-chains.md` is where the shape, its two
common implementation forms, and the coverage measurement that exposes it are worked
through.

## Step 2 — Classify each input language

Place each format on the Chomsky ladder and justify the placement in one sentence. Read
`grammar-classification.md` for the ladder, its decidability consequences, and the red
flags that push a format upward; `context-sensitivity.md` whenever length fields, offsets,
or any cross-element relationship are present, which is almost always; `format-design.md`
if the project controls the format or the request is to change it rather than audit it;
and `<format>-format.md` for each format in the stack — `json`, `xml`, `yaml`, `asn1`,
`protobuf`, `cbor`, `multipart`, `zip`, `pdf`. The stack usually has more than one.

The sharpest informal test, and the one to apply first, is whether each element can be
validated on its own; a "no" means every element-local check in the code is incomplete
by construction. `context-sensitivity.md` has the rest.

Classify the recognizer as well as the language. The predictor of exploitable bugs is
the mismatch between the two — a format needing a stack, parsed by a flat loop with
boolean flags, has to make up the missing power somewhere, and it makes it up ad hoc in
the processing code.

Report where the implemented language is stronger than the format requires, and say
concretely what would weaken it. Where the *format's* class puts full recognition beyond
what anything can decide, say that too: hardening that parser spends against an
undecidable problem, and the recommendation is to weaken the format or recognize a
defined subset.

## Step 3 — Full recognition before processing

Find the point after which the input is fully validated, name it by file and function,
then establish that nothing acted on the input before it. Rule 2 is not "validation
happens somewhere"; it is that the accept-or-reject decision on the *whole* input
completes first.

- Is there a data type that can only hold valid input, and is it the type the rest of the
  code assumes? Raw buffer plus offsets means there is no boundary, only a convention
  that everyone downstream remembers to re-check. A parse can also succeed on well-formed
  input and construct the wrong thing — an unbounded ASN.1 integer landing in a
  platform-width int, a hexadecimal chunk length becoming a negative signed value — which
  is a parser bug even though nothing was malformed.
- Is recognition skipped, shortened, or deferred because the data was signed, arrived over
  an authenticated channel, came from another component of the same system, or came from
  a lower layer presumed to have filtered it? Authentication is not recognition, and layer
  boundaries are not filters.
- Does anything happen before that point that shouldn't — allocation sized from the input,
  dispatch on an unvalidated tag, a state transition, a side effect, a log write, a
  cryptographic operation? Each is processing, and a violation even when the arithmetic
  behind it is correct.
- Is rejection total and loud? A half-initialized structure, a partially advanced cursor,
  or an error code the caller ignores is not a rejection. Neither is resynchronizing after
  a bad element; that is a step of the machine in `weird-machines.md`.

Never assume a check exists because it would be sensible to have one. Find it in the code
or report it missing.

A transform claiming to be **invertible** is a third case, and neither the parser
questions above nor `unparsing.md` reach it: it produces a representation rather than a
value, and the relation asserted between the writer and the reader is identity rather than
meaning. Serialization round trips, content-addressed chunking, compression wrappers,
canonicalization, any design that stores a recipe and replays it later. The claim is a
Rule 3 claim, so it can only be tested for — but unlike most Rule 3 cases it is cheap and
mechanical to test, and `differentials.md` has the test and the input classes that break
it, `unparsing.md` the adversarial form where the data holds control tokens of the output
language, and `second-parsers.md` the invertibility and injectivity obligations the claim
carries. Finding the contract written down is not the same as exercising it: a transform
whose central claim nobody ran is a *listed* row in the inventory, not a clean one.

**Streaming is the hard case and must be called out.** Processing element *k* while *k+1*
is unread cannot be full recognition, so the rule holds only per element, and only if no
later element can change the interpretation of an earlier one — which offsets,
back-references, trailing dictionaries, and trailing length or checksum fields all break.
Where the code streams and the format does not permit it, the finding is against the pair,
and the fix is buffering the whole input or weakening the format.

Scattered validation is the shotgun-parser pattern; read `shotgun-parsers.md`. Two things
to bring back: "there is no recognizer boundary" beats a list of the checks missing at
each site, and the pattern is often a symptom of a format that admits no clean recognizer,
so return to Step 2 before recommending a refactor. Read `parser-combinators.md` before
recommending a generated or combinator-based recognizer, and when auditing one that
exists; read `verified-parsers.md` as well wherever the recognizer was generated from a
grammar or anyone claims it is verified, because that claim names a perimeter and the
perimeter is where the findings are.

## Step 4 — The session language

If the input is an ongoing interaction, apply Rule 2 again at the level of message
sequences: the session must be recognized before the message is acted on. Read
`session-languages.md`. Four questions, in order:

- **Is the session language written down anywhere?** Most specifications give a message
  grammar and no state machine. If there is none, say so — it is the session-level
  equivalent of a format with no grammar.
- **Where does the state machine live in the code?** An explicit automaton, a dispatch
  table reinstalled per phase, the program counter, a scatter of boolean flags, or
  nowhere. The last three are shotgun parsing at the session level; report them in those
  terms.
- **What happens for every message in every state?** Implementations are input-enabled
  whether or not anyone designed for it: in each state, every message type can arrive.
  Build that matrix. The cells the specification does not cover are where the flaws are,
  and "the spec doesn't say" is the finding rather than an excuse.
- **What did the handshake settle?** Negotiated versions, extensions, compression, window
  and frame sizes are session state too, because they change how later messages are read.
  A check consulting a default where it should consult the negotiated value is wrong only
  on sessions using that option, which is why it survives testing.

Session languages are usually regular, so unlike most message formats they can be
recognized exactly and compared mechanically against a specification or another
implementation; say so when it applies. This generalizes beyond network protocols to
chunked file formats, object lifecycles, confirmation flows, and any API whose acceptable
calls depend on history.

## Step 5 — Hunt parser differentials

Read `differentials.md` for what a differential is and how one becomes an exploit, and
`second-parsers.md` for the catalogue of where the second parser hides — the component that
decides which format the bytes are, the stage that cannot reject, and the reader who is a
person. Concretely, in this codebase: grep for the format's magic values,
tag constants, and field names across the whole tree, since every additional site that
knows the wire layout is a candidate second parser. Then look for a length computed in
more than one place, a fast path beside a general path, validation performed on a decoded
form while processing uses the raw form, any signature or checksum covering a byte range
that is not exactly the range that gets parsed, and the code that decides *which* format
the bytes are — a detector run before the parser is a parser with a smaller domain.
Sessions have differentials too: two peers, two roles, or a fast path and a resumption
path that disagree about which sequences are permitted.

Where two components implement the same job over *different* wire languages, no input
reaches both and there is nothing to feed a differential test; `differentials.md` has the
four decision diffs that apply instead, and the rule they share — an invariant asserted in
one sibling is a claim about the other.

Before reporting that a sweep came back empty, check the instrument: `grep` skips files it
judges binary without saying so, so pass `-a` and run a positive control against something
you know is present. A clean sweep and an unread file look identical in the output.

## Step 6 — Weird machines

Ask what an attacker can *compute* here, not just what can crash. Read
`weird-machines.md`. The test is three ingredients: state that persists
between input elements, the ability to supply an arbitrary sequence of elements, and
input-controlled branching. Together they make the input a program and the handler an
interpreter. Look hardest at metadata rather than payload — offsets, indices, relocation
and cross-reference tables, anything where a field names a position — and at error and
resynchronization paths, which are how weird states are usually entered.

Where accidental programmability is present, characterize the machine rather than listing
symptoms; `weird-machines.md` has the checklist and the report wording. Do not stretch for
it — a tag selecting among validated behaviors, with no state carried between elements, is
a switch statement, and calling it a weird machine costs the report its credibility
elsewhere.

## Step 7 — Implementation idioms

Read `<language>-idioms.md` for the language in front of you and only that one — `c`,
`cpp`, `java`, `javascript`, `lua`, `perl`, `python`, `rust`, `shell`, `sql`.
For C++, read `c-idioms.md` first; all of it still applies.

Shell and SQL are different in kind: usually not the language the parser is written in
but the language it writes *into*. Read `sql-idioms.md` whenever code in any host language
builds SQL, and `shell-idioms.md` whenever it builds a command line, alongside the file
for that host language. `unparsing.md` has the general argument both are instances of, and
covers the output languages that have no file of their own.

These are the mechanisms by which a structural weakness becomes an exploit, and they come
last because they are downstream of everything above. If this step produces more findings
than Steps 1 through 6 combined, the audit has drifted into an ordinary code review — go
back to Step 3, establish the recognizer boundary, and return here.

Three failures recur in every language; each idiom file names its local spelling.

- **No validated type** — `char *` and a length, a `span`, a borrowed slice, a `dict`
  straight out of a JSON decoder. Raw bytes with annotations, so every consumer either
  re-validates or doesn't.
- **Resources sized by the input** — allocation from a length field, recursion depth from
  nesting depth, decompression ratio from the archive. The safe form is a bound that is a
  documented property of the format, checked before the resource is committed.
- **Library defaults that differ from the specification** — duplicate keys, numeric
  coercion, lossy decoding, trailing-data tolerance, unknown fields. Two implementations
  diverge here without anyone writing a line of parsing code, so check them even in a
  codebase that contains no parser of its own.

## The report

Read `reporting.md` before writing up: it has the required structure, the finding
template, the calibration rules for what belongs in a finding and what does not, and the
three coverage disclosures — a depth per inventory row, an outcome per step, and a
reachability per finding — which are what keep an unexamined thing from reading as a clean
one. Skim it early on a long audit so findings get framed right the first time, and note
that depth and reachability are recorded as you go rather than reconstructed at the end.

## Sources

- L. Sassaman, M. L. Patterson, S. Bratus. A Patch for Postel's Robustness Principle. IEEE
  Security & Privacy, March/April 2012 — Rule 1, computational power as privilege, stated
  there as the third of the three patched design rules.
- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — Rule 3: that two
  components' agreement on a language is undecidable above deterministic context-free, so
  composition can only be tested for; and the split of Steps 3 and 4 into syntactic
  validity followed by a valid transition in the state machine.
- L. Sassaman, M. L. Patterson, S. Bratus, A. Shubina. The Halting Problems of Network
  Stack Insecurity. USENIX ;login: 36(6), 2011 — the same split, stated for a network
  stack, and the framing of a protocol's grammar and its state machine as one question
  asked twice.
- M. Tullsen, W. Harris, P. Wyatt. Research Report: Strengthening Weak Links in the PDF
  Trust Chain. LangSec / IEEE SPW 2022 — the validator-versus-parser distinction the
  scoping step turns on, and the observation that a tool matching a specification exactly
  would reject much of the real corpus.

---

Licensed under the 2-clause BSD licence; see `LICENSE`.
