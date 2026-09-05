# jaeger-mind-your-languages-2014

## What it is

Jaeger, Levillain and Chifflier (ANSSI) survey the ways a programming language, its
compiler, its runtime and its evaluation process betray the assumptions a developer or a
security evaluator brings to them. It is the long version of the SPW14 paper and is
structured as a tour rather than an experiment: no corpus, no measurement, no tool — about
thirty-eight numbered code snippets in C, Java, JavaScript, PHP, OCaml, Erlang, SQL, bash
and Python, each an example of a construct whose behaviour differs from its appearance.
Sections II and III cover abstract features (scoping, encapsulation, side effects, types,
evaluators) and syntax (comments, encoding); Section IV covers the path from source to
execution (undefined behaviour, compilation, serialization, memory layout); Section V
covers assurance (specifications, code signing, formal methods). The paper's own framing
is "food for thought" for language designers and for the education of developers and
evaluators, and its Section VI recommendations are addressed to those audiences, not to
someone auditing a parser. Its stated position on Postel's law is that the robustness
principle "is not, in our view, appropriate when security is at stake" (Section VI-A).

## Claims and figures

No statistics; the citable material is worked examples and the CVEs attached to them.

- **A security proof is scoped by what it assumed had already been parsed** (Section V-D).
  Bellare's 2004 proof of an SSH encryption variant [Bel04] worked over binary streams
  *already split into messages*; the 2009 plaintext-recovery attack of Albrecht, Paterson
  and Watson [APW09] against that very variant relied on the split operation. The proof
  and the attack do not contradict each other — the attack is in the layer the proof took
  as given.
- **A three-valued result read as two values turns error into accept** (Section II-C). The
  March 2014 GnuTLS certificate-validation bug: `check_if_ca` was supposed to return true
  (non-zero) or false (zero), and error returns were read as validations; present in every
  release since late 2000. CVE-2008-5077 in OpenSSL is the same shape, fixed by replacing
  `if (!i)` with `if (i <= 0)`.
- **The same collapse in shell** (Section II-C, snippet 25). `if [ "$PIN_CODE" -ne
  "$INPUT_CODE" ]` authenticates any non-numeric input: `test -ne` fails with a non-zero
  status on a non-numeric operand, `if` reads non-zero as false, and control falls to the
  success branch. The paper's point is that a well-typed boolean expression has more than
  two outcomes — errors, crashes and non-termination among them.
- **Java deserialization loads and initializes the named class before the cast** (Section
  IV-E, snippets 33 and 38). `Friend f = (Friend) ois.readObject()` loads the class named
  in the stream and runs its static initializer, then casts; a cast that fails is too
  late. CVE-2008-5353 is the reported instance (`Calendar` deserializing foreign objects
  in a privileged context). Snippet 37/38 makes the same point without serialization:
  merely reading `Mathf.pi` loads `Mathf` and runs its static block, which can
  `System.exit(0)`.
- **OCaml `Marshal` unfolds references without checking they point inside the blob**
  (Section IV-E), so a forged serialized blob can carry pointers to arbitrary memory; from
  ANSSI's LaFoSec study [ANS13]. The reference manual's warning that "anything can happen
  at run-time if the object in the file does not belong to the given type" is this.
- **Compilers silently change properties that source code appears to state.** Java inner
  classes cannot be represented in bytecode; javac extracts them into separate classes and
  *removes the `private` tags* so the outer and inner classes can still reach each other's
  fields (Section IV-C, snippet 31). GCC places a string literal in read-only data while
  giving it type `char *`, so `s[0] = 'h'` segfaults; `-Wwrite-strings` is off by default
  and g++ does not have the problem (Section IV-D, snippet 32). Undefined behaviour drives
  check elision: a null-pointer dereference before the null check licenses deleting the
  check, which is CVE-2009-1897 in the Linux `tun` driver (Section IV-B, snippet 30),
  citing Wang et al., SOSP 2013.
