# mcgeer-sdi-specs-2016

## What it is

Rick McGeer's position paper arguing that software-defined infrastructure should be
described in a declarative language whose computational model is no stronger than its
domain requires, so that the description can be verified before it is deployed. The unit
of description is a *slice* — a virtual network of virtual machines, the term inherited
from PlanetLab and GENI. The paper reviews the Chomsky/Turing hierarchy against
verification complexity, adds two rungs below finite-state, recounts how OpenFlow's
separation of control and data planes made network data-plane verification tractable,
argues that configuration-management tools already have latent finite-state semantics, and
proposes unifying the two halves into one slice description framework. There is no
implementation, no experiment, and no language definition; Section 5 is the proposal and
Section 6 is the conclusion.

## Claims and figures

- The verification-complexity table (Table 1, Section 2), which is the paper's
  contribution: Turing complete → undecidable; finite state → NP-complete to
  PSPACE-complete; state-free → NP-complete; logic-free → polynomial. Two rungs are added
  below the classical hierarchy. A **state-free** system's output depends only on its
  inputs and not on internal dynamic state, and is isomorphic to an acyclic graph of logic
  gates. A **logic-free** system's output is independent of its inputs — a graph is the
  example — so only topological properties can be checked, and they can be checked in
  polynomial time.
- The thesis in the paper's own words (Section 2): "weak models make for strong
  verification, and strong models make for weak verification." And the reframing that
  follows: "X is a great language; I can say anything I want in X" should be read as "X is
  a problematic language; I can make any mistake at all in X, and it will be very
  difficult to find."
- Two design principles (Section 2). The computational model should not be stronger than
  the computational model of the underlying physical domain, and should be no stronger
  than the task requires. The paper concedes both are hard in general because they demand
  knowledge of the implementation domain and the programmer's task, and that there is no
  one-size-fits-all language.
- A warning against trusting the bottom rung (Section 2). For years logic-circuit timing
  was verified from topological properties alone; it was later shown that accurate
  validation had to consider functional properties too, which moved the problem from
  polynomial to NP-complete. A check that reasons only about an artifact's shape and not
  about what its values mean can be wrong in a way that costs a complexity class to fix.
- Within finite state, the property being proved decides the cost (Section 2). Computation
  Tree Logic gives a polynomial verification problem; linear temporal logic gives a
  PSPACE-complete one. The common method is the reachable-states fixpoint iteration, and
  the fixpoint's sum-of-products form is bounded by the sizes of the transition relation
  and the initial state set.
- Why joint control-plane/data-plane verification failed (Section 3). The on-switch
  control plane was a Turing-complete collection of programs, so verifying it was
  undecidable; and switches change state asynchronously in response to signals from other
  switches and out-of-band instructions, so the network's global state at any time is
  ill-defined.
- What OpenFlow changed (Section 3). Decoupling control from data plane made the data
  plane verifiable on its own. A rule has the form `(pat, port) → (newHeader,
  outputPorts)`, and all the state used in a forwarding decision is encapsulated in the
  rule set at any moment. One switch's data plane is isomorphic to a logic network; a
  network of them is a cyclic graph of logic circuits, hence a finite-state machine.
  Because a packet gets a finite number of hops, the network unrolls along its
  time-to-live into an acyclic circuit of size nS — n the maximum TTL, S the size of the
  switching network's circuits — which put data-plane verification in NP.
- The limit the paper states about its own success case (Section 3): "only the data plane
  is verified. The control plane remains a Turing-complete artifact which can only be
  validated heuristically." The practice that grew up around this is verifying the rule
  tables *before they are loaded onto the switches*, which amounts to run-time validation
  of the control plane through its output.
- Declarative network specification languages that preserve the state-free model —
  Frenetic, Nettle, FML — are named as the design consequence (Section 3).
- The VM side (Section 4). A VM is Turing-complete so verifying its complete state is
  undecidable; verify its *configuration* instead, comprising which software packages are
  loaded, the state of each daemon (at minimum running or stopped, richer if the developer
  declares it), and the state of network ports, flows and other I/O devices including
  files. Ansible, Chef and Puppet use declarative configuration languages that
  "effectively compactly specify the transition relation of a finite-state machine", with
  state implicit in the description and buried in the automation engine, manageable
  explicitly only through variables. Ansible uses YAML; Puppet and Chef use tool-specific
  languages. Workflow engines (Pegasus, XSede, Kepler) share the implicit finite-state
  semantics.
- The parsing analogy (Section 2). A programming language's syntax is a restricted
  context-free grammar; a parser generator such as YACC or ANTLR can not only generate the
  parser but find ambiguities in the grammar, and the paper's explanation is that "the
  grammar itself is a logic-free system, and thus its validation properties are
  polynomially-solvable."

## Generalizes

- **Verification complexity is a third axis, distinct from parse time and from decidable
  agreement.** The skill already separates the second and third; this adds the first. It
  is the axis that says what a *proof* about a component will cost, and it is the axis a
  project is implicitly betting on whenever it promises to verify something. Placing a
  component on it bounds in advance what "verified" can be worth.
