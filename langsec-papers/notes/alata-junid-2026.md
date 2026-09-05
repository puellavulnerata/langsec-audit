# alata-junid-2026

## What it is

Eric Alata (LAAS-CNRS, INSA Toulouse) and Pierre-François Gimenez (Univ. Rennes, Inria,
IRISA), *JunId: Empowering Static Analysis with Asymptotically Optimal Intersection with
Incomplete Sentences*, LangSec / IEEE SPW 2026. The object of study is the intersection of
a context-free language with a regular one — decidable since Bar-Hillel, Perles and Shamir
(1961), and in practice unusable, because the textbook cross-product construction
generates astronomically many nonterminals that derive nothing. The special case the paper
cares about is an **incomplete sentence**: a template made of fixed parts separated by
blanks, which is exactly the shape of `"SELECT * FROM USERS WHERE IBAN='" . $iban . "' and
date='" . $date . "'"`. Intersecting the target language's grammar with such a template
yields a grammar for precisely the strings a user can put in a blank while leaving the
whole thing a valid sentence of the target language — the injection grammar. The paper
contributes two algorithms: a general CFG-versus-NFA intersection accelerated by sound
pruning predicates, and JUNID, a specialized algorithm for the incomplete-sentence case
that produces no unnecessary nonterminals at all and is asymptotically optimal. Soundness
and completeness are proved in Coq. Evaluated against reimplementations of the pyformlang
construction and of Lang's 1988 algorithm, on ANTLR's JSON and SQLite grammars plus two
synthetic grammar families, and on one worked PHP scenario.

## Claims and figures

**Why the standard construction is unusable.** Table I, on the grammar family Gᵢ
intersected with the word a₁b₁…aᵢbᵢ under Lang's LR strategy: at i=12, 521 rules of which
99 are relevant (19.0%); at i=24, 1901/195 (10.3%); at i=36, 4145/291 (7.0%); at i=48,
7253/387 (5.3%); at i=60, 11279/483 (4.3%). Table VII in the appendix runs the classical
pyformlang cross-product on the same family: at i=8 the input grammar has 23 rules, the
intersection has **152,320**, and 32 are relevant — 0.02%.

**The general-purpose speedup (Section III).** The cross-product is parameterized by a
predicate deciding whether a triplet (qₐ, B, q꜀) is worth building; soundness of the
predicate means it never rejects a triplet that could derive a word (Definition 1). Three
are given: FirstP, using the FIRST sets from LL parsing; FirstLastP, adding LAST via
grammar and NFA reversal; FirstLastReachP, adding NFA state reachability. Proposition 1
gives them as O(|R|+|N|+|δ|), the third plus O(|Q|). Worst-case complexity of the
intersection is unchanged at O(|G|×|Q|³); only the average changes.

**JUNID (Section IV).** Three kinds of decorated nonterminal are created, and only when
useful: A◇ᵣ *covering*, deriving words from A that contain the whole radical r; A◁ₚ
*opening*, deriving words ending in a non-empty prefix p of r; A▷ₛ *closing*, deriving
words starting with a non-empty suffix s of r. The insight is that in a grammar in 2NF the
radical crosses a rule's right-hand side in exactly four ways — the junction cases R, RS,
PR and PRS of Figure 1 — so the construction is a search for junctions rather than a
product of automata. The relations ⇒◇, ⇒▷ and ⇒◁ are precomputed once, with the whole
radical, by a modified CYK parser; the paper notes that LR and LL parsers cannot be used
because the grammar of suffixes of a deterministic G may be nondeterministic.

- **Proposition 2, the central property.** If the input grammar contains no unnecessary
  nonterminals, JUNID adds none. A◇ᵣ exists only if A can derive a word containing r, and
  likewise for the other two kinds.
- **Complexity (Section IV-D).** O(|G| × |r|^ω) with 2 ≤ ω < 2.373 the
  matrix-multiplication exponent, dominated by the CYK precomputation via Valiant's
  parser. Proposition 3: if current clique algorithms are optimal, so is this, by
  reduction from membership through Abboud, Backurs and Vassilevska Williams. Lang88 has
  the same asymptotic complexity.
- **Verification.** Soundness and completeness are machine-checked in Coq. The complexity
  analysis is not.

**Experiment 1, CFG ∩ NFA (Table III, mean duration of runs completing inside a 5-minute
timeout), over ANBNS / SMALL / JSON / SQLITE:** baseline 10ms / 21ms / timeout / timeout;
FirstP 14ms / 4,685ms / 4,273ms / 4,458ms; FirstLastP 5ms / 943ms / 5,217ms / 1,174ms;
FirstLastReachP 60ms / 1,268ms / 1,296ms / 1,149ms. Only FirstLastReachP never timed out.
The baseline never completes on either real grammar.

