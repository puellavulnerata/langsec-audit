# hallberg-hammer-ics-2016

## What it is

Twenty-six slides by Sven M. Hallberg, Adam Crain, Meredith L. Patterson and Sergey
Bratus, `the state of hammer: ready for ics`, presented at the LangSec workshop at IEEE
Security & Privacy on 26 May 2016. It is an experience report on writing a full DNP3
recognizer in the Hammer parser-combinator library and deploying it as a validating proxy
in front of an ICS outstation, with ELFbac enforcing the recognizer boundary inside the
process. The interesting half is not that it worked but what resisted: DNP3's
specification states its grammar in a form that omits most of the constraints the format
actually has, so the deck's central finding is about *where syntax goes when the grammar
will not hold it*. Code is released at `github.com/pesco/dnp3` and
`github.com/sergeybratus/proxy`; ELFbac at `elfbac.org`. Roughly a third of the deck is
code and screenshots.

## Claims and figures

Slides carry their own numbers; those are used below, with appendix slides marked as such.

- **Slogan** (slide 2). "Start with a grammar, stay with a grammar! But what is it?" The
  second half is the deck's real subject.
- **The three DNP3 layers** (slide 3 and appendix). Application: `AppHdr (ObjHdr
  Object*)*`. Transport, "think TCP": `(SeqNo Flags Payload)+`. Link, "think Ethernet":
  `Header CRC (Payload CRC)*`.
- **The application-layer grammar** (slide 4). `AppHdr = SeqNo Flags FunctionCode`;
  `ObjHdr = Group Variation PC RSC Range`; `Object = Prefix? ObjectData`.
- **What that grammar cannot say** (slide 5). It "fails to express dependencies between"
  four pairs: Flags and FunctionCode; FunctionCode and (Group, Variation); RSC, Range and
  PC; and (Group, Variation) and Objects.
- **Where the constraints actually live** (slide 6, "a peek into the spec", captioned
  "DNP3 Complex!?!"). Screenshots of the specification show per-group tables of permitted
  request and response function codes and qualifier codes — Table 12-4 for group 3
  double-bit binary inputs, and a device-profile implementation table keyed by object
  group and variation — alongside a prose Notes clause, A.23.1.2.3, stating that read
  requests and responses shall use qualifier code 0x07 and a range field value of 1 for
  that object. The constraints are published; they are published as tables and prose, not
  as grammar.
- **Complexity shifting** (slides 7–8). "Syntax spills into 'semantics'", then "Syntax
  spills… where?!?" and "'Obvious' constraints are not in spec." The illustration on slide
  8 is DNP3 object group 51, common time-of-occurrence: an object with relative time is
  interpreted against a Time and Date CTO object, several CTOs may appear in one response,
  and each data object's time is relative to the *immediately preceding* CTO. A running
  context, established by earlier elements, that decides what later elements mean.
- **A grammar fragment** (slide 9). The "select" function as `sel_pcb = h_sequence(pcb,
  h_many1(pcm))`, `sel_oblock = h_choice(sel_pcb, crob, anaout)`, `select =
  h_many(sel_oblock)`.
- **Deployment** (slide 10, "application: validating proxy"). A bump-in-the-wire proxy
  carrying bidirectional TCP streams between a DNP3 fuzzer on the master side and an
  outstation, containing **two dissectors, one per direction** — request language and
  response language recognized separately.
- **ELFbac integration** (slide 11). Intra-process memory isolation based on ELF sections,
  able also to restrict system-call access; "behavioral access control" to capture
  programmer intent. Four policy rules are listed: only the main loop may call the OS;
  only the OS may write to the input buffer; only the parser may read from the input
  buffer; the rest of the application can read parse results.
- **ELFbac's costs** (slide 12). The application must be designed for separation; normal
  `malloc` is "not (yet) captured"; overcommit makes custom heaps feasible but memory
  accounting can get in the way, because "we want to allocate address space"; Hammer
  worked well with a custom allocator, and that allocator is reusable.
- **How they validated it** (slide 13). Fine-grained unit tests ("lots of unit tests"),
  tests for common DNP3 bugs, Valgrind, fuzzing with AFL and Aegis, and building under
  different compilers.
