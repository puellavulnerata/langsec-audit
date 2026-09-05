# crain-ssp21-2018

## What it is

Slide deck by Adam Crain (Automatak) and Prashant Anantharaman (Dartmouth), LangSec / IEEE
SPW 2018, presenting SSP-21, a security protocol for SCADA developed under California's
CES-21 program (a CRADA between the CPUC, LLNL and SDG&E, PG&E and SCE). It follows Crain
and Sistrunk's 2014 DNP3 fuzzing work, which produced more than thirty CVEs, and Crain and
Bratus's "Bolt-On Security Extensions for Industrial Control System Protocols: A Case
Study of DNP3 SAv5" (IEEE Security & Privacy 13(3), 2015). SSP-21 wraps existing SCADA
protocols rather than replacing them. The deck covers three things: why neither ASN.1 nor
TLS was used, the message language and the design constraints imposed on it, and an AFL
evaluation of the generated parsers. There is no accompanying paper; much of the program's
material is handled as Protected Critical Infrastructure Information, and public release
of the specification was still in legal review at the time of the talk.

## Claims and figures

- **Why not ASN.1.** The deck's position is that ASN.1 was meant to solve exactly this
  problem and falls short: heap overflows, denial of service and buffer over-reads keep
  recurring, and it shows a CVE listing including ASN.1 parsing issues in Crypto++ and
  OpenSSL.
- **Why not TLS.** Four reasons: the option surface makes misconfiguration easy and adds
  attack surface; X.509 PKI is "a hotbed for security issues" and carries metadata
  irrelevant to ICS; and TLS 1.3 removed authentication-only cipher suites and mandates
  perfect forward secrecy, which forecloses the passive monitoring ICS operators want.
  Quotes Kaminsky: "Bugs are not randomly distributed; certain flaming hoops are reliably
  problematic."
- **Layering.** SSP-21 splits into a frame layer over a stream and a crypto layer over
  messages. Three placements are shown against DNP3: crypto above the DNP3 application
  layer, which is most efficient but does not work in a heterogeneous environment; crypto
  between the DNP3 transport and link layers, which works multi-drop and allows phased
  migration; and a bump-in-the-wire proxy carrying the SSP-21 frame. The deck recommends
  the middle one on migration grounds, not efficiency.
- **Message language.** Given in a DSL. Every message's first field is a constant function
  enumeration. `BeginHandshakeRequest` carries function, `version : U16`, handshake mode,
  `crypto_spec`, `constraints`, `ephemeral_data`, `mode_data`. Three handshake modes —
  shared secret, pre-shared public key, certificates — and `mode_data` is interpreted
  according to the mode. The `crypto_spec` states the algorithms, annotated in the deck
  "no negotiation!". `Constraints` carries limits on time and nonce.
- **Session messages.** `SessionData` = function, `metadata : AuthMetadata`, `user_data`,
  `auth_tag`, where the tag is a truncated MAC or an AEAD tag and the user data is
  cleartext or encrypted. `AuthMetadata` = `nonce : U16` and `valid_until_ms : U32`,
  always cleartext but covered by the authentication tag; the TTL is relative to session
  start.
- **Certificates are in the same grammar.** `CertificateEnvelope` = `certificate_data`,
  `algorithm`, `signature`. `CertificateBody` = `serial_number : U64`, `valid_after :
  U64`, `valid_before : U64`, `signing_level : U8(max = 6)`, `public_key_type`,
  `public_key`, `extensions : SeqOf[ExtensionEnvelope](max = 5)`. With Ed25519 — 32-byte
  keys, 64-byte signatures, no extensions — a certificate is **133 bytes**.
- **The design checklist**, given on the slide titled "Langsexy properties of messages":
  bounded-size types so there is no heap allocation, meaning machine integers no wider
  than U64, a grammar-level limit on certificate chain depth, and no recursive types; **no
  choice or polymorphism**, which the deck says "always leads to loss of type safety and
  dynamic casting"; **no optional fields**, tied to null-pointer dereference; and **no
  string types yet**, with the admission that this may have to be relaxed as the
  certificate format is finalised.
- **Tooling.** The DSL feeds a code generator that emits C++ headers and implementations.
- **Evaluation.** An AFL harness reads stdin, passes the input to each message parser,
  prints the message if parsing succeeds, and can emit a valid seed per message; it is
  compiled with instrumentation and run until no new paths appear, with coverage checked
  using afl-cov over gcov. The reported result is **no new paths after only about 20
  minutes**, with "excellent coverage of parsing primitives and composition".
- **Status.** Phases one through seven complete: specification and reference
  implementation with pre-shared public keys, lab testing of a serial bump-in-the-wire,
  certificate support in both specification and implementation, and laboratory integration
  with quantum key distribution. DOE Cybersecurity for Energy Delivery Systems funding for
  evaluation of the protocol and an "Industrial Key Infrastructure".
- **Claimed significance.** The deck argues that a machine-readable specification format
  without ASN.1's ambiguity, given "imminent widespread adoption in the energy sector",
  could expunge a large number of input-handling vulnerabilities in the underlying SCADA
  protocols.

## Generalizes

The design checklist is a set of format-level prohibitions with a deployed instance behind
each, and each is tied to a named implementation failure mode: no recursive types and no
unbounded sequences so nothing is heap-allocated; no polymorphic choice so nothing is
downcast; no optional fields so nothing is null; all size limits written as grammar
annotations rather than as checks in code. Stated that way it transfers to any format a
project controls, and it is more specific than "weaken the format".

**Fixing the algorithm suite instead of negotiating it** removes a class of session state,
and with it both the downgrade surface and the failure where a later check consults a
default where it should consult the negotiated value. Whether the trade is available
depends on how homogeneous the deployment is, which is the question to ask rather than
assuming the answer.

