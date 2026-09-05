# filardo-capabilities-2016

## What it is

Nathaniel Wesley Filardo (Johns Hopkins) reviews the Sandstorm project's published list
of "security non-events" — CVEs the project claims its architecture mitigated before
anyone found them — and asks what the langsec community should take from it. Sandstorm
is a capability-based hosting system for web applications in which each *grain* is one
instance of one application, usually holding a single document, running under private
mount and network namespaces with seccomp-bpf filtering and no channel to the outside
world except a Cap'n Proto socket to a supervisor. Filardo walks the CVE list, classifies
each with MITRE CWE, and argues two things. The narrow claim is that fine-grained
capability-mediated sandboxing shrinks what a langsec bug buys an attacker, often to
nothing. The broad claim is the one aimed at this audience: a capability discipline turns
authorization from a decision about names into a syntactic property of requests — "every
well-formed request which can be stated is authorized" — so the authorization check
becomes recognition. It is a research report, not an experiment: no system is built or
measured here, and no format is parsed.

## Claims and figures

**The sample.** Twenty application CVEs, from four applications ported to Sandstorm —
Etherpad, WordPress, Roundcube, Tiny Tiny RSS — covering 2014 and 2015, with WordPress
restricted to CVEs scoring 6 or more out of 10 for severity. Separately, 27 of the 224
Linux kernel CVEs reported between 2014 and 2016, the remainder "presumed... simply not
evaluated" (Introduction). Sandstorm's own claim, which Filardo affirms, is "95% of
(application) security issues automatically mitigated, before they were discovered."

**The tally**, tabulated on slide 12 of the companion deck and worked case by case in the
paper: of the 20, only one — a stored XSS — was not fully mitigated. All 4 path traversals
were mooted. Of 3 code injections, 2 required write access to the grain and the third
occurs in grains that are typically unshared. The 3 authentication and 2 authorization
bugs were eliminated because the supervisor owns both functions. Of the 27 kernel CVEs, 24
were completely obviated by seccomp-bpf system-call filtering and 3 remain possibly
applicable: CVE-2014-9090 and CVE-2014-9322 (CWE-755, improper handling of exceptional
conditions) and CVE-2016-2069, an exotic use-after-free. Filardo's comment on those three
is the load-bearing one: they are "fundamental problems in the kernel's state machine and
no user-land mitigation is possible" (Section II-D4).

**Ambient authority** is defined (Section I-A) as authority granted implicitly and
exercised without explicit justification, with POSIX as the worked example: any process
may `sbrk`, and any process may open a file named relative to the system-wide root.

**Why path traversal is a langsec bug** (Section II-D1). The mechanism is the naming API,
not the string handling. An absolute path names an object relative to an implicit,
omnipresent root; even `openat` is specified to interpret an absolute path relative to
that root rather than to the supplied `dirfd`; and every directory carries a `..` that
cannot be removed, so the only way to prevent its traversal is to forbid search of the
directory or its parent entirely. Filardo's conclusion: "The design of the POSIX API,
with its lack of confining operations, all but ensures that parsing bugs are security
vulnerabilities." The counter-design he sketches in a footnote is confinement relative to
an explicitly held cursor, with no `..` in the filesystem at all.

**The CVEs, as worked examples** (Sections II-D and III-B):

- **CVE-2015-0933** (ShareLaTeX): unrestricted LaTeX `\include` yields arbitrary
  server-side file reads. Filardo notes CWE has no designator for directive-based file
  reads and CWE-22 is merely the least bad fit.
- **CVE-2015-3297** (Etherpad): backslash-to-slash replacement, an attempt to reconcile
  platform separators, performed *after* the containment check — CWE-180, "Incorrect
  Behavior Order: Validate Before Canonicalize."
- **CVE-2015-4085** (Etherpad): a client-controlled suffix concatenated to a server
  prefix with only the *first* occurrence of `..` eliminated and no validation —
  CWE-182, "Collapse of Data into Unsafe Value."
- **CVE-2015-3309** (footnote 21): a follow-up to the first, an incomplete fix that
  missed identical code elsewhere in the same software.
