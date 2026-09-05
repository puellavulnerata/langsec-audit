# wang-retrofit-kernels-2022

## What it is

Wayne Wang and Peter C. Johnson (Middlebury College), a research report surveying nine
kernel protocol implementations to find out how much hand-written kernel code a generated
parser could replace and what else that generated code would have to do. The nine are IP
version 4, USB 3.0 (xHCI), and SCSI, in each of FreeBSD 13.0-RELEASE, illumos (revision
37fc8a1 of 4 June 2021) and Linux 5.12.9. Method (Section II): fix an ingress point and an
egress point for each protocol, trace execution by hand along the path between them, and
annotate every line of code on that path with one of nine purposes. Descend into a called
function if it lies on the main path or touches the transmitted data; otherwise count the
call as one line. Follow the common case at every branch. Include checks for malformation
but do not trace into the code that runs when malformation is found. The outputs are three
tables of line counts and percentages, three tables of multiplexing decision points, and
colorized diagrams of each traced path. It is a preliminary survey: no parser is
generated, nothing is integrated, nothing is measured for performance, and no
vulnerability is reported. The stated follow-on work is a "universal shim" API letting one
generated parser drop into several kernels.

## Claims and figures

- Ingress and egress points (Table I). IP: hand-off from the link layer to hand-off to the
  transport layer. USB: bus-controller interrupt handler to hand-off to the
  device-specific driver. SCSI: HBA-controller interrupt handler to hand-off to the
  filesystem or block I/O layer. The SCSI HBA drivers examined were `siis` (FreeBSD),
  `pmcs` (illumos) and `aic79xx` (Linux); the device driver in each case was the disk
  driver (`da`, `sd`, `sd`).
