# torrey-crema-2015

## What it is

Jacob Torrey and Mark Bridgman (Assured Information Security, DARPA-funded) argue that the
cost of verifying input-handling code is a function of the computational model it runs in,
not of the code, and that recognizers are exactly the place where that model can be cut.
They introduce Crema, a general-purpose but deliberately sub-Turing language compiling to
LLVM IR, and measure the state space KLEE has to search when symbolically executing
qmail's SMTP command parser against a Crema parser written to do the same job. The paper
is a case study plus a language description, not a verification result: KLEE is used to
explore state space and find crashes, with no source annotations and no properties proved
(Section IV).

## Claims and figures

- The theoretical model (Section III-A2) is a Turing machine whose transition function
  cannot re-enter a visited state: `δ : (Q \ F) × Γ → Q × Γ × {L, R}` with `Q' = Q \ q_c`.
  Termination follows once the states are exhausted, so the verification search has an
  upper bound of |Q| and needs no wall-clock cutoff to be known exhaustive. That is the
  paper's central move — the analysis stops needing a timeout, which is what a timeout was
  hiding.
- To stay usable, a JIT inliner duplicates named "model functions" into the state set, and
  a loop unroller expands a loop body `n` times where `n` must be known at loop entry and
  be a function of constants and input already read from the tape. The paper names this
  Walther recursion (Section III-A2, citing Walther 1994) and compares the unrolling to
  Corral's.
- Crema (Section III-A3) is weakly typed and procedural with C/Ruby-like syntax, has no
  `while`, no unbounded loop and no non-terminating recursion or co-recursion; the only
  looping construct is `foreach` over a list, with `crema_seq(start, end)` in the standard
  library to make a list to iterate a fixed number of times. Full BNF in Section III-A4.
  Open source at github.com/ainfosec/crema.
- Baseline confound, stated by the authors (Section IV-A): KLEE on a "Hello, World!" C
  program reaches 17% instruction coverage and 12% branch coverage, because of the C
  standard library. Every coverage number below sits on that floor.
- Test I (Table I), qmail's `commands()` lifted out of its unbounded accept loop and given
  a symbolic input of length 5 to 9: explored paths 997 / 1780 / 2985 / 4737 / 7331
  against trimmed (no-revisit) paths 12 / 15 / 24 / 33 / 45; instruction coverage 31.37%
  to 34.62%; KLEE run-times 1.12s, 2.03s, 6.23s, 53.27s, 540.2s. Inputs longer than 9
  characters ran too long to return.
- Test II (Table II), unbounded qmail parser against the same parser with unbounded loops
  removed and symbolic input fixed in length, counting paths completed within a time
  limit: 1068 against 511 at 2s, rising to 12451 against 2783 at 60s. Instruction coverage
  within the limit was slightly higher for the bounded version.
- Test III (Table III), qmail's C parser against a prototype Crema parser of similar
  function: 31.50s and 678 maximum states and 44.47% instruction / 33.96% branch coverage
  for the C, against 28.67s and 76 maximum states and 61.97% / 37.74% for Crema. With
  qmail's outer infinite loop left in place, KLEE made no apparent progress at all until
  its default three-minute timeout (Section IV-A).
- The interpretation (Section IV-B) claims a state-space reduction "by a factor of 4 for
  completed paths", set against seL4's roughly 10,000 verified lines as the scale at which
  verification currently stalls.
- Reference monitors (Section V-A): Schneider's monitor is an automaton recognizing a
  language of events; because of the halting problem, a monitor over a general process can
  only check input prefixes. Two limits are named — the undecidability cliff, and the
  monitor running at the same computational power as the process it monitors, which the
  authors liken to antivirus running at the same privilege as malware. A Walther-recursive
  model could raise the class of language a monitor recognizes, and possibly permit
  rolling back a compromised process's events.
- Section V-B casts verification and automated exploit generation as duals — no reachable
  unintended state, against a reachable error state exists — hitting the same state
  explosion and the same halting problem.
- Footnote 1 is a small, quotable design rule: inputs accepted by long consensus but not
  by the standard should still be written into the input language precisely, because
  informal patching of invalid inputs by rewriting them has repeatedly been co-opted (it
  cites the IE8 XSS filter).

## Generalizes

The argument that verification cost tracks the computational model rather than the program
holds for any analysis whose difficulty is state-space search, and applies to any
recognizer in any language. Its operational form is the Walther-recursion criterion: for
every loop in a recognizer, is the iteration count computable at loop entry from bytes
already consumed and constants? A loop that scans for a sentinel is not, which is the
shape of qmail's `commands()` and the shape symbolic execution stalls on.

