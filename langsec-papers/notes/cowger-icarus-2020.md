# cowger-icarus-2020

## What it is

A work-in-progress report on ICARUS, a Galois and Trail of Bits toolchain (Cowger, Lee,
Schimanski, Tullsen, Woods, Jones, Davis and Harris at Galois; Brunson, Harmon, Larsen and
Sultanik at Trail of Bits) for understanding and hardening *de facto* formats — the
language a format's dominant implementations actually accept, as distinct from what its
standard says. The project has three goals: describe the de facto format, identify a safe
unambiguous subset of it, and translate documents into that subset. The report presents
five prototypes at very different maturities: a "PDF Observatory" that uses the error
output of existing parsers to decide which files in a corpus are in-language;
entropy-based segmentation to find compressed regions without a parser; taint tracking
through instrumented parsers (the PolyMerge work, [[harmon-semantic-labeling-2020]]); a
reinforcement-learning merge parser for grammar inference; and safe subsetting expressed
as bidirectional lenses. PDF is the case study throughout. The framing worth keeping is
that the format is studied from both the supply side (a corpus of files) and the demand
side (the parsers that exist), because neither alone defines what the format is.

## Claims and figures

- **Corpus cleaning by parser error, quantified.** The PDF Observatory runs every
  available parser over each file, strips instance-specific content (addresses, numbers)
  from each stdout/stderr line, aggregates identical messages, and groups similar ones
  with Python's `difflib.SequenceMatcher`. A format expert then annotates each *message
  group* as indicating in-language or out-of-language input, and files drawing an
  out-of-language message are excluded. **On GovDocs this leaves only 58% of the corpus as
  in-language PDF examples** (Section II-A, "Initial results"). Reclassifying two message
  groups as in-format — non-name dictionary keys, and "Illegal character <> in hex string"
  — moved eight further files into the in-language set.
- **Encoding entropy.** For an n-gram of bytes S, the mean of |S_i − S_{i+1}| over the
  window approximates entropy cheaply, exploiting the fact that human-readable bytes are
  below 128 and compressed bytes use the full range. Measured means: **31.3 for a large
  plain-text file, 97.2 for a similarly sized JPEG** (Section II-B-1). Applied over a
  sliding window in a PDF, uncompressed regions appear as dips; with well-chosen
  parameters the classifier reaches **75–98% true positive rate on bytes that really are
  compressed, at a false positive rate of about 1% or less**.
- From the byte context around detected transitions, the tool synthesizes candidate
  delimiter patterns and offers the most common to the user, on the assumption that the
  end of human-readable text is marked by a human-readable sentinel. The authors report it
  surfacing the correct delimiters **from as little as one PDF file** (Section II-B-1).
- **Untouched bytes are a diagnosis, not noise.** If taint tracking never observes the
  parser operate on an input byte, either the byte has no semantic value in the format — a
  comment or padding, and therefore capacity for steganographic embedding — or that region
  is an optional feature this implementation does not support (Section II-B-2).
- Grammar inference by reinforcement learning: Chomsky Normal Form target, bottom-up
  "merge parsing" bounding a sentence of length N to N−1 merges, an anchoring action
  `anchor(A,B) => A` to handle Kleene star while keeping the visibly-pushdown token
  visible, and a `subgrammar(A,B) => A{G}` action for unions. Trained with A2C on **128
  samples** of `S -> '{'(a|b|c|S+)'}'`, it recovered the base block, the union, the Kleene
  star and consistent nesting; the JDageem natural-language baseline on the same data put
  most brackets under a single `a` (Section II-C). The algorithm is O(N log N).
- **The composition-order ambiguity, worked.** PDF forbids duplicate dictionary keys, and
  separately defines a null entry as equivalent to an absent one. Neither rule states
  precedence, so `<< /Size 14 /Version 5 /Version null >>` is accepted under
  `removeNullEntries · rejectDictionaryDups` and rejected under `rejectDictionaryDups ·
  removeNullEntries` (Section III-C). Both orders implement the standard. Lenses make each
  rule a separate artifact whose composition order is explicit, and the parse/unparse pair
  is itself a lens whose round trip from the right is the identity (`parse · unparse =
  id`) and whose round trip from the left is a normalizer that strips extraneous
  whitespace.