**Experiment 2, CFG ∩ incomplete sentence (Table IV):** baseline 4.48s / 13.23s / 17.05s /
timeout; FirstLastP 0.007s / 5.05s / 0.75s / 121.44s; FirstLastReachP 0.11s / 5.1s / 0.91s
/ 127.45s; Lang88 top-down 0.006s / 64.33s / 0.13s / 1728.64s; **JUNID 0.01s / 0.21s /
0.04s / 2.1s**. Table V gives timeout proportions: Lang88's three variants time out on
78–100% of SQLITE runs and 43–98% of SMALL runs; JUNID times out on **0%** of every set.
JUNID's time is not significantly affected by the size of the incomplete sentence (Figure
3).

**Experiment 3, the worked scenario (Section V-D, Table VI).** A PHP page reads
`$_POST["iban"]` and `$_POST["date"]`, checks `strlen($iban)==14` and
`preg_match("/^[0-9-]*$/", $date)`, and concatenates both into `SELECT * FROM USERS WHERE
IBAN='$iban' and date='$date'`. The auditor's procedure: run JUNID once per fixed part
(three), then intersect the result with the developer's checks expressed as a regular
language — Σ¹⁴ for the IBAN, `[0-9-]*` for the date — using FirstLastReachP.

- JUNID on the three radicals: 1,835ms, 1,201ms, 4,814ms. Second step: 2NF normalization
  183ms, predicate computation 1,575ms, NFA intersection 1,979ms, cleaning 140ms. **Total
  11.5 seconds** (7.8s JUNID, 3.7s FirstLastReachP).
- Intermediate grammar 3,981 nonterminals; final result **775 nonterminals, 138 terminals,
  1,130 rules**.
- **The finding, stated as a number:** through the `iban` variable a malicious user can
  enter any of **182 different tokens**, including AND and OR, which change the query's
  semantics. The authors' conclusion: this IBAN filtering is not secure. A word generator
  over the result grammar produces payloads such as `' or 1=1 or '`.
- Lang88 top-down on the same scenario: 34.59 minutes for step 1, producing 116,405
  nonterminals — about 30× JUNID's — and then crashing after 2 hours at 10GB during step
  2. Peak RSS in step 1 is 650MB for JUNID against 177MB for Lang88, so JUNID pays a
  higher constant and wins on scaling.

**Setup.** Grid'5000, one core at 2.65GHz, 10GB RAM, OCaml 5.4; grammars from ANTLR's
grammars-v4 (JSON, SQLite) plus 512 ANBNS and 256 random SMALL grammars (Table II). The
implementation uses CYK rather than Valiant, so its realized bound is cubic in |r|.

**From the companion deck.** The same work is presented with an SMTP running example
rather than SQL: a session grammar with EHLO / MAIL FROM / RCPT TO / DATA, the template
`EHLO example.org CRLF MAIL FROM:<□> CRLF RCPT TO:<ADDRESS> CRLF DATA CRLF`, and the
completion `ADDRESS> CRLF RCPT TO:<ADDRESS`, which injects an entire additional recipient
command. The deck also states the correctness result as two security properties — if an
injection exists, JUNID's grammar generates it; if JUNID's grammar generates a string,
that string is a valid injection — and lists the intended uses as vulnerability detection,
**proof of absence** by showing no dangerous command is derivable, and fuzzing payload
generation.

## Generalizes

**Injection is a language-intersection question with an exact answer, and the answer is
now computable in seconds.** The corpus currently treats injection as a boundary problem —
parameters are the recognizer boundary and escaping is not, expansion is re-parsing —
which tells an auditor what to recommend but not what to measure. Alata and Gimenez supply
the measurement. Given a grammar for the target language and the template with its blanks,
the set of strings that can fill a blank is L(G) ∩ Σ*r₁Σ*…rₙΣ*, is itself context-free,
and can be computed exactly. Intersecting that with the filters the code applies gives the
strings that pass validation and still change the sentence's structure. Non-empty is a
finding; empty is an absence claim.

**The right question of an input filter is what its accepted completions contain, not
whether it blocks known payloads.** `filters-and-detectors.md` already states the
requirement as a relation between two accept-sets and tells the auditor to difference
them. For the injection case that difference is computable rather than merely enumerable,
and the deliverable is a count: 182 injectable tokens through a field constrained to
exactly 14 characters. "We found a bypass" and "this filter admits 182 structure-changing
tokens" are different sentences in a report, and only the second survives a maintainer
asking how bad it is.

