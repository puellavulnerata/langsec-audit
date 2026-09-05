# grushin-neural-parsers-2022

## What it is

Alexander Grushin and Walt Woods (Galois), *Anomaly Detection with Neural Parsers That
Never Reject*, LangSec / IEEE SPW 2022, from DARPA SAFEDOCS. RL-GRIT, presented at LangSec
2020 and 2021, trains a neural network to parse by reinforcement learning over merge
actions: an observation is the current list of atoms, an action merges two adjacent ones,
and the reward is roughly the estimated frequency of the atoms produced. Learning a parser
rather than a grammar is deliberate — the reward improves gradually where a grammar is
all-or-nothing — but it has a consequence the authors state as the paper's premise: the
trained parser takes an action at every step, so it produces a parse tree for *any* input
and can never say no. This paper makes it able to say no. Production rules are read off
the parse trees the trained parser produces on known-good input; a new sentence is
anomalous when the rules it needs, or the order in which they compose, were never seen on
good input. Unexpected rules also localize the anomaly. A two-pass simplification handles
formats with high-entropy regions. Evaluation is on three synthetic grammars.

## Claims and figures

- **Three merge types and what they stand in for** (§II-A). Regular merge, `'ab' -> 'a'
  'b'`. Anchored merge, `'a' -> 'a' 'b'`, which discards one side and plays the role of
  Kleene star. Subgrammar merge, `'aG' -> 'a' 'b'`, which replaces one side with a single
  wildcard token `G` and plays the role of alternation. There is exactly one wildcard
  token, which is what keeps the action space small enough to learn.
- **Rule membership alone is too weak, twice** (§II-D). `{a` is anomalous but parses
  entirely by an expected rule, so the representation needs a *start rule* — the rule at
  the root of the tree, written with hyphens — and `-'{G'-` is then not in the nominal set
  even though `'{G'` is. `{a{b}}` is anomalous and uses only expected rules including the
  right start rule, so the representation also needs *precedence constraints*: a triple (w
  ▷ u ∧ v) recording that a node with rule w had children u and v (Definition 3). A
  sentence is nominal iff both its rule multiset and its constraint set are subsets of the
  nominal ones.
- **Simple-JSON detection** (Table II, §III). Grammar `S -> '{' ('a'|'b'|'c'|S+) '}'`. 120
  training sentences averaging 11.3 tokens, 100 for rule extraction, 100 validation, 200
  for evaluation. 30 independent trials, since training is stochastic. False positive rate
  **6.9% across all 30 trials, 0% across the 18 trials whose validation false positive
  rate was 0**. True positive rate: deleted bracket 94.7% (100% on the screened 18),
  deleted letter 100%, inserted letter 100%.
- **Localization is far weaker than detection, and the authors quantify how far** (Table
  II, §III). Localization rate — the anomaly is inside or adjacent to the flagged set —
  deleted bracket 18.7% (18.2%), deleted letter 100%, inserted letter 61.0% (62.1%).
  Localization ratio, the fraction of tokens flagged: 9.4%, 12.6%, 7.4%.
- **The random baseline, computed by the authors against their own result** (§III). A
  strategy flagging each token independently with probability *p* has expected
  localization ratio *p* and, for a deletion with two adjacent tokens, expected
  localization rate 2p − p². At the observed ratio p = 9.2% that is 17.6%, against the
  observed 18.2%. The paper concludes plainly that bracket deletions "are not effectively
  localized" — perfect detection alongside chance-level localization, for the same
  anomaly.
- **Some localization is impossible in principle** (§III). Given `{{{a}{b}}` there is no
  way to know whether the missing bracket was the sixth token of `{{{a}}{b}}` or the last
  of `{{{a}{b}}}`; given `{ab}` there is no way to know which letter is extra. The best
  any analyzer can name is the equivalence class.
- **Two simplification strategies for high-entropy regions** (§II-F). Filter rules that
  occur infrequently, then either mark tokens covered in the parse tree by the surviving
  rules (*topological*) or mark tokens that appear on the right-hand side of some
  surviving rule (*symbolic*); everything else is high-entropy and is replaced by a single
  `&`. Then run the whole pipeline again on the simplified sentences. Symbolic wins where
  low-entropy regions are tiny: in Key-List (`/cjc /i /sp`), a deleted slash makes
  topological simplification swallow the anomaly into one `&`, while symbolic preserves it
  as `/& & /&`.
