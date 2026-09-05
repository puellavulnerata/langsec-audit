# yang-object-encapsulation-2023

## What it is

Yudi Yang, Weijie Huang, Kelly Kaoudis and Nathan Dautenhahn, LangSec 2023, "Whole-Program
Privilege and Compartmentalization Analysis with the Object-Encapsulation Model". A
35-slide deck (29 slides plus appendix) with no accompanying paper in the corpus. The
problem is retrofitting compartmentalization onto systems not built for it: a policy over
~200 modules gives ~40,000 pairwise relationships, so hand-drawing boundaries does not
scale. The approach has three parts — a **Program Capability Graph** whose nodes are code
and data objects and whose edges are read/write/execute relations recovered by static or
dynamic analysis; an **Object-Encapsulation Model** that assigns every object and every
function to a compartment using an existing lexical scope, in practice the C source file,
as the compartment label; and a **separability analysis** that measures what such a
partition would buy. The measurements are the content: eleven C programs and libraries,
four of them JSON parsers, plus the Linux kernel. There is no enforcement mechanism, no
transformation tool, and no exploit case study.

## Claims and figures

- **External Access Ratio** (slide 18): 75% of objects in the Linux kernel are only ever
  accessible to the file that allocated them. Slide 28 restates the headline as "50%
  private, 75% for linux".
- **Per-system reducibility** (slide 19), column "% Reducible" over files / C lines:
  libxml2 48.12% (43 files, 215,796 CLOC), jansson 70.88% (14 / 7,529), libroxml 74.24%
  (12 / 7,205), libexpat 76.79% (8 / 25,452), facil.io 78.28% (30 / 22,602), json-c 82.97%
  (14 / 8,501), Nginx 52.60% (129 / 138,467), CPython 59.53% (262 / 530,504), MuPDF 67.62%
  (542 / 860,824), PHP 69.82% (479 / 1,162,182), gimp 99.29% (1,103 / 894,939).
- **PS-From Ratio, four JSON libraries** (slide 21). Percentages are of each library's
  total object count, split into objects reachable from the parser, objects external to
  it, and objects inaccessible from it:
  - json-c: parser data 67 (7.70%), parser code 16 (1.84%); inaccessible data 580
    (66.67%), inaccessible code 180 (20.69%). The parser reaches under 10% of the library.
  - jansson: parser data 138 (13.5%), parser code 32 (3.14%); inaccessible data 650
    (63.79%), inaccessible code 159 (15.60%).
  - facil.io: parser data 3,284 (73.63%), parser code 1,078 (24.17%); inaccessible data 53
    (1.19%), inaccessible code 0. The parser reaches essentially the whole library.
  - cJSON: parser data 325 (74.37%), parser code 112 (25.63%); external and inaccessible
    both exactly zero in every column. Nothing in cJSON is out of the parser's reach.
- **Exposure Reduction Metric** (slide 25), counting how many of a system's functions can
  reach each system interface. Parsers reach almost none of the dangerous ones. libexpat:
  0/16 functions reach `system`, `fork`, `exec*` or `popen`; 1/16 reach `open*`; 1/16
  reach `read*`. libroxml 0/40 for all four of `system`/`fork`/`exec*`/`popen`; 2/40 reach
  `open*`. jansson 0/37 for all four; 3/37 reach `open*`. json-c 0/56 for all four; 2/56
  `open*`. libxml2 0/141 for all four; 3/141 `open*`. Larger systems are barely worse in
  absolute terms: MuPDF 1/613 reaches `system`, 8/613 reach `open*`; CPython 1/600 reaches
  `system`, 1/600 `fork`, 1/600 `exec*`; PHP 4/1056 reach `popen`, 16/1056 reach `open*`;
  Nginx 2/260 `fork`, 1/260 `exec*`, 10/260 `open*`; gimp 1/4086 `fork`, 1/4086 `exec*`.
