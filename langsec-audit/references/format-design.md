# Format and protocol design

Read this during Step 2 when the format is one the project controls, and read it first
when the task is changing a format rather than auditing code — adding a field, adding an
extension mechanism, relaxing a check for interoperability, or deciding what to do with
input that is malformed but understandable. Those requests arrive as feature work and are
grammar changes.

## The three design rules

Stated as the "patch" to Postel's robustness principle (Sassaman, Patterson, Bratus,
2012), which is where the audit's Rule 1 comes from:

1. **Be definite about what you accept.** The accept-set is a deliverable, not an
   emergent property. If nobody can state it, the format has no specification and every
   implementation defines its own.
2. **Treat valid or expected inputs as a formal language**, accept them with a matching
   computational power, and generate the recognizer from the grammar.
3. **Treat input-handling computational power as a privilege, and reduce it whenever
   possible.**

The design target that follows: regular where it will do, and at most context-free
*without length fields*. Length fields are the usual thing that quietly buys
context-sensitivity; see `context-sensitivity.md`.

## Liberal acceptance is bounded by language class

The robustness principle is often read as licensing acceptance of anything the code can
make sense of. Read strictly it does the opposite, and the boundary is a language-class
boundary, not a matter of taste.

RFC 1122's own example of laudable tolerance is an enumerated header field — a type
field, a port number, an error code — where a fifth value showing up for a
four-value enumeration must not break the software. That tolerance is safe for a reason
that generalizes: the field is **fixed-length** and its unknown value **does not affect
the interpretation of the rest of the message**. Tolerating it introduces no context
sensitivity and demands no more power from the recognizer.

So the test for any proposed tolerance, extension point, or unknown-value policy:

- Does the tolerated construct have a fixed length, or does its length come from the
  input? Variable length moves the accept-set upward.
- Does skipping it require knowing where it ends, and does that come from a field
  elsewhere in the message? That is a length-value dependency and therefore
  context-sensitivity, however the specification words it.
- Can it nest, or contain further extension points?
- Does its presence change how anything else in the message is interpreted — ordering,
  offsets, what a later tag means?
- Are unknown instances **re-emitted** on forwarding? A component that preserves and
  re-serializes what it does not understand becomes a carrier between the two peers that
  do understand it, which is a differential with the intermediary as the vector.

A "no" to all of these is the RFC 1122 case and is safe. Any "yes" means the extension
raises the format's power class, and the finding is that the extension mechanism, not any
particular use of it, is the attack surface.

The worked example is SQL, which was context-free until `WITH RECURSIVE`, at which point
it became Turing-complete — and in some dialects triggers and rules get you there by
another route. One clause moved the whole language across the decidability boundary, and
every validator written against the old class was retroactively inadequate. Ask of any
proposed feature what class it lands the format in, not whether this particular use of it
looks harmless.

## In-band signaling

Data and control sharing one channel is a design decision, and it is the shape underneath
several attack classes that are usually filed separately. The question to ask of any
format is: **can the payload produce the bytes that mark the boundary between signaling
and data?** If yes, the recognizer that finds the boundary has a language that includes
attacker-supplied content, and it will occasionally recognize data as signaling.

The clearest instance is at the PHY layer. In unencrypted variable-frame-length digital
radio, a damaged preamble or Start of Frame Delimiter lets a receiver latch onto the
*interior* bytes of a frame and read them as a new frame. So an attacker who can only
influence a Layer 3 payload can inject Layer 2 frames without owning a radio, because the
finite automaton matching the SFD in the symbol stream cannot distinguish signaling from
payload that looks like signaling. This is the packet-in-packet attack, shown on 802.15.4
by Goodspeed and colleagues at WOOT 2011; Goodspeed's later work, which the rest of this
section draws on, treats 802.15.4 specifically and cites Barisani for the wired 802.3
case, so do not assume a result about one radio transfers to another without checking its
framing. On a busy band, ambient noise supplies the damage for free; no attacker
capability is needed for that part. Layer 2 engineers do not expect this of the PHY, which
is the boundary-of-competence problem in its purest form.

