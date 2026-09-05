# wood-inference-slides-2015

## What it is

The 25-slide companion deck to Kerry Wood and Richard Harang's "Grammatical Inference and
Language Frameworks for LangSec" (`wood-grammatical-inference-2015`), whose material is
already in `grammar-inference.md`. The authors describe it as mostly a survey: models of
learning, models of teaching, pattern languages and elementary formal systems as their two
favoured formalisms, and a small amount of initial experimental work. The motivating
premise is stated on the second slide — inferring grammars is difficult, but rewriting all
the existing code to use LangSec is probably harder.

## Claims and figures

- The framing diagram, which is the deck's clearest asset: Σ* is all possible messages, L'
  is the messages the code actually accepts, and L is the messages it was meant to accept.
  "Trouble begins when we mean to define a recognizer for L, but actually define one for
  L' (and don't know it)."
- The taxonomy of what evidence a learner has: positive examples only; positive and
  negative examples labelled, called complete presentation; membership queries against an
  oracle; equivalence queries against a teacher that returns a counterexample; and
  compressed or simple examples, meaning the minimum set that identifies the grammar.
  Alongside it, the models of learning: Gold-style identification in the limit, fixed-time
  identification, finite identification, and PAC.
- The mapping the deck makes from security tasks to learning models: supervised learning
  needs PAC with positive and negative examples; anomaly detection type 1 (learn L') needs
  PAC with positive examples; type 2 needs PAC with noisy positive examples; fuzzing is
  learning with an oracle; unsupervised clustering is PAC with positive examples in a
  mixture setting.
- Pattern languages: constants over Σ with variables substituted by substrings; a pattern
  is *regular* if each variable appears at most once. The good — they look like regular
  expressions, Angluin showed them learnable, and Lange and Wiehagen have a simple though
  inconsistent algorithm. The bad — membership is in general intractable, they do not in
  general map onto Chomsky classes (though regular patterns encode regular languages),
  they are not closed under union, and PAC learnability is bad.
- Elementary formal systems as a logic-programming analogue, with a table mapping
  syntactic restrictions on clauses to Chomsky classes: variable bounded gives recursively
  enumerable, length bounded gives context-sensitive, regular gives context-free,
  right/left linear gives regular. Pattern languages are the single-clause case. A second
  table adds inferability columns — Gold inferable, and hereditary polynomial-PAC
  inferable — over LB-H-EFS(m,k) classes; context-free and regular are polynomial-PAC
  inferable where context-sensitive is not.
- Experiment 1: Lange and Wiehagen's algorithm applied to anonymized weblog data from a
  live system, batched by endpoint. Three POST endpoints with 83,199 / 2,366 / 204,950
  samples and two GET endpoints with 6,464 / 3,096 samples.
- Experiment 2: the same algorithm applied to AFL's JPEG corpus, with Zalewski's AFL doing
  test-case generation. Three seed families with 25, 12 and 12 samples, yielding patterns
  the deck reports as (504,117), (260,0) and (170,80). The recovered patterns are shown as
  hex with `_xN_` variables interleaved.
- The hypothesis behind both: most data in the wild comes from simple grammars, so a
  protocol may claim a large complex grammar while most messages belong to simpler
  sub-grammars or unions of them, and classifying messages first is a good place to start.
- The backup slides collect the hardness results: finding minimal DFAs from positive and
  negative examples is NP-hard (Gold '78, Angluin '78); approximating a minimal target DFA
  to within any finite polynomial factor is NP-hard (Pitt and Warmuth '93); DFAs are
  cryptographically hard to learn from labelled examples, since a weak learner implies a
  polynomial advantage in recovering the least significant bit of an RSA plaintext (Kearns
  and Valiant '94); learning DFAs in polynomial time from arbitrary data requires
  membership *and* equivalence queries, extending to a small subset of CFGs (Angluin '88).
  A further backup slide answers four questions in the negative — provably interoperable
  stacks (no, CFG equivalence is undecidable unless both are known deterministic, citing
  Sassaman et al. 2013 on X.509 forgeries), behavioural malware detection before the
  behaviour happens (no, halting), a generalizing classifier learned from good and bad
  traffic (no, per Kearns and Valiant), and validating well-formedness first (probably not
  fast enough, since most network protocols are stronger than context-free per Davidson et
  al. 2009, and parsing context-sensitive grammars can be NP-hard per Satta 1992).
- Future work: instrument binaries via fuzzing, lift and decompile to identify grammars,
  learn "low hanging fruit" grammars, build an input normalizer or firewall from a
  recovered grammar, and use EFS to define protocols that adhere to specific classes by
  construction.

## Generalizes

The L / L' / Σ* framing generalizes and is the most reusable thing on the slides, but it
is the same object `SKILL.md` already handles by distinguishing what the specification
permits from what the implementation accepts. The evidence taxonomy generalizes and is
already in the tree in more useful form.

The security-task-to-learning-model mapping is the one thing that is arguably not in the
tree: it tells you which negative results bite a *proposed* inference effort, given what
data the proposer has. An audit that meets "we will learn a filter from our good traffic"
can answer that this is PAC from positive examples only, and say which theorem closes it.

## Specific

The weblog and JPEG sample counts, the EFS class tables, and the Lange-Wiehagen
algorithm's behavior. All of it is one lab's initial work on two corpora.

## Audit actions

Nothing the corpus lacks. One question worth keeping: when someone proposes to infer a
grammar, ask what evidence they have — positive only, labelled, or an oracle — before
discussing algorithms, because the evidence decides what is possible and the algorithm
does not.

## Rules

Rule 1 indirectly: the class of the *inferred* artifact matters as much as the class of
the format, and general patterns give an NP-complete membership test that must not be put
on an input path.

## Limits

- A survey deck, self-described as not comprehensive, with initial results the authors
  qualify as "small amount".
- The experiments are demonstrations. No accuracy, no false-positive rate, no validation
  against a known grammar, and no claim that the recovered patterns are correct — only
  that the algorithm produced them.
- The weblog data is anonymized and from one live system; the JPEG work is one fuzzer
  against one library. Neither supports a base rate.
- "Most data in the wild comes from simple grammars" is labelled a hypothesis on the slide
  that states it, and nothing in the deck tests it.
- Lange and Wiehagen's algorithm is described by the authors as simple *but inconsistent*.
- The hardness results in the backup slides quantify over classes, not over one
  deployment; `grammar-inference.md` already has the caution against reading them as
  "inference is impossible".

## Existing coverage

Covered. `grammar-inference.md` opens with exactly this evidence split — positive data
only, informant, queries — and carries Gold's 1967 result, the observation that everything
working in practice uses the implementation as an oracle, Angluin's
approximate-fingerprints result, CFG equivalence blocking the Minimally Adequate Teacher,
and the caution that the negative results quantify over classes. Its "What each method
actually produces" section states the two pattern-learner traps the deck's experiments
illustrate: a pattern cannot be longer than the shortest string in its input so the corpus
must be batched by message type or endpoint first, and regular patterns give regular
languages with polynomial membership while general patterns give an NP-complete membership
test. Its Sources cites this paper for the pattern-language classes and their membership
complexity and for AFL recovering JPEG structure from libjpeg. The Kearns and Valiant
result reaches the tree through `curley-posthoc-inference-2016` instead.

**Verdict: does not clear the bar.** The paper is already mined for everything operational
here; the deck adds figures and a mapping table, and no new audit action.