- Two further metrics are named and shown only as unlabelled figures: an **Access Distance
  Metric** (slide 24) and a threat-labelling scheme tagging objects sensitive or
  suspicious and measuring exposure of a CVE site to `execve` (slide 23).
- The separability scorecard (slide 16) reports privilege reduction and security
  improvement as done, "Compatibility reduced: 100%", and transformation effort and
  enforcement cost as ongoing work.
- Analysis cost (slide 35): graph generation takes 0.8s for jansson, json-c and libroxml,
  8.3s for facil.io, 2m59s for libxml2, 6m4s for Nginx, 1h59m for CPython, 1h1m for MuPDF,
  3h1m for PHP.
- Slide 28 records one qualitative finding: "privilege locality arises in both good and
  bad cases", i.e. high locality is not by itself evidence of good design.

## Generalizes

The measurement transfers even though the model does not. Two questions can be asked of
any parser in any language, and both have answers that are numbers:

**How much of the process is reachable from the parser?** The JSON table makes the point
that this is a property of the library rather than of the format: four parsers for one
format, and the parser's reach ranges from under 10% of the library's objects (json-c) to
100% (cJSON). Where the number is high there is nothing to compartmentalize and no way to
scope a fix to the parser; where it is low, isolation and post-incident containment
arguments are available. That is a decision input when choosing a library, and it is
independent of any of the deck's apparatus — a call graph and a reachability query answer
it.

**Which syscalls are reachable from the parser?** The exposure table is the empirical
backing for a recommendation the skill already makes on other grounds. Across five parsing
libraries, no function that can reach `system`, `fork`, `exec*` or `popen` exists at all,
and the file-descriptor syscalls are reachable from a handful of functions out of dozens.
A parser that in fact needs one or two syscalls but runs with the full set is over-
privileged by measurement, not by assertion, and the seccomp policy that follows can be
written from the measured set rather than guessed.

The subordinate observation is that existing lexical scope is a usable compartment label.
Whatever is wrong with file-level boundaries, they are already in the source, they cost
nothing to recover, and 48–99% of objects across eleven programs never cross them. An
auditor recommending privilege separation can point at a boundary that exists rather than
asking for one to be designed.

## Specific

The Object-Encapsulation Model, the Program Capability Graph and the two named-but-unshown
metrics are the deck's own machinery, evaluated on C and LLVM IR — the appendix read/write
classification is a table of LLVM instructions. Nothing is offered for managed languages,
for anything without file-scope encapsulation, or for cross-process systems. The
Linux-kernel 75% figure is a headline for the model and carries no parser consequence.

Nothing in the deck concerns input languages, grammars, recognizers or formats. The four
JSON libraries appear as C programs of convenient size, not as parsers: no input is
parsed, no differential is found, and the deck never asks what any of them accepts.

## Audit actions

- When recommending that a parser be isolated, **measure the syscalls reachable from it**
  and put the number in the recommendation. Yang et al.'s eleven-system table says the
  expected answer is a handful of file-descriptor calls and zero process-creation calls,
  so a parser holding more than that is over-privileged against a published baseline
  rather than against intuition.
- When recommending that a fix be scoped to the parser, or that a compromised parser be
  contained, **first check whether the parser's reachable-object set is smaller than the
  program**. cJSON's zero inaccessible objects is the case where the recommendation is
  empty: there is no boundary to draw, and the honest finding is that the library admits
  no containment and a different one is needed.
- Where a library choice is still open, the parser's reach into the rest of the library is
  a comparable number across candidates for the same format, and it varies by an order of
  magnitude.
- In Step 6, the set of objects reachable from the parser is an upper bound on the weird
  machine's reach, and it is the concrete form of the report template's **Bound** line. A
  machine confined to 9.5% of a library's objects and no process-creation syscall is worth
  reporting differently from one with the whole address space.
- Global variables ranked by external read/write count (appendix slide 31, for Nginx) are
  a cheap proxy: the objects most written from outside their defining file are where a
  parser bug propagates furthest.

## Rules

