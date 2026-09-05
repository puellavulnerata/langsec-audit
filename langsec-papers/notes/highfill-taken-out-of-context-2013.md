# highfill-taken-out-of-context-2013

## What it is

A fourteen-slide deck by Darren Highfill (UtiliSec), Sergey Bratus (Dartmouth) and
Meredith Patterson (Upstanding Hackers), pitching LangSec to the ICS/SCADA community at
S4x14. It is an introductory talk: it states the problem as "given a specific input, can
we determine if it is safe to process," walks through six foundational concepts (halting
problem, parsing versus processing, shotgun parsers, the Chomsky hierarchy, context
dependency, weird machines), then applies them to DNP3 with a Hammer parser as the worked
example, a real DNP3 parser bug, and a list of context-sensitivity attacks. Slide footers
read "Copyright 2013 UtiliSec"; S4x14 ran in January 2014, so the deck year and the event
year differ. No new result — its value to the corpus is a set of unusually compact
formulations, several of which the tree has adopted.

## Claims and figures

No measurements. The citable content is formulations and a handful of named cases.

**The framing question (slide 2).** How do we distinguish benign from malicious input? Two
answers are offered and both are shown to fail: trial and error, which accumulates
malicious code profiles and has nothing to say about new exploits; and trusting the
source, which fails when the source is compromised. Bottom line: "Given a specific input,
can we determine if it is safe to process?"

**Parsing versus processing, as a three-step complexity ladder (slide 4).** "Simple: it
matches or it doesn't. Harder: it can match multiple different things. Complex: matching
depends on other information." Followed by the operational question, "Do we need to
execute any 'if' logic?" and the assertion that separating parsing from processing is
achievable and valuable. Closes with the aphorism the tree has adopted: "Sufficiently
complex input is indistinguishable from executable byte code."

**Shotgun parsers and what fuzzing is doing (slide 5).** Many parsers do all kinds of
input checking, and much of it is scattered all over the program. "Have a dense-enough
collection of checks, and you are likely to hit most things (although the attacker only
has to find one miss!)" Then fuzzing: it "tends to find the white space between the
individual pellet marks" and "in a way, is the (semi-random) inverse of defining valid
input." Both halves of the shotgun metaphor as the tree uses it are on this one slide.

**Context dependency (slide 6).** The Chomsky containment hierarchy, and one question: "Do
you have to have additional information to determine value or meaning?"

**Weird machines (slide 7).** Defined as hidden functionality unintentionally built into a
device, discovered by security researchers, and explicitly distinguished from
*reprogramming*, which is using intended functionality in unintended ways. The hypothesis
form: "Machine A has a hidden Machine B inside. Exploit is proof of existence of Machine
B."

**Parsers all the way down (slide 8).** A diagram slide; the phrase is the content.

**The legibility myth, debunked with a performance result (slide 9).** A Hammer parser
looks like an input grammar specification, versus typical C code where it is difficult to
tell what is supposed to be parsed. The myth stated: "in order to be fast, code must be
unreadable," with Apache, Nginx and HTTP servers and proxies as the examples people cite.
The debunk: Mongrel, the Ruby HTTP parser, built on Ragel state machines — "turned out to
be much better than Apache at throwing out bad web requests; was put before Apache as
proxy – for performance boost." Two conclusions on the slide: "You save when you throw out
bad input early," and "you are safer from adverse effects."

**The DNP3 link-layer parser in Hammer (slide 10).** Ten lines of Hammer beside a hex
dump. Worth having in full because of what it puts *in the grammar*:

    start = h_token("\x05\x64");
    len   = h_int_range(h_uint8(), 5, 255);
    ctrl  = h_uint8();
    dst   = h_uint16();
    src   = h_int_range(h_uint16(), 0, 65519);
    crc   = h_uint16();
    hdr   = h_attr_bool(h_sequence(h_ignore(start), len, ctrl, dst, src, crc, NULL),
                        validate_crc);
    frame = h_attr_bool(h_sequence(hdr, h_optional(transport_frame), h_end_p(), NULL),
                        validate_len);

