# Parser differentials

Read this during Step 5. A differential exists when two components derive different
meanings from the same byte string. The security consequence follows whenever one of
those components is the one making a decision and the other is the one acting on it:
the validator says "safe" about a document the consumer never sees.

## Compare parse trees, not verdicts

The sharp version of this is the **parse tree differential**, formalized by Sassaman,
Patterson, Bratus, Locasto, and Shubina in "Security Applications of Formal Language
Theory" (Dartmouth TR2011-709, later IEEE Systems Journal 2013). Two implementations
agreeing that an input is valid tells you almost nothing. What matters is whether they
build the *same tree* from it: the same fields bound to the same spans, nested the same
way. An input that both accept but parse into different structures is the exploit
primitive, because each component then acts correctly on its own reading.

This is why "both parsers returned success" and "both produced a certificate" are not
tests. The X.509 collision work against the global PKI is the canonical demonstration:
implementations that all accepted a certificate while disagreeing about which bytes
constituted the name.

Woodruff, Carroll and Peters supply the vocabulary, from a differential fuzzer over x86-64
instruction decoders. Sort every disagreement into **over-support** (one accepts what
another rejects), **under-support** (one rejects what another accepts), and
**mis-support** — both accept and they disagree about what it *means*. Mis-support is the
parse-tree differential, and their results show why the distinction earns its keep: a
split between the *length* a decoder assigned and the *status* it returned surfaces
disagreements that verdict comparison cannot see at all.

Two consequences for the audit:

- When looking for a second parser, compare what each one *builds*, not whether each
  one succeeds. Two functions that both return a boolean over the same bytes are a
  differential you cannot see until you make them return structure.
- When recommending a test oracle, require structural comparison. Equality on a
  serialized form is weaker and will pass on inputs that differ in tree shape but
  re-serialize identically.
- Name the kind in the finding. Over- and under-support are interoperability defects that
  become security defects at a boundary; mis-support already is one.

## Differentials have an order

TR2011-709 gives the construction a hierarchy, and it tells you where else to look:

- **Zeroth order**: two implementations of the same protocol. Two steps — encode, decode.
  This is the case everyone thinks of.
- **First order**: two implementations of two *different* protocols with a transformation
  between them, say ASN.1 into HTTP. Three steps — encode, transform, decode. The
  transformation is the new attack surface: can input that is malformed with respect to
  the transform be built so the far end computes something unintended?
- The construction extends recursively for longer chains.

Most systems are full of first-order and higher cases and nobody audits them, because
each hop looks correct in isolation. Enumerate the transformation points — protocol
gateways, serialization format changes, encoding conversions, anything that reads one
language and emits another — and treat each as a differential site in its own right.

Clayton's attack on British Telecom's CleanFeed is the illustration: TCP packets
with a chosen TTL played the filter's redirection behavior against ordinary traffic to
reveal exactly which addresses were being blocked, using three protocols across three
parties. Composed systems acquire behaviors that are not present in any component, which
is the content of the hacker maxim that composition kills.

## Do not fix a differential with a monitor

A recurring proposal when two implementations disagree is to put something in front that
watches for the bad case. Understand what that costs before recommending it: for the
monitor to catch what the target will do, it must model the target's input processing —
which means the two must compute equivalently, and equivalence is undecidable above
deterministic context-free. The proposal trades an undecidable input-validation problem
for an undecidable equivalence problem, and adds the monitor's own parser bugs as new
attack surface.

This is why network intrusion detection has the evasion history it does, and why the only
approaches that made progress were the ones that matched the target's reassembly and
normalization semantics exactly rather than pattern-matching its traffic. A front end
that *recognizes the language and rejects* is a different proposition and a sound one;
see the constraints in `shotgun-parsers.md`.

## Postel's law is the generator

Being liberal in what you accept means each implementation accepts a slightly different
superset of the specification, which is the definition of a differential-rich ecosystem.
The principle maximized interoperability at the direct expense of consistent parser
behavior. When a codebase cites robustness as the reason it tolerates something
malformed, that is a finding, and the correct reading of the principle is that ambiguity
and computational complexity in protocols should be discouraged rather than absorbed.

## Finding them in a specific codebase

- Grep the format's magic bytes, tag constants, and field-name string literals across
  the whole tree. Each additional hit is a candidate second parser.
- Count call sites of the low-level readers (`ntohs`, `read_u32`, cursor helpers). A
  format with one recognizer has few, in one file.
