# dodds-languages-at-galois-2018

## What it is
A sixteen-slide LangSec 2018 talk by Joey Dodds of Galois, mostly diagrams, describing how
verification was applied to one system Galois built: a certificate-issuing service in
which users talk to a set of aggregators across a trust boundary and the aggregators talk
to a core. There is no experiment and no measurement. The content is a decomposition of
what "we verified it" can mean, and a report of which pieces of that decomposition Galois
actually got for which parts of the system.

## Claims and figures
- The system's architecture is drawn as users outside a trust boundary, several
  aggregators, and a core inside it. Asked how many languages this system has, the slide
  answers "5", immediately annotated "*It's way more than 5."
- Layered verification is stated as three obligations, in this order: code meets a
  low-level specification; the low-level specification meets a higher-level specification;
  the high-level specification has meaningful properties.
- The TLS instance of those three: a proof that the C code for the transition function
  equals theirs; a proof that their transition function equals one written from the RFCs;
  and, as the meaningful property, that the handshake always completes.
- For the system's *internal* messages the only stated result is a round-trip property,
  proved in Lean over executable serialization and parsing functions: `∀ msg. parse
  (serialize msg) = msg`.
- For the system as a whole, a linear temporal logic was defined in Lean and used to prove
  a liveness property: if a user sends a message to the system now, eventually they get a
  certificate back. The slide's entire commentary on that proof is "This was crazy hard."

## Generalizes
The three-layer decomposition is the useful artifact and it is domain-independent. Any
claim of the form "the parser is verified" occupies one of three positions, and the
positions have different value: an equivalence between deployed code and a model, an
equivalence between that model and something derived from the specification, or a property
of the specification itself. A claim at layer one says nothing about whether the model
matches the RFC; a claim at layer three says nothing about what runs. Asking which layer a
verification claim sits at, and what covers the other two, is a question you can put to
any verified component.

Two more things transfer. First, the round-trip property `parse (serialize msg) = msg` is
what gets proved about internal message formats when nobody wants to write a grammar — it
is a statement about the pair, not about the accepted language, and it is silent on what
`parse` does to bytes `serialize` never produces. Since these were internal messages
crossing a trust boundary between aggregators and a core, that silence is the whole attack
surface. Second, the practitioner's estimate that a system of this size has "way more than
5" input languages is a data point for Step 1's insistence on enumerating parse sites
rather than naming "the parser".

## Specific
The particular system, the choice of Lean, and the fact that the liveness property was the
expensive one are Galois's circumstances, not a general finding. The TLS example is a
recollection of separate work and the deck gives none of its scope: which handshake, which
version, which parts of the record layer.

## Audit actions
- When told a component is verified, ask which of the three layers the claim covers and
  what stands in for the other two. Record the answer in the report in those terms.
- Ask specifically whether anything connects the proved model to the artifact that ships,
  and whether that connection is itself a proof, a reviewed translation, or an intention.
- Where the only proof about a message format is a round-trip identity, report that the
  format's accepted language is unconstrained by it: `parse (serialize msg) = msg` places
  no obligation on `parse` for any string outside the image of `serialize`, which is every
  string an attacker will send.
- Treat "the messages are internal" as a scoping statement to be checked rather than a
  reason to stop. In this architecture the internal messages cross from the aggregators to
  the core, and the round-trip property is all that was claimed for them.

## Rules
Rule 2, indirectly: a round-trip proof is not a recognizer, and a component holding one
still needs the accept-or-reject decision located. Rule 3 more directly, at the second
layer — the equivalence between a hand-written transition function and one written from
the RFCs is exactly the components-agree question, made into a proof obligation.

## Limits
Nothing here is measured. There are no line counts, no proof-effort figures beyond "crazy
hard", no defect counts, and no statement of what the TLS proofs excluded. The deck does
not claim the certificate system was fully verified — it lists what was proved about which
part, and the parts are unequal: three layers for TLS, a round-trip property for internal
messages, one liveness property for the whole. It supports no claim about how such proofs
scale or what they cost.

## Existing coverage
`parser-combinators.md` already carries the "'Verified' is a scoped claim; find the scope"
section with four questions — which artifact is deployed, what the equivalence rests on,
what the specification excluded, and syntax proofs saying nothing about the object graph —
and `weird-machines.md` has "Verification is not immunity" on the gap between a proof and
the program. Dodds's three layers are a cleaner frame for the first of those questions
than what is there now, and the round-trip caveat is not stated anywhere:
`differentials.md` recommends round-trip idempotence as a *test for disagreement*, which
is a different use of the same identity and does not warn against mistaking it for a
recognition claim. The "way more than 5 languages" point is already the substance of
`SKILL.md` Step 1's "expect parsers all the way down".