The same shape, one layer at a time:

- SQL injection and command injection: the query is control and the parameter is data, on
  one channel, with an escaping function standing in for a recognizer.
- Format strings: `%n` turns a printf format parser into a write primitive because the
  format string and the arguments occupy the same trust level.
- Chunked encodings, dot-stuffing, delimiter-separated records, log lines: whenever the
  terminator can appear inside a field, the escaping rule is load-bearing and is usually
  the least-tested code in the format.
- Any TLV where a tag value can occur unescaped inside a value, and any framing layer that
  resynchronizes by scanning for a magic value.

The structural fixes are the standard ones for this class, in order of preference: put
the length out of band or make the framing layer's language disjoint from the payload's;
carry control and data on separate channels or in separate typed fields; and where an
escaping rule is unavoidable, make it part of the grammar and generate its recognizer,
never a hand-written escape function called by convention at each site. `unparsing.md` has
the general treatment of the writer's side, including why an escaping rule applied anywhere
but at the point of emission is wrong however carefully it is written.

At the PHY the rule sharpens to: signalling and data should not share a codebook. Relying
on a single distance metric to keep them apart fails against an adversary, because the
symmetries that make an error-correcting code optimal are usable to steer the decoder —
see "A stage that cannot reject" in `differentials.md` for the 802.15.4 case. Ossmann and
Spill's Isolated Complementary Binary Linear Block Codes are the worked remedy: two
separated codes, one for data and one for signalling, spaced so that error cannot carry a
symbol from one into the other. That defeats classical packet-in-packet and the
misalignment variant together, and it is the design most nearly analogous to "separate
channels" at a layer where there is only one channel.

## Ignorable space is carrying capacity

Every part of a format that a conforming reader is required to ignore is space a second
message can travel in: reserved fields, alignment padding, comment blocks, unallocated
extension slots, tolerated trailing bytes, and — the case nobody counts — error-correction
parity. A format carrying forward error correction can have an entire second message
written over its codewords and still decode the first one bit-for-bit, so nothing above
the decoder sees any corruption to notice. `differentials.md` covers the consequence. The
design rule is short: minimize the ignorable region, require it to hold a fixed value, and
reject rather than skip when it does not. "Must be zero" is a constraint only if something
checks.

## Ambiguity is a property of the protocol, not of a message

You cannot decide whether a message is unambiguous by looking at that message. To know
what it can be confused with, you have to know what other messages the protocol permits.
Clarity is therefore a whole-protocol property, it correlates with ease of parsing, and
easy-to-parse languages with no or controllable ambiguity live in the regular and
context-free classes.

The practical consequence for the report: do not accept "this message is unambiguous" as
an answer. The question is whether the grammar is unambiguous, and if there is no grammar
the question cannot be answered at all.

## Error handling is a recognition question

Two readings of robustness are commonly conflated, and only one is defensible:

- **Accepting a message whose meaning is clear despite a technical error** — RFC 761's
  formulation, and safe only under the fixed-length test above.
- **Silently "fixing" errors** so that processing can continue. This is where document
  viewers that repair broken files, and parsers that resynchronize after a bad element,
  come from. The repaired artifact is one no sender produced, and the repair rule is an
  unwritten part of the accepted language that no other implementation shares.

Robust error handling is only possible when the input is treated as a formal language with
a recognizer *preferably* derived from an explicit grammar, or at least checked against
one — Sassaman, Patterson and Bratus's own qualification, and worth keeping, because
checking an existing recognizer against a grammar is the recommendation a team will
actually accept. Otherwise the error states are exactly the states nobody enumerated. If a
length field can be damaged, everything after it will likely be misinterpreted before any
checksum gets a chance to reject the message — and if the checksum sits after the length
field, it may be misidentified too.

## Authentication is not recognition

Trust in data should be based on recognition, not on where the data came from. Look
specifically for recognition that is skipped, shortened, or deferred because:

- the message was signed, or arrived over an authenticated or encrypted channel;
- the sender is another component of the same system, a lower layer, or "internal";
- an earlier layer is assumed to have filtered or normalized.

