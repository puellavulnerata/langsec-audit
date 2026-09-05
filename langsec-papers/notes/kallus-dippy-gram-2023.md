# kallus-dippy-gram-2023

## What it is

Ben Kallus and Sean W. Smith of Dartmouth (the companion deck adds James Utley) present
`dippy_gram`, a grammar-aware, coverage-guided differential fuzzer, and apply it to six
URL parsers written in Python: `urllib3`, `rfc3986`, `yarl`, `Hyperlink`, `furl`, and
CPython's own `urllib`. The paper is explicitly preliminary — Section 5 is titled "Next
Steps" and says the results "cannot be considered complete." The framing is that URL is
defined by two standards that do not agree, that a culture of permissiveness sits on top
of that, and that the resulting differentials are dense enough that a fuzzer comparing
*parsed field values* rather than exit codes finds them quickly. The technical
contribution over NEZHA is threefold: grammar-based mutations, comparison of program
stdout rather than only exit status, and minimization-based deduplication so the output is
small enough to triage. Six of the seven or so bug classes discussed are shown as tables
of how each parser splits one short malformed URL into scheme, userinfo, host, port and
path.

## Claims and figures

**The standards conflict, structurally (Section 2.1, Section 4.2).** URL is defined by
IETF RFC 3986 plus its IRI extension RFC 3987, and by the WHATWG URL Living Standard,
which "states explicitly that it exists to obsolete the RFCs" while the IETF maintains RFC
3986 is current. The primary distinction is that WHATWG defines error handling for
malformed URLs and the RFC leaves it to the implementer. Section 4.2 gives the sharp case:
RFC 3986 defines a port as a string of zero or more ASCII digits; WHATWG additionally
requires the value not exceed 65535. So "an RFC-compliant parser is necessarily in
violation of the WHATWG standard, and vice-versa." Kallus and Smith note that many parsers
additionally target partial compatibility with both, or backwards compatibility with
obsolete RFCs.

**Absolute and relative URLs cannot be told apart (Section 2.2).** Both forms are
specified, both are useful to accept — a browser address bar accepts both — but "the union
of their grammars is ambiguous, so one cannot reliably be distinguished from the other."
The worked pair is `tel:911` (scheme `tel`, path `911`) against `localhost:911` (host
`localhost`, port 911), which have the same shape and different intended readings.

**Method (Section 3, Algorithm 1).** Generational fuzzer. Seed corpus is 200 URLs from
WebKit's test suite. Each generation runs every input against every target, traces each
run with `afl-showmap`, and hashes the collection of per-target edge sets — NEZHA's fine
path δ-diversity. If that hash was seen before the input is dropped. Otherwise two
differential tests run: an **exit status differential**, where the input is accepted by at
least one parser and rejected by another, and an **output differential**, where every
parser accepts but they assign different values to the URL's fields. Either is reported;
if neither fires, the input is mutated into the next generation. Unlike NEZHA,
differentials contributing no new δ-diversity are discarded, because "duplicate
differentials clutter the fuzzer's output." Four mutations: random byte replacement,
deletion, insertion, and parse subtree replacement (the deck adds parse subtree
duplication).

**The ground-truth-grammar dilemma (Section 3).** Grammar mutations require the input to
parse under the fuzzer's own grammar. If that grammar is too permissive, grammar-mutated
URLs "do not exhibit sufficient structure"; if too rigid, grammar mutations apply only
when the input is already particularly well-formed. They implement the full RFC and
acknowledge that a permissive superset of it would be the better choice.

