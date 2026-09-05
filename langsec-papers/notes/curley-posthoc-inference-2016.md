# curley-posthoc-inference-2016

## What it is

Sheridan Curley and Richard Harang (US Army Research Laboratory), "Grammatical Inference
and Machine Learning Approaches to Post-Hoc LangSec," SPW 2016. Two halves. The first is a
survey of grammatical-inference theory — Gold's identification in the limit, Angluin's
tell-tale sets, finite thickness, finite elasticity, the Minimally Adequate Teacher and
the approximate-fingerprints result, Valiant's PAC framework and Kearns and Valiant's
cryptographic hardness result. The second is an experiment: a three-layer character LSTM
trained on the URIs in one Apache server's access logs, run in two modes — generatively,
predicting the next character, and discriminatively, predicting the HTTP response class
the URI produced. The argument joining them is that the negative results quantify over a
*class* of languages, while a deployment needs a recognizer for *one* language, and the
experiment is offered as evidence that the second is often reachable when the first is
provably not. The companion deck is `curley-posthoc-slides-2016`, which has its own note.

## Claims and figures

Theory (Section II), all surveyed rather than original:

- Gold: no super-finite class — one containing every finite language and at least one
  infinite one — is identifiable in the limit from positive presentation. This reaches the
  regular languages and everything above them (II-B).
- Angluin: a class with **finite thickness** (every string lies in at most finitely many
  languages of the class) is identifiable in the limit; Motoki and Shinohara: so is one
  with **finite elasticity** (II-D). Both are stated as sufficient conditions.
- Angluin's **approximate fingerprints** (II-C): nondeterministic finite acceptors,
  context-free grammars and DNF/CNF formulas have the property, so an adversarial
  equivalence oracle can answer every query with a counterexample eliminating only a
  superpolynomially small fraction of the class, superpolynomially many times. Exact
  learning in polynomial time is blocked even with a perfect oracle.
- Kearns and Valiant (II-E): PAC-learning DFAs is cryptographically hard — an algorithm
  that does it breaks the Diffie-Hellman assumption.

The URI class (Section III). URIs are at least context-free: RFC 3986 imposes no length
requirement on any component, and query and fragment carry no structural restriction
either, though authority follows DNS or IP-literal shape and path follows path shape. The
class fails **finite thickness** trivially, since the URI `/` is valid in every candidate
URI language. It has **infinite elasticity**: let w_n be a path element of length n and
L_n a valid URI set whose first path segment is shorter than n, and every proper prefix of
the sequence sits in L_n while w_n does not. Being at least context-free the class
contains the regular languages, so Kearns and Valiant applies and PAC-learning it is at
least cryptographically hard.

The data (Section IV-A). One week of Apache access logs, June 2013, from a single server
offering a small collection of J2EE services. Traffic includes normal use, brute-force
webscanner activity, and rarer automated service profiling. Logs rotated every twelve
hours; the final twelve hours are the test set. 6,398,612 training entries; 830,238 test
entries (Table I prints 830237), of which 100,546 had not appeared in training.

The model (Section III-B). 102 one-hot characters (100 printable plus start and stop)
embedded into 50 dimensions, three LSTM layers of 512 units, softmax output. Chainer,
Adam, dropout 0.5. Truncated backpropagation and gradient clipping were tried and slightly
hurt. The discriminative model accumulates loss at every timestep rather than only the
last; that variant was "significantly better" and is the one reported.

Generative results (Section IV-B). Average negative binary log-likelihood of **0.564 bits
per character**, against **3.7611** for a character-frequency baseline assuming
independence and **6.6724** for a uniform baseline over 102 characters. Session-ID
segments run higher, "often 3 to 4 BPC, consistent with base 64 encoding with some
predictability." Beam search with a wide beam produced high-probability strings the model
had never seen, including novel base64 with correct padding that decoded (to gibberish),
correct novel use of `%2F` for `/` and `%3A` for `:` in URL redirections, and key-value
pairs recombined plausibly across application endpoints. Character-by-character sampling
mostly reproduced memorised strings and degenerated at the tail.

Discriminative results (Table I), accuracy against a Bayes accuracy ceiling:

| | All URIs | Novel URIs |
|---|---|---|
| Ungrouped Bayes | 0.9421 | 0.9973 |
| Ungrouped empirical | 0.8858 | 0.9536 |
| Grouped Bayes | 0.9990 | 0.9998 |
| Grouped empirical | 0.9936 | 0.9950 |
| Records | 830237 | 100546 |

