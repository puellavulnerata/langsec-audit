# brady-papi-2026

## What it is

Brady and Smith (Dartmouth) built PAPI, a static analysis tool that computes where to
insert LangSec recognizers into an existing C program. It is the successor to the SHIELD
component of Brady's POTSDAM dissertation, written because general-purpose tools — Joern
in SHIELD's case — did not track validation status precisely enough across call
boundaries. The tool is under 6,700 lines of C++ on libclang and runs in two phases.
Phase 1 is an intraprocedural def-use analysis producing a summary for each function that
classifies, per call site and per argument, whether the value is PASS-THROUGH (a parameter
that reached the call unmodified), MODIFIED, LOCAL, or LITERAL. Phase 2 is a fixed-point
propagation over the call graph on a lattice of validation levels — CLEAN ⊏ CONTEXTUAL ⊏
SEMANTIC ⊏ SYNTACTIC ⊏ RAW ⊏ ⊤, meet taking the least-validated — where a PASS-THROUGH
argument inherits the caller's level and a MODIFIED or LOCAL one drops to RAW. A parse
point is any (function, parameter) whose computed level is weaker than the level its sink
requires; dominance analysis then removes any parse point that a surviving earlier one
dominates on all paths. Output is YAML naming the function, parameter, current and
required taint level, and a recommended parser. Evaluated on mosquitto 2.0.22, jq 1.8.1
and OpenSSL 1.0.1f. Source at github.com/jpbdart/papi-toolkit.

## Claims and figures

