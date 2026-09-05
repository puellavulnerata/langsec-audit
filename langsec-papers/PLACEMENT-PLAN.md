# Phase 3 placement plan

Produced under `langsec-audit/tasks/ingest-papers.md` phase 3, from the 233 notes in
`notes/`. This is the gate the task file calls the one that matters most, so it is written
to be argued with rather than approved.

**Scope decisions already taken.** Strict bar — only material that changes an audit action,
written with its honest cost and its Limits. All six new-file candidates are proposed
below; four of them I recommend against, and say why. Nothing here is written yet.

**Counts.** 71 of the 233 notes place material; every id named below resolves to a note and
to a row in `bibliography/index.tsv`. The other 162 place nothing: 55 are companion stubs
whose paper is placed under its own id, and the rest either duplicate what the tree already
has from a better source or were recorded as not clearing the bar. Several appear below
only as a calibration *against* over-reach — an injection is not a weird machine; a monitor
modelling its target is the shape the tree already warns about — which is material earning
its place by stopping a finding rather than producing one. That ratio is the bar working.

---

## 1. Size bands, because they constrain everything below

Six topic files are over the 10–16KB band and two format files are over 6–9KB:

| file | size | over by |
|---|---|---|
| `parser-combinators.md` | 21.6K | 5.6K |
| `differentials.md` | 20.9K | 4.9K |
| `grammar-inference.md` | 19.6K | 3.6K |
| `weird-machines.md` | 18.8K | 2.8K |
| `peg-packrat.md` | 17.0K | 1.0K |
| `context-sensitivity.md` | 16.7K | 0.7K |
| `pdf-format.md` | 13.7K | 4.7K (format band) |
| `asn1-format.md` | 9.5K | 0.5K (format band) |

Four of those are exactly where the strongest new material wants to go. **This is the
central problem of the plan**, and the reason two new files are proposed: extracting a
coherent topic out of `parser-combinators.md` and `weird-machines.md` is what makes room,
and it is what the task file's "synthesize upward" rule asks for anyway.

---

## 2. New file candidates

### 2.1 `unparsing.md` — RECOMMEND

**The gap.** The word *unparser* appears nowhere in `references/`. `SKILL.md` Step 1
inventories input languages only. `sql-idioms.md` and `shell-idioms.md` are the only
output languages covered anywhere, and both are special cases of a general argument the
tree never makes.

**Sources, seven of them, arriving independently:**

| note | contributes |
|---|---|
| `poll-second-kind-2018` | the framing: does this component consume input, forward it, or both? Why input-side escaping cannot work — context unknown at input, origin unknown at output. On a forwarding path "remove the shotgun parser" is not an available recommendation. |
| `hermerschmidt-unparsers-2015` | escaping is a function of position in the *output* grammar; the adversarial round trip as a test oracle; encode-innermost-first / decode-outermost-first; injecting-up vs injecting-down; an encoding table is itself a recognizer with an accept-set. |
| `bieschke-automated-encoders-2017` | keyword-**substring** closure — three leaves with no keyword unparse into one; `parse(unparse(t)) = t` as the output-direction test; the unconditional decoder *manufacturing* structure; decode-exactly-once. 60,000 Peach DNS inputs, ~20% accepted by Bind. |
| `alata-injection-free-languages-2025` | the theorem: no infinite regular language has an intent-secure grammar; none context-free once a template has two blanks. The separated-list production as an inspectable target. A two-blank template is a strictly stronger finding. |
| `alata-junid-2026` | injection as a **computable intersection** — exact, Coq-verified both directions; 182 structure-changing tokens through a 14-character field. |
| `momot-stored-procedures-sqli-2025` | removing the boundary rather than escaping at it; injection as a privilege question. |
| `hermerschmidt-injection-detection-2020` | inventory output languages; grep the writer's own emitted literals and ask whether input-derived values can contain them. |

