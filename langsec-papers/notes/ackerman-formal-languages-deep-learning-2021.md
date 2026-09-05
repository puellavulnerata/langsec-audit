# ackerman-formal-languages-deep-learning-2021

## What it is

Ackerman and Cybenko (Dartmouth) report exploratory work, motivated by DARPA SafeDocs, on
whether the topology of a dataset of strings predicts how hard its language is for a
neural network to learn. Two halves. Analytically, they connect formal languages to
topology through algebraic group word problems: the set of words over a group's generators
that reduce to the identity is a language, its class is determined by the group, and for
free groups that group is the fundamental group of a wedge of circles — so Dyck-k
corresponds to a k-petalled flower and its first Betti number is exactly k.
Experimentally, they train a feedforward classifier to separate well-formed from malformed
strings for six small languages, estimate the Betti numbers of the dataset before and at
each hidden layer by persistent homology, and ask whether topological complexity tracks
syntactic complexity. It does not, and the paper says so. The stated motivation is the
wider SafeDocs question of whether machine learning can generate samples from a language,
learn a grammar, classify documents as in or out of a language, classify malformations,
and supplement formal methods where a language's definition is uncertain but a compliant
corpus exists.

## Claims and figures

- **Consistency is easy; minimality is NP-hard** (Section I). Given a finite labelled
  sample of positive and negative words from a regular language, constructing an NDFA that
  accepts and rejects exactly those words is linear in the total number of symbols.
  Finding the minimal-state DFA consistent with the same sample is NP-hard (Parekh and
  Honavar).
- **Knuth's 1971 Fortran nesting-depth census** (Table II), reproduced from an empirical
  study of a large sample of Fortran programs — depth of nested FOR loops:

  | depth | 1 | 2 | 3 | 4 | 5 | >5 |
  |---|---|---|---|---|---|---|
  | count | 4,211 | 1,853 | 1,194 | 437 | 118 | 120 |
  | per cent | 53.5 | 23.0 | 15.0 | 5.5 | 1.5 | 1.5 |

  Cumulatively, depth ≤ 3 covers 91.5%, ≤ 4 covers 97.0%, ≤ 5 covers 98.5%. Ackerman and
  Cybenko draw the inference that real-world realizations of Dyck-type languages may have
  small depth, and state in the same table caption that they are aware of no such study
  for modern programming languages or document types.
- **Finite precision bounds a learned stack** (Section II, after Definition 2). Nesting is
  naturally handled by a stack, and when the stack is implemented in stateful real-valued
  recurrent nodes, the depth of nesting challenges the precision of the arithmetic. The
  realistic model is therefore input-bounded, finite-precision networks (IBFP-NNs, after
  Weiss, Goldberg and Yahav): linear computation time in the input size and bounded
  precision. Siegelmann and Sontag's result that even simple RNNs are Turing-complete
  relies on unbounded computation time and infinite-precision real-valued state (Section
  III).
- **The word-problem correspondence** (Section V). Anisimov: a finitely generated group H
  is finite if and only if its word-problem language is regular. Muller–Schupp, with
  Miller and Dunwoody: a finitely generated group has a context-free word problem if and
  only if it is virtually free. Not every context-sensitive language is some group's word
  problem (Shapiro; Lakin and Thomas). Automatic groups, including braid groups, have
  context-sensitive word problems. The free group on two generators is the fundamental
  group of the figure eight, so the embeddings of a circle into a figure eight that deform
  to the base point are exactly the Dyck-2 words (Figure 2); the first homology group is
  the Abelianization of the first homotopy group, so for Dyck-k the first Betti number is
  k.
- **Experimental setup** (Section VI-A). Six languages: D1, D2, and Tomita grammars 1–4
  (Table I: `1*`; `(10)*`; all strings without `1^(2l+1) 0^(2k+1)` as a substring; all
  strings without `000` as a substring). 5,000 positive samples per language drawn at
  random from the datasets released by Bhattamishra et al., plus an equal number of
  negatives made by randomly perturbing one to seven characters of the positives. Network:
  fully connected, six hidden layers of sizes input-dim, 200, 100, 100, 50, 50, then a
  size-2 softmax. Topological complexity is ω(X) = Σ βi, estimated by locally linear
  embedding to two dimensions with L1-norm neighbours, min-max normalization, then
  persistent homology keeping (birth, death) pairs with |b − d| > ε for ε ∈ {0.015, 0.025,
  0.05}.
