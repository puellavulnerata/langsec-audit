# dabrowski-ecc-ambiguity-2015

## What it is

Adrian Dabrowski, Isao Echizen and Edgar Weippl, "Error-Correcting Codes as Source for
Decoding Ambiguity," SPW 2015. The thesis is that forward error correction is a general
construction kit for decoding ambiguity: because an ECC exists to repair a bounded
fraction of damaged codewords transparently, an attacker may overwrite that fraction with
an entirely different, self-contained message, and the host message still decodes bit for
bit while nothing above the decoder sees any corruption. The paper positions this as a
generalization of binary polyglots — where the two languages must be interleaved by hand
through comment blocks, reserved fields and slack — and of the authors' own earlier
Barcode-in-Barcode work. The demonstration is 2D barcodes: Aztec, Data Matrix and QR
symbols embedded inside QR symbols and run past thirteen commercial readers. The companion
deck is `dabrowski-ecc-slides-2015`, which has its own note.

## Claims and figures

**The mechanism (Section III).** ECC is treated as a configurable black box whose
configuration fixes an error margin: the fraction of codewords that can be destroyed
without affecting the decoded data. Parasitic data can overwrite chunks at almost freely
chosen positions as long as the margin is not overstressed and no vital element — ECC
header, synchronization — is harmed; the parasitic region may carry its own
synchronization patterns and headers. The construction is independent of the code used,
Reed-Solomon or turbo code alike. Correction is normally one of the first steps in
acquiring data, so the modification is transparent to everything above.

**Two distinct cases, stated in Section III.** The parasitic data may be in a *different*
language from the carrier, which exploits multi-language synchronizers, dissectors and
parsers that must decide what the data is; or in the *same* language, which exploits a
synchronizer's inability to tell two streams of one format apart. QR-in-QR is the second
case.

**Contrast with packet-in-packet (Section III).** Unlike packet-in-packet, the host user
data is not modified — the ECC restores it transparently — so both messages are valid at
once rather than one surfacing because the other was damaged.

**Reach (Section II-B, Section VI).** Extensive error correction appears in DAB,
DVB-T/S/C, GSM/UMTS/LTE, WiFi, digital tapes, hard discs, optical discs, RAID arrays,
flash drives, cloud storage, server RAM, and barcodes. The paper notes the design
assumption being violated in one sentence: the model behind these techniques is a noisy
line or random physical error, and "they have not been designed to withstand a crafted
attack."

**Margins.** Advanced codes such as Reed-Solomon, MDS codes and turbo codes can be
configured to tolerate 30% damage without impact on consistency (Section II-B). QR's error
correction is configurable in four steps from **7% to 30%** (Section IV-C). In the
authors' tests QR's correction "performed much better than Data Matrix's," which with QR's
large continuous area makes QR the best available host.

**What is *not* protected (Section IV-C).** Some QR elements are needed before the FEC
bits can be read or applied, so the embedded code must avoid them: the finder/location
markers and the quiet zone around them; the timing patterns running between the inner
corners of the three finder markers, "essential for most readers"; and the alignment
markers, present only in larger symbols, less important, and destroyable in limited
numbers. The outer code must additionally offer a continuous area large enough to shelter
the inner one.

**Standards-mandated whitespace that readers do not require.** Every symbology except
Aztec mandates a quiet zone around the symbol, "but our tests have shown that most
decoders require much less if not none" (Section IV). In the QR-in-QR case, the whitespace
the QR standard defines around the whole symbol "is not a necessity for any of the tested
readers and a thin border around the finder markers is enough" (Section V-C); without that
thin border, most applications decoded only the outer symbol.

**Experiment (Section V).** Thirteen readers — six iPhone apps, six Android apps, and the
Symbol DS6708 handheld — against ten barcode inclusions from the earlier QR Inception
work, of which three are presented here. Each code was scanned ten times and the outcome
noted. **The paper deliberately reports no rates**: "Results can depend on many external
factors such as light, state of the reader, or distance. Thus, we refrain from providing
non-representative numbers." Table I records which reader supports which symbology; the
three per-example tables record decoded / not decoded / unsupported and a "pref." marker.

