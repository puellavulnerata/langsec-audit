# ramananandro-legacy-to-verified-2025

## What it is

Tahina Ramananandro (RiSE, Microsoft Research), *From Legacy to Verified Parsers with AI*,
invited talk, LangSec / IEEE SPW 2025. Slides only. Credited collaborators include Mingwei
Zheng (Purdue) — the first author of [[zheng-parval-2025]] — plus Sarah Fakhoury, Nikhil
Swamy, Shuvendu Lahiri and Markus Kuppe. The talk lays out a three-layer stack for
replacing a hand-written parser in an existing codebase with a formally verified one, and
is organised around which layer is still manual. Layer 1 is EverParse: a human writes a
binary format specification in the 3D language, it is translated to F\*, verified, and
compiled to C. Layer 2 is 3DGen (Fakhoury et al., ICSE 2025): AI agents write the 3D
specification instead, from documentation and legacy code, constrained by compiler,
test-generator and proof-checker feedback. Layer 3 is AutoParse, work in progress: AI
agents refactor the codebase to isolate the parsing function, infer and test a
specification for it, and swap the verified parser in. The closing argument generalizes the
pattern — point AI at a restrictively typed DSL that symbolic tools can check, so the
guarantee comes from the DSL rather than from trusting the model.

## Claims and figures

- **EverParse's theorem list.** The generated C parser is memory safe, arithmetically safe,
  functionally correct, and **double-fetch free**. Citations given are Ramananandro et al.,
  *EverParse: Verified Secure Zero-Copy Parsers for Authenticated Message Formats*, USENIX
  Security 2019, and Swamy et al., *Hardening Attack Surfaces with Formally Proven Binary
  Format Parsers*, PLDI 2022.
- **Deployment.** EverParse has been in Windows and Azure since 2019. Every network packet
  passing through Hyper-V is validated by EverParse-generated verified code, in Windows 10,
  Windows 11 and Azure Cloud.
- **Size.** 6K lines of 3D specification produce 30K lines of C.
- **The cost of the specification, stated plainly.** Approximately **one person-year** for
  the Hyper-V network virtualization format specification. The slide enumerates why:
  reading documentation and code, writing tests, aiming for security while minimizing
  regressions, plus the 3D learning curve. This is the number the whole talk exists to
  attack.
- **3DGen's acceptance criterion.** The generated verified parser is accepted when
  `Verified_Parser.c` is **test equivalent to the legacy parser** — symbolic test packets
  are generated from the candidate specification and the labels the two parsers assign are
  compared. Evaluated on 20 network protocol RFCs.
- **AutoParse's three steps** are the same three as PARVAL's front half: refactor the
  dispersed parsing logic into an isolated parsing function; infer a specification for that
  function and test it; replace the isolated parser with verified code. Step 1's agent is
  driven by syntax feedback and test feedback with end-to-end testing as the check that the
  refactored codebase still behaves.
- **What the approach does not buy, on the authors' own slide.** Plus: an abstraction that
  is easier to analyze, additional guarantees, augmented test suites. Minus: "Still
  reviewing specifications" and "Loss of trust assumed in the writing process." And the
  sharper admission: "Ground truth cannot be inferred from an imperfect/incomplete system
  or documentation — Users must remain in the loop to review specification correctness."
- **Open questions the talk poses** rather than answers: how to surface a specification in
  an easy-to-review form, what part of a specification a differential binary input test is
  actually exercising, and how to ensure systematic coverage of a natural-language
  specification document.
- **Related RiSE verified-parsing artifacts named:** TLS 1.3 (USENIX Security 2019), QUIC
  (S&P 2021), ASN.1 DER (CPP 2023), CBOR/CDDL/COSE (2025), and RE#, regex parsing with
  derivatives (POPL 2025).

## Generalizes

**The cost of writing the grammar down has a number now.** The corpus recommends
generating a recognizer from a grammar in several places and requires that every
recommendation carry its honest cost, but has no figure for the largest part of that cost —
producing the specification. One person-year for one network virtualization format, by the
team that built the tooling, is that figure, and it is a defensible thing to quote when a
maintainer asks what the recommendation costs.

**Verified parsers are deployed, at scale, on a hostile path.** Every Hyper-V packet in
Windows 10, 11 and Azure since 2019. When a report recommends a generated or verified
recognizer, the objection it meets is that nobody ships them. This is the counterexample,
and it is worth one sentence.

