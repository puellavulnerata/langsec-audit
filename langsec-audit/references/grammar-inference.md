# Recovering a grammar you were not given

Read this when Step 1 or Step 4 finds no written specification — the finding #1 case — and
before recommending that anyone derive one from traffic, from a corpus, or from the
implementation. Something can usually be recovered. What matters for the report is which
of several very different things you get, because they support different claims.

## The result depends entirely on what you can ask

Inference splits on the kind of evidence available, and the split decides what is possible
at all:

- **Positive data only.** Inputs known to be valid: captured traffic, a regression corpus,
  log files, the files in a directory.
- **Positive and negative data**, each labelled — an *informant*.
- **Queries.** Something will answer "is this string in the language?" on demand. The
  implementation itself is such an oracle.

Gold's 1967 result is the fact to carry into any conversation about this: no class
containing all the regular languages is identifiable in the limit from positive data
alone. The negative result reaches all the way to the bottom of the ladder, not just to
the interesting rungs. So a grammar derived from a corpus of valid inputs is not the
language, however large the corpus, and cannot be made into the language by collecting
more of it. That is a theorem and not a limitation of anyone's tool.

Restricted classes escape this. Wood and Harang, following Angluin, note that pattern
languages *are* inferable from positive data alone, and that finite languages up to
context-sensitive can be learned in the limit by finite EFSs — so "positive-only is
hopeless" is too strong as stated. What holds is narrower and still decisive: the classes
with positive-data guarantees are defined by thickness and elasticity properties that real
formats do not have, and regular pattern languages sit orthogonal to the Chomsky hierarchy
rather than inside the rung a format occupies.

So the methods that work on real formats work by leaving the positive-only setting. L\*
has membership queries and counterexamples; a fuzzer has the program's own accept or
reject. Both use the implementation as the oracle — which is why they work, and why what
they produce describes the implementation rather than the format.

## Queries do not rescue the class either

An oracle fixes this for regular languages and for nothing above, and the two reasons are
worth keeping straight before recommending L\* or anything shaped like it.

- **Equivalence queries are not answerable for context-free grammars.** CFG equivalence is
  undecidable, so the Minimally Adequate Teacher that makes L\* work one rung down has no
  implementation here. What exists at this rung are approximations of a MAT, and the
  approximation is where the guarantee went.
- **Angluin's approximate-fingerprints result.** For nondeterministic finite acceptors,
  context-free grammars, and DNF/CNF formulas, an adversarial oracle can answer every
  equivalence query with a counterexample that eliminates only a superpolynomially small
  fraction of the class, and can keep doing so superpolynomially many times without
  running out of hypotheses. Exact learning in polynomial time is blocked even given a
  perfect oracle. This is not the oracle being unavailable; it is the oracle being
  unhelpful.

Both bite the same way in practice. The equivalence query gets replaced by "generate a few
thousand tests, and if none disagree, call it equivalent," which makes the learned
automaton a hypothesis with a test suite behind it. Say that in the report, in those
words, rather than "we learned the state machine."

## The negative results quantify over the class

Gold, Angluin and everything built on them are statements about learning a *class*: the
algorithm must succeed on every language the class contains, including the infinite and
pathological ones that are in it only because no definition excluded them. That is a far
stronger demand than an audit ever makes, which concerns one format, in one deployment.
Conflating the two is why "grammar inference is impossible" gets said in rooms where
something useful was available.

Curley and Harang's demonstration is the one to reach for. URIs are context-free in
general — RFC 3986 constrains each component's character classes and shape, but bounds no
component's length, so the candidate class stays infinite — and it fails both standard
positive criteria outright. It has no **finite thickness**: the string `/` is a member of
every candidate URI language, so observing it narrows nothing, and a class where a string
sits in infinitely many languages cannot be narrowed at all. It has **infinite
elasticity**: let each w_n be a path element of length n and each L_n a URI set whose
first path segment is shorter than n, and every prefix of the sequence lies inside L_n
while w_n does not. Take care with what those two facts do: finite thickness and finite
elasticity are *sufficient* conditions for positive-data inferability, so failing them
removes the guarantee rather than proving the class unlearnable — the conclusion rests on
Gold's superfinite result, which the class also falls under. Kearns and Valiant then close
the probabilistic escape as well — PAC-learning DFAs is cryptographically hard, reducible
to the Diffie-Hellman assumption, so PAC-learning any class containing them is at least
that hard.