- *Aztec in QR (V-A).* Aztec needs no quiet zone by standard, but corner placement, which
  offers a partial one, decoded better on the Symbol device. Qrafter decoded **neither**
  the inner nor the outer code. NeoReader on iOS strongly prefers the inner Aztec,
  probably because the Aztec finder runs before the QR finder. "All other decoders
  non-deterministicly return one code or the other."
- *Data Matrix in QR (V-B).* Data Matrix has no distinct visual marker, which makes it
  compact and gives the decoder fewer clues. NeoReader on iOS ignored the outer QR
  entirely. ScanLife and the AT&T scanner on Android decoded the inner Data Matrix only
  when panning over the image.
- *QR in QR (V-C).* The finder markers compete and may confuse the detector, and the
  construction is easier for a human to notice. Qrafter and ShopSavvy take noticeably
  longer and decode only the embedded code. i-nigma on Android prefers the outer code when
  the phone is held further away and the inner when held closer. QR Code Reader and
  Scanner on iOS "has major troubles," eventually returned the inner code, and in one case
  **returned a garbage string**.
- *Reader classes differ systematically (V-C).* Phone implementations appear to prefer
  finder markers close to each other; the Symbol handheld prefers the largest area between
  markers.

**Partial scans favour the inner code (Section IV-B).** A user hunting for the right angle
and distance makes it highly probable that the embedded code is fully inside the imaging
frame before the outer one is, so an incremental scan tends to find the smaller message
first.

**Dispatch order is unspecified (Section IV-A).** Decoders run cheap finders for specific
symbologies — the paper names the general form as synchronization pattern, preamble, magic
value, format signature — and stop at the first hit. "Although the symbologies are
standardized, the dissector decision tree (and its detection order) is not."

**Threat scenarios (Section VI).** Delivering exploits selected by which reader software
is installed; using the probabilistic outcome to divert a small percentage of users to a
fraudulent site, e.g. a donation page where some transactions reach a different account;
fare-dodging; circle-routing parcels, since different stations along a logistics chain
read different tracking IDs; different DVB viewers receiving different content; and
implications for forensics on ECC-protected media (tapes, disc arrays, ECC RAM).

**Countermeasures for barcodes (Section VI-A), in the paper's order.** (1) *Stringent
priority* — the detection order is chosen by software designers and is "the root cause for
multi-standard code ambiguity," so it should be prioritized explicitly. (2) *Notification
on all codes found* — do not stop after the first. (3) *Alien data warning*, including for
standards the reader cannot decode but can detect by marker signature, with the paper's
own caveat that this risks false positives because "the decoder cannot verify if the
marker actually belongs to a valid code." (4) *Scanned photo excerpt* — show the decoded
image with the decoded region highlighted. (5) *Only decode what you are looking for.* The
paper notes user involvement suits interactive applications and not automated ones such as
logistics sorting machines.

**Generic countermeasures (Section VI-B), and their honest status.** Both transmissions
are perfectly valid under the specification, so the threat model decides among exactly
three dispositions: escalate the condition to a higher layer, fail safe by discarding all
data, or try to pick the benign interpretation. The third is not trivial — in the visual
QR case separating parasitic from host data is much easier than in the general case, where
"spotting multiple synchronization markers on an asynchronous data channel and verifying
their belonging to non-overlapping data packets is potentially a hard problem as it might
include decoding and verification of all the possible data interpretations itself." A
simpler heuristic is offered and immediately discounted: sort the decoding variants by
number of bits and assume the longest is the host. "However, any heuristic (or guessing)
is a risk."

