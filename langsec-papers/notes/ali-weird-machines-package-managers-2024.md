# ali-weird-machines-package-managers-2024

## What it is

Sameed Ali (Dartmouth), Michael E. Locasto (Narf Industries) and Sean Smith (Dartmouth),
LangSec / IEEE SPW 2024, "Weird Machines in Package Managers: A Case Study of Input
Language Complexity and Emergent Execution in Software Systems". The paper builds a
Turing-complete weird machine — Rule 110 — inside the RPM package management
infrastructure using nothing but package metadata: dependency and conflict clauses
attached to empty packages containing no files and no scripts. The threat model (Section
I-C) is a malicious repository maintainer who can write arbitrary RPM metadata but cannot
alter package payloads, against a victim that has the repository configured and runs
scheduled updates. The scope statement (Section I-B) deliberately excludes memory
corruption, supply-chain provenance, and RPM's obviously Turing-complete embedded Lua and
Bash, so that the computational power measured is the metadata's alone. Section VI
generalizes the exercise into a three-phase analytical method for finding latent
functionality in a system at design time.

## Claims and figures

- **The construction** (Section IV). A cell at index *i* at step *s* is a package named
  `cell_s_i`; the cell holds 1 exactly when that package is installed. The automaton's
  configuration is therefore the set of installed packages, and the RPM database is the
  tape. Listing 2 gives the whole rule for one cell in two metadata clauses: three
  `Supplements:` lines naming the previous step's three neighbours, and two `Conflicts:`
  lines carrying boolean rich-dependency expressions — `Conflicts: (cell_0_-1 and cell_0_0
  and cell_0_1)` plus a disjunction covering the other two dying cases. `True` is named as
  a package preinstalled on the system, used as a constant.
- **The silent-failure semantics are the gate** (Sections II-C, IV). `Supplements` is a
  weak *backward* dependency: if package Y is selected, a package X whose metadata
  supplements Y is added to the transaction — but silently dropped if adding it would
  conflict. So `Supplements` proposes a cell whenever a neighbour was live and `Conflicts`
  vetoes it when the transition rule says it dies, and the pair evaluates the rule
  exactly. RPM's dependency strengths are laid out in Section II-C: strong (`Requires`,
  `Conflicts`, abort on failure), weak (`Recommends`, `Supplements`, silently dropped on
  conflict), very weak (`Suggests`, `Enhances`, ignored by default).
- **The loop is the victim's own update schedule** (Section IV). Each time the client runs
  its scheduled update it executes one step of the automaton. The repository tracks the
  step *s* and the leftmost and rightmost live indices *l_s* and *r_s*, publishes packages
  `cell_s_j` for *l_s*−1 ≤ *j* ≤ *r_s*+1, and increments the version of the step-*s*−1
  packages to force the fetch.
- **Unbounded tape** (Section IV): "there are no limitations on the number of packages
  that can be installed on a system", so any initial configuration and hence any Turing
  machine can be encoded.
- **Experiment 1** (Section V-A): an attacker-controlled repository plus a victim on
  scheduled updates produced exactly the expected package sets; the dependency
  requirements admitted only valid automaton states.
- **Experiment 2**: run overnight without removing dead cells, accumulating **more than
  25,000 installed packages** with no system instability and no package-manager errors.
- **Experiment 3**: Figure 3 plots time against steps, reaching roughly 250 seconds at
  about 120 steps; the text characterizes each next-state evaluation as taking minutes.
  Setup: a 1 GB RAM, 1 vCPU VM running CentOS 8.3 and RPM 4.14, hosted on a Core i7-7500U
  laptop with 16 GB.
- **A second loop mechanism** (Section V, "Alternative construction"). RPM triggers are
  scripts that run when another package's installation status changes. A trigger can
  launch a *background* process that issues a second install command — which, the deck's
  slide 46 states outright, bypasses the transaction lock. Slide 45 adds that triggers
  accumulate on a system over time. The deck's slide 47 names the parts of this variant:
  the circuit is the `Requires` line, the input is the set of installed packages, the
  instruction sequence is a series of packages each carrying a `Requires` expression, and
  the result is observable at the server as a request for `yes.rpm`.
- **The machine spans two hosts and reports its state to the attacker** (Section VII).
  Because the client requests exactly the packages its computed state selects, the
  repository observes the automaton's configuration as it runs. The paper contrasts this
  with prior weird machines in ELF metadata (Shapiro et al.) and the page-fault handler
  (Bangert et al.), which are confined to one machine.