**Path saturation as a coverage signal.** On a parser generated from a bounded grammar, a
coverage-guided fuzzer should exhaust new-path discovery quickly, because there is not
much control flow to find. A fuzzer that keeps discovering new paths for hours against a
parser whose grammar is small is telling you the implementation's accepted language is
larger than the grammar.

**Wrapping beats replacing, and migration beats efficiency.** The three-placement slide is
a transferable recommendation shape: the most efficient layering was the one that fails in
a mixed-vintage deployment, and the deck picks against it on that basis.

## Specific

The message definitions, the 133-byte Ed25519 certificate, the six-level signing depth and
the five-extension cap are SSP-21's own numbers and are not general targets. The TLS
objections are partly sector-specific: authentication-only cipher suites and passive
monitoring are ICS requirements, and "TLS 1.3 forecloses passive monitoring" should not be
carried into other domains as a criticism of TLS. The "no strings yet" position is a stage
of the project, and the deck says it may not survive contact with the final certificate
format.

## Audit actions

- For a format the project controls, check the deck's prohibitions by name: are there
  recursive types; is there a tagged choice that forces a downcast on the receiving side;
  are there optional fields; are there unbounded strings or byte sequences; and are depth
  and repetition limits written in the grammar or only in the code. `format-design.md`
  already recommends bounding nesting and repetition in the grammar; SSP-21's `U8(max =
  6)` and `SeqOf[...](max = 5)` are what that looks like in a definition file.
- Where a protocol negotiates cryptographic algorithms, versions or extensions, ask what
  the negotiation buys in this deployment. Where the deployment is controlled and
  homogeneous, a fixed suite removes session state and a downgrade path together, and the
  recommendation is worth making explicitly rather than treating negotiation as
  inevitable.
- When a project offers fuzzing as evidence for a generated parser, ask two things: how
  long until new-path discovery stopped, and what tool measured coverage. Short saturation
  with high coverage is weak but real support for "the implementation's language matches
  the grammar"; continued discovery is evidence against it.
- Where a protocol carries cleartext metadata under an authentication tag, establish that
  nothing acts on that metadata before the tag verifies. SSP-21's nonce and TTL are
  exactly the fields a receiver is tempted to check first, and doing so is a Rule 2
  violation whether or not the arithmetic is right.
- Where a security layer is being retrofitted onto a legacy protocol, ask which layer
  boundary it is being inserted at and what the choice costs in heterogeneous deployments
  — the answer determines whether both peers can be upgraded independently.

## Rules

**Rule 1** principally. Every design decision in the deck is a weakening move: bounded
integer types, no recursion, no choice, no optional fields, no strings, no negotiation,
size limits in the grammar. **Rule 2** secondarily, through generated recognizers with a
clean split between parsing and processing, and through the cleartext-metadata-under-a-tag
question. **Rule 3** through the DSL as a single source of truth: one machine-readable
definition generating the implementation removes the hand-written second parser that
produces differentials.

## Limits

- A slide deck with no accompanying paper. The specification text is not in the deck, the
  program's detailed material is handled as PCII and not public, and public release was
  described as in legal review.
- The AFL result has no baseline, no comparison against a hand-written parser for the same
  messages, no crash or hang count, no statement of the seed corpus, and no number of
  runs. It supports "these generated parsers are small and saturate quickly" and nothing
  stronger. Path saturation is also not coverage of the *input language*: it says the code
  has few paths, not that the accepted set matches the grammar.
- No security analysis of the handshake is presented or cited — no proof, no formal
  verification, no independent review. The QKD integration is reported as lab work.
- The design checklist is asserted, not evaluated. "No optional fields" is justified by a
  rhetorical question about null dereference; the claim that choice types "always" cost
  type safety is an assertion about C++ practice.
- No performance figures anywhere, which matters because the deck's chosen layering is
  explicitly the less efficient one.
- The adoption claim is a 2018 projection by the protocol's own authors.
- The ASN.1 criticism is a CVE listing, not an analysis; `asn1-format.md` has the causal
  account and this deck adds nothing to it.

## Existing coverage

- `format-design.md` "What to recommend" already carries bounding nesting and repetition
  in the grammar rather than the code, fixing one canonical encoding, turning extension
  mechanisms into registries of fixed-length enumerated values, and tagging alternatives
  with a fixed-width discriminator read before any length. SSP-21 is the deployed instance
  and adds three items that file does not have as separate rules: no optional fields, no
  recursive types, and no unbounded strings.
- `grammar-classification.md` "Weakening a format" carries "One version per stream,
  negotiated out of band"; SSP-21's no-negotiation position is the strong form of that.
- `session-languages.md` "Negotiated parameters are session state" describes precisely the
  problem SSP-21 designs away, and is where the trade should be discussed.
- `asn1-format.md` covers ASN.1's causal chain from specification form to hand-written
  parsers to divergent parse trees; the deck's ASN.1 complaint is a weaker version of it.
- `parser-combinators.md` "Data-definition languages: the grammar as a separate artifact"
  covers Parsley, DaeDaLus, Nail, PADS, DFDL and Kaitai. SSP-21's DSL is another instance
  of the same idea — narrow, purpose-built, generating C++ — and the file's three
  transferable points apply to it.
- `weird-machines.md` and `parser-combinators.md` both already cite Crain through "The
  State of Hammer: Ready for ICS" (SPW 2016), including DNP3's object group and variation
  as the standard Interpreter-pattern instance and the per-block-size link-layer
  construction, so the corpus already carries the DNP3 background this deck refers back
  to.
- `grammar-inference.md` "Which direction the approximation runs" is where the fuzzing
  claim belongs: a fuzzing run under-approximates, so path saturation supports a statement
  about the code's paths and cannot support an absence claim about the accepted language.
