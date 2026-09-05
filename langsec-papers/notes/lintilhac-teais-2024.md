# lintilhac-teais-2024

## What it is

Paul Lintilhac, Joshua Ackerman and George Cybenko (Dartmouth), LangSec 2024, partially
supported by DARPA, AFRL and Juniper. A research report proposing TEAIS, a five-step
procedure for testing and evaluating AI systems — identify the task, identify the
properties of the task worth testing, identify a metric for each property, design the
measurement experiments, execute and analyse — and demonstrating it on one worked example.
The example is the security-relevant one: Chen et al.'s PDF malware classifier, a
monotonic XGBoost model over Hidost features, is *claimed* to be monotonic under content
insertion, meaning an attacker cannot make a file look more benign by adding to it. The
authors treat that claim as something to verify rather than accept, and verify it
black-box using property testing on the boolean hypercube — Goldreich's edge and path
monotonicity testers, plus a new tester of their own that behaves like a mutation fuzzer,
querying every Hamming-distance-one neighbour of a seed drawn from the training or test
corpus. All four tests accepted. The report's contribution is therefore not a finding but
a method: it turns "the vendor says the filter has this property" into a claim with an
explicit tolerance, an explicit confidence and a computed number of queries.

## Claims and figures

- The framework's five steps (Section IV) and the three criteria a task of interest must
  meet — concreteness, consistency with the training data, observability. "Writing secure
  code" and "hacking computers" are given as tasks that fail concreteness.
- The general form of every assertion the framework produces (Equation 1, Section IV-B):
  `Pr[µ(S, F_ϕ) < ϵ] ≥ 1 − δ`, where µ measures how far the system is from having property
  ϕ. Section IV-B separates three statistical settings and says when each applies:
  confidence intervals when the property is an average over test data and no prior
  assumption is made; classical hypothesis testing when there is a prior hypothesis about
  the parameter; property testing when the property constrains *sets* of inputs rather
  than individual ones, where "there is no exact relationship between the property metric
  and a sample statistic such as the failure rate of our test, which precludes traditional
  methods of confidence intervals or hypothesis testing."
- The target (Section VI-A): monotonic XGBoost with 1,000 learners, over 3,514-dimensional
  binary Hidost vectors where each bit is the presence or absence of a structural path in
  a PDF. Training set 13,190 observations, test set 6,514.
- The novel mutation tester (Section VI-B). Seeds V, and V is called γ-sparse if (1 −
  γ)|V| of its points have no Hamming neighbour inside V. Pick a seed uniformly, query all
  n of its distance-one neighbours, reject on any non-monotonic pair. Theorem 1: for 0 < γ
  < ϵ the rejection probability exceeds max(ϵ − γ, 0), and m repetitions give confidence 1
  − δ where m ≥ log(δ^-1) / log((1 − max(ϵ − γ, 0))^-1). Query complexity is (n + 1)m per
  the appendix, against m for a point-wise property and 2m for the edge and path testers.
- **γ is a floor on what can be claimed.** Section VI-E: γ ≈ 0.05 for their seed sets, and
  since the theorem requires γ < ϵ, "we cannot verify any distance ϵ ≤ 0.05." The
  redundancy of the seed corpus bounds the tightness of the result obtainable from it.
- Results (Tables I and II, Section VI-E). Edge test at ϵ = 0.01, δ = 0.01 needed m = 1.62
  × 10^6; path test at the same tolerances needed m = 2.73 × 10^6; both mutation tests ran
  at ϵ = 0.1, δ = 0.01 with m = 90. Zero rejections in all four. Edges sampled: 313,446
  for the edge and path tests, 702,800 for both mutation tests. The deck states the
  comparison the paper leaves implicit — 313,446 to 702,800 samples for 99% certainty the
  model is 99% monotonic, against a domain of size 2^3514.
- **Acceptance and rejection are not symmetric** (Section VI-C). "While an ACCEPT means
  the function is not ϵ-far from the property with strict confidence, a REJECT does not
  necessarily mean that the function is ϵ-far with any particular confidence." The authors
  also note that different runs can pass at wildly different (ϵ, δ) and leave handling
  that noise to future work.
- Sample reuse (Appendix C). Re-running each (ϵ, δ) pair from scratch is wasteful and can
  produce the anomaly of a larger ϵ passing while a smaller one fails, so they sort the
  pairs by query complexity and extend one rolling sample.
- Related work (Section III-A) records why the exact route is closed: SAT-solver-based
  property verification such as MLCheck does not scale to large models and gives no bound
  on query complexity, and even Interval Bound Propagation's orders-of-magnitude
  improvement leaves exact verification intractable at the scale of large language models.