- **Source text is parsed differently by the compiler and by everything a reviewer uses**
  (Section III-B and III-C). The sequence `//*` is read differently by different C tools.
  OCaml comments may contain string literals, so `(* x" ... *)` opens a string and inverts
  which of two `let x''` bindings is live — snippet 27 is built so the apparently
  commented-out `let x''=false` is the one that executes, and syntax highlighters get it
  wrong. A `//` comment ending in a backslash continues onto the next line in C, so
  snippet 28 assigns `"Unsafe"` where the visible structure says `"Safe"`. javac processes
  `\uXXXX` escapes before lexing, so a method written `ma\u0069n` is `main`, and the
  comment `//\u000a\u007d\u007b` is a comment, a newline, a closing brace and an opening
  one (Section III-C, snippet 29) — so a `println` that appears to sit inside `if
  (false==true)` executes.
- **PHP magic hashes** (Section II-C, snippet 22). `==` converts two numeric-looking
  strings before comparing, and any hash string matching `[0]+e[0-9]+` converts to
  `float(0)`. The paper exhibits four MD5 inputs and one SHA-1 input whose digests all
  compare equal to each other under `==`. `"0xf9"=="249e0"` is true for the same reason.
- **Coercion breaks properties the code appears to rely on.** JavaScript `==` is not
  transitive (`'0'==0` and `0=='0.0'` are true, `'0'=='0.0'` is false), and `switch(0)`
  does not match `case '0'` although `0=='0'` is true (Section II-C). Overloaded `+` is
  not associative: with `a=1; b=2; c='Foo'`, the three groupings print `3Foo`, `Foo12`,
  `Foo3` (snippet 15). Erlang's `fact(4)` returns 24 and `fact(4.0)` overflows the stack
  (snippet 14). SQL `NULL` makes both arms of a comparison pair take the else branch,
  printing `X>Y and X<Y` (snippet 24).
- **Integer conversion defeats a bounds check written for the purpose** (Section II-C,
  snippet 19). `void safewrite(int tab[], int size, signed char ind, int val)` rejects
  `ind=127` and accepts `ind=128`, because the argument narrows to −128 and `ind < size`
  holds. `unsigned char z = (x*y)/y` with `x=128, y=2` yields 128 through implicit
  promotion (snippet 17), and `a < b` with `a=1, b=-1` is false at `char` width and true
  at `int` width (snippet 18). CVE-2010-0740 in OpenSSL was fixed by inserting one
  `(unsigned short)` cast (snippet 20).
- **A mutable string mutates a sanitizer at a distance** (Section II-B, snippet 13). OCaml
  strings were mutable and `Char.escaped` returned the original rather than a copy, so
  executing `(Char.escaped '"').[0] <- '.'` anywhere in the program makes the escaping
  routine emit `.'` for `'` thereafter. The same trick redefines `string_of_bool` and
  hence `Printf.printf`. Footnote 9 records that OCaml has since returned copies.
- **Non-deterministic specifications cannot be tested into determinism** (Section V-A).
  K&R leaves the sign of `%` and the truncation of `/` machine-dependent for negative
  operands. Checking that `-1/2` yields 0 or −1 does not exclude an implementation that
  chooses based on the time of day or on a secret, which would lose reflexivity. The paper
  connects this to the refinement paradox in B and Coq. Java's `Object.clone`
  specification is quoted as an example of a specification stating no requirement at all.

## Generalizes

- **What a proof or verification claim assumed had already happened is where the attack
  goes.** The Bellare/APW pair is the cleanest available instance: framing was outside the
  model, and the attack was on framing. This is Step 1's "record what the code assumes has
  already happened to those bytes" applied to a proof rather than to a caller, and it
  gives the auditor a question to ask of any verified component — which layer does the
  proof take as input, and who recognizes that layer.
- **A recognizer whose result type has fewer values than its outcomes.** True/false/error
  read as true/false makes error indistinguishable from one of them, and in both the
  GnuTLS and OpenSSL cases the one it merged with was accept. This is
  language-independent: it applies to any int-returning validator, any exception swallowed
  into a default, any `Optional` unwrapped with a permissive default, and to shell exit
  statuses.
- **A cast, a type annotation or an `instanceof` performed on the result of a deserializer
  runs after the deserializer has already chosen and constructed types.** The paper's Java
  case is the sharp one, and the same ordering holds for any format where a tag names a
  type. The audit form is: find the point at which the type is chosen, not the point at
  which it is checked.
