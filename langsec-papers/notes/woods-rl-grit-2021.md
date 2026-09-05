# woods-rl-grit-2021

## What it is

Walt Woods (Galois), LangSec / IEEE SPW 2021, DARPA-funded under HR0011-19-C-0073. RL-GRIT
recasts grammar inference as reinforcement learning in order to reach structures existing
inference cannot express. The motivating problem is the de facto format: for something as
widely written as PDF, the language actually emitted by the ecosystem is not the
specification's, and a description derived from real examples is what tells you what a
preprocessor sitting in front of an application must accept. The method sidesteps grammars
and learns a *parser*: bottom-up, repeatedly merging adjacent atoms, with the immediate
reward being the log frequency of the atom a merge produces, so the preferred parse is the
one whose atoms carry the least information and whose structure carries the most. Three
action types are available — a plain merge (concatenation), an *anchored* merge whose
result keeps one constituent's representation (Kleene-star role, and the mechanism that
makes type recursion possible at all), and a *subgrammar replacement* merge that replaces
one constituent with a symbol outside the input alphabet (alternation role). Evaluated on
Simple-JSON (`S -> '{' ('a'|'b'|'c'|S+) '}'`), on Simple-JSON embedded in a stream of
random noise, and on 1000 dictionaries extracted from real PDF files.

## Claims and figures

- **The gap being addressed (§I, §II-C).** Existing inference is either regular-language
  learning or NLP constituency parsing. Constituency parsing cannot express data-type
  recursion because atoms only grow through a parse, so the inner `{a}` and outer `{{a}}`
  of a nested structure necessarily get different types even though the grammar says they
  are the same production.
- **Simple-JSON (§IV-A).** The learned parser recovers the `{G}` building block and
  detects its recursive application on held-out strings. Woods states this has not been
  achieved by other groups, attributing the gap to state-of-the-art methods targeting
  regular or natural languages rather than the context-free range.
- **Simple-JSON in noise (§IV-B).** Alphabet grows from 3 symbols to 28; each sentence is
  prefixed and suffixed with 5–20 random characters from lowercase letters plus braces, so
  fragments like `{a` appear in the noise. With no context atoms the parser learns the
  high-frequency merge `}{` before the `{G}` block and produces a bad parse. With two
  context atoms on each side a partial ordering is learned and some `{G}` atoms appear —
  but the extra context also let the parser find parses that score *higher* under the
  reward function while using *less* type recursion.
- **PDF dictionaries (§IV-C).** 1000 dictionaries, 128,380 characters total, 50 held out,
  two context atoms per side. The parser recovers `~INT~ ~INT~ R` — PDF's indirect object
  reference — in association with the `/Length` key, and one nested dictionary `<<~G~\n>>`
  following `/ExtGState`. It also learns `~INT~.~INT~` for a float. Woods says of a third
  example that it "did not pick up much meaningful structure otherwise", that `/ExtGState`
  was parsed correctly in one figure and not in another because the context atoms
  differed, and that `/Length` itself was split in two for reasons he cannot attribute
  between undertraining and the reward function.
- **The visible-demarcation limit (§IV-A).** The type system the action set provides
  requires visible control atoms such as `{` to anchor content atoms such as `a`. As the
  cost of producing explainable grammars where each production is tied to precise input
  atoms, the system "can only express languages with a visual demarcation of different
  regions"; Woods compares this to visibly pushdown languages (Alur and Madhusudan) and
  accepts it on the grounds that most data formats tag their union types, while naming it
  as a limitation of the approach as presented.
- **No unique target (§IV-A).** Learned parsers come out left-biased on some runs and
  right-biased on others, because there is no single grammar accepting a given set of
  strings — only a family of grammars that are configurations of the same acceptance
  machine.
- **Metaparameter sensitivity (§IV).** The reward weights αanchor and αsubgrammar "had a
  large impact on the results", and the values used differ by nearly two orders of
  magnitude between the toy and the real format: 0.4 and 0.5 for the Simple-JSON datasets,
  0.008 and 0.01 for PDF dictionaries.
- **Frequency is policy-dependent (§II-E2).** The reward needs the frequency of an atom,
  and that is not well defined independently of the parse: for input `{{a}}`, the count of
  `{G}` could be 1, 2 or 4 depending on the policy. The algorithm estimates against the
  neighbourhood of the current policy rather than measuring, which Woods calls "a very
  rough estimate" that "works well enough in practice".
- **Cost and artifact (§II-E, §VI).** The learned parser runs in O(N log N). The parser
  plus its training data implements a well-defined grammar, but not a human-readable one;
  converting it into a readable grammar is future work.
- **Explicitly a proof of concept (§I).** "Since we are pursuing qualitative insights, we
  do not focus on many metrics in this particular work."
- **Prior art as characterised (§V).** RPNI needs negative examples, cannot use
  statistical information, and generalises poorly when the training set is not
  characteristic. LearnPADS used minimum description length on log and record formats and
  could not handle recursive structures. S-DIORA is the constituency-parsing state of the
  art but cannot reliably distinguish `AB` from `BA`, since its compound embedding is a
  linear combination of constituents, and offers no way to reward or even identify an
  anchor-style merge.
- **Future work (§VI).** A context-sensitive action would read an integer as a length
  field and consume that many following atoms; taint tracking through a parser binary
  could supply reward signal that aligns the learned grammar with the semantic layout of
  files.

