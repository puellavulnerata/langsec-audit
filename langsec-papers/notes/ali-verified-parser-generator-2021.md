# ali-verified-parser-generator-2021

## What it is

Sameed Ali and Sean Smith (Dartmouth) present a work-in-progress toolkit that compiles a
declarative parser description into C for microcontrollers. A parser description language
(PDL), written in Clojure and built from four constructs — TAG, LEN, REPEAT-N and SEQ —
compiles to a finite state machine, which is emitted as a C data structure and executed by
a single generic simulator function whose memory safety and termination are checked by
Frama-C. The motivating target is the Bluetooth Low Energy link layer, whose Sweyntooth
vulnerabilities were implementation bugs rather than protocol flaws, and whose devices are
frequently unpatchable (medical implants) and run RTOSes without ASLR or DEP. The
generated validator was injected into the Ubertooth One's BLE firmware — an ARM Cortex-M3
with 16 KB of RAM — in front of the existing application code, and attacked with
hand-crafted malformed packets from an nRF52840 dongle.

## Claims and figures

- The PDL is exactly as expressive as a finite state machine; registers holding each
  construct's result are write-once and exist only to collapse states, and the paper
  states explicitly that they do not raise the automaton's power (Section 2, Section 2.1).
- The FSM's alphabet is deliberately `{0,1}` rather than bytes, because an automaton whose
  symbol is a byte cannot recognize a field smaller than a byte, and the BLE LL header has
  four single-bit fields (Section 5). The consequence stated in the same passage: for
  grammars with no sub-byte fields a coarser alphabet would be usable.
- The LEN construct assumes a maximum finite length. The authors distinguish their
  approach from Grosch, Koenig and Lucks's calc-regular languages on exactly this ground:
  assuming a bound lets a finite state machine do the work, "albeit a very large one," and
  they argue the assumption is realistic because most binary formats cap packet size
  (Section 1, Section 2.1).
- The first encoding, an explicit transition table of edge tuples, produced a binary too
  large for the Ubertooth One's 16 KB (Section 4). The replacement drops the table: states
  are labelled implicitly as a complete binary tree, node `m` having children `2m+1` and
  `2m+2`, so the simulator computes the next label arithmetically and compares the halting
  label against an accept list. Its cost is that a state is held in a 32-bit integer, so
  at most 32 bits are consumed per call and no single construct may exceed 32 bits — the
  authors report having seen no construct longer than 8 bits (Section 4).
- Frama-C annotations establish termination, a non-zero input buffer, that every array
  element is a valid memory location, and that the function writes no non-local memory
  (Section 3.1, Figures 11 and 12). Parsing is O(n) in input bits, one bit per transition
  (Section 3.2).
- Injecting the validator increased the firmware image by 5% (Section 7).
- The hardened parser rejected malformed packets carrying invalid tag values, oversized
  length values, and packet types outside the grammar (a SCAN_REQ where only ADV_IND was
  admitted); the only named exploit class prevented is Link Layer Length Overflow (Section
  6, Section 7).
- Future work names what is not done: the PDL-to-FSM translation is not proved, the
  verification "only covers memory safety and termination," Sweyntooth exploits have not
  been run against it, and no throughput measurement exists (Section 8).

## Generalizes

**"Verified" here has a shape worth recognizing separately.** The corpus already says a
verification claim is scoped and the audit's job is to find the edges. Ali and Smith's
split is a variant not yet named: the proved artifact is a *generic interpreter*, and the
format-specific part rides through it as data. The proof is therefore grammar-independent
— it holds for every format compiled with the toolkit — and correspondingly says nothing
whatever about any grammar. Memory safety and termination hold for whatever FSM the
compiler emits, including one that accepts the wrong language. When a project describes a
generated parser as verified, ask which of the three links carries a proof: specification
to grammar, grammar to automaton, automaton to execution. Here only the third does.

