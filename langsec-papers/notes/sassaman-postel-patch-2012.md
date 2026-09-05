# sassaman-postel-patch-2012

## What it is

A five-page Secure Systems column by Sassaman, Patterson and Bratus in IEEE Security &
Privacy, March/April 2012, appearing beside Geer's "Vulnerable Compliance" as the
formal-language-theory route to the same conclusion. Its argument is that Postel's
robustness principle — "be conservative in what you do, and liberal in what you accept" —
is not wrong but is routinely misread, and that the misreadings are a generator of
Internet insecurity. The method is to take RFC 1122's own formulation of the principle at
its word, show that a strict reading forbids exactly the things a loose reading is used to
justify, and issue a three-line "patch." No experiment, no corpus, no code. It is the
source `SKILL.md` names for Rule 1 and the file `format-design.md` is built on. Written
after Sassaman's death in July 2011; the author note records it.

## Claims and figures

There are no numbers in this paper. The citable content is a sequence of arguments, each
of which is a design or audit rule.

**The recognition problem at every layer.** At every layer of a protocol stack an
implementation faces a recognition problem: accept valid or expected inputs and reject
malicious ones without exposing its recognition or processing logic to exploitation. The
paper deliberately separates *valid* from *safe*: in the name of robustness some inputs
may be accepted without being valid or defined for a given implementation, but they must
be safe, meaning they do not lead the current layer or a higher one to perform a malicious
computation.

**RFC 1122 already said it, and nobody read it that way.** The paper quotes RFC 1122
§1.2.2 in full, including "it is best to assume that the network is filled with malevolent
entities," and concludes that reading Postel's principle as licensing general trust in
network inputs is simply wrong. It then singles out the RFC's own instruction that the
principle applies at *every* layer, and observes that "this crucial design insight is
almost universally ignored." Instead, implementations of layered designs are dominated by
implicit assumptions that layer boundaries serve as filters passing only well-formed data
conforming to expected abstractions, and such expectations can be so pervasive that
cross-layer vulnerabilities *might* persist unnoticed for decades. "These layers of
abstraction become boundaries of competence" — footnoted to Bratus and Goodspeed's "How I
Misunderstood Digital Radio," so the coinage is theirs and this paper is quoting it.

**Undecidability, and no partial credit.** Above certain message complexity levels,
recognizing the formal language made up of a protocol's valid messages becomes
undecidable; such protocols cannot tell valid inputs from exploitative ones, and
exploitation by crafted input becomes a matter of exploit-programming technique. The line
worth quoting is the consequence: "No 80/20 engineering solution for such problems exists,
any more than you can solve the Halting Problem by throwing in enough programming or
testing effort." For context-sensitive formats full recognition is decidable but "requires
implementing powerful automata, equivalent to a Turing machine with a finite tape," and
handling them safely is difficult because an element's validity can be established only by
checking context that may not be in the checking code's scope.

**Why the context argument is a *code-review* argument.** The paper works the same point
from three angles, and this is the passage most directly about audit practice. Programmers
know they must validate but cannot do so fully wherever in the code they look, because the
context needed is too rich to pass around. When operating on data derived from the input,
they are left wondering how far back to go to determine whether using it as-is leads to
memory corruption, overflow, or hijacked computation, because the necessary context is
"often scattered or too far down the stack." And "during code review, code auditors often
have difficulty ascertaining whether the data has been fully validated and is safe to use
at a given code location." The offensive corollary: second-guessing developers'
data-safety assumptions has been a fruitful exploitation approach, because developers
rarely implement full recognition and instead end up with the equivalent of an
**underpowered automaton** that fails to enforce their expectations. The paper's named
example of that failure is trying to match recursively nested structures with regular
expressions.

**Ambiguity is a whole-protocol property.** Non-ambiguity cannot belong to an individual
message: to know what a message can be confused with you must know what other messages are
possible, so clarity is a property of the protocol as a whole. The paper *posits* that
this property correlates with the non-ambiguity of the protocol's grammar and with ease of
parsing, and that easy-to-parse languages with no or controllable ambiguity "are usually
in regular or context-free classes." It also posits that the parser of a hard-to-parse
protocol is unlikely to be further burdened with fixing technical errors without
introducing programmer error — so clarity can be a property only of an easy-to-parse
protocol. From this: ambiguous input languages should be deemed dangerous and excluded
from the robustness principle's requirements.

