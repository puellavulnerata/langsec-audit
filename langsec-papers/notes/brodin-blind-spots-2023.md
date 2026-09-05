# brodin-blind-spots-2023

## What it is

Henrik Brodin, Marek Surovič and Evan Sultanik (Trail of Bits), *Blind Spots: Identifying
Exploitable Program Inputs*, LangSec / IEEE SPW 2023. DARPA SafeDocs work. A blind spot is
defined as any input to a program that can be arbitrarily mutated without affecting the
program's output. The paper formalizes that notion as an extension to Schwartz, Avgerinos
and Brumley's SIMPIL operational semantics for dynamic taint propagation, adding label
provenance so that each output can be traced back to the specific input bytes that
produced it; builds a detector on top of universal taint tracking in PolyTracker, a fork
of LLVM's DataFlowSanitizer; and evaluates it on MuPDF's `mutool` rendering 1,087 PDFs
from the GovDocs corpus to PostScript. The point of the exercise for an auditor is that
the blind-spot set is a *measurable property of a parser plus an input*, computed
automatically, and its shape reveals lexical permissiveness: a blind spot that begins in
the middle of a format keyword means the parser stopped reading the keyword early.

## Claims and figures

- **The definition, and how it differs from a cavity** (Section 1). Blind spots generalize
  Albertini's *file cavities* — unused space created by the structure of surrounding data.
  The difference is that a cavity is a property of the format and a blind spot is a
  property of the format *and the program and its execution environment*. Their example: a
  JPEG's image content is a blind spot to a parser that only reads EXIF, and the EXIF is a
  blind spot to a converter targeting a format with no EXIF. A parser for which EXIF is
  *not* a blind spot will render a crafted image differently from one for which it is.
- **The formal content** (Section 3). SIMPIL tracks only whether a value is tainted, not
  from where. The extension adds three mappings: ε from variables and memory addresses to
  unique taint labels, κ from *canonical* labels (assigned directly from an input) to
  source and offset, and γ from *union* labels to their parents. γ implicitly defines a
  DAG of out-degree at most two; a recursive ψ walks it to recover the canonical ancestors
  of any label. Equation (1) defines the blind-spot set as the union of the never-read
  inputs and the inputs that appear in no output's ancestry.
- **The taint policy is part of the definition, and this is the load-bearing bit**
  (Section 3.3, Figure 2). Data flow alone is not enough: a byte that never reaches an
  output can still determine whether output happens at all. The PRECOND rule unions the
  taint of every value that affects control flow with all labels created in the branch it
  influences, so a byte in a path condition is not a blind spot even though its value is
  never written. Table 1 traces Algorithm 1, where a constant `d = 5` written to output
  carries the taint of the condition that guarded it. Without this policy the tool would
  report false blind spots.
- **The scaling problem and its fix** (Section 4). DFSan stores label unions in a 2ⁿ × 2ⁿ
  matrix, needing Θ(2^(2n−3)·n) bytes for n-bit labels; going from 2¹⁶ to 2³² labels would
  need over 73 exabytes of RAM. The 2¹⁶ limit was enough for several hundred input bytes,
  and a 2021 DFSan refactor to match MSan's memory layout cut the effective limit to 2³ =
  8. The authors forked the last pre-refactor DFSan and replaced the union matrix with a
  memory-mapped file holding a fixed-size parent-pair entry per label — the γ mapping as a
  data structure. Algorithm 2 then recovers the blind spots in O(n) in the number of
  labels.
- **The corpus and the headline numbers** (Section 5). 1,087 PDFs sampled from GovDocs,
  totalling over 622 MB, averaging 572 KB, largest 9.6 MB. 33.5 MB of blind spots found,
  averaging 30.8 KB per file; some files had none and one had 1.07 MB. **On average at
  least 5% of each PDF is completely ignored by the parser.** PostScript was chosen as the
  output format specifically because its lack of compression limits taint-union explosion;
  the authors note results could differ for a raster target, e.g. more font-related blind
  spots. Instrumented runtime was under a minute per PDF.