Rule 1, with a caveat about the word. The skill's Rule 1 is about *computational* power —
grammar class and recognizer strength — while this deck's "code as privilege" is
access-control power over objects and syscalls. They are different axes and the deck makes
no claim about the first. The connection worth drawing is downstream: reachable objects
and reachable syscalls bound what a weird machine built from a parser bug can do, so the
measurement belongs to Step 6 and to the containment half of a recommendation, not to the
classification in Step 2.

## Limits

- A 2023 work-in-progress deck. Transformation effort and enforcement cost are both listed
  as ongoing; nothing here has been enforced on a running system, so the security benefit
  is projected from a static partition and never observed.
- The metrics measure *accessibility* under static analysis, not exploitability. An object
  counted as inaccessible from the parser is inaccessible along the analysed edges;
  soundness, precision, indirect-call resolution and the treatment of function pointers
  are not discussed anywhere in the deck.
- No exploit, no CVE reproduction, no before-and-after. The threat-labelling slide shows a
  CVE reaching `execve` as a diagram with no case study behind it.
- The syscall exposure table counts functions that can reach an interface, not calls made
  on any real input. It supports "the parser does not need `exec`", not "this seccomp
  policy is complete" — a policy derived this way still has to be tested against real
  workloads, and the deck offers no method for that.
- "Compatibility reduced: 100%" appears on the scorecard slide with no explanation; the
  deck gives no compatibility measurement, so the figure should not be repeated.
- Compartment labels come from file scope. The deck says "any label will do" but evaluates
  only this one, and the reducibility percentages are therefore percentages relative to
  boundaries the developers happened to draw, not to any security-motivated partition. The
  deck's own "privilege locality arises in both good and bad cases" is the admission that
  a high score does not mean the boundaries are the right ones.
- Eleven C programs, four of them JSON parsers of similar size, all open-source. No
  proprietary code, no non-C language, no comparison against hand-designed compartments.
- The analysis is not cheap on large targets: three hours for PHP, two for CPython. That
  is fine for a one-off audit and rules out per-commit use.

## Existing coverage

- `filters-and-detectors.md` already treats missing isolation as a finding and specifies
  the shape — "one process per artifact, sandboxed with namespaces and syscall filtering,
  memory and CPU bounded, no network, no persistence between artifacts". This deck
  supplies measured syscall reach for eleven systems, which is the number that
  recommendation currently lacks; the file has no reachability measurement of any kind.
- `parser-combinators.md` carries the two adjacent claims: ELFbac enforcing the recognizer
  boundary with intra-process memory isolation, so "only the parser may read the input
  buffer, only the main loop may call the OS"; nom-style parsers being restrictable at the
  syscall level because they allocate nothing; and, under honest costs, "a safe parser
  linked into an unsafe host still supplies gadgets" — the reachable-object measurement is
  exactly how one would put a number on that last sentence, and the file states it without
  one. It also carries the Rusticata scope-the-fix-to-the-parser argument, which the cJSON
  row shows is not always available.
- `weird-machines.md` requires a **Bound** line in the report — "how many steps the
  machine can execute, and whether anything limits it" — and says nothing about spatial
  reach. The reachable-object set is the spatial half of that bound.
- No file in `references/` mentions compartmentalization, privilege separation, capability
  graphs, or comparative measurement of parser libraries. `json-format.md` treats the
  format and the well-known implementation divergences, not the implementations' internal
  structure; the named libraries appear nowhere except `lua-idioms.md`'s notes on
  `lua-cjson`, which is unrelated.

**Verdict: clears the bar narrowly, for the two measurements and not for the model.** The
syscall exposure table turns "sandbox the parser" from advice into a claim with a
baseline, and the JSON reachability comparison turns "scope the fix to the parser" into
something an auditor can check before recommending it. The Object-Encapsulation Model, the
capability graph and the reducibility percentages should not be cited: they measure a
partition nobody has enforced, under a static analysis whose soundness the deck does not
characterize.