- **CVE-2015-5382 / CVE-2015-8794** (Roundcube): "an inadvertent implementation of cat" —
  an authenticated user names an arbitrary absolute path and the server returns its
  contents, including other users' mail.
- **CVE-2015-2298** (Etherpad): exporting a pad by its server-side identifier exported
  every pad whose identifier *contained* the requested one as a substring, regardless of
  the requester's authority. Filardo reads it as a failure to normalize input into a
  lookup so that it matched exactly rather than by substring, and then says he prefers to
  call it a missing authorization check.
- **CVE-2014-5203** (WordPress): CWE-502, deserialization of untrusted data, because the
  integrity check ran *after* deserialization — CWE-354 — using MD5, CWE-327.
- **CVE-2015-0934** (ShareLaTeX): command injection through back-quotes in file names.
- **Tiny Tiny RSS blind SQL injection**, no CVE assigned, giving an authenticated user
  complete control of the server.
- **CVE-2015-9038** (WordPress): an unauthenticated attacker induces WordPress to make
  HTTP requests of itself; WordPress recognizes loopback connections and endows them with
  extra rights "merely by virtue of their source." Filardo's rule: applications should not
  grant ambient authority to loopback connections, and should instead require an explicit
  token asserting administrator origin.
- **CVE-2014-0166** and **CVE-2015-9037** (WordPress): PHP type juggling in comparisons,
  where an MD5 output could be coerced and compared incorrectly — CWE-187, "Partial
  Comparison." Filardo's aside is that the feature "could not have been better designed to
  produce LangSec issues."
- **CVE-2015-5383** (Roundcube): log files readable by unauthenticated users, and the log
  occasionally contains authentication cookie text — CWE-532 and CWE-117.
- **CVE-2015-1433** (Roundcube): stored XSS in the display of email, "correctly listed as
  not mitigated at all."

**The mechanism of the broad claim** (Section III-A). The supervisor stamps each request
with an `X-Sandstorm-Permissions` header derived from the capabilities the requester
holds, generated by Sandstorm's HTTP bridge from the Cap'n Proto encoding of the request;
the client cannot influence it, because a client-supplied header would not transit the
bridge. Its format is a comma-separated list of alphanumeric identifiers, "designed to be
easy to unambiguously parse" (footnote 34). The application's only check for a mutating
request then becomes syntactic: does this request carry the header asserting write? If
not, the request is not well-formed and can be aborted as such.

Filardo names the audit opportunity that follows: structure the application and its API so
that the rights a request requires can be deduced *from the request*, then compare that
against the rights the supervisor asserted — "it may be possible to verify that all code
paths leading to SQL INSERT statements first check the trusted Sandstorm headers." He
notes REST conventions already approximate this, with POST and PUT for mutation, GET for
reads, and paths like `/admin/` for elevated rights.

**Opaque references** (Section III-B). Sandstorm's sharing URLs are long random
bit-strings — "the computational approximation of the infinite formal language of § I-B,
and their opacity ensures an absence of LangSec bugs such as path traversals." The
supervisor alone maps them back to capabilities, and is the only component that checks
validity and revocation. Cap'n Proto goes further (footnote 16): live capabilities are
rendered on the wire as bare integers with no structure or meaning to anyone but the
peer, each end holding a table mapping wire representations to pointers, so a live
capability cannot be transferred without the active participation of the other end.
Merely knowing the bytes of a capability's representation is not sufficient to use it
(footnote 32).

**CSRF read two ways** (Section IV-B1). As a langsec bug: an application with open
channels must ensure that multi-stage communication "recognizably bind[s] together the
client's next answer to the application's previous response," and so "CSRF protection
amounts to a recognizer of requests that are authorized to convey a user's authority." As
a capability failure: the attacker converts a byte sequence into a capability they should
not hold, and the standard mitigation — a cryptographically random nonce echoed back — is
what a capability system does by construction. Sandstorm's substitute is a
cryptographically random hostname per session, expired quickly, with a session cookie
authorizing access to it. The honest version, from the deck: this is "not as good as if
the application didn't have bugs" and only raises the bar to an attacker who can see
client traffic, since hostnames leak in clear text through DNS and TLS SNI.

