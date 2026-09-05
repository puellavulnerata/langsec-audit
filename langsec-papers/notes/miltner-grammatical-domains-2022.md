# miltner-grammatical-domains-2022

## What it is

Miltner (UT Austin), Loehr, Mong and Walker (Princeton), and Fisher (Tufts) present a
work-in-progress position paper proposing a language design. The observation is that
common data types have many textual representations — dates as DD/MM/YY, MM/DD/YY,
MM-DD-YY and so on; also phone numbers, addresses, times, postal codes, state
abbreviations, and CSV, where the delimiter may be a comma, tab, bar, semicolon, space or
caret and the quote character may be a double quote, tilde or single quote. They name a
set of related grammars covering one such type a **grammatical domain**, and propose
Saggittarius, a YACC-like language for writing down a *metagrammar*: a set of candidate
productions, some marked optional, plus propositional and arithmetic constraints over
which combinations may appear, plus weighted preferences for ranking the grammars that
remain. A grammar in the domain is a choice of which optional productions to include. An
"instance engineer" supplies positive and negative example strings; a MaxSMT solver, over
the parse forest of those examples assuming every candidate rule is present, selects the
highest-ranked production subset that accepts all positives and rejects all negatives. The
paper is two worked metagrammars (calendar dates, and a small typed CSV) plus a
related-work survey. There is no implementation report, no benchmark, no timing, and no
accuracy figure.

## Claims and figures

- **The language design (Section II).** Productions use YACC-like `N -> RHS` syntax with
  regular expressions over terminals and non-terminals. A leading `?` marks a production
  optional. `Year -> ? Digit Digit ? Digit Digit Digit Digit` denotes four grammars: one
  with neither production, two with one, one with both. Productions can be named (`as
  SDDays`), the names act as 0/1 indicator variables, and constraints are arithmetic or
  logical over them — `constraint(|productions(Day)| = 4)`, `constraint(SDDays + TDDays =
  1)`, or an implication `R1 => R2` forcing R2 whenever R1 is included.
- **Constraints encode format-level invariants that no single production can state.** The
  date metagrammar's `Sep -> ? "," ? "/" ? "-"` with `constraint(|Production(Sep)| = 1)`
  says a date format may use any of three separators but must use one consistently
  throughout — a whole-format property expressed as a cardinality constraint over rule
  choice.
- **Indexed non-terminal families (Section II-B).** `Cell{i in [0,2]}` defines three
  independent non-terminals from one declaration, so a CSV's columns can be typed
  independently; `Row{i}` may refer to `Row{i-1}`; and `MyRow -> [? Row{i} for i in
  [0,2]]` with a cardinality-one constraint forces every row in a table to have the same
  shape.
- **Preferences break ties (Section II-C).** `prefer{i in [0,2]} 2.0 Num{i}` and
  `prefer{i} 1.0 Str{i}` assign floats to Boolean formulas; a grammar's rank is the sum of
  the satisfied formulas' weights, and Saggittarius returns a maximal-rank grammar. The
  motivating case is a column of `0,1,2` that a human would call numeric even though the
  string production also accepts it.
- **Selection algorithm (Section II-D).** Parse a forest of all possible parse trees for
  the examples with every rule enabled; encode the forest, the constraints and the
  preferences as logical formulas; hand them to a MaxSMT solver, which returns a
  production subset parsing all positives, excluding all negatives, and optimising the
  preferences.
- **Planned existential quantification, and its cost (Section II-E).** To handle an
  unknown number of CSV columns, the design adds existentially quantified naturals
  (`exists rowlen:nat`). The authors state that **inference with existentially quantified
  variables is not guaranteed to terminate**: the fallback is to fix the variable to a
  constant, infer over the resulting finite metagrammar, and increase the constant on
  failure, which does not terminate when no solution grammar exists. A local `exists`
  inside a rule can also replace many indexed rules with two, and could subsume
  constraints entirely.
- **Positioning against prior inference work (Section III).** The contribution is claimed
  as orthogonal to inference algorithms: restricting the candidate set improves the
  performance of almost any of them. The closest comparison is RFixer, which also encodes
  positive and negative examples as MaxSMT formulas; the authors argue their constraints
  can range over arbitrary productions where RFixer's can only distinguish character sets,
  so RFixer is an instance of their algorithm with a character-set metagrammar. They also
  report trying ProSynth, a state-of-the-art inductive-logic-programming synthesiser, and
  that their custom algorithm almost always outperformed it — with no numbers.
- **Motivation for domains as reusable artifacts (Section I).** The grammar engineer who
  writes a domain and the instance engineer who applies it are expected to be different
  people, and a domain such as dates is written once and reused. The stated risks of
  getting the choice wrong are processing failures, silent data corruption polluting
  databases, and security vulnerabilities.

The companion slide deck adds only presentation: `new Date("05/26/22")`, the pair of
readings of `26/05/22` as 26 May 2022 and as 2026 May 22, a pointer to Angluin and
Kharitonov's 1995 result that beating L\*'s exponential worst case would break RSA, and
three unquantified benefit claims — few examples required, explicitly encoded biases,
guarantees on the generated grammar.

## Generalizes

