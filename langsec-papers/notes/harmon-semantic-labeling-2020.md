# harmon-semantic-labeling-2020

## What it is

Harmon, Larsen and Sultanik (Trail of Bits) present an algorithm that answers, for a given
parser binary, "which functions in this parser are the ones specialized in handling which
types of the input format." It works by taking a file whose byte-level type structure is
known — ground truth produced automatically by PolyFile, which labels a file's composite
type hierarchy and supports PDF, HTML and anything with a Kaitai Struct grammar — running
that file through a copy of the parser instrumented for universal byte-level taint
tracking by PolyTracker, and then merging the two. The merge is the paper's contribution:
an interval tree maps each function's touched byte offsets to the ground-truth semantic
elements covering them, Shannon entropy over the distribution of types a function touches
scores its "genericism" so that utility functions like decompression and `strncpy` can be
discarded, and dominator trees over both the runtime control-flow graph and the file's
type hierarchy prune the two failure modes — several tightly coupled functions
collectively parsing one type, and one monolithic function parsing many. The output is a
mapping from format types to the functions most specialized in them. Case studies are
MuPDF's `mutool`, QPDF, and libjpeg. The stated end goal is automated grammar extraction
from non-context-free parsers, and then intersecting the grammars of several
implementations.

## Claims and figures

- **A single execution on a single file is enough.** A 4.4 KB PDF — file 000021 from
  GovDocs — rendered through instrumented `mutool` produced a mapping the authors argue a
  human reads as correct: `pdf_read_start_xref` maps to the PDF Start XRef type,
  `lex_name` and `lex_string` to dictionary keys and values, `pdf_load_version` to the
  version (Figure 4, Section III). For libjpeg, `jpeg_make_d_derived_tbl` maps to
  `huffman_table` and `latch_quant_tables` to `quantization_table_id` (Figure 5).
- **The method is name-blind.** It uses only the structure of the parser and the observed
  data flow and control flow, so it works on a stripped binary; the well-named MuPDF
  functions are how the authors check the result, not how it is produced (Section III).
- **Cost.** On a 2019 MacBook Pro: PolyFile ground truth 1.2 s CPU, instrumented render
  0.2 s CPU, merge 95.2 s CPU — under 100 seconds total (Section III). Worst case O(|F| n
  log |E|), where F is the instrumented function set, n the input size and E the semantic
  elements; the large constant, not the complexity, is what the 95 seconds is.
  Instrumentation overhead on the parse itself is "negligible."
- **Existing universal taint tooling does not scale to this.** TaintGrind running `mutool`
  over medium-sized PDFs had to be halted after more than twenty-four hours for operations
  that complete in milliseconds uninstrumented (Section II-B). AUTOGRAM is confined to the
  JVM.
- **LLVM's DataflowSanitizer caps at about 65,000 taint unions per execution.**
  PolyTracker replaces its shadow-memory representation with one exploiting the sparsity
  of taint unions, raising the ceiling to billions at marginal overhead (Section II-B).
  The companion deck gives the trade explicitly: dfsan is Θ(1) lookup and Θ(n²) storage,
  PolyTracker O(log n) lookup and O(n) storage.
- **Undertainting is a deliberate choice.** New labels are created only when two existing
  labels are directly operated on; taint induced purely by control flow is not propagated.
  The paper's Figure 1 is the worked case — a constant assigned inside a branch whose
  condition is tainted. Overtainting causes taint explosion on large codebases, so the
  authors accept data less complete than ground truth (Section II-B).
- **Taint explosion has a named trigger: decompression.** Every combination of original
  and newly decompressed bytes needs a label. On top of undertainting, labels carry a
  strength that decays exponentially as they interact, and a label at zero strength is
  dropped (Section II-B). Completeness is traded for the ability to finish.
- **The stated hypothesis, worth citing on its own**: "the 'unsafe' portions of a file
  format exist in the symmetric difference of the grammars accepted by its various parser
  implementations. The portions of the file format to keep are the ones accepted and
  interpreted equivalently across all implementations" (Section I).
- The mapping is explicitly not a bijection, and the paper names both directions: multiple
  functions collectively responsible for one type, and a single insufficiently modularized
  function responsible for many (Section II-C).
- Named future uses (Section V): graph-matching two parsers' mappings to identify feature
  differences automatically — the example given is that Acrobat would have functions
  specialized on JavaScript in XFA forms with no counterpart in Poppler; comparing two
  releases of the same parser to see what changed; and merging mappings across a corpus,
  since one file exercises only the features it uses (a JPEG with no EXIF exercises no
  EXIF functions).
- The deck lists two further capabilities of the associative-labeling step that the paper
  does not: detecting backtracking and detecting error handling.

## Generalizes

- **A parser whose most-specialized functions for the format's own types are generic
  library internals has no recognizer for those types.** The paper's QPDF figure is the
  worked instance, and the contrast with MuPDF is stark: where MuPDF yields
  `pdf_read_start_xref`, `lex_name`, `lex_string`, QPDF yields
  `std::_Rb_tree<...>::_M_erase`, `Pl_Flate::handleData`,
  `QIntC::IntConverter<...>::convert` and `Pl_Buffer::write`. Read as an audit signal
  rather than as a tool artifact, that is the shotgun-parser diagnosis arrived at
  mechanically: the format's types are not the code's types, so validation cannot be
  located.
- The technique is format-agnostic and language-agnostic within LLVM's reach; PDF and JPEG
  are demonstrations, not the scope.
- **Entropy as a specialization measure** transfers beyond taint. Given any mapping from
  code units to the input constructs they touch, scoring a code unit by the entropy of its
  construct distribution separates "handles this thing" from "handles everything."