- **Properties asserted in source do not survive the toolchain.** `private` removed by
  javac, a check deleted because it followed a dereference, a literal that is read-only in
  the object file and writable in the type system. The auditable version is that an audit
  performed on source is an audit of a program that may not be the one that runs, and the
  build configuration — optimisation level, warning flags, dev versus production — is part
  of the audited artifact.
- **Two parsers of the same source text disagree, and one of them is the reviewer.** The
  comment and Unicode-escape cases are parser differentials where the second parser is a
  syntax highlighter, an editor, a diff viewer, or a static analyzer. Anything relying on
  a human reading a diff — code review, an allowlist of approved changes — has this
  exposure.
- **Loose equality against attacker-influenced text.** The PHP magic-hash case is the
  strongest available demonstration that a comparison operator performing coercion can be
  made to return true for values that are not equal in any sense the code intended, and
  that the attacker only needs to control the *textual form* of one side.

## Specific

- The specific snippets are per-language and mostly per-version: OCaml's mutable strings
  and the polymorphic-comparison oracle over first-class modules were fixed after 3.12;
  Python 2 comprehension-variable leakage was fixed in Python 3; the GCC `-O0`/`-O1`/`-O2`
  differences in snippets 10 and 11 are a 2014 GCC observation, not a language rule.
- The OCaml `Marshal` reference-forging result is specific to OCaml's marshalling format
  and to that study; it does not generalize to serializers that carry no in-band pointers.
- The `Char.escaped` mutation trick is specific to a language with mutable strings and
  shared literals. Most languages in the skill's Step 7 list do not have it.
- PHP magic hashes require PHP's `==` conversion rules specifically. The generic lesson —
  coercing comparison on the input path — is already in the corpus; the numeric detail is
  not portable.
- The Java inner-class `private`-stripping is a javac implementation fact about a
  construct the bytecode cannot express.
- Sections V-A through V-D are addressed to Common Criteria evaluators and to language
  designers. Nothing in the language-design recommendations of Section VI-A is an audit
  action.

## Audit actions

- For any component described as verified, proved, or formally validated, ask what the
  proof's input abstraction was and who produces it. Record the answer the way
  `reporting.md` asks — property, abstraction — and treat the layer beneath the
  abstraction as unaudited. Framing and message splitting are the specific layer to ask
  about for a wire protocol, because that is where the SSH attack lived.
- Grep for two-valued reads of validators that can also error. In C: `if (!f(` and `if
  (f(` where `f` is a check function returning `int`, against `if (f(...) <= 0)`. In
  shell: any `[ ... -eq/-ne/-lt/-gt ... ]` on a value that came from input, since a
  non-numeric operand makes the test error and the `if` take the other branch. In any
  language: a `try` around a validator whose `catch` returns the permissive default.
- For each deserializer, locate the line at which the concrete type is chosen and confirm
  it is not after the line that checks the type. In Java, a `(T) ois.readObject()` cast,
  an `instanceof` after the read, or a Jackson `@JsonTypeInfo` check is the wrong side of
  that line.
- Ask whether the audited build is the shipped build: optimisation level, warning flags
  (`-Wconversion`, `-Wwrite-strings`, which is off by default in GCC), and whether the
  same compiler is used. Report a difference as a finding about the scope of the audit,
  not as a compiler bug.
- Where a null or bounds check follows the use it protects, report the check as absent
  rather than as misordered: the compiler is entitled to remove it.
- When reviewing source that an attacker or an untrusted contributor can influence, check
  that what the reviewer's tools render is what the compiler reads. For Java, grep source
  for `\\u` escapes; for C, for `//` lines ending in a backslash and for the sequence
  `//*`; for OCaml, for a double-quote inside a comment.
- Every comparison operator on the input path that performs coercion is a finding unless
  the coercion is deliberate — including comparisons of two values that both have the same
  declared type, since PHP `==` and JavaScript `==` coerce there too. Digest comparison in
  a coercing language is the concrete case worth checking by name.
- Check the declared type of every parameter carrying a length, index or count into a
  bounds-checking helper, not just the comparison inside it. `safewrite`'s check is
  correct and its signature is the bug.

## Rules

- **Rule 2**, principally. The three-valued/two-valued collapse is a failure of "rejection
  is total and loud" — the error path becomes the accept path. Java deserialization
  running a class initializer before the cast is processing before recognition, in the
  strongest form: the processing chose what to construct. The paper's rejection of
  Postel's law in Section VI-A is the corpus's Rule 2 stated from the language-design
  side.
