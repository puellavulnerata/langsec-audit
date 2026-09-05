# ossmann-unambiguous-encapsulation-2015

## What it is

A 38-slide talk by Michael Ossmann and Dominic Spill (Great Scott Gadgets, DARPA Cyber
Fast Track) proposing a fix for packet-in-packet at the layer where it happens: the error
control code. They define unambiguous encapsulation as the property that a piece of data,
taken without context, can be classified as meta-data or as encapsulated data; then they
construct codes with that property by splitting a block code into two mutually distant
sub-codes, one for signaling and one for data. Most of the deck is a brute-force search
over small code parameter spaces and a report of what it found. Code at
github.com/mossmann/unambiguous-encapsulation.

## Claims and figures

- The framing definition, stated twice as a pair: encapsulation is **ambiguous** when a
  piece of data without context cannot be classified as meta-data or as encapsulated data,
  and **unambiguous** when it can. The deck applies it to packet-in-packet — interference
  or a glitch obscures a real header, a second packet sits in the payload, and the
  receiver detects the interior one; Zigbee and Ethernet are both named susceptible,
  crediting Travis Goodspeed and, for Ethernet, Andrea Barisani and Daniele Bianco — and
  to stack buffer overflow, where user data written into a buffer is later executed as
  instructions. Both are one shape.
- The slogan worth keeping: "If you haven't found the analog medium beneath a particular
  bit or byte, keep digging." Error control codes are what sit at the analog-digital
  boundary, which is why that is the layer they attack.
- Background construction: a binary linear block code encodes k data bits in n-bit
  codewords with minimum Hamming distance d, written [n,k] or [n,k,d]. Their worked
  example is the [7,4,3] Hamming code — 2^4 codewords of 7 bits, any two differing in at
  least 3 places, so one flipped bit is corrected, two are detected, three give an
  undetected error. Its implementation is a lookup table of 16 × 7 bits to encode and 128
  × 4 bits to decode; the deck notes that most of coding theory's complexity is clever
  decoding, and for small n a table is enough.
- The construction: view a code as a pair of complementary sub-codes and measure the
  distance *between* them separately from the distance within each. Their [5,3,2] example
  splits 2^3 codewords into {00000, 00011, 00101, 01001} and {01110, 10110, 11010, 11100},
  each with internal Hamming distance 2 and inter-set distance 3. Written as
  [n,k,d,isolation] that is a [5,3,2,3] Isolated Complementary Binary Block Code (ICBBC),
  with the failure ladder: one bit flipped is a detected error, two bits is an
  undetectable error that stays inside its own sub-code, three bits breaks isolation.
- Search method: a C program doing depth-first recursive search. A Verilog implementation
  "shows promise" but recursion is difficult without knowing the maximum depth at compile
  time; a Z3 Python implementation exists and gives fast non-exhaustive search.
- ICBBC results: search space 2 ≤ n ≤ 8, with 1 ≤ Hamming distance ≤ n and Hamming
  distance ≤ isolation ≤ n, yielding 19,189,776 codes. Symmetric examples [8,3,5] and
  [8,4,5] have similarly sized sub-codes; the asymmetric [8,2,5] splits into sub-codes of
  2 and 44 codewords. A [15,7,9] search produced 111GB of output.
- Non-binary codes over Lee distance (ICNBC), illustrated on 7-PSK: the largest search
  space in the project, 11,000 parameter sets over 2 ≤ n ≤ 9, 1 ≤ Lee distance ≤ 2n, 1 ≤
  isolation ≤ 2n, producing 20GB of successful output with very few symmetric codes.
  Asymmetric examples: [5,1,8] with sub-codes of 2 and 10,264 codewords, [5,2,15] with
  sub-codes of 2 and 4.
- Large Complementary Binary Block Codes (LCBBC), for the case where the largest code at a
  given length and distance is not a power of two: 8-bit codewords at minimum Hamming
  distance 3 admit 20 codewords, listed. Search over 2 ≤ n ≤ 15.
- **The recommendation that changes a decision.** Error control codes are conventionally
  chosen on four criteria — code rate k/n, decoder complexity, probability of undetectable
  error, probability of uncorrectable error. Ossmann and Spill propose adding a fifth:
  probability of encapsulation breakage.
- Future work names gr-802.15.4, Ethernet over Daisho, and a Harvard-architecture or
  NX-replacement application of the same idea; plus more code classes and an investigation
  of the nature of noise. The closing instruction is general: "any time you encapsulate
  data within other data, consider unambiguous encapsulation."