- Deck-only material. The talk carries a pipeline diagram in which raw input passes
  through "processing/parsing" before reaching the model, an eight-item taxonomy of
  experimental pitfalls in that pipeline (unrepresentative raw data; processing
  differences that create spurious features; train-test leakage; overfitting and
  memorization; unrepresentative or cherry-picked benchmarks; unreliable human labelling;
  curation that leaks benchmarks or imports stale data; and fine-tuning damage, split into
  catastrophic forgetting and over-applied safety reducing usability), and four
  operational challenges (inference latency, attacker-controlled input, software bugs
  breaking assumptions made about the model during training, and attacks on the model
  itself). It also sketches a future case study on Magika, the content-type scanner,
  naming the properties it would test — accuracy, polyglot risk, robustness against
  subtree insertion and deletion, data leakage, partial test-train overlap — and one
  metric worth having: the number of files classified correctly **that were accepted by
  two different file parsers**.

## Generalizes

**Rule 3 says agreement can only be tested for; this supplies the budget for that
testing.** The skill's third rule ends where testing begins and says nothing about how
much testing buys what. Property testing answers exactly that, for the class of claims
that constrain sets of inputs rather than individual ones: an (ϵ, δ) pair and a repetition
count computed from them. That structure is not confined to models. Any claimed invariant
of a filter, a normalizer, a canonicalizer or a parser that relates *pairs* of inputs —
adding an element never loosens the verdict, re-encoding never changes the parse,
normalization is idempotent, two implementations agree — is a property in this sense, and
can be given a query budget rather than an anecdote.

**Say what a passing test supports and what a failing one does not.** ACCEPT bounds the
distance from the property, with confidence 1 − δ; REJECT is uncontrolled and is a
counterexample, not a measurement. This is the same discipline `grammar-inference.md`
imposes on static analysis — only the over-approximating direction supports an absence
claim — arriving from statistics instead. The practical form is that a passing property
test belongs in a report's "checked and found sound" section *with its ϵ and δ attached*,
and a rejection rate must never be reported as an estimate of how far the system is from
the property.

**Monotonicity is the right invariant to demand of a gate, and its failure is the evasion
primitive.** For a filter over structural features, "adding content never makes the
verdict more permissive" is not an abstract nicety: its negation is the attack.
Generalized, the audit action is to name the monotone direction for whatever gate is under
review — append bytes, add a stream, add an archive member, add a header, wrap in one more
encoding — and require that the verdict only ever tightens. That question is askable of a
WAF, a mail sanitizer, an upload gate or a file-type dispatcher, and it is cheap to test
directly because the test is "do the thing an attacker would do and check the verdict did
not loosen."

**A mutation fuzzer is a property tester, and the redundancy of its seed corpus bounds
what it can claim.** The γ < ϵ constraint is the transferable part: near-duplicate seeds
do not merely waste queries, they place a floor under the tolerance any claim derived from
that corpus can carry. Any harness whose evidence is "we fuzzed from these seeds and found
nothing" should report how clustered the seeds are, because that number and not the
iteration count is what limits the conclusion.

**A property is tested over the representation the system sees, not over the artifact.**
The classifier here is a function on 3,514 binary features, and everything proved is
proved about that function. Between the artifact and the function sits a feature extractor
that is itself a PDF parser. The generalizable question, and the one that decides whether
a verified invariant means anything operationally, is what maps artifacts to the tested
representation, whether that mapping is inside the trust boundary, and whether every move
in the tested space is realizable by an edit to a real artifact. This is the same shape as
`weird-machines.md`'s "a verification claim is a claim about a model."

**Which invariants to name for a format dispatcher.** From the deck's Magika sketch:
accuracy is the weak one, and the informative measurements are polyglot risk — how many
files the detector labels confidently that two different parsers both accept — robustness
under insertion and deletion, and test-train overlap. The first of those is the
LangSec-native evaluation of a dispatcher and it is a number to ask a vendor for.

## Specific

Hidost's 3,514 binary structural-path features and the two corpus sizes. XGBoost with
1,000 learners, and the fact that Chen et al. enforce monotonicity structurally so the
property held by construction. The particular m values, the 313,446 and 702,800 edge
counts, γ ≈ 0.05, and the (ϵ, δ) grid `[0.01, 0.05, 0.1, 0.2, 0.3]^2`. The edge and path
testers themselves are specific in a way worth stating: they require a boolean input
vector and the coordinatewise partial order on it. A feature space with continuous
features, a multi-class output, or no natural partial order does not admit them, and
nothing in the paper extends them. The TEAIS acronym and its five step names are labels
for things a report can say without them.

## Audit actions

- For every filter, detector or classifier standing in front of a consumer, ask what
  invariant is claimed for it and whether the invariant is *constructed* or *tested*. If
  constructed, ask what in the deployed artifact enforces it and what a retraining or a
  version bump does to that enforcement. If tested, ask for ϵ, δ and the query count, and
  record all three in the report beside the claim.
- Name the monotone direction for the gate under review and test it directly: append
  content, add a member, add an encoding layer, add a header, and check that the verdict
  never becomes more permissive. A single counterexample is a bypass and a finding.
- Never report a property test's acceptance as a proof, and never read its rejection rate
  as a distance. Write acceptance as "not more than ϵ-far from the property, with
  confidence 1 − δ" and rejection as "a counterexample was found," then validate the
  counterexample.
- Where an invariant is claimed over a model's inputs, find what produces those inputs
  from the artifact. If a feature extractor, a normalizer or a parser sits in between, the
  invariant stops at its output and the extractor is an unaudited parser on the attack
  path.