- **Existing supply-chain analysis cannot see it** (Section VIII-B). Signals such as the
  presence of install scripts, payload comparison against known malware, maintainer
  accounts with expired email domains, and inactive maintainers all fail, because without
  the machine's operating semantics the metadata is indistinguishable from a legitimate
  dependency set. The paper states this as a property of hidden semantics, not as a gap in
  any particular tool.
- **Which features were used** (deck slide 22, a table the paper does not contain). Used
  in the construction: triggers and scriptlets, strong dependencies, `Conflicts`, weak
  dependencies, transactions. Not used: macros, versioning, conditional build, relocatable
  packages, Lua scripts, forward weak dependencies. Slide 23 lists what was deliberately
  avoided as too obviously powerful: Lua in spec files, macros, RPM file-format parsing
  bugs, overwriting the filesystem to confuse the runtime, and Linux system services.
- **The method** (Section VI), in three phases. *Documentation*: record every component's
  inputs, outputs and side effects, and the contracts components assume of each other,
  since those are usually unstated; treat known bugs as indications of design oversight;
  note wherever the data passed between components is expressive enough to encode
  information. *Exploration*: verify experimentally that the documented assumptions
  actually hold, then hunt specifically for conditional behaviour, memory, and a loop —
  with the instruction to pay special attention to any looping mechanism such as a
  scheduler or update mechanism, and, where the loop itself cannot be controlled, to test
  whether the *data* the loop repeatedly acts on can be. *Primitive selection*: try all
  combinations of the primitives found, and keep alternative models of computation in
  mind.
- **A reported failure** (Section VI-C): RPM macros evaluate only at build time, so they
  could not be composed with triggers. The authors also tried macros as a string-rewriting
  system and triggers plus the installed set as a neural network with activation functions
  in trigger conditions, before settling on boolean circuits as the most tractable
  encoding.

## Generalizes

**A constraint resolver is an evaluator, and its expression language is an instruction
set.** The RPM dependency solver takes clauses supplied by the input, evaluates them
against persistent system state, and acts on the result. Nothing about that shape is
specific to packaging: policy engines, admission controllers, feature-flag and rule
systems, ACL and filter mini-languages, and build-system dependency graphs all have it.
Where such a resolver's clause language contains boolean connectives — RPM's rich
dependencies give `and`, `or` and `unless` — the branching ingredient is present and
written down in the specification, not smuggled in through a bug.

**The loop can come from the environment rather than the input.** The skill's three-
ingredient test asks for the ability to supply an arbitrary sequence of elements, which
invites the auditor to look for repetition inside one artifact. Here the sequencing is the
victim's own periodic update: a scheduler the defender installed, running an operation the
defender wants, once per interval, forever. Any cron job, auto-update, retry loop,
reconciliation controller or periodic sync is a candidate, and the machine's clock rate is
whatever the operator configured. This is the same lesson as the CSS-only password
extraction the corpus already carries, where the browser's password manager supplied the
loop, and it deserves to be stated as a general rule rather than a curiosity of one case.

**Best-effort semantics beside hard-fail semantics over the same predicate is a
conditional.** `Supplements` proposes and is silently dropped; `Conflicts` vetoes. Neither
alone computes anything; together they are a gate. The generalization is a grep-shaped
question: does the format or configuration language have an "install if possible", "apply
if valid", "ignore on error", or "optional" construct, *and* a hard constraint over the
same objects? Silent failure is what makes the result observable as a value rather than as
an abort.

**Unbounded accumulation is unbounded tape.** The reason the machine is Turing-complete
rather than finite-state is that RPM places no limit on how many packages a system may
hold. Wherever an input-directed process can accumulate objects without a documented bound
— installed units, registered handlers, cached entries, database rows, triggers that
"accumulate over time" — the state that a weird machine can carry is unbounded, and the
usual bound-the-resource recommendation acquires a second reason.

**A machine can span hosts, and the fetch pattern is its output channel.** State here is
split between the victim's installed set and the server's step counter, and the attacker
reads results from which packages the victim asks for. Any client that fetches resources
named by its own computed state leaks that state to whoever serves them; that is the
`Observables` line of the report template, supplied by a channel the defender does not
think of as output.

**Detection base rate.** Metadata weird machines are, by construction, valid input. Ali et
al.'s Figure 1 makes the framing explicit: unlike the usual LangSec families, which turn
on crafted-but-invalid input or on two parsers disagreeing, a weird machine reaches latent
functionality *through valid input*. That is why content scanning misses it and why the
finding, when an audit makes one, has to be structural.

