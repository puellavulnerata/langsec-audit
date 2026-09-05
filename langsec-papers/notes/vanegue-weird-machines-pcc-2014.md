# vanegue-weird-machines-pcc-2014

## What it is

Julien Vanegue (Bloomberg L.P., New York), "The Weird Machines in Proof-Carrying Code,"
IEEE Security and Privacy LangSec Workshop 2014, marked an invited paper. Seven pages, no
implementation, no evaluation, no case study. The argument is that a verification
framework proves that stated invariants hold at stated program points and establishes
nothing about what else the program did, so a proof admits an *equivalence class* of
programs rather than one program, and unspecified computation is what varies inside that
class. Vanegue calls the machines that live there weird or **divergent** machines. The
paper works the case against Proof-Carrying Code (Necula) and Foundational PCC (Appel),
then sketches — explicitly without semantics — a formal model of a weird machine as two
transducers playing a game. Structure: I introduction and three concrete gaps in
verification; II the limits of PCC and the proof-aliasing problem; III a formalisation of
divergent control flow, weird computation and divergent execution; IV a proposed
computational model of attacker and program; V conclusion.

## Claims and figures

**PCC does not claim what people assume it claims (Section I, II).** PCC checks invariants
at chosen program points by introducing a virtual `INV` instruction whose parameter is an
assertion that must hold there. It "does not capture whether the program also executed
additional instructions that were not accounted for in the specification." FPCC is more
resilient because its semantic rules carry memory contexts tracking what each typed rule
changed, and because it suggests type-preserving compilers so a source proof survives to
machine code. Neither closes the gap. Vanegue generalises in his own words: "any formal
verification system introducing abstraction in proofs is exposed to weird divergent
machines and other uncaptured computations."

**Three named places the gap opens (Section I).**

- *The memory model forgot something.* The CompCert memory model represents memory at the
  byte level and models the sign of integers, which is enough to catch partial pointer
  overwrites — single bytes of a pointer-typed value cannot be manipulated directly. But
  "no bit field algebra is available besides the one allowing conversion from integer to
  float (double) type such as in the presence of union types in the C language," so "the
  model fails to capture cases where bit field of 31 bits are cast from/to 32 bits
  integers."
- *The logic does not count resources.* PCC uses a subset of first-order predicate logic;
  FPCC uses Church's higher-order logic. "None of these logic take resource into account."
  A record `r : A × B` can be proved by π1 then π2 or π2 then π1 — the order is not fixed
  by the logic — and "there can be unused hypothesis, or hypothesis can be used multiple
  times," which gives an attacker *hypothesis reuse*: extra operations that do not
  invalidate the proof. Linear logic (Girard) and a linear-logical-framework formalisation
  of PCC (Plesko and Pfenning) exist, but as of 2014 "no complete theory or implementation
  of linear proof carrying code has been established."
- *The policy lets code and data mix.* Where a policy permits self-modifying code or
  executable data, the attacker gets "a full cycle of code generation primitives"; Vanegue
  "discourage[s] the allowance of such primitives when real program safety is expected."

**Program proof aliasing (Section II.A).** With the global safety proof written `SP(Π,
Inv, Post) = ∀rk : ⋀_{i∈Inv} Inv_i ⊃ VC_{i+1}`, the limit of PCC is the existence of
another program `∃Π' : SP(Π', Inv, Post)`. Vanegue names this the **program proof
aliasing** (PPA) problem: two programs are proof-aliased when one satisfies the proof if
and only if the other does. The claim is asserted and illustrated, not proved.

**Perfect PCC costs everything (Section II.B).** A PCC with no aliasing would require `∃!p
such that SP(p, Inv, Post)` — one program per proof. Vanegue states this is "equivalent to
the existence of a fully abstract correspondence between low-level programs and their
proofs, in the style of the Curry-Howard isomorphism for imperative machine code," and
that it "does not leave any room for small optimization or other changes that are
otherwise harmless." A weaker form allows proofs equal modulo α-renaming of resources
identified by index, address or offset. Even that forces two observationally equivalent
programs with different control flow to have different proof trees.

**The shapes a partial execution takes (Section III.A).** Over a basic block treated as an
instruction list, projections yield: a **V-prefix** when only a prefix of the block's
instructions execute; a **V-suffix** when execution starts in the middle of a block; and
more generally any subsequence, contiguous or not. Contiguous cases "can arise if an
exception is triggered and not all instructions in the basic block are executed."
Non-contiguous cases arise on "architectures with conditional instructions whose execution
depends on some internal state of the processor such as status flags, content of
translation look-aside buffers, or other state that may or may not be directly accessible
to the program." The sequence obtained by union of projections "is guaranteed to be in
order, but does not have to be contiguous."