- **What that found** (slide 14, "results", captioned "I survived American Fuzzy Lop").
  AFL found a resource exhaustion **in Hammer**, since fixed, annotated "length fields…";
  directed tests found an integer overflow, annotated "count fields…".
- **The roadmap claim** (slide 15). "Grammar is not everything but… it seems to help with
  everything": parsers naturally decompose for testing; well-factored code is easier to
  maintain and extend; decomposition helps separation of privileges.
- **Performance and memory costs** (slide 16). Speed: "sequential tries vs table lookups",
  with the aside "CFGs are good!". Memory: "generic data representation blows up packed
  structures", with the open question "can we separate pure validation?"
- **Engineering costs** (slide 17). The EDSL has a learning curve; debugging is difficult
  — opaque stack traces and "error messages?!?"; and the framework has limitations, three
  named: allocator support, sync or async I/O, and incremental processing.
- **What an opaque stack trace looks like** (slide 18). A screenshot of a backtrace whose
  legible frames are `parse_choice`, `perform_lowlevel_parse`, `h_do_parse`,
  `parse_length_value`, `parse_action`, `parse_sequence`, `parse_choice` — combinator
  internals, repeating, with no grammar rule named. It is also the only place in the deck
  that evidences the length-value combinator being used.
- **Lessons** (slide 19). Learn a protocol's true syntax. Don't shift language complexity
  out of parsing; do isolate and capture complexity. Avoid lengths and counts if possible.
  "Use CFG parsing algorithms for network protocols (!)" — the exclamation mark is theirs.
- **A CROB object** (appendix). `h_sequence(h_bits(4,false), bit, bit, tcc, h_uint8(),
  h_uint32(), h_uint32(), status, dnp3_p_reserved(1))` — a 4-bit op type, two flag bits, a
  count, two millisecond timers, a 7-bit status and an explicit reserved bit, all in the
  grammar rather than in shift-and-mask code.
- **Error handling inside the grammar** (appendix, "apphdr in our parser"). Alongside
  `H_RULE(reqfc, h_int_range(fc, 0x01, 0x21))` and the valid-function-code choices, the
  grammar defines `H_ARULE(ereqfc, h_right(h_and(h_not(anyreqfc)), fc))` and the matching
  `erspfc`, and the header rule is a choice whose last alternative uses them. The
  *invalid* function code is a named nonterminal, so a malformed header parses to an
  explicit error object instead of failing.
- **The four obstacles** (appendix, "dnp3 could be context-free"). Packet lengths, object
  counts, syntactic error handling, and complex header field relations.
- **The link-layer construction** (appendix, "parsing variable-length data"). For `Header
  CRC (Payload CRC)*`: "Generate parsers for CRC'ed blocks of size 1-16. Extend to parsers
  for sizes 0-255. Dispatch on length field to appropriate parser." The 1–16 is the size
  of one CRC'ed block; the 0–255 is the range the one-byte link-layer length field can
  express.

## Generalizes

- **Complexity shifting as a question to ask of a specification.** Where does syntax spill
  out of the published grammar — into tables, into Notes clauses, into "obvious" rules
  that are written nowhere? Any format with a published grammar can be diffed against its
  own prose this way, and the answer predicts where the implementation will have scattered
  its checks.
- **The four obstacles** — packet lengths, object counts, syntactic error handling,
  complex header-field relations — as a checklist against any binary protocol's claim to
  be context-free.
- **Error handling is part of the syntax.** Where a protocol must *respond* to a malformed
  message rather than drop it — true of most ICS and request/response protocols — the
  error cases are in the language, and a grammar that omits them pushes error handling out
  of the recognizer. Naming the invalid case as a nonterminal keeps it in.
- **A running context set by earlier elements.** Group 51's CTO is a general shape: an
  element that changes the interpretation of every element after it until the next one of
  its kind. It is not a length, not an offset and not a back-reference, and it breaks
  streaming for the same reason those do.
- **The enumerate-and-dispatch weakening.** Where a length field ranges over a small
  finite set, a parser per length plus a dispatch turns the length from data the code
  computes with into a choice among fixed alternatives — a regular construct — without
  touching the wire format.
