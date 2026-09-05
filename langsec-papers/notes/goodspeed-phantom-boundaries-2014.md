# goodspeed-phantom-boundaries-2014

## What it is

Travis Goodspeed's four-page research report on the 802.15.4 PHY layer, arguing that the
lowest sublayers of a radio stack are language recognition and fail as such. The stated
target is an assumption that survived the earlier packet-in-packet work: that the symbols
and bytes the receiver hands upward are the ones the sender transmitted. Section II shows
they need not be. 802.15.4 encodes each nybble-sized symbol as 32 chips; the sixteen chip
codes have a rotational symmetry, and because chips arrive as a stream with no enforced
word boundaries, a sender who shifts the transmission by an eighth of a symbol produces a
chip stream that a standards-compliant receiver decodes, without error, as a completely
different frame — preamble and Start of Frame Delimiter included. There is no fuzzing, no
implementation survey and no measurement; the paper is a construction plus the
language-theoretic argument for why it matters. Method is paper-and-pencil against the
standard's own code table (Figure 1), presented as a theoretical framing of a practical
bypass Goodspeed had already published in PoC||GTFO 3:5.

## Claims and figures

- **The key unstated property.** Section I: "the assumption that the contents of
  successfully received messages are exactly the same as of those transmitted is so
  fundamental that it hardly ever gets explicitly specified as a security requirement."
  The paper's whole contribution is a counterexample to it.
- **Layers as transducers** (Section I). Each stack layer is a recognizer for the serial
  presentation of the next layer's objects plus a *constructor* that builds those objects
  and passes them up. Recognizer false positives hand the constructor data it does not
  expect, and the computation driven by that data leaves expected paths. Goodspeed then
  notes that this paper is the other case — "code never leaving expected paths."
- **PHY is itself several layers** (Section II). The "raw bits" of a frame are not raw:
  they are extracted from a stream of chips by an automaton, and chip-level error
  correction runs in a layer of its own *below* SFD matching and frame construction, which
  is "not normally a part of security modeling."
- **The code table and its symmetry** (Figure 1, Section II). Sixteen 32-chip codes, one
  per symbol. Rotating any code by an eighth of its length yields another valid code; the
  action of Z8 splits the sixteen into two orbits (0–7 and 8–F). Goodspeed's stated
  explanation is that "such symmetries are expected of optimal error correcting codes that
  place their points at the largest possible Hamming distance from each other" — he does
  not compute the code's minimum distance or prove optimality.
