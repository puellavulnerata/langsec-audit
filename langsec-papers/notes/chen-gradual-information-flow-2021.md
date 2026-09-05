# chen-gradual-information-flow-2021

## What it is

Chen and Siek (Indiana University) mechanize type safety for GLIO, a gradual
security-typed language of de Amorim, Fredrikson and Jia, in the Agda proof assistant.
GLIO lets a programmer annotate information-flow labels statically or write the unknown
label `¿` and defer the check to runtime; de Amorim et al. had proved noninterference and
the gradual guarantees for it, but their denotational semantics does not distinguish
trapped from untrapped errors, which makes type safety impossible even to state. Chen and
Siek replace the semantics with a definitional interpreter that separates two trapped
errors — a failed no-sensitive-upgrade (NSU) check and a failed cast from high to low —
from untrapped stuck states, prove that a well-typed program never gets stuck and always
evaluates to a well-typed machine configuration, and mechanize the proof. They then
compare four gradual security-typed language designs on features and metatheory and
recommend what a future design should have. The LangSec connection is a one-page
motivating sketch in the Introduction, not a built artifact.

## Claims and figures

- The motivating sketch (Section I, Figures 1 and 2): a grammar for a three-field record —
  first name, last name, SSN — with terminals partitioned into low and high security, so
  the digits of the SSN are high and the record keys and names are low. A parser written
  in a language enforcing information flow would produce a parse tree whose terminal nodes
  carry those labels, and noninterference would then guarantee confidentiality of the SSN
  during processing; at the boundary — an FFI call, a database write — the language would
  have to encrypt whatever is labelled high. No such parser is built, and the grammar is a
  five-production illustration.
- The contribution proper (Sections III and IV): a definitional interpreter `V` taking an
  environment, term, store, program counter and a gas counter to keep it total, with three
  error constructors (`stuck`, `castError`, `NSUError`); Proposition 1, that `V` is type
  safe given a well-typed heap, environment and term; Theorem 2, type safety as its
  special case at the empty heap and environment. Proofs are in Agda 2.6.1.2 and are
  available at `github.com/Gradual-Typing/lambda-sec/tree/master/glio`; Table III in
  Appendix C maps every definition and theorem in the paper to its Agda file and name.
- Heap-model comparison (Section V-A-b), the sharpest technical observation in the paper:
  ML-GS and GLIO both store a value together with its type in each cell and cast on read,
  but GLIO holds an invariant ML-GS lacks — a cell's type does not change across updates,
  because a write reads the cell's type from the address first and casts the value into
  it, so `T''` is unchanged in the `set` case of Figure 4. ML-GS's `R-Asgn` rule permits
  replacing a cell's raw type outright, so a later read can fail its cast.
- Blame (Section V-A-b and Table II): neither GSLRef nor GLIO tracks blame, so neither can
  satisfy a blame theorem; λgif proves one but has no mutable references; ML-GS
  conjectures an "extension" of the theorem without stating or proving it. The obstruction
  named is that heap types are known only at run time.
- Gradual guarantees (Section V-B-a): GSLRef satisfies the static gradual guarantee but
  not the dynamic one, and its authors claim the dynamic guarantee is in tension with
  noninterference; GLIO resolves that tension by having casts check labels only, without
  classifying the data.
- Space efficiency (Section V-B-c): λgif, ML-GS and GLIO all use function proxies that
  accumulate, so none is space efficient; GSLRef's AGT basis could in principle be, but
  the paper introducing it does not discuss it.
- Cited, not proved here (Section V-A-c): coarse-grained labelling, where only some values
  carry labels, is equally expressive to fine-grained labelling where every value does
  (Rajani and Garg). GLIO is coarse-grained with first-class labels; the other three are
  fine-grained without.
- The recommendation for future designs (Section VI): both a surface language with
  implicit casts and a cast calculus with explicit ones; fine-grained labelling with
  unlabelled meaning a default low; NSU checks expressed as casts; mutable references via
  the standard reference-proxy-and-simple-heap route rather than GLIO's or ML-GS's typed
  heap; blame tracking; space efficiency.

## Generalizes

Two things, both small.

