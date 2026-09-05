# Weird machines

Read this during Step 6. A weird machine is the computational device that emerges when
untrusted input drives a program into states its design never contemplated. Its
instructions are fragments of the input; its state is whatever the input handler carries
between them. Exploitation is programming it.

The compact statement from the ICS talk: the hypothesis is that Machine A has a hidden
Machine B inside it, and an exploit is proof that Machine B exists. That framing sets the
audit's burden correctly — you are looking for evidence of a machine, and you describe
the machine rather than the individual crash.

Distinguish it from **reprogramming**, which is using a system's intended functionality
in unintended ways. That is a real problem and a different one. A weird machine is
functionality nobody built, assembled out of states the designers never enumerated.
Dullien's account is the one to keep in mind: the set of weird states explodes in the
presence of bugs, and in the presence of the transitions between those states that
crafted input can drive.

The searchable signature of that in a codebase is a programmer believing a constraint on
input-derived data holds when it doesn't, and coding to that belief — which creates
implicit data flows and unexpected control flows that were never in anyone's design.
Those flows *are* the weird machine's wiring.

The audit question is not "can this crash" but **"what can an attacker compute here."**
When the answer is anything more than "accept or reject," report the emergent machine
itself, because patching one of its instructions leaves the machine.

The recognizer is the system's defense against being programmed by crafted input. That is
the connection to Rule 2, and it is why the mitigations at the end of this file are
mostly restatements of it.

## The three ingredients

Accidental programmability needs the same things any interpreter needs. Check for each
separately; a format with all three has made its input a program and its handler an
interpreter, whether or not anyone intended that.

- **Memory** — state that persists between input elements. A cursor, an accumulator, a
  table that later elements index into, a partially constructed object, an allocation
  pool, a dictionary of previously seen names, a decompression window.
- **Sequencing** — the ability to supply an arbitrary number of elements, each of which
  mutates that state. Any repeated or nested structure supplies this.
- **Branching** — input-controlled conditional behavior. A tag that selects a handler, a
  flag that enables a section, a length that decides whether a loop body runs.

Two of the three is usually enough to be worth reporting. All three, plus unbounded
iteration, and the emergent machine is Turing-complete and the question "is this input
valid" is not merely undecidable in theory but undecidable in a way an attacker will
exploit in practice.

## Substitution is computation

Easy to miss because it looks like text handling rather than execution. Any substitution
step is computation, and it becomes a loop the moment some component performs it
repeatedly on your behalf. Two constructions worth carrying as templates:

- The Reddit comment bomb: an escaping scheme ran certain characters through MD5 after
  escaping them once and undid it at the end, and the markdown dialect allowed declaring
  a variable to be inflated later. Combined, a comment could inject through the escaping
  round-trip and post further comments as the reader — an escaping mechanism as the
  instruction set.
- Heiderich's CSS-only password extraction: no JavaScript at all. The browser's password
  manager supplied the loop, SVG elements supplied the conditional, and the two together
  are enough machine to exfiltrate a secret.

So when auditing, ask which component will happily repeat an operation on attacker-shaped
data, and what in the surrounding format supplies a conditional. Loop plus branch plus
any persistent state is the whole ingredient list, and none of the three has to look like
code.

## The Interpreter pattern in your protocol

A field naming a type together with a field naming a variation, jointly selecting how the
rest of the input is read, is the Interpreter pattern embedded in a wire format. DNP3's
object group and object variation are the standard example. Whenever the audit finds this
shape — TLV with a type registry, ASN.1 `ANY`, tagged unions, protobuf `Any`, extension
dispatch tables — say plainly that the format contains an interpreter, and then determine
what its instruction set can reach.

## Where the machine hides: metadata

Payload data is inert. The structure describing the payload is what gets interpreted,
and that is where the machines are. Historically productive places:

- Relocation and symbol tables, and the dynamic linker that walks them.
- Exception-handling and unwinding metadata. DWARF's unwinding format carries a bytecode
  run by a virtual machine mapped into the process, executed by the runtime on the error
  path, and — in Bratus and colleagues' phrasing, reporting Oakley and Bratus's result —
  for all practical purposes Turing-complete.
