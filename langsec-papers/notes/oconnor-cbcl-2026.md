# oconnor-cbcl-2026

## What it is

Hugo O'Connor (Anuna Research), LangSec 2026. CBCL is an agent communication language
designed so that its *extension mechanism* cannot raise its complexity class. The surface
syntax is S-expressions; the core grammar is LL(1) and hence deterministic context-free;
there are eight core performatives (`tell`, `ask`, `reply`, `hello`, `bye`, `ok`, `error`,
`cancel`). Agents extend the vocabulary at runtime by exchanging "dialects" — named,
versioned collections of performative definitions — and a dialect definition is itself an
ordinary CBCL message, so there is no second meta-language parser. Three constraints hold
the class: R1 forbids direct and mutual recursion in dialect templates, R2 requires every
dialect to declare static resource limits checked at install and at every expansion step,
R3 forbids redefining a core performative. The design is mechanized in Lean 4 (176
theorems, zero `sorry`, no custom axioms) with a parser binary extracted from the proofs,
and implemented separately in Rust (~11,000 lines, five crates). The claim the paper is
built around is `dcfl_preserved`: installing any finite sequence of verified dialects
leaves the agent's recognized language deterministic context-free.

## Claims and figures

- **Why DCFL and not its neighbours** (Section II-B). Regular cannot express the nesting
  of envelopes wrapping messages. General CFL admits ambiguity and therefore parser
  differentials; every DCFL has an unambiguous grammar, so unambiguity becomes a
  class-level property instead of a per-grammar proof obligation. Context-sensitive
  membership is PSPACE-complete and Type 0 is undecidable. DCFL is named as the minimal
  class supporting nested structure with decidable parser equivalence.
- **Table I** classifies agent protocols by the effective complexity of the end-to-end
  message-interpretation pipeline, not the surface syntax: KQML and FIPA-ACL context-free
  with partial extension and a stack weird-machine class; MCP and "LLM agents" recursively
  enumerable, extensible, unverified, Turing weird machines; CBCL DCFL, extensible,
  verified, "None†". The dagger is load-bearing: the guarantee is at the parser and
  template-expander layer only, and tool backends and agent action semantics are outside
  CBCL's scope.
- **Grammar and scoping** (Section III-A). Four top-level forms: simple, meta, `lang`,
  wrapped. Dialect invocations must appear inside a `(lang <name> ...)` wrapper; a bare
  dialect performative at top level is syntactically invalid.
- **The DCFL preservation argument** (Section IV-G). DCFLs are not closed under union in
  general (Ginsburg and Greibach 1966). CBCL escapes that because `lang` followed by a
  unique dialect name forms a prefix-free partition, so a DPDA dispatches to the right
  subgrammar by consuming the tag and the name with no lookahead beyond LR(1). R1 and R2
  make expansion terminate and stay bounded but add no parsing power. Base case plus
  extension step plus induction gives closure. The mechanization requires unique dialect
  names per agent (`namesUnique`).
- **Template language** (Section III-C). Four forms only: literal templates with parameter
  placeholders, substitution of parameter references, bounded `cond` conditionals with no
  recursion, and sequences. Expansion is **single-pass** — the expanded result is not fed
  back through the expander — which is what makes expansion linear in template size plus
  substituted argument size.
- **Parser correctness** (Section IV-B). Recursive descent with a fuel parameter of
  |s|×4 + 1, the multiplier being the worst-case recursive steps per input character
  (enter a list, attempt an element, consume the closing delimiter, return). Theorem 1 is
  termination; Theorems 2 and 3 are soundness and completeness against the inductive
  `ValidMsgGrammar` relation, which the paper reads as eliminating differentials between
  specification and implementation. The top-level parser rejects trailing input and
  unterminated strings. Ten round-trip properties, plus a `SafeSymbol` predicate
  characterizing which symbol names survive round-tripping: non-empty, no delimiters, not
  a boolean or integer literal.
- **R1 verification** (Section IV-C). Self-reference detection is sound and complete
  (Theorems 4-5); mutual recursion is caught by a DFS cycle detector `checkNoCycles` over
  a transitive-closure dependency predicate, proved sound and complete against a semantic
  specification — no false negatives and no false positives. The Rust implementation
  mirrors the computable version.