**Two web-platform observations** (Section IV-B2). CSP works because response headers are
specified fully by the application while the response body mixes text from many sources —
the policy travels on a channel the attacker's content cannot reach. Subresource Integrity
exists because http and https have no mechanism binding a URL to the expected response
body, so a name is not bound to content and the loss of that binding is leverageable into
code injection.

**Granularity is an editorial decision** (Section II-C). What constitutes a grain is up to
the application author or packager, and the mitigation results follow entirely from it:
for ShareLaTeX and Etherpad each document is its own grain, so a user exploiting a path
traversal reaches only the document they already had write access to and the read-only
application software. Filardo states the boundary plainly: "sandboxing cannot eliminate
the burden of correctness within a grain," and applications that continue to maintain
differing permissions for different subsets of agents and objects continue to be at risk.

**The CWE critique** (Section V). Many CWE entries "are predicated on the existence of
structured, malleable remote references, such as exposed local file paths. By reinforcing
the notion that the problem is merely in how these references are filtered, we worry that
CWE encourages perpetuation of dangerous designs rather than proposing alternatives which
cannot, by construction, suffer from these flaws."

## Generalizes

- **Authorization can be made a recognition problem, and where it has not been, that is
  the finding.** Where a request names its target with a structured identifier the
  receiver must canonicalize and then check against a policy, correctness requires the
  canonicalizer and the policy to agree about the identifier language — Rule 3, and not
  establishable by argument. Where it names its target with an unforgeable token the
  receiver looks up in a table, there is nothing to canonicalize and the check is
  membership. The audit question at any trust boundary where a resource is named: is the
  authority to reach it carried *in* the request, or is it a property of the process that
  the request merely selects against?
- **Ambient authority is why a parsing bug becomes a privilege escalation.** The finding
  to write is not "this path check is wrong" but "this path check is the only thing
  between an attacker-controlled string and every file this process can open." The
  mitigation and the parser bug are separable, and reporting only the second leaves the
  generator of the next one in place.
- **Opaque handle plus receiver-side table is the strong form of "make references opaque
  to the recognizer."** Cap'n Proto's integers mean nothing outside the connection state:
  they cannot be forged from bytes, they cannot be understood by an intermediary, and they
  cannot be transferred without both ends participating. Any wire reference that a
  recipient must *interpret* rather than *look up* is a parser with a security decision
  attached.
- **Two named canonicalization findings worth reusing verbatim.** Validate-before-
  canonicalize (CWE-180): the check ran on a representation that the code then changed.
  Collapse-into-unsafe-value (CWE-182): a single-pass removal of a dangerous substring,
  where the removal creates a new occurrence. Both are concrete shapes of the
  canonicalization gap.
- **A lookup that matches a superset of the intended key is a recognizer accepting too
  much, in code nobody calls a parser.** Substring where exact was meant, prefix where
  whole was meant, case-insensitive where exact was meant. Grep for the comparison, not
  for the parser.
- **An integrity check performed after deserialization is a Rule 2 violation with a CWE
  number**, CWE-354 sitting inside CWE-502, and it is worth citing by number because it
  routes an ordinary-looking review finding to the structural argument.
- **Source address as authorization.** Treating loopback, an internal network, or "another
  component of the same system" as conferring rights is the transport-level instance of
  authentication-not-being-recognition, and CVE-2015-9038 is the exploit: the application
  can be induced to make the privileged request itself.
- **CSRF belongs in the session-language chapter, not a web-specific one.** The protocol
  provides no construct binding a request to the response that authorized it, so the
  session language admits sequences the designer never intended, and the mitigation is a
  recognizer over sequences. This is the same shape as any protocol where message *k* is
  acceptable only because of what the peer said at *k-1* and nothing in the message
  carries that fact.