The finding that an unbounded outer accept loop dominates everything inside it also
generalizes. KLEE made no progress on qmail with the loop in place and useful progress
without it, so "can this recognizer be analyzed apart from its driver loop?" is a question
with a measured consequence, and a recognizer entangled with its accept loop is a finding
about analyzability rather than a style complaint.

The reference-monitor point transfers directly to filters, IDS and sanitizers: ask what
computational power the monitor has relative to the thing it monitors, and whether it can
only match prefixes.

The deck's admission generalizes further than the paper does: restricting the source
language restricts only the source language. Ask what enforces the restriction one level
down — IR, bytecode, JIT, hardware.

## Specific

Crema's syntax, its type lattice and its standard library; the LLVM/KLEE toolchain; the
qmail 1.03 entry points (`commands()` at commands.c:9, `addrparse()` at
qmail-smtpd.c:140); and every number above, which is one protocol, one MTA and two
functions.

## Audit actions

- For each loop in a recognizer, ask what bounds its iteration count and whether that
  bound is known when the loop starts, from input already read. Report sentinel-scan loops
  in those terms rather than as unbounded-input findings.
- Ask whether the recognizer can be exercised independently of the accept loop that feeds
  it. If it cannot, say so as a finding: it is what stops any state-space tool from
  reaching the parser at all.
- When told a tool "found no bugs", ask for the coverage figure and for the tool's floor
  on a trivial program. 17% instruction and 12% branch coverage on hello-world C is the
  calibration to quote.
- Treat "runs in a restricted environment" as a claim about one layer. Ask which layer
  enforces it and what stops a lower layer from being driven directly.
- Where a project is choosing how to write a new parser, this supports recommending a
  language or subset in which every loop bound is a documented function of consumed input
  — the same rule as "bound the resource before committing it", promoted from a check
  anyone can forget to a property of the language.
- For a monitor, filter or IDS, record its computational power relative to the monitored
  component and whether it decides on prefixes.

## Rules

Rule 1, applied to the implementation language rather than to the input format: the paper
is the strongest available argument that the recognizer's own computational power is a
dial and that turning it down buys something measurable. Rule 2 indirectly — guaranteed
termination is what makes "did this reject" a decidable question rather than a timeout.

## Limits

- No verification was performed. KLEE explored state space and looked for crashes; no
  properties were stated and no annotations used (Section IV). The paper measures the cost
  of an analysis, not the assurance it delivers.
- Test III does not compare two recognizers of the same language. The Crema program is
  described as a prototype "designed to operate in a similar fashion", and Appendices B
  and C are visibly not equivalent — the Crema version re-derives its argument from the
  already truncated command string. The state counts are therefore not like-for-like.
- The coverage percentages are confounded by libc, per the authors' own baseline, and a
  program with fewer paths is easier to cover, so Crema's higher coverage is not
  independent evidence of anything.
- Test II's "completed paths in a time limit" falls for the bounded program (2783 against
  12451 at 60s). That is consistent with a smaller state space and also with slower
  progress; the metric alone does not separate them. The "factor of 4" is this ratio.
- Longest symbolic input that returned at all was 9 characters. Nothing here shows the
  approach scaling to a realistic message.
- Walther recursion requires a bound known at loop entry, which streaming and
  terminator-delimited formats do not naturally provide. The paper does not work an
  example where the format resists the restriction.
- Crema was under active development, with syntax and APIs subject to change (footnote 2).
  Do not recommend it as a production dependency on the strength of this paper.
- Nothing here addresses whether the recognizer accepts the right language. It addresses
  only the cost of analyzing whatever language it accepts.

## Existing coverage

Nothing in the tree names Crema, Walther recursion, sub-Turing execution, KLEE or symbolic
execution — grep returns no hits across `references/` and `SKILL.md`. The adjacent
material is: `grammar-classification.md` "Classify the recognizer too", which records the
recognizer's class but treats it as an observation rather than a dial the project can set;
`parser-combinators.md` "Termination as a type obligation", which is the same move made in
a dependent type system (Bogk and Schöpl) rather than in the language's control flow;
`weird-machines.md` "Verification is not immunity", which is the complementary caution
(Vanegue's program-proof aliasing); and `reporting.md`'s calibration rule to record which
property a verification claim covers and over what abstraction. `torrey-moka-2016` and
`torrey-walther-hardware-2017` are in the index as later work in this line and are also
uncited.