**The magnitude of a length bound decides whether the finite construction is real.**
Bounding a field makes the language finite and hence regular, which the corpus correctly
dismisses as worth nothing when the bound is ASN.1's 2^1008. Ali and Smith are the case at
the other end: an 8-bit BLE length field bounds the payload at 255 bytes, and with a state
representation that avoids transition tables the automaton fits in 16 KB. The refinement
is not that bounding lowers the class usefully — it does not — but that at small bounds
the finite recognizer is an engineering option rather than a formality, and the thing that
decides it is the representation, not the state count.

**A recognizer's alphabet must be no coarser than the format's smallest field.** Where a
format has sub-byte fields and the recognizer's unit is a byte, those fields are outside
the recognizer by construction and get handled by masks and shifts in the processing code.
That is the shotgun-parser pattern at bit granularity, and it is invisible to any review
that looks only at whether a grammar exists.

**Restricted state is safe; unrestricted state is not, and the boundary is close.** Ali
and Smith invoke the classical result that a finite automaton with two counters is
Turing-equivalent as their reason for insisting the PDL's registers be write-once and
used only to merge states. This sharpens the accumulator construction the corpus already
carries: a counter loaded from the input, decremented once per consumed byte and required
to be zero at acceptance is the safe form; a counter freely written and branched on is
not, and two of them are enough to lose decidability entirely. The audit question is
which kind the parser's "couple of flags and counters" are.

**A recognizer can be retrofitted in front of code nobody may rewrite, and it can be
costed.** The deployment is Rule 2 imposed on legacy firmware without touching it: the
validator runs first, and the application code runs only on accepted packets. The corpus
already recommends a whitelist in front of an unfixable parser; this is the non-learned,
verified-automaton form of that recommendation, with a number attached — 5% image growth
on a 16 KB device.

**Enumerated tag values belong inside the recognizer.** The TAG construct carries the
dictionary of admissible values, so an out-of-enumeration tag is a parse failure rather
than a `default:` branch downstream. Wherever tag validity is enforced by the dispatch
switch instead, the dispatch is the recognizer.

**Surface syntax is a security property of the grammar artifact.** The paper's argument
against regular expressions is not that they lack power — the language is regular either
way — but that the regex encoding of these constructs is unreadable, so nobody writes or
reviews it. A grammar that exists but cannot be read is close to a grammar that does not
exist.

## Specific

- The BLE LL packet layout: a two-byte header of a 4-bit PDU type, 1-bit RFU, 1-bit ChSel,
  1-bit TxAdd and 1-bit RxAdd, then an 8-bit length, then a payload.
- The `2m+1` / `2m+2` implicit state labelling and its 32-bit ceiling. It works because
  the alphabet is binary and branching is at most two-way; it is a table-compression
  trick, not an audit action.
- The `cons_t` struct layout, the Clojure compiler, Frama-C, Ubertooth One, nRF52840, and
  the Sweyntooth family as motivation.

## Audit actions

- When a parser is described as generated or verified, ask three questions before
  crediting it: which binary carries the proof, which properties (memory safety,
  termination, functional agreement with a grammar?), and whether the grammar-to-automaton
  translation is inside the proof. Ali and Smith's answer is the simulator, memory safety
  and termination, and no.
- For any bit-packed header, ask what the recognizer's alphabet is. Grep for
  mask-and-shift extraction of sub-byte fields (`>> `, `& 0x0f`, `& 1`, bitfield struct
  members) and check whether each extracted field is validated by the recognizer or merely
  read out of it.
- Grep tag dispatch for `default:` and `else` arms. If an unknown tag value can reach
  dispatch at all, the tag enumeration is not part of the accepted language.
- Enumerate the mutable state the parser carries between input elements, and for each item
  ask whether it is loaded once from the input and monotonically consumed, or freely
  written and branched on. Two of the latter is a computability claim, not a style
  comment.