A three-layer character LSTM then learned the URIs of one Apache server anyway: novel URIs
— ones absent from training — classified into response classes at about 95% against a
Bayes ceiling near 99.7%, rising to roughly 99% once response codes were grouped, and
compressed generatively to 0.564 bits per character where the character-frequency baseline
is 3.76. The conclusion to carry into Step 2: the URI language *as deployed on one server*
does not use the expressive power its class allows. Deployed formats are usually like
this. A class is a worst case for a format, and the accept-set actually exercised can sit
far below it — that gap is where every practical inference result lives, and it is also
the gap a restriction-to-a-defined-subset recommendation is proposing to make explicit.

## What each method actually produces

**Mining a corpus** — pattern learners, template extraction, "we have a year of pcaps."
You get an under-approximation: a description every observed input satisfies, certainly
excluding valid inputs nobody happened to send. Under-approximating is the safe direction,
which makes the result usable as an enforcement whitelist and unusable as a specification.
Say which one you are recommending. Two traps. A pattern learner cannot produce a pattern
longer than the shortest string in its input, so one short input collapses the result to a
single variable and the corpus has to be batched by message type or endpoint first. And
the inferred description has a class of its own: regular patterns, where each variable
occurs once, give regular languages with polynomial membership; general patterns give an
NP-complete membership test, which is not a thing to put on an input path. Rule 1 applies
to the artifact you infer as much as to the format you inferred it from.

**Automaton learning** — L\*, LearnLib, Tomte. Applies to the session language rather than
the message format; `session-languages.md` is where it is routed from and holds the
operational requirements. It inherits the limit of its oracle: the machine is bounded by
the input alphabet, so messages the harness cannot send are transitions that cannot be
discovered.

**Sequence models.** An RNN, LSTM or transformer trained on captured inputs is corpus
mining with a different hypothesis space, and inherits the caveats above plus one of its
own: you cannot read the accept-set off the model. Two numbers are still worth asking for,
because they say different things. Compression — bits per character against a
character-frequency baseline — measures how much structure was found, and a large gap is
evidence the format is far simpler than its class. Classification accuracy measures
whether the model can stand in for a recognizer, and belongs beside a ceiling (below).
Extracting a finite-state machine from a trained network is an established line of work,
and it is the artifact to ask about if the goal is a filter, since a DFA can be inspected,
diffed against a specification and deployed cheaply where the network cannot. Treat it as
a direction rather than a deliverable: Curley and Harang propose it for their own LSTM as
future work, note the extraction methods may not be robust enough to yield a minimal or
unambiguous machine, and set the bar at extracting *enough* of one to be useful — their
worked hypothetical is a machine catching 80% of malicious requests, well below the
network's own rate.

**Fuzzing.** A coverage-guided fuzzer is a language learner nobody labels as one. It
searches for inputs that reach new code, and reaching code is what being in the accepted
language means. Started from the string `hello` against libjpeg, AFL produces recognizable
JPEG structure — the format recovered from its recognizer, with no knowledge of the format
anywhere in the loop. The corpus a run leaves behind is therefore a sample of the
implementation's accepted language, and a reasonable seed for corpus mining with the same
caveats.

**Lifting the grammar out of the parser's source.** The only method whose artifact
describes the implementation *by construction* rather than by sampling it. Zhang's work
extracts a format description from parser code by symbolic reasoning over the byte indices
the code reads and the conditions it branches on.

The by-hand version is the useful part, because an auditor can run it without tooling:
**byte-index expressions give field boundaries and endianness** — which bytes are combined
and in what order — and the branch conditions, put in disjunctive normal form, give the
shape: **disjuncts count the alternatives at that point, conjuncts count the
context-sensitivity**, since each conjunct is one more thing that must simultaneously
hold. Reading a parser this way produces the format description the project never wrote,
in the form Step 2 needs. One caution against over-claiming the automated version: a bare
equivalence query between two lifted descriptions is not a bug list. A solver reporting a
difference has reported a difference; mapping it back to an input a human can act on is
the work.

