# lu-sensitive-entities-2017

## What it is
Lu, Bae, Krishnan and Raghavendra's static analysis for recovering, from a large Java
library, which methods and fields are security-sensitive and which permission guards each
one. The premise is that the JDK has no written specification of what must be protected:
`checkPermission` calls are the only record of the developers' intent, they are placed by
hand, and so the intent has to be inferred from where they sit in the call graph. The
analysis marks a private or restricted-package method as sensitive with respect to
permission `p` when a check on `p` occurs on every path from a public API to it, then
tunes that with two parameters — *proximity*, the call distance from check to candidate,
and *coverage*, the fraction of paths carrying the check — to trade false positives
against false negatives. Implemented in Oracle's Parfait framework and run over
OpenJDK7-b147, a codebase of more than 150,000 methods. Two downstream uses are sketched:
checking the Java Secure Coding Guidelines' rules on tainted data entering, and sensitive
values escaping, a `doPrivileged` block. It is not a parsing paper and never mentions
input languages.

## Claims and figures
- **Definition 1 (Section III).** A method `m` is potentially security-sensitive requiring
  `p` if either it is directly application-accessible and contains a `checkPermission`
  call, or it is not directly accessible and there is a `checkPermission` on `p`, outside
  the lexical scope of `doPrivileged`, on **every** path from a public API to `m`.
  Definition 2 says the same for read-sensitive and write-sensitive fields, over every
  statement loading from or storing to the field. `doPrivileged` scopes are excluded
  because checks inside them are trivially satisfied.
- **Proximity (Definition 4).** The length of the shortest sequence of invocations in the
  call graph from a `checkPermission` to the candidate. A threshold `k` bounds how far a
  check is allowed to be from what it is claimed to guard.
- **Coverage (Definition 5).** A purely static, probabilistic control-dependence weight:
  the candidate node gets 1; a node with value `w` and `k` predecessors gives each
  predecessor `w/k`; a node's value is the sum over its successors. Figure 2's worked
  example yields coverage 0.75, meaning a 0.25-weight path from the entry reaches the
  sensitive method without checking `p`. Computed backwards from the candidate, over a
  library alone, with no application code and no test data.
- **Table I, OpenJDK7-b147 (Section V)**, true and false positives classified manually:

  | | proximity ≤ 2 | proximity ≤ 3 |
  |---|---|---|
  | coverage ≥ 0.5 | 81 TP / 28 FP | 121 TP / 117 FP |
  | coverage ≥ 0.75 | 64 TP / 22 FP | 101 TP / 86 FP |
  | coverage = 1 | 63 TP / 20 FP | 96 TP / 77 FP |

  Precision at proximity ≤ 2 runs 74–76%; at proximity ≤ 3 it falls to 51–55% while
  roughly doubling the true positives. The authors state the increase in proximity causes
  "a significant increase in the number of FPs" because more methods fall under the shadow
  of sensitive invocations.
- **Shadow (Section III).** A method `n` is in the shadow of `m` when every invocation of
  `n` is preceded or succeeded in the control-flow graph by an invocation of `m`. Figure
  1's `close` is the worked false positive: it always follows `openRead`, so a naive
  analysis calls it guarded and therefore sensitive, though nothing enforces the ordering.
- **Coverage below 1 is reported as an access-control error** (Algorithm 1, lines 16–17),
  for the developer to accept or refute. The worked case is
  `java.lang.Shutdown.sequence()`, reached from `exit()`, which checks, and from
  `shutdown()`, which does not, because
  the JVM invokes it directly and is assumed trusted. It surfaces only at coverage ≥ 0.5,
  at the cost of the higher false-positive count in that row. The authors say such
  omissions are often deliberate and "can only be understood by the developer."
- **Three inferred examples (Section V).** `MBeanServerFactory.removeMBeanServer()`,
  guarded by the public `releaseMBeanServer()`; `java.util.zip.ZipFile.open()`, requiring
  `FilePermission` read with a filename argument whose value is not statically
  determinable; `ClassLoader.loadLibrary0()`, invoked from many sites, each guarded by a
  `RuntimePermission` whose action is the string `loadLibrary` concatenated with a
  runtime library name.