**The length-field example.** Length fields, which control the parsing of subsequent
variable-length fields, are given as the fundamental example of context sensitivity. If
such a field is damaged, the rest of the message bytes "will likely be misinterpreted
before the whole message can be rejected thanks to a control sum, if any," and if the
control sum follows the erroneous length field, "it might also be misidentified."

**Two readings of error tolerance.** Prior formulations drew the line better: the paper
quotes RFC 761's "must accept any datagram that it can interpret (e.g., not object to
technical errors where the meaning is still clear)," and separates that from the mistaken
assumption that the principle compels acceptance of ambiguous messages and silent "fixing"
of errors. Robust recognition, and therefore robust error handling, "is possible only when
the input messages are understood and treated as a formal language, with the recognizer
**preferably** derived from its explicit grammar (or at least checked against one)." No
other form of implementing acceptance provides a way to enumerate and contain the space of
error states that crafted input can drive an ad hoc recognizer into — "indeed, had this
problem been amenable to an algorithmic solution, we would have solved the Halting
Problem."

**The safe tolerance, and why it is safe.** RFC 1122's own example of laudable
adaptability is an enumerated header field — a type field, a port number, an error code —
where a fifth value arriving for a four-value enumeration must not break the software and
may be logged. The paper's analysis is the reusable part: this operates on a
**fixed-length field** that can be unambiguously represented and parsed and that **does
not affect the interpretation of the rest of the message**. Fixed-length fields make
context-free or regular languages, so tolerating their undefined values introduces no
context sensitivity and demands no computational power step-up from the recognizer. "By
intuition or otherwise, this example of laudable tolerance stays on the safe side of
recognition."

**The patch itself.** Three rules, verbatim:

- Be definite about what you accept.
- Treat valid or expected inputs as formal languages, accept them with a matching
  computational power, and generate their recognizer from their grammar.
- Treat input-handling computational power as a privilege, and reduce it whenever
  possible.

With the design target stated in one line: "Keep your language regular or at most context
free (without length fields)."

**The IPv4 history as evidence.** "Being more liberal didn't work well for early IPv4
stacks: they were initially vulnerable to weak packet parser attacks and ended up
eliminating many options and features from normal use. Furthermore, presence of these
options in traffic came to be regarded as a sign of suspicious or malicious activities to
be mitigated by traffic normalization or outright rejection." So liberality did not end in
liberality; it ended in the features being dropped by convention and then treated as
attack indicators.

**Authentication is not recognition.** Stated as a general lesson, and attributed by the
paper to its own prior work (the ;login: "Halting Problems" piece and TR2011-709):
"Authentication is no substitution for recognition, and trust in data should only be based
on recognition, not source authentication." The context is agreement with Allman's
examples of misplaced trust in ostensibly internal and therefore assumed-safe data
sources.

**Position against the other critics.** Geer's "Vulnerable Compliance" and Allman's "The
Robustness Principle Reconsidered" are engaged directly. The paper agrees with Allman's
call for balance and for checking everything including results from local cooperating
services and function parameters, but insists such balance can exist only for protocols
that moderate their message-language complexity, and that moderating complexity is the
*only* way to create it. Its diagnosis of the insecurity epidemic is not the modern
Internet's hostility, which RFC 1122 already noted, but "modern protocols' excessive
computational power greed." Allman's SQL-injection example is turned around: downstream
developer expectations of input reasonableness, combined with data-format complexity, can
place undecidable burdens on the implementer so that no reasonable balance can be struck.

## Generalizes

Almost all of it — this is a design-principles paper with no format, domain or experiment
to be specific about. What travels:

- Computational power as privilege, and the accept-set as a deliverable.
- The fixed-length / no-effect-on-the-rest test for whether a proposed tolerance is safe.
- Ambiguity as a whole-protocol property that cannot be assessed message by message.
- Recognition rather than provenance as the basis of trust, at every layer.
- Layer boundaries as boundaries of competence, and the assumption that they act as
  filters.
- The undecidability consequence: hardening effort does not converge on a problem that is
  not decidable, so the recommendation must be to weaken the format or recognize a subset.
- The underpowered-automaton failure mode, with regexes against nested structure as its
  canonical spelling.
- The auditor's own inability to say whether a value is validated at a given site, as
  evidence about the code rather than about the auditor.

## Specific