**Scheme parsing (Section 4.1, Tables 1 and 2).** Both standards define a scheme as ASCII
alphanumerics plus `+`, `-` and `.`, with an alphabetic first character. On
`.://example.com` all six parsers accept without error: CPython, `yarl` and `Hyperlink`
read scheme `.` and host `example.com`; `furl` returns a URL object with every field
empty; `rfc3986` correctly rejects the leading period as a scheme and falls back to a
relative URL with path `.://example.com`, which also violates the RFC because the first
segment of a relative path may not contain a colon; `urllib3` reads host `.` and path
`//example.com`. Because `urllib3` forbids periods in schemes at all, it uniquely
misparses `e.vil://go.od` as host `e.vil`, path `//go.od` where the other five read scheme
`e.vil`, host `go.od` — "may have the potential for application to an open-redirect attack
because of its ability to cause urllib3 to misinterpret the host." The deck shows the same
shape as `evil.com://good.com`.

**Port parsing (Section 4.2, Tables 3 and 4).** `urllib3` claims RFC 3986 compliance but
also enforces the WHATWG 65535 ceiling, with a regular expression that does not account
for leading zeros; a port padded with leading zeros past five characters is therefore
*erroneously rejected*. On `http://example.com: +8_0`, CPython, `Hyperlink` and `rfc3986`
all report port 80. The cause is that each validates the port by handing it to Python's
built-in `int`, and `int` "accepts much more than numeric ASCII strings": it strips
whitespace from either side, removes underscores between digits, and permits a leading `+`
or `-`. Kallus and Smith conclude this "makes URL port numbers a prime location for
newline injection." `int` also accepts some Unicode digits, and on
`http://example.com:1۰`, CPython, `Hyperlink`, `furl` and `rfc3986` all report port 10 —
U+06F0 and U+0660 are Unicode digits that are visually similar to a period. `furl` does
guard the port string before conversion, with `str.isdigit`, but that method is
Unicode-capable, so the guard's accept-set is wider than the thing it guards and Unicode
digits pass anyway.

**Host parsing (Section 4.3).** Both the RFC and WHATWG forbid the pipe character in a
host. All six parsers accept `http://|.com` with host `|.com`. The deck adds a case the
paper does not have: `http://[::1]example.com`, where CPython returns host `::1` and every
other parser rejects — trailing bytes after a bracketed IPv6 literal are simply dropped.