- **There are useful rungs below regular.** A rule table consulted at runtime whose output
  depends only on the current input, with no carried state, is state-free, and that is a
  strictly stronger property than "regular" — it means the whole behaviour can be checked
  exhaustively over inputs rather than over runs. Where an auditor finds a lookup table, a
  match-action list, or a pure decision function on the input path, saying "state-free" is
  more informative than saying "regular", and it is the property a refactor should try to
  preserve.
- **Split the powerful producer from the weak artifact and check the artifact.** The
  durable architectural move here is not "verify the control plane" but "make the thing
  the runtime actually consults a state-free artifact, and validate it before it is
  installed." The Turing-complete generator stays unverifiable and stops mattering,
  because everything that reaches the fast path passed a check. That is Rule 2 applied one
  level up, at the configuration layer rather than the message layer, and it is a
  recommendation shape worth having: it turns "we cannot verify the orchestrator" into "we
  do not need to."
- **Configuration is an input language and belongs in the Step 1 inventory.** Playbooks,
  manifests, rule tables and workflow descriptions cross a trust boundary, are consumed by
  a recognizer, and — as the paper observes — encode a finite-state transition relation
  whose state lives implicitly inside the engine. An accepted language nobody has written
  down is the skill's finding #1, and configuration languages are a large, usually
  unexamined instance of it.
- **A shape-only check is an incomplete check.** The timing-verification history is the
  general warning: a validator that reasons about an artifact's structure while ignoring
  what its values mean will pass things it should not, and closing the gap is not a small
  change.

## Specific

- OpenFlow, the TTL-unrolling bound of size nS, slices, GENI and PlanetLab,
  Frenetic/Nettle/FML, and the named configuration and workflow tools.
- The opening motivation (Section 1) — bandwidth price-performance on a slower doubling
  curve than compute and storage, a ratio grown by a factor of 100 over fifteen years, and
  light travelling eight inches per nanosecond in fibre so a microsecond is about a
  football field — is domain framing for why distributed cloud exists and has no audit
  consequence at all.

## Audit actions

- Where a system has a control plane that computes a table and a data plane that consults
  it, ask whether the table is validated before installation, what property is checked,
  and what happens to a table that fails. This is the one concrete, transferable
  recommendation the paper supports, and it applies well beyond networks — routing tables,
  ACLs, feature-flag snapshots, compiled policy, generated dispatch tables.
- Add configuration and orchestration artifacts to the Step 1 input inventory when they
  are influenced by an untrusted or semi-trusted party, and ask the standard question of
  each: where is the grammar written down, and what rejects a non-conforming one.
- When a project says a component is "verified", ask which rung of the table its model
  sits on and which property was proved. The table is a fast way to bound the claim before
  reading the proof.

## Rules

Rule 1, almost entirely: the paper is an argument that computational power is privilege,
restated in terms of what it costs to check the component afterwards. Rule 2 only
obliquely, through "validate the ruleset before it is loaded", which is recognition before
processing at the configuration layer. Nothing here bears on Rule 3.

## Limits

- A position paper. Nothing is built, nothing is measured, and no slice description
  language is defined. The abstract's "preliminary indications that it makes verification
  of networks of VMs feasible" is not supported anywhere in the body; the VM half is
  described by the author as "implicit and nascent".
- Table 1 is explicitly approximate. The paper says it "neglects degenerate special-case
  classes of easy problems" — two-variable-per-term logic functions, monotone functions —
  and gives finite-state machines a range precisely because the sub-PSPACE cases are
  nontrivial and cover many common instances.
- The complexity classes are worst cases over a class, so the caveat
  `grammar-classification.md` already makes about a class being a worst case and not a
  prediction applies unchanged here.
- The threat model is bugs, not adversaries. The paper never treats an infrastructure
  specification as an attacker-supplied artifact, never asks who may write one, and
  derives no consequence for a system whose configuration language is exposed to a tenant.
  Everything security-relevant here has to be carried over by the reader.
- Its network claims are a summary of other people's results, cited but not reproduced.

## Existing coverage

`references/grammar-classification.md` has the ladder with validity-decidability and
recognizer-equivalence columns, the "a class is a worst case, not a prediction"
qualification, "parse time and decidable agreement are separate axes", and "computational
power is privilege" at line 74 — the verification-complexity axis and the two sub-regular
rungs are the only things here it does not already have. `references/weird-machines.md`
already says a verification claim is a claim about a model and the report should record
which property was proved over which abstraction, which subsumes the paper's caution about
the control plane. Nothing in the tree mentions OpenFlow, SDN, configuration management,
Ansible/Chef/Puppet, or treats configuration as an input language; `grep -rin
"declarative\|infrastructure"` over `references/` returns only Kaitai Struct and the
Arlington PDF model.

**Verdict: mostly below the bar.** Two things survive — the state-free/logic-free rungs as
vocabulary for classifying a recognizer below regular, and "verify the generated table
rather than the generator" as a recommendation shape. Both are one or two sentences in an
existing file. Everything else is either already in `grammar-classification.md` or is
network-infrastructure domain material with no audit consequence.