**A weird machine needs no new edge (Section III.A).** The weird control-flow graph is
`WCFG = CFG ∪ {⟨V', E'⟩}` with `E' = W → V'`, `W ∈ V(CFG)`, `V' ∉ V(CFG)`. The prose then
states: "a WCFG can also exist if E = E' since any extra state can still be reachable on
the WCFG if the edges are not visited in the same order. Therefore, E' ≥ E even though
most security exploits will imply that E' >> E." The surrounding formalism is internally
inconsistent — the preceding sentence reads "E' ∉ E except when E' = ∅" — so this claim
rests on one prose sentence, not on the definition.

**Divergence, formally (Section III.B).** Hoare triples over WCFG vertices give `{Post_ω}`
as a divergent state iff some projection makes `{Post_ω} ⊄ {Post}`; and "when {Post} ⊆
{Post_ω} also holds, then the divergence is uncaptured by the program proof."

**Value stores and convergence (Section III.C).** A concretization function γ : F → VS
maps invariants to value stores holding registers, memory cells, "processor flags or other
internal system values even when their value are only indirectly controlled by an
attacker." Crucially: value stores "necessarily include all variable values appearing in
the program contract although additional values may also be present which are not part of
the original safety predicate. These extra values can be manipulated to perform
computations without changing the original program proof." A distance function δ : S × S →
N measures how far a weird state is from an attacker-chosen final state F, and a weird
sequence **converges** when δ decreases monotonically, δ → 0. Otherwise it "diverges (that
is, it comes back to a non-diverging state, or may simply diverge in the weird state space
if not enough computational power is given to reach desired final attacker states)."
Example final states, in the paper's own words: control of specific registers such as the
instruction pointer; reading credential information; "force the program to accept a
successful authentication even though no valid credentials have been entered." One
suggested metric is the count of equal values across two value stores. Vanegue then
concedes the metric: attack progress defined this way "is meant to reach local maximums
without reaching final states. Clearly, another representation is needed to understand
attacker belief and knowledge."

**The weird machine as a two-player game (Section IV).** `WM = ⟨P, O, Σ, Π, ∆, Ψ⟩` where P
is the attacker (player), O the program (opponent), Σ the concrete language of the
attacker's output tape "which coincides with the program input tape", Π the concrete
language of the program stack, ∆ the concrete language of the program's output tape "which
coincides with the attacker input tape", and Ψ the symbolic language modelling player and
opponent heap states. Transitions are θ(P, ∆, Ψ) ∈ Σ for the attacker and φ(O, Σ, Π, Ψ) ∈
∆ for the program. Both tapes may start empty and "the attacker must play first"; the goal
is to grow Ψp until a chosen final state F ∈ ∆ is reached. Two properties are called out:
it is a pair of transducers where each one's input tape is the other's output tape, so
"execution on such machine is a game between player and opponent, unlike usual
computational models where the program under execution is central and attacker is not
formally modelled"; and it is deliberately **concolic** — input, output and stack
concrete, because the stack holds control records, and the heap symbolic, because
"maintaining all possible concrete heap configurations for a program is intractable."
Vanegue further insists the attacker's knowledge base be split from the program's, "since
multiple security protections aims at hiding internal program state from attackers", and
gives the composition an information leak licenses: guess the location of legitimate
instructions from a disclosure, then execute them later, which is "reordering valid
computations within a program to reach new states." He suggests push-down automata as the
right shape, since overwriting a return address or exception handler is a reachability
problem on a PDA. The semantics is "out of scope for this article" and "a complete
definition of such weird machines remains to be given."

## Generalizes

- The equivalence-class argument transfers to every verification claim an audit will meet:
  a proof is a claim about a model, over an abstraction, at named program points. Report
  which property was proved over which abstraction rather than accepting "it is verified."
- The prefix / suffix / non-contiguous-subsequence taxonomy of what an interrupted or
  misentered block leaves behind is a checklist for any error path, not only for machine
  code. It enumerates the cases people skip.
- Resource-blindness of ordinary logics has an auditable shape independent of PCC: a check
  performed once and its result reused is a different claim from the check performed at
  each use, and neither first-order nor higher-order logic distinguishes them.
- The two-transducer game with the attacker's output tape as the program's input tape, and
  attacker knowledge as a store separate from program state, is a general model of any
  interactive attack surface. Its practical consequence — anything that grows attacker
  knowledge is a move, so a leak and a corruption are one finding — does not depend on the
  target being machine code.
- The concolic modelling discipline (concrete at the boundary and on the stack, symbolic
  for anything whose configurations cannot be enumerated) is a general bookkeeping rule
  for an analysis of bounded effort.