- The authors' stated motivations for defining a small safe subset (Section III-A): unsafe
  constructs are exploit opportunities; ambiguity adds nothing to usability and exists at
  both syntax and semantic levels; over-complexity and redundancy grow parser code and
  therefore attack surface; and renderers carry internal normalization code that a subset
  would let them drop.
- Named requirements for a subsetting tool that would actually be adopted (Section III-B):
  it must accept the extensions and malformations in wide use; it must reject what is too
  far out of spec *and justify the rejection to the user*; it must handle PDF's non-local
  invariants — length fields, cross-references, byte offsets — which means transforming at
  a deep semantic level; and it must not change semantic content except when explicitly
  asked to, as when stripping JavaScript.

## Generalizes

- **Two independently stated normalization rules with no stated precedence are a
  differential, with no malformed byte anywhere.** The PDF dictionary case is an instance
  of a general shape: wherever a specification defines several transformations over the
  same structure — drop empty entries, fold case, decode escapes, strip whitespace,
  resolve defaults, reject duplicates — and does not fix their order, the order chosen in
  the code *is* the accepted language, and two conforming implementations differ. This is
  checkable by reading, needs no corpus, and produces a finding against the specification
  rather than against either implementation.
- **A corpus of a widely deployed format is mostly not in the format.** Whatever the exact
  fraction, the discipline transfers: before inferring anything from a corpus, decide what
  in-language means, and expect the answer to remove a large share of it.
- **Error-message groups, not error messages, are the unit.** Normalizing away addresses
  and numbers and then clustering by string similarity is what makes parser diagnostics
  usable as labels at all, and it is what keeps the labelling stable across tool versions.
- **Entropy segmentation is a parser-free probe for where a format's structure stops.**
  Any format that embeds compressed or encoded blobs inside a readable envelope has this
  shape, and the same sliding-window framework accepts other metrics — the authors name
  base64 detection and n-gram language identification as drop-in variants.
- **Bytes no parser reads are a finding.** The two readings — semantically void space, or
  an unimplemented optional feature — are respectively a steganography and polyglot
  capacity question and a differential question, and both belong in a report.
- Supply side versus demand side as a scoping frame: a format's real language is bounded
  below by what circulates and above by what implementations accept, and an audit that
  consults only one of them is describing something other than the deployed format.
- A subsetting or filtering tool must justify rejections to its user, or it will be
  disabled. This is a deployability constraint on every "recognize a defined subset"
  recommendation the skill makes.

## Specific

- The PDF dictionary null-versus-duplicate example, the 58% GovDocs figure, and the
  specific message groups ("Illegal character <> in hex string") are PDF facts.
- The encoding-entropy separation numbers depend on the assumption that in-language
  content is ASCII text and out-of-language content is compressed — true for PDF, false
  for a wholly binary format where both structure and payload use the full byte range.
- The RL merge parser's demonstrated capability is a synthetic bracket grammar; nothing
  about it has been shown on PDF.
- Lenses as an implementation vehicle are a design choice for a transformation tool, not
  an audit technique.

## Audit actions

- **Enumerate the normalization steps the parser applies before or during validation, and
  ask whether the specification fixes their order.** Duplicate-key rejection, null
  removal, default filling, case folding, escape decoding, whitespace stripping, Unicode
  normalization. Where the order is not fixed by the specification, report the order in
  the code as part of the accepted language and as a differential against any other
  implementation. Where two of the steps can reorder each other's outcome — one removing
  what another would reject — that is a finding against the specification.
- Where the project runs several parsers over a corpus, ask what fraction of the corpus
  any one of them rejects, and whether files that some tools reject are still used as
  regression or fuzzing inputs. Training or benchmarking on out-of-language files
  describes the recovery path, not the format.