**Path parsing (Section 4.4, Table 5).** WHATWG permits both backslash and forward slash
as path separators; the RFC permits only forward slash. On `http://e.vil\@go.od`, CPython,
`yarl`, `Hyperlink` and `furl` read userinfo `e.vil\` and host `go.od`; `rfc3986` reads
host `e.vil` and path `%5C@go.od`; `urllib3` reads host `e.vil` and path `/%5C@go.od`.
Both standards prohibit backslash in userinfo and many parsers do not enforce that. This
differential was already known before `dippy_gram` rediscovered it and carries at least
one CVE, CVE-2021-32786. The table also shows `rfc3986` and `urllib3` percent-encoding
automatically: WHATWG says when a character is to be percent-encoded and the RFC leaves
that to each parser. Normalization differences in capitalization, Unicode, and
path-component resolution are described as widespread but not tabulated.

**Injection context (Section 4).** "Because URLs are often embedded into other protocols,
injection into URLs of control characters for other protocols, such as CRLF for HTTP, can
amount to significant security vulnerabilities. Thus, even seemingly harmless URL parsing
bugs may have security-related consequences in the right context."

**Reported and fixed (Section 4, and the deck).** The paper says two bugs were patched in
CPython, one in `rfc3986`, one in `urllib3`, with many others under review. The deck gives
larger and differently-shaped numbers: `urllib3` — 4 reported, 2 patched by the authors
and 2 by others, one earning a \$300 bounty; `rfc3986` — 3 reported and patched; CPython —
3 reported and patched with another underway. Bugs in `yarl`, `furl` and `Hyperlink` were
reported but the pull requests had not merged. The deck also records that the authors were
"writing a proposal to deprecate CPython's URL shotgun parser and replace it with
something more principled." The paper calls `urllib3` the second-most-downloaded package
on PyPI; the abstract and the deck both call it the most-downloaded, at roughly 350m
downloads per month.

**Deck-only machinery for triage.** Two mechanisms the paper does not describe.
*Configurable output comparators*: to avoid reporting differences that are licensed by the
specification — RFC 3986 permits a parser to ignore or reject deprecated password fields —
the equivalence relation used to compare outputs is per-target configurable, so a portion
of program output can be declared case-insensitive, say. *Minimization modules*: a
bug-inducing input is reduced, `afl-tmin`-style, by iteratively deleting byte sequences
while preserving both exit statuses and parse-tree equivalence; the minimized input's
trace is recorded and future inputs that minimize to the same trace are ignored. Bug
*composition* — bugs A and B appearing together being reported as a third bug — is
unsolved, and handled only by keeping each mutation small enough that two bugs are
unlikely to enter at once.

**Scale and portability (deck).** About 500 lines of code, ten times fewer than NEZHA. It
drives targets through `afl-showmap` rather than linking against a tracer, so it works
with any language having AFL instrumentation — `python-afl`, Kelinci, `ruby-afl` — and is
less prone to bit rot than NEZHA, which is unmaintained and no longer builds against
modern libraries. The cost is performance; rewriting against LibAFL in Rust is proposed.

**Next steps (Section 5).** Boost::URL, libcurl and libwget have been instrumented but the
output is not yet analysed, and signal-to-noise is worse there because those parsers'
permissiveness differs from the Python ones'. Benchmarking against other fuzzers is
blocked on the unsolved problem of deciding when two misbehaving inputs indicate the same
underlying bug. The fuzzer has also been pointed at Apache Daffodil's code generator
backends and found inconsistencies; HTTP request smuggling is the next target.

## Generalizes

- **Two standards for one format, neither a subset of the other, is a format-level finding
  that no implementation can fix.** The port case is the clean proof: satisfying RFC 3986
  means violating WHATWG and vice versa. Where a codebase claims to implement "the
  standard" for a format with more than one, the audit's first question is which one, and
  its second is which one every *other* component in the path implements.
  "Standards-compliant" names two different accept-sets here.
- **Validating a field by handing it to a general-purpose conversion function imports that
  function's accept-set into the format's.** Python's `int` is the instance; the shape is
  everywhere — `strtol`, `atoi`, `Number()`, `parseInt`, `Integer.parseInt`, a database's
  implicit cast. The conversion function was written to be forgiving for programmer
  convenience and its tolerances are undocumented in the format's terms. "It parsed as a
  number, so it is a valid port" is not a recognition step.
- **A guard whose accept-set is wider than what it guards is not a guard.** `furl` checks
  the port with `str.isdigit` and then converts with `int`; both accept Unicode digits, so
  the check is decorative. Whenever a validator and its consumer are two different pieces
  of code, the property that matters is the containment relation between their languages,
  not that a check is present.
- **A format whose grammar is the ambiguous union of two sub-grammars forces the parser to
  guess.** Absolute-versus-relative URL is the instance; the general form is any format
  where the code that decides *which* language the bytes are cannot decide correctly, so
  every consumer's guess is a candidate differential.
- **A differential fuzzer must compare structure, not verdicts, and it needs a declared
  equivalence relation.** The exit-status-versus-output split is the operational form of
  "compare parse trees, not verdicts." The part that is genuinely new here is the second
  requirement: because specifications license optional behaviour, a differential oracle
  that reports every difference is unusable, so someone must write down which differences
  are permitted. That written-down equivalence is itself an artifact worth having, and its
  contents are a list of places the specification allows conforming implementations to
  disagree.
- **Deduplication is the bottleneck in differential testing, not discovery.** The paper
  cannot benchmark itself because it cannot tell two reports of one bug from two bugs.
  Anyone proposing differential fuzzing as an audit remedy should be asked how findings
  will be clustered; minimizing to a canonical form and deduplicating on the minimized
  trace is the paper's answer and it is partial.
- **Grammar-guided mutation has a grammar-choice tradeoff with no free setting.** Mutating
  under the strict standard grammar confines the fuzzer to the well-formed region, which
  is the region least likely to hold differentials; mutating under a very loose grammar
  loses the structure that made grammar mutation worth doing. Recommending "grammar-based
  fuzzing" without saying which grammar leaves the important decision unmade.
- **A parser that rejects what the specification permits is a finding too.** `urllib3`'s
  leading-zero regex is a rejection bug, not an acceptance bug, and it is the kind that
  survives testing because nobody writes a zero-padded port.

## Specific

- The URL component vocabulary, the RFC-3986-versus-WHATWG divergence list, and the six
  Python parsers with their dependency relationships (`urllib3` under Requests and
  AWS-CLI, `rfc3986` under HTTPX, `yarl` under AIOHTTP, `Hyperlink` under Twisted).
- The exact tolerances of CPython's `int` — surrounding whitespace stripped, underscores
  between digits removed, leading `+`/`-` accepted, some Unicode digits including U+06F0
  and U+0660 accepted — and that `str.isdigit` is Unicode-capable. These are Python facts
  and belong in the Python file.
- CVE-2021-32786 and the backslash-in-userinfo case, which was known beforehand.
- `afl-showmap`, `python-afl`, Kelinci, `ruby-afl`, and the specific 500-versus-5000 line
  count against NEZHA.
- The per-package bug and bounty counts.

## Audit actions

- When a codebase parses URLs, establish which standard each parser in the path
  implements, and enumerate the parsers in the path: the library that validates, the
  library that fetches, the proxy, and the log or allowlist consumer. Any two that differ
  on scheme characters, backslash, userinfo, port syntax, or percent-encoding are a
  differential, and the SSRF or open-redirect filter is the usual victim.
- Grep for a port, length, count or index being validated by conversion rather than by
  recognition — `int(`, `atoi`, `strtol`, `Number(`, `parseInt`, `Integer.parseInt`
  applied to a field taken from the input. For each, write down what the conversion
  function accepts beyond the format's own definition: surrounding whitespace, digit
  separators, an explicit sign, non-ASCII digits, leading zeros, alternative bases. That
  set is now part of the accepted language.
- Where a guard function precedes a conversion, check that the guard's language is a
  subset of what the format permits, not merely that a guard exists. `isdigit`-family
  predicates in Unicode-aware languages are the standing example.
- For any field that is forwarded into another protocol — a URL placed in an HTTP request
  line, a header, a shell command, a log line — check that the parser rejects that
  protocol's control characters rather than accepting and re-emitting them. CR and LF in a
  port or userinfo are the concrete case named here.
- Test both directions of the accept-set gap. A regular expression written to enforce a
  numeric ceiling by string length is wrong on zero-padded input, and rejecting valid
  input is a finding that will not appear in any acceptance corpus.
- Where a format admits an ambiguous union of two forms, find the code that decides which
  form the bytes are and treat that decision as a parser in its own right — compare its
  decision with every downstream consumer's.
- When recommending differential fuzzing, require three things beyond "run both and
  compare": comparison over the parsed structure and not the exit code; a written-down
  equivalence relation naming the differences the specification licenses; and a
  minimization and deduplication step, without which the output is not triageable.
- When the target is an interpreted language, note that AFL instrumentation is available
  (`python-afl`, Kelinci, `ruby-afl`) so "we cannot fuzz it, it is Python" is not a valid
  objection to a differential harness.

## Rules

- **Rule 3** throughout. Every table in the paper is two or more components deriving
  different meanings from the same byte string, and the conflict is seeded in the
  standards rather than in the code: two specifications with incompatible port rules
  guarantee that conforming implementations disagree. The equivalence-relation machinery
  in the deck is the practical admission that agreement can only be tested for, and that
  even the test needs an arbitrary decision about what counts as agreement.
- **Rule 2** in the validate-by-conversion pattern: the check and the use are the same
  call, so there is no point at which the port has been recognized and after which it is
  trusted; what the code has is whatever `int` returned.
- **Rule 1** in the ambiguous union of absolute and relative URL grammars. A language that
  cannot be unambiguously decided is stronger than the job — parsing a URL — requires, and
  the paper's own observation is that no parser can reliably tell the two apart.

## Limits

- Work in progress by the authors' own statement. No benchmark against any other fuzzer or
  program-analysis tool, and Section 5 says such a comparison is blocked until duplicate
  differentials can be identified. There is no count of total differentials found, no
  runtime, no number of generations, and no corpus size beyond the 200 WebKit seeds.
- Six Python parsers. Boost::URL, libcurl and libwget were instrumented but their output
  was not analysed, and the paper says signal-to-noise there is worse.
- No exploitability is demonstrated. The open-redirect application of the `e.vil://go.od`
  differential is offered as potential; the only CVE cited, CVE-2021-32786, is for the
  backslash case that was already known. The `|` in a host and the `.` scheme are
  acceptance findings against the standards with no named victim.
- The bug counts are of reports the authors made and fixes that landed, not of distinct
  differentials the tool found. Since deduplication is unsolved the counts are
  hand-curated, and the paper and the deck give different numbers.
- No base rate. Nothing measures how often URLs of these shapes occur in real traffic, so
  none of these supports a detection rule as it stands.
- The fuzzer's own grammar is the RFC, and the authors say a permissive superset would be
  better; so the grammar-mutation results are biased toward the RFC-shaped region of the
  input space, and WHATWG-only constructs are reached, if at all, by the byte mutations.
- The reported bug classes are the ones the authors chose to write up — Section 4 says
  "The bugs fall into several categories, a few of which we discuss below" and the
  examples were hand-minimized for readability.

## Existing coverage

- `differentials.md` is the home file and already has most of the frame: "Compare parse
  trees, not verdicts" makes exactly the exit-status-versus-structure argument;
  "Canonicalization gaps" names percent-encoding, Unicode normalization, path separators
  and IDN; "Numeric edges" names leading zeros, explicit `+`, and non-ASCII digits as
  things two readers rarely agree on; "Specification ambiguity" covers SHOULD/MAY clauses
  licensing disagreement; and "Differential fuzzing" appears under *Testing for
  disagreement*. What is not there: that a format can have two competing *whole* standards
  with incompatible requirements so that conformance to one is violation of the other;
  that a useful differential oracle needs a declared equivalence relation for
  spec-optional behaviour; and that deduplication, not discovery, is the limiting step.
- `python-idioms.md` has one line under *Paths, archives, and URLs* — "`urllib.parse`
  disagrees with browsers, with `curl`, and with most proxies about userinfo, backslashes,
  and IDN. SSRF filters written against `urlparse` and enforced by something else are
  differentials by construction" — which this paper supplies the table for. Its *Integer
  conversion cost* section covers `int(s)` as a denial of service (the 4300-digit limit,
  CVE-2020-10735) but says nothing about `int`'s *accept-set*, and its grep list has
  "untrusted int conversion" aimed at the same construct for the DoS reason. The `int`
  tolerances and `str.isdigit`'s Unicode behaviour are new material for that file.
- `javascript-idioms.md` has a *URLs* section making the same point for WHATWG `URL`
  versus `url.parse` versus the proxy in front, with SSRF allowlists as the victim.
  `java-idioms.md` notes `URI` and `URL` disagree with each other and with browsers and
  proxies. The pattern is thus already stated in three language files without the
  measurements.
- `grammar-inference.md` uses URIs as its worked example of a class that defeats
  identification in the limit, citing Curley and Harang; that is about learning URL
  grammars, not about parsers disagreeing, so it does not overlap.
- `shotgun-parsers.md` has the argument that persistent fuzzing yield in one subsystem is
  evidence of a shotgun parser rather than of a good fuzzer — which is the frame for the
  deck's proposal to deprecate and replace CPython's URL parser rather than patch it
  further.
- Nothing in the tree currently covers URL as a format in its own right; there is no
  `url-format.md`, and the material is distributed across the language idiom files and
  `differentials.md`.