- **The system-call interface is an input language and a syscall filter is a recognizer
  for it.** Filardo's phrasing — the sandbox is "a dramatic reduction in the power of the
  language that the application speaks with the system," producing "a dramatically simpler
  kernel-side protocol state machine" — is Rule 1 applied one layer down. Report the
  filter's accept-set against what the application actually needs, and note what it cannot
  reach: the three surviving kernel CVEs are state-machine bugs *inside* the permitted
  set, which is exactly the class a syntactic filter cannot address.
- **Blast radius is a reportable quantity.** The measurement Filardo actually makes is not
  whether a bug exists but what authority exploiting it gains, and the answer is a
  function of how the system was partitioned. A finding that says what an exploit
  reaches is more useful than one that says the bug is there.

## Specific

- Sandstorm's own mechanics: grains, the powerbox, sharing URLs,
  `X-Sandstorm-Permissions`, per-session random hostnames, the supervisor socket,
  namespaces, seccomp-bpf, and the union-of-rights rule when a user holds several
  capabilities to one grain.
- The particular CVEs and the applications they were found in.
- PHP type juggling, which is a hazard of one language's comparison operator; the corpus
  has no `php-idioms.md` for it to land in.
- CSP and SRI as web-platform mechanisms, though the reason each works generalizes.
- The Cap'n Proto wire encoding, as distinct from the pattern it instantiates.

## Audit actions

- For every resource named across a trust boundary, classify the identifier: structured
  and interpreted by the receiver, or opaque and looked up. For the first, find the
  canonicalizer and the policy check and establish they operate on the same
  representation; for the second, there is nothing to check, which is the point.
- Enumerate the ambient authority available to the component: what can this process reach
  without presenting anything? Filesystem root, loopback, the database's full schema, an
  internal API that trusts its callers. Then, for each langsec finding, state what it
  reaches through that ambient authority — that is the finding's real severity.
- Grep for authority decided by connection origin: comparisons against `127.0.0.1`,
  `::1`, `localhost`, RFC 1918 ranges, `X-Forwarded-For`, and any `is_internal` predicate.
  Each is a claim that the transport authorized the request.
- Grep the canonicalize/check pairs for ordering: a normalization, decode, replacement or
  `realpath` call textually after the validation it is supposed to feed is CWE-180.
- Grep for single-pass substring removal on paths and identifiers — one `replace`, not a
  loop to a fixed point — which is CWE-182.
- Grep deserialization entry points for the position of the integrity check relative to
  the decode, and report the decode-then-verify order as a Rule 2 violation.
- Grep lookups for substring, prefix, and pattern comparisons where an identity
  comparison was meant: `LIKE`, `contains`, `indexOf`, `startsWith`, `=~` against an
  identifier.
- Where an application receives authorization as trusted metadata from a supervisor,
  gateway or mesh sidecar, check that the metadata cannot be spoofed by a client-supplied
  header of the same name, and that its format is unambiguous. Then check the converse:
  can the rights a request requires be deduced from the request? If they can, a
  mechanical check that every mutating code path consulted the assertion becomes possible,
  and its absence is worth recommending.
- Where a syscall filter, capability set or namespace configuration exists, treat it as a
  recognizer: what is its accept-set, is it derived from what the application needs or
  from what happened to break, and what remains reachable inside it?
- For a protocol with multi-step flows, ask what binds a request to the response that
  authorized it. If nothing does, the session language admits forged continuations,
  whether or not anyone calls it CSRF.

## Rules

- **Rule 1** is the paper's centre, in two places: reducing the language the application
  speaks to the kernel (seccomp, namespaces, one socket), and reducing the language in
  which authorization can be expressed, from arbitrary structured names to unforgeable
  tokens. Both are power removed from the attacker's reach.
- **Rule 2** covers CVE-2014-5203 directly — the integrity check after deserialization —
  and the validate-before-canonicalize family, where the accept decision was made on
  something other than what was used.
- **Rule 3** covers the canonicalizer-versus-policy disagreement, the substring lookup,
  and the loopback trust: in each, two components disagree about what an identifier or a
  connection means.

## Limits

