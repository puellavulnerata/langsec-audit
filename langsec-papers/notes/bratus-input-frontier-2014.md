# bratus-input-frontier-2014

## What it is

A five-page *IEEE Security & Privacy* Systems Security column by Bratus, Darley, Locasto,
Patterson, Shapiro and Shubina (January/February 2014), written against Thompson's
"Reflections on Trusting Trust." Its argument is that Thompson's decidability barrier
applies to *inputs*, not only to compilers and code: because input drives the consuming
program through a computation, and because that computation can reach Turing-completeness
with the help of the code it drives, "verifying" input before it is admitted is a
decidability problem of the same family. The column is a position piece with no new
results, no measurements and no code. Every technical claim in it is a pointer to another
paper — Oakley and Bratus on DWARF, Shapiro, Bratus and Smith on ELF relocation, Bangert
et al. on the page-fault machine, Kaminsky, Sassaman and Patterson on X.509, Freeman on
the Android Master Key, Handley/Paxson/Kriebich and Ptacek/Newsham on IDS evasion. Its
value to the corpus is the framing that ties those cases together, and a short sidebar
("Exploits, Parsers, and Formal Languages") that states the language-class argument in one
page.

## Claims and figures

- **Every input is a program for its target.** Consuming input drives the consumer through
  state changes at several abstraction levels at once, so "code operating on input data"
  should be read as "input data operating on code" (section "Every Input Is a Program").
  The regular-expression case is the calibrated one: an input matched against a regex is a
  program for the automaton, and *because* we wrote the regex we know no states outside it
  can be entered. "The more complex the input and the more ad hoc the parser code, the
  less sure we can be of which states the code is capable of."

