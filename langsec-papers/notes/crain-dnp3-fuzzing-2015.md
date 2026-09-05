# crain-dnp3-fuzzing-2015

## What it is

A 24-slide talk by Adam Crain (Automatak) reporting Project Robus, a fuzzing campaign
against DNP3 implementations, and a design critique of DNP3 Secure Authentication. Robus
started in April 2013, found 30-plus CVEs, and deliberately went deep on one protocol
rather than broad across many; the deck's stated focus is serial links and master
stations. There is no companion paper. Half the deck is fault examples given as annotated
hex, and half is a walk through what went wrong when authentication was bolted onto the
application layer of a protocol standardized in 1993.

## Claims and figures

- DNP3's layering, as the deck gives it: link layer (CRCs, addressing, error checking,
  de/multiplexing), transport layer (Tx segmentation, Rx reassembly of APDUs), application
  layer (ASDU, typically at most 2KB, semantics = function codes plus objects), then user
  code in an IED, RTU or SCADA master. The application layer's language is a cross product
  — function codes (READ, WRITE, OPERATE, CONFIRM, RESPONSE, UNSOLICITED, ...) against
  object types (measurements, time sync, file transfer, controls) — which the deck labels
  "∞ combinations", with multiple types per message and some function codes valid alone.
- The fuzz harness is one loop: send a test DNP3 message at the data-link, transport or
  application layer, then send Request Link States up to 10 times, then Request, Response,
  Link Status. The link-status exchange is the liveness oracle, and the retry count is
  what keeps a slow response from being scored as a crash.
- Common fault: `F0 82 00 00 01 00 02 00 00 00 00 FF FF FF FF`, an unsolicited response
  carrying Group 1 Variation 0 — a variation the deck marks "Sizeless?!" — with a
  four-byte start/stop qualifier of 0 to 4294967295. The receiving code computes `uint32_t
  count = stop - start + 1;`, which overflows to zero.
- Less common fault: `DD 82 00 00 0C 01 00 00 01 rnd(11) rnd(11)`, an unsolicited response
  carrying two Control Relay Output Blocks (Group 12 Variation 1) under a one-byte
  start/stop qualifier, producing a buffer overrun. Crain's three annotations are the
  point: the message is **not malformed**, it is an unexpected combination of objects, and
  it is accepted when broadcast-addressed.
- DNP3 Secure Authentication is tightly coupled to the application layer, is auth-only,
  and adds new function codes and new objects; it offers two authentication modes,
  challenge-response over two passes and "aggressive mode" over one.
- Issue #1, aggressive-mode ambiguity: a receiver can only tell that a message is an
  aggressive-mode request by speculatively parsing its first object header. The deck's
  conclusion is flat — "Ambiguity is dangerous."
- Issue #2, no envelope for the HMAC: the HMAC sits at the end of a message whose interior
  is a sequence of object headers, and DNP3 headers cannot be skipped — they must be
  parsed sequentially, at least lightly, to find where the next one starts. Locating the
  authenticated region therefore requires parsing the unauthenticated content.
- Two SA object shapes are shown as instances of a recurring encoding habit. The session
  key status object has its total size framed by a TLV in the wrapping header, is composed
  of fixed-size and variable-length subfields, and ends with a variable-length field that
  is simply the remainder of the encapsulation. The update key change reply is the same,
  except that its final variable-length field is the remainder of the encapsulation
  **and** carries its own length prefix — one quantity encoded twice.
- The "porous trust boundary" slide pairs `%n%n%n` logging above with complex parsing
  below, and carries three claims: data is dangerous and intended function is irrelevant;
  every extension to DNP3 makes it less secure; optional challenges make the security
  state machine overly complex.
- Closing recommendations: prefer a layered approach to SCADA security that decouples
  legacy protocol encodings and semantics from security; design security against both the
  function and the implementation attack surface; and, for langsec, that vendors need
  tools better than hand-rolled parsers, standards bodies need guidance to produce better
  designs, and protocols need reference implementations to guide their evolution.

## Generalizes

**A MAC with no envelope makes Rule 2 unsatisfiable at that layer.** If the extent of the
authenticated region can only be found by walking variable-length structures inside it,
then "verify, then parse" is not an available order, and every implementation has to parse
attacker-controlled bytes before it knows whether they are authentic. This is sharper than
the coverage-mismatch case already in the corpus: there the authenticated bytes and the
interpreted bytes differ, here the authenticated bytes cannot be identified without
interpreting them. The check transfers to any protocol that appends a MAC after a
variable-length body, and the fix is an envelope — a length or offset for the MAC's
coverage read before anything inside it.

**A message type that can only be determined by speculatively parsing a sub-element is a
format-level ambiguity.** The discriminator has to be readable before the choice it
resolves, or the receiver is guessing and two receivers can guess differently.