- **This is not an independent evaluation.** The CVE list is Sandstorm's own "security
  non-events" page, at the revision of 16 March 2016 (commit 1a06f547), assembled by the
  project to support its own marketing claim. Filardo reviews and affirms it; he does not
  sample independently, and he says so.
- **Selection is filtered and stated.** Four applications, 2014–2015 only, WordPress only
  at severity 6 or above. The kernel figure is 27 of 224 CVEs with the remainder assumed
  unevaluated, so 24 of 27 must never be quoted as 24 of 224.
- **n = 20.** Every per-class figure is a handful of cases: four path traversals, three
  code injections, five authentication and authorization bugs, one XSS. No confidence
  interval is possible and none is claimed.
- **"Mitigated" frequently means the attacker already held the authority the bug grants.**
  Under Sandstorm a ShareLaTeX grain holds one document; a user who can insert an
  `\include` directive already had write access to that document and there is nothing else
  in the grain. That is a fact about how these applications were packaged, not a property
  of the vulnerabilities, and Filardo says as much.
- **The result is contingent on a partitioning that may not be available.** Davros, an
  entire file store in one grain, is named as the other extreme and not analysed. There is
  no measurement of how often single-object grains are achievable, no porting-cost data,
  and no performance or usability data of any kind.
- **The powerbox** — the finer-grained per-object sharing the forward-looking argument
  leans on — was used by no application on the market at the time and is explicitly
  excluded from consideration.
- **Stored XSS is not mitigated at all**, and Filardo judges that "there appears to be
  little possibility of automatic, external mitigation" for non-reflected XSS given the
  design of the web platform. Non-reflected CSRF has the same status.
- **The anti-CSRF hostname trick is defeated by an on-path attacker**, since hostnames
  leak through DNS and TLS SNI; Filardo calls it a failsafe rather than a solution.
- **The union-of-rights convenience raises confused-deputy risk**, acknowledged in
  footnote 30 and not evaluated; the mitigation offered is that humans exercise better
  judgement than software agents, which is an argument rather than a result.
- **Nothing here is a parser result.** No format is analysed, no grammar written, no
  corpus parsed, no differential found. The paper's value is architectural.
- **Filardo uses "weird machine" loosely** — for an application's map from requests to
  authority — in a way that does not meet the skill's three-ingredient test. Do not adopt
  that usage.

## Existing coverage

The corpus has almost nothing on this material, which is the strongest argument for
taking some of it:

- Grepping `references/` and `SKILL.md` for `capabilit`, `ambient`, `confused deputy` and
  `CSRF` returns nothing relevant — the three `capabilit` hits are "capability flags,"
  "a capability to recommend" and "no attacker capability is needed," all unrelated.
- `format-design.md` (Authentication is not recognition) is the nearest existing
  treatment, covering trust conferred by channel, by sender identity and by layer, which
  is where the loopback case belongs; and item 2 of its recommendation list, "remove the
  offsets and cross-references, or make them opaque to the recognizer," is the nearest
  thing to the opaque-handle argument, stated for artifact formats rather than for
  requests.
- `differentials.md` (Canonicalization gaps) names `..` segments and the decode-once rule,
  and gives the safe direction, but neither CWE-180 nor CWE-182 appears by shape or by
  number.
- Path traversal is handled format-locally and nowhere generally: `zip-format.md` (Zip
  slip), `multipart-format.md` (filename handling), `java-idioms.md`, `python-idioms.md`
  and `perl-idioms.md` each give their language's spelling.
- `session-languages.md` has no CSRF entry, and its flaw-class list does not include "no
  construct binds a request to the response that authorized it," which is the general
  form. Its structural fix — one automaton consulted before any handler runs, with tests
  separated from effects — is the shape Sandstorm implements at the supervisor.
- `parser-combinators.md` mentions seccomp only as a resource bound; nothing in the tree
  treats the syscall interface as an input language.
- `reporting.md` has calibration rules but no blast-radius framing and no counterpart to
  the CWE critique — that findings framed per-weakness-class perpetuate the design that
  generates the class.
- `weird-machines.md` is where the paper's loose use of the term would collide with the
  skill's stricter test, and the note above is the warning.