Very little. The IPv4 options history is a specific historical episode, though its shape —
liberally accepted features fall out of use and then become malice indicators — is a
transferable prediction. The RFC 1122 and RFC 761 wording is specific to those documents.
The claim that context-sensitive recognition needs "a Turing machine with a finite tape"
is this paper's own informal phrasing and should be quoted as such rather than treated as
the standard statement of the linear-bounded-automaton result.

## Audit actions

What the tree does not currently draw from it:

- **Refuse the "we will just add more checks / more fuzzing" remediation on formats whose
  recognition is undecidable, and say why in the paper's terms.** There is no 80/20
  engineering solution, any more than the Halting Problem yields to more testing effort.
  `SKILL.md` Step 2 already says hardening spends against an undecidable problem;
  `reporting.md` is where the rebuttal sentence would earn its keep, because this is the
  argument an auditor has to win in the room.
- **Grep for the underpowered automaton, starting with regular expressions applied to
  nested structure.** A regex validating anything that can nest — HTML, JSON, comments,
  quoting, balanced delimiters — is the paper's named instance of a recognizer weaker than
  its language, and it is a concrete grep. `grammar-classification.md` states the abstract
  form ("under-powered recognizers accept and reject inconsistently at the edges") without
  giving the searchable case.
- **Treat "I cannot tell whether this is validated here" as a finding, not an audit
  failure.** The paper says code auditors routinely cannot ascertain whether data has been
  fully validated at a given code location, and that the required context is scattered or
  too far down the stack. Record the sites where the question could not be answered
  without tracing backwards, and report the count as evidence of a missing recognizer
  boundary. `shotgun-parsers.md` asks "what is the contract, where is it written" but does
  not name the auditor's own experience as the measurement.
- **Invert the exploitation heuristic.** Second-guessing developers' data-safety
  assumptions is described here as a fruitful exploitation approach; the audit form is to
  find each place where a comment, a variable name, or a type asserts a property of
  input-derived data, and check whether any recognizer actually established it.
- **Add a third category to the report's vocabulary: accepted-and-valid,
  accepted-but-only-safe, rejected.** The paper's "valid or expected" versus "safe"
  distinction is exactly what a tolerance clause buys, and naming it stops "we accept it"
  and "it is valid" from being used interchangeably in a finding.
- **Ask which accepted format features no real sender emits.** The IPv4 outcome —
  liberally accepted options fell out of use, then became a malice signal handled by
  normalization or rejection — is an argument for removing them at design time and a live
  check at audit time. It also connects `format-design.md` to `filters-and-detectors.md`,
  where "presence of this construct is itself the signal" is the detector-side version of
  the same fact.

## Rules

Rule 1 is this paper, in its third patched design rule. Rule 2 is supported by the "no
other form of implementing acceptance can enumerate and contain the error states" argument
and by the recognizer-derived-from-grammar rule. Rule 3 is present only as the
undecidability of recognition above a complexity threshold; the composition-agreement form
of Rule 3 is TR2011-709's, not this paper's.

## Limits

- **No experiment and no numbers.** Nothing here supports a frequency, a base rate, or a
  measurement. The IPv4 history is an anecdote offered as illustration.
- **The paper hedges more than the corpus does.** Its ambiguity claims are prefaced with
  "we posit"; easy-to-parse languages are "usually" regular or context-free; damaged
  length fields cause misinterpretation "likely" and a following checksum "might also be"
  misidentified; cross-layer vulnerabilities "might persist" for decades; the recognizer
  is "preferably" derived from the grammar "or at least checked against one." Every one of
  those hedges is load-bearing and is dropped somewhere in `references/` — see below.
- **"Boundaries of competence" is not this paper's coinage.** It is footnoted to Bratus
  and Goodspeed's "How I Misunderstood Digital Radio," then in submission to Phrack 68.
- **"Authentication is no substitution for recognition" is not first stated here either.**
  The paper attributes it to its own references 5 and 6, the ;login: "Halting Problems"
  piece and TR2011-709.
- The paper does not argue that liberal acceptance produces parser *differentials*. Its
  argument is about undecidability and ambiguity. The differential consequence is
  TR2011-709's.
- It offers no guidance on what to do when the format is fixed and too strong — the
  recognize-a-defined-subset move is elsewhere in the corpus, not here.

## Existing coverage

