# wood-grammatical-inference-2015

## What it is

Kerry N. Wood and Richard E. Harang (U.S. Army Research Laboratory, Adelphi MD),
"Grammatical Inference and Language Frameworks for LANGSEC," SPW 2015. Eleven pages. The
premise is that langsec as originally proposed has to be "cooked in" at design — the
language must be defined a priori, restricted to a Chomsky class, complete enough for the
application, and the parser verified — and that most systems in existence do not meet any
of those conditions. The paper asks what can be recovered afterwards. It is mostly a
literature survey, deliberately: the authors call it "a literature search for grammatical
inference and as an introduction and less-confusing reference," and they redefine notation
because the field's is inconsistent. Two learning models are set out (Gold-style
identification in the limit, and PAC), then two hypothesis frameworks that are *not*
Chomsky grammars — **pattern languages** and **elementary formal systems (EFS)** — with
their inferability, membership and consistency results tabulated. Section IV is a small
experiment: a pattern learner run over six days of production Apache logs, and over AFL's
public libjpeg test-case corpus. Section V is future work. The companion deck is
`wood-inference-slides-2015`.

The paper states three requirements a framework must meet to be useful for langsec (Table
1): it must be **inferable** (a learning algorithm of tractable complexity),
**applicable** (membership decidable in polynomial time), and it must **map to Chomsky**,
so the computational-limiting argument can be made about the inferred artifact.

## Claims and figures

**Gold, and the escape from Gold (Section II.B).** Gold showed any indexed family of
recursive languages is inferable from complete data, and that not all families are
inferable from positive presentations — "even regular languages fall into this latter
class, and cannot be inferred from positive data alone." Angluin's route out is that
classes with the right *thickness* and *elasticity* properties are inferable from positive
presentations, and pattern languages are such a class. This is the pivot of the whole
paper: positive-only inference is possible, just not for classes carved out of the Chomsky
hierarchy.

**Pattern languages (Section III.A).** A pattern is a string over constants plus
variables; its language is every string obtainable by substituting non-null strings for
the variables. A pattern is **regular** when each variable occurs exactly once. Table 2 is
the citable object:

| class | Gold-inferable from positive data | inferable in poly time | poly-PAC | membership | consistency |
|---|---|---|---|---|---|
| pattern L(π) | yes | yes | no | NP-complete | NP-complete |
| regular pattern L_R(π) | yes | yes | no | PTIME | NP-complete |
| extended (erasing) L_ε(π) | no | — | — | — | — |
| extended erasing regular L_Rε(π) | yes | no | no | — | — |
| finite unions of patterns | yes | yes | no | no — single-pattern membership is NP-complete | NP-complete |

Footnotes matter as much as the cells. Every regular pattern produces a regular language,
"testable with deterministic finite automata," and membership for a regular pattern π and
word w is decidable in O(|π| + |w|). The converse does not hold — not every regular
language is a regular pattern. Patterns are not closed under union, so the class of finite
unions is strictly richer. And the Lange–Wiehagen algorithm that makes pattern inference
tractable "is not consistent, but does infer patterns": at any iteration its current
hypothesis may fail to accept an example it has already seen.

**Elementary formal systems (Section III.B).** EFSs are Smullyan's 1960s formalism, a
logic program over strings; the paper's summary is that they "work as grammars to generate
languages, as automata to recognize languages, and as logic programs on character
strings." Unlike pattern languages, EFS subclasses map onto Chomsky directly, which is
what makes them interesting for langsec. Table 3:

| Chomsky class | EFS restriction | Gold-inferable, ∞ clauses | Gold-inferable, N clauses | hereditary poly-PAC, ∞ | hereditary poly-PAC, (m,k) |
|---|---|---|---|---|---|
| recursively enumerable | variable bounded | no | no | no | — |
| context-sensitive | length bounded | no | yes | no | no |
| context-free | regular EFS | no | yes | no | yes |
| regular | right/left linear | no | yes | no | yes |