- Cross-reference tables and object graphs: PDF's xref and object streams, where offsets
  make the document a graph rather than a tree, and where the tables can be rebuilt by an
  undefined recovery procedure entered on malformed input (`trust-chains.md`).
- Archive directories: ZIP's central directory versus local headers, tar extended
  headers.
- Font programs: TrueType and OpenType hinting bytecode is a genuine VM.
- Hardware-adjacent structures interpreted by the machine itself. The x86 MMU is the
  worked case: its configuration tables are rich enough to program any Turing-complete
  computation, with no bugs involved and no instructions executed — the logic was designed
  for a specific purpose and validated for it, and does far more than intended.

The common feature is an offset, index, or pointer field. See the corresponding red flag
in `grammar-classification.md`: once a field names a position, the input is a graph and
the handler traversing it is a machine.

**Allocation sequences.** Vanegue's heap-model work is the reminder that the allocator is
part of the machine. An input that controls the *size*, *count*, *order* and *lifetime* of
allocations is supplying a four-dimensional instruction set to a component nobody audits
as a recognizer, and the resulting layout is state carried between input elements in the
exact sense this file's first ingredient means. That is the dividend Rule 2 pays beyond
arithmetic correctness: a parser that fully recognizes before allocating denies the
attacker the sequence, not merely the overflow.

## Where the machine hides: accidental interpreters

Distinct from metadata, and easier to find with grep:

- Format strings taken from input.
- Regular expressions compiled from input, and template or expression languages in
  configuration.
- Query, filter, and ACL mini-languages assembled from input fragments.
- Codecs and virtual machines embedded in media formats.
- Callback or plugin selection driven by a value from the stream.
- Serialization frameworks that reconstruct arbitrary types: `pickle` in Python,
  Boost.Serialization and cereal in C++, anything that dispatches to constructors named
  by the input. The input language here *is* a programming language, and this belongs in
  the report as a structural finding rather than an implementation one.

## Error paths are the entrance

Weird states are usually not reachable on the happy path. They are reached by making
something fail partway:

- A rejected element that leaves the cursor advanced, so the next element is read at an
  attacker-chosen offset.
- A partially initialized structure that the cleanup path frees, or that the caller uses
  because the error code was dropped.
- A parser that resynchronizes after an error instead of terminating, which is precisely
  a mechanism for reaching state N+1 from an invalid state N. Resynchronization is a
  step function for the weird machine.
- Retry and fallback logic, where the fallback path has weaker checks than the primary.

Vanegue's formalisation of what these produce is worth borrowing as a checklist, because
it enumerates the cases people skip. A block interrupted partway yields a *prefix* of its
instructions; entry at the wrong point yields a *suffix*; and predicated or conditionally
executed instructions yield a non-contiguous subsequence, ordered but with gaps. At each
error path, ask which of those three shapes the failure produces and what invariant each
shape leaves half-established.

An input handler that rejects totally and immediately has an emergent machine with one
instruction and no memory. That is the connection back to full recognition before
processing: the rule exists partly to keep the machine's step count at one.

## The output tape closes the loop

Everything above treats the machine as driven by input. It is also *read* by the attacker,
and that is what makes it programmable rather than merely triggerable. Vanegue's sketch —
he leaves its semantics out of scope — makes the structure explicit: a weird machine is a
pair of transducers playing a game, in which the attacker's output tape is the program's
input tape and the program's output tape is the attacker's input tape. The attacker moves
first, and every move after that can depend on what came back.

The consequence for an audit is that **attacker knowledge is a store separate from program
state**, and anything that grows it is an instruction. An error message that distinguishes
two failure modes, a length echoed back, a timing difference, a partial response, a value
reflected into a log the attacker can read — none of these is memory corruption and all of
them are moves. It is also why an information leak in one message and a corruption in the
next are one finding rather than two: the first supplies the operand for the second. So
ask not only what an attacker can compute but **what the attacker learns from each step**,
since a machine that returns nothing has to be programmed blind while one that answers can
be programmed adaptively.

