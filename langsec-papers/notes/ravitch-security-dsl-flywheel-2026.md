# ravitch-security-dsl-flywheel-2026

## What it is

Tristan Ravitch (AWS), *Building a Security DSL Flywheel with Automated Reasoning*,
keynote, LangSec / IEEE SPW 2026. Slides only. The subject is cloud architecture
assurance, not input handling. AWS ships SMT-backed security DSLs — Network Access
Analyzer for reachability, IAM Access Analyzer for permission questions such as "no new
access," "access not granted," "no public access" — and Ravitch's observation is that they
are hard to use at scale for a reason that has nothing to do with the solver: you have to
know your system to ask the right question, and nobody does. His proposal is to recover
the question's context automatically. Enumerate infrastructure by List/Describe calls,
analyze each service's code by abstract interpretation (constant propagation plus static
taint analysis) to learn which resources it touches and which inputs flow where, merge the
two into a system model, and then *generate* the security-DSL queries from the model
rather than writing them by hand. The flywheel is that each cycle makes the next security
DSL cheaper to build and configure. The framing inverts Model-Based Software Engineering,
whose failure he diagnoses as the cost of building models and the discipline of keeping
them current: build the system first, then derive the model from it mechanically, then
prove the model satisfies requirements.

## Claims and figures

- **seL4 as the cost anchor for full verification**, cited from the seL4 whitepaper: 10k
  lines of code per machine architecture, 200k lines of machine-checked proof, covering
  the fundamental isolation properties of a separation kernel with multiple refinement
  levels from specification down to machine code, at 25–30 person-years. Ravitch's gloss:
  "luckily, not everything needs to be fully formally verified."
- **"Free security specifications."** Easy-to-use automated-reasoning tools work because
  they rest on universal properties that need no per-program specification: programs must
  be memory safe, must not permit SQL or command injection, must not ignore errors.
  Security properties say what a program must *not* do and are therefore reusable;
  functional specifications say how a system must behave and are per-system — but
  compliance regimes supply some of those for free.
- **The tool-comparison claim.** Easy-to-use AR tools are specialized, addressing either
  universal properties or restricted domains (permissions, networking);
  application-specific properties are hard. Abstract interpretation, model-based testing,
  symbolic execution, sub-Turing DSLs and formal verification are placed on an ease/power
  plane.
- **Abstract interpretation defined** in the standard way, citing Cousot and Cousot 1977,
  Späth, Ali and Bodden 2019, and Banerjee et al. 2023 — a sound over-approximation of a
  property over all possible execution paths, computed without executing the program. The
  two domains used are may-constant-propagation over bounded finite sets of constants with
  a widening to ⊤ past a size limit, and taint reachability over sets of labels.
- **Model representation.** SysML v1 is called "semantics resistant"; SysML v2 and AADL
  are offered as machine-readable alternatives. "Models are data, not pictures."
- **Named next targets:** privilege escalation analysis, and software dependency
  specification and analysis feeding supply-chain analysis.

## Generalizes

Very little, for this skill. Two fragments transfer, and both are anchors rather than
techniques.

**A published price for full formal verification.** 25–30 person-years, 200k lines of
proof for 10k lines of code, for a separation kernel's isolation properties. Where a
report is weighing "verify it" against "weaken the format" or "generate the recognizer,"
this is the upper bound of the first option, and it is the well-known figure a maintainer
will already have heard of.

**Security properties are reusable specifications and functional properties are not.** The
distinction is real and is why a memory-safety or injection-freedom checker can ship as a
product while an application-conformance checker cannot. It is also why the langsec
argument is worth making: "the input language must be as weak as the job allows" is a
property that needs no per-program specification either.

Everything else — the model recovery, the query generation, the flywheel — is about cloud
service topology. It has no bearing on identifying an input language, classifying it,
locating a recognizer boundary, hunting differentials, or finding weird-machine surface.

## Specific

AWS services and their APIs, Network Access Analyzer, IAM Access Analyzer, the
Lambda/S3/DynamoDB/Kinesis example architecture, SysML and AADL, cardholder-data
compliance framing, and Ravitch's career narrative.

## Audit actions

Nothing here changes what an auditor does. The one usable sentence is a cost anchor: when
recommending against full formal verification of an input-handling stack, seL4's 25–30
person-years and 20:1 proof-to-code ratio are the published figures for what that path
costs at the small end of the scale.

## Rules

None directly. The talk is not about input languages. The nearest connection is Rule 1 by
analogy — a security DSL is deliberately sub-Turing so that questions about it stay
decidable, which is the same argument the skill makes about input formats, applied to a
query language instead.

## Limits

- Keynote slides. No evaluation, no measurements, no case study, no published results for
  the model-recovery pipeline.
- The seL4 numbers are cited from the seL4 whitepaper, not produced here, and describe a
  microkernel's isolation properties rather than any parser.
- No claim is made or supported about the precision or recall of the abstract
  interpretation, the false-positive rate of the generated queries, or the fidelity of the
  recovered models.
- The subject is architecture-level reachability and permissions. Nothing in it addresses
  message formats, grammars, parsers, or the composition of components that exchange
  bytes.

## Existing coverage

- `grammar-inference.md`, "Which direction the approximation runs," already carries the
  over-approximation argument in a stronger form than this deck: sound static analysis as
  abstract interpretation over a finite abstract state space, safe for absence claims and
  unusable as a bug list, with Aldous and Might's calibration — 62.5% of source/sink pairs
  proved flow-free context-insensitively, 73.7% context-sensitively, and the incidental
  result that the more precise analysis was also the faster one.
- `shotgun-parsers.md`, "A quantitative handle: tainted path length," already covers
  static taint analysis and how to read a taint tool's output.
- `sql-idioms.md` and `shell-idioms.md` cover the injection properties the deck names as
  free specifications.
- `parser-combinators.md` and `reporting.md` cover the scoping of verification claims;
  seL4 is named nowhere in the tree and is the only number here worth borrowing.

**Verdict: does not clear the bar.** Nothing in this talk changes a question an auditor
asks, a thing to grep for, a measurement to take, or a recommendation to make. The seL4
cost figure is the sole citable fragment, and it is a secondary citation available from
its own source.