- Code and data mixing as a code-generation cycle inside a proved program.

## Specific

- Everything about PCC and FPCC mechanics — the `INV` virtual instruction, VCGen, type
  rules of the form ρ ⊢ o : T, the SP formula, PCC≡α, α-renaming of resource indices — is
  specific to that family of systems, which are research artefacts rather than things an
  audit will encounter deployed.
- The CompCert bit-field gap is a fact about one memory model as of 2012–2014. It is a
  worked example of "ask what the model does not represent," not a live finding.
- The prefix/suffix/subsequence taxonomy is stated over basic blocks of machine
  instructions and their address-space contiguity. Applying it to a parser's per-element
  loop is a transfer by analogy; the paper does not make it.
- The distance function is defined over concrete value stores of registers and memory
  cells. Nothing in the paper says what it means for a protocol state machine or a
  document parser.
- The push-down-automaton suggestion is motivated entirely by stack-based control transfer
  (return addresses, exception handlers) and does not generalise to non-stack targets.

## Audit actions

- When told "the parser is verified," ask three questions in the paper's order: what does
  the memory or execution model fail to represent; does the logic account for how many
  times a fact is used and in what order; and does the policy permit code and data to mix.
- Find every place a validated result is cached and ask what can change underneath it
  between the check and the uses.
- At each error and resynchronization path, ask which of prefix / suffix / non-contiguous
  subsequence the failure produces, and what invariant each shape leaves half-established.
- Build the response side of the input-enabledness matrix: what the target returns for
  each message in each state, error responses included. That is the attacker's instruction
  reference, and it decides whether the machine can be programmed adaptively or blind.
- Name the state the attacker wants — a controlled register, a specific secret read, an
  authentication check returning true — and ask whether the available steps move
  monotonically toward it. Note the paper's own caveat when using this: the metric reaches
  local maxima and is not a decision procedure.
- Where a proof exists, record the equivalence class it defines rather than treating the
  proof as closing Step 6.

## Rules

Rule 1 above all: the subject is what an attacker can *compute* inside a program that has
been proved safe, and the answer is "whatever the abstraction does not forbid." The
equivalence-class framing is also Rule 3 one level down — a specification defines an
equivalence class of implementations and a differential is a disagreement inside it; a
proof defines an equivalence class of programs and unspecified computation is what varies
inside that one. Rule 2 only indirectly, through the error-path taxonomy: a handler that
rejects totally leaves a machine with one instruction.

## Limits

- No implementation, no evaluation, no exploit, no measurement, no corpus. Every claim is
  argued rather than demonstrated. It is an invited position paper.
- The weird-machine model is a sketch. Vanegue says outright that the semantics is out of
  scope and that "a complete definition of such weird machines remains to be given."
  Citing it as "Vanegue's model" is fair for the *structure*; it is not a formalism anyone
  can execute.
- The PPA claim is existential and asserted. The paper illustrates it; it does not prove
  that a second program always exists, and gives no construction.
- The WCFG definition is internally inconsistent. The no-new-edges reading rests on one
  sentence of prose, and should be cited that way rather than as a theorem.
- The convergence/distance metric is disclaimed by its own author as reaching local maxima
  and as needing replacement by a model of attacker belief. Prose that uses it as a clean
  separator between "exploitable" and "a bug" is going beyond the source.
- The paper says nothing about session languages, protocol state machines, message
  ordering, file formats or parsers. Applying the no-new-edges observation to a
  legal-but-unintended message sequence is an extension, not a citation.
- The "no complete linear PCC" statement is time-stamped "as of today" in 2014 and is
  specifically about *linear proof-carrying code*, not about resource-aware verification
  in general.
- No base rate of any kind: nothing about how often proof aliasing is exploitable, how
  large the equivalence classes are, or whether any real verified system has been attacked
  this way.

## Existing coverage

`references/weird-machines.md` is where all of it lives; nothing else in the tree cites
this paper, and `references/asn1-format.md:152` is the only other hit for "divergent" and
is unrelated. The `## Sources` entry at weird-machines.md:269–275 credits six items. The
audit below covers every passage that rests on this paper, including the ones the Sources
entry does not list.

**Supported.**

- weird-machines.md:133–138, the prefix / suffix / non-contiguous-subsequence checklist.
  Matches Section III.A clause for clause, including "ordered but with gaps" for the
  non-contiguous case and the attribution of the prefix case to a block interrupted
  partway.
- weird-machines.md:147–151, "a weird machine is a pair of transducers playing a game, in
  which the attacker's output tape is the program's input tape … The attacker moves first,
  and every move after that can depend on what came back." Section IV, all three parts:
  the tape identification in the definitions of Σ and ∆, the attacker playing first, and
  the attacker transition function θ(P, ∆, Ψ) taking the program's output as an argument.