The length's legal range (5–255) and the source address's reserved-value exclusion
(0–65519, excluding the reserved 65520–65535) are expressed as combinators, not as
downstream `if` statements; the CRC and length checks are attached as attribute predicates
on the sequence; and `h_end_p()` makes "nothing after the frame" part of the grammar.

**Hammer's discipline (slide 11).** Semantic actions carry syntax to semantics, and the
rule is to "wait to start processing until fully parsed & validated," with a clean
separation of semantics and syntax. Then the maintenance argument, which is the part the
tree uses without citing: "Well-governed feature addition — where to add new
features/functionality? Boundary between parsing & processing guides code evolution." And
the slogan in its Rule-1-plus-Rule-2 form: "Computational power is privilege; don't expose
it to attacker early."

**A real DNP3 parser bug (slide 12).** Credited on the slide to Adam Crain and Chris
Sistrunk. The frame `05 64 06 44 64 00 64 00 FF F2 C0 1D 0A` is a link-layer header plus a
transport control octet with a one-byte payload, unconfirmed user data, FIR/FIN set, SEQ=0
— and no APDU, where there should be at least one. The Hammer grammar says
`transport_frame = h_sequence(transport_ctrl, h_many1(valid_apdu), NULL);`, in which
`h_many1` requires at least one. Result in the implementation under test: unhandled
exception.

**Context-sensitivity attacks (slide 13).** "Non-local length-value fields: the graveyard
of empires," with three tombstones — "OpenSSH 3.3 pre-auth, 2002"; "OpenBSD ICMPv6 remote
root, 2007"; "DNP3, pretty much everywhere." Then a resource question the deck poses and
does not answer: "How much memory do you allocate when you don't know how many CRCs to
expect?" — raised for DNP3 octet strings and file control. And, on the same slide: "Object
group/object variation are essentially the Interpreter pattern in your protocol."

**Conclusion (slide 14).** Two applications proposed: an open-source library of input
parsers so vendors can reuse examined code rather than rewrite, and refinement of
fuzz-testing tools with "variations based on input-parsing definition" — that is, deriving
the fuzzer from the same grammar as the recognizer. Impact claimed: moving toward
whitelisting-style input validation, with a "proven track record of bug reduction."

## Generalizes

- The shotgun-pellet metaphor and the reading of fuzzing as a semi-random inverse of
  defining the valid input language.
- Machine A / Machine B, and the exploit as an existence proof, with reprogramming
  excluded.
- Sufficiently complex input as indistinguishable from executable byte code.
- The simple/harder/complex ladder for whether parsing requires conditional logic.
- Value ranges and reserved-value exclusions belonging in the grammar rather than
  downstream.
- The maintenance argument for the recognizer boundary: it answers where new features go.
- Non-local length-value fields as the recurring shape, and the resource question that
  follows when the *count* of trailing checksums is itself input-derived.
- A type-plus-variation pair selecting how the rest of the input is read, as the
  Interpreter pattern in a wire format.
- Rejecting early as a performance win, not only a security one.

## Specific

The DNP3 material: the link-layer field ranges, the reserved 65520–65535 source addresses,
the CRC-count question for octet strings and file control, the object group/variation
encoding, and the malformed frame from slide 12. The Hammer combinator names are
Hammer-specific, though the pattern transfers to any combinator library. The audience is
ICS/SCADA and the applications proposed are vendor-facing.

## Audit actions

- **For every field with a documented legal range or a reserved-value block, check whether
  the range lives in the recognizer or in a downstream conditional.** Slide 10 is the
  worked example: DNP3's length is `h_int_range(h_uint8(), 5, 255)` and its source address
  is `h_int_range(h_uint16(), 0, 65519)`, so out-of-range and reserved values are rejected
  by the grammar. The audit form is a grep for range and reserved-value checks living
  outside the parse and a finding when they are.
