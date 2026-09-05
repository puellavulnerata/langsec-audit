# curley-posthoc-slides-2016

## What it is

The eighteen-slide deck for Sheridan Curley and Richard Harang's (US Army Research
Laboratory) SPW 2016 paper "Grammatical Inference and Machine Learning Approaches to
Post-Hoc LangSec." Roughly half is a tutorial on grammatical inference — grammars as
tuples, the Chomsky hierarchy, and the three questions it poses (what language does a
grammar produce, are two grammars equivalent, can a grammar be learned from samples) —
followed by the negative learnability results. The rest is the experiment: a three-layer
character LSTM trained on URIs from one server's Apache access logs, given no knowledge
of RFC 3986, asked to predict the HTTP response class each URI produced.

The deck's own results slide is an image and carries no numbers in its text. The figures
live in the companion paper, `langsec-papers/spw16/papers/curley-posthoc-inference.pdf`,
which is in the corpus and has no note of its own; the figures below are cited to it by
section and table, and everything substantial in it is already worked into
`grammar-inference.md`. Treat this note as a note on the deck plus a pointer to where the
paper's numbers are recorded.

## Claims and figures

Deck-only material:

- Positive learnability results are named with an example the paper only cites. Angluin's
  pattern languages, with the worked case Σ = {0,1} and p = 1x₁01x₂x₃, giving 110111,
  100111 and 100101 in L(p); the slide notes this is a restricted language and that
  equivalence over it is still NP-hard. And Clark's non-terminally separated languages
  learned by the Omphalos algorithm, characterized on the slide as giving exact results,
  being very slow, and possibly not converging in reasonable time.
- The LangSec consequences slide: because grammars cannot generically be learned, you
  cannot determine whether one parser's grammar is equivalent to another's, you cannot
  enumerate all safe or bad strings for a parser, and you cannot learn all parsers with
  one method — therefore parsers must be restricted low on the hierarchy, which the slide
  concedes "can be difficult given existing practices."
- The "Learning vs Recognition" framing is the deck's clearest contribution and is put
  more sharply here than in the paper: exact learning builds sentences from parts using
  rules, machine learning builds a recognizer from the alphabet and the samples, and
  machine learning "can recognize unlearnable languages."
- Results summary slide: recognition rate for grouped URIs above 99%, training is time
  consuming, practical use requires faster identification, and "false positive rate
  high."
- Future work slide: derive entropy-based rules to construct a quicker decision machine,
  and "test for vulnerability to malicious training — robustness of result determines
  efficacy." Both are proposals, not results.

Figures, all from the companion paper:

- Table I. Ungrouped response codes: Bayes accuracy 0.9421 against empirical 0.8858 over
  all 830,237 test records, and Bayes 0.9973 against empirical 0.9536 over the 100,546
  novel ones. Grouped into handled / bad request / server error: Bayes 0.9990 against
  empirical 0.9936 on all records, and 0.9998 against 0.9950 on novel ones.
- Section IV-A. One week of Apache logs from a single server offering a small collection
  of J2EE services, June 2013, rotated every twelve hours, with the last twelve hours
  held out; 6,398,612 training entries.
- Section IV-B. The generative model reaches 0.564 bits per character against a
  character-frequency baseline of 3.7611 and a uniform baseline of 6.6724 over 102
  characters.
- Table II, the grouped confusion matrix on novel URIs, is the number the deck's "false
  positive rate high" slide fails to convey, and it points the other way. Of 99,997
  handled requests, 3 were labelled bad. Of 511 bad requests, 40 were labelled bad and
  471 were labelled handled. All 37 server errors were labelled handled. As a filter this
  model blocks essentially no legitimate traffic and catches under 8% of bad requests.
  The paper attributes 221 of the 471 misses to URIs that appeared under both labels
  because the deciding information was in cookies the URI does not carry.

## Generalizes

The learning/recognition distinction. Gold, Angluin, Valiant and Kearns quantify over a
*class*; a deployment needs a recognizer for one language, and that is reachable by
methods the theory says nothing about. This is why "grammatical inference is impossible"
is a wrong answer in a room where something useful was available.

The direction of a learned filter's error matters more than its accuracy. Table II is the
demonstration: an accuracy of 0.9950 coexists with a miss rate above 90% on the class the
filter exists to catch, because the classes are wildly imbalanced. Any filter
recommendation needs the confusion matrix, not the headline number.

A classifier trained on a production system's response codes learns what that system did,
not what is malicious; its labels encode the deployed accept-set including its bugs.

Poisoning is a live question for any recognizer trained on production traffic: whoever can
put traffic into the training window can move the accept-set. The deck raises it as future
work, which is the honest status.

## Specific

URIs, one server, one week, one J2EE application stack, 2013. The class-level arguments —
that the class of URI languages has neither finite thickness nor finite elasticity — are
general to URIs; the accuracy figures are about that server and nothing else. Response
codes as labels is an artifact of using access logs, and it makes "valid" mean "this
server handled it" rather than "conforming to RFC 3986." The Chainer/Adam/dropout/512-unit
details are 2016 implementation specifics.

## Audit actions

- When a learned filter is proposed in front of a parser nobody can fix, ask for the
  confusion matrix rather than the accuracy, and check the direction: the filter must
  reject strictly more than the parser behind it. Curley and Harang's own matrix fails
  that test, which makes it a useful calibrating example rather than a supporting one.
- Ask what the training labels mean. Labels harvested from a production system encode
  that system's behaviour, not the specification's.
- Ask who can write into the training corpus, over what window, and what happens on
  retraining.
- Where a learned recognizer's achievable accuracy is bounded below one, the bound is
  telling you the recognizer's view of the input is incomplete. Find the missing state;
  here it was cookies. `session-languages.md` is the routing.

## Rules

Rule 1, in the deck's own conclusion that parsers must be restricted low on the
hierarchy. Rule 3, in that a learned filter placed in front of a parser is a second
parser whose accept-set cannot be read off and compared with the first's, so every
disagreement between them is residual risk.

## Limits

- The deck contains no numbers in its text; its results slide is an image. Every figure
  must be cited to the paper.
- The deck's "false positive rate high" is unsupported by, and read literally contradicted
  by, the paper's own confusion matrix. Do not repeat it; the load-bearing failure is in
  the other direction.
- Nothing here extracts a grammar. The paper says explicitly that it does not infer one,
  and that DFA extraction from the trained network is future work.
- One server, one week, one application. No adversarial evaluation, and no test of
  robustness to poisoned training data despite the deck naming it.
- The theoretical half surveys Gold, Angluin, Valiant, Kearns and Valiant, and Clark;
  none of it originates here.

## Existing coverage

`grammar-inference.md` already carries this work in depth and cites it in its `## Sources`
block: that the negative results quantify over the class, URIs failing finite thickness
(via the string `/`) and finite elasticity, Kearns and Valiant closing the PAC escape
through the Diffie-Hellman assumption, the roughly 95% and 99% accuracy figures with
their Bayes ceilings, the 0.564 bits per character against a 3.76 baseline, the section
"A learned recognizer is a second parser," and the Bayes ceiling as a scoping finding
including the 221-of-471 cookie ambiguity.

Two things are not in `references/` anywhere (grepped). First, the *direction* of the
confusion matrix — that the recall on bad requests, not the accuracy, is the number a
filter recommendation stands on. Second, any treatment of training-data poisoning; the
grep for poison, adversarial and training data returns only Angluin's adversarial oracle
in `grammar-inference.md` and an unrelated line in `lua-idioms.md`.

`filters-and-detectors.md` holds the filter-versus-consumer relation that the filter
recommendation depends on.