- **Validation, and the asymmetry in the error bounds** (Section 5.1). All 33.5 million
  classified blind-spot bytes were mutated and re-run through the uninstrumented program;
  all produced identical output, for a **0% false-positive rate**. Of bytes *not*
  classified as blind spots, 89% did affect output, bounding the **false-negative rate
  above by 11%**. The authors are careful about which bound is which: Type I error is
  tight, Type II is a loose upper bound, because a byte can be almost-arbitrarily mutable
  with an undetected data dependency — their example is a source comment, mutable except
  for the delimiter. Detection over the corpus took several hours; mutation-based
  validation took about a month of compute.
- **Blind spot content, and the actual bug found** (Section 5.2, and Section 1). 63,194
  unique blind-spot prefixes of length at most seven, and 338,943 unique byte sequences of
  length at most seven *preceding* one. Prefixes are diverse and almost all one byte long;
  the preceding sequences are multi-byte and comprise PDF tokens. Of 1,029,129 unique
  suffix/prefix pairs adjacent to a blind-spot boundary, the pair `...endobj` followed by
  a blind spot is in the top 0.01%. That is the signature of a real defect the authors
  found by hand: an optimization in MuPDF sometimes checks only the leading `e` of
  `endobj`, accepting `eXXXXX`, where the standard requires the full token and a different
  implementation will scan past the erroneous token looking for the correct delimiter.
  Also in the top hundredth of a percent: whitespace after `stream` is ignored; `obj` is
  entirely ignored when preceded by a space; the dictionary delimiters `<<` and `>>` are
  frequently skipped.
- **Where blind spots sit in a file** (Section 5.3). Figure 4: the proportion of a PDF
  that is blind spots falls with file size, suggesting the *absolute* number of blind-spot
  bytes in a typical PDF is roughly constant. Figure 5: contiguous blind spots average
  **42 bytes with a standard deviation of 1.72 KB** — most are single bytes, a nontrivial
  number exceed 1 KB. Figure 6: blind-spot bytes concentrate at the beginning and end of
  files. Figure 7: the *longest* contiguous blind spots are in the first 10–20% of the
  file, not at its very start.
- **Semantic context via parse-tree derivations** (Section 5.3, Table 4). PolyFile assigns
  each input byte one or more derivations — paths through the PDF parse tree. Bytes can
  have more than one when the file is a polyglot. The most frequent derivation containing
  blind spots is the bare root `application/pdf` (559,430 bytes), meaning most blind-spot
  bytes are in portions of the file with no semantic purpose at all. Then dictionary keys
  (346,492), then the XREF table (303,713), then embedded JPEG (120,125). Figure 9 shows
  blind spots concentrated in a few derivations with a long tail across many.
- **A redundancy case worth naming** (Section 5.3, closing). A PDF stream's length can be
  given by a `/Length` key in the preceding dictionary or implied by the position of the
  required termination token. If both are present they must agree, and where they disagree
  most parsers ignore the declared length and defer to the token — making the dictionary
  entry a blind spot.
- **Portability claim** (Abstract, Section 6). "Nothing in the technique is tied to PDF in
  general, so it can be immediately applied to other notoriously difficult-to-parse
  formats like ELF, X.509, and XML." Future work named: detecting
  *almost*-arbitrarily-mutable input, and comparing blind spots across two instrumented
  parsers to find differentials.
- **Prior exploitation of blind spots**, cited as motivation (Section 1): aCropalypse
  (CVE-2023-21036), where cropped image data persists in a blind spot and is recoverable,
  and which this tooling was used to detect; circumventing code signing in Android
  binaries; coercing CAs to emit certificates for unauthorized common names; HTTP request
  smuggling and parameter pollution.

## Generalizes

**Coverage measured by data flow is stronger than coverage measured by reads, and the
difference is the interesting part.** The corpus already asks for covered fraction, cavity
count and largest cavity, obtained by having the parser record the intervals it consumed.
A byte can be read and still be a blind spot — the `/Length` value MuPDF reads and then
overrides is exactly that. Interval-union coverage counts it as covered; taint provenance
counts it as inert. Where a project can afford the instrumentation, "bytes that provably
cannot affect output" is the honest denominator, and it is strictly larger than "bytes
never read." Where it cannot, say which of the two measures the numbers in the report are.