**A length cap is not a grammar, and a character-class regex is a grammar for characters
rather than for the structure those characters produce.** The scenario's two checks are
the two most common real filters in existence — a fixed length and a permitted character
set — and the fixed-length one leaves 182 tokens reachable. Both filters are perfectly
effective against the language they describe and say nothing about the target language,
which is the one that matters. The test that closes that gap is the intersection.

**Injection is one problem across SQL, shell, SMTP, LDAP, XML, HTML and CSS, and the
method depends only on the target language being context-free and the site being a
template.** The companion deck makes this explicit and works SMTP as the example. That
matters here because the corpus's treatment is currently split across `sql-idioms.md` and
`shell-idioms.md` as two sets of language-specific idioms, with no general statement of
the shape they share. The SMTP case also connects it to session languages: the injected
string is not data that gets misread, it is an additional *command* in a protocol
conversation, so the same computation answers `format-design.md`'s question — can the
payload produce the bytes that mark the signaling/payload boundary — constructively rather
than by inspection.

**This is an exact result, not an approximation, which is unusual and changes what may be
claimed.** `grammar-inference.md` divides every artifact describing an accept-set into
under-approximations (safe for enforcement, unusable as specification) and
over-approximations (safe for absence claims, unusable as a bug list). L(Gᵣ) = L(G) ∩
Σ*rΣ* exactly, with a Coq-checked proof, so both directions are available at once. The
whole risk therefore migrates to one place: whether the grammar you fed it is the language
the consumer actually parses. That has to be said in any recommendation, loudly.

**Grammar-derived payloads for a template site beat a payload list.** The output is a
grammar, so a generator over it emits only completions that are syntactically possible in
that specific blank, and a fuzzer stops spending on impossible ones. This is a concrete
instance of what `grammar-inference.md` already says an inferred artifact is good for —
test-input generation in both directions — with the difference that this artifact is
exact.

**The exactness has a runtime, and the runtime is what makes the recommendation usable.**
This is the reason the paper exists. "You could in principle compute the intersection" has
been true since 1961 and has never been actionable; at 0.02% relevant rules the classical
construction is not a slow method, it is not a method. 2.1 seconds mean on SQLite and 11.5
seconds end-to-end on a realistic PHP site is the figure that turns it into something a
report can ask for.

## Specific

The algorithm's internals: covering, opening and closing nonterminals; the four junction
cases; 2NF; the CYK precomputation and why LR and LL cannot serve; the p/r/s terminal
marking that lets successive single-radical runs compose into a multi-radical template.
The three predicates and their complexities. The asymptotic-optimality result, which is a
claim about the algorithm under the clique-algorithm hypothesis and says nothing about any
program under audit. All the timing tables, which compare against two reimplemented
baselines on one machine. ANTLR's JSON and SQLite grammars as the stand-ins for real
formats.

## Audit actions

- At every site where the code builds a sentence of *another* language by interpolating
  into a fixed template — SQL, a shell command line, an LDAP filter, an XML or HTML
  fragment, an SMTP or LDAP conversation, a JSON document assembled by concatenation —
  write the template down explicitly, with its blanks marked. Most codebases already
  contain it, as the format string. That artifact is what the rest of this depends on, and
  producing it is the part an auditor can do unaided.
- For each blank, ask what the *language of the blank* is, not whether known payloads are
  blocked. Where a grammar for the target language exists in usable form — ANTLR's
  grammars-v4 carries SQLite and JSON among many — recommend computing L(G) ∩ template
  rather than assembling a payload list.
- Then intersect with the filters the code actually applies, transcribed as written:
  `strlen(x)==14` is Σ¹⁴, `preg_match("/^[0-9-]*$/")` is `[0-9-]*`, a whitelist regex is
  itself. Report the result as a count of structure-changing tokens still reachable, not
  as a proof-of-concept string.
- Where the result is empty, that is one of the few genuine absence claims available in
  this skill — and state its exact scope: this template, this grammar, this filter. It is
  not a claim about the deployed parser unless the grammar is the deployed parser's
  language.
- Where the interpolation site sits inside a protocol conversation rather than a single
  statement, ask whether a completion can produce the command separator — CRLF in SMTP, a
  statement terminator in SQL, an argument boundary in a command line. The SMTP example is
  the shape: the blank inside `MAIL FROM:<□>` admits a completion that adds a `RCPT TO:`
  command.
- Where a fuzzing campaign already targets a template site, recommend seeding it from the
  intersection grammar rather than from a payload corpus.