- The nine categories (Table III), listed in the priority order used to resolve a line
  that falls into more than one: **parsing** ("turning raw bits into named and typed
  values", explicitly including validation of the transmitted data and endianness
  conversion), **multiplexing** ("control-flow decision based on contents of transmitted
  data"), **state management** ("getting/setting values external to packet"), memory
  management, hardware manipulation, synchronization, queueing, diagnostic, assertion.
- Parsing as a percentage of the annotated path (Table V). IP: FreeBSD 85.1%, illumos
  70.8%, Linux 92.5%. USB: 23.1% / 31.7% / 17.7%. SCSI: 23.6% / 17.0% / 22.5%.
- The paths are short (Table IV). Total annotated lines: IP 316 / 216 / 228; USB 221 / 101
  / 124; SCSI 72 / 106 / 120. Functions descended into (Table VI): IP 2 / 9 / 11; USB 13 /
  9 / 9; SCSI 6 / 9 / 14. FreeBSD's IP path is 316 lines across two functions.
- The majority of the IP parsing is handling of IP options (Section III-A), which the
  authors connect to their reputation as a source of vulnerabilities and to the existence
  of an RFC devoted to filtering them.
- Conclusion (Section IV): generated parsers could replace "upwards of 90% by line count
  in IP, 30% in USB, and 24% in SCSI." Section III-A phrases the IP figure as "upwards of
  85%." So the amount of replaceable code "depends upon the particular protocol in
  question."
- Consistency of the parsing fraction across kernels for a given protocol "corroborates
  the intuition that driver code complexity is more due to the complexity of the
  underlying protocol rather than the kernel enclosing it" (Section III-A).
- Multiplexing, IP (Table VII). All three dispatch on the IP header's protocol field —
  FreeBSD and Linux through jump tables enumerating every protocol that can be
  encapsulated, illumos through a `switch`. illumos alone multiplexes early on the *class*
  of the destination (local, loopback, multicast, broadcast, forwarding) via a callback;
  the authors find no equivalent decision point inside FreeBSD's or Linux's IP code and
  hypothesise it happens in Netgraph and NetFilter respectively.
- Multiplexing, USB (Table VIII). All three `switch` on the xHCI event type at the start
  and end with a callback into the device driver. illumos and Linux additionally multiplex
  on endpoint type — illumos with a `switch`, Linux with `if`/`else`, which the authors
  put down to there being only three cases. FreeBSD uses two callbacks, both installed
  when the transfer is initialized and invoked at different points, which the authors
  attribute to FreeBSD's multithreading model.
- Multiplexing, SCSI (Table IX). Callbacks throughout. Linux's request structure carries
  the function pointer the SCSI layer calls to deliver the result; FreeBSD and illumos
  instead call `biodone` in the storage layer with the request as the only argument,
  demultiplexing outside the SCSI layer.
- The general observation about function pointers (Section III-B): they "were usually used
  to process a response to a previously-sent request, and the target of the function
  pointer was set when the request was originally issued."
- IP does effectively no synchronization in any of the three: "packets are handled in a
  single-threaded execution environment." USB and SCSI are multithreaded in all three,
  with queues, mutexes and condition variables. xHCI's DMA ring buffer shared between OS
  and controller is counted as queueing rather than synchronization.
- Assertions are 26.4% of illumos's SCSI path and 8.9% of its USB path, and are 0.0% in
  FreeBSD's and Linux's USB and SCSI paths.
- From the diagrams (Section III-C): all three IP implementations do most of their state
  management at the beginning, and their parsing is "fairly self-contained," which is why
  the conclusion says a generated parser could be dropped in. In all three USB
  implementations the parsing operations are "sprinkled throughout; this could be evidence
  of shotgun parsers," citing Momot et al. SCSI shows the most variation across the three
  kernels.
- Two open questions posed in the conclusion. First, whether some protocols need
  hand-written components "likely due to undecidability of the underlying input language."
  Second, and more consequential for an audit: what the extent of parsing is. Checksum
  validity and length-field-versus-datagram-length are certainly parsing; "does it extend
  to questions that depend on other state (e.g., 'does the destination address of this
  packet match the address of a local interface?')". The state-management category is
  defined by exactly this distinction (Section II-C): the value comes from the packet but
  its correctness "depends on the state of the particular system and not the definition of
  the protocol."

## Generalizes

**A composition measurement of the input path, complementary to tainted path length.** The
corpus already has a distance measure — how far untrusted data travels before recognition
completes. Wang and Johnson supply a second axis: of the code on the path from first byte
to hand-off, what fraction is recognition and what fraction is other work interleaved with
it. The method transfers unchanged to userland: fix the entry and the hand-off, walk the
path, label each line, report the composition. Their numbers give a first baseline for
what the two shapes look like — a self-contained recognizer scores 70–93% recognition
(their IP rows) and an input path with no recognizer boundary scores 18–32% (their USB
rows).

**The distribution of the parsing lines matters more than the fraction.** Their own
diagnosis of the USB stacks comes from the picture, not the table: parsing operations
sprinkled the length of the path. That is the shotgun-parser signature stated as a
measurement, and it distinguishes their USB paths from their IP paths even though both do
parsing of the same kind. An audit that reports "40% of this function is validation" has
said much less than one that reports where in the path those lines fall.

**The multiplexing inventory is an audit artifact in its own right.** For every point
where control flow branches on a value taken from the input, record three things: the
field, the construct, and the position in the sequence. Wang and Johnson's Tables VII–IX
are that inventory for one protocol across three implementations, and reading down a
column is reading a differential candidate: illumos decides destination class before the
protocol field where the other two apparently do not decide it in this layer at all, and
Linux collapses a three-way `switch` into an `if`/`else`. Two implementations of one
protocol that branch on different fields, or on the same field at different points,
disagree about the order in which the message is interpreted.

**A branch target registered before the message arrives and invoked after it is session
state in disguise.** Their finding that function pointers are set when a request is issued
and called when the response is processed means the dispatch decision was made by earlier
input and consulted by later input, separated in time and in code. That is
`session-languages.md`'s dispatch-table-reinstalled-per-phase in callback form, and it
raises the same input-enabledness question: what happens when a response arrives that no
request registered a handler for, when two responses arrive against one registration, or
when a registration is torn down between.

**A validity question that consults external state cannot be answered by any recognizer
over the message language, and identifying which questions those are is part of drawing
the boundary.** This is Wang and Johnson's own open question and it is the most useful
thing in the paper. "Is this checksum right?" and "does the length field match the
datagram length?" are decidable from the message alone; "is this destination address one
of mine?" is not, and no better message grammar will make it so. It belongs to the
session, to the system, or to a later stage with its own contract. The consequence for a
report: measure the two kinds separately, because a stack whose input handling is
dominated by the second kind cannot be repaired by a better message recognizer, and saying
so is more use than recommending one.

**Naming the ingress and the egress point is how the audit's boundary gets fixed.**
SKILL.md already asks for the entry point and for the layer stack; Table I is that done
concretely, and the discipline of naming the hand-off *out* as well as the hand-off *in*
is what makes the composition measurement well defined at all.

**Where the same protocol is implemented more than once, the layer at which a decision is
taken is itself comparable.** The authors' hypothesis that FreeBSD and Linux make the
destination-class decision in Netgraph and NetFilter, where illumos makes it in the IP
code, is unverified, but the shape is general: a check that lives in the protocol
implementation in one system and in a configurable filtering framework in another is a
check that can be disabled by configuration in the second.

## Specific

- All the numbers are about these nine modules at these versions, on this one traced path
  each.
- The kernel-specific observations: FreeBSD's parsimony with allocation across all three
  protocols, illumos's fondness for assertions, FreeBSD's IP path spanning only two
  functions, and FreeBSD's greater line counts being partly formatting (the diagrams show
  many short lines).
- The USB hardware-interaction figures being high in all three because xHCI requires state
  to be synchronized between OS and controller.
- The CAM / SCSA / three-layer comparison, the judgement that Linux's middle SCSI layer
  "is just glue," and the inference that `siis` was written for FreeBSD while `pmcs` and
  `aic79xx` were written to be OS-agnostic.
- The high IP figure is a fact about IP options specifically, not about network protocols.

## Audit actions

- On any input path, annotate the code between entry point and hand-off with its purpose
  and report both the recognition fraction and its distribution along the path. A low
  fraction spread the length of the path is the shotgun-parser signature; a high fraction
  concentrated at the front is a recognizer that can be replaced as a unit.
- Enumerate every branch taken on input content: the field, the construct, and its
  position in the sequence. Compare that inventory across implementations, across roles,
  and across versions; each difference is a Step 5 candidate.
- For every callback or function pointer registered before a message arrives and invoked
  after, ask what input chose the target, when, and what happens to a message no
  registration covers.
- Separate the validity checks answerable from the message alone from those requiring
  system state, and say which recognizer owns each. Report the second set as belonging to
  the session or the system rather than treating their scatter as a parsing defect.
- Fix and state the egress point, not only the entry point. Without it "the parser" has no
  defined extent and the audit's coverage claim is unfalsifiable.
- Do not audit only the common case. This study deliberately did not, and it therefore
  says nothing about the paths Step 6 cares about.

## Rules

Rule 2 throughout: the whole measurement is about where recognition sits relative to
processing on the input path, and the recognition-versus-external-state question is Rule
2's boundary asked precisely. Rule 3 for the multiplexing inventory — three
implementations of one protocol dispatching on different fields at different points. Rule
1 only at the edge, in the authors' unexplored question about protocols whose input
language is undecidable.

## Limits

- Manual annotation of one traced path per module. No tool, no released data set, no
  inter-rater agreement, no repetition.
- **The traces follow the common case at every branch** — successful command completions
  in xHCI and SCSI, the non-IPsec path in IP — and, explicitly, "we included checks for
  data malformation, but did not trace into the code that runs in the case of malformation
  being found." The study therefore measures the happy path and says nothing about error
  handling, recovery or resynchronization, which is where `weird-machines.md` says the
  entrances are.
- Line counts are the unit. A statement spanning several lines is annotated several times
  on purpose; a called function not descended into counts as one line. The authors
  themselves read FreeBSD's larger totals as formatting rather than complexity.
- The authors flag their own state-management figures as "a bit deceiving": state
  management inside functions they did not enter is invisible, and inline state management
  is counted even where it does not touch the transmitted data.
- The parsing figures include invocations of NetFilter and pf, marked as parsing without
  descending into them, so the replaceable-code percentages assume a generated parser
  takes over user-configurable filtering as well.
- One HBA driver and one device driver per kernel for SCSI, one transfer type (bulk) for
  USB, IPv4 only. TCP was deliberately excluded as being more session language than
  message format.
- No security claim of any kind. No vulnerability found, no CVE analysed, no correlation
  between the parsing fraction and defect history. The "could be evidence of shotgun
  parsers" remark about USB is one sentence read off a picture.
- Nothing was generated, integrated or benchmarked. The universal shim is future work, and
  the feasibility question in the title is answered only for line counts.

## Existing coverage

- `shotgun-parsers.md`, "A quantitative handle: tainted path length," is the existing
  measurement and is a different axis from this one; the two are complementary and the
  distinction is worth stating if both are used. Its "Enormous input-handling functions"
  smell names OpenBSD's `ip6_input` as a layer doing syntax and semantics at once, which
  is the same object Wang and Johnson counted, and its "Special cases are the diagnostic"
  heuristic is the qualitative version of their categorisation.
- `session-languages.md` has the dispatch table reinstalled per phase (OpenSSH's
  `dispatch_fn *dispatch[255]`), which is the same structure as a callback installed at
  request time; nothing there currently treats the request/response callback as a
  session-state carrier.
- `weird-machines.md` lists dispatch tables and "callback or plugin selection driven by a
  value from the stream" among the ingredients.
- `differentials.md`, "Where a second parser hides" and "Finding them in a specific
  codebase," covers second parsers and quick-check routing; nothing there frames a
  cross-implementation multiplexing inventory as an artifact to produce.
- SKILL.md Step 1 already asks for the entry point, the layer stack and inherited
  assumptions; the ingress/egress table is that discipline applied and is worth citing as
  the worked form.
- `parser-combinators.md`, "Recommending a rewrite," carries the scope-the-fix argument
  and the honest costs. It has no number for how much code a generated recognizer would
  actually displace; these figures are that number, with the caution that it is
  protocol-dependent and that USB and SCSI would require the generated code to do more
  than parse.
- `format-design.md`, "Authentication is not recognition," already carries "layers of
  abstraction become boundaries of competence," which is the assumption this survey traces
  across three kernels without testing.
- Grepping `references/` for kernel, driver, interrupt and DMA finds only incidental
  mentions. Nothing in the tree treats kernel protocol stacks as an audit target.
