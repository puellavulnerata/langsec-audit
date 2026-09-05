# korkut-proof-to-practice-2026

## What it is

Joomy Korkut (Bloomberg), *From Proof to Practice: Extracting Verified Programs to Modern
C++*, keynote, LangSec / IEEE SPW 2026. Slides only. It introduces Crane, a new extraction
system from Rocq (formerly Coq) to C++, and is mostly about the translation: how inductive
types, pattern matching, higher-order functions, type classes and effects become C++
constructs, and how recursion is compiled into loops. The framing motive is that Bloomberg
would rather write correct-by-construction programs and extract them than verify existing
C++ with Frama-C, CBMC, VST and their relatives, which the talk calls clunky, brittle and
often not expressive enough. C++ is the target because it is what Bloomberg's engineers
write and because its zero-overhead abstractions — `std::variant`, `std::unique_ptr`, move
semantics, concepts, `constexpr` — make it a usable compilation target for verified
functional code. Only the opening two slides and one late slide are about parsing or
trust; the rest is compiler work.

## Claims and figures

- **The motivating parser bug.** A ~20-line C++ `parse_string(std::string_view)` for JSON
  strings whose escape switch ends `default: out += s[i]; break;`. Korkut's point: it
  "accepts `\q`, `\x`, `\a`, ..., but those are not JSON escape sequences." Tests can find
  bugs but are useless for proving their absence.
- **Duplicate keys.** `{"role":"user","role":"admin"}` — "some parsers reject, some keep
  the first, some keep the last, some keep both. We should specify which."
- **Crane's claimed output properties:** functional-style, memory-safe, thread-safe,
  readable, UB-free C++ — every one of them marked with an asterisk on the slide, and the
  system is described as still under active development.
- **"Is Crane itself verified?" — no.** The slide is explicit: "This is lightweight formal
  methods: our extractor is not verified." Generated code is subjected to the same testing
  and static analysis as hand-written Bloomberg code; the team also attacks it with AI
  agents attempting to exploit Crane-generated code for safety issues, and says it has
  "already found and fixed some." A differential testing framework comparing Crane against
  other extractors, CertiRocq named, is under development.
- **Loopification.** Recursion is eliminated by a composition of continuation-passing
  style at recursive call sites only, defunctionalization into an explicit frame stack,
  tail-call optimization and tail-modulo-cons. The general case materializes as a
  `std::vector<_Frame>` with `_stack.reserve(8)` and a push/pop loop — recursion depth
  becomes heap growth rather than call-stack growth.
- **Type erasure at one boundary.** "Dependent types become `std::any` with casts at
  boundaries."
- **Ecosystem note.** Verified lexing and parsing is listed among Rocq's advantages over
  Lean, naming Narcissus, Verbatim and CoStar — all three already in this corpus.

## Generalizes

**An extraction or code-generation toolchain is part of the trusted computing base of
every "verified parser" claim, and it is frequently unverified.** This is the one thing in
the deck that changes an audit, and Korkut states it about his own tool rather than
someone else's. The proof is about the Rocq term; the thing that runs is C++ that an
unverified program emitted. The corpus already asks which artifact is deployed and what
the equivalence between proved and deployed artifacts rests on; this adds a specific
answer to look for and a specific place where the answer is often "nothing." The team's
own remedy is the corpus's remedy: differential testing between two extractors from the
same source, one of them CertiRocq. Two translators for one input language disagreeing is
a parser differential with the Rocq term as the input.

**An escape-decoding `switch` whose `default` emits the character is an accepted-superset
finding, and it greps.** RFC 8259 defines exactly nine escape sequences; a decoder falling
through to `out += c` accepts every other backslash pair as a literal. The bytes the
producer wrote and the bytes the consumer holds then differ for inputs no specification
permits, which is where two implementations diverge without either author writing a line
of policy. The same shape appears in every format with an escape alphabet — URL percent
decoding, shell and SQL escaping, C string literals.