- Where evidence for an absence claim is a fuzzing or differential corpus, ask how
  clustered the seeds are and report it. Redundant seeds cap the tolerance of any claim
  drawn from the run, independently of how many iterations it did.
- For a format dispatcher or content-type detector, ask for the count of files it labels
  confidently that more than one format's parser accepts. That number is polyglot risk and
  it is measurable; accuracy against a labelled corpus is not the same question.
- Where a system is described as "an AI system", ask where the model sits relative to the
  parsers: the deck's pipeline has raw input passing through processing and parsing before
  the model sees it, so the parsers in front of the model are ordinary audit targets and
  their bugs are reachable regardless of any property the model has.

## Rules

**Rule 3** primarily. The skill states that agreement above deterministic context-free can
only be tested for, never established; this paper is about how to test for a property with
a stated budget and what the result then licenses. **Rule 2** secondarily, in the
filter-and-detector form: the tested object is a gate whose verdict decides what reaches a
consumer, and monotonicity under insertion is the property that decides whether the gate
can be walked past. Rule 1 does not appear.

## Limits

- One model, one property, one dataset, four tests, zero rejections. Nothing was found and
  nothing was expected to be: Chen et al.'s classifier is *constructed* monotonic and the
  authors say so — "our tests are expected to conclude it is." The exercise demonstrates
  the method, not a discovery, and the method's behaviour on a system that fails the
  property is untested.
- The mutation tester verifies a weaker property than monotonicity. Appendix B states it:
  monotonicity under mutations does not force monotonicity at Hamming distance greater
  than one, nor between two points of the neighbourhood that are not the seed. Its m = 90
  at ϵ = 0.1 is not comparable to the edge test's m = 1.62 × 10^6 at ϵ = 0.01, and quoting
  the cheap number as though it carried the strong claim would overstate the result badly.
- γ ≈ 0.05 in this data, so no tolerance at or below 0.05 was reachable by the mutation
  test at all.
- The tested object is the classifier over feature vectors, not the PDF pipeline. Whether
  every 0 → 1 feature flip corresponds to a realizable PDF edit is not addressed, the
  Hidost extractor is not tested, and no end-to-end evasion attempt is made.
- The abstract frames the work as "a principled approach for assessing the performance of
  large language models" and no language model appears anywhere in the paper. The scaling
  question — property testing anything with billions of parameters, or with a text input
  space that has no boolean hypercube structure — is not addressed.
- Framework steps four and five carry no method. Section V says plainly there is "no
  general plug-and-play method for design of experiments" and refers the reader elsewhere.
  Steps one to three are definitional.
- The property-testing machinery applies to boolean functions on the hypercube with a
  coordinatewise order. Nothing is offered for continuous features, structured outputs, or
  properties that are not expressible as a relation on comparable pairs.
- The Magika case study, the polyglot-risk metric and everything about file-type detection
  are future work in the deck. Nothing was run.
- The results depend on a shared rolling sample across (ϵ, δ) pairs rather than
  independent runs (Appendix C), and the authors flag noise across runs as unresolved.

## Existing coverage

- `filters-and-detectors.md` is the natural home. It already has the two-accept-set
  relation, malformation's base rate, the requirement to measure and publish the benign
  rejection rate, disagreement between parsers as the stronger signal, format dispatch as
  part of the filter, "what structure cannot tell you", and fail-closed. It has nothing
  about *invariants* of the filter — no way to check a claimed property of the gate
  itself, no monotonicity test, and no query budget.
- `grammar-inference.md` already carries "a learned recognizer is a second parser" with
  the required direction and the residual-risk wording, "you cannot read the accept-set
  off the model", "which direction the approximation runs", and the accuracy ceiling as a
  scoping finding. The acceptance/rejection asymmetry here is the statistical counterpart
  of the over- versus under-approximation split it already states.
- `grushin-neural-parsers-2022` already establishes that a component which never rejects
  is not a recognizer, that a stochastically trained filter needs a held-out screen, and
  that a localization claim needs a random baseline. The property-testing budget is the
  adjacent discipline for a claimed invariant rather than a claimed accuracy.
- `weird-machines.md`'s "Verification is not immunity" already says a verification claim
  is a claim about a model over an abstraction, which is the same caution as "the property
  was tested over the feature vector, not the PDF."
- `reporting.md` already requires recording which property was proved over which
  abstraction, and SKILL.md's Rule 3 already says agreement can only be tested for.
- `pdf-format.md` covers PDF structure but not classifiers over it; `zip-format.md` and
  `pdf-format.md` both carry the polyglot material the deck's Magika metric would measure.
- Not in the tree: a query budget for testing a claimed property, with its (ϵ, δ) and the
  asymmetry between acceptance and rejection; monotonicity under addition as the invariant
  to demand of a gate and the evasion test that follows from it; seed-corpus redundancy as
  a floor on what an absence claim from that corpus can assert; and the count of
  confidently-labelled files that two parsers both accept as the polyglot-risk metric for
  a dispatcher. Those four are the increment.