**A blind spot that begins inside a token is a lexer bug, and the boundary statistics find
it without knowing the grammar.** This is the transferable technique and it is
format-agnostic: tabulate the byte sequences immediately preceding every blind-spot
boundary, sort by frequency, and look for the format's own keywords appearing truncated.
`endobj` split across a boundary led the authors straight to MuPDF accepting `eXXXXX`. Any
recognizer that checks a prefix of a keyword and skips the rest produces the same
signature, and the signature is visible before anyone reads the lexer. This is a *finding
generator*, not just a measurement.

**Redundant encodings of the same fact produce blind spots at whichever copy the parser
ignores, and that copy is where a differential lives.** Wherever a format states a length,
count, or offset twice — declared value and terminator position, header and footer, index
and scan — one parser will prefer one and another the other, and the ignored copy is free
space for the preferring parser. Grep the format specification for "must agree" and check
which side each implementation actually believes.

**The false-positive rate and the false-negative rate here are not symmetric, and a report
must not treat them as one number.** Confirming a blind spot is cheap and exact: mutate
and re-run. Confirming a *non*-blind-spot is a search over the power set of input bytes,
so 11% is an upper bound obtained from random mutation, not a measurement. Any tool built
on this principle inherits the asymmetry. Trust "this is inert" and treat "this is live"
as unproven.

**Detection is cheap and validation is not.** Several hours to instrument and run 1,087
files; about a month of compute to validate the answers by mutation. A project adopting
this gets the measurement at CI cost and the confidence interval at research cost. Budget
for the first, and do not promise the second.

**Blind spots depend on the output, so the measurement has to name it.** Rendering PDF to
PostScript and rendering the same PDF to PNG give different blind-spot sets, because
embeddable fonts survive one target and not the other. The general statement is that the
blind-spot set is a property of the triple (input, program, observed output channel), and
a report quoting a coverage number owes all three. This is also what makes it a
differential detector: two consumers of one artifact have different blind spots by
construction, and every byte inert to the verifier and live to the renderer is a
candidate.

**Ignorable space is carrying capacity, quantified.** The corpus already states the
principle. This paper puts numbers on it for one parser and one format: 5% of an average
file, a 42-byte mean run, over a megabyte in the worst observed file. That is enough to
say what class of payload fits and to argue for the measurement.

## Specific

The PDF token names — `endobj`, `obj`, `stream`, `<<`/`>>`, the XREF table, `/Length`
versus the termination token — and the derivation tables that depend on PolyFile's PDF
grammar. The GovDocs corpus and its size distribution. MuPDF's leading-`e` optimization.
The PostScript output choice and its compression rationale. The DFSan union-matrix numbers
and the 2021 refactor, which are facts about one tool at one time. The claim that blind
spots concentrate at the head and tail of a file is specific to a container format with
leading and trailing metadata that rendering does not need; a streaming protocol would
show nothing like it.

## Audit actions

- Ask for the covered fraction and say which coverage it is: bytes read, or bytes that can
  affect output. If the project can instrument taint flow, the second is the number worth
  having and the gap between the two is itself a finding.
- Tabulate the byte sequences immediately preceding blind-spot (or uncovered-region)
  boundaries and look for the format's keywords appearing truncated. A boundary falling
  inside a token is direct evidence that the recognizer accepted a prefix of it.
- Grep the format specification for redundantly encoded facts — a declared length beside a
  terminator, a count beside an index, a header size beside a footer size — and for each,
  establish which copy each component in the system believes. The ignored copy is
  attacker-writable space and a differential site in one step.
- Where a signature, scanner or verifier and a consumer read the same artifact, ask for
  the set difference of their blind spots. Bytes inert to the verifier and live to the
  consumer are the exploit primitive, and this is a measurement rather than an argument.
- Treat "inert" and "live" as claims with different strengths. A blind-spot classification
  can be confirmed by mutation; a non-blind-spot classification cannot be, short of
  exhaustive search, so do not report the complement as established.
- Name the output channel whenever quoting a coverage or blind-spot number. The same
  parser over the same file has different answers for different targets.
- For a format that permits arbitrary binary blobs unconnected to the document model,
  expect a nonzero floor on blind spots and do not report their existence as the finding.
  The finding is their size, their position, and whether any keyword boundary falls inside
  one.