- **A per-direction recognizer at a proxy.** Request and response are different languages;
  a validating front end needs one recognizer for each, and saying so is more precise than
  "put a parser in front of it".
- **The honest costs of the recommendation**, all of which are properties of combinator
  libraries generally: the EDSL learning curve, stack traces through combinator internals
  rather than grammar rules, generic result representations inflating packed structures,
  sequential alternation against table dispatch, and the framework's own limits on
  allocation, I/O model and incremental processing.
- **Enforcement rather than convention.** ELFbac's four rules are a general statement of
  what a recognizer boundary means when it is mechanically enforced, and its costs — the
  application must be designed for separation, and the allocator has to be captured — are
  general too.

## Specific

- DNP3's layer grammars, its object groups and variations, group 51's CTO, the CROB
  layout, and the 1–16-byte CRC'ed link-layer block: facts about DNP3.
- The AFL and directed-test findings are about one parser and one version of Hammer in
  2016.
- The Hammer API names, the ELFbac policy syntax, and the state of `malloc` capture are
  facts about those two tools at that date.
- "Use CFG parsing algorithms for network protocols" is advice grounded in this one
  experience; the deck offers no measurement behind it.

## Audit actions

- **Diff the published grammar against the published prose.** For any format with both,
  list the constraints stated in tables and Notes that the grammar cannot express, then
  find where each is checked in the code. That list is the specification-level finding and
  the downstream checks are its instances.
- **Ask whether the format has a running context.** Is there an element whose effect is to
  change how subsequent elements are read until superseded — a time base, a code page, a
  dictionary, a coordinate origin, a compression state? If so, element-local validation is
  incomplete and streaming is unsafe past that point.
- **Check whether the error language is in the grammar.** Where the protocol requires an
  error *response*, look for the invalid case as a named rule. If malformed input is
  handled by the parse merely failing and something downstream deciding what to say, error
  handling has left the recognizer.
- **Where a length field has a small finite range, ask why it is not enumerated.** The
  construction is available off the shelf and is the cheapest instance of the weakening
  move `format-design.md` recommends.
- **When auditing a combinator-based recognizer, ask what the framework cannot do.** The
  three limits named here — allocator support, sync versus async I/O, and incremental
  processing — decide whether the recognizer can be used where the system needs it, and
  the third bears directly on whether Rule 2 can be satisfied at all in a streaming
  deployment.
- **At a validating proxy, count the recognizers.** One per direction is the minimum; a
  proxy with a single dissector is recognizing one language and forwarding the other.
- **Where a recognizer boundary is claimed, ask what enforces it.** ELFbac's four rules
  are the template for what the answer looks like when it is not "convention": who may
  write the input buffer, who may read it, who may call the OS, and what the rest of the
  program may see.

## Rules

- **Rule 1** through the classification argument: the deck's whole "could DNP3 be
  context-free" thread is a Rule 1 exercise, and its four obstacles name what pushes a
  binary protocol up the ladder.
- **Rule 2** through the deployment: semantic actions run after a successful parse, ELFbac
  makes the recognizer boundary a memory-access property rather than a convention, and the
  framework's lack of incremental processing is the honest limit on where that boundary
  can be placed.
- **Rule 3** only indirectly. A validating proxy in front of an outstation is a
  composition, and the deck neither raises nor addresses whether the proxy's accepted
  language matches the outstation's.

## Limits

- A 26-slide experience report. No evaluation, no benchmark, no coverage measurement, no
  comparison against the hand-written DNP3 parsers it would replace. The speed and memory
  costs on slide 16 are stated as concerns, with no numbers attached to either.
- The fuzzing results are two findings with no counts, no duration, no corpus description
  and no severity assessment. The resource exhaustion is attributed to Hammer itself and
  reported as fixed; the deck does not say whether the integer overflow was in the library
  or in the DNP3 grammar.
- "Ready for ICS" is the title's claim and nothing in the deck tests it: there is no
  deployment in production, no interoperability testing against real outstations, and no
  performance figure for a proxy on a control network.
