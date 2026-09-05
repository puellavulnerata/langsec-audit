# applegate-picklefuzzer-2026

## What it is

Applegate (Brigham Young) and Kellas (Columbia) built PickleFuzzer, a grammar-based
generation fuzzer that differentially tests the three pickle implementations shipped
inside CPython against each other. Pickle has no specification; the format is defined by
those implementations, which are `pickle` (the Python deserializer), `_pickle` (the C
deserializer that `pickle.loads` prefers), and `pickletools` (a disassembler, written for
analysis rather than execution, and the parser every known pickle security scanner depends
on). That last fact is the security argument: a scanner that reads a model file with
`pickletools` and a loader that executes it with `_pickle` are two parsers of one byte
string, and where they disagree the scanner's verdict is about a different program. Having
no specification to generate from, the authors read the implementations and wrote a
grammar over the opcodes — 68 of them per the deck — sorting each into four argument
shapes: no argument, fixed-length argument, fixed-length count followed by a
variable-length argument, and character-delimited variable-length argument. Each fuzzing
iteration generates a program of 1–20 opcodes terminated by STOP, attaches randomly chosen
metadata (an `encoding` from UTF-8, UTF-16, ASCII or Latin-1, and a `buffers` out-of-band
buffer argument), runs it through all three modules in a fixed container, and compares two
behaviors: whether an exception was raised, and — for the deserializers only — the
contents of the pickle machine's three storage areas, the stack, the metastack and the
memo. About 1,400 lines of Python plus roughly 150 lines of patches to the target modules
that expose the storage areas, remove I/O, and hook `find_class` so that import opcodes
resolve deterministically to one of three inert objects rather than executing anything.
Environment fixed at Ubuntu 24.04 and Python 3.13.0 in Docker.

## Claims and figures

- **Two campaigns, 14 discrepancies (Section V-B-2).** A 168-hour run at default limits
  produced over 42 million error-discrepancy payloads and about 1,500 storage-discrepancy
  payloads, triaged to 13 discrepancies; all 13 appeared in the first 6 minutes and half
  within 2 seconds. A 12-hour run with relaxed size limits added 1 more, within 10
  minutes. Every discrepancy-triggering payload was 1 to 5 opcodes long, average 2.4.
- **Which module is the odd one out (Section V-B-2).** 13 of the 14 are error
  discrepancies and 1 is a storage discrepancy. `_pickle` differs from the other two in 9
  cases (64%), `pickletools` in 4 (29%), `pickle` in 1 (7%).
