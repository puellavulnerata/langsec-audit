# brady-parsing-performance-pareto-2024

## What it is

A twenty-one slide deck from J. Peter Brady and Sean W. Smith (Dartmouth), reporting the
built version of the design in [[brady-data-mediation-2021]]. `guards` is a bidirectional
interception proxy sitting between an NFS client and an NFS server: its daemon `guardsd`
parses commands on the way in and replies on the way back, using DFDL schemas compiled by
Apache Daffodil and then converted to C for embedding. The idea carried over from 2021 is
rationing: rather than parse every message, rank commands by a score combining how often
they are called with how often they fail, take the Pareto knee of the ranked distribution
as a threshold, and parse only what sits above it. The stated aim is "using LangSec
principles without unduly destroying performance" (slide 2), with Voltaire's "the best is
the enemy of the good" as the slogan (slide 3). Unlike the 2021 paper, this one has
measurements. The work is DARPA GAPS (contract HR001119C0121); code at
`github.com/jpbdart/guards`.

## Claims and figures

- **The measured cost of full recognition in front of NFS** (slide 17, NFSv4.0, round-trip
  times captured with Wireshark, ten runs averaged, server restarted between runs,
  percentages given relative to the no-parsing baseline):

  | Test | No parsing | 100% parsing | 50% parsing | Min parsing |
  |---|---|---|---|---|
  | Directory list | 4.42 ms | 6.30 ms (+42.5%) | 4.68 ms (+5.9%) | 4.58 ms (+3.6%) |
  | File read | 4.34 ms | 5.48 ms (+26.3%) | 4.34 ms (0%) | 4.35 ms (+0.5%) |
  | File write | 5.60 ms | 8.98 ms (+60.4%) | 6.42 ms (+14.6%) | 5.88 ms (+5.0%) |
  | Mean | 4.79 ms | 6.92 ms (+44.6%) | 5.15 ms (+7.5%) | 4.94 ms (+3.1%) |

  Foreknowledge was not run before these tests (slide 16).
- **The ranking mechanism** (slides 10–15). A two-player game: the attacker sends correct
  or flawed data, the defender parses and decides valid or invalid; the winner takes a
  payoff of one. Since a live defender cannot tell which it is facing, the payoff is
  approximated by *foreknowledge*: pass a known-good and a known-bad command set through
  the parser, compute the ratio of failures to total commands for each, and quantile-bin
  each ratio into `{0..4}` to give a command two foreknowledge point values. Each command
  then carries a running points counter, incremented on every call and weighted more
  heavily when the parse fails, "giving more weight to errors puts a bias into our game to
  prioritize errors or elements often called." Slide 13 states the ambiguity plainly: "The
  higher the payoff for each command the more it might contain errors, or it might be a
  common command."
- **The threshold** (slides 14–15). Sort the per-command points high to low, take the CDF,
  find the knee by the L-method; that point is the threshold. It is recomputed during
  `guardsd`'s "null time", triggered either by elapsed time or by total commands seen.
  When a command arrives, its points are compared against the threshold; above it, the
  command is parsed and its points updated, below it the points are updated without a
  parse. "Outcome: The most used or most error-prone commands are the ones parsed. The
  ranking changes dynamically."
- **Asymmetric enforcement** (slide 6). Commands that fail parsing "are returned directly
  to client. The NFS server never sees potential error/malicious packet." Replies that
  fail parsing are not described as blocked — they "are collected against the command",
  i.e. they feed the statistics.
- **Two parsers by protocol version** (slide 9): one for NFSv3 and one for NFSv4.{0,1},
  each testing the ONC-RPC header (RFC 5531) and then the attached command. Parsing runs
  until the message is completely read, an error is found, or the data runs out.
- **The tested parser is not the deployed parser** (slides 9 and 18). The DFDL parser is
  "tested separately using `sbt`"; what is embedded in `guardsd` is the output of a
  Daffodil-to-C converter, and the conclusions slide records that "Not every function is
  available when converting to C."