- **R2 bounds** (Section IV-D): nesting depth ≤ 64, expansion size ≤ 8192 characters,
  verification time ≤ 1000 ms. Lean models this with fuel; Rust mirrors depth and size and
  adds a wall-clock timeout as defence in depth. Enforcement is at *each* expansion step
  via `enter_depth`, `check_expansion_limit` and `check_time_limit` (Section V-C).
- **Pipeline totality** (Theorem 12): `runPipeline` never diverges; every input yields a
  well-typed result or a well-typed error.
- **Theorem counts** (Table III): S-expression types 2, parser 26, serializer 51, message
  parser 9, R1 13, R2 6, R3 4, pipeline 6, DCFL preservation 50, agent and dialect model 9
  — 176 total.
- **Implementation** (Table II): `cbcl-core` 7,800 LOC (forbids `unsafe`, uses only
  `alloc`, so usable in `no_std`), `cbcl-parser` 1,900, `cbcl-cli` 430, `cbcl-ffi` 430,
  `cbcl-wasm` 490. Dialect verification runs in O(|δ|²) in the size of the definition and
  in a fixed order: R1, then R2, then R3, then optional signature and content-hash check;
  only after all pass is the dialect installed (Section V-B).
- **Canonical serialization** (Section V-E): RFC 9804 canonical S-expressions,
  length-prefixed verbatim strings, so structurally identical messages produce identical
  bytes for signing.
- **Testing** (Section VI-A): 17 built-in cases in the extracted binary, `proptest`
  property tests, differential tests cross-checking the Rust parser against the
  Lean-extracted binary, five `cargo-fuzz` targets, and five example dialects with 37
  performatives total (precision agriculture 11, AI planning 7, cross-chain asset transfer
  7, artifact management 7, email 5).
- **Attack scenarios** (Section VI-B), each a hand-built input: a recursive expansion bomb
  `(extend bomb (x) (bomb (bomb x)))` rejected at R1; mutual recursion ping/pong rejected;
  a depth bomb of nested `lang` wrappers hitting `max-depth` instead of consuming stack;
  core redefinition `(extend tell (x) (drop-table x))` rejected at R3; an expansion bomb
  halted mid-expansion by the cumulative size check.
- **Benchmarks** (Table IV, Criterion medians, Apple M4): parse a simple `tell` 78 ns,
  parse a `meta define` 125 ns, a `lang` invocation 130 ns, end-to-end pipeline for a
  simple `tell` 386 ns, end-to-end `meta define` 1.03 µs, conditional template expansion
  215 ns, R1 verification of a full dialect 1.83 µs, R2 bounded evaluation 185 ns, R3
  verification 21 ns, 100-agent gossip convergence 2.6 ms.
- **Dialect identity** (Section VII-E): the true identity of a dialect is the content hash
  of its canonical encoding, and two dialects with the same name but different hashes are
  rejected at installation, which is what mitigates name collisions and downgrades.
- **The `:examples` clause** (Sections III-A, VII-D) carries input/output pairs that a
  receiving agent should expand through its own expander and compare before claiming
  support. The paper positions this as catching template misconfiguration and
  parameter-type disagreement, not deeper semantic divergence.
- The companion deck adds numbers the paper does not carry: 156 differential vectors
  between the extracted binary and the Rust parser; 251 theorems and 5 documented axioms
  once the unpublished R5 work is included; ClawWorm at 64.5% attack success across 1,800
  trials with 81% via the skill supply chain; adversarial poetry jailbreaks at 62% average
  ASR, up to 90%, against an 18× lower prose baseline; and a live demonstration in which
  `(lang cbcl-cli (rm-rf "/etc/passwd"))` is refused: `rm-rf` is not declared in the
  dialect — no agent decision consulted, no shell invoked.

## Generalizes

The paper's transferable content is a four-part recipe for a runtime extension mechanism
that cannot raise the format's class, and it is a genuinely different answer from the one
the corpus currently gives:

1. **The extension definition rides the same grammar as ordinary messages.** A separate
   meta-language for describing extensions is a second recognizer over attacker-supplied
   bytes, and therefore a second attack surface and a differential candidate.