- **Permission identity is itself hard (Section II-A).** Constructor arguments may be
  constants, computed strings, concatenations, or wildcards, and `implies()` gives a
  partial order so a check on `p` also satisfies everything `p` implies. Where a value
  cannot be resolved, the analysis falls back to the permission's type plus whatever part
  of the target and action is resolvable (Section V).
- The analysis restricts itself to control-flow paths guarded by
  `if (System.getSecurityManager() != null)` (Section V).
- **Use cases (Section VI).** JSCG 9.3 forbids tainted data inside a `doPrivileged`;
  JSCG 9.5 forbids passing out the results of a privileged operation. Both need the
  sensitive-entity list before they can be checked at all. Figure 3 shows one method that
  violates both, by writing tainted data into `System.props` inside a `doPrivileged` and
  returning the previous value.

## Generalizes
The Java permission model is the case study, not the content. What transfers is a way of
asking whether a guard actually guards, stated as two properties of the call graph, with
the identity of the guard left as a parameter — it can be `checkPermission`, a
`validate_*` function, a canonicalization call, or a taint sanitizer.

- **Coverage is the shotgun-parser question made numeric, from the opposite direction to
  tainted path length.** Underwood's measure asks how far untrusted data travels before
  recognition completes; coverage asks what fraction of the ways in have a recognizer on
  them at all. Coverage below 1 is the precise form of "a check exists, but not on every
  path," which is exactly what Step 3 demands be established and what reading one call
  site cannot establish.
- **Proximity, with its measured degradation, calibrates how far the inference "this
  check protects that operation" survives through a call graph.** At one or two call
  levels it held at roughly three correct claims in four; at three levels it dropped to
  about half. So a check three or more calls away from the operation it supposedly guards
  is weak evidence, and treating it as a guard produces about one false claim per true
  one.
- **Shadow names the generator of those false positives, and the mechanism is general.**
  An operation that always happens to follow a checked one looks protected, but ordering
  that is merely observed is not ordering that is enforced. Any audit reasoning "the
  check is always upstream of this, so it is covered" is making a shadow argument. Only
  domination — no path exists without it — is a contract.
- **Recovering the intended contract from where the enforcement was placed has the same
  epistemic limit as recovering a grammar from a parser.** What comes back is what the
  code does. A check the developers systematically forgot is invisible to the method, and
  a deliberate omission is indistinguishable from an accidental one without asking them;
  the `Shutdown.sequence()` case is the paper's own example of the first kind being
  reported as the second.
- **A library's trust boundary is every public entry point, with an unknown caller.**
  Section I makes this the reason the JDK is harder than an application: the library must
  enforce for all possible programs, which are unknown and hold different privileges. For
  an audit, "the caller checks" is not available as an argument in library code, and the
  entry-point set is not a design choice but the whole public API.

## Specific
Java stack inspection and everything attached to it: `checkPermission`, `doPrivileged`,
`SecurityManager`, `Permission.implies`, the `getSecurityManager() != null` gate, and the
JSCG guideline numbers. The framing of a permission check as a sanitiser and declassifier
only makes sense in a model where an access-control decision walks the call stack. The
exclusion of `doPrivileged` scopes from the every-path condition is a property of that
model with no analogue elsewhere. Table I's counts are one build of one JDK. Parfait, and
the reliance on points-to-based call-graph construction, are implementation.

## Audit actions
- For any guard the code relies on — validator, canonicalizer, authorization check,
  sanitizer — enumerate the paths from every entry point to the guarded operation and
  establish that the guard is on all of them. Report the result as a fraction, not as a
  yes. A guard on some paths is a shotgun parser with a hole and the hole is the finding.
- Where a path lacks the guard, expect "that caller is trusted" as the answer. Make it
  explicit: which caller, what prevents it being reached from outside, and what enforces
  that. This is SKILL Step 3's "recognition skipped because it came from another component
  of the same system," and `Shutdown.sequence()` is what it looks like when the answer is
  genuinely yes.