- Where the consumer cannot be modified — shipped firmware, an unpatchable device, a
  vendor binary — a generated recognizer placed in front of it is an available
  recommendation, and 5% image growth on a 16 KB microcontroller is the reference cost to
  quote. Pair it with the caveat below.
- Where a format can be brought down to regular, say so in the report and say what it
  buys: equivalence of two recognizers becomes decidable, so Rule 3's agreement can be
  established rather than only tested for. This is the same property the corpus already
  exploits for session languages.

## Rules

Rule 1 above all: the entire design is a deliberate cap on the recognizer's computational
power, and the register discipline, the binary alphabet and the bounded LEN construct are
each a choice about where the ceiling sits. Rule 2 in the deployment: the validator's
verdict gates all subsequent processing of the packet, which is the recognizer boundary
made physical at a firmware interface. Rule 3 by availability rather than by exercise: at
the regular rung equivalence is decidable, and the paper claims that as a benefit without
performing any equivalence check.

## Limits

- Work in progress by the authors' own title. No throughput, latency, RAM or cycle cost is
  measured; the 5% is firmware image size on one device.
- The verification covers the simulator function only. The PDL-to-FSM compiler is
  unverified, and nothing establishes that the emitted FSM accepts the BLE specification's
  language. A compiler bug produces a memory-safe, terminating recognizer for the wrong
  language.
- OR and REPEAT-* are not implemented. Without OR the PDL cannot express "one common
  header followed by a payload whose grammar depends on the PDU type," which is the actual
  shape of BLE LL — so what was demonstrated covers the header and a single payload form,
  not the protocol. The authors identify OR-with-predicates as the missing piece
  themselves.
- The evaluation is hand-crafted malformed packets from one transmitter against one
  receiver, with no systematic coverage and no count of packets sent or rejected.
  Sweyntooth exploits were not run. "Effective against malformed packets" rests on a
  demonstration, not a measurement.
- The claim that binary formats have a bounded maximum size is asserted from experience,
  not surveyed. Formats with unbounded or very large length fields fall outside the
  approach, and the authors' own future work is to reach beyond regular languages.
- No single construct may exceed 32 bits in the optimized simulator. The authors report
  never having needed more than 8, which is a statement about BLE.
- Registers are finite and write-once; the paper gives no count and no analysis of what
  happens when a grammar needs more than the implementation provides.
- The validator-in-front deployment creates precisely the object Step 5 hunts for: a
  second recognizer with a smaller domain sitting ahead of the application's own parsing
  of the same bytes. The paper does not discuss the differential, and an audit
  recommending this pattern has to name the required direction — the front validator must
  accept no more than the consumer, and must not rewrite what it passes.

## Existing coverage

- `parser-combinators.md` has the section this material extends most directly,
  "'Verified' is a scoped claim; find the scope," with its three questions (which
  artifact is deployed, what the equivalence rests on, what the specification excluded),
  plus "Recommending a rewrite" and the Cloudbleed point that a generator does not fix an
  unsafe host language. Ali and Smith are a fourth instance with a distinct split —
  verified interpreter, unverified grammar-as-data.
- `grammar-classification.md` has "Bounding a field does not lower the class in any useful
  sense," the regular row of the decidability table (equivalence decidable), and "Classify
  the recognizer too." The small-bound refinement belongs against the first of these.
- `context-sensitivity.md` has the Grosch/Koenig/Lucks accumulator construction and its
  three conditions; Ali and Smith cite that work and differ from it by assuming a bound.
  The two-counter remark sharpens the restriction those accumulators operate under.
- `grammar-inference.md` has "The sub-language hypothesis" and "A learned recognizer is a
  second parser" — the whitelist-in-front recommendation and its differential caveat.
- `session-languages.md` already makes the regular-implies-mechanically-comparable
  argument.
- Nothing in `references/` currently addresses embedded or microcontroller targets,
  resource budgets for a generated recognizer, or bit-granularity recognition.