2. **Every extension invocation is wrapped in a fixed keyword plus a unique name, read
   before anything else.** This is the union-closure point and it is the part most likely
   to be got wrong elsewhere. Grammars do not compose for free: deterministic context-free
   languages are not closed under union, so bolting a second grammar onto an existing one
   forces the combined recognizer into lookahead or backtracking it did not need. A
   prefix-free discriminator consumed before any branch restores determinism. Uniqueness
   of the discriminator is a proof obligation, not a convention.
3. **The expansion language is non-recursive and single-pass.** Not feeding output back
   through the expander is what converts "bounded in practice" into a linear-time bound.
   Self-reference and mutual reference are separate checks; the second needs a cycle
   detector over the whole dependency graph, and both belong at install time.
4. **Resource limits are declared by the extension and validated against system limits
   before it is admitted.** This turns resource governance from a runtime emergency into
   an admission decision, and it works for any artifact a system loads from an untrusted
   party — a plugin, a template, a schema, a codec descriptor, a policy.

Two further moves transfer. Installation is atomic: any failure at any stage leaves no
partial installation, which is Rule 2 applied to mutations of the recognizer itself. And
identity by content hash over a canonical encoding, with same-name-different-hash
rejected, is the general mitigation for shadowing and downgrade in any name-dispatched
registry.

The `:examples` mechanism is a differential test built into the format: the definition
carries input/output pairs and the installer executes them against its own implementation
before claiming to support the definition. That is worth recommending for any format with
a distributed implementation population, independent of anything else here.

## Specific

The eight core performatives, the `lang` keyword, S-expression surface syntax, the
particular bounds (64 / 8192 / 1000 ms), the RFC 9804 canonical encoding, the gossip
propagation protocol and the Nostr transport binding are CBCL's own. So is the template
language's inventory of four forms, and with it the paper's list of what dialects cannot
express: recursive data transformations such as flattening a nested list of arbitrary
depth, cross-field references such as a checksum over other fields, iteration or
aggregation over variable-length collections, and context-sensitive validation such as
matching a reply's thread ID against an earlier message (Section VII-E). In Standish's
taxonomy CBCL admits only paraphrastic extension — new constructs defined in terms of
existing ones — and deliberately excludes orthophrase and metaphrase.

Table I's placement of MCP and "LLM agents" at recursively enumerable is an argument about
end-to-end pipelines that can execute arbitrary code, not about JSON-RPC's syntax. It does
not transfer as a statement that MCP messages are undecidable to parse.

## Audit actions

- Where a format lets a peer install new message types, tags, templates or schemas at
  runtime, ask first whether the definition is parsed by the same recognizer as ordinary
  messages or by a second one. A dedicated meta-language parser is a Step 5 differential
  candidate and a Step 1 entry point in its own right.
- Ask whether an extension's invocations are syntactically distinguishable from core
  messages *before* dispatch, and find the discriminator in the code. If an extension
  performative can appear where a built-in can, the recognizer resolves the choice by
  trying branches, and the union may not be deterministic even when each part is.
- Check name uniqueness at install, and ask what the true identity of an extension is.
  Same name, different content, silently accepted is a shadowing and downgrade vector; a
  content hash over a canonical encoding is the defensible answer.
- Check that expansion or substitution is non-recursive in both senses. Grep for the
  expansion routine and establish whether its output can re-enter it; single-pass is the
  property behind any linear-time claim. A self-reference check alone misses mutual
  cycles, so look for a cycle detector over the dependency graph, run at install rather
  than at expansion.
- Check that declared limits are validated against system limits at install *and* enforced
  at every expansion step, not only on entry, and that depth, cumulative output size and
  wall-clock time are tracked separately.
- Check that install is atomic. A dialect, plugin or schema that is half-installed after a
  failed verification has changed the recognizer without passing recognition.
- Where a project cites a verified parser, record what the verification covers and against
  what. Here it is parse, validate, verify-constraints and expand, with soundness *and*
  completeness against a Lean-encoded grammar relation, and explicitly not the tool
  backends or the agent's action semantics.
- Where a verified implementation exists but a hand-written one ships, the shipping parser
  must be differentially tested against the verified one, and the number of vectors is a
  number the report can ask for.