- Measure the call distance from guard to guarded operation. One or two levels is a
  guard; at three or more, treat the protection as unverified until the every-path
  property is checked directly rather than inferred from proximity.
- Distinguish "every invocation I read is preceded by the check" from "no path exists
  without it." The first is co-occurrence and the paper shows it produces false positives
  by construction; only the second supports a "checked and found sound" claim.
- In library code, treat every public method as an entry point whose caller is unknown and
  unprivileged, and say so in the scope section rather than assuming an application.
- Where a tool produces this kind of verdict, ask for its equivalents of the two knobs and
  for the manual triage rate. Output with neither is a list nobody has calibrated.

## Rules
Rule 2, principally and by translation rather than by the authors' framing: coverage below
1 is the exact statement that the accept/reject decision does not complete on every path
before the operation runs. Rule 1 obliquely — a `doPrivileged` block is a grant of
privilege, and the Section VI guideline checks are about not letting attacker-controlled
data steer one. Nothing bears on Rule 3.

## Limits
- Not about parsing, input languages, grammars, or recognizers. The mapping onto Rule 2 is
  the reader's; the paper offers none.
- One codebase (OpenJDK7-b147), one guard function (`checkPermission`), one team's manual
  labelling of its own tool's output as ground truth. No cross-codebase base rate exists.
- Table I's TP/FP counts are for the **inferred sensitive-method list**. The paper gives
  no count of the coverage-below-1 error reports and no precision figure for them, so "how
  many real access-control errors did this find" is unanswered. The only error discussed
  in detail turned out to be intentional.
- Definitions 1 and 2 are asserted sound — they identify all sensitive methods — but the
  claim is asserted rather than proved, and it is soundness relative to the definition,
  not to any external ground truth of what is genuinely sensitive. The two refinements
  that make the output usable break that soundness by construction: proximity ≤ k discards
  candidates further away, coverage ≥ c discards candidates guarded on fewer paths.
- Coverage assumes every branch equally likely. It is a path-count weighting, not an
  execution probability: a rarely taken branch and a hot one contribute the same. It tells
  you an unguarded path exists, never how reachable it is.
- Where a permission's arguments are computed, the match degrades to the permission type
  plus the statically resolvable part of target and action, so two distinct permissions
  can be conflated.
- No analysis time, memory, or scaling figures beyond the 150,000-method codebase size.
- Not in the paper, and decisive for placement: the mechanism it analyses has since been
  withdrawn from the platform. `SecurityManager` was deprecated for removal in JDK 17 and
  permanently disabled in JDK 24, so the Java-specific half of this paper is dead material
  for a current audit and only the graph-property half is worth carrying.

## Existing coverage
`shotgun-parsers.md` owns the scattered-checks pattern, including the symptom "the same
property checked in several places — nobody trusts the contract — or in none, because
everybody assumed someone else did," and already carries one quantitative handle:
Underwood's tainted path length from SPW16, with the caveat that a taint tool's sanitiser
list is its own accept-set. Path coverage of a guard is a second, orthogonal measurement
and nothing in that file supplies it. `SKILL.md` Step 3 already warns "never assume a
check exists because it would be sensible to have one" and asks whether recognition was
skipped because the data came from another component of the same system; the every-path
property is the mechanical form of both. `grammar-inference.md` has the general
epistemics of recovering a description from an implementation, and the
approximation-direction argument this inference shares. `reporting.md` requires an
absence claim to name what backs it.
`filters-and-detectors.md` has the base-rate discipline a precision figure belongs to.
`java-idioms.md` covers deserialization, XML factory defaults, signed bytes and narrowing,
`ByteBuffer`, locale, URLs, zip slip and the recognizer boundary in Java, and says nothing
about `SecurityManager`, `checkPermission`, `doPrivileged` or the JSCG — correctly, given
the removal above. Grepping `references/` for permissions, stack inspection, access
control, Parfait or Oracle Labs returns nothing.