- No claim that the DNP3 grammar is complete or correct. It is a grammar they wrote; its
  accept-set is not compared against the specification or against any implementation.
- The deck does not name the Hammer backends, does not mention `h_compile`, and does not
  discuss which backend the DNP3 grammar compiles under. Nothing here supports a claim
  about backend-based classification.
- ELFbac is integrated, not evaluated: no overhead figure, no assessment of what the
  policy would stop, and the admission that ordinary `malloc` is not yet captured means
  the isolation shown is partial.
- "Use CFG parsing algorithms for network protocols" is a lesson drawn from one protocol
  and is in tension with the deck's own use of a PEG-style combinator library.

## Existing coverage

Well mined already: `parser-combinators.md` cites it four times, `peg-packrat.md` twice,
and `grammar-classification.md` and `weird-machines.md` once each.

**What rests on this deck, and whether it holds.**

- `references/parser-combinators.md:9–11`, "start with a grammar, stay with a grammar."
  **Supported**, slide 2. The file uses it as a frame for both directions of its advice,
  which is a fair extension of a one-line slogan.
- `references/parser-combinators.md:127–145`, complexity shifting: the application-layer
  grammar, the four unexpressed dependencies, constraints living in prose Notes, and
  "'obvious'" constraints written nowhere. **Supported** in every part — slides 4, 5, 6
  and 8 — and the quoted Notes fragment is a fair rendering of clause A.23.1.2.3 as
  reproduced on slide 6. The bolded conclusion at lines 142–143, that shotgun parsing is
  the default outcome of a specification whose syntax spills into its prose, is the
  corpus's inference and is correctly not presented as a quotation.
- `references/parser-combinators.md:147–149`, the four named obstacles. **Supported**,
  verbatim from the appendix.
- `references/parser-combinators.md:153–160`, the link-layer construction. **Overstated by
  misreading.** The prose says "generate a parser for each block size in the format's
  finite range — 1 to 16 CRC'ed blocks, extended to cover 0–255", which reads 1–16 as a
  *count of blocks*. The deck says "Generate parsers for CRC'ed blocks of size 1-16" — 1
  to 16 is the size in bytes of one CRC-protected block, and the extension to 0–255 covers
  the payload lengths the one-byte length field can name. Everything the passage concludes
  from the construction survives the correction; the two numbers need re-describing as
  sizes and lengths rather than counts. Suggested replacement for the dashed clause: "—
  parsers for CRC'ed blocks of 1 to 16 bytes, extended to cover the 0–255 payload lengths
  the link layer's length field can express —".
- `references/parser-combinators.md:73–76`, "Fuzzing the DNP3 Hammer parser found resource
  exhaustion driven by length fields, and directed tests found an integer overflow in
  count fields." **Supported with a scope slip.** Slide 14 says the resource exhaustion
  was found *in Hammer* and has been fixed; the sentence as written reads as a defect of
  the DNP3 parser. The conclusion the file draws from it — that the framework removes the
  memory-corruption class but not the arithmetic class — is unaffected and is if anything
  strengthened, since the bug was in the framework.
- `references/parser-combinators.md:258–262`, ELFbac. **Supported**, slide 11, and
  slightly incomplete: the deck lists four policy rules and the prose gives three,
  dropping "only the OS may write to the input buffer", which is the rule that stops the
  application from editing the bytes the parser is reading. Slide 12's costs — the
  application must be designed for separation, and ordinary `malloc` is not captured — are
  nowhere in the tree, which matters because they are what the recommendation costs.
- `references/parser-combinators.md:268–282`, honest costs. **Supported** for all four
  items present. Three of the deck's costs are missing: the framework limits on allocator
  support, sync versus async I/O, and incremental processing. The third is the one an
  auditor needs, because SKILL.md Step 3 treats streaming as the hard case and a
  recognizer library that cannot parse incrementally decides that argument.
- `references/grammar-classification.md:194–195`, "Hammer as a vehicle built for writing
  the grammar down." **Supported.**