## Specific

The RPM clause names, the rich-dependency boolean syntax, the build-time-only restriction
on macros, the transaction lock and its background-process bypass, and every number — the
25,000 packages, the ~250 seconds at ~120 steps — are RPM 4.14 on CentOS 8.3 and transfer
to no other package manager without redoing the work. Section II names APT, pacman, pkg,
homebrew, the Windows package manager, pip, cargo, gem and npm; none is analysed, and
whether any has the weak/strong dependency pair the construction needs is not established.

Rule 110 is a presentational choice, not a finding about RPM: the paper needs a
Turing-complete target and picks the one with the smallest encoding. Nothing about
cellular automata transfers, and a report should say "the metadata language is
computationally universal", not "the package manager runs cellular automata".

The three-phase method is written up as a narrative of what the authors did on this one
system, so its phases transfer as prompts and its sequencing does not transfer as a
procedure.

## Audit actions

- **Run Step 6 against configuration and metadata that is resolved rather than parsed.**
  Ask whether the resolver's clause language provides a conditional, whether the system
  holds persistent state the input can name, and whether anything repeats the resolution.
  Package metadata, dependency files, policy documents and admission rules all deserve the
  three-ingredient test even though there is no parser in the usual sense and no crash to
  point at.
- **Look for the loop outside the artifact.** Enumerate the schedulers, timers, retry
  paths, auto-updaters and reconciliation loops that will re-run the handler on the
  attacker's behalf, and count them as the sequencing ingredient. A format that supplies
  memory and branching but no repetition is only two-thirds of a machine until the
  operator's cron job is counted.
- **Grep the format's feature list for silently-ignored failure modes next to hard
  failures over the same objects** — optional or weak dependencies, "best effort" flags,
  soft constraints, `try`-shaped directives. Report the pair, not either clause.
- **Ask what bounds the number of objects the system will accumulate at the input's
  direction**, and treat an unbounded answer as an unbounded weird-machine tape rather
  than only as a disk-exhaustion issue.
- **Name the output channel when the machine spans components.** Where a client fetches
  resources whose names depend on its own state, say in the report that the request
  pattern is an oracle for whoever serves it.
- **When recommending detection for a metadata-borne finding, say what content scanning
  will not cover.** Section VIII-B's argument is that a weird machine's metadata is
  indistinguishable from a legitimate dependency set until its semantics are known, so
  install-script presence, payload hashing and maintainer-reputation signals have no power
  against it. The honest recommendation is to reduce the metadata language's
  expressiveness, not to add a scanner.
- **Use the deck's slide 22 table as a template.** For a configuration or metadata
  language under audit, tabulate each feature, what it does, and whether it contributes a
  conditional, memory, or a loop. That is a compact and checkable artifact for a Step 6
  finding about a format nobody thinks of as executable, and it makes the "we did not need
  the scripting features" point visible at a glance.

## Rules

**Rule 1, squarely.** RPM's metadata language is far stronger than dependency expression
requires: boolean rich dependencies over an unbounded namespace, evaluated against
unbounded persistent state, are Turing-complete, and the paper proves it constructively.
The recommendation that follows — weaken the metadata language, or recognize a defined
subset of it — is the standard Rule 1 remedy, and the paper does not make it, so the note
should not attribute it.

**Rule 2 at the session level.** Each update transaction is legal on its own; the machine
is assembled from a *sequence* of them, with state carried in the installed-package
database between steps. This is a partial answer to the open question `weird-machines.md`
flags about whether session-level flaws produce weird machines: here the steps are
entirely legal transactions, no session grammar is violated, and the computation is still
universal. The state that makes it compose is named and concrete — the set of installed
packages — which is exactly what the file asks an auditor to report rather than assert.

Nothing here bears on Rule 3.

## Limits

- **The threat model is admittedly contrived** — Sections I-B and I-C both say so. The
  attacker already controls a repository the victim trusts and can publish arbitrary
  packages. An attacker in that position would normally use RPM's Lua or Bash scriptlets;
  the paper excludes those, along with macros, file-format parsing bugs, filesystem
  overwrites and system services, precisely to isolate the metadata. The result therefore
  demonstrates computational power, not a new access path, and citing it as an attack is
  overstating it.
- **No vulnerability, no CVE, no disclosure, no fix.** Nothing in RPM is claimed to be
  broken; every feature used behaves as documented.