Where the input is an ongoing interaction this is the same object as
`session-languages.md` seen from the other side. A response matrix — what each state
returns for each message, error responses included — is the attacker's instruction
reference, and it is cheap to build once the input-enabledness matrix from Step 4 exists.

One modelling choice from the same paper transfers to the audit's own bookkeeping: keep
the input, output and stack languages concrete and the heap symbolic, since enumerating
heap configurations is intractable. Be concrete about what crosses the boundary and what
the stack holds; settle for properties rather than states for anything on the heap.

## Composition can supply what no layer supplies

Every ingredient above is looked for inside one component. Boddy and colleagues at
Adventium argue the case that breaks that habit: **correct parsing at every layer, with no
weird state anywhere, still leaves exploitable capability reachable across an abstraction
boundary.** The mechanism is that the concrete layer has transitions the abstract layer's
interface has no name for, so a composition of two correctly-implemented layers exposes
behaviour neither of them exposes alone.

Note what this is not. Nothing here is a weird machine in this file's sense — by
hypothesis there are no unintended states anywhere, and the states being combined are ones
each layer was designed to have. Reserve *emergent* for capability arising from unintended
states inside a component, and say **compositional** for capability arising from intended
states in unintended combination. The distinction is not bookkeeping: it changes the fix.
A weird machine is closed by taking power away from the input language; a compositional
exposure is closed at the interface, by giving the abstract layer a name for the
transitions the concrete one can make.

Their concrete work is CPU microarchitecture, and they mark the protocol-stack reading as
conjecture rather than result — so cite it for the shape, not for a claim about protocols.
Two things transfer to an ordinary audit:

- **An interpreter or emulator layer is permissively specified by construction.** Its job
  is to accept whatever the layer above emits, so it is the layer least likely to have a
  written accept-set.
- **A timing race whose winner depends on input-derived data supplies input-controlled
  branching with no tag anywhere in the input.** The branching ingredient in this file's
  three-part test is a tag, a flag or a length; this is a fourth spelling and it is
  invisible to every grep for the first three.

This is a calibration in both directions. It stops an audit concluding that layer-local
correctness closes Step 6 — and it stops the opposite over-reach, because a compositional
exposure is not a weird machine by default. To claim one *arises from* the composition,
the three ingredients have to be demonstrated at the composed level rather than inherited
from the fact that two layers meet.

## Not everything unexpected is a weird machine

The file's own calibration section warns against reaching, and this ingest supplies a
sharp instance worth naming because it is the most common false positive in this area.

**An injection is not a weird machine.** The argument is Alata and Gimenez's: an injection
puts the *intended* interpreter to work on a longer sentence of the language it already
accepts. There is no emergent instruction set, no state carried between elements that the
designer did not carry, and no computation the component was not already able to perform.
Calling it a weird machine costs the report exactly the credibility this file's
calibration section is trying to protect. `unparsing.md` treats injection under Rule 3,
where it belongs.

The distinction is not a technicality. It changes the recommendation: a weird machine is
removed by taking power away from the input language, an injection by narrowing the
interface between two components.

Two things are therefore not weird machines, for two different reasons, and naming each
correctly is what keeps Step 6 credible: an **injection** puts the intended interpreter to
work on a longer sentence of the language it already accepts, and a **compositional
exposure** combines states each layer was designed to have. Neither involves a state the
design never contemplated, which is the thing this file is about.

## Verification is not immunity

A proof does not close this category, and saying why is often the most useful thing a
report can do when the answer to "have you considered parser bugs" is "the parser is
verified."

A verification framework proves that stated invariants hold at stated program points. It
does not establish that the program did nothing else. Vanegue's name for the gap is the
**program proof aliasing** problem: given a proof for a program, there generally exists a
different program satisfying the same proof, and the two are indistinguishable to the
verifier. A system without that property would have to admit exactly one program per proof
— a full Curry–Howard correspondence for machine code — which would forbid even harmless
optimisation. Every practical system therefore verifies an equivalence class, and **the
equivalence class is the room the weird machine lives in**.

