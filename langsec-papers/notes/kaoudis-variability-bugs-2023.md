# kaoudis-variability-bugs-2023

## What it is

Kelly Kaoudis, Henrik Brodin and Evan Sultanik of Trail of Bits describe UBet, a prototype
for detecting and — the harder half — *diagnosing* variability bugs in C and C++ programs:
bugs where the same source, compiled two ways, processes the same input differently. Their
detection rule is a tautology turned into a test: absent compiler bugs and undefined
behaviour, every compile-time configuration of a program is semantically equivalent, so
any input on which two build variants produce different output has found one. The
diagnosis method is to instrument each variant with PolyTracker's universal dynamic taint
tracking *plus* a second, pre-optimization LLVM pass that records every branch decision a
tainted value affected, then difference the two resulting traces to find the last input
byte offset that influenced control flow before the runs diverged. They call the resulting
hybrid representation *control-affecting data flow*. The demonstration target is Nitro,
the US Department of Defense's reference parser for NITF (National Imagery Transmission
Format), run over a corpus of 148 valid and known-invalid NITF files.

## Claims and figures

**What the sanitizers do not do (Motivation, with the deck's transcripts).** Three worked
toy programs, each showing a different cause and each showing a commodity sanitizer
failing to explain it.

- *Undefined behaviour* (Listings 1 and 2): `return (int)*argv[argc - 1] << -2;` — a
  negative right operand to a left shift is undefined in C++20. Clang/LLVM 15.0.0 at `-O0`
  produces a binary whose behaviour depends on input; at `-O3` it optimizes out the branch
  containing the undefined behaviour and the program always returns zero. The `-O3`
  assembly for `main` is `xor %eax,%eax; retq` — all control flow silently elided.
- *Configuration variability* (Listing 3): `assert(shift > 0 && shift < 32); return 0xff
  << shift;`, under `#if defined(PRODUCTION) / #define NDEBUG`. The production build
  accepts `shift` of 63 and overflows; the debug build aborts on the assertion. UBSan on
  the production build reports "shift exponent 63 is too large for 32-bit type 'int'" but
  "will neither show that the NDEBUG macro redefines the `assert()` implementation to a
  no-op, nor show that an assertion guards a risky computation accepting unsanitized user
  input, where a conditional should be instead." The deck shows the actual command lines:
  `-O0` aborts, `-O0 -fsanitize=undefined` still only aborts on the assertion and says
  nothing more, and only the `-DPRODUCTION -O2 -fsanitize=undefined` build produces the
  shift-exponent diagnostic.
- *Compiler flaw* (Listing 4): `int main(){ while(true); }` with an unreferenced `void
  unreachable(){ std::cout << "Hello world!"; }`. Clang 15.0.0 with optimizations removes
  the infinite loop, which the standard permits, but fails to emit the implicit return, so
  execution falls through into `unreachable()` and the program prints.
  `-fsanitize=return`, the check meant to fire when a value-returning function reaches its
  end without returning, does not catch it.

**Why not just add all the sanitizers.** Adding every LLVM- or GCC-compatible sanitizer to
one binary "would cause instrumentation conflicts or even obscure the bug, since these
sanitizers' instrumentation methodologies group to an extent, but are largely incompatible
with each other." DFSan, the most comprehensive of them, provides only eight taint labels
which the user must manage, so the programmer must already know which regions of memory
and source to explore. Static variability-bug analysis over program representations exists
but, since it does not execute the variants, is prone to false positives.

**Control-affecting data flow (Design, Implementation, Fig. 2).** PolyTracker instruments
a program to produce a TDAG (Tainted Directed Acyclic Graph): every input byte offset is a
taint source, every computation's result is labelled with the union of the offsets that
fed it, and each label links back to its parents and eventually to particular input bytes.
UBet adds a second instrumentation pass *before* IR optimization (PolyTracker's runs
after) which writes an entry into a new Control Flow Log section of the same TDAG whenever
a tainted value is an operand in a branch condition, and on function entry and exit so a
call stack can be reconstructed. An entry is `E := <b_i…b_n, f()id>` — the input byte
offsets that influenced the label, and the nearest-scope function identifier. Function
identifiers are assigned pre-optimization so they have the best chance of matching across
variants.

**The abandoned first design, and why (Design).** Early experiments compared *blind spots*
— "the set of input bytes whose data flow never influences either control flow that leads
to an output or an output itself (don't-cares in the Karnaugh sense)" — between TDAGs from
*distinct parsers* run on the same input. That comparison was "useful for understanding
differences in distinct parsers' implementations of the same format" but "obscured the
run-to-run single-program variability we wanted to diagnose." The design was changed to
compare two builds of one program instead, taking the framing from the *Not So Fast* study
of ROP gadgets created by optimization passes.

**The differential (Design, Implementation).** Entries are compared in input-byte
evaluation order. If the byte offsets match but the function identifiers differ, a paired
entry `<b_iA…b_nA, f()id A, b_iB…b_nB, f()id B>` is emitted. If a branch on a taint label
occurs in one variant and not the other, a one-sided entry is emitted, specifically to
prevent a "snowballing series of unintentional differential entries where input-byte
offsets are incorrectly matched." Functions elided entirely by optimization and functions
inlined are the two exceptions to identifier matching; for inlining they fall back to
comparing call-stack information. Symbols are mapped back onto identifiers for
readability.

**Observer-effect check (Implementation).** Because instrumentation is placed both before
and after LLVM optimization, the two sections of a single TDAG can be checked against each
other: consistency is evidence the instrumentation was transparent — that the compiler did
not transform the pre-optimization insertion points in a way that changed program control
and data flow, and that the post-optimization pass did not affect execution. Separately,
the instrumented variant's ordinary output is compared against the uninstrumented
program's on the same input.

**Nitro result (Initial Results, Table I).** NITF packages one or more visual data
representations with metadata; Nitro parses the three mutually incompatible
MIL-STD-2500A/B/C specification versions (the deck adds that Nitro has "bespoke stdlib fn
implementations baked into build system"). Diffing instrumented Debug against instrumented
Release builds on one NITF 2.0 file: the traces run together through offsets 717, 737,
745, 753 and 756 inside `showImages(nitf::Record const&)`, then the Debug trace stops
while the Release trace continues into `std::__1::basic_stringbuf<...>::overflow(int)` on
offsets 764, 772, 774, 775 and 777. Byte offset 756 is therefore the last offset affecting
control flow before divergence. Its value is `Y`; UBet's data-flow associations give the
field length as 8 bytes; the last thing Debug Nitro runs is
`TRY_SHOW(imsub.imageRepresentation())`. Manual cross-reference against the NITF 2.0
specification identifies the field as IREP (Image Representation) and the value as
`YCbCr601`, which all three publicly available NITF specifications permit. Nitro's
`ImageRepresentation` enumeration (`ImageSubheader.hpp` lines 68–72, git commit
`466534fd`) lists MONO, RGB, RGB_LUT, MULTI and NODISPLY, with no entry for YCbCr601.
Confirmed against further NITF files embedding YCbCr601 JPEGs and disclosed to the Nitro
developers as issue #528. The deck reports three bugs found and diagnosed in Nitro; the
paper works through this one.

**The contrast measurement (Initial Results).** They instrumented the same Nitro binary
with UBSan and with ASan and processed the offending file: "Neither sanitizer produced any
error." The diagnosis "was accomplished with only a superficial understanding of the
software and NITF specification and did not require interactive debugging or reverse
engineering."

**Scope and future (Conclusions).** "Nothing in UBet is specific to the NITF format
itself. UBet can immediately be applied to any C or C++ program compilable with
Clang/LLVM." The approach is embarrassingly parallel across inputs and variants. Planned:
Graphtage for optimal trace matching in place of the current diff; PolyFile to map the
offending byte offset back to a specification field automatically, removing the manual
step; integration into Galois's Format Analysis Workbench; extension to ELF, X.509, XML
and multimedia parsers. On inlining they are undecided — currently constructing chained
differentials (`-O0` vs `-O1`, `-O1` vs `-O2`, then differencing those), possibly
disabling inlining entirely when building variants.

## Generalizes

- **Build configuration is part of the accepted language.** This is the transferable core.
  One source tree compiled two ways is two recognizers, and the shipped one is the only
  one that matters. Listing 3 is the general case rather than a toy: an assertion is a
  validation mechanism that vanishes under `NDEBUG`, so a program whose only rejection of
  an out-of-range value is an `assert` has, in its production build, no rejection at all.
  Everything the audit establishes about the recognizer must be established about the
  configuration that ships.
- **Two builds of one program are a differential pair.** They can be tested against each
  other exactly the way two implementations of a format can, with the advantage that
  agreement is not merely desirable but *guaranteed* absent UB or a compiler bug — so any
  disagreement is a definite bug in one of them and needs no adjudication about which
  behaviour the specification intended. The detection half of the method needs no
  instrumentation: run the corpus through both builds and diff the outputs.
- **Undefined behaviour reachable from input is a language-changing event, not only a
  memory-safety risk.** The optimizer is licensed to delete the branch that the input was
  supposed to select. Listings 1 and 2 show a whole conditional disappearing; the effect
  is that the binary accepts a different language than the source describes.
- **A sanitizer detects a category; it does not diagnose a cause.** UBSan reported the
  shift exponent and said nothing about the assertion having been compiled away; neither
  UBSan nor ASan said anything at all about the Nitro file. "We run the sanitizers in CI"
  is therefore not an answer to "what does the shipped build do with this input," and the
  sanitizers cannot all be enabled at once anyway.
- **Tracing the last input byte offset that affected control flow before a divergence,
  then mapping that offset onto a specification field, is a general triage method.** It
  converts "these two builds disagree on this file" into "these two builds disagree about
  the IREP field," which is a finding somebody can act on. Any taint tooling that records
  which byte offsets influenced which branches supports the same move.
- **Blind-spot differentials and build differentials answer different questions.**
  Comparing which input bytes each of two *distinct parsers* ever looked at is the right
  instrument for comparing implementations of a format; it is the wrong instrument for
  comparing two builds of one implementation, where it obscures the signal. Worth knowing
  before recommending either measurement.
- **A parser for several mutually incompatible versions of one specification accepts their
  union, and under-implementing the union is a real defect.** The Nitro bug is a
  spec-permitted enumeration value that the code's enum omits — a rejection of valid input
  rather than an acceptance of invalid input. Enumerations transcribed by hand from a
  specification are a place to check both directions.

## Specific

- The Clang/LLVM 15.0.0 behaviours: the `-O3` elision of the negative-shift branch, and
  the missing implicit return after an elided infinite loop (LLVM issue 60622). Both are
  version- specific compiler facts, not standing properties.
- The DFSan eight-label limitation, the TDAG structure and its sections, and the specific
  arrangement of one pre-optimization and one post-optimization LLVM pass writing into a
  single file.
- All the NITF and Nitro particulars: IREP, YCbCr601, offset 756, `ImageSubheader.hpp`,
  issue #528, the 148-file corpus.
- The requirement of source plus a Clang/LLVM build; there is no binary-only path.

## Audit actions

- Enumerate the build configurations the project ships and, for each, ask which checks
  exist in it. Then state in the report which configuration the findings are against. An
  audit of a debug build that reports on a release binary has audited a different program.
- Grep the input path for `assert(`, `NDEBUG`, `#ifdef DEBUG`, `-DNDEBUG` in build files,
  and the language's equivalents (`debug_assert!` in Rust, `-ea` in Java, `python -O`
  disabling `assert`). Any `assert` whose failure is the *only* rejection of a malformed
  or out-of-range value is a recognizer that does not exist in the shipped binary; report
  it against the shipped binary, and the fix is a conditional that survives optimization.
- Read the release build flags. `-O2`/`-O3` combined with undefined behaviour reachable
  from input means the check present in the source may not be present in the binary — the
  pointer-overflow case in `c-idioms.md` is one instance and the general form is broader.
- Where a corpus exists, run it through the debug and release builds and diff outputs. Any
  input on which they disagree is a bug; this needs no tooling and no taint tracking, and
  it is the detection step the paper's whole method is downstream of.
- Do not accept sanitizer coverage as evidence about a shipped build's behaviour. Ask
  which sanitizers run, in which configuration, and note that they cannot all be enabled
  together. UBSan and ASan both stayed silent on a file where two builds of the same
  parser behaved differently.
- Where the code transcribes an enumeration, a tag set, or a set of legal values from a
  specification, diff the code's list against the specification's — for every version of
  the specification the code claims to accept. A missing value is a silent
  under-implementation that shows up as a rejection of valid artifacts.
- If taint tooling is available on the target, the measurements to ask for are: which
  input byte offsets ever affected control flow, and which never did. The second set is
  unread input, and `trust-chains.md`'s coverage measurement is the cheaper approximation
  of it.

## Rules

- **Rule 3.** Two builds of one program are two components that must agree, and unlike two
  independent implementations their agreement is required by the language standard rather
  than merely intended by a specification. The paper's detection rule is Rule 3 stated as
  an equality that can be tested mechanically.
- **Rule 2.** The recognizer boundary is a property of the binary, not of the source. An
  assertion elided by `NDEBUG`, or a branch elided by the optimizer because it invoked
  undefined behaviour, means recognition that appears complete in the source does not
  complete in the artifact that runs.
- **Rule 1** only indirectly: undefined behaviour hands the optimizer latitude over what
  the program computes, and that latitude is exercised by the compiler rather than the
  attacker.

## Limits

- A prototype with preliminary results. One program (Nitro), one format (NITF), a 148-file
  corpus, one bug worked through in detail; the deck says three were found. No
  false-positive or false-negative rate, no runtime overhead figure, no accuracy
  comparison against other DIFT tools, and no evaluation on any other parser.
- The method requires a known-bad input. "The process of finding or generating inputs is
  out of scope here." Detection of *which* inputs cause an output differential is assumed
  to have happened already, by fuzzing or in production.
- Requires source and a Clang/LLVM build with two instrumentation passes. No binary-only
  path, and the instrumentation is acknowledged to have significant overhead; the authors
  say explicitly that production deployment is a non-goal.
- The bug found in Nitro is a *missing* enumeration entry — Nitro rejects a NITF the
  specification permits. That is an interoperability and robustness defect, not a
  demonstrated memory-safety or security vulnerability. The paper's security argument,
  that eliminating variability bugs shrinks attack surface, is asserted rather than
  measured.
- The mapping from the offending byte offset back to a specification field was manual,
  done by annotating a test NITF against the specification by hand. Automating it via
  PolyFile is future work.
- Inlining handling is admitted as unresolved. The current mitigation is chained
  differentials across adjacent optimization levels, with disabling inlining outright
  under consideration — which changes what is being tested.
- The transparency check is evidence, not proof: consistency between pre- and
  post-optimization TDAG sections plus matching uninstrumented output supports the
  conclusion that "our instrumentation did not change the instrumented program variant
  binary in a semantically meaningful way," and the paper states it at that strength.
- The detection rule cannot by itself distinguish a compiler bug from undefined behaviour
  in the program; that separation is the human step at the end, and the paper's three
  motivating examples cover both causes without giving a way to tell them apart
  automatically.
- Every compiler behaviour reported is Clang/LLVM 15.0.0. Nothing is claimed about GCC or
  about other LLVM versions.

## Existing coverage

- `rust-idioms.md` already contains the one instance of this idea in the tree:
  "`overflow-checks` is on in debug and off in release, so the same input panics in one
  build and wraps in the other. That is a differential between two builds of the same
  program." Kaoudis, Brodin and Sultanik generalize that sentence to C and C++ and to any
  check that a build configuration can remove, with `assert`/`NDEBUG` as the sharpest
  case. Nothing in `c-idioms.md`, `cpp-idioms.md`, `differentials.md` or `SKILL.md`
  currently makes the general point.
- `c-idioms.md` has the closest existing UB-and-optimizer material: "`if (p + len > end)`
  is undefined behavior when `p + len` leaves the object, and compilers optimize on that
  assumption; the check can be deleted," and "Signed overflow anywhere. Undefined, and
  reachable from input." The paper supplies the general form — the optimizer removing
  control flow that undefined behaviour licensed it to remove — and the `assert`/`NDEBUG`
  case, which is a configuration effect rather than a UB effect and is not covered
  anywhere.
- `differentials.md`'s *Where a second parser hides* opens with "Two implementations in
  one tree," listing a C fast path beside a scripting slow path, kernel beside userspace,
  parser beside serializer, validator beside processor. Two builds of the same source is a
  case that list does not have, and it is the one where agreement is guaranteed rather
  than hoped for.
- `shotgun-parsers.md` has the tainted-path-length measurement and, importantly, the
  calibration for reading taint tool output ("Every such tool needs a list of
  functions…"). `filters-and-detectors.md` notes that "taint-tracking instrumentation maps
  input bytes to the code that consumed them, which is coverage measured directly." Both
  are about taint as a measurement; neither has control-affecting data flow or the notion
  of differencing traces between variants.
- `trust-chains.md`'s coverage measurement — covered fraction, cavity count, largest
  cavity — is the cheap approximation of the blind-spots analysis the authors started from
  and abandoned for this purpose. That file's framing is about bytes nobody parses in an
  artifact; the blind-spots-between-two-parsers comparison, and the finding that it is the
  wrong instrument for comparing builds, is a calibration note that file could use.
- `weird-machines.md` and `grammar-classification.md` are not engaged by this paper. There
  is no NITF file in `references/`, and NITF appears nowhere in the tree.
