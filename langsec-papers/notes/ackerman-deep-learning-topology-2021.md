# ackerman-deep-learning-topology-2021

## What it is

Joshua Ackerman and George Cybenko's LangSec 2021 keynote, 42 slides, presenting the same
work as their SPW 2021 paper — noted separately and in more detail at
[[ackerman-formal-languages-deep-learning-2021]], which is where the analytic content, the
experimental table and the negative result should be cited from. Read this note for what
the *talk* does differently: it opens with a framing of the grammar-learning problem that
the paper does not spell out, and it closes by presenting the experiment more favourably
than the paper does. Funded through DARPA SafeDocs.

## Claims and figures

Deck-only material, in the order it appears:

- **The hardness framing** ("Grammar Learning Hardness"). A finite labelled sample is
  exactly representable by an easily constructed NDFA; reducing that NDFA to a minimal DFA
  can be exponentially hard, i.e. NP-hard, citing Gold 1978 and Pitt and Warmuth 1988. The
  conclusion drawn on the slide is that one has to be careful what "learning" a language
  from examples means at all.
- **Three definitions of grammar learning** ("Grammar Learning Definitions"), given as
  alternatives and not as a hierarchy. Definition 1: recover the symbols and the specific
  rules that construct strings. Definition 2: estimate a density over the next token,
  p(x_i | x_1, ..., x_{i-1}). Definition 3: learn to tell strings in the language from
  strings outside it, i.e. estimate the posterior p(y | x). The work uses Definition 3
  throughout and says so explicitly.
- **Architecture is a class bound** ("Grammar Learning Hardness Revisited"). Unbounded
  networks with sigmoidal activations approximate any function (Cybenko 1989). For bounded
  networks the results are extremely architecture-dependent, and the one highlight given
  is "Transformer, CNN ⊂ REGULAR", with their own 2020 survey (arXiv:2006.01338) cited for
  the detail. The slide gives no conditions.
- - **The results slide's own caption**: "The coarse complexity of the datasets (according
  to the Chomsky hierarchy) is correctly expressed in these measurements at ε := 0.015,
  However automata state complexity is not, as the Tomita 4 language has smaller minimal
  state-complexity than the Tomita 3 language." The interpretation slide that follows
  calls the results "promising, as the coarse relationships between classes represented in
  the Chomsky Hierarchy take shape", with the disclaimers being that the datasets are
  neither all-encompassing nor non-random and that neither LLE nor persistent homology
  handles outliers well.

**The divergence worth recording.** The paper reports a null result: the two-class
separation holds at ε = 0.015 and collapses at ε = 0.025 and ε = 0.05, so topological
complexity does not robustly track the hierarchy. The keynote shows the ε = 0.015 figure,
states the coarse relationship as correctly expressed, and calls the outcome promising.
Both are honest readings of the same numbers, but a citation drawn from the slides would
overstate what the experiment supports. Cite the paper.

## Generalizes

**Pin the definition before accepting a claim that a grammar was learned.** The three
definitions produce three different artifacts — a grammar, a generator, and a classifier.
Only the first is a specification; the other two are models whose accept-sets nobody can
read off. When a team or a vendor says the format was learned, ask which one they have,
because it decides what the artifact may be used for and what may be claimed from its
accuracy number.

**Architecture is a class bound, and the mismatch can run downward.** If Transformers and
CNNs are confined to the regular languages, a neural filter of that shape placed in front
of a format that needs a stack cannot be recognizing the nesting however well it scores;
the score is measuring correlation with something else. This is a Rule 1 finding in the
unusual direction — the recognizer weaker than the language rather than stronger — and the
consequence is the same shape as the usual one: the missing power gets made up somewhere,
and here it is made up by the model guessing.

## Specific

The topology apparatus — persistent homology, locally linear embeddings, Betti numbers,
the free-group correspondence — is a research programme for measuring learnability and
transfers to no audit action; the paper note reaches the same conclusion from the paper.
The Dyck and Tomita datasets are pedagogical languages, not formats.

## Audit actions

- Where a learned model sits anywhere on the input path — an ML filter, a format detector,
  an anomaly detector over parsed fields — record which of the three learning definitions
  produced it. A classifier is not a grammar and its accept-set cannot be enumerated.
- Compare the model's architecture class against the format's class before accepting any
  claim that the model recognizes the format's structure.

## Rules

Rule 1, on the recognizer side, in the too-weak direction. Nothing on Rule 2. Rule 3 only
in that a learned filter and the parser behind it are two recognizers whose agreement
cannot be established, which `grammar-inference.md` already says.

## Limits

- Everything experimental in the deck is the paper's experiment, with the caveats in
  [[ackerman-formal-languages-deep-learning-2021]]: six toy languages, one architecture,
  one embedding method, Betti numbers estimated from a 2-D projection with an ε threshold.
- The deck's presentation of the result is more favourable than the paper's. Take the
  numbers and the conclusion from the paper.
- "Transformer, CNN ⊂ REGULAR" appears with no conditions attached. The conditions are in
  the 2020 survey, which is not in the corpus; the claim should be cited from the survey
  or not at all.
- The three definitions of learning are the deck's framing device, not a result, and no
  argument is given that they are exhaustive.

## Existing coverage

`grammar-inference.md` covers the learning-theoretic ground — Gold, Angluin's approximate
fingerprints, Kearns-Valiant, what a sequence model gives and does not, FSM extraction
from a trained network, and the rule that a learned recognizer is a second parser. It does
not distinguish the three definitions of learning and does not treat model architecture as
a class bound. The paper note already routes the minimality result and "any finite
collection of strings is regular" into the same file, so only the definitions and the
architecture bound are unclaimed.