- **No mitigation is proposed or evaluated.** The only defensive content is the negative
  result that existing supply-chain signals do not detect this, with no alternative
  offered.
- **Performance rules out practical computation.** Roughly 250 seconds for about 120 Rule
  110 steps on a 1 vCPU VM, and a Turing machine simulated through Rule 110 costs
  enormously more again. The value of the result is what it proves about the language's
  class, not what an attacker would compute this way.
- **The unbounded-tape claim rests on an assertion plus one overnight run.** 25,000
  packages on one CentOS VM is the whole evidence; disk growth, RPM database scaling and
  solver time as the package count grows are not measured, and Figure 3 is a single curve
  with no repetition or error bars.
- **One package manager, one version.** RPM 4.14 on CentOS 8.3. Nothing is measured on
  APT, pacman, npm, pip or cargo, and the paper makes no claim about them.
- **The analytical method is undemonstrated as a method.** It is applied to exactly one
  system, by the people who already knew the answer, and it has no stopping criterion, no
  coverage claim, and no way to conclude that a system contains no weird machine. The
  advertised "design time" framing is also not what happened: the analysis was done on a
  deployed system by reading its source and documentation.
- **Two of the alternative encodings are reported without outcomes.** Macros as a
  string-rewriting system and triggers as a neural network are described as tried; only
  the macro attempt has a stated reason for failing.
- **The trigger-based variant is weaker than the metadata-only one.** It uses bash
  scriptlets, which the paper's own scope excludes, and the deck's slide 48 frames it as a
  composition lesson rather than as part of the metadata result. Do not conflate the two
  constructions when citing.

## Existing coverage

- `weird-machines.md` "Where the machine hides: metadata" lists relocation and symbol
  tables, DWARF unwinding bytecode, PDF xref, ZIP directories, font hinting and page
  tables, and concludes that the common feature is an offset, index or pointer field.
  Every entry is inside one artifact on one machine, and every one is reached through an
  offset. RPM's metadata has no offsets at all — the naming is symbolic and the machine is
  built out of a constraint solver — so this case is outside the file's stated common
  feature and outside its list.
- `weird-machines.md` "Where the machine hides: accidental interpreters" is the nearest
  existing hook, and its "query, filter, and ACL mini-languages" line is the same shape as
  a dependency resolver without naming one. Nothing in the tree mentions package managers,
  dependency resolution, constraint solvers, or configuration metadata evaluated against
  system state.
- `weird-machines.md` "The three ingredients" already names memory, sequencing and
  branching, and its "Substitution is computation" section already carries the Heiderich
  CSS example where the browser's password manager supplies the loop. The environment-
  supplies-the-loop point is therefore present as one instance and not as a rule; this
  paper is a second, very different instance of it.
- `weird-machines.md` calibration flags the session-level question as open and asks for
  the carried state to be named; this construction is directly responsive to that.
- `weird-machines.md` report template requires Instructions, State, Primitives, Bound and
  Observables. The RPM machine fills all five cleanly, and the Observables entry — the
  victim's package requests — is a kind of channel the file does not currently mention.
- `differentials.md` "Trust chains are chains of parsers" already discusses package
  metadata, but for a different reason: signature coverage and the Android Master Key
  disagreement. It treats metadata as something components must agree about, not as
  something that computes.
- `format-design.md` carries the closest existing argument in the SQL example — one
  clause, `WITH RECURSIVE`, moving a whole language across the decidability boundary, "and
  in some dialects triggers and rules get you there by another route" — and states the
  general form: an extension mechanism, not any particular use of it, is the attack
  surface. RPM's rich boolean dependencies are the same finding in a language nobody calls
  a language. `sql-idioms.md` repeats the SQL half.
- `grammar-classification.md` "Embedded languages" lists the Turing-complete embeddings it
  knows about; configuration and dependency languages are not among them.
- `filters-and-detectors.md` already argues that structural detection does not see
  targeted attacks and that the honest framing is language reduction rather than
  detection, which is the same conclusion Section VIII-B reaches by a different route.

**Verdict: clears the bar.** The generalizable content is three audit questions the tree
does not currently ask — is there a resolver whose clause language branches; does the
environment supply the loop; is there a silently-ignored constraint beside a hard one over
the same objects — plus a concrete instance of a weird machine that spans hosts, carries
its state in a database, and is invisible to content scanning. The RPM specifics, the Rule
110 encoding and the three-phase method are worth a sentence of provenance and no more.