- Look for the same length being computed twice by different expressions.
- Look for a "quick check" function used for early rejection or routing. It is a second
  parser with a lower standard, and routing decisions made from it are decisions made
  outside the recognizer.
- Look for re-serialization anywhere in the path. If bytes are parsed, modified, and
  written back, the writer is a second model of the format.
- Grep the repair vocabulary — `recover`, `repair`, `rebuild`, `salvage`, `resync`,
  `fallback`, `lenient`, `tolerant` — and, for each hit, ask which components take that
  path and which do not.

**The sweep is an instrument; check it before trusting a negative.** Every item above is a
grep, and `grep` decides a file is binary from a prefix heuristic and then skips it in
silence, so a clean sweep and an unread file produce identical output. That is
`second-parsers.md`'s argument about prefix-based identification turned inward — anything
deciding on less input than the consumer sees is a second parser with a smaller domain,
and the sweep is one. A single NUL pasted into a
comment is enough to remove a source file from every `grep` audit of a tree, including the
secret scan. Pass `-a`, and note that the other tools skip for their own reasons: `rg`
honours ignore files, `git grep` honours pathspecs, and each carries its own binary
heuristic. Then, before concluding that anything is absent, run a **positive control** —
grep for something you know is present and confirm the expected hit count. The flag fixes
the one known cause; the control catches the ones nobody has enumerated, such as a path an
ignore file excluded, a symlink not followed, a directory argument that did not cover the
tree, or a pattern that does not mean what it looks like. `reporting.md` requires an
absence claim to say what backs it, and for most of them what backs it is a sweep.

## Siblings that share a job but not a format

Where two components implement the same role over different wire languages — one backend
adapter per provider, one importer per vendor format, a legacy path beside its
replacement — no input reaches both, and everything above is unavailable. A differential
test needs one byte string that both components accept, and none exists. What they share
is a job, not a format. The wire-vocabulary sweep does not help either: it finds the sites
that *parse*, and what is missing at the second site is a decision — an absent guard, an
absent bound, an absent table — which has no tag constant or field name to grep for.

Compare their decisions instead. Four diffs, all mechanical:

- **Diff the allowlists.** Siblings that each carry a known-keys, known-events or
  "accounted for" constant should have those diffed as sets. An entry present in one and
  absent in the other is either a real protocol difference or a gap, and the code rarely
  says which.
- **Diff the failure idiom at analogous sites.** Defaulting on one side against skipping
  on the other — an unusable value silently replaced rather than refused — is a decision
  about the accepted language, and it is a one-line grep once you look for the pair rather
  than for the site.
- **Diff the shape of the per-entity state.** A single most-recent slot on one side and a
  keyed map on the other means one sibling recognizes a narrower session language than its
  twin. The keyed map is often the residue of a bug already fixed once, in one place.
- **Treat a cross-reference as a claim to check.** Where one sibling's comment says "same
  reason as X" or "the identical shape as Y", that is an assertion about a component the
  reader has not opened, and it can cite a rule that has since been shown wrong.

The reusable form: **a rule stated in one sibling is a claim about the other.** An
invariant asserted in one place and absent in its twin is a finding even when neither
component is wrong on its own input — which is why neither shows up in a review of either
module alone.

Writing the lesson down is not a substitute for the diff. A codebase can carry the
observation in the architecture document every contributor reads and still ship the same
asymmetry repeatedly, because prose is consulted by people who already suspect the
problem. The four diffs run without suspecting anything.

## Testing for disagreement

Structural findings are stronger than tests, but tests are what convince people:

- **Round-trip idempotence.** `parse(serialize(parse(x)))` must equal `parse(x)` for
  every `x` the parser accepts. Failures are exactly the inputs where the two models
  differ.
- **Byte-level canonicality.** For formats that claim a canonical encoding, check
  `serialize(parse(x)) == x` for accepted `x`, and treat mismatch as "should have been
  rejected."
- **Differential fuzzing.** Run both paths over the same corpus and compare parsed
  results, not just crash behavior. If a second implementation of the format exists
  anywhere — a Kaitai-generated reader, another language's library, a spec-derived
  reference — use it as the oracle.
- **Accept-set diffing.** Generate inputs from the declared grammar and confirm the code
  accepts them; mutate them and confirm it rejects. The interesting bugs are in the
  gap between the declared language and the implemented one, in both directions. Only the
  first half is straightforward: Winwood and Dodds report that generating *near-miss*
  negative inputs from a data-definition language is unsolved, so accept-set diffing
  covers one direction well and the other by hand.