**Transcribing the specification.** The method nobody counts as inference, and the only
one that produces the *specification's* language rather than some implementation's. Where
a prose standard exists it can be turned into a machine-readable model directly: the
Arlington PDF model (`github.com/pdf-association/arlington-pdf-model`) was extracted
semi-automatically from the tables in the ISO source document and then manually checked,
covering roughly 514 objects and 3,551 keys with about 40 predicates for the relationships
the tables cannot hold. Four things carry to any format with a written standard nobody has
mechanized.

- It is not an approximation in either direction; it is the yardstick both directions are
  measured against, and what makes "this parser accepts more than the format" a statement
  with a truth value.
- Validating it against a corpus finds three things at once — errors in the model, errors
  in the standard, and places where extant data has settled on something else — and every
  difference has to be assigned to one of the three. In the PDF case a requirement that
  essentially no writer honoured was resolved by changing the standard.
- Keep it in a format that survives ordinary tooling. The PDF work evaluated a
  purpose-built DSL with editor support and rejected it for tab-separated text, because
  `grep`, `cut` and a ten-line script were how researchers actually queried the model.
- Once it exists, per-object checks are generated from it rather than hand-written, and
  claims about what the format requires cite it rather than someone's reading. Both are
  the same move as generating a parser from a grammar, one level up.

The cost is real, with the caveat that these figures are this skill's estimate rather than
the paper's, which gives no duration and makes no ownership claim: work of this kind runs
to months of expert time, it is only available where a specification exists in a
machine-processable source, and a model without an owner drifts out of step with the
standard it was derived from.

## The sub-language hypothesis

Wood and Harang's hypothesis — their word, stated in their future work and not implemented
there — is that a program nominally accepting one language accepts a union of finitely
many sub-languages, and that those sub-languages often correspond to specific code paths
in the binary. That union is not the specification's language. Step 5 finds the same fact
from the other end when it finds a fast path beside a general path.

Stated this way it also suggests what to do, and it is what they propose to try: where
sub-languages can be tied to code paths, input can be restricted to the paths known to be
safe, which is a defensible use of an under-approximation drawn from real traffic. Treat
it as a research direction rather than a technique with results behind it. The
recommendation is a whitelist in front of the existing parser, not a replacement for it,
and the report should say plainly that the residual risk is everything the corpus did not
contain.

## A learned recognizer is a second parser

The recommendation above — an under-approximating whitelist in front of a parser nobody
can fix — needs a caveat it did not have. A filter deciding which inputs reach the real
parser *is* a parser, with a smaller domain, which is exactly the object Step 5 hunts for.
Everything in `differentials.md` applies to it, and applies worse when it is a neural
network, because its accept-set cannot be read off and compared with the one behind it.
Make the recommendation anyway when the alternative is an unsecurable parser with nothing
in front of it, but make it as a differential you are taking on deliberately: name the
required direction — the filter must reject strictly more than the parser behind it, and
must never rewrite what it passes — and state that the residual risk is every disagreement
between the two.

The accuracy number is also a specific kind of claim, and its ceiling is a finding. Curley
and Harang measure against the Bayes error rate rather than against 100% because the same
URI, on the same server, returned 200, 302 or 500 depending on state the URI did not
carry: in 221 of their 471 misses the identical novel URI appeared under both a
normal-request and a bad-request label, the deciding information having been in cookies.
No recognizer over the URI alone can do better, however good the model. So when a filter's
achievable accuracy is bounded below one, that bound is telling you the recognizer's view
of the input is incomplete, and the missing part is usually session state. Go to
`session-languages.md` and find out what it is. A ceiling below one is a scoping finding,
not a model-quality finding.

## Which direction the approximation runs

Every tool that tells you something about an accept-set you were not given errs in one
direction, and a report is only sound if it says which:

- **Under-approximation.** Corpus mining, fuzzing corpora, learned filters. Everything it
  reports as accepted really is; valid inputs are missing. Safe for enforcement, unusable
  as a specification. That is all the material above.