**"The last field is whatever is left" makes the field's length a function of an outer
length**, so any disagreement about the container silently resizes the contents. The
variant where the same field additionally carries its own length prefix is worse: two
encodings of one quantity, with a comparison nobody writes.

**Cross-product formats are where the input-enabledness question belongs at the message
level.** DNP3 messages are (function code × object group/variation × qualifier), most
combinations are unspecified, all are reachable, and the crashing example is not malformed
under any grammar anyone wrote down. Building the matrix of what happens for every
combination is the same move `SKILL.md` Step 4 makes for (state, message).

**A liveness probe after every test case is what makes a fuzzing campaign attributable.**
Recommend it when reviewing a fuzzing harness: a known-good request with retries, sent
after each case, distinguishes a crash from a slow reply and tells you which case did it.

Two smaller ones: `count = stop - start + 1` over unsigned range endpoints is a general
range-qualifier bug shape; and accepting a broadcast-addressed message for an operation
that should be unicast-only is an addressing check that lives outside the message grammar
and so is routinely absent.

## Specific

DNP3's group and variation numbering, the 2KB ASDU limit, the link-layer CRC blocking, the
SA object names, the two authentication modes, and the 30-plus CVE count with its serial
and master-station scope.

## Audit actions

- For any MAC or signature over a variable-length body, ask where its covered range is
  written down and whether that range can be located without parsing the body. If it
  cannot, report it against the format, not the implementation.
- Grep the format's specification for a message type resolved by trying a parse. Any
  "determine whether this is an X by attempting to read the first element" is a finding.
- Find every field whose length is "the rest of the enclosing container", and every field
  that carries both an explicit length and an implicit one. For the second, find the code
  that compares them, or report that nothing does.
- Enumerate the format's cross product of type discriminators and ask which combinations
  the specification covers. The uncovered-but-reachable cells are the search space; the
  crashing input in this deck lives in one and is grammatically valid.
- Grep for range qualifiers and start/stop pairs, and check the count arithmetic for
  wraparound at the width of the qualifier.
- Check whether operations with side effects accept broadcast or multicast addressing.
- When reviewing a fuzzing harness, ask what its liveness oracle is and how many retries
  it gives before scoring a failure.
- Where security has been added to a legacy protocol by adding messages to that protocol,
  note that the security parser now sits behind the legacy parser and inherits everything
  it accepts.

## Rules

Rule 1 for the function-code-by-object cross product and for extension-by-accretion. Rule
2 for the envelope-less HMAC, which makes recognition-before-processing structurally
unavailable, and for the count computed from a range before validation. Rule 3 for the
aggressive-mode ambiguity and for the doubly-encoded length, both of which are
two-readers- disagree constructions.

## Limits

- A slide deck with no paper behind it. There is no methodology beyond the harness
  diagram, no corpus or coverage figures, no generation strategy, and no account of how
  test cases were chosen.
- "30+ CVEs" is not broken down by vendor, product, protocol layer or bug class, and the
  scope is stated as serial links and masters, so it supports no base rate for outstations
  or for DNP3 over TCP.
- The two fault examples are given as hex plus annotation, with no vendor, product or CVE
  identifier, so they cannot be traced to fixed code.
- The Secure Authentication findings are design critiques of the specification. The deck
  shows no exploit, no affected implementation and no evidence that any of them was used.
- "Every time you extend DNP3, you make it less secure" is a slogan, not a measurement.
- The recommendation to decouple security from the legacy protocol is stated, not
  evaluated; no deployment is shown doing it.

## Existing coverage

`parser-combinators.md` carries the DNP3 material already, all of it sourced to the later
`hallberg-hammer-ics-2016` deck on which Crain is a co-author: the complexity-shifting
finding and its four named obstacles (packet lengths, object counts, syntactic error
handling, complex relationships among header fields), the per-block-size link-layer
construction, and the length-driven resource exhaustion and count-field overflow found by
fuzzing. `grammar-classification.md` cites the same line for "sufficiently complex input
becomes indistinguishable from executable byte code". So this 2015 deck is the earlier,
protocol-analysis half of work already mined — but the Secure Authentication findings are
not in the tree at all.

Adjacent coverage for the new material: `differentials.md` has signature and checksum
coverage mismatch and the trust-chain generalization (the signature's *location* computed
from container metadata), but not the case where the covered range cannot be located
without parsing. `format-design.md`'s numbered recommendation 6 already says to tag
alternatives with a fixed-width discriminator read before any length, which is exactly the
aggressive-mode fix, and its in-band-signaling section covers the general shape.
`context-sensitivity.md` covers length-value dependencies and has one line on two lengths
either side of an expansion. `session-languages.md` covers negotiated options as session
state, which is where "optional challenges make the state machine overly complex" belongs.