- **Key-List results** (§III): symbolic simplification, rules occurring fewer than 100
  times filtered out, anchored-merge reward doubled. False positive rate 0%, true positive
  rate 87%. The misses are single-key sentences whose slash was deleted, which simplify to
  a bare `&`.
- **The experiment closest to a real format's shape failed** (§III). Simple-JSON-Stream is
  Simple-JSON with 5–20 random tokens of prefix and suffix drawn from the same alphabet as
  the structure. No variation of the two-pass procedure gave adequate detection. Some
  simplifications were exact (`{hfsawpl{{a}}ygictfxk` → `&{{a}}&`) and others corrupted
  the structure (`v{uptffaxlnnjh{{b}{b}{a}}plvalinjhxrmcjb` → `&{{&{b}{a}}&`, swallowing a
  real `b}`). The stated cause is that the RL process was itself perturbed by the
  high-entropy regions, so the rules learned for the structured parts differed from those
  learned on clean Simple-JSON.
- **Training instability is visible in the learned grammar** (§III). Even among the 18
  trials with perfect validation performance, different runs learned right-biased merges
  where others learned left-biased ones, and different anchored rules for the same
  construct. The learned rule set is not a stable artifact across retrainings.
- **Expressive power is unknown** (§IV). Whether rules plus precedence constraints can
  describe every context-free language is stated as an open question, turning on how much
  the constraints compensate for having a single wildcard nonterminal.

## Generalizes

**A component that never rejects is not a recognizer, and Step 3's boundary is not at
it.** This is the paper's own premise and it is the most transferable thing in it. It
applies far beyond neural parsers: to a "lenient" parser that always returns something, to
a recovery path that reconstructs rather than failing, to a normalizer, and to any ML
classifier described as validation. If a component produces an output for every byte
string, it has made no accept-or-reject decision and Rule 2 is unmet wherever it was
thought to be met.

**Select a stochastically trained filter with a held-out screen, and say so.** Discarding
the 12 trials of 30 whose validation false-positive rate was above zero took the
evaluation false-positive rate from 6.9% to 0%. The generalizable practice is that a
filter trained by a stochastic process is not one artifact but a distribution over
artifacts, so the audit questions are whether the deployed model was chosen by a held-out
screen, what the screen's threshold was, and whether the screen is re-run on every
retraining.

**Demand a random baseline beside any localization or attribution claim.** A tool that
flags 9% of the input and is "right" 18% of the time is a coin flip. The authors compute
2p − p² for their own case and report that their localizer matched it. That calculation is
two lines and belongs beside every claim that a tool points at the defect.

**Detecting and locating are different problems with different difficulty.** Here they
diverged completely — 100% detection with chance-level localization for bracket deletions.
A filter's detection numbers say nothing about whether its reported location is
informative, and reports should not let one stand in for the other.

**Where a format admits several corruptions producing identical bytes, no analyzer can
localize past the equivalence class.** Asking for better is a scoping error, and saying so
is the right response to "why didn't the tool tell us which byte."

**Can structural tokens appear inside payloads? That predicts whether structural inference
will work at all.** The method succeeded where high- and low-entropy regions used disjoint
alphabets (Key-List) and failed where they shared one (Simple-JSON-Stream). This is the
in-band-marker question from `format-design.md` arriving from the inference side, and it
gives a cheap up-front test for whether corpus-driven structural analysis of a format is
worth attempting: if payload bytes can spell the delimiters, expect the payloads to
perturb the model of the structure, not merely to be ignored by it.

**Extract an inspectable rule set from a learned model rather than deploying the model.**
`grammar-inference.md` already recommends asking for a finite-state machine extracted from
a trained network. This is the same move for a merge-action parser, and the extracted
artifact is what makes the accept-set diffable — against a specification, against the
previous training run, and against the parser it is protecting.

## Specific