- **For every one-or-more repetition in the format, ask what the implementation does when
  zero occur.** The slide 12 bug is exactly this: a well-formed link-layer frame and
  transport control octet with no APDU, where the grammar requires at least one, produced
  an unhandled exception. Cheap to construct and cheap to test.
- **Where the *number* of checksums, digests, or trailing fields is itself derived from
  the input, ask how much is allocated before that number is known.** The deck poses the
  question for DNP3 octet strings and file control and leaves it open; it is a sharper
  instance of "resources sized by the input" than a plain length field, because the bound
  depends on a computation over the length rather than on the length.
- **Recommend deriving the fuzzer from the recognizer's grammar.** Slide 14's second
  application. Nothing in the tree currently makes this recommendation, and it is the
  natural companion to `shotgun-parsers.md`'s argument that a correct recognizer is what
  makes fuzzing unproductive.
- **Use rejection cost as an argument, not just rejection safety.** Mongrel in front of
  Apache was deployed for a performance boost. When recommending a front-end recognizer to
  a team that will price it, this is the available non-security argument.

## Rules

Rule 1 in its slogan form on slides 4 and 11 — computational power is privilege, don't
expose it early — and Rule 2 in Hammer's "wait to start processing until fully parsed and
validated." Rule 3 does not appear.

## Limits

- **A fourteen-slide introductory talk with no new result.** Every case named is someone
  else's: the DNP3 bug is Crain and Sistrunk's, the Mongrel result is folklore from the
  Ruby web stack, the OpenSSH and OpenBSD bugs are cited by year and nothing more.
- **The tombstones carry no detail.** Slide 13 says only "OpenSSH 3.3 pre-auth, 2002" and
  "OpenBSD ICMPv6 remote root, 2007." Any characterization beyond those words —
  challenge-response, mbuf, kernel overflow — comes from somewhere else.
- **"Proven track record of bug reduction" (slide 14) is asserted with no evidence.** It
  supports no claim.
- **The Mongrel comparison is undated and unquantified.** No versions, no benchmark, no
  workload. It is usable as precedent that the pattern has been deployed, not as a
  performance figure.
- **The DNP3 bug is reported as an unhandled exception**, i.e. availability. The deck
  claims nothing beyond that for it.
- Slide 7's definition of weird machines as "hidden functionality unintentionally built
  into a device, discovered by security researchers" is a talk-level gloss; the corpus's
  three ingredients are not here, and this deck cannot be cited for them.

## Existing coverage

Cited in four files, and used in a fifth without citation.

- **`weird-machines.md` 8–15** and its `## Sources` entry — Machine A / Machine B, the
  exploit as existence proof, and the distinction from reprogramming. **Supported**, close
  to the slide's wording. The corpus's added sentence, "A weird machine is functionality
  nobody built, assembled out of states the designers never enumerated," goes beyond the
  deck but is Dullien's framing, which the same file cites separately.
- **`grammar-classification.md` 76–77** and its `## Sources` entry — "sufficiently complex
  input becomes indistinguishable from executable byte code," introduced as "the
  corresponding slogan from the ICS talk." **Supported**, and honestly framed: the deck
  itself prints the line in quotation marks without attribution, so "the slogan from the
  ICS talk" is the right claim to make about it.
- **`shotgun-parsers.md` 193–198** and its `## Sources` entry — Mongrel's Ragel-based
  parser proving better than Apache at rejecting bad requests and being deployed in front
  of it for a performance win. **Supported**, slide 9, including the "throwing out bad
  input early is cheaper as well as safer" reading.