Grouping collapses response codes into "Handled" (200, 206, 302 and so on), "Bad request"
(the 400 range plus 501) and "Server error" (500 series except 501).

The confusion matrix (Table II), grouped, on novel URIs, rows actual and columns
predicted:

| | pred. Bad | pred. Handled | pred. Server error |
|---|---|---|---|
| Bad request | 40 | 471 | 0 |
| Handled | 3 | 99994 | 0 |
| Server error | 0 | 37 | 0 |

So: recall on bad requests **40/511 ≈ 7.8%**, false positives **3/99,997 ≈ 0.003%**, and
the "Server error" column is empty — the model never emitted that label at all, and all 37
real server errors were called handled. The paper reads this matrix as showing that the
"false positive rate" of using the classifier as a web application firewall is "low,"
which is true of the column it looked at. It also reports that in **221 of the 471** false
negatives the identical novel URI appeared under both a normal-request and a bad-request
label, and that most such cases "appeared to relate to additional authorization
information (e.g. cookies) that were not captured in the URI."

Nonstationarity (Section IV-B). The classifier scored *worse* on the full test stream than
on the novel subset, in both groupings, because several classes of repeated URI had a
different response-code distribution in the test window than in training.

Discussion (Section V). Clark's PAC-learnability of unambiguous NTS languages under
restricted distributions is offered as the likely theoretical reason the URI subset was
learnable. Future work: extracting a finite-state machine from the trained network (citing
Jacobsson's review of rule extraction) or building a DFA from per-character entropy
spikes, in order to get a cheap filter in front of an unfixable server; the paper's stated
bar is a machine "capable of identifying 80% of malicious requests," which it calls
"substantially below what was found here for the LSTM itself." Three open questions: a
non-Chomsky class flexible enough for normal protocol design without the pathological
cases, an efficient membership test for it, and whether black-box learning helps humans
reconstruct undocumented grammars.

## Generalizes

**The negative results quantify over a class; an audit quantifies over one format in one
deployment.** This is the paper's central move and it transfers whole. "Grammar inference
is impossible" is a statement about algorithms that must succeed on every language in a
class, including the infinite and pathological ones that are in it only because no
definition excluded them.

**A class is a worst case and deployed accept-sets sit below it.** The URI language as
exercised by one server did not use the expressive power of the class RFC 3986 puts it in.
That gap is where every practical inference result lives, and it is also what a
restrict-to-a-defined-subset recommendation proposes to make explicit.

**Compression measures how much structure was found.** Bits per character against a
character-frequency baseline is a cheap, format-independent number, and a large gap —
0.564 against 3.7611 here — is evidence the format is far simpler than its class permits.
Unlike accuracy, it needs no labels.

**Local entropy locates the fields the grammar does not constrain.** The same model that
averages 0.564 bits per character runs at 3–4 on session-ID segments. Any region where a
character model's surprise stays near the alphabet's entropy is a field carrying opaque
content — a token, a nonce, a ciphertext, a hash — that no recognizer over the format can
constrain, and therefore a field whose validation has to come from somewhere else.

**A ceiling below one is a scoping finding.** When the best achievable accuracy is bounded
away from one, the bound says the recognizer's view of the input is incomplete, not that
the model is weak. Find the missing state.

**Direction of error, not accuracy, decides whether a learned filter is deployable.** With
class priors this skewed, 99.5% accuracy coexists with catching under 8% of the class the
filter exists to catch and with never predicting one of three classes at all.

**Held-out-novel accuracy is not stream accuracy.** Twelve hours of drift made repeated
traffic harder to classify than unseen traffic. Any evaluation reported only on novel
inputs is silent about the population the filter will actually see.

**Labels harvested from a production system encode that system's behaviour.** These labels
are response codes: they say what this server did, including its bugs, not what the
specification permits and not what was malicious.

## Specific

URIs, one server, one week in June 2013, one J2EE application stack. The accuracy figures
describe that server and nothing else. Response codes as labels is an artifact of using
access logs. The finite-thickness witness (`/`) and the elasticity construction are
URI-specific instantiations of general definitions. Chainer, Adam, dropout 0.5, three
512-unit layers and the 102-character alphabet are 2016 implementation details with no
audit content.

## Audit actions

- When a learned filter is proposed in front of a parser nobody can fix, ask for the
  **confusion matrix**, not the accuracy, and check the direction: the filter must reject
  strictly more than the parser behind it. Table II is the calibrating counterexample —
  99.5% accurate, 7.8% recall on bad requests, and one of its three labels never emitted.
- Ask for accuracy on the **whole stream**, not on a held-out novel subset, and ask over
  what window it was measured. Here the whole-stream number was five points worse.
- Ask what the **training labels mean**. Response codes, exit statuses, WAF verdicts and
  triage tags all encode a deployed system's behaviour rather than a specification.
- Where a filter's achievable accuracy is bounded below one, treat the bound as locating
  **missing input state** and go find it; here it was in cookies the URI did not carry.
- Measure **bits per character against a character-frequency baseline** over a corpus of a
  format, and look at where the number is *high*. Low-entropy regions are structure the
  recognizer can constrain; high-entropy regions are opaque fields it cannot, and those
  need an out-of-band check.
- Ask **who can write into the training corpus**, over what window, and what happens at
  retraining. Neither this paper nor its deck tested poisoning; the deck names it as
  future work, which is the honest status.
- If a DFA extracted from a trained network is the proposal, hold it to a stated recall
  target on the class it exists to catch — the paper's own hypothetical bar is 80% — and
  require the extracted machine itself, not the network, as the deliverable, since only
  the machine can be inspected and diffed against a specification.

## Rules

Rule 1, in the paper's own framing: restricting input languages low on the hierarchy is
the design answer, and the experiment is about what to do where that answer is
unavailable. Rule 3 twice over: the equivalence problem is what the theory half is largely
about, and a learned filter placed in front of a parser is a second recognizer whose
accept-set cannot be read off and compared with the first's, so every disagreement between
them is residual risk.

## Limits

- No grammar is inferred. The paper says so explicitly in Section III; DFA extraction is
  future work and was not done.
- The theory half originates nothing. Gold, Angluin, Motoki and Shinohara, Valiant, Kearns
  and Valiant, and Clark are all surveyed.
- **The paper's inference from finite thickness and finite elasticity is a converse
  error.** Section II-D states both as *sufficient* conditions for identification in the
  limit; Section III then concludes from their failure that "the class of URIs is not
  learnable in the limit." That conclusion is true, but it follows from Gold's superfinite
  result (II-B), not from the two failures. Any prose resting on those two properties
  should say they remove the standard escape routes, not that they deny learnability.
- One server, one week, one application stack, 2013. No adversarial evaluation, no test of
  robustness to poisoned training data, no second server, no cross-deployment transfer.
- The Bayes numbers are accuracies, not error rates, despite Section IV calling 99.7% "a
  Bayes Error Rate of 99.7%." Table I is labelled correctly.
- The cookie explanation for the 221 ambiguous URIs is hedged in the source: "most of
  these cases appeared to relate to additional authorization information (e.g. cookies)."
  It is an inspection, not a measurement.
- Small internal inconsistencies: the text says 830,238 test entries where Table I says
  830,237, and Table II sums to 100,545 against a stated 100,546 novel records. The model
  description gives the discriminative softmax "either 2 or 13" outputs, which does not
  match the three-way grouping Table II reports.
- The classifier is a response-class predictor. Nothing in the corpus is labelled
  malicious, so "bad request" means "this server answered 4xx or 501."
- No cost, latency or throughput figures for deploying such a model in front of a server.

## Existing coverage

`grammar-inference.md` is built on this paper and cites it in `## Sources` (lines
242–247). `bibliography/mentions.md` records lines 61–68 and 173–177; `resolutions.md`
resolves lines 40–45, 61–68, 69–71, 73–76 and 173–177 to it, with 19–24, 27–29, 36–39,
54–59 and 109–111 shared with `wood-grammatical-inference-2015`.

What rests on it, checked against the paper:

- `grammar-inference.md:40–45`, the approximate-fingerprints paragraph — **supported**,
  Section II-C, including that the adversary eliminates a superpolynomially small fraction
  superpolynomially many times and that a perfect oracle does not rescue exact learning.
- `grammar-inference.md:52–59`, the negative results quantifying over a class —
  **supported**, Section II-A and Section VI.
- `grammar-inference.md:61–63`, "RFC 3986 bounds neither the length nor the structure of
  authority, path, query or fragment" — **overstated on structure**. Section IV-A says no
  component has an explicit length requirement, which supports the length half, but it
  assigns structure to authority (DNS labels or IP literal) and to path, and says only
  query and fragment have "no such restrictions." Proposed repair: "bounds the length of
  no component, and the structure of neither query nor fragment."
- `grammar-inference.md:63–68`, finite thickness via `/` and the infinite-elasticity
  construction — **supported**, Section III, verbatim in substance.
- `grammar-inference.md:68–69`, "Either result alone denies identification in the limit" —
  **faithful to the source and unsound in it.** The paper says exactly this ("Both results
  imply that the class of URIs is not learnable in the limit," Section III), but Section
  II-D states finite thickness and finite elasticity as sufficient conditions for
  learnability, so their failure implies nothing on its own. Gold's superfinite result is
  what carries the conclusion. Proposed repair: "Neither standard route to identification
  in the limit is open, and Gold's superfinite result closes the question outright."
- `grammar-inference.md:69–71`, Kearns and Valiant and the Diffie-Hellman reduction —
  **supported**, Section II-E, with the URI-specific step in Section III.
- `grammar-inference.md:73–76`, "about 95% against a Bayes ceiling near 99.7%, rising to
  roughly 99% once response codes were grouped, and compressed generatively to 0.564 bits
  per character where the character-frequency baseline is 3.76" — **all supported**. Table
  I: 0.9536 against 0.9973 ungrouped-novel, 0.9950 against 0.9998 grouped-novel. Section
  IV-B: 0.564 against 3.7611 for the character-frequency baseline. **This closes phase-6
  candidate 2 in `bibliography/report.md:112–116`**, which objected that 3.76 is the
  uniform baseline. It is not: 6.6724 is the uniform baseline over 102 characters and
  3.7611 is the one that takes the character distribution into account, exactly as the
  prose says. Calling 99.7% a *ceiling* rather than an error rate is also right, and more
  careful than Section IV of the paper, which misnames it "a Bayes Error Rate of 99.7%."
- `grammar-inference.md:77–78`, the URI language as deployed not using its class's power —
  **supported**, Sections I, V-A and VI.
- `grammar-inference.md:78`, "Deployed formats are usually like this" — **not supported as
  a claim of this paper**, which hedges to "such hard-to-learn grammars within the class
  of interest may in fact be uncommon" (Section VI) on the evidence of one server. It
  reads as the skill's own generalization and is fine as long as nothing attributes the
  frequency claim to Curley and Harang.
- `grammar-inference.md:108–111`, "Finite-state machines can be extracted from a trained
  network, and that is the artifact worth asking for if the goal is a filter" — **scope**.
  Section V-B proposes this as future work, citing Jacobsson's review, and warns the
  methods "may not be robust enough to produce a minimal and completely unambiguous state
  machine." Nothing was extracted here. The recommendation stands on its own reasoning; it
  should not be cited to this paper as a result.
- `grammar-inference.md:173–177`, the Bayes ceiling and the 221-of-471 cookie ambiguity —
  **figures supported**, Section IV-B, including that the same URI could return 200, 302
  or 500 depending on state it did not carry. "The deciding information having been in
  cookies" is flatter than the source's "most of these cases appeared to relate to
  additional authorization information (e.g. cookies)"; a hedge would cost four words.
- `grammar-inference.md:178–181`, a ceiling below one as a scoping rather than
  model-quality finding — the skill's inference, consistent with the paper and not stated
  by it.

Nothing found that is misattributed, and no figure wrong.

Not in `references/` anywhere, from grepping the tree for confusion, recall, false
negative, poison, adversarial, drift and nonstationary: the **direction** of Table II and
its empty Server Error column; the **nonstationarity** result; **training-data poisoning**
in any form (the only hits are Angluin's adversarial oracle in `grammar-inference.md` and
an unrelated line in `lua-idioms.md`); **per-region entropy** as a way to locate
unconstrainable fields; the **generative model as a test-input generator** with a worked
account of what it gets right; and any statement that **learned labels encode a deployed
system's behaviour**. `filters-and-detectors.md` carries the base-rate discipline for
*structural* detectors ("Malformation is a signal with a base rate," lines 42–58) and is
the natural home for the confusion-matrix version, which it does not have.