- **Rule 3**, for the source-text differentials: compiler versus highlighter versus
  analyzer are components that must agree on what a byte string means and do not.
- **Rule 1** only indirectly. Language-embedded evaluators and PHP's `$$x`/`$x()` are the
  maximal-power case the corpus already treats; the paper's claim that "language-embedded
  evaluators forbid security evaluation" is a statement of Rule 1 without new evidence.

## Limits

- No measurement of any kind. There is no population, no base rate, no frequency claim;
  every item is an existence proof from a hand-built snippet or a cited CVE. Nothing here
  supports "commonly", "usually", or any statement about how often a pattern occurs.
- Not a paper about parsers. The word "parser" barely appears; the material reaches an
  audit through Step 7 and, for the proof-scoping point, Step 1. It offers no method, no
  tool and no criterion for finding these patterns at scale.
- Several results are stale as facts even though they remain valid as illustrations: OCaml
  fixed mutable-string sharing (footnote 9 says so), Python 3 fixed comprehension scoping
  (footnote 6), and the GCC optimisation-level behaviour in snippets 10 and 11 is a 2014
  observation. Cite them as instances of a shape, never as current behaviour.
- The GnuTLS claim — "all versions ever released since late 2000" — is quoted from an LWN
  article, not independently established by the authors.
- The paper's own conclusions are recommendations to language designers, tool authors and
  training programmes. Do not import Section VI as audit guidance; it is not addressed to
  an auditor and contains nothing checkable against code.
- The authors say explicitly (Section I) that their eye is "critical (and admittedly
  unfair)" and that their negative reviews concern critical developments only and "should
  not be generalised too quickly to other domains."

## Existing coverage

Most of the paper is already in the corpus, language by language, and the overlap is close
enough that only the items listed under Audit actions are new.

- `java-idioms.md` opens on deserialization as type construction, `readObject` gadget
  chains, JEP 290 `ObjectInputFilter`, Jackson `activateDefaultTyping` and
  `@JsonTypeInfo`, XStream, SnakeYAML and Kryo (lines 8–31), and signed `byte` narrowing
  (line 55). It does not say that the cast on the result runs after class loading and
  static initialization, and it says nothing about javac stripping `private` from
  inner-class fields.
- `python-idioms.md` line 12 and `weird-machines.md` line 114 cover `pickle`/`marshal` as
  code execution; `cpp-idioms.md` line 89, `perl-idioms.md` line 96, `lua-idioms.md` line
  17, `yaml-format.md` line 16 and `cbor-format.md` line 91 all state the same finding for
  their languages. The OCaml `Marshal` reference-forging case adds a variant with no home
  in the tree, since there is no `ocaml-idioms.md`.
- `javascript-idioms.md` lines 52–53 already make `==` a finding unless deliberate and
  commented; `perl-idioms.md` lines 77–78 and `lua-idioms.md` line 85 do the same for
  their operators. The PHP magic-hash case would be a new instance, and there is no
  `php-idioms.md`.
- `c-idioms.md` lines 19–20 cover integer promotion and truncation and instruct checking
  the types of both sides of every bounds comparison; lines 16–17 cover compilers deleting
  a bounds check that relies on pointer overflow. Line 71 covers error codes that callers
  ignore, but not a validator whose three outcomes are read as two.
- `shell-idioms.md` has a "Things that look like safety and are not" section covering `set
  -e` and locale, and `[ $x = y ]` at line 23, but nothing on the numeric test operators
  erroring into the wrong branch.
- `weird-machines.md` lines 175–216 ("Verification is not immunity") already argue that a
  proof covers a model, using Vanegue's program-proof-aliasing framing, and `reporting.md`
  lines 60–64 require recording which property a verification claim covers over which
  abstraction. Neither states the input-abstraction case — that a proof over
  already-framed messages says nothing about framing — which is the paper's SSH example
  and the one thing here an auditor can act on directly.
- `differentials.md` catalogues differentials between implementations, encodings and fast
  paths; it has nothing on the compiler-versus-reviewer's-tools differential over source
  text.
- `format-design.md` line 11 and `differentials.md` line 71 already carry the corpus's
  position on Postel's law, which the paper restates without adding evidence.