- **DFDL is workable but has a learning curve** (slide 18); the sample schema on slide 8
  shows an ONC-RPC message with `dfdl:choiceDispatchKey="{ xs:string(../mtype) }"` and
  `dfdl:choiceBranchKey` selecting call versus reply — the union discriminant of RFC
  5531's `rpc_msg` expressed as a data-dependent dispatch in the schema.
- **What has not been evaluated** (slide 19, Future Work): "Fuzzing to test the threshold
  adjustment. Sim of a hacker trying to find failure points."

## Generalizes

**Full recognition in front of a latency-sensitive protocol has a measured price, and it
is neither negligible nor prohibitive.** The corpus currently argues the front-end
recognizer pattern with Mongrel, where rejecting bad HTTP early was a performance *win*.
This deck is the honest other case: a generated recognizer in a proxy in front of NFS cost
44.6% mean round-trip overhead, 60.4% on the worst of three operations. Both numbers
belong in the same conversation. When recommending that a validating recognizer be placed
in front of something that cannot be changed, state that the cost is workload-dependent,
that it landed between a quarter and two-thirds of round-trip latency here, and that the
operation profile decides — write, with more and larger messages, cost more than read.

**A filter that parses only some of the traffic has an accept-set larger than the
consumer's by exactly the traffic it skipped, and the skipped set is
attacker-selectable.** This is the relation in `filters-and-detectors.md` failing by
design rather than by oversight. The threshold here is derived from observable behaviour —
call frequency and historical failure rate — so an attacker who can observe or guess which
commands are rare and historically clean sends the malformed message on one of those, and
the guard forwards it unparsed. The deck lists an adaptive adversary as future work, which
means the mechanism's central security property is untested.

**Any parse-selection scheme driven by observed errors has a feedback problem worth
naming.** A command below the threshold is not parsed, so it produces no new error
evidence, so nothing pushes it back above the threshold; the only route back in is call
frequency. Whether `guards` has this latching behaviour depends on the update rule for
below-threshold commands, which the deck states exists but does not show. The general
audit question stands for any such system: when a message class is excluded from checking,
what evidence could ever re-include it, and can an attacker suppress that evidence?

**Ranking by "how often it is called and how often it has failed" is still not ranking by
exposure.** The 2021 critique survives the addition of the error term. A command called
once per session, from an unauthenticated peer, whose parse result reaches privileged
state, sits low on a frequency-and-failure list and top of a trust-boundary list. The
error term makes the ranking a proxy for *where bugs have already been found*, which is a
debugging ordering, not a threat ordering.

**A generated parser that is translated before deployment is two parsers.** The Daffodil
schema is validated one way (`sbt` against the DFDL runtime) and shipped another
(converted to C), with an admitted feature gap in the conversion. That is
`parser-combinators.md`'s "which artifact is deployed?" question with the answer "not the
one that was tested", and the feature gap is precisely where the two accept different
languages. The generalization is cheap to check anywhere: whenever a grammar is compiled
through more than one back end, ask which back end was tested, which is deployed, and what
the second one does not support.

**Enforcement asymmetry between request and response is a finding on its own.** A guard
that blocks malformed commands to the server but forwards malformed replies to the client
protects one endpoint and leaves the other exposed to a compromised or buggy server, while
collecting the evidence that the exposure exists. Where a proxy parses both directions,
ask what it does on failure in each, separately.

## Specific

The foreknowledge construction — known-good and known-bad command sets, failure ratios
binned into `{0..4}`, an L-method knee on the CDF of accumulated points — is this
system's, and nothing in the deck argues it is better than any other ranking. So are the
NFS command vocabulary, the ONC-RPC framing, the split into NFSv3 and NFSv4.{0,1} schemas,
and the particular Daffodil-to-C tool chain. The absolute timings are properties of one
testbed and carry no meaning transplanted; only the ratios to the no-parsing baseline are
worth quoting, and only with the workload named.

## Audit actions

- When a project rejects full recognition on performance grounds, ask for the measurement
  rather than accepting the assertion. This work is the shape the answer takes: baseline,
  full parsing, and the intermediate settings, on named operations. If nobody has measured
  it, the cost claim is folklore.