- **Over-approximation.** Sound static analysis — abstract interpretation over a finite
  abstract state space, reasoning about every possible execution rather than observed
  ones. Nothing real is missed; things that cannot happen are reported. Safe for *absence*
  claims, unusable as a bug list.

The audit's "checked and found sound" section is an absence claim, so it sits in the
second column, and it should either rest on an over-approximating argument or be phrased
as "looked and did not find," which is a different sentence. Aldous and Might's
non-interference work calibrates what the mechanical version costs: the analysis
eliminates false negatives by construction and pays in false positives, and on the one
application they could hand-verify — chosen for having the *fewest* sources and sinks, not
the most — it proved no flow existed for 62.5% of source/sink pairs under a
context-insensitive analysis and 73.7% under a context-sensitive one. The deliverable is a
smaller pile for a human, not a clean bill — which is the honest shape of every absence
claim, and worth matching in the report's own wording. Two incidental results transfer.
The more precise analysis was also the *faster* one, because precision shrank the state
space faster than it added cost, so "we used the cheap analysis because the precise one
will not scale" is worth checking rather than assuming. And lifting the extra bookkeeping
out of the state space, to run over the finished graph afterwards, moved them from four to
six of twelve applications analysed within a twenty-four-hour budget — an improvement, not
a solution, with half the corpus still timing out. The general form is that instrumenting
the machine to answer a question about it is usually worse than answering the question
from what it produced.

## What an inferred artifact is good for

It describes the implementation, which is exactly the thing the audit did not want to
trust. Its value is therefore never authority. It is comparison:

- against the specification, where every difference is a finding in one direction or the
  other;
- against another implementation — a differential test with both accept-sets made explicit
  (`differentials.md`);
- against the previous release, which turns "did that refactor change what we accept?"
  into a question with an answer;
- as a test-input generator in both directions: strings it accepts that the specification
  forbids, strings the specification permits that it rejects.

One thing it is not good for, and worth stating in any recommendation: inference does not
find deliberately hidden behaviour. A trigger outside the alphabet you searched with is
invisible to every method here. "We learned the grammar" is otherwise heard as "we
enumerated the behaviour."

## Sort the description into what is settled and what is merely unrefuted

Chandler's protobuf work supplies a discipline for reading any observation-derived
description, and it costs nothing to apply.

Some facts a corpus establishes **permanently, from a single observation**: this field can
be absent, this field can repeat. One message showing it settles the question, and no
future message can overturn it. Other facts are only ever **unrefuted**: this field is
always present, this field never repeats, this value is always in range. A thousand
messages agreeing raises confidence and settles nothing, because the counterexample is
exactly what an attacker supplies.

So split every derived description in two. The monotone half is sound and can carry a
recommendation. The unrefuted half is a hypothesis about the corpus, and any check built
on it is a check an attacker can arrange to fail. That split is more useful than a
confidence number because it is a property of the *kind* of claim rather than of the
sample size.

The corresponding sampling rule follows: what a derived description needs is **coverage of
variation, not corpus size**. Chandler recovers field arity perfectly from about ten
messages — but only because his generator made omission likely by construction. Where a
field is optional in the specification and present in every observed message, no corpus
establishes that it is optional, however large. Ask what varies in the sample, not how big
it is.

One consequence for `protobuf-format.md`'s territory that generalizes past it: validation
is complete only relative to the fields a component's schema names. Skip-tolerant formats
surface a divergence only when someone deserializes the field in question, so two
components with different schemas over the same bytes disagree silently until one of them
looks.

## The deliverable

Where there is no specification, the strongest thing an audit can recommend is that the
grammar be written down and maintained as the artifact the recognizer is generated from;
`grammar-classification.md` has the vehicles. Inference is how you get a first draft when
the code is all there is. It is not a substitute for that draft becoming a specification
someone owns, and an inferred description nobody promotes decays into one more
undocumented accept-set, now with a tool's name attached to it.

## A number for the bound you keep recommending