That is the same shape as Rule 3, one level down. A specification defines an equivalence
class of implementations and a parser differential is a disagreement inside it; a proof
defines an equivalence class of programs and unspecified computation is what varies inside
that one.

Three places the gap opens, worth asking about by name:

- **The memory model forgot something.** CompCert's model is byte-level and tracks integer
  sign, which is enough to catch a partial pointer overwrite — and it carries no bit-field
  algebra, so a 31-bit field cast to and from a 32-bit integer is not something the model
  describes. Ask what the model does not represent, because that is where computation is
  invisible rather than forbidden.
- **The logic does not count resources.** Neither first-order predicate logic nor
  higher-order logic tracks how many times a hypothesis is used or in what order: a
  record's two components can be proved in either order, and hypotheses may go unused or
  be reused freely. A proof can therefore be satisfied by a program that computes more
  than the proof accounts for. Linear and affine logics exist for exactly this, and
  Vanegue records that no complete theory or implementation of *linear proof-carrying
  code* had been established when he wrote in 2014. The auditable version of the question
  is small and concrete — **a check performed once and its result reused is not the same
  claim as the check performed at each use** — so find where a validated result is cached
  and what can change underneath it.
- **The policy permits code and data to mix.** Self-modifying code, a writable-executable
  region, a template compiled at runtime. Where a verified system allows this, the
  attacker has a code-generation cycle inside a proved program.

None of this argues against verification. It argues that a verification claim is a claim
about a model, that the report should record which property was proved over which
abstraction, and that "verified" narrows Step 6 rather than closing it. The same caution
applies to the termination proofs recommended in `parser-combinators.md`: a proof of
termination is a proof of termination and nothing else.

## What to write in the report

When the audit finds accidental programmability, characterize it rather than listing
symptoms:

- **Instructions**: which input elements cause which state changes.
- **State**: what persists between them, and its size.
- **Primitives**: what an attacker gets — read at a chosen offset, write, allocate,
  free, control transfer, a state transition that skips a check.
- **Bound**: how many steps the machine can execute, and whether anything limits it.
- **Observables**: what the machine returns to the attacker at each step, which decides
  whether it can be programmed adaptively or only blind.

When the machine is real but its reach is unclear, use Vanegue's convergence test. Name
the state the attacker wants — control of a particular register, a read of a specific
secret, an authentication check that returns true are his three examples — and ask whether
the available steps move monotonically toward it, in the sense of a distance to that state
that keeps diminishing. A machine whose steps get closer to that state is one that works;
one that wanders the weird state space without converging is a crash. That distinction
separates "this is exploitable" from "this is a bug," and it is the honest place to stop
when you cannot write the exploit.

Then the structural fix, which is always some subset of: remove the offsets so the input
is a tree again; carry no state between elements inside the recognizer; bound the
iteration count as a documented property of the format; and reject totally at the first
error rather than resynchronizing.

## Calibration

Turing-completeness is not the bar. A machine with a read primitive and a write
primitive is enough to matter, and most useful findings in this category are far below
Turing-complete. Conversely, do not report an emergent machine where the input merely
selects between a fixed set of validated behaviors with no state carried between
elements — that is a switch statement, and calling it a weird machine will cost the
report its credibility on the findings that are real.

Note also an open question worth flagging rather than answering: it is not settled
whether flaws in a *session* language give rise to weird machines in the same way that
message-level flaws do. A protocol state machine driven into an unintended state is at
minimum unintended computation reached by sequencing, but whether that composes into an
exploitation primitive depends on what state the session carries. If the audit finds a
session-level flaw with cross-message state behind it, say what state and leave the
characterization open rather than asserting either way.