- weird-machines.md:153–161, attacker knowledge as a store separate from program state,
  and a leak plus a corruption being one finding. Section IV, on splitting the two
  knowledge bases and on using a disclosure to locate instructions executed later.
- weird-machines.md:168–171, concrete input/output/stack and symbolic heap. Section IV,
  verbatim in substance including the reason (enumerating heap configurations is
  intractable).
- weird-machines.md:178–185, program proof aliasing and its Curry–Howard consequence.
  Sections II.A and II.B. The prose's hedge "there *generally* exists" is if anything
  weaker than the paper's flat existential, which is the right direction.
- weird-machines.md:193–197, the CompCert memory-model gap. Section I, including the
  31-bit-field-to-32-bit-integer example and the partial-pointer-overwrite case the model
  *does* catch.
- weird-machines.md:198–201 and 207–209, resource-blind logics and code/data mixing.
  Section I, including the record-component ordering example and the "full cycle of code
  generation primitives" phrasing.
- weird-machines.md:211–215, "a verification claim is a claim about a model." Section I's
  own generalisation to any framework introducing abstraction in proofs.

**Overstated.**

- weird-machines.md:202–203, "no complete resource-aware verification system has been
  built." The paper says "no complete theory or implementation of *linear proof carrying
  code* has been established **as of today**" (Section I), in 2014. The prose broadens the
  subject from linear PCC to resource-aware verification generally and drops the date.
  Proposed replacement: "no complete theory or implementation of linear proof-carrying
  code existed as of 2014."
- weird-machines.md:193, "carries no bit-field algebra." The paper says no bit-field
  algebra is available *besides* the integer-to-float conversion needed for C unions.
  Small, but the exception is in the source and dropped in the prose.
- weird-machines.md:230–235, the convergence heuristic used as the line between "this is
  exploitable" and "this is a bug." The mechanism is the paper's (Section III.C, including
  all three example final states — register control, reading credentials, forcing an
  authentication to succeed — which the prose reproduces almost exactly). What the prose
  drops is Vanegue's immediate concession that progress defined this way reaches local
  maxima without reaching final states and that another representation is needed. As
  written the prose presents a disclaimed heuristic as a calibration rule. It is still the
  right advice; it should carry the caveat, and it should be attributed, which it is not.
- weird-machines.md:147, "Vanegue's model makes the structure explicit." Section IV calls
  its own semantics out of scope and says a complete definition remains to be given.
  "Model" overstates what exists; "Vanegue's sketch" or "Vanegue's proposed structure" is
  honest and costs the passage nothing.

**Not found in this source.**

- weird-machines.md:204–206, "a check performed once and its result reused is not the same
  claim as the check performed at each use." This is the skill's own operationalization of
  resource-blindness. It is a good one and the surrounding sentence frames it as derived
  ("The auditable version of the question is…"), but the paper does not say it and no
  reader should look for it there.
- weird-machines.md:259–265, applying the no-new-edges case to session languages. The
  formal observation is Vanegue's (Section III.A, with the caveat about the muddled
  formalism above). "A session driven through a legal-but-unintended message ordering is
  exactly that case" is the skill's inference; the paper never discusses messages,
  sessions or protocols. Worth marking in the prose as an extension so a later reader does
  not go looking for session material in a paper about machine-code CFGs.

**Attribution gaps.** Two passages rest on this paper and neither names it nor appears in
the `## Sources` list: the convergence heuristic at 230–235, and the "Observables" bullet
at 228 (what the machine returns at each step, deciding adaptive versus blind
programming), which is the transducer game restated. Adding "the
convergence-toward-a-chosen-final-state heuristic, with the author's own caveat that it
reaches local maxima" to the Sources entry would close both.

**What the tree could still take.** Three things, each of which would change an audit
action and none of which is anywhere in the tree.

- **The three-question interrogation of a verification claim** (what the model does not
  represent; whether the logic counts resource use; whether the policy lets code and data
  mix) is currently prose in weird-machines.md but is not offered as a script for the
  conversation an auditor actually has when told "the parser is verified." Making it three
  literal questions would be usable at the point of need.
- **Value stores hold more than the contract mentions.** Section III.C's observation that
  the concrete state necessarily includes every variable in the contract *plus* others not
  in the safety predicate, and that those extras are the manipulable ones, is the cleanest
  statement of where to look inside a verified component. The tree has "ask what the model
  does not represent" but not "enumerate the state the contract does not mention."
- **Hypothesis reuse as an attack on caching.** The tree has the caching question but not
  the framing that makes it memorable: a proof that a fact holds does not say how many
  times, in what order, or by whom that fact may be consumed.