- **`context-sensitivity.md` 106–111** — non-local length-value fields as "the graveyard
  of empires," with OpenSSH 3.3, OpenBSD ICMPv6 and DNP3. **Supported as to the shape and
  the phrase; the detail is not in this source.** The deck says "OpenSSH 3.3 pre-auth,
  2002" and "OpenBSD ICMPv6 remote root, 2007"; the corpus's "pre-auth challenge-response
  overflow" and "remote ICMPv6 kernel overflow" add specifics the deck does not carry.
  Both are accurate to the underlying bugs and both are supported elsewhere in the tree —
  the OpenSSH 3.3 shape is worked through at `context-sensitivity.md` 115–119 and
  `shotgun-parsers.md` 58–60, and the OpenBSD mbuf analysis is credited to the BruCON
  talk. No correction needed beyond not letting the Highfill citation carry the detail.
- **`context-sensitivity.md` 9–19 and its `## Sources` entry, "the three informal
  context-dependency tests" — overstated.** The deck supplies two: "Do you have to have
  additional information to determine value or meaning?" (slide 6) and the simple / harder
  / complex ladder with "do we need to execute any 'if' logic?" (slide 4). The third, "Can
  each element be validated on its own?", is **not found in this source** — and it is the
  one the corpus calls the most useful and `SKILL.md` Step 2 promotes to "the sharpest
  informal test." Proposed fix: credit the deck with the first two and attribute the third
  to wherever it actually comes from, most likely TR2011-709's
  element-influences-structure result, which the same file already cites. Note also that
  the deck presents the ladder under "parsing versus processing," not under context
  dependency; the corpus's merge of the two is a reasonable synthesis but is the corpus's.
- **`shotgun-parsers.md` 12–28, "The metaphor is load-bearing" — uncited use of this
  deck.** The pellets, "have a dense enough collection of them and you will hit most
  things — but the attacker only has to find one gap," "a fuzzer finds the white space
  between the pellet marks," and "it is a semi-random inverse of defining the valid input
  language" all come from slide 5, nearly verbatim. The section sits under an introduction
  crediting Bratus and Patterson's BruCON 2012 talk, and the BruCON deck does not contain
  the metaphor — it has the shotgun-parser definition and the "deadliest of patterns" line
  but neither the pellets nor the fuzzing inversion. The file's `## Sources` credits
  Highfill only for Mongrel. This is the most substantial correction in this note: the
  fuzzing-as-inverse framing, which the corpus turns into two reportable consequences, is
  this deck's.
- **`shotgun-parsers.md` 189–192**, "the boundary then also answers 'where does this new
  feature go?', which is how it survives contact with maintenance" — **supported by slide
  11** ("well-governed feature addition … boundary between parsing & processing guides
  code evolution") and **uncited**. The surrounding item credits nothing for it.
- **`weird-machines.md` 72–79 and `context-sensitivity.md` 194–196**, DNP3's object group
  and object variation as the standard Interpreter-pattern instance, credited in both
  files' `## Sources` to Hallberg et al. 2016. **Also in this source, three years
  earlier**, on slide 13: "Object group/object variation are essentially the Interpreter
  pattern in your protocol." Not a correction — the 2016 paper is the fuller treatment —
  but this deck is the earlier citation and could be added.
- **`shotgun-parsers.md` 101–110**, the illegible hand-coded automaton, with Nginx and
  Apache as the counterexample, credited to "The Bugs We Have to Kill" — the deck's slide
  9 states the same case as a *myth* ("in order to be fast, code must be unreadable," with
  Apache and Nginx named) and pairs it with the Mongrel debunk that the corpus files
  separately at 193–198. The two halves of one slide are currently in two unconnected
  parts of the file.
- **`SKILL.md` 104**, "Expect parsers all the way down" — slide 8's phrase. Generic
  langsec vocabulary, not a citation obligation.
- Slide 2's two failing answers — accumulating malicious-code profiles, and trusting the
  source — are **already covered** by `filters-and-detectors.md` and by
  `format-design.md`'s "Authentication is not recognition." Nothing to add.