- **Four are exploitable, and they are exactly one shape (Section V-C).** The security
  criterion was narrow and mechanical: a discrepancy where `pickletools` raises an error
  and at least one deserializer does not, because every public scanner the authors know of
  — picklescan, ModelScan, fickling — parses with `pickletools`. Four qualify (#1, #2, #3,
  #5). Disclosed to huntr.com under its Model File Vulnerability category and awarded a
  $750 bounty.
- **The worked bypass (Section V-C-3 and Figure 2).** Discrepancy #1: the deserializers
  parse INT and LONG arguments with base 0, so `0x1337` is a valid integer, while
  `pickletools` pins base 10 and raises. A 35-byte file containing `I0x1337` followed by
  an import and invocation of `posix.system('whoami')` makes `picklescan` print
  `invalid literal for int() with base 10: b'0x1337'` as a parsing error and then report
  `Scanned files: 0 / Infected files: 0 / Dangerous globals: 0`. Both `pickle` and
  `_pickle` load it and run the command. The scanner's parse failure is printed and then
  discarded; the summary reads clean.
- **The eighteen root causes (Table I).** Fourteen from the fuzzer, fourteen from manual
  analysis, ten in common, eighteen in the union. The ones worth carrying as probes: #1
  base 0 versus base 10 integer arguments; #2 newline-terminated opcode arguments
  truncated at a NUL byte by `_pickle` and rejected by the others; #3 `pickletools` has no
  encoding support, so byte-to-string conversion differs; #4 `pickletools` errors on any
  items left on the stack at STOP where the deserializers do not; #5 `pickletools` errors
  when a memo key is set twice; #6 `_pickle` may decode an INT argument as boolean
  True/False rather than 1/0; #7 a BINSTRING length above `0x80000000` is positive and
  valid to `_pickle` and negative and invalid to the others; #8 `pickle` errors when
  APPENDS or ADDITEMS immediately follows a MARK; #9 the PUT argument is constrained to
  `ssize_t` in `_pickle` only; #10 large memo indices produce an out-of-memory error in
  `_pickle`; #11 `_pickle` requires a NEWOBJ or NEWOBJ_EX argument to be a tuple where the
  others accept any iterable; #12 whitespace in a FLOAT argument errors only in `_pickle`;
  #13 `_pickle` checks BUILD's `state` against `Py_None` while the others check falsiness;
  #14 for FRAME, `_pickle` requires exactly n bytes to remain and the others accept up to
  n; #15 an opcode split across two frames errors only in `pickle`; #16 overlapping frames
  are rejected by `pickle` and allowed by `_pickle`; #17 REDUCE's `args` must be a tuple
  in `_pickle` only; #18 BUILD's `slotstate` must be a dict in `_pickle` where the others
  check falsiness.
- **Fuzzing against manual analysis (Section V-D).** One researcher experienced in
  auditing Python, with no knowledge of the fuzzer's results, spent about 60 person-hours
  and found 14 discrepancies at roughly one every four hours. Ten matched the fuzzer's.
  Four were missed by the fuzzer: #7 and #9 need large integer arguments the generator
  never produced, and #15 and #16 need a precise relation between an opcode argument and
  the program's overall size that the generator has about a 2⁻¹⁵⁶ chance of hitting. Four
  were missed by the human (#12, #13, #17, #18). The authors' own reading of the
  ten-minute plateau is that PickleFuzzer may be "finding 'shallow' bugs and then failing
  to make progress."
- **Disclosure outcomes (Table I and Section VI-C).** All eighteen were filed as CPython
  issues; six fixes had been released at publication. Several remain Open or Not Fixed,
  including the security-relevant #2. Because pickle has no specification, it was often
  unclear which implementation should change, and maintainers declined some fixes as not
  worth the added checks. Issue #5 was independently found and reported by a third party.
- **What the oracle deliberately cannot see (Sections III-B-3 and III-C).** Exception
  *types* are not compared, because CPython has never standardized which exception each
  implementation raises for the same runtime error; comparing types would have flooded the
  results. Timing and resource-consumption differences are excluded by design, since
  `_pickle` exists to be faster. Storage state is compared only between the two
  deserializers, by casting every value to a string and stripping addresses, because
  Python's `==` versus `is`, truthiness coercion, and ASLR in reprs all break naive
  comparison. Error discrepancies were deduplicated automatically; storage discrepancies
  by hand.

## Generalizes

- **A format defined only by its implementations has as many specifications as it has
  implementations, and shipping them together does not make them agree.** Three
  implementations, two languages, one CPython release, one maintainer — and the C one
  differs from the other two in 9 of 14 cases. Common origin, common repository and common
  release are not reasons to skip the differential hunt; they are the reason nobody ran
  it.
- **The analysis library is a third parser, and it is the one security depends on.**
  `pickletools` was written as a disassembler for humans and was promoted, by every
  scanner in the ecosystem, into the recognizer that gates execution. Any format whose
  security tooling reads it through a library the executor does not use has this shape: a
  linter, a disassembler, a pretty-printer, a schema validator, an SBOM generator, an IDE
  plugin. Enumerate them alongside the executing parser and ask whether the two have ever
  been compared.
- **A parse error in a scanner is a verdict only if someone decided it is.** The published
  picklescan transcript prints the parse failure and then reports zero infected files. The
  exception is not an obstacle to the attack, it *is* the attack — four of the fourteen
  discrepancies are exploitable precisely because they make the analysis parser throw. For
  any filter, find what happens on parse error and follow it to the caller: "could not
  parse" and "clean" must be distinguishable at the point the decision is made.
- **Divergent numeric-literal leniency is a high-yield probe wherever two parsers read the
  same numbers.** Here it is base 0 against base 10 — in Python, `int(s, 0)` accepts `0x`,
  `0o` and `0b` prefixes and `int(s, 10)` does not, and both spellings are in CPython. The
  general form is one parser using the host language's permissive conversion while the
  other pins a base or a format.
- **Reimplementing a format in C beside a managed language generates a stable family of
  differentials.** NUL truncating a delimited argument (#2), a length above `0x80000000`
  read as positive by one side and negative by the other (#7), a value clamped to
  `ssize_t` in one implementation only (#9), a large index that exhausts memory (#10).
  These are the familiar C string and signedness defects showing up as disagreements
  rather than as memory corruption, because the other side of the comparison is
  memory-safe.
- **Type strictness that only one implementation enforces is a differential, and it points
  the wrong way for scanners.** "Must be a tuple" versus "any iterable" (#11, #17), `is
  None` versus falsy (#13, #18), "exactly n bytes remain" versus "up to n" (#14). The
  stricter implementation rejects inputs the lenient one executes, which makes strictness
  a virtue in a deserializer and a bypass generator in an analyser.
- **Framing is its own differential family.** An element split across two frames, two
  frames that overlap, and a frame declaring more bytes than remain (#14, #15, #16) are
  three questions to ask of any format with an outer framing layer over an inner record or
  opcode stream, and all three separated implementations here.
- **Differential fuzzing and reading the code find different bugs, with a number
  attached.** 60 person-hours produced 14 findings; ten minutes of fuzzing produced 14;
  the overlap was 10 out of a union of 18. Neither method subsumes the other, and the
  authors explain why theirs missed what it missed — the generator could not produce large
  enough integers or the exact frame-size relations. A recommendation to fuzz should not
  be phrased as a substitute for reading the implementations.
- **Grammar-based generation produces only well-formed inputs, so it cannot find
  error-handling differences on malformed ones.** The authors say so, and it is the caveat
  to attach to any grammar-fuzzing recommendation; mutation-based fuzzing is the
  complementary technique because it need not respect the grammar.
- **A campaign that plateaus in ten minutes has measured its generator, not its target.**
  Everything found in a week arrived in the first six minutes. Read that as a property of
  the input generator rather than as evidence the target is now clean.
- **State the oracle's granularity when reporting a differential result.** Comparing only
  "was an exception raised" and not which one means implementations that fail differently
  are recorded as agreeing. The reason here is itself a finding about the project: CPython
  has not standardized exception types across its three implementations.

## Specific

- The eighteen root causes are facts about three modules in CPython 3.13.0. Elsewhere they
  are probe ideas, not findings.
- The pickle machine's three storage areas as the comparison surface, and the `encoding`
  and `buffers` Unpickler arguments as the metadata dimension, are pickle's structure.
- Hooking `find_class` to return one of three inert objects chosen by hashing its
  arguments is a pickle-specific answer to the problem that the format's opcodes import
  and invoke arbitrary code; a fuzzer for a format that does not execute needs nothing
  like it.
- String-casting values and stripping addresses before comparison is an artifact of
  Python's equality semantics and of ASLR appearing in reprs.
- The claim that no maintained alternative implementations exist — Jython stopped at
  Python 2.7, IronPython and PyPy named as little used — describes the pickle ecosystem in
  early 2026.
- The $750 bounty, the huntr Model File Vulnerability category, and the Hugging Face model
  counts are ecosystem facts with no bearing on any other format.

## Audit actions

- **For a format with no written specification, enumerate every implementation in reach —
  including analysis-only ones — and treat the set as the specification.** Step 1's
  finding #1 (no grammar exists) gets a sharper second half here: the de facto grammar is
  whatever N implementations agree on, nobody has computed that intersection, and the
  format's own maintainers cannot say which implementation is right when they disagree.
- **Wherever a scanner, linter or policy engine parses an artifact something else will
  execute, name both parsers and check whether they are the same code.** If the analyser
  uses a disassembler, a dump utility or an inspection library, that is a differential
  site with a demonstrated exploit class.
- **Find the scanner's behavior on parse error and follow it to its caller.** A tool that
  prints an error and reports zero findings has failed open. The disposition for "no
  verdict" is a security decision; this is a shipped instance of it defaulting the wrong
  way, with a 35-byte proof of concept.
- **Probe numeric literal parsing across every pair of parsers**: hexadecimal, octal and
  binary prefixes, leading `+`, leading zeros, embedded whitespace, and magnitudes above
  2³¹ and 2⁶³. In Python code specifically, grep for `int(x, 0)` against `int(x, 10)` and
  bare `int(x)`; in C, `strtol` with base 0.
- **Probe a NUL byte inside every delimiter-terminated field** whenever one implementation
  of the pair is written in C.
- **Probe the framing layer**: an element split across two frames, two frames that
  overlap, and a frame that declares more bytes than remain.
- **Probe type strictness on decoded values**: tuple against any iterable, `is None`
  against falsy, dict against mapping, exactly-n against up-to-n.
- **When recommending differential fuzzing, state the oracle and what it excludes.** Here:
  exception raised or not, plus internal storage contents for the executing
  implementations only — and therefore blind to exception types, timing, resource use,
  malformed inputs, and anything above the generator's size limits.
- **Do not read a long clean fuzzing campaign as evidence.** Ask when the last new finding
  arrived. A week of fuzzing that added nothing after the first ten minutes is a statement
  about the generator.
- **Where a project ships more than one implementation of its own format, ask whether any
  test compares them.** CPython's three are not cross-tested for agreement on exceptions
  or on machine state, which is why a 60-hour manual review found fourteen defects.
- **For Python specifically, a pickle scanner is not a mitigation.** The existing finding
  stands unchanged — there is no safe way to unpickle untrusted data — and this paper
  supplies the evidence that the deployed compensating control in the ML model ecosystem
  is bypassable by construction, not by an implementation slip.

## Rules

Rule 3 above all: this is a direct measurement of composition failure between three
implementations of one language, distributed together, with the authors' own note that
because the format is implementation-defined there is no authority to say which is
correct. Rule 2 appears in its filter form — the analyser's accepted language must cover
the executor's, and in four named places it does not, so a deserializer acts on a program
no recognizer in the path understood. Rule 1 sits underneath and is untouched by the
paper: the pickle VM's input language is a programming language, so the structural finding
against unpickling untrusted data is unaffected by any of these fixes, and the paper does
not claim otherwise.

## Limits

- **Three implementations, one CPython release (3.13.0), one container image.** No claim
  about other Python versions, other runtimes, or the scanners' own code beyond their
  dependence on `pickletools`.
- **A fuzzer proves presence, never absence.** The authors state this. Fourteen is a
  floor.
- **The security criterion was one-directional.** Only discrepancies where `pickletools`
  errors and a deserializer does not were counted as security-relevant; the reverse
  direction and the storage discrepancy were not assessed for impact, though they are
  still disagreements about what a file means.
- **Generation is grammar-constrained**, so only well-formed pickle programs were tested;
  differences in how the implementations handle malformed streams are unmeasured.
- **The default size limits are narrow**: 1–20 opcodes, at most 10 digits in unbounded
  ASCII number opcodes, at most 300 bytes in unbounded byte opcodes, PUT capped at 999999
  and LONG_BINPUT at 65535 to avoid OOM. The relaxed run raised these and found one more
  finding. Discrepancies #7 and #9 are the demonstration that the limits hide real bugs.
- **Exception types are not compared**, so implementations that fail differently on the
  same input count as agreeing; timing and resource discrepancies are excluded by design.
- **Storage state is compared only between the two deserializers**, and only after
  string-casting with addresses stripped, so any difference visible solely in object
  identity or in an address-bearing repr is invisible. Only one storage discrepancy is
  reported out of roughly 1,500 candidate payloads, deduplicated by hand.
- **The modules under test were patched** to expose state, drop I/O and replace every
  import with an inert object. The measured behavior is of patched modules, and the
  `find_class` hook removes the whole import path from the comparison.
- **The manual baseline is one researcher and one 60-hour session**, with no ground truth
  and no repetition. "14 versus 14" is a single sample, not a benchmark of fuzzing against
  review.
- **Six fixes released; several issues still Open or Not Fixed at publication**, including
  the security-relevant #2. No CVEs are cited, and the bug bounty report was private at
  publication, so the four bypasses are not independently reproducible from the paper
  beyond the one shown in Figure 2.

## Existing coverage

- `python-idioms.md` opens with the deserialization-is-code-execution section and names
  `pickle` first, with the correct top-level finding and the note that HMAC-then-unpickle
  moves the trust question rather than weakening the language. It says nothing about
  pickle scanners, which are the deployed mitigation across the ML model supply chain, and
  nothing about `pickletools` as a distinct parser. The base-0 integer probe is also
  absent, and that file is the natural home for it.
- `weird-machines.md` already lists serialization frameworks that reconstruct arbitrary
  types, `pickle` named, as a structural rather than implementation finding. Unaffected.
- `filters-and-detectors.md` has the covering relation between a filter's accept-set and
  the consumer's, "fail closed on parser error, timeout, resource limit and ambiguous
  dispatch", and the observation that a filter that returns no verdict has made a security
  decision. This paper is that file's worked example with a published transcript of the
  failure — and it adds a shape the file does not have: the analysis-only library promoted
  into the security path.
- `differentials.md` already covers most of the mechanisms in the abstract: two
  implementations in one tree with "a C fast path and a scripting-language slow path"
  named explicitly, numeric edges including leading zeros, terminator-versus-length
  confusion, specification ambiguity as a finding against the format, and recovery paths.
  What it does not have is the base-prefix probe by name, the framing family (split,
  overlapping, and exactly-n frames), the type-strictness family, or the observation that
  shipping the implementations together is not evidence of agreement.
- `shotgun-parsers.md` and the note on `andarzian-mime-smuggling-2025` cover the adjacent
  differential-fuzzing methodology. This paper corroborates that note on three points with
  independent numbers: the exploitable fraction of discovered differentials is small (4 of
  14 here, 3 of 15 there), the oracle's granularity caps what can be found, and
  grammar-based generation reaches cases coverage-guided fuzzing does not.
- Nothing in the tree currently discusses the machine-learning model supply chain, model
  file scanning, or Hugging Face.

**Verdict: clears the bar.** It supplies a shipped, published instance of a scanner
failing open on a parse error, the analysis-library-as-third-parser shape, three reusable
probe families, and a measurement of fuzzing against manual review that argues against
treating them as substitutes.
