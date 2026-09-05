# mcilroy-buy-the-book-2016

## What it is

M. Douglas McIlroy's written keynote for the 2016 LangSec workshop, "Buy/by the Book or
Bye-Bye the Game" — about thirteen typescript pages, delivered as prose rather than
slides. It is not a study: it is a sequence of anecdotes from sixty years at Bell Labs
and Dartmouth attached to one argument, that the only defence against "garbage in, evil
out" is to define the good precisely, identify it accurately, and handle it correctly,
and that formal methods are how you keep that faith against the schedule, feature and
performance pressures that push the other way. No format is analysed, no code is read,
and no measurement is taken. McIlroy concedes the thesis is a platitude and says the
hard part is meaning it thoroughly.

## Claims and figures

Nothing here is a result in the paper's own right; every number is second-hand and
attributed loosely, in several places explicitly from memory.

- **Ignored error returns.** JPL's C style rules for the Mars rover code required that
  function returns be used. McIlroy notes that even the strictest customary style
  checkers do not report unused function returns, presumably because ignoring I/O error
  returns is so widespread, and calls this unpardonable from a langsec standpoint: "How
  can a program that doesn't know it has misread data pretend to understand whether the
  data is good?" (Formal methods to the fore).
- **Model provenance.** The section on protocol analysis asks how closely a
  model-checked model is connected to the shipped product: whether the build system
  knows anything about models at all, and whether the relation is *parenthood* — a coder
  works from the model — or merely *cousinhood*, in which model and product are both
  derived from the same informal specification, probably by different people. Hardware
  has logic extraction, inferring logic from a chip's geometric layout and comparing it
  against the original equations; software has almost no analogue. JPL extracts a model
  at the level of process interactions from the code itself, and McIlroy reports that
  all of Opportunity's code, not only its protocols, was verified this way.
- **Silent truncation mangling a type decision.** A website-maintenance program quietly
  truncated file names to 23 characters, which mangled extensions; with the extension
  gone, browsers had to guess how to render the file, and the guesses differ (Formal
  methods to the fore).
- **McKeeman's compiler testing.** Two years of devilishly constructed random tests
  against one production compiler kept the bug discovery rate roughly constant at about
  one per day (Protocol analysis and scaling up).
- **"No change is small."** A dozen-odd lines added to a program whose regression suite
  had previously reached 100% coverage contained an untested branch; it failed in the
  field within a day. Correcting the spelling of a diagnostic message can lengthen it
  into a buffer overflow (Formal methods to the fore).
- **Feature interaction.** If only pairwise interactions matter, the marginal cost of
  testing a new feature grows linearly with the feature count; McIlroy submits that
  serious pairwise testing is rarely done, that nominal independence is routinely
  violated in the interest of efficiency, and that inherently multiway interactions may
  be infeasible to test at all (Formal methods to the fore).
- **Optimization as invariant-creation.** Dijkstra's cliff, with successive
  optimizations making the edge fractal. The concrete example: binary-search table
  lookups oblige the tables to be kept in order, "a fact with far-reaching
  consequences." Hand-collapsing a layered protocol stack for speed is the same
  mistake; the collapse can be done automatically from an orderly layered implementation
  (Optimizing Layered Communication Protocols, 6th IEEE HPDC 1997, 169–177) (Management).
- **Postel.** Browsers contain AI in deference to the robustness principle, which
  "might well be expressed as 'always trust strangers'"; it was commended in the HTML
  standard and has since been removed, but its legacy of chaos remains. LangSec's
  manifesto is its antithesis: robustness means intolerance for garbage. McIlroy's
  proposed middle ground is feedback — garbage should be corrected at the source, not
  the receiver — which he poses as an open social-science problem, not a mechanism.
- **A methodology trial.** A small Bell Labs team using formal methods competed against
  a traditional team at least five times its size; the competition was halted after the
  small team had found and fixed so many bugs in the specs that continuing to let the
  other team work in the dark would have been counterproductive (Management).

## Generalizes

Three things carry beyond the anecdotes. First, the provenance question about any
verification claim: a model that nobody derived from the code, and that nothing in the
build re-checks, describes a program that may no longer exist. Second, that silent
truncation is not merely a data-loss bug — ask what decision the truncated bytes were
carrying, because when it is a type or extension the consumer falls back to guessing and
the guesses differ per implementation. Third, that an optimization installs an invariant
(sorted tables, a collapsed stack) which nothing subsequently states or checks.

## Specific

Nothing. There is no format, no protocol and no codebase here, so there is nothing that
holds only of one and would need to stay in a format file.

## Audit actions

Two, both marginal, and both already close to something the skill says:

- Where a target claims model checking or formal verification of a protocol, ask which
  of McIlroy's three relations holds between model and product — extracted from the code,
  written to by the coder, or cousin to it through a prose specification — and whether
  re-checking is wired into the build so that a change too small to be worth re-verifying
  gets re-verified anyway. This is a question to ask, not a grep.
- Where an identifier, path or name is silently truncated, ask what the truncated part
  was deciding. If it was the type, the finding is a differential rather than a data-loss
  bug, because the consumer now sniffs.

The unchecked-return-value point is real but the skill already makes it, in stronger
form and with the local spellings.

## Rules

Rule 2, mostly: a program that ignored the return value of the read has not rejected
anything, and an untested error branch is a rejection path that has never run. The
truncation case is Rule 3. Rule 1 is not engaged — no language is classified anywhere in
the talk.

## Limits

This is an after-dinner argument, not evidence. There is no corpus, no method, no
control and no effect size; the compiler bug rate is McKeeman's, the JPL results are
recalled with an explicit "if I remember correctly", and the Bell Labs trial is a single
anecdote with a citation to a talk. Nothing here supports a claim about base rates, and
the paper offers no criterion for when formal methods pay and when they do not — the
recommendation is "use them thoroughly, early, and often," which is exactly the
unfalsifiable form the skill's house style rejects. Do not cite it for a number.

## Existing coverage

Everything actionable here is already in the tree, generally said better:

- `SKILL.md` Step 3 already states that an error code the caller ignores is not a
  rejection; `c-idioms.md` (Partial-failure state, Standard library edges) names error
  codes callers ignore and the `errno` conventions of `sscanf`/`atoi`/`strtol`.
- `format-design.md` (Liberal acceptance is bounded by language class) gives the precise
  version of the Postel argument, bounding tolerance by language class rather than by
  exhortation, and its Authentication-is-not-recognition section covers the
  layer-boundary case.
- `weird-machines.md` (Verification is not immunity) and `reporting.md` already require
  recording which property a verification claim covers over which abstraction; the
  provenance question is adjacent to but not identical with what they say.
- `differentials.md` covers sniffing and identification-run-on-a-prefix, which is where
  the truncated-extension anecdote lands; truncation itself appears across
  `c-idioms.md`, `rust-idioms.md`, `lua-idioms.md`, `sql-idioms.md`, `peg-packrat.md`
  and `parser-combinators.md`.
- `shotgun-parsers.md` covers the collapsed-layer point structurally — a layer's syntax
  and its semantics being two abstraction levels in one function — which subsumes the
  hand-collapsed-stack anecdote.

Verdict: does not clear the bar. At most the model-provenance question is worth one
sentence somewhere that already discusses verification claims; the rest is a well-written
restatement of positions the corpus holds already.
