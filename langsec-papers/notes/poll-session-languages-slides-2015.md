# poll-session-languages-slides-2015

## What it is

The 26-slide companion deck to Poll, de Ruiter and Schubert's "Protocol state machines and
session languages" (`poll-session-languages-2015`), the paper `session-languages.md` is
largely built from. It asks whether LangSec principles apply at the level of message
sequences as well as message formats, shows three flawed implementations, argues that
protocol state machines deserve explicit specification, and then demonstrates recovering
them from running code by L* state machine learning.

## Claims and figures

- The progression the deck uses to introduce session languages is worth having: a message
  sequence chart oversimplifies because it specifies one happy flow; a protocol state
  machine still oversimplifies because an implementation must be input-enabled, meaning
  that in every state every message may be received; and the "typical input enabled state
  machine" slide is a picture of what that costs.
- Three flawed implementations, with their citations: MIDPSSH, an open-source Java SSH for
  feature phones, with no protocol state machine implemented at all (Poll et al., WITS
  2007); the e.dentifier2 USB internet-banking device, where a strange sequence of USB
  commands bypasses the user's OK press (Blom et al., NordSec 2012); and flawed state
  machines in many TLS implementations (Beurdouche et al., IEEE S&P 2015).
- The specification exhibit is a verbatim block of RFC prose from SSH — what a party MUST
  NOT send between KEXINIT and NEWKEYS, plus the instruction to answer unrecognized
  messages with SSH_MSG_UNIMPLEMENTED and otherwise ignore them — under the caption
  "Understanding state machine from prose is hard!" The implementation exhibit is
  openssh's `dispatch_fn *dispatch[255]` and `server_init_dispatch_20()` calling
  `dispatch_set` per message type, captioned "Understanding protocol state machine from
  code is hard!"
- L* as implemented in LearnLib is presented as stateful fuzzing that needs neither the
  specs nor the code, with the honest caveat on the same slide: the inferred machine is
  only an approximation and only as good as the set of test messages.
- Case studies: EMV, where the specification runs to four books over 700 pages, and
  learning banking cards found no bugs but a great deal of variety between cards (Aarts et
  al., SECTEST 2013); the e.dentifier2, learned before and after patching (Chalupar et
  al., WOOT 2014); and TLS state machines extracted from NSS, GnuTLS, OpenSSL and JSSE,
  where NSS's is captioned "comforting to see this is so simple" and the others are not
  (de Ruiter et al., USENIX Security 2015). The patched banking device slide asks whether
  developers were really confident that behaviour that complex is secure, or necessary.
- The comparison slide, session languages against message formats. Bad news: they are even
  less likely to be rigorously specified, since many specs give EBNF and no state machine;
  a complete state machine specification is tricky because the input-enabled version
  becomes messy; and generating code from the specification is harder because state
  handling has to be interspersed with other functionality. Good news: state machines can
  be extracted from code, which finds flaws in program logic but not malicious backdoors;
  and bugs in a state machine cause security problems "but no weird machines?" — the
  question mark is the deck's.
- The stated open question: "How common is this category of security flaws?"

## Generalizes

Nothing here that the paper does not, and `session-languages.md` already carries it. The
input-enabledness argument, the taxonomy of where a state machine lives, the flaw classes,
L*/LearnLib with its two caveats, and the
diff-against-spec-and-against-other-implementations payoff are all in the tree in more
operational form.

## Specific

The EMV page count, the four TLS implementations by name, and the particular RFC paragraph
quoted.

## Audit actions

None that the corpus lacks. Two calibrations the deck states more bluntly than the tree
currently does are worth preserving if a phase-3 editor wants them:

- Session-machine bugs let an attacker skip or reorder a step; the authors themselves are
  unsure whether they yield weird machines, and put a question mark on it. Do not report a
  session flaw as accidental programmability without the three ingredients from
  `weird-machines.md`.
- How common this flaw class is was an open question to the people who found the most of
  them. An audit should not assert a base rate for it.

## Rules

Rule 2 at the session level, which is Step 4's whole subject.

## Limits

- A companion deck with no result the paper lacks. Every figure above is a pointer to
  someone else's published work.
- The case studies are smartcards, a USB banking token, SSH and TLS — client and endpoint
  implementations of session-heavy protocols. Nothing here supports a claim about file
  formats or stateless request handling.
- Learning EMV cards found no bugs. The deck reports the variety between cards as the
  finding, which is a differential observation, not a vulnerability count.
- The inferred machines are approximations bounded by the input alphabet, and the deck
  says so on the slide that introduces the technique.

## Existing coverage

Fully covered. `session-languages.md` cites the paper for the session language as a finite
automaton whose equivalence to a specification is decidable, input-enabledness, the five
places a state machine lives in code, the flaw classes and the e.dentifier2 skipped-button
case, the finding that session flaws let an attacker skip a step rather than program a
machine, and L*/LearnLib protocol state fuzzing with its Peach and SNOOZE model-based
counterparts. Its "Extracting the machine" section has the two caveats and the
diff-afterwards payoff, and notes that learned TLS machines have ranged from small and
readable to sprawling with complexity itself as a reportable finding. `differentials.md`
also cites the paper, for disagreement as identity. `SKILL.md` Step 4 names the dispatch
table reinstalled per phase, which is the openssh exhibit. `grammar-inference.md` routes
automaton learning here.

**Verdict: does not clear the bar.** Nothing on these slides changes an audit action that
the paper has not already changed.