**"Test equivalent to the legacy parser" is the wrong equivalence to want, and an auditor
should say so.** A verified replacement's value is that it accepts a smaller, defined
language; validating it by testing that it agrees with the parser it replaces pulls in the
opposite direction, toward reproducing the legacy accept-set including its superset. The
talk presents test equivalence as the acceptance criterion without treating the tension.
Where a project is doing this — and the pattern is common well outside verified parsing,
any rewrite validated by differential testing against the incumbent has it — the audit
question is which direction each observed difference was resolved in, and whether any
difference was resolved by *widening* the new parser.

**Double-fetch freedom is a nameable property of a recognizer.** `c-idioms.md` already
treats parse-twice hazards as a thing to check; EverParse's theorem list shows it is a
property a parser can be built to have by construction rather than audited for one call
site at a time. Useful when characterizing what a verification claim covers.

**The isolate-then-replace pipeline is the same shape as PARVAL's**, and the same
diagnostic applies: a parser that cannot be refactored into a function of its input buffer
is a parser whose message language depends on session state.

## Specific

3D, F\*, EverParse and the Microsoft toolchain. Hyper-V network virtualization. The 20-RFC
3DGen evaluation, whose results the extracted text does not carry. The AutoParse
architecture, which is unreleased work in progress with no results. The EASL framing — a
naming device for "target a DSL a symbolic tool can check," which the corpus can already
say.

## Audit actions

- When a project proposes replacing a hand-written parser with a generated or verified one,
  quote the cost honestly: the specification is the work, and one person-year for one
  binary network format is the published figure from the team with the best tooling.
- When a verified or rewritten parser is validated by differential testing against the
  parser it replaces, ask how each difference was resolved. A difference resolved by making
  the new parser accept more is the legacy accept-set surviving the rewrite, and it is a
  finding.
- Ask what the verification claim's theorem list actually contains. Memory safety,
  arithmetic safety, functional correctness against the specification, and double-fetch
  freedom are four distinct claims; a project asserting "verified" has some subset.
- Where a specification was produced from documentation and legacy code by any automated
  means, treat it as reviewed-by-nobody until a human has reviewed it. The talk's own
  position: ground truth cannot be inferred from an imperfect system or imperfect
  documentation.

## Rules

Rule 2 by construction — the EverParse pipeline's whole shape is accept-or-reject on the
whole message before anything downstream sees a field. Rule 3 in the acceptance criterion:
test equivalence between the legacy parser and its verified replacement is a differential
test, with the two parsers being two versions of the same component rather than two peers.
Rule 1 only indirectly, through 3D's restricted expressiveness bounding what the generated
recognizer can be.

## Limits

- Slides for an invited talk. No new results; the results belong to the cited USENIX, PLDI
  and ICSE papers, and AutoParse has none yet.
- The one-person-year figure is a single data point, for one format, produced by the tool's
  own authors, and includes their learning curve for 3D. It is not a rate.
- "Test equivalent to the legacy parser" is testing, not proof, and the talk gives no
  coverage measure for the symbolic test generation behind it.
- The 3DGen evaluation on 20 RFCs is referenced by a slide whose contents the extracted
  text does not preserve; no numbers from it can be cited from this deck.
- Every EverParse guarantee is a guarantee about the generated parser relative to the 3D
  specification. Whether the specification says what the format says is unverified, is
  where the person-year goes, and is the thing the AI layers are attacking.
- Restricted to binary formats expressible in 3D and to a C target.

## Existing coverage

- `parser-combinators.md`, "'Verified' is a scoped claim; find the scope," already has the
  audit questions — which artifact is deployed, what the equivalence rests on, what the
  specification excluded — and "Recommending a rewrite" already argues for scoping a rewrite
  to the parser and stating what it does not fix. The theorem list and the person-year
  figure are the increment; the tension in accepting a rewrite on test-equivalence with the
  incumbent is not stated anywhere.
- `c-idioms.md`, "Parse-twice hazards," is the hand-audited form of double-fetch freedom.
- `shotgun-parsers.md` "Refactoring recipes" step 5 recommends generating the recognizer
  from a grammar and step 1 is the extract-the-recognizer move that AutoParse automates.
- `grammar-inference.md`, "Transcribing the specification," carries the cost framing for
  mechanizing a prose standard (months of expert time, needs an owner) and is where a
  person-year figure sits naturally.
- `reporting.md` already requires recording which property a verification claim covers and
  over what abstraction.
- Nothing in the tree names EverParse, 3D, F\*, or any of the RiSE verified format parsers,
  and `asn1-format.md` and `cbor-format.md` do not mention that verified reference parsers
  for those formats exist.