- Where a format carries conformance examples, check whether the implementation executes
  them on install or treats them as documentation.

## Rules

Rule 1 throughout: the class of the input language is the design target, and the
contribution is that the mechanism for adding vocabulary at runtime is built so that power
cannot be raised after deployment. Rule 3 is the reason DCFL rather than CFL is the target
— it is the strongest class where two recognizers' agreement is decidable and where
unambiguity comes free with the class — so the paper is Rule 3 argued from the design side
rather than the audit side. Rule 2 appears twice: pipeline totality (every input becomes a
typed accept or a typed reject, never a partial state) and atomic installation.

## Limits

- The guarantee covers the parser and template expander. Everything a message causes an
  agent to *do* — tool invocation, a prompt to a model, a shell command — is out of scope,
  stated in the Table I footnote and again in Section VII-A. A CBCL deployment is not
  thereby immune to prompt injection; only its message-recognition layer is bounded.
- `dcfl_preserved` assumes unique dialect names per agent. Without that assumption the
  theorem does not hold, and the paper says so.
- Parser soundness and completeness are against `ValidMsgGrammar` as encoded in Lean, not
  against the ABNF in the Internet-Draft. Divergence between the Lean model and the draft
  is outside the proof.
- The extracted binary is not what ships. The Rust parser is hand-rolled and its agreement
  with the verified one rests on differential tests, not proof.
- The paper states that canonical serialization reduces but cannot fully eliminate
  implementation-level divergence, naming Unicode handling.
- Semantic agreement is explicitly not guaranteed: two agents can parse identically and
  mean differently. `:examples` catches template misconfiguration and parameter-type
  disagreement only.
- The security evaluation is four hand-written attack inputs, not a fuzzing campaign. Five
  fuzz targets are named; no coverage, corpus size, or findings are reported.
- Benchmarks are Criterion medians on one machine (Apple M4, macOS 15) with no tails or
  distribution. Gossip figures come from simulation on a fully-connected topology.
- There is no deployment, no adoption, and no third-party implementation; the differential
  story is one author's Rust against the same author's Lean. Table I's classification of
  KQML, FIPA-ACL, MCP and "LLM agents" is the author's placement, not a measurement.
- R2 bounds a single dialect's cost but not the arrival rate; the paper says dialect churn
  needs deployment-level rate limiting.
- Trust infrastructure — key distribution, certificate authorities, revocation — is left
  to deployments. R4 as described in the deck signs dialect bodies, not senders.
- The author discloses that AI assistants were used throughout, including in the Lean
  formalization, the implementation and the literature review.

## Existing coverage

- `grammar-classification.md` has the ladder, the two decidability lines, and the claim
  that unambiguous context-free grammars are exactly the deterministic ones — Section II-B
  restated from the design side. It says nothing about closure properties, and nothing
  about what happens when two grammars are unioned.
- `format-design.md` is the closest match. "Liberal acceptance is bounded by language
  class" gives the five-question test for an extension point, and its recommendation list
  currently offers exactly one piece of extension advice: item 5, turn the extension
  mechanism into a registry of fixed-length enumerated values. Item 6's "tag alternatives
  with a fixed-width discriminator read *before* any length, so that no reader ever
  resolves a choice by trying a branch" is the same idea as prefix-free dispatch, applied
  to alternatives inside a message rather than to a union of whole grammars. CBCL is the
  worked case for extending that advice to runtime-installed vocabulary.
- `differentials.md` has the X.509 work and the "do not fix a differential with a monitor"
  argument, both keyed to undecidability above deterministic context-free.
- `weird-machines.md`'s "Verification is not immunity" section and `reporting.md`'s
  requirement to record which property a verification claim covers over which abstraction
  are the calibration this paper's 176 theorems need.
- `session-languages.md` notes that negotiated state changes how later messages are read,
  which is what dialect installation is.
- Nothing in `references/` mentions agents, LLMs, MCP, prompt injection, S-expressions,
  closure properties, or prefix-free union. The nearest corpus material is
  `vonhippel-ai-security-2025` in `notes/`, whose position — that LLM-system security
  reduces to structured-output and tool-use recognition problems — this paper cites and
  builds on from the protocol-design side.