- State the cost honestly: you need a grammar for the target language, the tool does not
  separate lexer from parser, it uses a custom grammar format, and the authors say
  integration into existing security tooling still requires engineering work. What the
  auditor gets today is the framing and the template; the computation needs a tool someone
  has to wire up.

## Rules

Rule 1 is the spine of it. The question the intersection answers is exactly "what is the
language of what an attacker can supply at this point," and the recommendation it supports
is to narrow that language until the answer is empty. It also gives the sharpest available
statement of why escaping fails: an escaping function is an attempt to empty that
intersection by rewriting characters, with nobody ever having computed what the
intersection contains. Rule 3 follows: every finding here is a disagreement between what
the developer believes the blank holds — one address, one 14-character IBAN — and what the
target language's grammar permits there. Rule 2 is engaged only obliquely, in that a
template site is a place where a value crosses into a stronger language with no recognizer
between.

## Limits

- **The result is exact relative to the grammar you supply, and no further.** ANTLR's
  SQLite grammar is not SQLite. Everything the corpus says about a written grammar and an
  implementation's accepted language being different languages applies here in full force,
  and the paper does not address it. An empty intersection against a reference grammar is
  not a proof that the deployed database is safe.
- **No lexer/parser split**, stated by the authors as a limitation. A great deal of real
  injection lives in the lexical layer — comment syntax, string-literal termination, a
  multibyte character absorbing an escaping backslash — and a character-level grammar with
  no lexer is not obviously the right model for those cases. Nothing in the paper tests
  one.
- The implementation uses a custom grammar format and the authors say integrating it into
  security tools requires further engineering. There is no IDE plugin, no analyzer
  integration, and no evaluation of the taint-analysis step that would find template sites
  in the first place; the PHP scenario's template was written down by hand.
- JUNID handles **one radical per run**. Multiple radicals are handled by successive calls
  plus terminal marking, and the authors say adapting the algorithm to n radicals directly
  would drastically increase implementation complexity and "may not be worth it."
- Coq covers soundness and completeness only. The complexity analysis is not formalized,
  and the implementation uses CYK rather than Valiant, so its realized bound is cubic in
  |r|.
- Performance figures are means over runs that completed within a 5-minute timeout, on one
  core of one machine, in OCaml, over four grammar sets of which two are synthetic.
  JUNID's peak memory on step 1 is higher than Lang88's (650MB against 177MB); the win is
  scaling, not footprint.
- **The 182-token figure is from one hand-written PHP example constructed by the
  authors.** It is an illustration of what the method reports, not a survey result, and it
  is not a base rate for anything.
- Nothing here addresses second-order injection, values that reach a template after
  storage, or templates assembled at runtime. The template must be static and known.
- Context-free targets only. The paper says nothing about a target language that is not
  context-free, and gives no treatment of the gap between a language's syntax being
  context-free and its semantics not being.

## Existing coverage

- `sql-idioms.md` is the closest file and covers the recommendation side thoroughly:
  parameters as the recognizer boundary, escaping as a hand-written recognizer for a
  strong language, emulated prepares, the GBK/`addslashes` multibyte bypass, identifiers
  that cannot be parameterized, second-order injection, and the structural recommendation
  of a fixed set of query shapes with typed holes. One tension for phase 3 to resolve
  rather than paper over: that file says a sanitizer for SQL "is trying to recognize a
  Turing-complete language and should be replaced rather than improved," while this paper
  models SQL with a context-free grammar and computes over it exactly. Both are right
  about different objects — the syntax admits a context-free approximation good enough to
  enumerate injectable tokens; the language as executed does not — and any prose that
  borrows this material has to say which one it is talking about.
- `shell-idioms.md` carries the same problem for command lines: expansion is re-parsing,
  arguments are in-band.
- `filters-and-detectors.md`, "The requirement is a relation between two accept-sets," is
  the general statement this makes constructive for one case.
- `format-design.md` asks whether payload bytes can produce the bytes marking the
  signaling/payload boundary; `session-languages.md` is where the SMTP command-injection
  shape belongs.
- `grammar-inference.md`, "Which direction the approximation runs" and "What an inferred
  artifact is good for," frame every accept-set artifact as approximate and list
  test-input generation as a use. An exact intersection sits outside that dichotomy and is
  the increment.
- `grammar-classification.md` has the ladder and the decidability columns; intersection of
  a context-free with a regular language is not mentioned as an operation anywhere in the
  tree.
- Not present anywhere: language intersection as a computation an auditor can commission;
  the template-with-blanks as an artifact to write down; a count of injectable tokens as a
  measurement; the runtime figures that make it practical; or injection stated as one
  problem across SQL, shell, SMTP, LDAP, XML and HTML rather than as a set of per-language
  idioms.