Load-bearing and widely used. `SKILL.md`'s `## Sources` names it for Rule 1 and for
computational power as privilege; `format-design.md` is built on it and cites it for the
three patched rules, robust error handling as a recognition question, recognition rather
than provenance as the basis of trust, and boundaries of competence; `differentials.md`
cites it for liberal acceptance as the generator of a differential-rich ecosystem;
`shotgun-parsers.md` cites it for boundaries of competence.

Auditing the prose against the paper:

- **`format-design.md` 11–24**, the three design rules and "regular where it will do, and
  at most context-free *without length fields*" — **supported**, essentially verbatim. The
  gloss on rule 1 ("the accept-set is a deliverable, not an emergent property") is the
  corpus's and is a fair reading.
- **`format-design.md` 32–37**, the RFC 1122 enumerated-header example and why it is safe
  — **supported**, and the analysis is the paper's, not the RFC's. The `## Sources` list
  credits RFC 1122 for the example and does not credit this paper for the analysis that
  makes it a test. Under-cited; a phase-3 editor should add it to the Postel entry.
- **`format-design.md` 121–131**, ambiguity as a property of the protocol — **supported in
  substance, slightly overstated in wording, and uncited**. The paper says easy-to-parse
  languages with controllable ambiguity "are **usually** in regular or context-free
  classes"; the corpus says they "live in the regular and context-free classes." The paper
  also prefixes the correlation with "we posit." This whole section comes from this paper
  and appears in no `## Sources` entry in the file. Proposed fix: restore "usually," and
  add the citation.
- **`format-design.md` 144–148**, robust error handling as a recognition question —
  **overstated**. The paper says the recognizer is "**preferably** derived from its
  explicit grammar (or at least checked against one)"; the corpus renders this as "with a
  recognizer derived from an explicit grammar," turning a preference with a fallback into
  a requirement. The same two sentences drop "likely" from the damaged-length-field
  consequence and "might" from the misidentified checksum. Proposed wording: "…with a
  recognizer derived from an explicit grammar, or at the least checked against one," and
  "everything after it is likely to be misinterpreted."
- **`format-design.md` 152–164**, authentication is not recognition, layer boundaries as
  filters, boundaries of competence — **supported** as to content. Two attribution notes:
  the paper credits the recognition-not-authentication lesson to its own earlier work, and
  it footnotes "boundaries of competence" to Bratus and Goodspeed. And "Cross-layer
  vulnerabilities persist for decades in that gap" hardens the paper's "might persist
  unnoticed for decades."
- **`shotgun-parsers.md` 81–83 and its `## Sources` line**, boundaries between layers of
  abstraction becoming boundaries of *programmer* competence — **supported** with the same
  two caveats: the word "programmer" is the corpus's addition, and the phrase is quoted by
  this paper from Bratus and Goodspeed.
- **`differentials.md` 71–78 and its `## Sources` line**, "Postel's law is the generator …
  liberal acceptance as the generator of a differential-rich ecosystem" — **the second
  half is supported, the first is not found in this source**. The paper never argues that
  liberal acceptance yields implementation-specific supersets that then disagree; that is
  TR2011-709's parse-tree-differential argument, which `differentials.md` also cites. What
  *is* this paper's, and what the passage's last clause gets right, is that the correct
  reading of the principle discourages ambiguity and computational complexity rather than
  absorbing them ("ambiguous input languages should be deemed dangerous and excluded from
  Postel's Robustness Principle requirements"; "these complex protocols, hungry for
  computational power, should be deemed incompatible"). Proposed fix: keep the citation
  for the second half and either drop it from the first or move that clause under the
  TR2011-709 entry.
- **`SKILL.md` 279–281**, Rule 1 and computational power as privilege as the third patched
  rule — **supported** exactly. Note that SKILL.md's own phrasing of Rule 1, "the
  recognizer no stronger than the language," is the Rule-of-Least-Power formulation from
  TR2011-709 and `grammar-classification.md`; this paper says "accept them with a matching
  computational power."
- **`SKILL.md` Step 3's** "Authentication is not recognition, and layer boundaries are not
  filters" — **supported**, and the sharpest one-line rendering of the paper anywhere in
  the tree.

Nothing in `references/` was found to be misattributed to this paper in a way that changes
an audit action. The pattern worth fixing is uniform and small: the corpus consistently
deletes the paper's hedges, and two of its sections use the paper without citing it.