- `references/weird-machines.md:74–79`, the Interpreter pattern, with "DNP3's object group
  and object variation" as the standard example of a type field plus a variation field
  jointly selecting how the rest of the input is read. **Supported** by slide 4's `ObjHdr
  = Group Variation …`, slide 5's dependency between (Group, Variation) and the objects
  that follow, and slide 6's per-group tables.
- `references/peg-packrat.md:5` and `:13` list Hammer among PEG descendants; the deck
  supports Hammer being a combinator library and says nothing about PEG semantics.
- `references/peg-packrat.md:190–206`, the backends as a classification oracle — the list
  `PB_REGULAR`, `PB_LL`, `PB_LALR`, `PB_GLR` and `h_compile`, and the recommendation to
  compile to the weakest accepting backend as a standing check. **Not found in this
  source**; the deck never mentions a backend. `resolutions.md:255` already records this
  as unresolved and is right. Note for whoever fixes it: the *existence* of the backend
  set is in `patterson-state-of-hammer-2015` ("All backends complete — Packrat, GLR, LALR,
  LL(k), regex"), but the `PB_*` symbol names and `h_compile` are in no corpus paper and
  come from the library's own documentation.
- `references/peg-packrat.md:210–216`, bit-orientation and `h_length_value`.
  Bit-orientation is **supported** — `h_bits(4, false)` on slide 1 and the CROB object in
  the appendix, which is the better citation because it shows a whole object built from
  unaligned fields. `h_length_value` is **not named anywhere in the deck**; the only
  evidence is the frame `parse_length_value` in the stack-trace screenshot on slide 18.
  `resolutions.md:256` justifies the row with "the deck's DNP3 grammar uses the
  length-value construction", which is true only via that image. Defensible, but the
  citation should say so.
- `references/peg-packrat.md:218–222`, the `h_attr_bool` caveat — an arbitrary predicate
  attached to a parser, invisible to the backends, so a grammar's compiled class says
  nothing about its predicates. **Not found in this source.** Neither `h_attr_bool` nor
  the `validate_crc` and `validate_len` predicates named in `resolutions.md:257` occur
  anywhere in the deck: not in its text layer, and not in any of its seven images, which
  are the two layer diagrams, the spec screenshot, the group 51 example, the proxy diagram
  and the stack trace. That resolution row's justification does not hold. What the deck
  *does* show is a different mechanism — the syntactic predicates `h_and` and `h_not` in
  the appendix's `apphdr` excerpt, used to name the invalid-function-code case — and those
  are visible to a backend, so they do not support the caveat either. The caveat may well
  be true of Hammer; it needs a source that is not this deck.
- `langsec-papers/notes/patterson-state-of-hammer-2015.md` inherits both errors,
  describing `peg-packrat.md` as carrying "`h_length_value` as the counting automaton off
  the shelf, and the `h_attr_bool` caveat" sourced to this deck, and building its own
  verdict on extending that caveat. The verdict survives —
  `h_put_value`/`h_get_value`/`h_bind` are still escape hatches from a declared grammar —
  but the caveat it extends is not this deck's.

**Judgements.** One misreading (`parser-combinators.md:153–160`, block sizes read as block
counts), one scope slip (`:73–76`, a Hammer bug reported as a DNP3-parser bug), one
incomplete list (`:258–262`, three of four ELFbac rules), and one attribution that this
deck does not support (`peg-packrat.md:218–222` and `resolutions.md:257`, `h_attr_bool`
with named predicates). Everything else that rests on the deck holds.

**What the tree does not draw from it and could.** The running-context shape from object
group 51 — an element that resets the interpretation of everything after it until the next
one — has no entry in `context-sensitivity.md`, which covers lengths, offsets and
cross-references but not this. Error handling as part of the syntax, with the invalid
function code as a named nonterminal, is a technique nothing in the tree describes, and it
is the concrete answer to one of the four obstacles the tree already quotes. The framework
limits — especially incremental processing — belong in `parser-combinators.md`'s honest
costs, because they decide whether the recommended recognizer can be placed where a
streaming system needs it. ELFbac's costs belong beside ELFbac. And the two-dissector
proxy is the ICS instance of `shotgun-parsers.md`'s "front it with a validating
recognizer", worth having for the per-direction point that recipe does not make.