- **Measured quality** (Section VI-B). Average accuracy across all networks and languages
  approximately 92.0%; average LLE reconstruction error 4.7 × 10⁻⁴. Input-layer
  topological complexity ω(X) at ε = 0.015 / 0.025 / 0.050: D1 374/100/17, D2 558/104/18,
  Tomita 1 48/18/2, Tomita 2 60/24/9, Tomita 3 44/7/0, Tomita 4 331/102/25. The minimal
  automata for Tomita 1–4 have 2, 3, 5 and 4 states respectively.
- **The negative results**, which are the paper's real content (Section VI-B). Topological
  complexity did not fall monotonically through the network: increases in the early and
  middle layers followed by a final decrease were frequent, contrary to the authors'
  expectation and to the monotone behavior reported by Guss and Salakhutdinov and by
  Naitzat, Zhitnikov and Lim. At ε = 0.015 the Tomita languages and the Dyck languages
  separate roughly into two hardness classes by topological complexity, but at ε = 0.025
  or 0.05 that trend does not hold. There is no correspondence between the state
  complexity of the Tomita minimal automata and the topological complexity of their
  datasets.
- **The authors' own explanations for the null result** (Section VI-B): persistent
  homology only estimates homology and small changes in ε change the answer; only random
  subsets were tested and may be uncharacteristic of the full languages; more principled
  topological measurements might differ; and — the line worth keeping — "any finite
  collection of strings is regular," so factors other than the ground-truth grammatical
  complexity of the dataset influence the result.
- **A property of syntactic data they flag as distinctive** (Section VI-A): for a
  well-formed string x, malformed strings are typically closer to x in L1 distance than
  other well-formed strings are. Syntactic datasets are "stringent" in a way natural data
  is not, and the authors expected this to give them small-scale topological structure
  that would blunt persistent homology.

## Generalizes

**Nesting depth has a base rate, and it is small.** The skill recommends bounding nesting
depth in six format files without ever saying what a defensible bound looks like. Knuth's
census is the only number in the corpus for that: in one large 1971 Fortran population,
98.5% of loop nests were depth 5 or less and 91.5% were depth 3 or less. It carries two
caveats in the same breath — it is Fortran control structure, not a document format, and
Ackerman and Cybenko say no equivalent study exists for modern languages or document types
— which is exactly what makes it usable: it justifies "pick a small bound and measure your
own corpus against it," not "the bound is five."

**A consistent automaton is free and worthless; a small one is NP-hard.** Anyone proposing
to learn a recognizer from a labelled corpus should be asked which they are getting. The
linear NDFA construction memorizes the sample and generalizes to nothing; the minimal DFA
is the one that would generalize and it is NP-hard to find. This is a different
obstruction from the ones `grammar-inference.md` already carries (Gold, Angluin,
Kearns–Valiant), and it bites even in the easiest setting the field has — regular
language, labelled sample, no oracle required.

**Any finite collection of strings is regular.** A one-line calibration against every
claim that a corpus, a fuzzing seed set, a training set or a test suite tells you the
*class* of a format. It applies to everything in `grammar-inference.md`'s corpus-mining
section.

**Finite precision is a bound on a learned recognizer that its accuracy does not reveal.**
A network standing in for a recognizer over a nested format holds its stack in
bounded-precision real-valued state, so its effective depth limit is a property of the
arithmetic and not of the format. It will therefore diverge from the real parser at some
depth, and no classification accuracy measured on typical inputs will show where.

**A negative result that stops a recommendation.** Dataset topology is not currently a
predictor of how hard a language is to learn: on these six languages it did not track
grammatical complexity, it did not track minimal-automaton state count, it was not stable
across the smoothing parameter, and it did not even reduce monotonically through the
network the way prior work on non-syntactic data reports. That is worth recording so
nobody in a later audit reaches for it.

## Specific

The topology apparatus is specific and did not pay off here: persistent homology, LLE
projection to two dimensions, the ε-thresholded Betti estimates, and ω as a sum of Betti
numbers. The group-theoretic correspondence is elegant and changes no audit action —
knowing that the first Betti number of Dyck-k is k tells an auditor nothing about a
bracketed format that "count the bracket types" does not. The six benchmark languages are
toys chosen because their minimal automata are known; nothing about D1, D2 or the Tomita
grammars transfers to a real format. The individual per-layer ω figures in Table III
support nothing beyond the non-monotonicity observation.

## Audit actions