**Conclusion.** Where applicable, "stringent language descriptions that include dissection
rules for multiple languages/standards and multiple synchronization markers are a good
start." Evasion and mitigation strategies are "not easy transferable and mostly
application specific."

## Generalizes

**Redundancy is carrying capacity.** Any region a conforming reader is required to
reconstruct rather than reject is space a second message can occupy, and the correction
margin is the case nobody counts because it is invisible by design. The mechanism is
independent of the code family and applies wherever FEC sits in a stack.

**The correction margin is not uniformly usable.** The elements a decoder needs *before*
correction can be applied — synchronization, framing, headers, timing — are outside the
protected region. So the usable hiding capacity is the margin minus those elements, and
those same elements are what an attacker must supply for the parasitic message to be found
at all. That cuts both ways as a design lever: an artifact whose framing metadata is
itself covered, or whose sync patterns are unique and position-fixed, is a poorer host.

**A framing requirement nobody enforces is embedding room.** The attack depends on readers
accepting symbols without the quiet zone their standard mandates. Wherever a specification
says a separator, margin or padding region must be present and implementations tolerate
its absence, that region becomes available to a second message.

**Same-format ambiguity is a distinct case from polyglot.** Two valid messages of *one*
format in one artifact defeat a dispatcher that has already decided what it is looking at.
Only a component that keeps looking after the first successful decode sees the second.

**An incremental recognizer finds the smaller message first.** A decoder operating over a
growing window — a sliding camera frame, a partially arrived stream, a bounded sniff
buffer — completes a fully contained inner message before the enclosing one. Preference
for the inner interpretation is then a property of the acquisition process, not of the
parser.

**The outcome set of a dispatch differential is four-valued.** Inner, outer, nothing, and
garbage. The failure and garbage cases are real: one reader decoded neither code, another
returned a garbage string. A downstream consumer written for "the decoder returns the
message" handles none of the last two.

**Two decoders of the same format can differ by implementation class.** Phone apps and the
handheld scanner had opposite selection heuristics. Differential testing across
implementations of one format should span hardware and software readers, not two apps.

**Detection is the hard half of every drop-the-ambiguity recommendation.** In the general
case, deciding whether a stream carries two non-overlapping valid messages can require
decoding every interpretation, and every deployed shortcut is a heuristic with false
positives. Advice to reject ambiguous inputs must carry that cost.

**Three dispositions, not one.** When two decodings exist the options are escalate,
discard everything, or choose — and choosing silently is what shipped software does.

## Specific

The barcode symbologies and their internals: QR's four correction steps, finder markers,
timing patterns and alignment markers; Aztec needing no quiet zone; Data Matrix having no
distinctive visual marker; corner versus centre placement; the thin white border around
the inner finder markers. The thirteen named readers and their 2014 versions. The USSD
wipe, premium-SMS, PayPal, Bitcoin, Threema and Ninjhax context. Fare-dodging and parcel
circle-routing.

## Audit actions

- For any format carrying forward error correction, **measure the correction margin and
  treat it as attacker-writable capacity**. Ask what the configured level is (QR: 7% to
  30%) and what a message of that size could be.
- **Ask which fields are needed before correction applies.** Sync patterns, preambles, ECC
  headers and timing information are outside the protected region; enumerate them, because
  they are simultaneously the constraint on the attacker and the thing a defender can make
  expensive.
- **Check every mandated-but-unenforced framing requirement.** For each "must be preceded
  by", "must be padded to", "must have a quiet zone" in the specification, test whether
  the implementation actually rejects its absence. Non-enforcement is where a second
  message goes.
- **Ask whether the decoder keeps looking after the first successful decode**, and whether
  it can report more than one hit. A dispatcher that stops at the first match cannot
  detect the ambiguity it is exposed to; the recommendation "notify on all codes found" is
  a code-level change with a measurable cost.
- **Fix the detection order and write it down.** No specification fixes it, so it is a
  local decision that nothing documents and every reader makes differently.