One partial answer is worth recording. A weird machine needs no transition the program did
not already have: the formal definition admits the case where the weird control-flow graph
adds no edges at all and differs from the ordinary one only in the order the existing
edges are visited. A session driven through a legal-but-unintended message ordering is
exactly that case, so the mechanism is present at the session level. What stays open is
whether the state carried across messages is rich enough to compose those steps into a
primitive — which is the thing to report, rather than assert.

## Sources

- S. Bratus, M. L. Patterson, A. Shubina. The Bugs We Have to Kill. USENIX ;login: 40(4),
  2015 — the x86 MMU whose configuration tables can be programmed to any Turing-complete
  computation, citing Bangert and colleagues' instruction-less computation, as the case
  where intended hardware logic supplies a machine nobody put there.

- M. Boddy, J. Carciofini, T. Carpenter, A. Mahrer, R. Peroutka, K. Nelson. Work In
  Progress: Discovering Emergent Computation Across Abstraction Boundaries. LangSec / IEEE
  SPW 2021 — correct layers still composing into exploitable computation, the permissively
  specified interpreter layer, and a timing race as a fourth spelling of input-controlled
  branching. Their concrete work is microarchitectural; the protocol-stack reading is
  their conjecture.
- J. Vanegue. Heap Models For Exploit Systems. LangSec / IEEE SPW 2015 (slides) —
  input-controlled allocation sequences as an instruction set over size, count, order and
  lifetime.
- S. Ali, M. E. Locasto, S. Smith. Weird Machines in Package Managers. LangSec / IEEE SPW
  2024 — a Turing-complete automaton built inside RPM package management, as a worked case
  of emergent execution in ordinary infrastructure.
- E. Alata, P.-F. Gimenez. Towards Programming Languages Free of Injection-Based
  Vulnerabilities by Design. LangSec / IEEE SPW 2025 — why an injection is not a weird
  machine, which is a calibration against this file's most common false positive.

- J. Vanegue. The Weird Machines in Proof-Carrying Code. LangSec / IEEE SPW 2014 — the
  prefix / suffix / non-contiguous-subsequence checklist for interrupted blocks, the
  transducer-game sketch that makes the attacker's output tape the program's input tape,
  the distance-to-a-chosen-final-state convergence test with its three example end states,
  the concrete-input-and-stack-symbolic-heap modelling choice, the program proof aliasing
  problem and its Curry-Howard consequence, the CompCert memory-model gap, the
  resource-blindness of first- and higher-order logic, and the definition admitting a
  weird control-flow graph that adds no edges.
- S. Bratus, M. L. Patterson. Shotgun Parsers in the Cross-Hairs. BruCON 2012 — the Reddit
  comment bomb and Heiderich's CSS-only password extraction, as templates for
  substitution as computation.
- D. Highfill, S. Bratus, M. Patterson. Taken Out of Context: Language Theoretic Security
  & Potential Applications for ICS. S4x14, 2013 — Machine A has a hidden Machine B inside
  it, an exploit is proof Machine B exists, and the distinction from reprogramming.
- L. Sassaman, M. L. Patterson, S. Bratus, M. E. Locasto, A. Shubina. Security
  Applications of Formal Language Theory. Dartmouth TR2011-709, 2011 — Dullien's
  observation that the weird state space explodes in the presence of bugs and of the
  transitions between those states.
- S. M. Hallberg, A. Crain, M. L. Patterson, S. Bratus. The State of Hammer: Ready for
  ICS. LangSec / IEEE SPW 2016 — DNP3's object group and variation as the standard
  Interpreter-pattern instance in a wire format.
- S. Bratus, T. Darley, M. Locasto, M. L. Patterson, R. Shapiro, A. Shubina. Beyond
  Planted Bugs in "Trusting Trust": The Input-Processing Frontier. IEEE Security &
  Privacy, January/February 2014 — DWARF unwinding metadata driving execution on the
  error path.
- E. Poll, J. de Ruiter, A. Schubert. Protocol State Machines and Session Languages:
  Specification, Implementation, and Security Flaws. LangSec / IEEE SPW 2015 — the open
  question of whether session-language flaws give rise to weird machines, left open here
  because that work reports never having met one.