**Converting recursion to an explicit heap frame stack moves a resource bound, it does not
create one.** A generated parser whose recursion has been defunctionalized will not
overflow the call stack on deep nesting; it will grow a `std::vector` instead. The failure
mode changes from a crash to memory exhaustion, and a depth limit expressed as "we tested
that the stack holds" is no longer the limit that binds. The deck does not discuss
resource bounds at all — this is the consequence of a transformation it shows, not a claim
it makes.

## Specific

Everything about Rocq-to-C++ mechanics: the `std::variant`/`unique_ptr` encoding of
inductive types, `std::holds_alternative` pattern matching, `is_invocable_r_v` for
higher-order functions, the custom `Crane Extract Inductive` mapping syntax, interaction
trees for effects, the Rocq-versus-Lean comparison, and the SDL demo programs. Bloomberg's
engineering context and C++ house style.

## Audit actions

- Where a component's security argument rests on verification, ask what stands between the
  proved artifact and the running one. Name the extractor, compiler or code generator, and
  ask whether it is itself verified. "Verified in Rocq, extracted by an unverified
  extractor, compiled by clang" is three artifacts and one proof; say so in the report.
- Where the answer is "the extractor is not verified," the available evidence is
  differential: two extractors from the same source, or the generated code put through the
  same review, testing and static analysis as hand-written code. Ask which was done.
- Find the escape decoders — `grep -rniE 'unescape|unquote|parse_string|decode_string'`
  — and read each one's `default` branch. A default that appends the character rather
  than rejecting accepts every escape the format does not define, so two implementations
  hold different bytes for an input no specification permits. The finding is the accepted
  superset, not a memory bug.
- In generated or defunctionalized parsers, find where recursion depth went. An explicit
  frame stack in a heap container needs a bound as much as a call stack did, and the bound
  that used to be enforced by the platform now has to be written down.
- Where generated code erases a type — `std::any`, `void *`, a downcast at a module
  boundary — treat that boundary as the end of whatever the type system was proving.

## Rules

Rule 3 mostly, and mostly at one remove: the extraction step is a translation between two
languages, and two translators of one source that disagree are a differential in exactly
the corpus's sense. Rule 1 through the escape example — a decoder whose accepted language
is wider than the format's. Rule 2 is not engaged; nothing here is about the ordering of
recognition and processing.

## Limits

- Slides for a keynote about a tool under active development. No evaluation, no benchmark,
  no case study, no parser built with it. The claimed output properties carry asterisks on
  the slide and are not defined.
- The JSON escape example is an illustration written for the talk, not a bug found in
  production code, and no measurement of how common the pattern is accompanies it.
- The duplicate-key observation is a single slide with no new content beyond what
  `json-format.md` already says.
- "We attack it with AI agents and have found and fixed some safety issues" is the only
  evidence offered for the generated code's safety; no count, no class of issue, no
  method.
- The differential framework against CertiRocq is stated as in development, with no
  results.
- The talk offers nothing about parser *design* — no grammar, no format, no recognizer
  boundary. It is about how verified functional code becomes deployable C++.

## Existing coverage

- `parser-combinators.md`, "'Verified' is a scoped claim; find the scope," is where this
  belongs: it already asks which artifact is deployed, what the equivalence between proved
  and deployed rests on, and what the specification excluded. The unverified extractor as
  a named TCB component, and inter-extractor differential testing as the available
  evidence, are the increment.
- `weird-machines.md`, "Verification is not immunity," carries the complementary argument
  — a proof covers stated invariants at stated points and program proof aliasing means a
  proof does not pin down a program.
- `reporting.md` already requires recording which property a verification claim covers and
  over what abstraction.
- `json-format.md`, "Where implementations legitimately diverge," covers duplicate names
  in full and covers encoding divergence including lone surrogates, but not invalid escape
  sequences accepted as literals; "Bounds to set at the boundary" and the depth bullet
  cover recursion depth for recursive-descent parsers, not for a defunctionalized frame
  stack.
- `cpp-idioms.md` and `c-idioms.md` carry the hand-written analogues of the safety
  properties Crane claims to generate.
- Narcissus and Verbatim already have notes in this corpus (`delaware-narcissus-2018`,
  `egolf-verbatim-2021`); CoStar does not, and the deck says nothing about any of them
  beyond listing them.