## Generalizes

The visible-demarcation limit is the transferable result. An inference method of this
shape recovers only the structure a format marks in band with distinguishable delimiters;
a format whose structure is carried by lengths, offsets, or out-of-band type information
is out of reach, and supplying that is named as future work rather than claimed as a
result. That is a direct scoping answer to "can we just infer the grammar from our
corpus?" — the answer depends on how the format under audit marks its structure, and the
length- and offset-driven formats are exactly the ones the corpus already treats as the
hard case.

The noise experiment is the transferable calibration. Widening the alphabet from 3 to 28
symbols and adding 10–40 characters of surrounding junk was enough to make the
highest-scoring parse the wrong one on a format that had been learned cleanly. Real
corpora are the noisy case, and a demonstration on a clean single-message-type corpus does
not carry over.

Frequency- or compression-based objectives optimise for description length, not for
correctness, and the two demonstrably diverge here: adding context let the learner find a
parse that scored better while using less of the real structure. Any inference deliverable
whose quality is argued from a fit statistic needs that caveat stated.

Non-uniqueness is worth carrying into any comparison of an inferred artifact against a
specification. A corpus admits a family of grammars and a learner returns one of them, so
a shape difference between the inferred description and the written grammar is not by
itself a difference in the accepted language.

## Specific

The RL machinery is method internals with no audit consequence: the convolutional agent
and its sliding-window evaluation, procedural rotation-based embedding composition, the
spatial rather than temporal discount factor over parse-tree edges, the pairwise DDPG
loss, AdaBelief, dueling heads, residual blocks, and the frequency estimation algorithm.

Simple-JSON, its generator's 0.6^D branching, and all dataset sizes are this paper's
apparatus. The PDF results are about PDF's *dictionary* sublanguage in isolation — 1000
extracted dictionaries, not documents — and say nothing about PDF's file structure,
cross-reference tables or streams.

## Audit actions

- When someone proposes recovering a grammar from a corpus with a learner, ask first
  whether the format marks its structure with visible delimiters. If the structure is
  length- or offset-driven, say that published methods of this kind do not reach it and
  that the artifact will describe only the delimiter-visible surface.
- Ask what the deliverable actually is. A trained parser plus its training corpus is not a
  readable grammar: it cannot be reviewed, diffed against a specification, or handed to a
  maintainer to own. State that as a cost of the recommendation.
- Ask what the evaluation corpus looked like. A result on a clean corpus of one message
  type does not transfer to production traffic; batching a corpus by message type or
  endpoint before inference is the standing advice, and this paper's stream experiment is
  an independent demonstration of why.
- Do not accept a reward, compression or fit score as evidence that an inferred structure
  is the right one.

## Rules

Rule 1, indirectly: the material bears on what can be recovered when a format has no
written grammar — SKILL.md's finding #1 — and the visibly-pushdown observation ties the
set of structures reachable by inference to a language class, which is the same move Step
2 makes about the format itself.

Rule 3 only by way of motivation: Woods proposes inferring one grammar from files that
produce a parser differential and another from files that do not, and comparing them to
localise the differential. That is a proposed technique, not a result — the paper does not
do it.

## Limits

- Proof of concept, and says so. No accuracy, precision, recall, coverage, or held-out
  metric is reported for any dataset. The results are example parses in figures.
- The one real-world dataset is PDF dictionaries, and the honest summary is three
  recovered patterns — an object reference, one nested dictionary, a float — with the same
  parser failing on `/ExtGState` under different context and splitting `/Length` in two.
- Positive data only; no negative examples, so nothing bounds the inferred language from
  above.
- Two of the three datasets are synthetic and generated by the author from a grammar he
  wrote.
- No head-to-head comparison against RPNI, LearnPADS or S-DIORA on the same data; the
  related-work claims are argued from the algorithms' designs, not measured.
- Nothing about scale: the largest corpus is 128,380 characters.
- Cannot express context-sensitive constraints such as length fields at all; named as
  future work.
- Results are sensitive to metaparameters that were tuned per dataset, so nothing here
  supports a claim about what the method would do on an untuned new format.

## Existing coverage

`grammar-inference.md` covers this whole area and this paper is another instance of one
row in it. Specifically: Gold's theorem for the positive-data-only setting; "What each
method actually produces", where corpus mining yields an under-approximation safe for
enforcement and unusable as a specification; the sequence-models paragraph, which already
says a trained model is corpus mining with a different hypothesis space and that you
cannot read the accept-set off it; the batching advice ("the corpus has to be batched by
message type or endpoint first"); "A learned recognizer is a second parser" for the
deployment case; and "Which direction the approximation runs". The file's Sources already
carry Curley and Harang, Wood and Harang, and the Arlington PDF model.

Nothing in `references/` mentions visibly pushdown languages — grep returns no hits — and
nothing states the visible-delimiter precondition on what corpus-only inference can reach.
That is the one thing in this paper the corpus cannot already say.

`pdf-format.md` routes machine-readable-model questions about PDF to
`grammar-inference.md` already.

**Verdict: does not clear the bar as a citation.** One sentence of calibration in
`grammar-inference.md`'s corpus-mining material — that methods of this shape recover only
structure the format marks with visible delimiters, and that the published real-format
result is a handful of patterns out of PDF's dictionary sublanguage — is the most this
supports. The RL apparatus changes no audit action.