## Generalizes

The definition is the transferable part, and it is the in-band-signaling question restated
as a decision problem: **given a fragment with no context, can a receiver decide whether
it is framing or payload?** That is a property of the format, it is checkable by
inspection, and it applies at every layer, not just the PHY — a delimiter that can occur
in a value, a magic number a payload can spell, a TLV tag reachable inside a value, all
fail the same test. Asking it in this form is more useful than asking whether a particular
message is ambiguous, because it forces the answer to be about the language.

The pair-of-sub-codes construction generalizes as a design pattern wherever signaling and
data must share one channel and cannot be separated: give them disjoint alphabets whose
separation exceeds the channel's error margin, rather than relying on a single distance
metric to keep them apart. The asymmetric results matter here — a code family can give
signaling a tiny sub-code and data a large one, which is the right shape when there are
few control words and many data words, and it costs less rate than an even split.

The fifth selection criterion is the concrete recommendation and it transfers past coding
theory: any redundancy scheme chosen only on its error behavior has been chosen against
nature and not against an adversary.

Treating stack buffer overflow as an instance of ambiguous encapsulation is a framing that
holds up and connects the PHY result to the memory-corruption material, though the deck
does nothing with it beyond the future-work bullet.

## Specific

The code parameters, the search results and their sizes, the Lee-distance and PSK
constellation details, and the lookup-table implementation costs. None of it transfers off
the physical layer as anything but an analogy.

## Audit actions

- For any layer that separates framing from payload, ask the deck's question directly: can
  a fragment be classified without context? Record the answer in the report as a property
  of the format rather than of any message.
- Where a system chooses an error-correcting or error-detecting code, ask which criteria
  the choice was made on, and whether encapsulation breakage was one of them. It almost
  never is, and naming the omission is cheap.
- Where signaling and data share a codebook or an alphabet, that is the finding; the
  structural fix is disjoint codebooks with separation greater than the correction margin,
  and this deck is the citation for it being constructible rather than merely desirable.
- Note that isolation and error correction trade against each other: a code with a large
  correction margin has a large region an adversary can steer within, so "we use a strong
  code" is not reassurance.

## Rules

Rule 3 primarily — the construction exists so that sender and receiver cannot be made to
disagree about which bytes were framing. Rule 1 secondarily: a decoder that can produce a
framing symbol from payload has an accepted language wider than the format needs.

## Limits

- No deployment and no measurement against a real receiver. gr-802.15.4 and Daisho
  Ethernet are future work; nothing here shows an ICBBC in a working radio, or measures
  what it costs in throughput or bit error rate.
- The search is exhaustive only over very small parameters (n up to 8 for ICBBC, 9 for
  ICNBC, 15 for LCBBC), and the deck's own note that a [15,7,9] search produced 111GB says
  where the method stops. The Z3 search that scales is explicitly non-exhaustive.
- Codes are given by parameters and counts, not by a decoding procedure at useful sizes;
  the lookup-table implementation shown is for [7,4,3].
- Nothing addresses adoption: these codes are not the ones in any deployed standard, and
  the deck offers no migration path for a protocol that already specifies its code.
- The buffer-overflow analogy is asserted on one slide and not developed. Do not carry it
  into a report as this work's result.
- The definition of unambiguous encapsulation is about classifying a fragment, not about
  detecting an interior message that is itself well-formed. It does not address the
  Dabrowski case, where the host frame is intact and both messages are valid.

## Existing coverage

`format-design.md` already carries the conclusion. Its in-band-signaling section ends with
"signalling and data should not share a codebook", names Ossmann and Spill's Isolated
Complementary Binary Linear Block Codes as the worked remedy, and says they defeat
classical packet-in-packet and the misalignment variant together — but attributes the
material through the Goodspeed 2014 source line, and gives no parameters, no construction,
no search results and no selection criterion. `differentials.md`'s "A stage that cannot
reject is not a recognizer" has the mechanism this is a remedy for, in detail, and its
"Redundancy is carrying capacity" paragraph has the correction-margin argument. `SKILL.md`
Step 1 asks whether payload bytes can produce a framing marker, which is the audit-level
form of the deck's definition.

What is not in the tree: the definition stated as a context-free classification test, the
[n,k,d,isolation] notation and the sub-code construction, the asymmetric results, and the
fifth code-selection criterion. The last is the strongest candidate for placement, since
it turns an existing recommendation into a question to put to a designer.
