# walker-persuasive-language-2018

## What it is
Mike Walker's LangSec 2018 keynote, delivered as a speech and preserved as plain text. It
is about persuasion, not about parsing: four years as the DARPA program manager who
conceived and ran Cyber Grand Challenge, recounted as a sequence of communication failures
and what they taught him about talking to people who hold power. The argument is that
LangSec's goal is not safe stacks but a world that adopts them, that adoption is a
persuasion problem the field is bad at, and that the field's own jargon is the main
obstacle. There is no technical contribution, no method, no data, and no result. Assessed
against the ingestion bar, it changes essentially nothing an auditor does; the one
transferable item is a sentence about report wording, recorded below so phase 3 can decide
whether it is worth a line.

## Claims and figures
No measurements. The substantive observations, none of them empirical:

- **The expert's inference chain has become invisible to the expert.** Walker printed a
  screenshot of an unauthenticated internet-facing SCADA system controlling a pig farm and
  put it on his office door. Security people put their heads in their hands; everyone else
  shrugged, and one senior official said "That doesn't worry me at all! Why would anyone
  want to do that?" He identifies three leaps the expert made without noticing: the scale
  of the net, so one such service implies an uncountable number; the accessibility of
  scripting, so exploiting all of them is a night's work; and that no specific malice is
  required, because scale multiplied by random action is disaster.
- **The two sides hold different threat models, and the difference is intent.** Policy
  thinking is dominated by planned, intentional malice — actors, motivations, deterrence —
  while the technical concern is the collective risk of randomized disaster. A finding
  framed as "an attacker would" therefore invites "who, and what deters them," and the
  conversation deadlocks. His summary of the deadlock: a senior technical person says
  "something terrible is going to happen and they won't listen to us until it does," and a
  senior policy person says "these cyber disasters cannot happen, because if it was that
  easy someone would have done it already."
- **The V2V example.** Vehicle-to-vehicle safety messaging signed with X.509 certificates
  reads to this audience as a peer-to-peer mesh parsing nested binary ASN.1, and therefore
  as a worm substrate; it reads to the other side as thousands of collisions prevented by
  a proven industry standard. Walker's point is that the second reading is about lives
  being lost now and the first is theoretical, so leading with the technical weakness
  loses.
- **Jargon substitution.** DARPA's Heilmeier Catechism opens with "articulate your
  objectives using absolutely no jargon." Walker reports abandoning "weird machine" in
  favor of **"programs introduced inside programs"** because the former lost his audience,
  and choosing "exploit is proof of vulnerability" — credited to Meredith Patterson — for
  the founding rules of Cyber Grand Challenge, on the reasoning that banning exploits
  reads as banning attacks while banning proofs reads as an attack on science.
- **Single-use language summons single-use myths.** "Fully weaponized nation-state
  zero-day exploit" describes ordinary QA work in the rhetoric of war and produced
  regulation aimed at a thing that does not exist; all tools are dual use. His worked
  counter-example is telling the story of ending a Sasser outbreak across a class A
  network by scanning it and throwing the worm's own exploit to install the patch, which
  interlocutors first heard as "so you attacked your own network" and then, on being told
  it was a defense, reread the proposed ban.
- **The missing safety triangle.** Fire codes and car crash ratings both work because
  producers, consumers and independent assessors are three separate parties. Software has
  no independent assessor: assessment sits with producers (conflict of interest) or
  consumers (cannot collectivize resources). He names Sarah and Peiter Zatko's Cyber
  Independent Testing Lab as the candidate, and automated exploitation as "illumination" —
  uniform, repeatable adversarial pressure whose results are evidence.
- **The Cyber Grand Challenge exchange he treats as the demonstration:** Galactica ran
  ASCII-encoded shellcode on Deep Red's stack; Deep Red binary-patched the service to have
  a non-exploitable stack; Galactica wrote a ROP exploit encoded in binary; Deep Red wrote
  a network filter dropping part of the payload. Twenty minutes, no humans. He notes each
  of the seven entrants was a deeply flawed early prototype and there was no emergent
  monoculture, not even in bug hunting.

## Generalizes
One thing, and it is about the report rather than the audit. An audit report is read by
people who do not share the auditor's inference chain, and the corpus's own vocabulary is
exactly the jargon Walker is describing. Where a finding's consequence depends on steps
the auditor no longer notices making — that one instance implies a population, that
exploitation scales for free, that no motive is needed — those steps have to be written
out rather than implied, and the term of art has to be replaced by the thing it denotes.
"Programs introduced inside programs" is a usable plain-language gloss for a weird-machine
finding when the reader is not a LangSec reader.

The threat-model observation has a weak corollary for `reporting.md`'s consequence field:
"an attacker gets X" invites the reader to ask who that attacker is, whereas a statement
of what the code will do when it meets the byte string does not. This is already most of
what `reporting.md` asks for when it says to anchor every finding to a concrete input; the
keynote supplies a reason rather than a new requirement.

## Specific
Everything else. The Cyber Grand Challenge history, the DARPA program-manager role, the
Heilmeier Catechism, Wassenaar and the intrusion-software language, the Sasser story, the
Smithsonian exhibit, the Aitel and Pogue quotations, the safety-triangle analogy, the
proposed V2V reference-parser demonstration, and the closing PATRIOT Act analogy are
advocacy and history. None of it is a property of any format, code path, or protocol.

## Audit actions
- When writing up a weird-machine finding for a reader outside the field, gloss it: a
  program introduced inside a program, made of fragments of the input. Keep the corpus
  term for the corpus's readers.
- State the consequence as what the code does on a given input, and spell out the scale
  step explicitly rather than leaving it to the reader. That is the whole of what this
  keynote supports.

Nothing else here is an audit action. There is no check, no grep, no measurement, and no
calibration in the text.

## Rules
None directly. Rule 1 appears once in passing, in the observation that a peer-to-peer mesh
parsing nested binary certificates is a self-replication substrate, and that is the
corpus's existing position rather than an addition to it.

## Limits
A speech, reconstructed as prose. Every claim in it is anecdote or assertion: no
measurements, no population, no methodology, no citation of anything beyond named
individuals and public events. The Cyber Grand Challenge account is the program manager's
own, and the "no monoculture, each entry a deeply flawed early prototype" concession is
the only self-critical datum in it. The persuasion advice is drawn from one person's four
years in one government and is offered as such. Nothing in it supports a claim about
software, about formats, or about what any code accepts.

## Existing coverage
`reporting.md` already holds the report structure, the finding template with its
Consequence field ("what an attacker gets, computes, or makes two parties disagree
about"), and the calibration rules — including "anchor every finding to a concrete input"
and "prefer one structural finding to five instances of it," which are the same instinct
as Walker's scale point arriving from the other direction. It says nothing about the
reader's background or about vocabulary. `weird-machines.md` supplies report wording for
that finding category, framed for a reader who already accepts the concept ("report the
emergent machine itself, because patching one of its instructions leaves the machine"),
and has no plain-language gloss. `filters-and-detectors.md` carries the base-rate
discipline that would be the technical answer to the "if it was that easy someone would
have done it" objection. Grepping `references/` for Walker, DARPA, Cyber Grand Challenge,
CITL, V2V or persuasion returns nothing, and none of those needs an entry.