Two calibrations before recommending a campaign, both from MISHEGOS. **Peer consensus is
an oracle with a demonstrated failure mode**: where no ground truth exists the majority
reading is the only oracle available, and in their run the single largest finding — 58,808
results — was the consensus being wrong rather than the outlier. Treat a large uniform
cluster as a hypothesis about the oracle first. And **triage yield is what decides whether
the campaign is worth funding**: 100 candidate discrepancies yielded 3 confirmed bugs,
where those 58,808 yielded none. Budget for the triage, not the fuzzing.

Where byte-exact invertibility is a component's whole contract rather than a property of a
format — a stored representation that must reproduce the original on replay — the
round-trip and canonicality tests above are the ones that matter, and the interesting
inputs are not the obvious ones. Four classes worth generating: **duplicate content**, two
byte-identical elements, where a forward scan for a span's literal bytes finds the first
occurrence twice; **content mirrored inside an earlier literal**, where a span's bytes
also appear inside a fragment that stays inline, so the scan matches the wrong occurrence;
**bytes legal at the source but unrepresentable in the storage medium**, invalid UTF-8 and
embedded NUL being the usual pair; and **equivalent spellings** — number formats, key
order, whitespace — where the transform's parse and its reconstruction may normalize
differently. A clean result is worth recording rather than discarding: it is an absence
claim about the one property the component exists to have.

## Disagreement is also identity

Not every differential is an exploit, and the ones that are not still belong in the
report. Implementations differ in how they answer inputs the specification does not cover,
and those differences identify them. Analysis of electronic passports from ten countries
recovered the issuing nationality from the error responses returned in abnormal sessions —
in a protocol designed specifically not to leak that, where the replies to inputs nobody
specified turned out to be more distinctive than the data the design was protecting.
`nmap`'s OS detection is the same technique aimed at TCP stacks, and state machine
inference has since reproduced the distinguishers independently.

So when the report answers "what does the attacker get," implementation and version
identification is an available answer, and it is the one to give when the disagreement is
real but no bypass follows from it.

## The structural fix

One recognizer, producing one canonical in-memory type, from which every other
representation is derived. Routing decisions, authentication, logging and dispatch all
read from that type and never from the wire bytes. Where a second implementation is
unavoidable — a proxy that must forward, a reader in another language — the two must be
generated from a single grammar, or one must be treated as untrusted and its output
re-validated by the other.

## Where the second parser is

Everything above assumes you have both parsers in hand. Finding the second one is the part
that takes the work, and it is treated in `second-parsers.md`: the component that decides
which format the bytes are, the stage that cannot reject, the reader who is a person, and
the catalogue of places a second parser hides in an ordinary codebase.

## Sources

- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 (later IEEE Systems
  Journal 7(3), 2013) — the parse-tree differential itself and the argument that liberal
  acceptance generates a differential-rich ecosystem; the zeroth- and first-order
  hierarchy that says where else to look; Clayton's attack on British Telecom's CleanFeed
  as the higher-order illustration; and why a monitor trades input validation for an
  undecidable equivalence problem.
- W. Woodruff, N. Carroll, S. Peters. Differential Analysis of x86-64 Instruction
  Decoders. LangSec / IEEE SPW 2021 — the over-, under- and mis-support taxonomy and the
  length-versus-status split that exposes mis-support; peer consensus as an oracle with
  its failure demonstrated; and the triage yields, 100 candidates to 3 confirmed bugs
  against 58,808 to none.
- L. Sassaman, M. L. Patterson, S. Bratus. A Patch for Postel's Robustness Principle. IEEE
  Security & Privacy, March/April 2012 — ambiguity as a property of the protocol rather
  than of a message, and why robustness cited as a reason to tolerate malformation is a
  finding.
- E. Poll, J. de Ruiter, A. Schubert. Protocol State Machines and Session Languages:
  Specification, Implementation, and Security Flaws. LangSec / IEEE SPW 2015 —
  disagreement as identity: e-passport nationality recovered from abnormal-session
  responses, and state machine inference reproducing the distinguishers.
- S. Winwood, M. Dodds. Work-in-progress: Input Synthesis for Data-dependent Grammars.
  LangSec / IEEE SPW 2022 — near-miss negative generation as unsolved, which is why
  accept-set diffing covers one direction well and the other by hand.