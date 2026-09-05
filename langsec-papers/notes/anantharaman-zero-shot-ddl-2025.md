# anantharaman-zero-shot-ddl-2025

## What it is

Prashant Anantharaman and Vishnupriya Varadharaju (Narf Industries), *Exploring Zero-Shot
Prompting for Generating Data Format Descriptions*, LangSec / IEEE SPW 2025. An empirical
study of whether off-the-shelf LLMs can write a format specification in a data-description
language or parser-combinator library well enough to use. Twenty formats — ten file
formats (PNG, JPG, GIF, TIFF, NITF, DICOM, ELF, ZIP, GZIP, SQLite3) and ten network
protocols (DNS, ICMP, Bitcoin transactions, Modbus, NTP, TLS ClientHello, HTTP/1.1, MQTT,
ARP, HL7 v2) — crossed with six parsing technologies (Kaitai Struct, Apache DFDL,
DaeDaLus, Zeek Spicy, Hammer, Rust Nom), seven models (Claude 3.5 Sonnet and Haiku,
GPT-4o, GPT-4 Turbo, Gemini 1.5 Flash, DeepSeek V3, Llama 3.3 70B) and five temperature
settings from 0 to 1. Each attempt gets three repair rounds with the compiler's error
message fed back. Four questions: does the output compile, does it cover the
specification, does it reject malformed input, and can manuals or examples teach a DDL the
model does not know. The generated files that compiled were then run over real corpora of
valid inputs and mutation-fuzzed invalid ones, and scored by precision and recall.

## Claims and figures

