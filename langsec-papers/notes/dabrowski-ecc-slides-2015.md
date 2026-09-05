# dabrowski-ecc-slides-2015

## What it is

The 26-slide companion deck to Dabrowski, Echizen and Weippl's "Error-Correcting Codes as
Source for Decoding Ambiguity" (`dabrowski-ecc-ambiguity-2015`), whose material is already
worked through in `differentials.md` and `format-design.md`. The deck is mostly figures;
its text is a walk down a generic input path — synchronizer, layered data, compressed
data, error correction, container formats, then a format dissector — followed by the
barcode demonstration and a countermeasures list. It opens by flattening the vocabulary:
file format == data format == protocol == language, and file == transmission == data
stream == packet(s).

## Claims and figures

- The reach of the mechanism, listed rather than argued: error correction appears in
  transmission (DAB, DVB-T/S/C, GSM, UMTS, LTE, Tetra) and in storage (tapes, HDD, arrays,
  flash, cloud storage, server RAM, barcodes).
- Binary polyglots are introduced first, as the non-ECC form of the same ambiguity — one
  file simultaneously valid as PDF, ZIP and JPEG — crediting Ange Albertini's corkami and
  the newer POC||GTFO editions.
- The 2D barcode families surveyed: PDF417, Aztec, MaxiCode, Data Matrix, QR, Microsoft
  Tag (High Capacity Color Barcode), 3-DI, ShotCode. Demonstrated inceptions: Aztec, Data
  Matrix inside QR, and QR inside QR, referring to the authors' own "Barcode-in-Barcode
  Inception".
- Impact, on the QR slide: USSD codes in `tel:` URLs encoded in barcodes could wipe a
  phone (2012); premium-rate SMS generation; URLs triggering browser, renderer or OS
  exploits and code injection; and use in financial transactions, naming PayPal and
  Bitcoin.
- QR countermeasures, in the deck's order, with the first named as the root-cause fix: a
  stringent decoding order — "root cause of decoding ambiguity"; present the user a visual
  excerpt; notify of all codes found; detect and display alien data in the barcode; do not
  automatically retrieve and display the target URL; only decode what you are looking for.
- Generic countermeasures, and the deck's honesty about them: both transmissions are
  standard compliant, so dropping ambiguities requires detecting them first; alternatively
  choose a higher data density. "No easy way — any heuristic (aka guessing) is a risk."
- Closing: ECC can be used to include alternative data streams, the effect is
  implementation-specific and probabilistic, "any ambiguity is insecurity", and detection
  in the general case is not easy.

## Generalizes

**Filling the carrier is a countermeasure.** The deck's "choose higher data density" is
the one design lever here that is not already in the corpus: a second message travels in
the capacity the first one left unused, so encoding at a density that consumes the
symbol's capacity removes the room rather than trying to detect the occupant. That
reasoning transfers past barcodes to any container with slack — padding, reserved regions,
correction margin.

**The countermeasure needs a detector, and the detector is the hard part.** Every
drop-the-ambiguity recommendation in the corpus presumes ambiguity can be recognized. The
deck says plainly that in the general case it cannot, and that anything short of that is a
heuristic. That is a calibration to attach to the existing advice rather than a new
action.

Everything else the deck generalizes — the flattened format/protocol/language vocabulary,
the input path as a stack of decoders, fixing the decoding order, decoding only what the
application needs — is already stated in the tree, in most cases more precisely.

## Specific

The barcode families, the QR correction levels, the USSD and premium-SMS consequences, and
the barcode-in-barcode constructions.

## Audit actions

- Where a format has slack — reserved bytes, padding, correction parity, unused capacity —
  ask whether encoding can be configured to consume it. Removing the room is cheaper than
  detecting what is in it.
- Attach the base rate to any "reject ambiguous inputs" recommendation: ambiguity
  detection in the general case is undecidable and every deployed detector is a heuristic,
  so the recommendation costs false positives and must say so.

## Rules

Rule 3, as the paper does: two decoders reading one artifact and disagreeing, with the
disagreement supplied by redundancy rather than by a parsing difference.

## Limits

- A companion deck. It carries no experiment beyond what the paper reports, and the
  thirteen-reader result, the non-determinism finding and the correction-level arithmetic
  — the citable numbers — are in the paper, not on these slides.
- The countermeasures are proposed, not evaluated. Nothing measures what higher data
  density costs in read reliability, or how often a stringent decoding order breaks
  legitimate reads.
- The impact list (USSD wipe, premium SMS, PayPal, Bitcoin) is context for why barcode
  ambiguity matters and supports no claim about how often any of it happened.

## Existing coverage

Substantially covered, and better covered than here. `differentials.md` has the barcode
result under "Deciding which language it is" — two valid codes in one symbol across
thirteen commercial readers, some returning the inner code and some the outer, several
varying between scans — plus the two properties that make it worse than an ordinary
differential, and the recommendations to fix the detection order, decode only the formats
the application needs, and treat two detectors firing as grounds for rejection. Its
"Redundancy is carrying capacity" paragraph has the mechanism with the 30% QR figure and
the DVB/storage/ECC-memory reach, and "A stage that cannot reject is not a recognizer" has
the general form. `format-design.md` has "Ignorable space is carrying capacity", which
names error-correction parity as the case nobody counts, and its Sources cites this paper
for it. `filters-and-detectors.md` and `pdf-format.md` cover polyglots.

Not in the tree: the higher-data-density countermeasure, and the explicit statement that
detecting ambiguity in the general case is hard so every countermeasure is a heuristic.