The RL-GRIT merge vocabulary and the single wildcard `G`; the start-rule hyphen notation
and the precedence-constraint triple; the `&` high-entropy token; the reward parameter
α_anchor and the frequency threshold of 100. Simple-JSON, Key-List and Simple-JSON-Stream
are grammars invented for this line of work and their results are not measurements of any
deployed format. The specific percentages are properties of those three synthetic
languages and of these training runs.

## Audit actions

- For every component in the chain that is called a parser, ask what input it rejects. If
  the answer is "none," it is a transformer, and the recognizer boundary is somewhere else
  or nowhere.
- Where a filter or detector is learned from data, ask for: the false-positive rate on
  held-out nominal traffic, whether the deployed artifact was selected by that screen, and
  what governs reselection after retraining. A single reported accuracy number with no
  screen behind it is a number from one draw.
- Where a tool reports where a problem is, ask what fraction of the input it flags, and
  compare against a random strategy flagging the same fraction — 2p − p² for a two-sided
  adjacency criterion, p otherwise.
- Where a detector is trained on a format whose payloads are attacker-supplied, ask
  whether payload bytes can contain the format's structural tokens. If they can, ask for
  the false- positive rate measured specifically on payload-heavy inputs, not on the
  aggregate corpus.
- Where an inferred grammar exists only as a model, recommend extracting a rule set or an
  automaton, and treat the extracted artifact as the thing to diff against the
  specification and against the recognizer behind it.
- Ask what "anomalous" was trained to mean. Deviation from a corpus is not invalidity per
  a specification and neither is malice; a report that conflates them is claiming
  something the tool cannot support.

## Rules

Rule 2 chiefly: a recognizer that cannot reject cannot complete recognition before
processing, and the paper's whole contribution is restoring the ability to reject. Rule 3
secondarily: a learned filter in front of a real parser is a differential pair whose two
accept-sets must be compared, which is the argument `grammar-inference.md` already makes
and which the extracted rule set makes checkable. Rule 1 only indirectly.

## Limits

- Every result is on synthetic grammars invented for this research. No real format was
  processed; PDF dictionaries appear only as future work.
- The corpora are tiny — 120 training sentences averaging 11.3 characters.
- Anomalies are single-token insertions and deletions. Multi-token anomalies are named as
  future work; semantic anomalies are not considered.
- The 0% false-positive rate is conditional on discarding 12 of 30 trials. The
  unconditional figure is 6.9%, and the screening procedure consumed a further 100
  labelled nominal sentences.
- The Simple-JSON-Stream experiment — the only one whose shape resembles a real format,
  with structure embedded in surrounding noise — failed, and the authors report it as a
  failure rather than tuning until it passed.
- Localization scoring is generous: for deletions, flagging a token merely adjacent to the
  deleted one counts as correct.
- The expressive power of rules-plus-precedence-constraints is an open question, so no
  class claim can be made about what these grammars can and cannot describe.
- Nothing connects an "anomaly" to invalidity or to malice. The label means only "deviates
  from the training corpus."
- The learned rule set varies between training runs even among the trials that scored
  perfectly, so it is not stable enough to diff against a previous release without
  accounting for that variance.

## Existing coverage

- `grammar-inference.md` carries most of the surrounding argument already: sequence models
  as corpus mining with a different hypothesis space, "you cannot read the accept-set off
  the model," extracting an inspectable finite-state machine as the artifact worth asking
  for, "a learned recognizer is a second parser" with the required direction and the
  residual-risk wording, under-approximation versus over-approximation, and an accuracy
  ceiling as a scoping finding rather than a model-quality finding. It cites Curley and
  Harang for the Bayes-ceiling material.
- `filters-and-detectors.md` requires the benign rejection rate to be measured and
  published alongside any structural rule, and requires fail-closed behaviour when the
  filter returns no verdict.
- `format-design.md` asks whether payload bytes can produce an in-band marker;
  `shotgun-parsers.md` requires a front-end filter to be strictly more restrictive than
  what is behind it and to be a recognizer rather than a detector modelling the target's
  computation.
- Not in the tree: the calibration that a component which never rejects is not a
  recognizer, stated as a general test; the random-baseline comparison for a localization
  or attribution claim; and the shared-alphabet predictor for whether corpus-driven
  structural inference will survive a format's payloads. Those three are the increment.