- **The misalignment construction** (Section II). To send an eight-symbol preamble of `0`
  and have it received as `0`, transmit `1` eight times instead: the central part of the
  chip stream is exactly correct and errors occur only at the edges, never exceeding an
  eighth of a symbol, i.e. at most 4 chips. The opposite rotation (`7` repeated) costs the
  same. The SFD `A7` can be sent as `B0` or as `96`, and the worked example gives Hamming
  distance 2 for the `B0` substitution ("only off by the last four chips, with a Hamming
  distance of merely 2"). Through the frame body the distance stays at or below 4,
  "obviously less than that of the intended error correction distance of the 802.15.4
  code."
- **A frame sharing no symbols with the transmitted one** (Section II, and the abstract).
  Whole frames, preamble and SFD included, can be crafted whose received symbol sequence
  has nothing in common with the transmitted one.
- **The receiver has no reject output.** Section II: dealing with a chip stream and having
  no idea where the intended symbol boundaries are, the receiver "cannot produce any other
  output than a defined symbol (based on matching against the Hamming-closest
  codepoint)—no matter what the input sample!"
- **No special hardware is required.** A fully standards-compliant transmitter suffices;
  register-level control of the transmitted SFD (as the CC2420 offers) only simplifies
  matters. Failing that, the sender can fall back on the packet-in-packet technique and
  rely on ambient collisions.
- **The mitigation this breaks.** Biswas, Alkhalid, Kunz and Lung's lightweight
  transmitter-side defence against packet-in-packet in ZigBee (Wireless Days 2012) is
  cited as taking for granted that the nybbles the PHY passes to the link layer are as
  transmitted. That assumption is what the paper falsifies.
- **The named remedy.** Ossmann and Spill's Isolated Complementary Binary Linear Block
  Codes (Great Scott Gadgets TR 2014-03-1; ShmooCon 2014) use two distinct, separated
  error-correcting codes for data and for signaling, spaced so error cannot carry a symbol
  from one into the other. Goodspeed states, without measurement, that ICBLBC resists both
  classical packet-in-packet and his misalignment variant.

## Generalizes

- **Element boundaries are constructed by the receiver, not carried by the stream.** The
  paper's central move is that boundaries "are merely an abstraction, a product of
  interpretation by the receiver." Wherever a design document begins at some layer and
  treats the units below it as given, the automaton that makes those units is unaudited
  and the boundaries every higher layer reasons about have no owner.
- **A stage with no reject output is not a recognizer, and its accepted language is
  everything.** Error correction is the pure case here, but the argument is about total
  functions on the input path generally: they hand the next layer well-formed objects
  because they cannot do otherwise, not because a sender sent them.
- **A mitigation expressed as a constraint on what senders emit is void if the receiver
  can construct symbols the sender did not send.** This is the specific shape of the
  Biswas bypass and it transfers directly: sender-side sanitisation, canonicalising
  proxies, and "we only emit safe values" arguments all state a property of the producer
  where the finding is a property of the consumer's accepted language.
- **Optimality against nature is steerability by an adversary.** A code, a heuristic or a
  recovery rule tuned to be maximally robust against random corruption is tuned to map a
  large neighbourhood onto each valid output — which is exactly the property an attacker
  uses to aim at a chosen output.
- **A finding can lie entirely inside intended control flow.** Nothing crashes, no bounds
  check is missed, no code path is unexpected, and a frame that was never transmitted is
  delivered.
- **Packet-in-packet and SQL injection are one shape at different layers** (Section III):
  both are "mismatches between the downstream code's expectations of input-processing
  logic and the algorithmic reality of this logic."

## Specific

- The Figure 1 chip table, the Z8 rotational symmetry, the two orbits, and the specific
  substitutions `0`→`1`/`7` and `A7`→`B0`/`96`. The trick works because 802.15.4's
  particular 32-chip codes happen to be closed under rotation by 4 chips; nothing here
  says another DSSS code has that property.
- The distance figures (at most 4 chips; 2 for the SFD case) are properties of this code.
- CC2420 register access, the 2.4 GHz band's collision rate as the noise source for the
  packet-in-packet fallback, and the ZigBee mitigation being bypassed.
- ICBLBC as the remedy is a PHY-layer construction; the transferable part is "signalling
  and data must not share a codebook," not the code itself.

## Audit actions

Material here that would change an audit action and is currently nowhere in the tree:

- **Enumerate the sublayers below where the specification starts.** Step 1 says "expect
  parsers all the way down," but the paper's sharper instruction is to look *below* the
  lowest layer the design document names — descrambling, error correction, framing,
  synchronisation, chip decode — and to ask for each whether it can reject. The audit
  action is a list of stages with no failure mode, which Step 1 already asks for but does
  not tell the auditor where to look for.
- **Treat a sender-side mitigation as a finding.** When a control is stated as "we do not
  emit X" or "the transmitter escapes X," ask what the receiver constructs, not what the
  sender sends. Goodspeed's paper is the clean demonstration that the two are different
  questions. Nothing in `format-design.md` or `filters-and-detectors.md` currently says
  this in those terms, though `filters-and-detectors.md` makes the adjacent point about
  filters.
- **Name recognizer and constructor separately at each layer boundary.** The transducer
  decomposition gives a Step 1 sub-question the skill does not ask: for each layer, which
  function decides accept/reject, and which function builds the object the next layer
  consumes? Where those are the same code, there is no boundary.
- **A calibration for `reporting.md`.** A finding with no crash, no memory-safety error
  and no deviation from intended control flow is still a finding, and the report should
  say so explicitly rather than reaching for an impact story. The current calibration list
  warns against overreaching but does not license the opposite case.
- Radio-specific, and worth recommending only when a radio or line code is in scope: ask
  whether the symbol codebook is closed under shift or rotation, and whether the
  synchronisation automaton's own pattern is drawn from the same codebook as data.

## Rules

- **Rule 1.** Not the usual over-power case: the argument is that the chip decoder is a
  *total* function, so its accepted language is everything, which places it at the top of
  the ladder by a route nobody notices. Section III's prescription is Rule 1 stated
  directly — validity must be decided "only by a well-defined computation model, such as a
  finite state or pushdown automaton," with the simplest possible language preferred.
- **Rule 3.** The primary rule for this paper, in an unusual instance: the disagreeing
  components are the sender and the receiver of one protocol, possibly running identical
  code, rather than two implementations. The property that fails is the one nobody wrote
  down.
- **Rule 2** only indirectly, via "recognizer false positives lead to constructor code
  being handed data it doesn't expect."

## Limits

- **Nothing is measured.** No implementations were tested, no receiver was shown to accept
  a crafted frame in the paper itself, and no reception rate is given. The paper is a
  construction plus an argument; the hands-on version appears in the PoC||GTFO article
  (reference [2]), which is not in this corpus.
- **The optimality claim is an explanation, not a result.** The paper does not compute the
  minimum Hamming distance of the 802.15.4 code, does not prove it optimal, and does not
  show that maximum-distance placement *implies* a rotational symmetry. It says such
  symmetries "are expected of" optimal codes. Any prose asserting that this code sits at
  maximum Hamming distance is going slightly beyond the source.
- **The scope of the unstated-assumption claim is "hardly ever," not "never."** Section I
  says the property "hardly ever gets explicitly specified as a security requirement."
- **Generalisation beyond 802.15.4 is asserted, not shown.** "Many other PHY layers follow
  the same design" (Section I) and "the above PHY manipulation technique is likely not so
  limited either" (Section III) are the paper's only support for transfer. The paper names
  no other radio standard as vulnerable to the misalignment trick; the only non-radio
  citation is Barisani and Bianco on 802.3 packet-in-packet, which is the *older* attack.
  Bluetooth and 802.11 appear nowhere in this paper.
- **Packet-in-packet is prior work, not this paper's result.** It is Goodspeed, Bratus,
  Melgares, Shapiro and Speers, "Packets in Packets," WOOT 2011 (reference [3]). This
  paper summarises it in Section I to set up the assumption it then attacks. Citing this
  paper for packet-in-packet is a secondary citation.
- **ICBLBC's effectiveness is asserted.** Goodspeed states that the Ossmann–Spill codes
  resist his variant; no analysis or experiment supporting that appears here, and the
  ICBLBC technical report is not in this corpus.
- **No base rate, no deployment data, no defence evaluation.** There is nothing in the
  paper about how often this occurs in the wild, whether any deployed 802.15.4 stack has
  been attacked this way, or what a receiver-side detection would cost.

## Existing coverage

The paper is cited in two files, and both `## Sources` entries name it.

**`references/differentials.md`, "A stage that cannot reject is not a recognizer" (lines
123–155).** This is where the paper's substance lives in the tree.

- L123–131, "Some stages on an input path are total functions… A block decoder matches the
  received window against the code points and emits the nearest one; it has no
  invalid-symbol output… Its accepted language is therefore everything, which puts it at
  the top of the ladder by a route nobody notices" — **supported** by Section II's "it
  cannot produce any other output than a defined symbol… no matter what the input sample."
  The generalisation from this receiver to block decoders as a class is the corpus's, not
  the paper's, and is uncontroversial.
- L133–135, "The chip codes for the sixteen symbols sit at maximum Hamming distance in the
  32-bit hypercube, which is what makes the code good against random errors" —
  **overstated**, mildly. Section II offers this as the general expectation for optimal
  codes ("such symmetries are expected of optimal error correcting codes that place their
  points at the largest possible Hamming distance from each other"), not as a computed
  property of 802.15.4's code. Suggested replacement: "The chip codes are placed far apart
  in the 32-bit hypercube, as an error-correcting code is meant to be, and that placement
  gives the code set a symmetry."
- L135–137, "rotating any code by an eighth of its length yields another valid code, and
  the sixteen fall into two orbits under repeated rotation" — **supported** exactly
  (Section II; the paper calls them "rings" and then the two orbits of a Z8 action).
- L137–142, "Chips arrive as a stream with no enforced word boundaries, so an attacker who
  shifts the transmission by an eighth of a symbol produces a sequence the receiver
  decodes — correctly, with no error indication, at Hamming distance 4 or less throughout,
  well inside the margin the code was chosen for — as a *different* frame, preamble and
  Start of Frame Delimiter included" — **supported**. Section II gives "at most 4 chips,"
  "at or below 4," and "obviously less than… the intended error correction distance." The
  worked SFD example is tighter still, at distance 2.
- L142–143, "The received frame can share no symbols at all with the transmitted one" —
  **supported**, abstract and Section II.
- L143–144, "The property that makes the code optimal against nature is the property that
  makes it steerable by an adversary" — a fair compression of Section II's reasoning, and
  the one place the "optimal" wording is doing rhetorical rather than factual work.
- L145–150, "This is the differential nobody looks for, because it is not between two
  implementations: it is between the sender and the receiver of one protocol… The
  assumption that the objects the receiving stack constructs are the objects the sending
  stack transmitted is so basic that no specification states it as a security requirement,
  so nothing tests it" — **overstated** in one word. The paper says "hardly ever gets
  explicitly specified," not "no specification states it." "so nothing tests it" is the
  corpus's inference and is not in the paper at all. Suggested fix: "so basic that it is
  hardly ever stated as a security requirement."
- L151–161, the two generalisations — element boundaries constructed by the receiver, and
  every coercing transform as a candidate. The first is **supported** ("all such
  boundaries are imaginary… merely an abstraction, a product of interpretation by the
  receiver"). The second (Unicode normalisation, case folding, tag-soup recovery,
  unknown-field skipping) is the corpus's own extension; nothing in the paper mentions any
  of those, and the Sources entry correctly does not claim it.
- Sources entry, L309–312: "a total decoder as a stage that cannot reject, the chip-code
  rotation that steers the receiver into decoding a different frame, and the unstated
  assumption that received objects are the transmitted ones" — accurate.

**`references/format-design.md`, "In-band signaling" (lines 72–79) and the PHY paragraph
(lines 100–108).**

- L72–79, "In unencrypted variable-frame-length digital radio — 802.15.4, Bluetooth, older
  802.11 — a damaged preamble or Start of Frame Delimiter lets a receiver latch onto the
  *interior* bytes of a frame and read them as a new frame… Ambient noise supplies the
  damage for free" — this is **packet-in-packet, which is not this paper's result**. It is
  described here in Section I as prior work from WOOT 2011 (reference [3]). Two problems
  follow. First, if the citation is to this paper it is a secondary citation and should
  say so. Second, **"Bluetooth, older 802.11" is not found in this source**: the paper
  names only 802.15.4, says generalisation is likely without naming a standard, and cites
  Barisani and Bianco for 802.3. Third, "Ambient noise supplies the damage for free" is
  **narrower in the paper than in the prose**: Section I says collisions destroy the
  header and that "on a busy band like 2.4GHz, this happens often enough that it can be
  used reliably" — a specific band and a collision mechanism, not noise generally.
- L79–80, "Layer 2 engineers do not expect this of the PHY, which is the boundary-of-
  competence problem in its purest form" — **supported in substance** by Section III's "no
  part of the stack that transforms inputs can be left to 'mere engineering'"; the
  boundary-of-competence phrasing is the Postel-patch paper's, which is where the tree
  attributes it, so this is fine as written.
- L100–108, "At the PHY the rule sharpens to: signalling and data should not share a
  codebook. Relying on a single distance metric to keep them apart fails against an
  adversary, because the symmetries that make an error-correcting code optimal are usable
  to steer the decoder… Ossmann and Spill's Isolated Complementary Binary Linear Block
  Codes are the worked remedy: two separated codes, one for data and one for signalling,
  spaced so that error cannot carry a symbol from one into the other. That defeats
  classical packet-in-packet and the misalignment variant together" — **supported**, and
  close to Section III's wording. The limit to carry forward is that Goodspeed asserts
  ICBLBC's resistance without evidence, so "defeats" is stronger than the source's "resist
  our new variant… and may provide a way forward."
- Sources entry, L209–212: describes the paper as supplying "in-band signaling at the PHY,
  where a damaged preamble or SFD lets a receiver latch onto a frame's interior; and
  Ossmann and Spill's ICBLBC." The first half is the WOOT 2011 result summarised here; the
  entry should either say "summarising the earlier packet-in-packet work" or cite WOOT
  directly. The misalignment result — this paper's actual contribution — is not mentioned
  in this file's Sources entry at all, though the body at L100–108 uses it.

Nothing else in the tree draws on it. `weird-machines.md` uses "transducer" for the
Dullien transducer-game model, unrelated to this paper's use. `SKILL.md` Step 1's "a stage
with no failure mode is not a recognizer, and it hands the next layer objects no sender
ever sent" is this paper's result stated as an instruction, uncited, and correctly so
given that it is also Dabrowski's.