- Where instrumentation is impossible, the cheap approximations from
  `filters-and-detectors.md` still apply: syscall and library tracing for read lengths and
  accessed offsets.

## Rules

Rule 2 mainly, at artifact level: 5% of an accepted document reaching downstream
components without ever having been examined means recognition did not cover the input,
whatever the parser returned. Rule 3 by way of the differential application: differing
blind spots between two readers of one artifact is disagreement made measurable, and the
authors name it as future work rather than demonstrating it. Rule 1 indirectly — the
accepted language is wider than the specification wherever a keyword is checked by prefix.

## Limits

- **One parser, one format, one output target.** Every number is MuPDF's `mutool`
  rendering PDF to PostScript. Nothing is measured for ELF, X.509 or XML; the claim that
  the technique applies there is an assertion in the abstract and conclusion, unevaluated.
- **The 5% figure is a corpus average over GovDocs**, a forensic corpus of real-world
  government documents. It is not a claim about PDFs in general, about PDFs on any
  particular network, or about any other parser of the same corpus. There is no comparison
  against a second PDF implementation.
- **The 0% false-positive rate is exact for the mutations performed** — every classified
  byte, mutated and re-run — but it is a per-byte mutation, not a joint mutation of
  combinations, so it establishes that no single classified byte affects output rather
  than that no combination does.
- **The 11% false-negative bound is loose by the authors' own statement**, obtained by
  random mutation of a sample of unclassified bytes, and inflated by inputs that are
  nearly but not fully mutable. The true rate is lower by an unquantified amount.
- **The instrumentation is LLVM-bound.** It requires source that compiles under LLVM or a
  binary that can be lifted to LLVM IR. There is no black-box path, and the authors name
  that as future work.
- **The runtime figures are for one configuration** and were obtained on an output format
  chosen to keep taint-union explosion down. Compression is explicitly called out as a
  driver of label explosion, so a compressed output target may not be tractable at all.
- **The differential application is proposed, not performed.** No pair of parsers was
  compared and no differential was found by this method in this paper. The MuPDF `endobj`
  defect was found by human inspection of the boundary statistics, not by an automated
  differential.
- No claim is made that any blind spot found in the corpus was malicious or exploited; the
  exploitation examples (aCropalypse, Android code signing, CA misissuance, request
  smuggling) are prior work cited as motivation.
- The formalism is an operational-semantics extension with a soundness argument by
  construction; there is no proof that the implementation realizes the semantics.

## Existing coverage

- `trust-chains.md`, "Coverage: the bytes nobody parses," is the closest match and already
  carries cavities as unparsed space, the recommendation to record consumed intervals and
  report **covered fraction, cavity count, largest cavity**, overlap as the second output
  of the same instrumentation, and "a parser that cannot say what it read cannot support
  any claim about what an artifact contains." This paper refines the *definition* of the
  measurement, not the recommendation to take it.
- `pdf-format.md` has "Cavities are structural here, not accidental," the absence of an
  object end field with conventional cross-reference tables, unreferenced and free-list
  objects and pre-header bytes as cavities, self-extracting and polyglot constructions
  living in them, and `/Length` as an indirect reference with its cycle traps. The
  `/Length`-versus-termination- token redundancy and MuPDF's leading-`e` acceptance are
  not there.
- `filters-and-detectors.md` lists coverage and cavities among the structural features
  with a near-zero benign base rate, and already names taint-tracking instrumentation as
  the way to map input bytes to the code that consumed them.
- `format-design.md` carries "ignorable space is carrying capacity"; `differentials.md`
  carries the same idea for error-correction margin, and its "Where a second parser hides"
  section covers the verifier/consumer split this technique would measure.
- `shotgun-parsers.md` has tainted path length as a quantitative handle and the warning to
  read a taint tool's output for what it is, including that every such tool depends on its
  own list of sanitizer functions.
- Not present anywhere: blind spots as distinct from cavities (read-but-inert bytes); the
  control-flow taint policy that makes the distinction sound; boundary-context statistics
  as a lexer-bug detector; the DFSan scaling limits; and every number in this paper. The
  boundary-statistics technique and the read-versus-inert distinction are the increment.