- **A scalar type with several textual representations is a differential waiting to
  happen, and the failure is silent.** Two components that agree on every structural rule
  can still disagree about what `05/26/22` denotes, and nothing rejects; the result is a
  wrong value rather than a parse error. That is a real shape, and it sits below the level
  at which most format analysis operates.
- **Restricting the hypothesis space is the lever that makes induction practical.** Where
  a metagrammar is finite, the candidate class is finite, and an informant — labelled
  positive and negative examples — decides it. Gold's theorem is about classes containing
  all the regular languages, so a hand-authored finite domain is simply not in its scope.
  This is the paper's real claim and it is a claim about where the negative results do and
  do not bite.
- **Some format invariants are properties of rule *choice*, not of any string.** "One
  separator, used consistently" and "every row has the same number of columns" cannot be
  stated in a production; they constrain which grammar is in force. Any format with a
  configuration-like preamble or a per-file dialect selection has invariants of this
  shape, and code that checks them per element rather than once per file is checking the
  wrong thing.

## Specific

- Saggittarius itself: the `?` syntax, the indicator-variable constraints, the `prefer`
  weights and their summation, the indexed-family notation. These are one design and are
  not yet evaluated against any other.
- The date and CSV metagrammars are illustrations sized for a four-page paper — three
  separators, three columns, twelve months. Nothing establishes that a realistic domain is
  writable at this cost.
- The parse-everything-then-MaxSMT selection strategy is this paper's; the non-termination
  under existentials is a property of that strategy.

## Audit actions

Little that is new, and the note should not pretend otherwise. The paper's contribution is
a language design with no evaluation, and the inference material it rests on is covered
more carefully in `grammar-inference.md` already; on the phase-2 bar it does not earn a
citation. What survives is one shape the tree does not currently name:

- Where a field's textual representation is not pinned by the specification — a date, a
  timestamp, a number's decimal separator, a delimiter, a quoting convention — ask which
  representation each component assumes, and treat any component that *infers* it from the
  data as a recognizer whose accepted language changes per file. The failure mode is a
  wrong value, not a rejection, so it will not appear in any error-rate measurement.
- Where a format's shape is fixed once per artifact and then applies throughout — the
  delimiter, the column count, the character set, the version — check that it is decided
  once and enforced, rather than re-derived per record. Re-derivation per record is a
  per-record dialect choice, and two records of one file can end up in different
  languages.
- When an audit recommends recovering a grammar and a rough family of candidate formats is
  already known, writing the family down and inferring within it is an option worth naming
  alongside corpus mining and automaton learning: it needs both positive and negative
  examples, it yields a grammar someone can read, and the finiteness of the hand-written
  candidate set is what makes it decidable. Attach the paper's own caveat: this is a
  proposal, and the moment the candidate set stops being finite the search may not
  terminate.

## Rules

- **Rule 3**, weakly. Multiple representations of one data type mean two components can
  interpret identical bytes differently, which is a failure of agreement, though the paper
  frames it as a data-cleaning problem and never as a security composition question.
- **Rule 1** only glancingly, through the general point that a smaller hypothesis class is
  easier to decide.
- Rule 2 is untouched.

## Limits

- Work in progress, and labelled as such on its own title slide. There is no
  implementation report, no benchmark suite, no running time, no accuracy or example-count
  measurement, and no case study on a real format. Every claim about performance in the
  paper — that restricting the candidate set improves any inference algorithm, that few
  examples are required, that their algorithm beats ProSynth — is stated without a number.
- The existential extension, which is what would be needed for any format with unbounded
  repetition, is future work and is stated to be non-terminating in the failure case.
- The two worked domains are toys. Whether a grammar engineer can write a domain for a
  real format at acceptable cost, and whether a domain written by one person suits
  another's data, are exactly the questions the paper defers.
- Nothing addresses whether an induced grammar is *safe* — its class, its ambiguity, or
  the cost of the recognizer generated from it. The MaxSMT preference ordering optimises
  for what a human would probably have chosen, not for weakness.
- Semantic actions do not exist yet, so the output is not a working parser generator.
- The 39-CSV-dialects figure that makes this concrete is van den Burg, Nazábal and
  Sutton's, cited by Robinson rather than quantified here; this paper cites van den Burg
  without the count.

## Existing coverage

- `grammar-inference.md` covers the whole surrounding argument in more depth than this
  paper does: Gold's theorem and its exact scope, Angluin's approximate-fingerprints
  result, the positive-only versus informant versus query split, and — directly on point —
  the paragraph arguing that the negative results quantify over a *class* and that
  conflating that with a single format in a single deployment "is why 'grammar inference
  is impossible' gets said in rooms where something useful was available". Saggittarius is
  an instance of that argument, and the file's "Which direction the approximation runs"
  and "What an inferred artifact is good for" sections already govern what an audit may
  claim from any such tool. What is not there is the finite-metagrammar-plus-informant
  option by name.
- `differentials.md` has "duplicated authority" and the general differential catalogue;
  `context-sensitivity.md` has the ambiguity of adjacent unseparated fields (`123` as
  (1,23) or (12,3)); `format-design.md` has "Ambiguity is a property of the protocol, not
  of a message". None of them treats the multiple-textual-representations-of-one-scalar
  case, and no file in the tree mentions dates, phone numbers or CSV dialects.
- `parser-combinators.md` covers DDLs including PADS, which this paper's authors built and
  cite; nothing there is about inferring which grammar from a family.

