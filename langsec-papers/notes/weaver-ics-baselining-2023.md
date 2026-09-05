# weaver-ics-baselining-2023

## What it is

Gabriel Weaver (Idaho National Laboratory) and Dan Gunter (Insane Forensics) argue that
the artifacts an industrial control system generates — network traffic and device logs
together — form a language in the language-theoretic sense, and that treating them that
way would improve three things asset owners already try to do: fuse network with device
data, identify devices, and construct a *system baseline* of expected behaviour for a
specific facility. This is a position paper, funded under the DOE CyOTE programme. It
contains no experiment, no dataset, no implementation and no measurement; the three "use
cases" of Section IV are worked examples on paper, and every empirical claim in it is
cited to someone else's work, mostly to conference talks. Its value is as a statement of
what the ICS problem looks like when someone with operational-technology experience frames
it in langsec terms, and two of the framings are usable outside ICS.

## Claims and figures

- **Current practice baselines on the five-tuple (Sections I, II-B).** Source and
  destination IP, source and destination port, protocol, with statistical models over the
  time and frequency of tuple occurrences. The authors' objection is precise: this
  summarizes communications by the *existence* of a message and carries no information
  about what the message contained. They cite Schulz and colleagues for the further point
  that these low-level observables lack the properties the statistical tools applied to
  them depend on.
- **One procedure, several encodings (Section IV-A).** Opening a breaker is implemented in
  DNP3 either as a single `DIRECT OPERATE` command or as two consecutive commands,
  `SELECT` then `OPERATE`; some devices instead use sequences of Modbus reads and writes
  to specific register values to do the same thing. The proposal is a grammar nonterminal
  for the high-level procedure — "breaker manipulation" — with a production per encoding,
  so that the several spellings normalize to one symbol within and across protocols.
- **The observed-branch restriction (Section III-B).** Reframing an example from Sassaman
  and colleagues: given a production `A ::= B | C` describing a protocol feature in
  general, if the only branch observed in a particular operational environment is `A ⇒ C`,
  then construct a security automaton for `A := C`. The facility's sublanguage is a subset
  of the specification's language and has the potential to reduce language complexity. The
  paper ties this to least privilege explicitly in its conclusion.
- **Keep the sublanguage decidable, and treat failure to as a finding (Section III-B).**
  The authors confine themselves to deterministic context-free grammars or weaker, because
  at that class one can decide both whether two dialects are equivalent and whether one
  language is a sublanguage of another. Their consequence is the interesting half:
  sublanguages actually used in practice that *cannot* be expressed weakly enough for such
  an evaluation "would be known by asset owners as potential weak spots for
  vulnerabilities and candidates for redesign."
- **Baselines are context-dependent (Abstract).** Expected behaviour during a maintenance
  window differs from expected behaviour during normal operations, so "normal" is not one
  language.
- **The protocol's own identification mechanism is optional and often absent (Section
  IV-B).** Modbus defines function code 43 to read device identification information, and
  several vendors choose not to implement it — which is why dialect differences are used
  to identify devices instead. The authors cite Brizinov's SANS ICS presentation for minor
  differences in IEC 61850 communications identifying specific Schneider Electric PLC
  product lines, and Sassaman and colleagues for parse-tree differential analysis
  enhancing fingerprinting attacks.
- **Malware has a dialect too (Section IV-B).** The Industroyer/CrashOverride IEC 104
  module violated the state machine of the IEC 104 specification relative to the OEM
  implementation; on certain OEMs and devices the violation causes the device to return
  TCP RSTs, and Gunter and Michaud-Soucy detected and profiled the malware by collecting
  *state misses* against the specification's state machine.
- **The diversity tradeoff, stated as a decision someone should make (Section IV-B,
  Section V).** A diversity of vendors and devices lets asset owners fingerprint devices
  and mitigates common-mode vulnerabilities; the same diversity introduces vulnerabilities
  arising from differences among mutually-intelligible protocol implementations. The
  paper's recommendation is that the choice be made "consciously and systematically"
  rather than by default.
- **Device mode is the gating session state (Section IV-C).** Industrial devices carry an
  overarching mode — *program*, in which they accept new logic programs; *stop*, in which
  they execute nothing; *run*, in which they execute the embedded program — and the mode
  limits which protocol actions may occur. A device will not accept the communications
  that write a new program unless it is in program mode, and ignores `OPERATE` commands
  while in stop mode. A baselining policy therefore maps a DNP3 function code to ENABLED
  or REJECT *given the mode*; this is a property in Schneider's sense, since it can be
  checked for each element of the trace, and a safety property, since no prefix of an
  accepted command sequence contains a command mapped to REJECT. The DNP3 and IEC 104
  authentication sequences are given as a second example of a strictly ordered command
  sequence.