- Where a filter, guard, or gate parses only a subset of the traffic, get the subset
  written down and treat the complement as the accepted language of the protected consumer
  with no filter in front of it. Then ask whether an attacker can choose which side of the
  line to land on.
- Where the subset is chosen dynamically, find the input that moves the boundary. A
  threshold derived from traffic statistics is a control channel: whoever generates the
  traffic influences what gets checked.
- Ask what evidence would restore checking to a class currently excluded from it, and
  whether the exclusion suppresses that evidence.
- Where a grammar is compiled by more than one back end, establish which artifact was
  tested and which is deployed, and get the list of constructs the deployment back end
  does not support.
- In a bidirectional proxy, establish the failure disposition for each direction
  separately.
- Refuse frequency-plus-error-history as an ordering for where to add recognizers, and ask
  for the ordering by distance from the trust boundary instead.

## Rules

**Rule 2**, deliberately traded away: below-threshold commands are forwarded to the NFS
server without being recognized, and the amount traded is the dial. **Rule 3** twice, both
by construction rather than by accident: the guard's accepted language and the NFS
server's differ by whatever was not parsed, and the `sbt`-tested DFDL parser and the
C-converted deployed parser differ by whatever the converter does not support. **Rule 1**
only in passing — writing the ONC-RPC and NFS grammars as DFDL schemas puts the accepted
language in a declared artifact rather than in code.

## Limits

- Slides only, with no accompanying paper in this corpus. Method details behind the points
  update and the below-threshold path are not recoverable from them; two formulae on
  slides 13 and 15 did not survive text extraction and are described here only as far as
  the prose goes.
- The performance table is one protocol version (NFSv4.0), three operations, ten runs
  each, and no dispersion figures — no variance, no confidence intervals, no percentiles.
  Round trips were timed with Wireshark, which measures the wire and not the guard.
- The three scenarios are directory list, file read, and remove-plus-write. No large-file,
  concurrent, or high-connection-count workload was tested, and NFSv3 was not measured at
  all despite a parser existing for it.
- Foreknowledge was not run before the timed tests, so "50% parsing" and "min parsing" are
  dial settings rather than outcomes of the ranking mechanism actually operating. The
  measurements therefore price *parsing less*, not the Pareto scheme.
- No security evaluation of any kind. No attack was attempted against the threshold, no
  vulnerability was found or prevented, and adaptive-adversary testing is listed as future
  work. Nothing here supports a claim that the scheme catches attacks; it supports only
  the claim that parsing less is faster.
- The 44.6% mean overhead is specific to a DFDL-generated, C-converted parser in a
  user-space interception daemon. It is not a general cost of recognition, and quoting it
  as such would overstate it.

## Existing coverage

- `shotgun-parsers.md`, recipe 6 ("front it with a validating recognizer"), currently
  carries Mongrel as evidence that the pattern can be a performance win, with three
  constraints on the recommendation. This deck supplies the cost side of the same recipe
  and a fourth thing to say: measure it, because it can be 44.6%.
- `filters-and-detectors.md` has the accept-set relation, the enumerable gap list, and
  "fail closed". A filter that skips messages by policy is a new entry in that gap list —
  distinct from the encodings, versions, recovery, resource-limit and dispatch gaps
  already there, because it is intentional and its size is a tuning parameter.
- `parser-combinators.md` names DFDL among the data-definition languages and has
  "'Verified' is a scoped claim; find the scope", including "which artifact is deployed?".
  The Daffodil-to-C gap is a plain instance, and DFDL/Daffodil appears nowhere else in the
  tree.
- [[brady-data-mediation-2021]] is the same authors' earlier design and was judged not to
  clear the bar for lack of measurements. This deck adds the measurements but only for the
  parse-less-is-faster claim, and leaves the ranking mechanism's security value
  unevaluated; the note's critique of frequency-based ranking still applies, with an
  error-history term added that does not fix it.
- `session-languages.md` is where the NFS-over-ONC-RPC framing would sit if anything here
  bore on it; nothing does.
- Not covered anywhere: a measured cost of front-end recognition, selective parsing as an
  intentional filter gap, an attacker-influenceable threshold deciding what gets checked,
  and the evidence-suppression feedback loop in error-driven check selection.