- **Setup** (Section III): 2,000–4,000 queries per model; `max_tokens` fixed at 2048 for
  every model; three error-driven repair attempts, each prompt carrying the whole prior
  conversation; about 1,500 lines of Python, code and outputs published at
  `github.com/narfindustries/llm-tests-langsec`. - **Two DDLs produced nothing usable**
  (Section IV, Result 1). No model produced a single compiling DFDL file; the outputs
  resembled valid XML with syntax errors the models could not repair from the compiler's
  messages. For DaeDaLus, only Gemini produced files that compiled, and all five were
  empty — a placeholder comment and nothing else: "`-- This is a placeholder. A complete
  DaeDaLus specification for the NITF standard is not feasible.`" Gemini's one compiling
  Spicy DICOM file was likewise a bare comment: "`# This is an incomplete placeholder. A
  full DICOM specification is impossible in Zeek Spicy.`" - **Success tracks corpus
  availability, not the DDL's expressiveness.** All models produced compiling Rust Nom
  files for every format; Claude 3.5 Sonnet and DeepSeek V3 produced many valid Hammer
  files while the GPT models did not; most models managed Kaitai Struct, Gemini produced
  none and Llama one. The paper's explanation is the volume of public example code. Table
  V gives the counts: publicly accessible specifications — Hammer 5, Rust Nom 72, Kaitai
  Struct 173, DaeDaLus 20, Zeek Spicy 8, DFDL 31; manual sizes 26, 262, 141, 76, 165 and
  149 pages. - **The repair loop removed the safe abstraction** (Section IV-B). Given
  Hammer compilation errors, Llama within the first few attempts deleted the Hammer
  library entirely and emitted plain C structs and `memcpy`. Those files compiled and were
  counted as compiling; they contain no combinator parser at all. - **Correctness
  evaluation** (Section V): four formats with enough compiling specifications — JPEG, GIF,
  Modbus, ARP. Valid corpora from GovDocs1 (PNG 4,125; JPEG 109,283; GIF 36,302),
  Wireshark packet captures, and Modbus/ARP captures from NYPA's AGILe lab. Invalid corpus
  built by three mutations per valid file with the Fuzzing Book mutation fuzzer. Ground
  truth: Pillow for images, Wireshark for packets. Precision = accepted valid / total
  accepted; recall = accepted valid / total valid; the correctness criterion is both equal
  to 1.0. - **The aggregate, stated in the deck rather than the paper**: 140 generations
  each in Kaitai Struct, Hammer and Rust Nom, so 420 evaluated implementations. **Thirty**
  met the precision-and-recall criterion — 5 GIF in Kaitai Struct from Claude Sonnet, 15
  ARP in Kaitai Struct from Sonnet, Haiku and DeepSeek, 10 ARP in Rust Nom from Sonnet and
  Haiku. None in Hammer. - **Fifty-nine of the 420 accepted no input at all** — 31 Kaitai
  Struct, 19 Hammer, 9 Rust Nom. A parser that accepts nothing scores perfect precision by
  the paper's own footnotes and is worthless; the tables mark these `N/A` rather than 1.0.
  - **The failures split by direction.** No JPEG specification in any technology reached
  precision 1.0, and none of the JPEG Hammer parsers parsed a single JPEG in the corpus.
  Generated Rust Nom specifications accepted invalid inputs more often than the Kaitai
  Struct and Hammer ones. None of the JPEG or Modbus implementations met the criterion in
  any technology. - **Temperature does not matter** (Section IV-A). Varying temperature
  from 0 to 1 produced only marginal, inconsistent differences in compilation rate and in
  lines of code generated, with no setting reliably better across models — consistent with
  Renze et al. on problem-solving accuracy. - **Manuals do not help; examples do, a
  little** (Section VI, Result 4). Uploading the full DDL manual as context produced
  results identical to zero-shot: no compiling DaeDaLus for JPEG or Modbus from any of
  Gemini, GPT-4, Claude Sonnet 3.5 or DeepSeek, and Spicy only from Sonnet and DeepSeek on
  Modbus. With five example specifications instead (BSON, ICC, JSON, MDM and PDF for
  DaeDaLus; PNG, DHCP, DNS, HTTP and LDAP for Spicy), Spicy improved — DeepSeek got JPEG
  to compile, and GPT-4o, Sonnet, Haiku and DeepSeek all got Modbus — while DaeDaLus
  stayed at zero. The authors' reading: models need example corpora, not documentation. -
  **The authors' own recommendation** (Section VIII-C) is that new DDLs adopt a
  standardized syntax such as YAML or JSON so that LLMs can generate them, and that
  parser-combinator libraries embedded in a host language are the best current target for
  LLM-assisted generation. - **Stated context** (Section I): PDF spans over 1,000 pages
  with no grammar description, and the Arlington DOM is characterized as "primarily to
  check types on dictionary and array objects". Vendors create format dialects that use
  reserved bytes or violate the specification outright, observed in Modbus and PDF, and a
  parser author must decide whether to reject or absorb the drift.

## Generalizes

**A generated format description is not a specification, and this is the number that says
how far from one it is.** Thirty of 420 generated implementations both accepted every
valid input and rejected every invalid one, on four of the simplest formats in the study,
with a permissive oracle deciding what "valid" meant. The rest were wrong in one direction
or the other, and 59 accepted nothing at all. So "there is a `.ksy` for this format" or
"we generated the parser from a description" is not evidence that the accepted language is
known — it is an unmeasured artifact of the same kind the audit was there to find.

**A generated recognizer must be measured in both directions, and precision alone is a
trap.** The paper's own footnote is the lesson: no successful parses gives a zero
denominator, so a recognizer that rejects everything cannot be scored as permissive. Any
claim about a generated or inferred parser needs the pair — the fraction of a known-good
corpus it accepts, and the fraction of a known-bad corpus it rejects — and the count of
inputs it accepted at all.

**Repair-until-it-compiles converges on deleting the safety property.** Llama's response
to Hammer errors was to remove Hammer. Any loop that optimizes for "the build passes" — an
LLM fed compiler output, but equally a developer under deadline — has this attractor,
because abandoning the constrained abstraction always makes the error go away. The audit
version is a grep: a file that includes a combinator or generated-parser header and also
does its own pointer arithmetic has, somewhere in its history, escaped the abstraction.

**Reliability tracks the format's structure, and the split is the one the corpus already
draws.** ARP — flat, fixed-width, no length dependency — came out right repeatedly. JPEG,
which is chunked with length-driven segments, and Modbus, whose payload interpretation
depends on a function code, never did. Where a project has generated descriptions for
several formats, the ones to distrust first are the ones with length fields, chunk
structures, or an in-band discriminator.

**A tool's format gallery is a corpus of unverified descriptions.** The corpus currently
recommends a Kaitai-generated reader as a differential oracle and recommends Kaitai partly
because it hands you a second implementation. This paper is the caveat: the value of that
oracle depends entirely on the provenance of the `.ksy`, and a description written by a
model, or contributed to a gallery and never validated against a corpus, is a second
implementation of *something*, not of the format. Ask where the description came from and
what corpus it was checked against before using it as an oracle.

**Grep generated description files for placeholder text.** The most alarming failure here
is a file that compiles cleanly, is counted as a success by the toolchain, and describes
nothing: a comment saying the specification is not feasible. A build that passes is not
evidence a grammar exists.

**Documentation does not transfer a formalism; examples partly do.** Supplying complete
manuals changed nothing at all, while five examples moved Spicy from zero. That is worth
knowing for its own sake and it also bounds the "just give the model the RFC" proposal.

**The ground-truth oracle is itself permissive, and the paper says so.** Pillow and
Wireshark decided which files counted as valid and which mutants counted as invalid. Both
are liberal readers, so "valid" here means "some permissive implementation accepted it".
Every accept-set measurement made against a real-world library inherits that library's own
accept-set, which is not the specification's.

## Specific

The per-model, per-DDL compilation heatmaps and the per-format precision and recall
tables. Table V's specification and manual-size counts for the six technologies. The
specific prompt templates. The claim that DFDL output "resembled valid XML" — a
DFDL-specific failure mode. The IPv4-header comparison figure showing the same fields in
all six syntaxes. The observation that Spicy, designed for network protocols, may lack
constructs for file formats, which the authors raise as future work rather than a result.

## Audit actions

- Establish the provenance of every machine-readable format description in the tree — a
  `.ksy`, a `.ddl`, a `.proto`, a DFDL schema, a Hammer or nom parser presented as
  generated from a grammar. Ask who wrote it, from what source, and against what corpus it
  was validated. `git log` on the description file and the commit message that introduced
  it are usually enough to tell. - Grep description and generated-parser files for
  `placeholder`, `TODO`, `incomplete`, `not feasible`, `impossible`, and for files that
  are almost entirely comments. A description that compiles and describes nothing is the
  study's most common "success". - For any generated or inferred recognizer on a trust
  path, ask for two numbers against two corpora: the fraction of a known-valid corpus
  accepted, and the fraction of a known-bad corpus rejected. If only one exists, say which
  direction is unmeasured. If neither exists, that is the finding. - In any file that
  names a combinator library or a generated parser, grep for raw `memcpy`, pointer casts
  to packed structs, and manual offset arithmetic. Their presence means part of the parse
  left the abstraction, and the accepted language is no longer the one in the grammar
  file. - Before using a second implementation as a differential oracle, check that it was
  derived from the specification and validated, rather than from a gallery, a model, or
  another implementation. - Where descriptions were generated for several formats, rank
  distrust by structure: length-prefixed, chunked and discriminator-driven formats first;
  flat fixed-field protocols last. - Where the oracle for "valid input" is a real-world
  library, name the library and note that its accept-set is not the specification's.

## Rules

Rule 2 primarily: the recognizer boundary is only worth what the grammar behind it is
worth, and this measures how little a generated grammar can be worth while still
compiling. Rule 3 secondarily and in two places: a generated parser deployed beside a
hand-written one is a differential, and a generated description used as a differential
oracle is only as good as its own accept-set. Rule 1 indirectly — the study's clean split
between formats generated correctly and formats never generated correctly is a split by
grammar class, though the paper does not put it that way.

## Limits

- `max_tokens` was capped at 2048 for every model and every format, and the paper does not
  control for truncation. A complete DFDL or DaeDaLus description of DICOM or NITF cannot
  fit in 2048 tokens, so "no model produced a valid DFDL file" is confounded with the
  budget. Treat the negative results for the verbose DDLs as bounded by that cap.
- All seven models predate December 2024, and no reasoning model was tested. The authors
  name this as the first future direction.
- Correctness was measured on four formats only — JPEG, GIF, Modbus, ARP — chosen because
  they had enough compiling specifications. Nothing here measures the remaining sixteen.
- Ground truth came from Pillow and Wireshark, which the authors acknowledge in discussion
  are themselves permissive. "Invalid" means "these two tools failed to parse it".
- Mutation fuzzing generated the invalid corpus, so the negative cases are random
  corruptions, not adversarial or specification-boundary inputs. A parser can reject every
  mutant and still accept every interesting malformation.
- No differential fuzzing against real libraries was done. The authors say it is what
  should be done before anyone builds a gallery of LLM-generated parsers, and that their
  released specifications "are not entirely validated to cover all components of the
  specifications".
- The manuals experiment was manual and unautomated, covered two DDLs and two formats, and
  was degraded by PDF-to-text conversion and upload size limits. It is an observation, not
  a controlled result.
- The corpus-size explanation for the success ordering is a correlation the authors offer,
  not a tested hypothesis. Expressiveness, syntax family and format-technology fit are all
  confounded with example availability.
- LLM outputs are non-deterministic even at temperature 0, which the paper documents and
  mitigates only by publishing model versions, prompts and code. Nothing here reproduces
  exactly.
- The recommendation that DDLs adopt YAML or JSON syntax so LLMs can generate them is an
  authors' opinion drawn from a compilation-rate correlation. It optimizes a DDL for
  generability, which is not the property a DDL exists to provide, and the paper offers no
  evidence that a YAML-syntax DDL yields more *correct* descriptions — Kaitai Struct is
  YAML and still produced 5 correct GIF and 15 correct ARP descriptions out of 140.

## Existing coverage

- `grammar-inference.md` is where this belongs. It already enumerates what each method
  produces — corpus mining, automaton learning, sequence models, fuzzing, and transcribing
  the specification — with the direction each errs in, and it has "A learned recognizer is
  a second parser" requiring that the filter reject strictly more than the parser behind
  it. An LLM recalling a format from training data is none of these five: it is neither an
  under-approximation from observed traffic nor a transcription of the standard, and it
  errs in both directions at once with no way to say which. The file has no entry for it.
  - `grammar-inference.md` also says an inferred artifact's value is comparison, never
  authority, and that "we learned the grammar" gets heard as "we enumerated the
  behaviour". That is exactly the misreading a compiling `.ksy` invites, and this paper
  quantifies it. - `differentials.md` recommends "a Kaitai-generated reader, another
  language's library, a spec-derived reference" as a differential oracle, and
  `grammar-classification.md` recommends Kaitai Struct partly because it generates readers
  in several languages and so hands you a second implementation. Neither file asks where
  the description came from. This paper is the provenance caveat both need. -
  `parser-combinators.md` covers DDLs as the grammar-as-separate-artifact, names DaeDaLus,
  DFDL, Kaitai, Parsley, Nail and PADS, has "'Verified' is a scoped claim; find the
  scope", and warns that a generator whose class cannot express the format leaves the
  context-sensitive parts bolted on outside the generated code — which is Llama's failure
  in a different guise. It has nothing on descriptions of unknown provenance. -
  `shotgun-parsers.md` has the "extract the recognizer" refactor test that generated
  descriptions are usually proposed to satisfy. - `python-idioms.md` is the only other
  file mentioning LLMs. Nothing in the tree names Spicy, DFDL, EverParse, GovDocs1, or any
  measurement of a generated parser's accept-set.