The two summary sentences are the paper's own: "for Gold-style learning in the limit,
finite languages that are at most context-sensitive complex can be learned by finite
EFSs," and polynomial-PAC learning of EFS models is possible but "requires additional
constraints on the program." Footnotes: only *hereditary* EFSs are PAC-inferable, all
others are not; and length-bounded EFSs are PAC-learnable only if computation time is
ignored. Claim 1 (cited, not proved): LB-H-EFS(m,k) is polynomial-PAC learnable for any m
≥ 1, k ≥ 1. Claim 2: any context-free language is in LB-H-EFS(m,2), any regular language
in LB-H-EFS(m,1), and LB-H-EFS(m,k) contains a union of m pattern languages definable with
at most k variable occurrences. All claims in this section are "presented without proof
and cited for interested readers."

**The vocabulary trap (Section III.B.4).** Stated explicitly and worth carrying: "regular"
means three different things here. Chomsky-regular languages cannot be learned in the
limit from positive data. Regular *pattern* languages are orthogonal to the Chomsky
hierarchy and can be. Regular *EFSs* correspond to context-free languages. "Even
apparently trivial changes in the structure of the language and the learning model can
produce significant differences in learnability."

**The weblog experiment (Section IV.A).** Corpus: production HTTP server logs from Army
Research Laboratory's network-defense operation, common log format — about 7.2 × 10⁶
entries, 4.3 × 10⁶ GET, 2.8 × 10⁶ POST, **34 unique source IP addresses** (possibly
NAT'ed; not investigated), over roughly six days four hours. All entries are assumed
normal user requests and the corpus is treated as a positive presentation; the authors are
"not aware of any malicious 'attacks' in the corpus." Tooling: PATTERN_LEARNER (PL), which
the authors describe as largely identical to the Lange–Wiehagen algorithm, in Python over
the PLY lexer, tokenizing URLs into words (`\w+`) then single characters rather than raw
characters, which "reduces the number of symbols the algorithm must consider" and stops
single-character differences from throwing off comparisons.

The operational finding is the one worth citing: **PL cannot produce a pattern longer than
the shortest string in its input set**, and "as defined, PL ignores all but the shortest
set of input strings." The shortest request in this corpus was `/`, which collapses the
learned pattern for the whole corpus to a single variable `_x0_`. The fix was batching:
split into GET and POST, identify root URLs (initial directory structure stripped of
parameters), and grep each root into its own batch. PL also does no post-processing, so
adjacent pattern variables are not combined and output patterns contain runs of them.
Sample results (Table 5, anonymized URLs): a POST endpoint pattern with 1 variable over
83,199 samples; one with 3 variables over 2,366 samples showing a bang-separated triple in
a URL parameter; one with 4 adjacent variables over 204,950 samples, which is the
no-variable-combining artifact. GET patterns run larger — 17 variables over 6,464 samples
for a heavily parameterized request, 4 variables over 3,096 samples for a clean key/value
endpoint. The authors' own verdict: "these results are simple and do not reflect even a
partial grammar for HTTP," but "assuming the corpus represents a positive presentation,
the results do provide insight into the language(s) accepted by specific endpoints."

**AFL as a language learner (Section IV.B.2).** The observation the tree uses: a
coverage-guided fuzzer is doing language discovery. Zalewski's libjpeg run, started from a
file containing the text `hello` rather than any JPEG, produces test cases that "slowly
begin to reflect the JPEG file format" — his phrase is "pulling jpegs out of thin air."
Wood and Harang's framing of why: "Because AFL has no knowledge of the language 'jpeg,' it
is using libjpeg as a recognizer and searching Σ*. Learning 'jpeg' is a byproduct of AFL's
actual goal: finding those sub-languages that lead to unexpected program behavior." And
the counterfactual: "if libjpeg were implemented perfectly, AFL would discover no faults.
However, in its efforts to exercise all code paths, it would develop larger and larger
test-set coverage of the language 'jpeg'."

**Mining the fuzzer's corpus (Section IV.B.1).** They then run the pattern learner over
AFL's published libjpeg corpus, files hex-dumped with `xxd`, grouped by AFL's recorded
`src` field so each group shares a source case. A modified learner PL_α takes the first ℓ
characters of every input rather than only the minimum-length strings, which preserves
pattern length without collapsing to one string, and does combine consecutive variables.
Table 6: group C.1, 15 variables over 25 files with mean case length 504 bytes (σ 117);
C.2, 6 variables over 12 files, mean 260, σ 0; C.3, 6 variables over 12 files, mean 170, σ
80. In C.2 and C.3 the inferred patterns contain **repeated** variables, so the languages
    are non-regular patterns — "substrings have intentionally or unintentionally been
    mirrored throughout the test set."

**The sub-language hypothesis (Section V.B, Future Work).** Stated as a belief, not a
result: "although many contemporary programs are thought to accept a single language (𝕃),
in actuality, they accept a union of finitely many sub-languages 𝕃 = (𝕃₁, 𝕃₂, …, 𝕃ₘ).
Moreover, we believe that those sub-languages often correspond to specific code paths in
the target binary." The plan was to use clang/LLVM plus AFL to tie learned sub-languages
to code paths and then "restrict inputs to those paths that are assumed (or known) safe,"
so that "monolithic binaries [can] be leveraged and still avoid components that are
apocryphal, old, esoteric, and likely unsafe." Nothing in the paper implements or tests
this; no EFS learning algorithm was implemented either.

## Generalizes

- The three requirements for a hypothesis framework — inferable, polynomial-time
  membership, maps to a class you can argue about — apply to any inference recommendation
  in any domain. The middle one is the one people skip.
- **Rule 1 applies to the artifact you infer, not only to the format you inferred it
  from.** A general pattern language has NP-complete membership; putting one on an input
  path reintroduces the problem inference was meant to solve. Regular patterns are linear.
- The shortest-string bound on a pattern learner, and batching by message type or endpoint
  as the remedy, is a property of the algorithm and holds for any corpus. So does the fact
  that a learner without variable-combining post-processing emits runs of adjacent
  variables that are an artifact rather than structure.
- Positive-only inference is not uniformly impossible. Gold's negative result quantifies
  over classes containing all the regular languages; restrict the hypothesis class enough
  (bounded description size, finite thickness, finite elasticity) and identification in
  the limit from positive data returns, even for classes whose members reach
  context-sensitive.
- A coverage-guided fuzzer is a language learner using the implementation as its oracle,
  and the corpus it leaves behind is a sample of the implementation's accepted language.
  This is format-independent.
- Consistency is a separable property of a learner. An inconsistent learner can still be
  the practical choice; its hypothesis at any given moment may reject an input it has
  already seen, which matters if the hypothesis is deployed mid-run.
- The "regular" ambiguity is a real hazard in a report: name the framework alongside the
  word every time.

## Specific

- The pattern-language and EFS taxonomies are specific to those two frameworks. Nothing in
  the tables says anything about what an L\*-style automaton learner or a neural sequence
  model can do.
- The weblog results are about one server population's URLs, and the URL is the only field
  learned — the log's IP, identity, timestamp, status and size fields are not modelled.
- The AFL corpus results are specific to that published libjpeg corpus and to the
  hex-character alphabet the authors chose; the variable counts and case lengths are not a
  measurement of JPEG.
- The word-then-character tokenization is a preprocessing choice for URLs. On a binary
  format it would be meaningless, and the authors switch to hex characters for AFL data.

## Audit actions

- When a corpus-mining recommendation is on the table, ask what class the *inferred*
  description belongs to and what its membership complexity is, before asking how good the
  fit is. A learned artifact deployed on the input path is a recognizer and Step 2 applies
  to it.
- Before believing a pattern-learner result, ask for the shortest input in the batch. A
  short outlier makes the whole output vacuous, and the symptom is a pattern that is one
  variable or nearly so.
- Ask whether the learner combined adjacent variables. Runs of them are an artifact of the
  algorithm, not evidence that the format has that many independent fields there.
- Repeated variables in an inferred pattern are a finding: they mean the corpus contains
  mirrored substrings, which is the signature of a cross-element relationship
  (`context-sensitivity.md`) and puts the inferred language outside the regular patterns.
- Where a fuzzing corpus exists, treat it as a first-draft positive presentation of the
  implementation's accepted language rather than as a pile of test cases.
- Where inference is recommended and the corpus is positive-only, say which of the two
  escapes is being relied on: a restricted hypothesis class with a positive-data result
  behind it, or an oracle. "We have a lot of traffic" is neither.

## Rules

Rule 1, twice over. Once in the paper's own framing — the value of a Chomsky mapping is
that it licenses the computational-limiting argument, which is why EFSs interest the
authors and pattern languages only partly do. And once at the level of the inferred
artifact: an NP-complete membership test is a strictly worse recognizer than the format
needed. The sub-language hypothesis touches Rule 3 obliquely, since a fast path and a
general path accepting different sub-languages is the same fact a differential hunt finds
from the other end.

## Limits

- The paper is a survey with a small demonstration attached, and says so. "Our results
  represent only a cursory investigation." No EFS algorithm was implemented. All EFS
  claims are quoted from Arikawa, Miyano, Shinohara and others without proof.
- The weblog corpus has **34 source IP addresses** over six days from one organisation's
  servers. That is a narrow population, the authors flag the NAT question and did not
  investigate it, and nothing licenses extrapolating the results to HTTP generally.
- The corpus is assumed to be attack-free on no stated evidence — "we are not aware of any
  malicious 'attacks' in the corpus." A positive presentation that silently contains
  attacks is an over-approximation of the intended language.
- The learned patterns are per-endpoint under-approximations of one server's accept-set.
  The authors explicitly deny that they constitute even a partial grammar for HTTP.
- Regular patterns "do not precisely correspond to a grammar," and the useful reading of
  the results depends on the assumption "that each root URL corresponds to a code-path,"
  which is not verified.
- The sub-language hypothesis is future work stated in the belief voice, with no
  experiment behind it. The clang/LLVM-plus-AFL plan to tie sub-languages to code paths
  was not carried out in this paper.
- The AFL "pulling jpegs out of thin air" demonstration is Zalewski's, reported here. Wood
  and Harang contribute the framing, not the experiment.
- No base rates anywhere: no measure of how often a learned pattern excludes a valid
  request, no false-positive rate for the flag-bad-requests use they suggest, no
  comparison against a hand-written grammar.
- Table 2's PAC column is uniformly "no" for pattern languages, so nothing here supports a
  claim that pattern learning has probabilistic guarantees.

## Existing coverage

Everything the tree takes from this paper is in `references/grammar-inference.md`. Nothing
else in the tree mentions pattern languages, EFSs, Gold-style learning or the sub-language
idea; `grammar-classification.md` never touches inference. The `## Sources` entry at
grammar-inference.md:258–260 credits two things: "the pattern-language classes and their
membership complexity, and AFL recovering JPEG structure from libjpeg without being given
the format." That undercounts what actually rests on this paper.

**Supported.**

- grammar-inference.md:89–92, the shortest-string bound, the collapse to one variable, and
  batching by message type or endpoint as the remedy. Section IV.A, exactly, including the
  `/` root request as the string that caused it.
- grammar-inference.md:92–95, regular patterns give regular languages with polynomial
  membership while general patterns give an NP-complete membership test. Table 2 plus
  footnotes c, d and f; the paper's bound is tighter than "polynomial" — O(|π| + |w|). The
  definition of a regular pattern as one where each variable occurs once is Definition 6,
  and the tree states it correctly.
- grammar-inference.md:113–119, AFL as an unlabelled language learner, started from
  `hello` against libjpeg, producing recognizable JPEG structure, with the corpus left
  behind usable as a mining seed. Section IV.B.1 and IV.B.2. The last clause is if
  anything understated: Wood and Harang actually ran the pattern learner over that corpus.
- grammar-inference.md:19–21, "no class containing all the regular languages is
  identifiable in the limit from positive data alone." Consistent with Section II.B, which
  states the weaker "even regular languages … cannot be inferred from positive data
  alone." The stronger form is Gold's and is attributed to Gold, not to this paper.

**Overstated.**

- grammar-inference.md:149–158, the sub-language hypothesis section. The prose asserts it
  flatly — "A program nominally accepting one language accepts a union of sub-languages,
  one per distinguishable path through its code" — and then recommends restricting input
  to known-safe paths. In the source this is Section V.B, Future Work, written entirely in
  the belief voice ("we have mentioned our hypothesis", "we believe", "our plan is", "we
  hope to be able to"), with no implementation and no experiment. The recommendation is
  sound and the tree's own caveats about under-approximation carry it, but the flat
  assertion claims a result the source does not have. Proposed wording: "Wood and Harang's
  hypothesis, offered as future work rather than demonstrated: a program nominally
  accepting one language accepts a union of sub-languages…". This whole section is also
  **unattributed** — it is Wood and Harang's idea, including the tie-to-code-paths and
  restrict-to-safe-paths move, and neither the prose nor the Sources entry names them.
- grammar-inference.md:26–27, "Everything that works in practice works because it is not
  in the positive-only setting." This is contradicted by the paper the same file cites two
  paragraphs later. Pattern learners are positive-only by construction; Angluin introduced
  pattern languages precisely as a class inferable from positive presentation; Wood and
  Harang's weblog experiment is explicitly positive-only and produced usable per-endpoint
  descriptions. The file's own "Mining a corpus" bullet is the positive-only case. The
  honest statement is narrower: nothing that works in the positive-only setting learns a
  class containing the regular languages, so what works there is a restricted hypothesis
  class, and the restriction is where the guarantee comes from.
- grammar-inference.md:22–24, "So a grammar derived from a corpus of valid inputs is not
  the language, however large the corpus, and cannot be made into the language by
  collecting more of it. That is a theorem and not a limitation of anyone's tool." The
  conclusion is drawn from a theorem about classes containing all the regular languages
  and applied to corpus mining in general. It does not follow for a bounded-description
  hypothesis class: Table 3 gives Gold-inferability from positive data for finite
  languages definable by length-bounded EFSs with at most N clauses, which reach
  *context-sensitive*. The practical advice is right; the "that is a theorem" framing is
  doing more work than the theorem supports. Adding one clause — "for any hypothesis class
  rich enough to contain the regular languages" — would fix it.

**Misattributed.**

- grammar-inference.md:260 (Sources), "AFL recovering JPEG structure from libjpeg without
  being given the format" credited to Wood and Harang. The experiment is Zalewski's,
  reported in Section IV.B.2 and cited there to his own write-up; the paper's contribution
  is the framing that AFL is performing language discovery using libjpeg as its
  recognizer. Proposed replacement: "…reporting Zalewski's libjpeg run and framing
  coverage-guided fuzzing as language discovery against the implementation as oracle."

**Not found in this source.** Nothing in grammar-inference.md attributed to Wood is absent
from the paper. Note only that the Bayes-ceiling, thickness and elasticity material in the
same file is Curley and Harang's, not this paper's, and the tree attributes it correctly.

**What the tree could still take.** Four things, each of which would change what an
auditor says.

- **The EFS-to-Chomsky table.** The tree currently offers no positive result at all for
  inference: the file's spine is Gold, Angluin, Kearns and Valiant, and then "everything
  that works is not positive-only." Table 3 is the counterweight — bound the number of
  clauses and Gold-style identification from positive data reaches context-sensitive; make
  it hereditary and length-bounded with bounded variable occurrences and polynomial-PAC
  reaches context-free. That changes what an auditor can say when someone asks "can we
  learn this from our traffic?" from "no, in theory" to "only within a class you name in
  advance, and here is what naming one buys."
- **The three-requirement filter** (inferable, polynomial membership, maps to a class) as
  the checklist for evaluating any proposed inference tool. It is short, it is the paper's
  own Table 1, and the middle requirement is exactly the trap the tree already warns about
  for general pattern languages — stated as a filter it would apply to tools the tree has
  not enumerated.
- **The "regular" ambiguity warning.** Three incompatible meanings in one field, one of
  which (regular EFS) denotes context-free languages. A report that says "the inferred
  grammar is regular" without naming the framework is ambiguous in a way that matters for
  Step 2. Nothing in the tree flags this.
- **Repeated variables as a context-sensitivity signal.** Wood and Harang's C.2 and C.3
  results found mirrored substrings in a fuzzer corpus, which pushed the inferred patterns
  out of the regular class. That is a concrete, cheap check on any inference output and it
  points straight at `context-sensitivity.md`.

Two smaller items with a lower claim on space: learner **inconsistency** as a named
property (Lange–Wiehagen's algorithm may reject an example it has already accepted), which
matters if an inferred filter is deployed while still being refined; and the
word-level-then-character-level tokenization trick, which is the reason their URL patterns
are legible at all and is the first thing to ask about when someone's pattern output is
noise.