**Routing.** A new bullet in `SKILL.md` Step 1 ("record what this component *emits*, and to
whose grammar"), and a pointer from Step 7 beside the existing SQL/shell instruction.
`format-design.md`'s one unattributed sentence becomes a pointer. `sql-idioms.md` and
`shell-idioms.md` keep their specifics and gain a one-line pointer each.

**Displaces.** Nothing — this is net-new material with no current home.

**Size.** ~11–13K. Within the topic band from the start.

**The tension to resolve while writing.** `sql-idioms.md` says a SQL sanitizer is trying to
recognize a Turing-complete language; Alata models SQL as context-free. Both true of
different objects. The file must say which, or it reads as a contradiction with its
neighbour.

---

### 2.2 `verified-parsers.md` — RECOMMEND

**The gap.** Nine notes independently observe that "verified" names a perimeter, and that
the perimeter moves. `parser-combinators.md` has a "'Verified' is a scoped claim" section,
but that file is 5.6K over band and the material is not really about combinators.

**The recurring shape, which is what makes it a file and not a list:**

| note | the perimeter it exposes |
|---|---|
| `ali-verified-parser-generator-2021` → `ali-microparse-2022` | the perimeter **shrank** between two papers by the same authors: 2021 verified a generic simulator executing grammar-as-data, 2022 verifies only the callees of unverified generated control flow. Pin every claim to a version. |
| `korkut-proof-to-practice-2026` | "our extractor is not verified" — the extraction toolchain is a TCB component; their remedy is differential testing against a second extractor. |
| `egolf-verbatim-2021` | `rules_are_unambiguous` is a precondition on the *configuration*, not the input. And correctness and resource claims are separate axes: provably correct **and** provably O(n²). |
| `pona-verified-asn1-2020` | six properties covering 49 of 52 ASN.1 CVEs; a 15-year-old function that survived review, tests and fuzzing still held three defects, one of them a spec bug. Cost: ~6 person-years, 15× extraction slowdown, DER only. |
| `dsilva-correctness-security-gap-2015` | the proof holds inside an observation space, and the compiler's machine model is not the machine. A source-level check is not a binary-level check. |
| `ramananandro-everparse-2023` | the explicit **unsupported** list — recursion beyond lists, offsets and tables of contents, text — which makes "the state of the art cannot verify a recognizer for this format" citable. Double-fetch freedom as a per-byte property. <2% cycles/byte in production. |
| `ramananandro-legacy-to-verified-2025` | accepting a replacement because it is *test equivalent to the legacy parser* pulls it back toward the old accept-set. ~1 person-year to write one format spec. Every Hyper-V packet since 2019 — the deployment counterexample. |
| `lucas-top-down-peg-scaffold-2024` | 4–6 weeks, 150+ proof obligations, four named ways proofs break under change. |
| `delaware-narcissus-2018` | the two-part decoder condition whose **rejection** half is testable and is what positive testing never exercises. |

**Routing.** `SKILL.md` Step 3 and Step 7 both currently send the reader to
`parser-combinators.md` when a verified or generated recognizer appears; those pointers
split. `parser-combinators.md`, `peg-packrat.md`, `asn1-format.md` and `reporting.md` each
get a one-line pointer.

**Displaces.** Takes ~3K out of `parser-combinators.md` (the scoped-claim section and part
of termination-as-type-obligation), and ~1K out of `weird-machines.md` (the
verification-is-not-immunity material, which is about proof scope rather than about weird
machines). **Both files land inside their band as a result.**

**Size.** ~12–14K.

---

### 2.3 `binary-audit.md` — RECOMMEND AGAINST, place as edits

**The gap is real.** `SKILL.md`'s frontmatter allows `strings`, `nm`, `objdump`, `readelf`
and `xxd`, and nothing in `references/` says what to do with them.

**But the material is thin** — essentially one anchor (`menon-retrofit-parsing-2018`) plus
scattered items. A file nothing routes to is never read, and I cannot see a step that would
route to this one except "when you have no source", which is a circumstance rather than a
topic.

**Place instead as:**
- The measured grep-then-triage error rates → a new short subsection in
  `shotgun-parsers.md` beside the existing sanitiser-list argument. **This is the single
  most valuable item in the batch**: a syntactic pass over dangerous string calls is wrong
  43.8% of the time; data-flow triage cuts that to 6.6% while introducing **40% false
  negatives**, every one of which landed in multi-level-dereference code. So a data-flow
  pass that finds nothing has not established absence, and its blind spot coincides with
  the audit's priority list. Every idioms file's "Grep starting points" section is
  currently unquantified; this calibrates all ten at once, from one place.
- "A retrofit that terminates the process is not a recognizer — the accepted language is
  unchanged" → `filters-and-detectors.md`.
- `torrey-moka-2016`'s LLVM-pass measurement of a recognizer's computational class, with
  the authors' own rule that the denominator is reachability from the trust boundary rather
  than SLOC → `grammar-classification.md` Step 2, which has no mechanical measurement at
  all.

---

### 2.4 `authorization.md` — RECOMMEND AGAINST as a file, but the material must land

**The gap is real and large.** Grepping `references/` for `capabilit`, `ambient`,
`confused deputy` and `CSRF` returns nothing relevant.

**Against a file:** one anchor paper (`filardo-capabilities-2016`) whose evidence is a
vendor's own marketing page, n=20. The Limits are heavier than anything else in this plan —
24-of-27 kernel CVEs must never be requoted as 24-of-224, and "mitigated" usually means the
attacker already held the authority the bug grants. A file resting on that will not survive
scrutiny, and the ideas do not need it.

**Place instead as, each where it is already almost stated:**
- Integrity check *after* deserialization is a Rule 2 violation with a CWE number →
  `SKILL.md` Step 3, which lists "a cryptographic operation" among things that must not
  happen before recognition completes, without naming this instance.
- CWE-180 validate-before-canonicalize and CWE-182 collapse-into-unsafe-value →
  `differentials.md`, "Deciding which language it is".
- CSRF as nothing binding a request to the response that authorized it →
  `session-languages.md`, which is exactly where this argument belongs.
- The syscall interface as an input language with seccomp as its recognizer, and the
  surviving kernel CVEs being state-machine bugs *inside* the permitted set →
  `filters-and-detectors.md`, as the sharpest instance of its accept-set relation.
- SQL injection as a privilege question — the diff between the app's DB grants and the
  union of operations any user may perform, a finding **before any injection is found** →
  `sql-idioms.md`.

---

### 2.5 Rendering as distinct from normalisation — RECOMMEND AGAINST a file, place in `differentials.md`

`boucher-trojan-source-2022` is one source. But the idea is sharp and genuinely uncovered:
**any byte string both rendered for a human and parsed by a machine carries a differential
in which the human is one of the two components** — code review, approval screens, alerts,
certificate viewers. Four perturbation classes, each needing its own check. It also extends
"a detector is a parser with a smaller domain" to text classifiers whose accept-set moves
under encoding tricks alone.

That is a section in `differentials.md`, which already owns the two-components framing. It
costs ~1K and the file is over band, so see §4 for what it displaces.

---

### 2.6 LLM-shaped codebases — RECOMMEND AGAINST a file; this is a scoping question

`vonhippel-ai-security-2025` needs **no new machinery**. A model is an attacker-influenced
byte source with no failure mode, so `JSON.parse(completion)` is input handling and a
tool-call argument is a message in a language. Step 1's no-failure-mode stage, Step 7's
no-validated-type, `context-sensitivity.md` for cross-field schema constraints and the
SQL/shell sinks all already apply.

**The real question is whether the skill fires at all.** It would not currently trigger on
such a codebase. So: two sentences in `SKILL.md`'s scoping section, and a decision on the
frontmatter `description`. Evidence is thin — n=5 survey, both named attacks cited not
reproduced — so route on the argument and cite lightly, or not at all.

**This one is genuinely your call**, because it changes what the skill claims to cover.

---

## 3. Edits to existing files, by target

### `differentials.md` (over band — must displace)

**Displace first:** the trust-chain passage at L189-198 is a near-paraphrase of a column
now covered in full by `trust-chains.md`. Cut to a two-line pointer. Frees ~1.2K.

| insert | from | what it changes |
|---|---|---|
| **Normalization precedence** as a differential with no malformed byte anywhere | `cowger-icarus-2020` | new finding shape. Two independently stated normalization rules with no stated precedence: PDF's duplicate-key rule against its null-is-absent rule. `<< /Size 14 /Version 5 /Version null >>` |
| over- / under- / **mis**-support taxonomy | `woodruff-x86-decoders-2021` | mis-support *is* the parse-tree differential; their size-vs-status split shows why verdict comparison misses it. Direct support for the file's own opening line. |
| triage yield for "run a differential fuzzer" | same | 100 candidates → 3 confirmed bugs, versus 58,808 → 0. Majority peer consensus as an oracle **with its failure mode demonstrated**: the entire 58,808-result finding was the consensus being wrong. |
| non-canonical outputs need a distance function | `menon-faw-2023` | differential testing over renderings or re-serializations must define and defend one. 422 visible rendering differentials per 10,000 PDFs. |
| the SPLAT bridging relation | `hardin-filter-synthesis-2021` | turns "validation on a decoded form, processing on the raw form" from a smell to grep for into a **checkable proof obligation**, with invertibility and injectivity. |
| rendering: the human as one of the two components | `boucher-trojan-source-2022` | §2.5 above |
| Rule 2 structurally unsatisfiable | `crain-dnp3-fuzzing-2015` | a MAC with no envelope whose covered range can only be located by parsing the unauthenticated content. Sharper than the coverage-mismatch case already there. |
| provenance of a differential oracle | `anantharaman-zero-shot-ddl-2025` | the file recommends a Kaitai-generated reader as an oracle and never asks where the `.ksy` came from. Of 420 LLM-written descriptions, 30 were correct in both directions and **59 accepted nothing at all**. |

### `filters-and-detectors.md` (10.7K — room)

| insert | from | what it changes |
|---|---|---|
| parse-validate-regenerate, **measured** | `anantharaman-parsley-reducer-2022` | the file calls this "the strongest recommendation in this file and the most expensive" and gives no numbers. 28–32% of random real-world PDFs fail a spec-following syntax check; a first-cut 200-line unparser broke 101 of 7,171 files, a parser-panel loop got it to 2; `mutool clean` introduced 32 regressions against 24 fixes. |
| the precise round-trip asymmetry | `bangert-nail-2014` | `parse(generate(x))` holds; `generate(parse(y))` does not. Constants and offsets are what the round trip normalizes away. |
| a rule that recognizes the **empty language** | `chandler-ids-test-data-2023` | nothing in a rule engine's normal operation reports it. Demand a solved witness input per rule. A filter's accepted language also drifts under the engine's own maintenance. |
| the second half of a filter's contract | `hardin-filter-synthesis-2021` | "no well-formed messages are dropped" — the file states only the other half. |
| per-tool uncategorized rates | `anantharaman-polydoc-2023` deck | replaces vague prose with Poppler 10.4%, Mutool 36.7%, Caradoc 51.0%, `pdf-parser.py` 697 of 697. Sharpens "track the uncategorized rate" into *per tool*. |
| learned filters: what makes one sound | `lampesberger-xml-learner-2016` | consistent / conservative / strong-monotonic make a learned filter under-approximating **by construction** rather than by hope; plus poisoning and its unlearn answer. |
| the detection-direction asymmetry | `robinson-error-messages-2021` | AUC 0.95 finding bad files in benign traffic against 0.80 finding good files in a quarantine queue. Two different jobs. |
| stratify panel measurements | `allison-file-observatory-2022` | a crash rate is a property of a **(parser, producer) pair** — Caradoc crashed on 99% of one producer's output. |
| the envelope bypass | `jabiyev-web-parsing-differentials-2024` | a WAF bypassed by mutating the envelope rather than the payload; >70% of sampled forms urlencoded, >90% convertible to multipart. |

### `trust-chains.md` (14.2K — room)

| insert | from | what it changes |
|---|---|---|
| on-demand parsing as a **requirement**, not a shortcut | `tullsen-optiml-xrp-2024` | the counterweight to the file's "prefer staged passes". What makes it defensible: explicit regions rather than a seek cursor, order-independence via commutativity, a lax/checked accessor pair with a written equivalence condition. And: **a demand function is a differential by construction**. |
| the fifth graph rule shape, and a cost model | `kumar-disv-2023` | required-and-inheritable fields, where both obvious implementations are wrong. The file recommends adding a graph-validation stage and gives no bound; this supplies one. |
| `seek` removed on purpose | `petullo-ethos-types-2014` | random access commits effects on earlier well-formed offsets before a later bad one is found — a Rule 2 argument nothing in the tree makes. Bears on `SKILL.md` Step 3's streaming caveat too. |
| "cannot be verified for this format" | `ramananandro-everparse-2023` | the explicit unsupported list makes this citable for offset-bearing formats. |

### `grammar-inference.md` (over band — must displace)

**Displace first:** the Arlington subsection duplicates what `pdf-format.md` now carries.
Compress to the general argument plus a pointer. Frees ~1.5K.

| insert | from | what it changes |
|---|---|---|
| a **sixth** recovery method: static lifting from parser source | `zhang-pardiff-2024` | with a by-hand version an auditor can run — byte-index expressions give field boundaries and endianness; DNF disjuncts count alternatives, conjuncts count context-sensitivity. |
| monotone vs refutable | `chandler-protobuf-inference-2025` | "can be absent / can repeat" is established permanently by one observation; "is always present" is only unrefuted. Sorts any observation-derived description into a sound pile and a risk pile. Coverage of variation, not corpus size, is what such a description needs. |
| contract synthesis, as calibration | `vanegue-autospecification-2026` | "functionally tested, not verified". Triviality rate 5.6–17.3% decides whether a result means anything; retries fix coverage, not confident wrongness. |
| corpus provenance base rates | `allison-wide-reach-corpus-2020`, `-2021` | Common Crawl truncates at 1 MB and 22% of Dec-2019 PDFs were truncated; bug-tracker corpora concentrate defects 1.6% against 0.05%; producer identifiable from key sets at 90% — simultaneously the support for narrowing an accepted language and the reason such a whitelist fails. |
| the depth base rate the tree has never had | `ackerman-formal-languages-deep-learning-2021` | Knuth's 1971 Fortran census: depth ≤3 covers 91.5%, ≤5 covers 98.5%, and no modern equivalent exists. **Six recommendations across six files say "bound the depth" and name no bound.** Also: any finite collection of strings is regular, so do not infer a format's class from a corpus. |

### `context-sensitivity.md` (marginally over — small net change)

Place the calc lineage **together**, as one passage rather than three:
`grosch-length-fields-2017` (already cited) → `jakoby-calc-context-free-2021` →
`lucas-calc-pegs-2021`.

Jakoby sharpens what is already there: the nesting-bound check is evaluable at the *child's
header* before any content is consumed; both nesting checks are **equalities**, not "at
most"; prefix-freeness is forced by online parsing, so a valid message that is a proper
prefix of another is a truncation differential; count-prefix and length-prefix are different
machines and protobuf mixes them; the string-free subset is a diagnostic. **Caution for
phase 4:** equivalence and unambiguity of two calc-context-free specifications are *open*,
not decidable — do not collapse that into "undecidable".

Also: contiguity types as a two-item enumeration of a wire format's context-sensitivity
(`hardin-filter-synthesis-2021`).

### `weird-machines.md` (over band — relieved by §2.2)

After the verification material moves out, insert:

| insert | from |
|---|---|
| correct parsing at every layer still permits emergent computation from composition across an abstraction boundary | `boddy-emergent-computation-2021` |
| input-driven allocation sequences are an instruction set — size, count, order, lifetime | `vanegue-heap-models-2015` |
| **an injection is not a weird machine** — a calibration against over-reach | `alata-injection-free-languages-2025` |
| a package manager as a worked Turing-complete case | `ali-weird-machines-package-managers-2024` |

**Vocabulary decision needed:** "emergent" now has three senses in the tree — Boddy's
emergent computation, this file's emergent machine, and `format-design.md`'s emergent
property of an unwritten spec. Pick one owner.

### `session-languages.md` (16.0K — at the ceiling)

| insert | from | what it changes |
|---|---|---|
| **one grammar per receiving state** | `anantharaman-hardened-iot-2017` | select the recognizer by state rather than validate then check the state. The corpus does not have this idea. |
| `ntpd`'s `receive()` | `vangundy-ntp-2016` | a better worked counter-example than the file currently has; sharpens "state set but not cleared on error" into **effects committed before the verdict**. |
| CSRF | `filardo-capabilities-2016` | §2.4 |
| the `f(buffer, length)` diagnostic | `zheng-parval-2025` | a parser that cannot be written that way has session state; its failure is a Step 4 finding. |

### `format-design.md` (14.5K — room)

| insert | from |
|---|---|
| a runtime extension mechanism that provably cannot raise the format's class — four-part recipe, and the closure-property trap (DCFLs are **not** closed under union) | `oconnor-cbcl-2026` |
| declared resource contracts, and **terminating is not bounded**: no loops, no recursion, yet 2ⁿ operations from a program linear in n, while the bound is computable in linear time | `kothari-iccmax-2022` |
| four deployed prohibitions: no optional fields, no recursive types, no unbounded strings, size limits as grammar annotations | `crain-ssp21-2018` |
| make the check's result load-bearing, so skipping it fails on well-formed input; a check with no downstream consumer is untested by construction | `irwin-compel-grammar-2018` |
| the ICBLBC construction the file currently states only the conclusion of, plus a proposed fifth code-selection criterion | `ossmann-unambiguous-encapsulation-2015` |

### `grammar-classification.md` (12.4K — room)

- Visibly pushdown languages as a **rung the ladder does not name**, with a test decidable
  by inspection — can you tell from a token alone whether it opens, closes or neither — and
  the calibration that matters more: **the complexity is conserved, not removed**. Any CFG
  converts given an arbitrary tagger, so the tagger is part of the recognizer and is itself
  a differential site. 61% of ANTLR grammars converted automatically. (`jia-c2vpg-2025`,
  with `lucas-seventy-years-parsing-2026` for the surrounding hierarchy.)
- The LLVM-pass measurement of a recognizer's class (§2.3).
- A parsing library is a component inside the trust boundary: two LALR implementations
  disagreed about membership for the same grammar; a backend switch in a diff changes the
  accepted language. (`paranjpe-bohemia-2021`)
- `mcgeer-feebleness-2016`: the verification-cost ladder is a **different axis** from the
  Chomsky ladder — worth one sentence precisely so nobody merges them.

### `shotgun-parsers.md` (16.1K — at ceiling)

- The grep-then-triage error rates (§2.3) — highest-value single insert in the plan.
- Coverage and proximity as the measurement from the opposite direction to tainted path
  length: fraction of entry-to-operation paths carrying the guard; precision collapsing from
  ~75% at two call levels to ~52% at three. (`lu-sensitive-entities-2017` — note its Java
  permission machinery is dead, only the graph properties transfer.)
- Composition measurement with published baselines: IP 70.8–92.5% parsing, USB 17.7–31.7%.
  (`wang-retrofit-kernels-2022`)
- **The reject-versus-rewrite tension must be resolved here.** This file says a front end
  must reject, not rewrite (the IE8 lesson). `anantharaman-parsley-reducer-2022` is the case
  *for* rewriting, from a fully parsed IR. Both are defensible; the distinction is undrawn
  anywhere in the tree and phase 4 must draw it explicitly rather than letting whichever
  file is edited last win.

### Format and idiom files

| file | insert | from |
|---|---|---|
| `pdf-format.md` (over band) | 76% of 10,000 real files use a construct a strict grammar forbids — the number behind "recognize a defined subset". Type-by-position: where `/Type` is optional a validator iterating the object list types **nothing**. **Displace** the Arlington paragraph down to a pointer, since `grammar-inference.md` carries the general case. | `endignoux-caradoc-2016` |
| `asn1-format.md` (over band) | the six-property checklist covering 49 of 52 ASN.1 CVEs; DER formalization and an 11M-certificate evaluation. Tight — this file is already over. | `pona-verified-asn1-2020`, `ramananandro-everparse-2023` |
| `xml-format.md` | XSD extension points void schema validation for any element in an unrecognised namespace: schema validation caught **0 of 78** signature-wrapping attacks. Makes "use a schema as the recognizer" conditional, and supplies the grep. | `lampesberger-xml-learner-2016` |
| `protobuf-format.md` | validation is complete only relative to the fields a component's schema names — skip-tolerance means divergence surfaces only when a field is deserialized. | `chandler-protobuf-inference-2025` |
| `multipart-format.md` | the content-type upgrade path, and normalization-after-policy bypasses. | `jabiyev-web-parsing-differentials-2024` |
| `json-format.md` | the escape-switch `default` that appends rather than rejects — an accepted-superset idiom. | `korkut-proof-to-practice-2026` |
| `c-idioms.md` | **double-fetch freedom as a per-byte property**, wherever the input buffer stays attacker-writable. Nothing in the tree says "count reads per byte". | `ramananandro-everparse-2023` |
| `sql-idioms.md` | injection as a privilege question (§2.4); `SECURITY DEFINER` evaluating with the invoker's rights; the PostgreSQL escalation checklist. | `momot-stored-procedures-sqli-2025` |
| `perl-idioms.md` | taint is **not** enforced on `print`/`syswrite`, and hash keys are never tainted — both launder without any untainting regex, so the file's regex audit is necessary and not sufficient. **Verify against `perldoc perlsec` for a named version before writing**; the source is a keynote summarising a secondary source. | `cifuentes-secure-programming-language-2022` |
| `peg-packrat.md` (over band) | which disambiguation policy a tokenizer implements, and rule reordering as a language change; `h_put_value`/`h_bind` as the same backend-invisible escape hatch already flagged for `h_attr_bool`. Small. | `egolf-verbatim-2021`, `patterson-state-of-hammer-2015` |
| `parser-combinators.md` (relieved by §2.2) | measured **four-way accept-set disagreement** among generated parsers — "generated from a grammar" does not close Rule 3. Audit the hand-written half first: every DNS defect was there. | `levillain-compare-parser-generators-2021` |

### `SKILL.md`

- Step 1: a bullet on what the component **emits** (routes to `unparsing.md`).
- Step 3: integrity-check-after-deserialization named as a Rule 2 violation; the
  `seek`-commits-effects argument in the streaming caveat.
- Step 2: route to `verified-parsers.md` where a generated or verified recognizer appears.
- Scoping section: the LLM question (§2.6), and one sentence from `mune-fault-injection-2025`
  — source review cannot establish a recognizer boundary against a physical adversary. That
  is a scope statement, not a finding.
- Frontmatter `description`: **decision needed** on whether it names LLM/agent codebases.

### `reporting.md` (3.1K — room)

- Rule 3 finally gets a **budget**: the (ε, δ) with a computed query count for a claimed
  filter invariant, and the asymmetry — accept bounds distance with confidence 1−δ, reject
  is uncontrolled. A mutation fuzzer is a property tester whose seed-corpus redundancy is a
  floor on any claim drawn from it. (`lintilhac-teais-2024`)
- The five property axes — address, content, operation, repetition, timing — as a
  refinement of the template's "Primitives" line. (`branco-set-theory-exploits-2018`, which
  otherwise does not clear.)
- Vanegue's convergence test is already in `weird-machines.md`; add the pointer here.

---

## 4. Open questions phase 3 cannot settle alone

1. **Which of the six new files.** I recommend two. §2.3–2.6 argue against the other four
   and place their material; if you disagree on any, the material moves rather than
   disappears.
2. **The frontmatter `description`** — whether the skill should trigger on LLM-shaped
   codebases. Changes what the skill claims to cover.
3. **Reject versus rewrite.** A genuine disagreement between an existing file and new
   evidence. Phase 4 must draw the distinction; it should not be settled by edit order.
4. **"Emergent"** — three senses, one word. Pick an owner.
5. **`asn1-format.md` and `pdf-format.md` are already over the format band** and both want
   material. Either they become topic files, or something goes. I have proposed a
   displacement for `pdf-format.md` and none for `asn1-format.md`.
6. **The 955 message-string regexes** in `robinson-error-messages-2021` sit against
   `filters-and-detectors.md`'s existing "classify errors, do not grep for messages" rule.
   The papers are useful and the method is what that file warns against; the prose has to
   say so rather than quietly adopting it.
