# alata-injection-free-languages-2025

## What it is

Eric Alata (LAAS-CNRS, INSA Toulouse) and Pierre-François Gimenez (Inria, IRISA Rennes),
*Towards programming languages free of injection-based vulnerabilities by design*, LangSec
/ IEEE SPW 2025. A purely theoretical paper: no tool, no corpus, no experiment. It asks
why every query language appears vulnerable to injection and answers with formal language
theory. The model is the fill-in-the-blank template. A developer writes a template — a
prefix, a blank, a suffix, or several blanks — and has an **intent** for each blank, a
symbol or sentential form ι of the language's reference grammar. Injections that ι derives
are legitimate; anything else that still yields a syntactically valid query is malicious.
Two properties follow: a template is **intent-equivalent** to ι when the set of injections
it admits is exactly the set ι derives, and a grammar is **intent-secure** for ι when
*every* template a developer could write with that intent is intent-equivalent. The paper
then works out decidability for both properties across regular, LL(1), LR(0), LR(k) and
context-free grammars, proves two impossibility results, and gives grammar design patterns
that produce intent-secure languages. Scope is context-free grammars throughout; semantics
is approximated by the reference grammar's parse tree, on the stated assumption that a
language's reference grammar is chosen to track meaning.

## Claims and figures

- **Every infinite regular language is inherently intent-insecure, for every intent length
  and every grammar that generates it** (Theorem V.10, one blank). The proof is the
  pumping lemma directly: the pumped factor y gives an injection w and a longer injection
  ww″w′ both valid in the same template. "Inherently" means no choice of grammar for that
  language escapes it. - **Any language containing an infinite regular sublanguage
  inherits this** (Proposition V.9, Corollary V.11). In particular, if any nonterminal of
  a grammar derives an infinite regular language, the whole language is inherently
  intent-insecure. The paper's stated conclusion: "Since such constructions are ubiquitous
  in programming languages, it explains their vulnerability to injection-based attacks." -
  **The ubiquitous construction is the separated list.** Section V-B and the slides give
  the catalogue as regular sublanguages: SQL `(<Condition> OR)* <Condition>`; SQL
  statement lists `(<Query> ;)* <Query>`; SQL `(<Select Query> UNION)* <Select Query>`;
  SQL select lists `SELECT (<Attribute> ,)* <Attribute> FROM <Table>`; OS command
  `(<Command> ;)* <Command>`; OS parameters `(--<Parameter> )*`; SMTP header injection
  `(<Email> %0A cc:)* <Email>`; JSON `(<Var> = <Value> ,)* <Var> = <Value>`; LDAP `(&((s =
  s))*)`. Classic SQLi, piggy-backed SQLi and UNION-based SQLi are each identified with
  one of these. - **Every infinite context-free language is inherently intent-insecure
  with two or more blanks** (Theorem V.16). Proof by the context-free pumping lemma: a
  non-regular CFL is self-embedding, so some A ⇒* yAz, and an attacker filling two blanks
  with `by` and `zc` shifts a subtree of the parse tree down one level. The worked
  instance is the LDAP authentication template `(&(uid=_)(passwd=_))` filled with
  `admin)(!(&(1=0` and `text))` to give `(&(uid=admin)(!(&(1=0)(passwd=text))))`, which
  the paper says is an attack actually used to bypass authentication. Consequence stated
  in Section V-B: "the only context-free grammars that are intent-secure with at least two
  blanks are finite languages." - **Intent-security is undecidable from LR(0) upward**
  (Theorem V.14, Corollary V.15). A language is recursively enumerable iff it is the
  unexpected-injection set of some LR(0) grammar for some intent; emptiness of an RE
  language is undecidable, so intent-security is. It follows for LR(k), deterministic and
  context-free. Their gloss: "there is no automatic way of proving that some LR(0) grammar
  is intent-secure", and LR(0) is among the simplest deterministic classes. - **The
  language of malicious injections can be stronger than the query language** (Proposition
  V.13). A constructed LL(1) grammar has unexpected-injection set {v̂a^(2^i) | i ≥ 0},
  which is context-sensitive and not context-free. - **Intent-equivalence of a single
  template is decidable in the cases that matter** (Table IV): regular and LR(0) for any
  intent; LR(k) for intent of length 1 (Theorem IV.11); LR(k) for general intents is open;
  context-free is undecidable for general intents (Theorem IV.14) but **decidable for
  terminal-only intents** (Theorem IV.15). The paper notes that developers' intents are
  generally one token, so the decidable case is the common one. Their conclusion: static
  analysis of individual templates is the promising approach, and language-level
  guarantees are not available. - **The open-close design pattern** (Proposition VI.2). If
  every rule has the form A → o_r α c_r where o_r and c_r are terminals appearing exactly
  once in the whole grammar, the grammar is intent-secure for any intent. Worked example:
  the list grammar L → e , L | e is regular and therefore inherently insecure; rewritten
  as L → [ e , L ] | < e > it becomes non-regular, context-free, and intent-secure for one
  blank, at the cost of four new delimiters. - **The open pattern** (Proposition VI.5),
  which costs fewer delimiters. If each rule begins with a unique terminal o_r and ends
  with a terminal c that appears only rule- finally, the grammar is intent-secure for
  every intent that is not one of those delimiters — reasonable, since users supply data
  tokens and not delimiters. Worked on LDAP: S → (!S) | {s=s} | (&L) | (|L), L → <S> |
  [LS], turning the vulnerable template `(&(uid=foo)(passwd=_))` into
  `(&[<{uid=foo}>{passwd=_}])`, which is intent-equivalent to s. - **The underlying
  sufficient condition** (Theorem VI.1, the slides call it the LLRR theorem): G is
  intent-secure for any ι ∈ ∆ if G is LL(1), RR(1), epsilon-free, L(G_A) is bifix-free
  (both prefix-free and suffix-free) for every nonterminal A, and for every A, if A → B
  and A → α then α = B. LL(1) fixes the intent from the left, RR(1) from the right;
  bifix-freeness stops attacks expanding on either side. - **Comments break the pattern**
  (Example VI.4). A single-line comment such as `--` lets an attacker inject `3, [4,
  <5>]]]]--` into a bracketed template; the lexer removes the comment and the remaining
  brackets balance, so the injection succeeds against a grammar that is intent-secure
  without comments. Comments with a mandatory end delimiter (`/* */`) do not have this
  property for single-blank injections. - **Closure** (Proposition VI.6): intent-secure
  grammars are closed under marked concatenation, subgrammar, intersection with any
  language (for terminal intents) and reversal — but **not under union**. L1 = {aa} and L2
  = {ab} each have intent-secure grammars; their union does not, since b ∈ δI(L1 ∪ L2, a).
  - **A context-sensitive escape probably exists** (Section VI, stated as a claim with an
  intuition, not a proposition). For a context-free L, the copy-language variant L′_k =
  {w(##w)^k | w ∈ L} is context-sensitive and claimed intent-secure for up to k blanks
  with single-terminal intents: an attacker with k blanks cannot make all k+1 copies of w
  agree. - **Injections are not weird machines** (Section VII). The authors argue
  Dullien's framework does not fit: in an injection both endpoints behave exactly
  according to their developers' intent, the interpreter reaches no weird state —
  executing queries is its job — and the client's control flow is unchanged, since only
  the data differs. "Injection attacks are challenging to study because they may happen at
  the interface of two systems with no weird states."

## Generalizes

**"Escaping is not the recognizer boundary" now has a theorem behind it.** The corpus says
an escaping function is a hand-written recognizer for someone else's grammar and is
therefore wrong. This paper says something stronger and independent of implementation
quality: for the grammars real query languages have, there is no correct escaping function
at all, because the template admits injections no intent explains no matter what the
developer does. Theorems V.10 and V.16 make "a skilled developer could write this
safely" false rather than optimistic. That is a calibration statement for any report where
someone proposes better validation instead of a type boundary.

**The Kleene-star list is the grammatical shape to look for, and it is inspectable.** The
audit action this paper enables is on the *grammar*, not the code: find the separated-list
productions, and ask whether a user-supplied value can land inside one. Every entry in
their catalogue — SQL condition lists, statement lists, select lists, shell command lists,
shell option lists, SMTP header lists, JSON member lists, LDAP filter lists — is a
`(X sep)* X` production with a blank in it. This transfers to any format or DSL an audit
meets, including ones with no injection literature.

**Two blanks is qualitatively worse than one, and that is a reportable distinction.** With
one hole, a context-free language can be made safe by design. With two, no infinite
context-free language can. A template with two or more user-controlled positions is
therefore not "the same finding, twice"; it is a strictly stronger attack model, and the
LDAP authentication form is the canonical instance — which is why login templates are
where these attacks live.

**Weakest is not the same as least injectable, and Rule 1 needs the qualifier.** The
paper's own summary: "a complex language is not necessarily less safe than a simpler
language. For example, all infinite regular languages are intent-insecure, while
context-free languages may be intent-secure." Their own list fix *raises* the class from
regular to context-free and removes the vulnerability. Rule 1's "as weak as the job
allows" is about the recognizer's power over the whole language; it does not say that the
weaker of two candidate grammars is the safer host for a user-supplied value. Where a
report recommends weakening a format, this is the one exception to state.

**Bracket every alternative with delimiters unique to it.** For anyone designing a DSL,
config language, template language or wire format they control, the open-close and open
patterns are concrete, cheap, and provably sufficient for one blank. The stronger form
costs two unique terminals per rule; the weaker form costs one unique opener per rule plus
a shared rule-final terminal, and holds as long as user data is never itself a delimiter.

**Any comment syntax without a mandatory terminator defeats a delimiter-based defence.**
The attacker balances the delimiters and then comments away the developer's tail. This is
the same object as the corpus's existing note that a sanitizer stripping SQL comments is a
second parser of SQL, approached from the design side: `--`-style comments are a
structural liability in any language whose safety argument rests on matched delimiters.

**Static checking of a single template is a tractable ask; proving a language safe is
not.** Decidable for regular and LR(0) with any intent, for LR(k) with a single-symbol
intent, and for any context-free grammar when the intent is a terminal — which covers the
usual case where the developer expects one token. So "can a tool check this query
construction site?" has the answer yes, and "can we certify that our query language is
injection-free?" has the answer no, above LR(0). The paper proves decidability without
giving algorithms; it says so.

**Do not call an injection a weird machine.** The authors' argument is the useful form of
a calibration the corpus already makes in the other direction: no weird state is entered,
no transition the program did not already have is taken, and both endpoints do exactly
what their developers meant. An injection is a language-agreement failure, not emergent
computation, even when its payload later builds one.

**Length-prefixed framing is an injection defence, not only a parsing convenience.** The
paper's design remark at the end of Section V-B: "dealing with size-bounded messages (or
adding context-sensitive fields such as payload length) is a necessary measure for
injection-vulnerability-free protocols." Leaving the context-free class is the only escape
from Theorem V.16, and a length prefix is how a real protocol leaves it.

## Specific

The LDAP toy grammar S → (!S) | (s=s) | (&L) | (|L), L → S | LS and its LR(0)-ness. The
particular constructed grammars in Example IV.5 and Proposition V.13. The bracketed list
grammar with `[`, `]`, `<`, `>`, and the specific retagged LDAP grammar. Table IV and V's
cell-by-cell decidability entries. The open question at LR(k) with general intents. The
copy-language construction L′_k. None of these is a claim about a deployed system: the
paper evaluates nothing and measures nothing.

## Audit actions

- Where a query, command or message is built by concatenation, write the template out
  explicitly — prefix, blanks, suffix — and state the developer's intent for each blank in
  the target language's own vocabulary ("a string literal", "an identifier", "a number").
  If the intent cannot be named, that is the finding: nobody has decided what the blank is
  for. - Count the blanks. One user-controlled blank may be fixable by design; two or more
  in the same query cannot be, for any context-free language. Report a multi-blank
  template as a stronger finding than a single-blank one, and construct the
  parse-tree-shifting input rather than only the classic single-blank payload — the LDAP
  `admin)(!(&(1=0` / `text))` shape. - For each blank, look at the reference grammar and
  ask whether the blank sits inside a repetition — a `(X sep)* X` list, a statement
  sequence, an option list, a header list. If it does, no escaping or validation of that
  blank is sound, and the recommendation is a type boundary (placeholder, parameter, argv
  array, structured header API), not a filter. - Where a project defines its own DSL,
  template language, config format or query language, check whether each alternative is
  bracketed by terminals unique to it. If not, recommend the open-close or open pattern,
  and cost it as one or two reserved terminals per rule. - Where a delimiter-based safety
  argument exists, check the comment syntax. A comment with no mandatory terminator
  invalidates it. - Where an escape or sanitizer function is proposed as the fix, cite
  Theorem V.10: the construct being escaped is a regular repetition and no escaping
  function makes it safe. - Do not report an injection as a weird machine.

## Rules

Rule 1, with the qualifier above: the paper's design patterns reduce injectability by
moving from regular to context-free, and its central negative results are about the shape
of the grammar rather than its class. Rule 3 in its precise form: the developer's template
and the interpreter's grammar are two components that must agree on what a byte string
means, and Table IV/V is a decidability map for exactly that agreement — decidable per
template in the common cases, undecidable per language above LR(0). Rule 2 only obliquely:
the paper's model has no parser boundary in it, and its finding is that no boundary
drawn inside the template can help.

## Limits

- Entirely theoretical. No tool, no corpus, no experiment, no measurement, no case study
  on a real grammar. The LDAP grammar used throughout is a four-rule toy, not the RFC 4515
  filter grammar.
- Scope is context-free grammars. The definitions are not adapted to non-terminal intents
  for context-sensitive grammars, and the authors say so; the context-sensitive escape in
  Section VI is a claim with an intuition, not a proposition.
- Semantics is approximated by the reference grammar's parse structure, on a stated
  "reasonable assumption" that syntactic analysis by the reference grammar strongly
  correlates with meaning. Injections that preserve the parse tree and change the meaning
  are outside the model, and the authors acknowledge this shape when criticizing prior
  work.
- The model covers only injections that exploit the pumping lemmas. The paper says so
  explicitly: `SELECT * FROM products WHERE id=_` expecting a number and receiving a
  string is an injection their framework does not cover. Type confusion at the blank,
  second-order injection through storage, and everything about the interpreter's own
  behaviour are out of scope.
- Decidability without algorithms. Theorems IV.9 through IV.15 establish that intent-
  equivalence can be decided; no procedure, no complexity bound and no implementation is
  given. "Static analysis could check this" is a research direction here, not a tool.
- The design patterns are for languages nobody has deployed. The authors call them "too
  cumbersome for mainstream programming languages" and propose them for domain-specific
  languages where security is paramount. Retagging LDAP is an illustration, not a
  proposal anyone can adopt.
- Intent-security is a property of a grammar, not of an implementation. A grammar that is
  intent-secure says nothing about whether the deployed parser accepts the same language —
  the gap the rest of the corpus is about.
- Closure under union fails, so intent-secure fragments do not compose into an
  intent-secure language by adding alternatives. Any incremental adoption story has to
  reckon with that.
- The weird-machine argument is an assertion about framework fit, not a result, and it
  concerns injections proper. It does not claim that an injected payload cannot go on to
  build a weird machine in the interpreter.

## Existing coverage

- `sql-idioms.md` is the closest file and reaches the same practical conclusions from the
  other end: a placeholder is a type boundary and escaping is not, the identifiers that
  cannot be parameterized, emulated prepares, dynamic SQL, second-order injection, and the
  structural recommendation to recognize a small set of query shapes with typed holes. It
  has no formal argument for *why* escaping cannot work in principle, and nothing about
  the grammatical shape that makes a blank injectable. It does cover SQL comment syntaxes
  and sanitizers that strip them. - `shell-idioms.md` and `javascript-idioms.md` carry the
  same boundary-is-a-string- operation framing for command lines and for JavaScript. -
  `format-design.md`'s "In-band signaling" section already names SQL injection and command
  injection as instances of control and data sharing one channel with an escaping function
  standing in for a recognizer, and its "What to recommend" section has "recognize a
  subset you define" with SQL as the canonical case. This paper supplies the grammar-level
  criterion that section lacks: *which* shapes make the channel inseparable. -
  `grammar-classification.md` has the decidability table for validity and equivalence, the
  ambiguity/determinism line, and "bounding a field does not lower the class in any useful
  sense". It does not have a decidability result about templates, and nothing in the tree
  states that a weaker class can be the more injectable one. - `context-sensitivity.md`
  covers length prefixes as the standard context-sensitive feature and why they are cheap;
  the injection-prevention argument for them is not there. - `weird-machines.md`'s
  calibration section warns against over-claiming a weird machine where input merely
  selects among validated behaviours. The injection case is a different over-claim and is
  not named. - `differentials.md` and `filters-and-detectors.md` cover the
  filter-versus-consumer relation, which is where a sanitizer recommendation would land;
  neither says the relation is unachievable for repetition constructs. - Nothing in the
  tree uses the words intent-equivalence or intent-security, cites a pumping lemma, or
  gives a grammar design pattern for injection resistance.