**A recognizer's output type can carry more than shape.** The skill's validated-type idea
is that the parser returns a value that only the parser can construct; this paper's sketch
is that the value can also carry, per element, a classification the type system will
enforce downstream. Where a format has fields with different disclosure requirements —
credentials, tokens, personal identifiers, key material — the question of whether the
parse output distinguishes them, and whether anything but discipline stops the sensitive
ones reaching a log, an error message or an outbound call, is askable of any codebase in
any language. Nothing in the paper makes that enforceable outside a security-typed
language.

**A metatheoretic claim is a claim about a semantics, and the semantics decides which
claims are even expressible.** GLIO was published with a noninterference proof and a
gradual guarantee proof, and could not be given a type safety proof at all until the
semantics was rebuilt to distinguish trapped from untrapped errors. That is a clean,
concrete instance of a caution the corpus already makes in a stronger form: "it is proved
secure" names one property over one model, and the properties the model cannot express are
not thereby true.

## Specific

Everything else. The Agda encoding, the `castL`/`castT` definitions, the gas-indexed total
interpreter, the value and heap typing rules, the four-language comparison tables and the
design recommendations are facts about gradual security-typed language design. GLIO has no
compiler and no runtime beyond the Agda interpreter, so "write the parser in a language
enforcing information flow" is not a recommendation any audit can make of production code.
The heap-model observation is about language implementations, not about parsers. The
encryption-at-the-FFI-boundary remark is a single sentence with nothing behind it.

## Audit actions

- Where a format's fields differ in disclosure requirements, ask whether the parse output
  distinguishes them at all, and what — other than every downstream author remembering —
  keeps a high-sensitivity field out of logs, error strings, telemetry and outbound
  requests. An undifferentiated parse tree makes that a matter of discipline everywhere.
- When told a component is safe because it is written in a verified or security-typed
  language, ask which property was proved, over which semantics, and whether that
  semantics distinguishes the failure modes the property quantifies over. This is
  `weird-machines.md`'s "verification is not immunity" applied to a language rather than
  to a program.
- Where information-flow checks are deferred to runtime — by a dynamic label, a
  configuration value, or an unknown annotation — note that a static rejection has become
  a runtime failure on a path testing may never take, and ask what the program does when
  the check fires.

## Rules

Rule 2, weakly and by extension: the paper's parse-tree sketch is the validated-type
discipline with an extra axis, and full recognition is prerequisite for either. Nothing
here bears on Rule 1 or Rule 3.

## Limits

- The parsing application is a motivating sketch with no implementation, no evaluation and
  no format more complex than a three-field record. The paper claims nothing about parsing
  and should not be cited as if it did.
- What is proved is type safety for GLIO, and only that: not blame safety, conservativity
  or dynamic embedding, which the Introduction lists as the other properties one expects
  and which are left to future work. Noninterference and the gradual guarantees are de
  Amorim et al.'s results, not this paper's.
- The proof is over the definitional interpreter presented here, which is Chen and Siek's
  reconstruction of GLIO's semantics, not the published denotational one.
- Table II's "maybe" entries are the authors' conjectures or suspicions, marked as such.
- GLIO does not track blame, so when a runtime check fires the system cannot say which
  annotation was wrong — an operational cost the paper states plainly.
- No performance data, no space bounds, no compiler; function proxies are known to
  accumulate.

## Existing coverage

Grepping for information flow, noninterference, labels, gradual typing and proof
assistants turns up little that collides. `grammar-inference.md:198–207` cites Aldous and
Might on over-approximating non-interference analysis and what an absence claim costs — a
different sense of the same term, mechanical analysis of an existing program rather than a
type system that forbids the flow by construction; keep them apart.
`parser-combinators.md:87` has Bogk and Schöpl's Coq parser putting a dependent pair in
the result type, which is the nearest existing instance of "the recognizer's return type
carries the proof." `weird-machines.md` already carries the verification-is-not-immunity
argument at length, with Vanegue's program proof aliasing, the CompCert memory-model gap
and the resource-blindness of first- and higher-order logic — a stronger and
better-evidenced version of the second point in Generalizes. SKILL.md Step 7 names "no
validated type" as the first of three recurring failures, and the per-language idiom files
spell it out. Nothing in `references/` discusses classifying parsed fields by sensitivity.

**Verdict: does not clear the bar.** The one action it suggests — ask whether the parse
output distinguishes sensitive fields — does not need this paper behind it, and the
verification calibration duplicates an argument `weird-machines.md` already makes with a
better source. Cite nowhere.