- **Latent functionality is a composition effect, not only a bug effect** ("The Message Is
  the Machine"). Programs have more computational privilege than they need, and attackers
  find it. Two named sources: emergent properties of composed components, and compiler- or
  runtime-inserted artifacts that supply an execution environment.

- **A state-of-the-art exploit might chain up to six different bugs** — the Pwn2Own record
  at the time, cited to the Chromium blog's "A Tale of Two Pwnies" (same section). Offered
  as evidence that "one stack overflow bug was enough" is historically over.

- **Three metadata Turing-completeness results, all borrowed:**
  - GCC/DWARF exception handling maps a virtual machine into every process created from
    such an executable, running a bytecode that is "for all practical purposes"
    Turing-complete and can therefore implement or hide Trojan executions (Oakley and
    Bratus, WOOT 2011).
  - Perfectly well-formed ELF relocation entries are Turing-complete in a standard
    GNU/Linux environment (Shapiro, Bratus and Smith, WOOT 2013). On Mac OS X, relocation
    entries *are* bytecode designed to be executed by a virtual machine. The paper says
    the same is "likely true" for Mach-O and PE — explicitly a conjecture.
  - The x86 address-translation mechanism, fed by page tables, IDTs, GDTs and 32-bit
    hardware task-switching descriptors, is Turing-complete (Bangert et al., WOOT 2013).
  The stated consequence for defenders: detection of maliciously crafted metadata "can be
  no better than heuristics looking for patterns of known malfeasance," the model that
  fails against sophisticated attackers.

- **Validation and verification are duals** ("Verification versus Validation"). Validation
  decides whether input is as expected; verification proves that, granted the
  expectations, the code has correct properties. Validation looks easy, but specifying the
  expectations and picking the properties is where the difficulty moved, because general
  properties of code are not decidable (Rice's theorem is named). The way out is to keep
  the input language simple enough — "say, regular expression strength, or deterministic
  context-free (equivalently, deterministic pushdown automaton) strength if recursive
  nesting of data structures in the input is necessary" — and write the validating code to
  match.

- **The equivalence bar is strictly below the halting bar** ("Destructive Disagreements").
  "The kinds of messages (programs) that can be algorithmically decided to cause
  equivalent computation must be even simpler than the programs for which we can decide
  whether they halt." Therefore message formats that must be parsed identically by two
  parsers "must be simple enough as a language, and the respective parsing code must match
  that simplicity exactly."

- **Two disagreement cases, named.** X.509: the CA's parser read an innocent domain name
  in the CSR and signed it, while the browser's SSL client read the same data as a
  high-value domain belonging to someone else. Android Master Key: a Java library
  cryptographic signature verifier and a C++ installer both interpreted a compressed
  archive and disagreed about its contents, so unsigned content installed.

- **A trust chain is a chain of parsers** ("There Can Be No Chain of Trust in Babel").
  Wherever a signature and the signed object both sit in a package with a nontrivial
  format, their locations inside the package are computed from the package metadata, so
  the correctness of verification depends on every component agreeing about that metadata.
  The paper notes that splitting cryptographic verification into modules or separate tools
  is what the Unix philosophy encourages, and that this is precisely what generates the
  problem. Its line for the report: "What good is a signature, Mr. Anderson, if you can't
  really see the document?"

- **Signing does not freeze code** ("Metadata Malicious, Mutable"). Signed code is
  rewritten and recombined at load time by relocation, linking and mapping logic driven by
  metadata; unless that metadata is itself watched, the transformed image is not what was
  signed. The design requirement stated: metadata that composes code must stick to the
  simplest possible formats, *or* be treated as code — immutability assured by strong
  cryptography, with unambiguous ways of locating both the metadata and its signatures.

- **The sidebar's language-class argument.** Regular languages need only bounded state
  regardless of input length, so their automata "can be implemented without resorting to
  dynamic memory allocation, and thus without risking any of the nasty overflow associated
  with `malloc()`-ing and copying untrusted data." Context-free allows arbitrary nesting
  depth but "draws the line at interdependence of sibling elements"; such parsers remain
  manageable to verify and maintain. Context-sensitive validity depends on other objects
  processed before or after the current one, which "often leads to assumptions that aren't
  verified by the parser and blow up in subsequent processing code." The named instance:
  "message formats that contain multiple object length fields that must agree across the
  whole message."

- **Design attitudes named as targets** (closing section): document viewers that "fix"
  erroneous input rather than discard it out of hand; extending document formats until
  documents require Turing-complete interpreters to render; designs that require scripts
  in general-purpose programming languages to execute *before a user can begin to judge a
  document's provenance*. The effective trust model of designs that ignore computing
  limitations is called a "leap of faith," ending in subscription heuristics or in blaming
  victims.

## Generalizes

The whole column generalizes; nothing in it is format-specific. Four items carry beyond
their examples:

- **Input-as-program as the framing for Step 6.** The regex calibration is the useful
  part: the difference between a safe input language and a dangerous one is not complexity
  in the abstract but whether the set of reachable states was written down by someone.
- **Metadata is where the machines are**, and the reason given is structural — metadata is
  interpreted by logic whose job is to transform something else, so its interpreter is
  general by construction and nobody audits it as an interpreter. This holds for any
  offset, index or descriptor table, not just the three named.
- **The equivalence-below-halting ordering** is a general statement about Rule 3. It says
  the bar a format must clear for two implementations to be *shown* to agree is strictly
  lower than the bar for deciding termination — which is why "we can parse it" is never
  evidence of agreement.
- **Verification and validation as duals** transfers to any report that has to answer "the
  parser is verified": the proof is about the code given the expectations, and the
  expectations are the input language, which is the thing nobody wrote down.

## Specific

- The three Turing-completeness results are properties of specific artifacts — GCC/DWARF
  `.eh_frame` unwinding, ELF and Mach-O relocation, x86 paging and descriptor tables. The
  transferable claim is the shape (metadata interpreted by a general enough interpreter),
  not the results.
- The Mach-O and PE relocation claim is stated as a conjecture ("likely true"), not a
  result.
- The Pwn2Own chain length of six is a 2012 snapshot of one competition.
- Both disagreement cases are 2009–2013 vintage and both are already the standard examples
  in the corpus; neither is new here.

## Audit actions

- When a format's recognizer would need dynamic allocation to run at all, say so as a
  *classification* result, not an implementation complaint: bounded state is the property
  that lets a regular recognizer avoid the `malloc`-and-copy family of bugs entirely. This
  gives Step 2's "report what would weaken it" a concrete payoff to quote.
- For any signed artifact, enumerate the components that read the *container* — verifier,
  extractor, installer, indexer, scanner — and check that the byte ranges each one derives
  from the metadata coincide. One disagreement anywhere voids the signature for the whole
  chain.
- Ask whether metadata that composes or transforms code is covered by whatever signs the
  code, and whether the *location* of the signature is itself computed from
  unauthenticated metadata.
- For any format with active content, ask whether provenance can be judged before
  execution. A format that requires running a general-purpose script to display enough for
  a user to decide whether to trust it has inverted the order of Rule 2 at the human
  level.
- Treat "the detector looks for patterns of known malfeasance" as a finding whenever the
  thing being detected is metadata for a general interpreter: the paper's claim is that
  heuristics is the *best available* result there, so the recommendation is to weaken the
  metadata format rather than to improve the detector.

## Rules

Rule 1 above all: the sidebar is a compact statement of "as weak as the job allows," and
the "input's power to induce computation is closely related to its power to exploit the
handling code" line is Rule 1's justification in one sentence. Rule 3 through "Destructive
Disagreements" and "There Can Be No Chain of Trust in Babel," with the sharper ordering
that decidable equivalence needs a strictly simpler language than decidable halting. Rule
2 only indirectly, through the validation/verification duality and the closing objection
to viewers that repair rather than reject.

## Limits

- **No primary results.** Not one measurement, corpus, tool or experiment. Every technical
  claim is a citation. A report should cite the underlying paper for any result and this
  column only for the framing.
- **The DWARF claim carries the paper's own hedge**: "for all practical purposes"
  Turing-complete, not proved Turing-complete. The paper also does not describe DWARF's
  bytecode as a *stack* machine anywhere.
- The Mach-O and PE relocation Turing-completeness is conjecture, explicitly.
- No base rates: nothing about how often composition produces latent functionality, how
  often two parsers in a trust chain actually disagree, or how much of any real format is
  metadata.
- The recommendation to keep input at "regular or deterministic context-free" is asserted
  from the decidability argument, not from any study of whether real formats can be
  written that way.
- The closing rhetoric ("The only winning move is not to play") changes no audit action
  and should not be quoted into a report.

## Existing coverage

### What rests on this paper

- `references/weird-machines.md:87–89` — DWARF unwinding metadata. Resolved to this paper
  in `bibliography/resolutions.md`; correctly so, the column carries it.
- `references/weird-machines.md:96–98` — "page tables and descriptor tables, which have
  been shown to compute without executing any instructions." `resolutions.md` files this
  under "genuinely outside the corpus." **It is not outside the corpus**: this column
  states it in "Metadata Malicious, Mutable" and cites Bangert et al. A later pass can
  resolve that mention here (as a secondary citation) instead of leaving it unresolved.
- `references/weird-machines.md:86` — "Relocation and symbol tables, and the dynamic
  linker that walks them." Unattributed in the tree; this column supplies both the ELF
  result and the Mach-O bytecode observation.
- `references/differentials.md:189–198` — "Trust chains are chains of parsers," the
  package-metadata argument, and the Android Master Key instance with the Java-verifier /
  C++-installer detail. `mentions.md:79` records the passage; `resolutions.md` files
  Android Master Key under "genuinely outside the corpus." **Also not outside the
  corpus**: this column's "There Can Be No Chain of Trust in Babel" is the direct
  antecedent of that whole passage, argument and example together. This is the largest
  available citation the backfill missed.
- `references/trust-chains.md:8` — "part of the input is a program for the parser."
  Framing from this column, attributed in that file's Sources to Tullsen, Harris and
  Wyatt.
- `references/differentials.md:65–69` — "network intrusion detection has the evasion
  history it does." Unattributed; this column's references 8 and 9
  (Handley/Paxson/Kriebich, Ptacek/Newsham) are the canonical pair.
- `references/grammar-classification.md:116–119` "Duplicated authority" and
  `context-sensitivity.md` generally — the sidebar's "multiple object length fields that
  must agree across the whole message" is the same finding, unattributed.

### Whether the prose holds

- `weird-machines.md:87–89`, "DWARF's unwinding format carries a bytecode with its own
  stack machine, which is Turing-complete and is executed by the runtime on the error
  path" — **overstated, mildly, twice.** The column says "for all practical purposes …
  Turing-complete"; the prose drops the hedge. The column describes "a virtual machine
  (mapped into each process …) and a bytecode"; it never says *stack* machine. "Executed
  by the runtime on the error path" is supported (exception handling). Suggested wording:
  "DWARF's unwinding format carries a bytecode executed by a virtual machine mapped into
  every process, which Oakley and Bratus showed is Turing-complete for all practical
  purposes, and it runs on the error path." Note also that the primary source is Oakley
  and Bratus (WOOT 2011), which is not in the corpus; this column is a secondary citation
  for it and the note should say so.
- `weird-machines.md:96–98`, page and descriptor tables computing "without executing any
  instructions" — **supported.** The column's list is page tables, interrupt descriptors,
  memory segment descriptors and 32-bit hardware task-switching descriptors, feeding the
  x86 address-translation mechanism. Primary source is Bangert et al.
- `differentials.md:193–198`, the Android Master Key description — **supported, verbatim
  in substance.** "A Java library cryptographic signature verifier and a C++ installer,
  both of which interpreted the compressed archive — but disagreed regarding its contents.
  As a result, unsigned content could be installed."
- `differentials.md:189–192`, "wherever a signature and the object it signs both live
  inside a package with a nontrivial container format, their locations are computed *from
  the package metadata*" — **supported**, close paraphrase of the column.
- `trust-chains.md:8`, "part of the input is a program for the parser" — **supported** as
  a restatement of this column's central claim, though the file attributes the framing
  elsewhere.
- Nothing in the tree that rests on this paper is **misattributed** or **not found in this
  source**. The failure mode here is the opposite one: three passages that this column
  plainly supports are recorded as unresolved or attributed to a different work.

### What the tree could take and has not

- The validation/verification duality as report vocabulary, beside
  `grammar-classification.md`'s soundness/completeness/termination triple.
- The equivalence-below-halting ordering, as a sharpening of Rule 3 in `SKILL.md` or
  `differentials.md`: deciding that two parsers compute equivalently needs a strictly
  simpler language than deciding whether one halts.
- "Bounded state means no dynamic allocation" as the concrete payoff of classifying a
  format as regular — currently `grammar-classification.md` gives the decidability payoff
  only.
- The provenance-before-execution question for formats with active content.
- The metadata-immutability requirement (simplest possible format, *or* signed with an
  unambiguous way to locate both it and its signature) as a `format-design.md` rule.
- The IDS-evasion citation pair for `differentials.md:65–69`.