- **Ignoring is not rejecting (Section IV-C).** Devices enforce the state machine's policy
  either by ignoring packets sent out of state, "thereby not enforcing a safety property",
  or by sending a TCP RST to reset the connection, which does enforce one.
- **FSM inference as the construction route (Sections II-C, III-B).** Two families: active
  inference, which queries a running server to learn its states, and passive inference,
  which builds a machine from a set of traces. Finding a minimized FSM containing all and
  only a given trace set is NP-hard. Cited successes: botnet command-and-control
  protocols, IoT fuzz-test generation, comparison of DTLS implementations, honeypot
  behaviour, and modelling microservices from Kubernetes netflow data.
- The deck adds one thing: a pipeline diagram for the passive route — data corpus, then
  trace construction, then normalization and feature selection, then abstraction, then FSM
  inference. It is a proposal, not a built system.

## Generalizes

- **A privileged effect usually has more than one spelling, and a control keyed to one
  spelling does not cover the others.** This is the paper's most transferable observation
  and it is not about ICS. Three routes to opening a breaker — one command, two commands,
  or a sequence of register writes in a different protocol entirely — mean an
  authorization check, a detection rule, a rate limit or an audit-log entry attached to
  the first is silently absent from the other two. The general form of the question is:
  enumerate every message sequence that produces effect X, across every interface the
  component exposes, and check the control against the set rather than against the command
  that named itself.
- **"Normal" is not one language when operations have modes.** A baseline, whitelist or
  anomaly model collected during one operational context and enforced during another
  rejects legitimate traffic, and the maintenance window is the canonical case. Any
  recommendation to restrict input to observed traffic has to say which contexts were
  observed.
- **State that gates which messages are acceptable may live entirely off the wire.** A
  device operating mode is session state in every sense — it decides what the next message
  means and whether it is permitted — but nothing carries it in the protocol. A monitor
  reconstructs it or guesses, and the reconstruction is where an evasion lives. This is
  the observer's-automaton problem with the state made explicit.
- **Silent ignoring versus visible reset is a reportable property of a state machine.**
  When an implementation drops an out-of-state message with no response, the rejection is
  invisible to anything not inside the device, no safety property is enforced against an
  external observer, and the sender learns nothing — which is also why the malware in the
  paper's example was detectable only on the devices that answered with a reset.
- **Deliberate implementation diversity buys monoculture resistance and pays for it in
  differentials.** Both directions are real and they are in tension; the useful output of
  an audit is that the tradeoff was named and decided rather than inherited.
- **A sublanguage too strong to check is itself the finding.** Keeping an extracted
  operational profile at deterministic context-free or weaker is what makes "does this
  site speak the same language as that site, or as the specification" a question with an
  answer. Where the profile cannot be expressed that weakly, that part of the deployment
  is the redesign candidate — undecidability used as a triage criterion rather than as a
  caveat.

## Specific

- The DNP3, IEC 104, IEC 61850 and Modbus command vocabulary, Modbus function code 43, and
  the breaker-manipulation example.
- The program/stop/run mode taxonomy, which is a property of programmable logic
  controllers.
- The claim that a state-machine violation manifests as TCP RSTs, which the paper limits
  to certain OEMs and devices.
- The argument that OT environments are more amenable to baselining than enterprise IT
  because facility behaviour is more tightly constrained. Plausible, unmeasured, and about
  ICS.

## Audit actions

- For each privileged effect the system exposes, enumerate every message or message
  sequence that achieves it — including sequences in a second protocol that reach the same
  registers or state — and check that every authorization, detection, logging and
  rate-limiting control covers the whole set. A control naming one command is evidence
  that nobody made this list.
- Ask what out-of-band state decides whether a message is acceptable: an operating mode, a
  physical position, a maintenance flag, a mode set through a different interface. Then
  ask where the code consults it, and whether anything other than the device itself can
  know it. If a monitor is expected to enforce a policy that depends on that state, the
  finding is that it cannot observe the state it is enforcing on.
- Ask what the implementation does with a message that is well-formed but not permitted in
  the current state: ignore it, answer with an error, or terminate the session. Silent
  ignoring is a rejection that is neither total nor loud, and it should be reported as
  such along with the consequence that no external component can distinguish rejection
  from loss.