Six recommendations across this tree tell an auditor to bound nesting depth and none of
them says to what. The corpus holds one measurement and it is old: Knuth's 1971 census of
Fortran programs found nesting depth of 3 or less covering 91.5% of them and depth of 5 or
less covering 98.5%. Ackerman and Cybenko, who cite it, note that no modern equivalent
exists.

Use it the way its age allows. A bound of 5 is not "the right answer for JSON in 2026"; it
is evidence that in the one population anybody measured, real documents are shallow and
the tail is thin. That is enough to make the argument an auditor actually needs — that a
depth bound costs almost nothing in compatibility — and not enough to name a number
without measuring the project's own corpus. Recommend measuring; cite Knuth for the shape
and say how old it is.

The same work supplies a calibration against a mistake this file's methods invite: **any
finite collection of strings is regular.** A corpus therefore never tells you a format's
class. It bounds what you have seen, and every method in this file inherits that limit no
matter how sophisticated the learner.

## Sources

- X. Zhang. ParDiff: Practical Static Differential Analysis of Network Protocol Parsers.
  LangSec / IEEE SPW 2024 (slides) — lifting a format description out of parser source,
  with byte-index expressions giving boundaries and endianness and DNF structure giving
  alternatives and context-sensitivity; and why an equivalence query is not a bug list.
- J. Chandler. Automatic Schema Inference from Unknown Protobuf Messages. LangSec / IEEE
  SPW 2025 — the monotone/refutable split, and coverage of variation rather than corpus
  size as what a derived description needs. His arity recovery is perfect at ten messages
  because omission was likely by construction.
- J. Ackerman, G. Cybenko. Formal Languages, Deep Learning, Topology and Algebraic Word
  Problems. LangSec / IEEE SPW 2021 — Knuth's 1971 Fortran nesting census with the note
  that no modern equivalent exists, and any finite collection of strings being regular.
  Read their Dyck-2 discussion as context-free; the paper twice calls it context-sensitive
  while citing a theorem about context-free word problems.
- J. Vanegue. Large Language Models for Software Autospecification. LangSec / IEEE SPW
  2026 (slides) — contract synthesis as a recovery method, with the authors' own
  "functionally tested, not verified", the triviality rate that decides whether a result
  means anything, and retries improving coverage rather than confident wrongness.

- S. S. Curley, R. E. Harang. Grammatical Inference and Machine Learning Approaches to
  Post-Hoc LangSec. LangSec / IEEE SPW 2016 — Angluin's approximate-fingerprints result,
  the URI class failing finite thickness and infinite elasticity, Kearns and Valiant
  closing the PAC escape through the Diffie-Hellman assumption, the character LSTM that
  learned one server's URIs anyway, their Section V proposal to extract a finite-state
  machine or a DFA from that network as future work rather than as a result, and the Bayes
  error rate as a ceiling that is itself
  a scoping finding.
- P. Wyatt. Work in Progress: Demystifying PDF Through a Machine-Readable Definition.
  LangSec / IEEE SPW 2021 — transcription as the one method producing the specification's
  language: semi-automatic extraction from the ISO tables, corpus validation separating
  model errors from standard errors from settled practice, tab-separated text chosen over
  a purpose-built DSL, and the cost and ownership caveats.
  `github.com/pdf-association/arlington-pdf-model` is the model itself.
- P. Aldous, M. Might. A Posteriori Taint-Tracking for Demonstrating Non-Interference in
  Expressive Low-Level Languages. LangSec / IEEE SPW 2016 — what an over-approximating
  absence claim costs and delivers, the more precise analysis also being the faster one,
  and lifting bookkeeping out of the state space rather than instrumenting the machine.
- K. N. Wood, R. E. Harang. Grammatical Inference and Language Frameworks for LangSec.
  LangSec / IEEE SPW 2015 — the pattern-language classes and their membership complexity,
  positive-data inferability for pattern languages and finite EFSs, the sub-language
  hypothesis stated as future work, and the reading of AFL as language discovery using the
  target as its own recognizer. The libjpeg-from-`hello` run is Zalewski's, which they
  report; the framing is theirs.
- RFC 3986 — giving a grammar for a URI's components while bounding neither their length
  nor their nesting, which is what keeps the candidate class infinite and puts it where
  Curley and Harang's argument needs it.