- **Handle four outcomes, not two.** Check the code path for "no decode" and for "decoded
  something structurally valid and semantically wrong."
- When recommending "reject on ambiguity", **state the base rate and the detector's
  limits**: general-case ambiguity detection may require decoding all interpretations, and
  a marker-signature detector fires on marker-shaped noise because it cannot verify the
  marker belongs to a valid code.
- Where the input is acquired incrementally, **ask what the recognizer does with a prefix
  that is already a complete valid message.** Preferring it is the default and is usually
  not a decision anyone made.
- Cross-implementation differential testing for a format should include a **hardware**
  reader if one exists; its selection heuristics may be the opposite of the software ones.

## Rules

Rule 3 throughout: two decoders reading one artifact and disagreeing, with the
disagreement supplied by redundancy rather than by a parsing difference, and with both
readings specification-conformant so no implementation can be called wrong. Rule 2 in the
"stop at the first hit" dispatcher, which returns a verdict before it has finished
recognizing what it is looking at. Rule 1 in "only decode what you are looking for" —
every additional supported symbology is added recognizer power and another way to be read.

## Limits

- **No rates, by the authors' choice.** Section V says outright that they refrain from
  giving numbers because outcomes depend on light, reader state and distance. Ten scans
  per code per reader is the sample. Nothing in this paper supports "N% of readers prefer
  the inner code" or any probability of diversion.
- Thirteen readers, all 2014 app-store versions of consumer barcode software plus one
  handheld. No claim about the population of deployed scanners, industrial equipment, or
  anything outside barcodes.
- The countermeasures are proposed and not evaluated. Nothing measures what a stringent
  detection order costs in legitimate read failures, or how often an alien-data warning
  fires on benign symbols.
- The threat scenarios — USSD wipe, premium SMS, PayPal, Bitcoin, fare-dodging, parcel
  routing, DVB — are motivation. None is demonstrated here and none carries an incidence
  figure.
- Nothing outside barcodes is demonstrated. DVB, storage, RAID and ECC RAM are named as
  places the reasoning applies, by argument from the mechanism, with no experiment.
- The 30% figure is QR's maximum configured correction level, not a measurement of how
  much of a symbol the authors overwrote in any specific demonstration. The paper never
  states which correction level the demonstrated symbols used.
- **"Choose a higher data density" is not in this paper.** It appears only on the
  companion deck's countermeasures slide. Do not cite the paper for it.
- No formal treatment: no grammar, no automaton, no decidability result. The langsec
  framing is Section II prose citing Sassaman et al.

## Existing coverage

`differentials.md` and `format-design.md` both rest on this paper and both cite it in `##
Sources` (differentials 305–308, format-design 213–215). `bibliography/mentions.md`
records `differentials.md` 89–93, 101–104, 112–121 and 123–131, and `format-design.md`
110–119; `resolutions.md` resolves all of them to this id.

What rests on it, checked against the paper:

- `differentials.md:80–99`, dispatch as an unaudited search — a battery of cheap detectors
  for magic values and synchronization patterns, run in an order no specification fixes,
  terminating at the first hit — is **supported** almost phrase for phrase by Section
  IV-A, including the paper's own list of aliases for a finder ("synchronization pattern,
  preamble, magic value, or format signature") and "the dissector decision tree (and its
  detection order) is not [standardized]."
- `differentials.md:89–93`, "symbols containing two valid codes at once, run past thirteen
  commercial readers, where some consistently returned the inner code, some the outer, and
  several varied between scans of the same symbol" — **supported**, Section V. Thirteen
  readers is right; NeoReader on iOS is the consistent-inner case; "all other decoders
  non-deterministicly return one code or the other" covers the varying case. Two outcomes
  the sentence leaves out are worth having: one reader (Qrafter) decoded **neither** code,
  and one returned a **garbage string**.