That last one is the common case. Layered designs are dominated by the implicit assumption
that layer boundaries pass only well-formed data conforming to the expected abstraction,
and RFC 1122's instruction that the principle applies at *every* layer is almost
universally ignored. Layers of abstraction become boundaries of competence — the phrase is
Sassaman, Patterson and Bratus's, who footnote it to Bratus and Goodspeed — and each side
assumes the other checked. Such expectations can be pervasive enough that cross-layer
vulnerabilities *might persist unnoticed* for decades in that gap, which is the same
finding as Step 1's "assumptions inherited from a caller."

Signature verification is the sharpest instance, because a trust chain is a chain of
parsers. See the trust-chain section of `differentials.md`.

## What to recommend

When the audit says a format is too strong, two moves come before the list.

**Ask whether this component needs to parse at all.** Bernstein's retrospective on qmail
puts avoiding parsing first among the things that actually reduced insecurity, and names
hand-writing input-handling code for speed as a dangerous distraction. Passing an opaque
blob through, delegating to one recognizer that already exists, or restructuring so a
component never sees the format are all better than a second careful parser.

**Recognize a subset you define, rather than validating the format.** When the format is
fixed and too strong to recognize — SQL is the canonical case — the answer is not a better
validator for the whole language. It is to define the small language this application
actually accepts, which is usually very simple, and generate a recognizer for *that*. The
finding is then against any code trying to filter the full language, and the
recommendation is to replace it rather than improve it.

Then, to weaken a format you do control, in the order that usually pays:

1. Remove the length-value dependency: fixed-width fields, or a framing layer that
delimits before any interpretation begins. 2. Remove the offsets and cross-references, or
make them opaque to the recognizer. 3. Fix one canonical encoding per value and reject the
others — the DER-over-BER move. 4. Bound nesting depth and repetition counts in the
grammar, not in the code. 5. Turn the extension mechanism into a registry of fixed-length
enumerated values, so that tolerance stays in the RFC 1122 case. 6. Where a length field
survives, make it self-delimiting, and tag alternatives with a fixed-width discriminator
read *before* any length, so that no reader ever resolves a choice by trying a branch.
`context-sensitivity.md` explains why those two properties are what keep a length-prefixed
format cheap to recognize, and what is lost without them.

`grammar-classification.md` covers the classification these recommendations rest on.

## Sources

- L. Sassaman, M. L. Patterson, S. Bratus. A Patch for Postel's Robustness Principle.
  IEEE Security & Privacy, March/April 2012 — the three patched design rules this file is
  built on, robust error handling as a recognition question with its "preferably derived
  from an explicit grammar, or at least checked against one" qualification, recognition
  rather than provenance as the basis of trust, the RFC 1122 fixed-length tolerance
  analysis, ambiguity as a property of the protocol rather than of a message, and layer
  boundaries becoming boundaries of competence — which that paper footnotes to Bratus and
  Goodspeed.
- T. Goodspeed. Phantom Boundaries and Cross-Layer Illusions in 802.15.4 Digital Radio.
  LangSec / IEEE SPW 2014 — in-band signaling at the PHY, where a damaged preamble or SFD
  lets a receiver latch onto a frame's interior, on 802.15.4 specifically and citing
  Barisani for 802.3; and Ossmann and Spill's Isolated Complementary Binary Linear Block
  Codes as the separate-codebooks remedy. The packet-in-packet attack it builds on is
  Goodspeed, Bratus, Melgares, Shapiro and Speers, WOOT 2011, summarised there as prior
  work.
- A. Dabrowski, I. Echizen, E. R. Weippl. Error-Correcting Codes as Source for Decoding
  Ambiguity. LangSec / IEEE SPW 2015 — error-correction parity as ignorable space a second
  message can travel in.
- RFC 1122 — the enumerated-header-field example of laudable tolerance, and the
  instruction that the robustness principle applies at every layer.
- RFC 761 — the formulation of accepting a message whose meaning is clear despite a
  technical error.