- **Function-level granularity is a property of the analysis, not of the parser.** Where a
  parser is written as few large functions, the labelling degrades and the authors propose
  basic-block granularity. The general point for an audit: the resolution of any
  structural measurement is bounded by the code's own modularity, and a codebase that
  defeats the measurement has told you something.
- Corpus coverage bounds what any single-run analysis can see. A file exercises the
  features it contains, so a mapping from one file is an under-approximation of the
  parser's structure in exactly the way `grammar-inference.md` describes for corpora.
- The symmetric-difference hypothesis is a statement of what Step 5 is for, in a form
  worth quoting: the safe subset is the intersection of the accepted languages, and the
  risk is the symmetric difference.

## Specific

- PolyFile's ground truth is only as good as its format support; PDF, HTML and
  Kaitai-defined formats are what it covers.
- The PDF and JPEG type hierarchies in Figures 2 and 3, and the named MuPDF and libjpeg
  functions, are illustrations.
- PolyTracker's sparse taint-union structure is an engineering result about dfsan, not
  about parsers.
- The 95.2-second merge time is one file, one parser, one machine.

## Audit actions

- Where a parser can be rebuilt with LLVM, run PolyFile plus PolyTracker plus PolyMerge
  (`pip3 install polyfile`; `github.com/trailofbits/polyfile` and `.../polytracker`) and
  read the type-to-function mapping as an inventory of parse sites — Step 1 done by
  measurement rather than by grep, and a check on whether the parse sites you found by
  grep are all of them.
- Read the mapping for shape, not just contents. Types mapping to generic library and
  container functions rather than to functions of the parser's own is evidence there is no
  validated type and no recognizer boundary; report it in those terms and confirm it in
  the code rather than resting on the tool.
- Diff the mappings of two implementations, or of two releases of one implementation, to
  enumerate feature differences — which types one has specialized code for and the other
  does not. Each such difference is a differential candidate for Step 5, and a version
  diff answers "did that refactor change what we accept?" structurally.
- Ask which input bytes were never tainted. Untouched regions are either format-void space
  or unimplemented optional features, and both belong in the report.
- Merge mappings over a corpus rather than trusting one file, and say which features the
  corpus did not exercise.
- When a taint-based finding is presented to you, ask whether the tool undertaints and
  whether it decays labels. Both are near-universal in tools that finish, and both mean
  absence of taint is not absence of dependence. A taint report is evidence of flow, never
  evidence of no flow.

## Rules

Rule 3 principally: this is machinery for making two implementations' accepted languages
comparable, and the paper states the composition target — the intersection is the safe
subset, the symmetric difference is the risk. Rule 2 at one remove: the mapping is a way
to locate, and to check the claim of, a recognizer boundary. Rule 1 only through the
eventual grammar-extraction goal.

## Limits

- **There is no quantitative evaluation.** The evidence is two parsers and one file each,
  with correctness judged by a human reading well-named functions. No precision, no
  recall, no ground-truth comparison of the mapping itself.
- Requires source, or at least LLVM IR. Closed binaries are named as future work via
  lifting (McSema, Remill), not demonstrated.
- Requires ground truth for the input file, so the method presupposes some understanding
  of the format; the no-ground-truth case (treat every byte as its own type and learn the
  hierarchy from the taint forest) is proposed, not done.
- Undertainting and exponential label decay both discard real dependence deliberately. The
  mapping is an under-approximation of data flow, and the paper does not measure how much
  is lost.
- Function granularity fails on monolithic parsers, which is precisely the case an audit
  most wants characterized. Basic-block granularity is future work.
- The algorithm's sole parameter — the standard-deviation threshold that decides how many
  functions survive per type — has not been studied for sensitivity; the authors say
  investigation is planned.
- Grammar extraction, the intersection of implementations' grammars, and the differential
  graph matching are all stated goals. None is implemented in this paper. What exists is
  the labelling.
- The QPDF-versus-MuPDF reading above is drawn from the published figures; the authors
  offer it as an illustration of non-injectivity and make no claim that either parser's
  shape is worse.

## Existing coverage

- `differentials.md` covers the hunt for second parsers, testing for disagreement, and the
  structural fix of one recognizer producing one canonical type. It names Kaitai-generated
  readers as differential oracles but has nothing on extracting a parser's own structure
  by instrumentation, and nothing on diffing two implementations mechanically.
- `shotgun-parsers.md` has tainted path length as a quantitative handle on scattered
  validation, and the warning that a taint tool's sanitiser list is its own accept-set. It
  has no equivalent of the type-to-function mapping, and no "the format's types are absent
  from the code's types" signal.
- `grammar-inference.md` covers AUTOGRAM-adjacent territory implicitly through fuzzing and
  data-flow methods, cites Aldous and Might on a posteriori taint tracking, and states the
  under-approximation rule this work is an instance of. It does not mention PolyFile,
  PolyTracker, dynamic-taint grammar mining, Mimid or the symmetric-difference hypothesis.
- `filters-and-detectors.md` already notes that taint-tracking instrumentation maps input
  bytes to the code that consumed them and that this is coverage measured directly; this
  paper is the tool behind that sentence.
- `trust-chains.md` has coverage and cavity metrics, the format-side view of the
  untouched- bytes question.
- `cpp-idioms.md` and `c-idioms.md` cover the language these parsers are in; neither
  discusses reading a C++ parser's structure through its instantiated templates.
- `PolyFile`, `PolyTracker` and `taint explosion` appear nowhere in `references/`.