- If parser diagnostics are being used as a signal anywhere, check that messages are
  normalized and clustered rather than matched literally, and that the mapping from
  message group to in-language/out-of-language is a reviewed artifact with an owner.
- Measure which input bytes the parser never touches, and classify each region as padding,
  comment, unreferenced object, or unimplemented feature. Instrumented taint is one way;
  entropy segmentation gives a cheap first pass with no instrumentation at all.
- For a format with an embedded-blob layer, run the sliding-window entropy measure over
  sample inputs and confirm the boundaries the code computes match the boundaries the data
  shows. A mismatch means the code's idea of where a stream ends differs from where it
  actually ends.
- When recommending a safe subset, state what the tool must tell a user when it rejects,
  and confirm the non-local invariants — lengths, offsets, cross-references — are
  transformed rather than copied.

## Rules

Rule 1: safe subsetting is the weaken-the-language move, argued here with the additional
premise that ambiguity and redundancy cost parser code and therefore attack surface. Rule
3 carries the weight: the de facto format is by definition the place where implementations
disagree, and the composition-order ambiguity is a demonstration that the disagreement can
originate in the specification with both implementations conforming.

## Limits

- Everything in the paper is labelled initial results or work in progress, and none of it
  has a quantitative evaluation against ground truth.
- The 58% figure is the output of one panel of parsers plus one format expert's annotation
  of message groups. It is not a measurement of how many GovDocs PDFs are valid PDFs; it
  is how many survived that particular filter. Change the panel or the annotator and the
  number changes.
- The entropy true-positive range 75–98% is over "several samples of PDF files" with
  "well-chosen parameters" — no corpus-scale evaluation, and no statement of how the
  parameters are chosen for an unseen format.
- The RL grammar inference result is a toy: one synthetic grammar, 128 samples, no data
  format. The authors say so, and say that handling PDF streams — reading and
  decompressing a specified number of bytes — is an open design question for the action
  set. They also note there may be no single reward function that works across formats.
- The safe subsetting section describes an intended tool. What exists is lens experiments
  on PDF dictionary objects and a whitespace normalizer; there is no PDF subsetter.
- The taint-tracking claims are the PolyMerge work summarized; its limits are in
  `harmon-semantic-labeling-2020.md` and are inherited whole.
- The hypothesis that the unsafe part of a format lies in the symmetric difference of its
  implementations' accepted languages is stated, not tested.

## Existing coverage

- `differentials.md` covers canonicalization gaps as "validation performed on a decoded
  form and processing on the raw form", round-trip idempotence `parse(serialize(parse(x)))
  == parse(x)`, byte-level canonicality, and differential fuzzing against a second
  implementation. It does not cover the composition-order shape — several
  canonicalizations, one view, no stated precedence — which is this paper's transferable
  contribution.
- `grammar-inference.md` covers what each inference method produces and which direction it
  approximates in, has fuzzing as an unlabelled language learner, and states that inferred
  artifacts are for comparison rather than authority. It has no entry for
  reinforcement-learning merge parsing and no entry for cleaning a corpus before inferring
  from it.
- `filters-and-detectors.md` covers parser errors as features, the instruction to classify
  errors rather than grep for messages, the uncategorized-error rate, and disagreement
  across a panel as the langsec-native detector. The Observatory is the same technique
  used for corpus curation rather than for detection.
- `format-design.md` has "recognize a subset you define" and the ordered list of ways to
  weaken a format; `pdf-format.md` recommends a defined PDF subset concretely. Neither
  covers translating existing documents into the subset, nor the adoption constraints this
  paper names.
- `trust-chains.md` has cavity measurement, which is the same measurement as "bytes no
  parser reads" arrived at from the format's side rather than the instrumentation's.
- `pdf-format.md` covers the object graph, `/Length` as an indirect reference, and
  reconstruction; it does not mention the null-versus-duplicate-key dictionary ambiguity.
- Neither "de facto format" nor "safe subset" nor "entropy" appears anywhere in
  `references/`.