- When recommending a nesting-depth bound, propose a small one and cite a base rate rather
  than picking a number: 5 covered 98.5% and 3 covered 91.5% of nests in Knuth's Fortran
  population. Then recommend the project measure its own corpus, and say why — the only
  published census is fifty-plus years old and about a different kind of artifact.
- Where a format's grammar bounds nothing, measure the maximum and 99th-percentile nesting
  depth of the deployed corpus and report the gap between that and the parser's actual
  limit (a recursion limit, a stack size, a configured maximum). The gap is the
  accepted-language surplus in the one dimension that is cheap to measure.
- When someone proposes learning a recognizer or filter from labelled data, ask whether
  the artifact is a consistent automaton or a small one, and say that the first is
  linear-time to build and generalizes to nothing while the second is NP-hard. Ask the
  same of any tool that reports "we learned an automaton from your traffic."
- Refuse any inference from a corpus to a format's grammar class. Any finite collection of
  strings is regular, so the corpus cannot witness the class of the language it was drawn
  from, in either direction.
- Where a neural model is deployed as a filter in front of a parser for a nested format,
  ask for its behavior as a function of nesting depth specifically, and treat the depth at
  which it diverges from the parser as a differential (`differentials.md`). Bounded
  precision, not training data, sets that depth.

## Rules

Rule 1, mostly through the nesting-depth material: an unbounded depth in the grammar is
computational power the deployed corpus does not use, and the base rate is the evidence
for weakening the format rather than hardening the parser. Rule 3 secondarily, through the
learned-recognizer-as-second-parser case that `grammar-inference.md` already frames — the
finite-precision depth limit is a concrete axis along which that differential opens.

## Limits

- Exploratory and explicitly preliminary; the authors describe the paper as a starting
  point and the experiments as "a preliminary series of preliminary experiments."
- Six toy languages, 5,000 samples each, one network architecture, one embedding method.
  The negatives are perturbations of one to seven characters of the positives, so the
  negative set is a ball around the positive set rather than the complement of the
  language — a result about separating those two sets is not a result about recognizing
  the language.
- Average accuracy of about 92.0% is the classifier's quality, not evidence of a learned
  grammar, and no per-language accuracy is broken out.
- Betti numbers are estimates, from a 2-D LLE projection followed by an ε threshold. The
  authors state that ω can appear to be zero when ε is set too high and that such
  estimates should be discarded — which applies to their own Tomita 3 entry of 0 at ε =
  0.05.
- The Knuth data is a 1971 census of FOR-loop nesting in Fortran programs, at second hand
  through this paper. It is not a document-format measurement, not a modern one, and the
  authors say no modern equivalent exists. Do not present it as a measurement of any
  format.
- No result here is about the class or the accept-set of any real format, and nothing in
  the paper supports using a neural network as a recognizer.
- Terminology slip to avoid inheriting: Section V twice calls Dyck-2 context-sensitive and
  summarizes the section as relating context-sensitive languages to topology, while the
  theorem it cites is Muller–Schupp on *context-free* word problems and Dyck languages are
  context-free. Say context-free.

## Existing coverage

`grammar-inference.md` is the file this belongs to and already covers most of the
surrounding ground: Gold's 1967 result, Angluin's approximate fingerprints, Kearns–Valiant
reducing PAC-learning DFAs to Diffie–Hellman, what each method produces, a "Sequence
models" paragraph saying an RNN, LSTM or transformer trained on captured inputs is corpus
mining with a different hypothesis space and that the accept-set cannot be read off the
model, and "A learned recognizer is a second parser" with the required direction and the
Bayes-ceiling-as-scoping-finding argument. Three things here are not in it: the
consistent-NDFA-linear versus minimal-DFA-NP-hard split, the finite-precision bound on a
learned stack's depth, and "any finite collection of strings is regular." The negative
topology result would be a short addition to the same section, as a line that closes off a
direction. Nesting-depth bounds are recommended without a base rate in
`format-design.md:192`, `json-format.md:92`, `cbor-format.md:75`, `zip-format.md:112`,
`multipart-format.md:68` and `asn1-format.md:81`, with `filters-and-detectors.md:96`
listing depth among the counts to measure, `python-idioms.md:58` and
`javascript-idioms.md:45` giving the language-level limits, and
`grammar-classification.md:51` warning against classifying a format by its
implementation's depth cap — so the Knuth base rate has one natural home in a topic file
with the rest pointing at it. Dyck languages, Tomita grammars, persistent homology and
group word problems appear nowhere in the tree.