- `differentials.md:97–100`, "identification often runs on a prefix" — the software half
  is the skill's own; the barcode analogue is Section IV-B's partial scan, which the file
  does not cite here and could.
- `differentials.md:101–104`, "In the barcode case the outcome depends on framing and
  distance" — **supported**, Section V-C (i-nigma prefers outer when held further away and
  inner when closer) and Section V's general caveat naming light, reader state and
  distance.
- `differentials.md:106–110`, the recommendations to fix the detection order, decode only
  the formats the application needs, and treat two detectors firing as grounds for
  rejection — **supported** by Section VI-A items 1, 5 and 2 respectively, with one
  qualification: the paper offers rejection as one of *three* dispositions (Section VI-B),
  alongside escalating to a higher layer and picking an interpretation, and does not
  recommend it unconditionally.
- `differentials.md:112–121`, "Redundancy is carrying capacity … a QR symbol at its 30%
  correction level hosts a complete second symbol" — **supported in substance, overstated
  in precision**, and this resolves phase-6 candidate 6 in
  `bibliography/report.md:130–131`. What the paper states: QR correction is configurable
  in four steps from 7% to 30% (IV-C); QR is the best host because of that margin plus a
  large continuous area; and a complete Aztec, Data Matrix or QR symbol was in fact
  embedded in a QR symbol and decoded (V-A to V-C). What the paper does not state: the
  correction level used in any demonstration, or that the margin alone is what makes room.
  It also adds a limit the prose omits — the finder markers, their quiet zone, the timing
  patterns and the alignment markers are needed before FEC applies and must survive, so
  the margin is not uniformly usable. Proposed repair: "a QR symbol at its highest
  correction level, 30%, hosts a complete second symbol, provided the inner code leaves
  the finder markers and timing patterns intact — those are read before correction applies
  and are not protected by it."
- `differentials.md:113–118`, the mechanism and the packet-in-packet contrast —
  **supported**, Section III, including that the host is intact and both messages valid.
- `differentials.md:119–121`, the reach list "including DVB, storage and ECC memory" —
  **supported**, Sections II-B and VI, and correctly marked as reach rather than result.
- `differentials.md:123–131`, "A stage that cannot reject is not a recognizer," with
  forward error correction as the pure case — **supported** by this paper's Section III
  ("in normal operation the modified code words remain transparent to the reading
  application") though the section as written is Goodspeed's, and the `## Sources` block
  attributes it that way. No conflict.
- `format-design.md:110–119`, "Ignorable space is carrying capacity … error-correction
  parity … an entire second message written over its codewords and still decode the first
  one bit-for-bit, so nothing above the decoder sees any corruption to notice" —
  **supported**, Section III. The design rule that follows (minimize the ignorable region,
  require a fixed value, reject rather than skip) is the skill's own and does not conflict
  with anything here.
- `format-design.md:100–108`, the PHY codebook-sharing passage, cites Goodspeed and
  Ossmann and Spill rather than this paper and is outside its scope.

Nothing found that is misattributed, and no figure wrong. The one claim needing a
qualification is the 30% sentence, above.

Not in `references/` anywhere, from grepping for quiet zone, alien, heuristic, sliding,
incremental and same-format: the **non-uniform correction margin** and the elements read
before FEC applies; **unenforced standard-mandated framing** as the enabling laxity;
**same-format ambiguity** as a case distinct from polyglot dispatch (`differentials.md`'s
"Deciding which language it is" covers only the cross-format case, and
`filters-and-detectors.md` and `pdf-format.md` cover polyglots); the **incremental-scan
preference for a fully contained inner message**; the **failure and garbage outcomes** of
a dispatch differential; the **hardware-versus-software difference in selection
heuristics**; the **three dispositions** when two decodings exist; and the explicit
statement that **general-case ambiguity detection may require decoding every
interpretation**, which is the base rate every "reject on ambiguity" recommendation in the
tree is currently missing.