- **The three-codebase table (Section VI-D, Table II, and the deck's cleaner version).**
  mosquitto: 51 source files, 1,940 RAW data usages, 26 suggested parser locations, 0
  required parse points, 3.3 s. jq: 21 files, 6,614 RAW usages, 44 suggested, 0 required,
  2.4 s. OpenSSL: 735 files, 37,838 RAW usages, no suggested-location count given, 117
  required parse points, 72.1 s. Reduction from RAW usages to output is 98.7%, 99.3% and
  99.7%. Table V restates this as review burden: without provenance every RAW usage is a
  review item, with it the reviewer sees 26, 44 and 117.
- **Zero required parse points for two of the three (Section VI-D-2 and VI-E).** The
  authors read this as confirmation: mosquitto's `conf__parse_*` and `packet__read_*`
  functions and jq's `jv_*` value type system already validate before use, so "no
  untrusted input reaches security-sensitive sinks without adequate validation." The 26
  and 44 suggested locations are explicitly not missing parse points but a
  defense-in-depth checklist.
- **The synthetic example (Section VI-C, Figure 1).** 18 RAW usages reduce to 1 required
  parse point — a `printf(data)` format-string bug in a function that reads a socket and
  passes the buffer straight through. 94% reduction, and the one finding is the real one.
- **Heartbleed, with the authors' own qualification.** Section VI-D-2 says the payload
  length in `tls1_process_heartbeat` "is identified as carrying RAW taint into `memcpy`,
  consistent with CVE-2014-0160." Section VII-d then states that it does *not* surface as
  a required parse point, because the network data enters through struct fields of the
  `SSL *s` parameter rather than as a named function parameter; it appears only in the raw
  usage report with `langsec_parse_size` suggested. Struct field taint tracking is named
  as the future work that would close the gap. The deck makes the same admission on the
  slide after the one claiming the finding.
- **Where the RAW data is (Tables III and IV).** Top files: mosquitto `subs.c` 224,
  `database.c` 216, `conf.c` 189; jq `builtin.c` 1,245, `jv_aux.c` 773; OpenSSL `ectest.c`
  1,010, `bntest.c` 997. Top sinks receiving RAW data: mosquitto `fread` 84, `log__printf`
  83, `fwrite` 68, `strcmp` 58; jq `jv_free` 821, `jv_copy` 523; OpenSSL `memcpy` 1,167,
  `CRYPTO_free` 936, `BIO_printf` 896.
- **The sanitizer list is built in and short (Section IV-A-a).** PAPI recognizes a set of
  standard C library functions that elevate taint; `sscanf` and `strtol` are named as
  raising a RAW parameter to SYNTACTIC. Project-specific validators are declared with a
  `stratum:validates(index,LEVEL)` annotation on the parameter declaration in the header,
  and known output or initializer parameters with `stratum:suppress(REASON)`. Both are
  libclang `annotate` attributes needing no compiler change. Suppressed findings stay in
  the YAML marked `suppressed: true` with the stated reason rather than being dropped.
- **Soundness is stated relative to the call graph (Section IV-A-b).** Indirect calls
  through function pointers, callbacks registered with external libraries, and dynamically
  loaded code are all unresolved; PAPI conservatively treats an unresolved callee's
  parameters as MODIFIED. The authors state plainly that "an attacker who can route
  execution through an unresolved indirect call bypasses this analysis entirely."
- **Minimality is relative to the alias analysis (Sections III-A and VII-d).** A parameter
  is marked MODIFIED whenever its address is taken or it is passed by pointer to a
  function whose body is unavailable. The paper claims local minimality under dominance
  only, and says precise points-to analysis would strictly reduce the flagged set.
- **The hardening example (Section VI-H).** `mosquitto_set_username` in
  `plugin_public.c:247` validates UTF-8 but calls `strlen` on an unbounded string; the
  patch uses `strnlen` against the MQTT v5 65,535-byte limit and reuses the computed
  length. The authors state this fixes no known vulnerability.
- **Threats to validity the authors list (Section VI-G).** All three targets are mature
  and already validate; results would differ on less mature code. Conservative
  modification marking over-approximates. Header resolution was incomplete in all three
  projects — jq's generated `builtin.inc` is named — leaving functions with UNKNOWN
  parameter status and potentially missed flows.
- **Table I is a feature matrix, not a measurement.** Joern, FlowDroid, Fortify SCA, LLVM
  DataFlowSanitizer, Livshits & Lam, SHIELD and PAPI are compared on five checkbox axes.
  No tool was run against PAPI on the same code.

## Generalizes

- **"Validated" is not one bit, and the level matters at the sink.** The paper's four
  levels separate three things an audit routinely conflates: conformance to the grammar
  (SYNTACTIC), domain constraints on the value (SEMANTIC), and being safe for the
  particular language the value is about to enter (CONTEXTUAL — escaped for SQL is their
  example). A value that passed the recognizer and is then interpolated into a query has
  satisfied the first and not the third. The transferable habit is to ask "validated to
  what level, for which sink" rather than "is it validated", and to report the mismatch as
  a finding even though a validator demonstrably ran.
- **Transformation is where a validated type silently degrades.** PAPI's central rule is
  that a value derived from a validated one is RAW again, and the reasoning holds
  independently of the tool: the recognizer established membership in a language for the
  bytes it saw, and a decoded, concatenated, reassembled or reformatted derivative of them
  is a different string nobody has recognized. Enumerating the transformations applied
  after the recognizer boundary is a cheap and general audit move, and it is the same
  concern as the canonicalization gap seen from the caller's side.
- **A taint tool's data model is a second accept-set, alongside its sanitizer list.** The
  corpus already treats the sanitizer list as the tool's accept-set. This paper supplies
  the other half with an unusually clean demonstration: PAPI tracks named function
  parameters and not struct fields, so a network daemon that reads packets into a struct
  and passes the struct around has almost nothing for it to see. Two of the three targets
  scored zero required parse points, and the third was the Heartbleed release of OpenSSL
  with the Heartbleed length arriving through a struct field. When a static tool reports
  no findings on input-handling code, the first question is what its model covers —
  struct and union fields, globals, heap objects, arrays, indirect calls — and the answer
  usually explains the result.
- **Static placement tooling buys triage, not a security property.** The honest reading of
  98.7–99.7% is a reduction in review burden from a denominator nobody was ever going to
  review. It does not establish that the remaining list is complete, that its items are
  true positives, or that the program recognizes its input before processing it.
- **A suppression that survives in the output with a reason is auditable; one that
  disappears is not.** PAPI keeping suppressed findings in the YAML with the stated reason
  is a practice worth requiring of any baseline file, `nolint` comment or annotation
  scheme encountered during an audit, because otherwise the suppressions are an unwritten
  extension of the tool's accept-set.
- **Ask what "sound" is relative to.** Every source-level taint tool draws the same
  boundary at indirect calls, external callbacks and dynamically loaded code, and the
  paper says so about itself. A report that repeats a tool's soundness claim without that
  scope has overstated it.

## Specific

- Every count — 1,940 / 6,614 / 37,838 RAW usages, 26 / 44 / 117 outputs, 3.3 / 2.4 /
  72.1 seconds — is a property of those three versions analysed with this tool, and the
  reduction percentages are ratios between two of the tool's own outputs.
- The `stratum:validates` and `stratum:suppress` spellings, the YAML schema, the libclang
  and LLVM version requirements, and the C-only scope are implementation facts.
- The lattice's top and bottom (⊤ for unknown, CLEAN for literals) and the four-way
  PASS-THROUGH / MODIFIED / LOCAL / LITERAL classification are PAPI's vocabulary; the
  corpus already says the same things as "the object is still what the recognizer said it
  was" and "a derived value has not been recognized."
- The mosquitto `strnlen` patch is an illustration of the workflow, not a vulnerability;
  the authors say the original is likely safe in practice.
- The Heartbleed narrative is about OpenSSL 1.0.1f, chosen because it is the vulnerable
  release, and is a demonstration on a known bug rather than a discovery.

## Audit actions

- **When a taint or SAST tool reports nothing on input-handling code, audit the tool's
  model before believing it.** Ask specifically whether it follows values through struct
  and union fields, globals, heap allocations and indirect calls. This paper is the
  citable instance: zero required parse points on an MQTT broker, and the Heartbleed
  length invisible because it arrives in a struct.
- **Read the tool's sanitizer list and treat each entry as a claim to check.** PAPI's
  built-in list elevates a parameter to SYNTACTIC on `sscanf` and `strtol`; whether either
  actually establishes anything depends on the format string and on whether the caller
  checks the return value and `endptr`, neither of which the classification looks at.
- **Ask "validated to what level, for which sink" and report level mismatches.** Grammar
  conformance, domain validity and escaping for the sink's runtime language are three
  different properties, and the sinks in the code demand different ones.
- **List the transformations applied to data after the recognizer boundary** — decoding,
  reassembly, concatenation, reformatting, unit conversion — and for each ask what
  re-establishes membership in the language. Anything that produces a new value has left
  the validated type behind.
- **Where a validation is proposed or already exists in a callee, check what dominates
  it.** A check reachable by one call path but not another is not a boundary; PAPI's
  dominance step is the mechanical version of the question, and it is worth asking by hand
  wherever a codebase claims a chokepoint.
- **Where a suppression mechanism exists, require the suppressions to be enumerable with
  reasons**, and read them: they are undocumented additions to whatever the tool's clean
  report is taken to mean.
- **Do not repeat a tool's soundness claim without its scope.** State the call-graph
  boundary — unresolved indirect calls, library callbacks, dynamically loaded code — in
  the same sentence.

## Rules

Rule 2, and only in a weakened form. The tool locates the point after which a value is
adequately validated for its sink, which is Step 3's question asked per parameter rather
than per input. That difference is the thing to carry: a program can satisfy PAPI's
soundness criterion — no untrusted value reaches a sink below its required level — while
having no recognizer boundary at all, because the criterion is met by a sufficient
scattering of per-value checks. That is the shotgun-parser pattern passing an
automated audit, and the paper's framing does not distinguish the two. Rule 1 is not
engaged: nothing in PAPI reasons about the class of the input language, and its
recommended parsers are named strings in a YAML field. Rule 3 not at all.

## Limits

- **Three codebases, all mature, specific versions.** The authors say results may differ
  on less maintained code and expect more required parse points there. No population claim
  is available from three targets.
- **The zero results are not evidence of correct input handling.** They are the output of
  a model that does not track struct fields, on programs whose network input arrives in
  structs. The paper's own OpenSSL section proves the model has this hole while the
  mosquitto and jq sections read the zeros as confirmation.
- **The 117 OpenSSL parse points were not triaged.** They are described as "to be
  evaluated" and concentrated in the handshake and DTLS record layers; no count of true
  positives is given, and no finding other than the Heartbleed site is named.
- **No accuracy measurement of any kind.** No false-positive rate, no false-negative rate,
  no ground truth corpus, no baseline tool run on the same code. Table I compares
  advertised features.
- **The reduction percentages have a chosen denominator.** "Every RAW data usage" is not a
  review workload anyone had; the comparison is against a straw baseline, not against
  existing triage practice.
- **Soundness holds only over the constructed call graph**, and minimality only relative
  to a def-use analysis with no alias analysis, which marks a parameter MODIFIED whenever
  its address is taken or it is passed by pointer into an unavailable body.
- **Header resolution failed in all three projects**, leaving UNKNOWN parameter status and
  possibly dropped flows; jq's generated `builtin.inc` is the named case.
- **The sink requirement function is undescribed.** `Required(f,p)` — the minimum level
  each sink demands — has no stated derivation procedure and no table in the paper, so the
  sink policy is configuration the evaluation does not expose.
- **STRATUM, the framework the annotations are borrowed from, is cited as work in
  progress** with no published results; the deck sketches it as an IR-level pattern
  matcher over 23 memory-safety and three injection CWEs, which is unevaluated here.
- Anything about binary lifting, Haskell solvers, DYNAMO integration or automated parser
  insertion is future work, not a result.

## Existing coverage

- `shotgun-parsers.md` has the closest material and already carries the critical
  calibration: tainted path length as the quantitative handle (Underwood and Locasto,
  measured over 55 Android applications), and the caution that every taint tool's
  sanitiser list is its own accept-set, so one function on it that does not do its job
  turns every suppressed finding into a false negative. It also already notes that
  exploitability depends on the sink's language at runtime, which is the honest version of
  PAPI's CONTEXTUAL level. What the file does not have is the second accept-set — the
  tool's *data model* — and PAPI's struct-field blindness is a clean, citable
  demonstration of it.
- The note on `brady-data-mediation-2021` covers the same group's earlier POTSDAM/SHIELD
  paper and concluded it did not clear the bar for having no measurements. PAPI is the
  built and evaluated successor, and it answers that objection only partly: it has
  numbers, but they are counts of its own output rather than accuracy against ground
  truth. That note's critique of ranking placement by access frequency does not apply
  here; PAPI ranks by nothing, it filters.
- `reporting.md` already requires the language class and recognizer class per input in the
  summary table, which is the axis PAPI does not touch.
- `grammar-classification.md` and `context-sensitivity.md` cover what a recognizer has to
  be; nothing in PAPI's output constrains that, so its "recommended parser" strings do not
  connect to anything the skill would recommend.
- Nothing in the tree currently discusses graduated validation levels as a vocabulary, or
  the practice of keeping suppressed findings visible with reasons.

**Verdict: clears the bar narrowly, and for a caution rather than a recommendation.** The
usable output is one calibration — a static tool's zero is a statement about its data
model, demonstrated on a codebase that contained Heartbleed at the time — plus the
level-mismatch question at sinks. The placement algorithm itself, and the reduction
percentages, support nothing an auditor should repeat.