- Where a project relies on a protocol's own device- or version-identification facility,
  check that the peers actually implement it. An optional identification feature that
  vendors skip is why identification ends up being done by dialect differences, which is a
  differential by construction.
- Where a baseline, profile or whitelist derived from observed traffic is proposed or in
  place, ask which operational contexts the observation covered and what the enforcement
  does during the ones it did not.
- Where a fleet is deliberately multi-vendor, ask whether anyone has tested that the
  implementations agree on the protocol. The diversity argument is sound and it creates
  exactly the disagreement Rule 3 is about.
- If an operational sublanguage is being extracted, ask that it be kept deterministic
  context-free or weaker, and treat any part that cannot be as a redesign candidate rather
  than as an unfortunate exception.

## Rules

- **Rule 1.** The facility-specific baseline is least privilege applied to a protocol:
  accept the constructs this site actually uses rather than everything the standard
  permits. The paper makes the connection itself in its conclusion, and the proposal to
  compare protocols by how much they reduce language complexity is Rule 1 turned into a
  procurement criterion.
- **Rule 3.** Mutually-intelligible dialects are the paper's own term for what Rule 3
  concerns, and the restriction to deterministic context-free or weaker is there precisely
  so that equivalence is decidable.
- **Rule 2, at the session level.** Device mode gating which commands are legal, the
  ordered authentication sequences, the safety-property framing, and the
  ignore-versus-reset distinction are all about whether the session is recognized before
  the message is acted on.

## Limits

- A position paper. No experiment, no corpus, no implementation, no evaluation, and no
  number appears anywhere in it. The deck states the intent as fostering discussion.
- Every empirical claim is second-hand, and most of the sources are conference talks and
  online videos rather than papers: the IEC 61850 product-line fingerprinting, the
  Industroyer state-miss detection, the historian data-fusion work, and the protocol field
  harmonization. None is reproducible from this paper.
- The central hypothesis — that ICS process artifacts form a language — is not tested. No
  grammar for any protocol or artifact is written down anywhere in the paper.
- The passive FSM inference route is proposed rather than built, and the paper states that
  the underlying problem is NP-hard while offering no approach to it beyond noting that
  others have found approximations useful.
- The security-automaton construction assumes the enforcement point knows the device mode.
  Nothing addresses how a network-based monitor obtains it.
- "Ignoring out-of-state packets does not enforce a safety property" is asserted, not
  argued, and it conflates enforcement with external observability — a device that ignores
  a command has in fact refused it.
- The diversity-versus-fingerprinting tradeoff is stated with no method for making the
  choice and no quantity on either side.
- The claim that OT is more amenable to baselining than IT is a hypothesis the paper opens
  with and never returns to.

## Existing coverage

- `session-languages.md` covers most of the session-level material already and in more
  depth: input-enabledness and the state/message matrix, negotiated parameters as session
  state, where the state machine lives in the code, and "The structural fix". Two sections
  bear directly on this paper. "The observer's automaton is not the endpoint's" is the
  general form of the device-mode problem, and "Extracting the machine" already recommends
  active black-box learning and states plainly that mining a session grammar from a corpus
  of captured conversations cannot recover the language — which is a standing caution
  against this paper's passive-inference pipeline. Neither device operating mode as gating
  state nor the ignore-versus-reset distinction is named there.
- `grammar-inference.md` has the sub-language hypothesis, the under-approximation drawn
  from real traffic used as an enforcement whitelist with the residual risk stated, and "A
  learned recognizer is a second parser". The observed-branch restriction is that
  recommendation restated in grammar-production form; the operational-context dependence
  of the corpus is not covered.
- `differentials.md`, "Disagreement is also identity", already carries fingerprinting from
  implementation divergence with nmap and the electronic-passport study. Vendor
  product-line identification in IEC 61850 is another instance of the same mechanism.
- `filters-and-detectors.md` has the filter-versus-consumer accept-set relation and the
  fail-closed discipline, which is where a network baselining monitor belongs.
- DNP3 is already worked through the tree from the Hammer line of work:
  `parser-combinators.md` (the DNP3 parser, its lengths and counts, the link-layer
  technique), `context-sensitivity.md`, `weird-machines.md` (object group and variation as
  an in-band interpreter), `grammar-classification.md` and `shotgun-parsers.md`. Nothing
  there concerns baselining, device modes, or the multiple-encoding problem.
- Nothing in the tree covers a privileged effect having several encodings across
  protocols, operating mode as session state, or the operational-context dependence of a
  baseline.
