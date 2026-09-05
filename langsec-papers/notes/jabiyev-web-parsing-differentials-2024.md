# jabiyev-web-parsing-differentials-2024

## What it is

An invited-talk deck (57 slides) in which Bahruz Jabiyev surveys his line of work on
parsing differentials in the multi-tier web. The framing is that a request to a modern
site is parsed several times before it reaches the application — CDN, load balancer,
cache, reverse proxy, origin — and that every pair of adjacent tiers is a chance for two
parsers to disagree about the same bytes. Four projects are covered: T-Reqs, a
grammar-based HTTP fuzzer that finds body-framing discrepancies and the request-smuggling
attacks they enable (ACM CCS 2021); guided differential fuzzing extended to the whole
request, including the URI (USENIX Security 2022); Untangle, which uses those
discrepancies to fingerprint every server in a chain rather than just the outermost (NDSS
2024); and ongoing work bypassing web application firewalls by mutating the request
envelope rather than the payload. The deck is a survey of published results and one
unpublished result; it carries the headline numbers and the attack shapes but not the
methods behind them.

## Claims and figures

- **Request smuggling as a framing differential** (slides 6–13). The mechanism is the
  proxy and the origin choosing different length authorities: `Content-Length` against
  `Transfer-Encoding: chunked`, with the deck's variants being an extra `Content-Length`
  alongside a chunked encoding, and `Transfer-Encoding: ;chunked` — a chunk-extension
  semicolon planted so that one tier sees a recognized encoding name and the other does
  not. The smuggled remainder becomes the prefix of the next request on the connection.
  Attacks and affected sites named: response queue poisoning (Google, Atlassian), request
  hijacking (Trello, Slack), web cache poisoning (PayPal). "TLS does not help."
- **T-Reqs** (slides 14–18) is a grammar-based HTTP fuzzer mutating the request line, the
  headers and the body, tested against Apache httpd, NGINX, Apache Tomcat, Apache Traffic
  Server, HAProxy, Squid, Varnish, Akamai, Cloudflare and CloudFront. Request-line
  mutation categories: distorted protocol (`GET / PTTP/1.1`), mangled method (`. /
  HTTP/0.9`), method-version combination (`DELETE / HTTP/0.9`), and multiple mutations
  (`GET / HTT P//1.1`). The claim slide: "Body parsing discrepancies are quite common, and
  they may lead to fundamentally new cyber attacks."
- **Vendor response** (slides 21–22): Apache Tomcat and Apache Traffic Server assigned
  CVEs, NGINX implemented hardening, CloudFront "discovered holes in their defense",
  Akamai coordinated a response, and ATS developers added T-Reqs to their own toolset.
  But: "Some of them took months to fix, some were not fixed at all."
- **URI discrepancies** (slides 24–31), from guided differential fuzzing over Apache httpd
  2.4.54, NGINX 1.22.1, H2O 2.2.6, ATS 10.0.0, HAProxy 2.7.1 and Envoy 1.24.1. Two worked
  inputs, with per-server outcomes:
  - `GET http: H/1` — Apache rewrites the target to `/`; NGINX resets the connection; H2O
    and HAProxy and Envoy return 400; ATS rewrites to `/http:`.
  - `GET /%2f H/1` — Apache returns 404; NGINX rewrites to `/`; H2O, ATS, HAProxy and
    Envoy
    forward `%2f` unchanged.
  - **Cache poisoning**: `GET %2fhome` misses the cache, the origin 404s, and the 404 is
    cached under the decoded key `/home`, so subsequent legitimate requests for `/home`
    are served the 404.
  - **Access-control bypass**: a proxy returns 403 for `GET /admin` but forwards
    `GET http:/admin` unchanged, and the origin normalizes it back to `/admin` and serves
    the page. The deny rule and the routing decision are made by different parsers.
- **Untangle, multilayer fingerprinting** (slides 35–41). Exploits target specific servers
  and versions, so the attacker must first learn what is behind the proxy; OWASP
  recommends a reverse proxy "to create an additional layer of security" against
  fingerprinting, and "in fact, Nmap and others usually tell only the first layer."
  Untangle triggers an error response from each layer in turn by sending a request that
  one tier forwards and the next rejects, using T-Reqs to build a request database for
  **13 popular servers**, and was evaluated over **756 distinct three-layer server
  combinations**, identifying the server correctly **100% of the time in the first layer,
  90.3% in the second, and 50.7% in the third**. The distinguishers include the error page
  bodies themselves (slide 37 shows Apache, NGINX — which prints `nginx/1.25.4` — Tomcat
  and Caddy 400 responses, all distinct) and probes like `POST\r /abc HTTP/1.1`, `POST
  /a\rbc HTTP/1.1`, and `POST /a\x7fbc HTTP/1.1`.
- **The WAF bypass** (slides 45–53, ongoing work). The traditional bypass disguises the
  payload — encoding, obfuscation — and is "barely effective as WAFs are well aware of
  these methods." The new method leaves the payload untouched and mutates *the rest of the
  request body* in a complex content type, so that "WAF fails to parse the request body
  (due to mutations) and forwards" while the "web application framework parses (despite
  the mutations) and executes." Tested against AWS, Azure, Cloudflare and Google Cloud
  WAFs, and Java Spring Boot, PHP Laravel, Node Express and Python Django, over three
  content types: `multipart/form-data`, `application/json`, `application/xml`. The worked
  example is a `Content-Type: multipart/form-data;boundary ="ABC"` — a space between the
  parameter name and its `=`, with the value quoted — which Cloudflare's WAF does not
  parse and Express does.
- **The content-type upgrade** (slide 52). A study of the form submissions of 100 websites
  found **more than 70% use `application/x-www-form-urlencoded`**, and **more than 90% are
  convertible to `multipart/form-data`** — the same form data, resubmitted under a content
  type with a much larger parsing surface, accepted by the application anyway.
- **Future directions** (slide 55): the same technique against DNS and SMTP, against
  service meshes, and against "behavior discrepancies (e.g., connection, erroring)" rather
  than parse-result discrepancies; and formal methods as an alternative search technique.

## Generalizes

**A parsing differential between a filter and its consumer does not require hiding the
payload; breaking the envelope is enough.** This is the sharpest transferable idea in the
deck and it inverts how filter evasion is usually modelled. The attacker does not need the
filter to misread the payload — only to fail to reach it, while the consumer reaches it
anyway. Any filter that forwards what it cannot parse has this bypass, and its size is the
set of inputs the consumer's parser accepts and the filter's rejects. `filters-and-
detectors.md` already says fail closed; this is the attack that makes fail-open concrete,
and the report wording it licenses is stronger: an unparseable message is not a message
the filter approved.

**The attacker chooses which parser both sides run.** The content-type finding generalizes
past WAFs and past HTTP. Where an endpoint accepts several encodings of the same data, the
attacker picks the one with the largest parsing surface and the weakest support in the
inspection tier, regardless of what legitimate clients send. The audit action follows
directly: enumerate the content types, encodings, and transfer encodings the consumer will
accept, compare against the ones the real client population actually sends, and treat the
difference as attack surface that costs nothing to remove. Over 90% of the studied forms
could be re-sent as multipart when 70% were sent as urlencoded; that gap is a
configuration choice, not a requirement.

**Normalization performed after the security decision is a bypass generator.** The
`http:/admin` case is the canonicalization gap in its most damaging arrangement: the tier
holding the policy sees one path, the tier serving the content sees another, and the
transformation happens between them. `differentials.md` gives the rule — decode once,
canonically, reject anything non-canonical, then never re-decode — and this supplies
web-tier instances of what breaks it. The concrete question for any layered deployment:
which tier normalizes, and is every access-control rule evaluated on the
post-normalization form or the pre-normalization one? A deny rule matched against the wire
bytes while the origin serves the normalized path is broken by construction.

**A cache key computed by one parser and a resource fetched by another is a poisoning
primitive.** `%2fhome` cached under `/home` is the general shape: any component that
memoizes a response under a key derived from a parse can be made to store a response for a
key the origin never saw. Where a cache sits in the audit's scope, the key derivation is a
parser and belongs in the inventory of parsers in Step 1.

**Fingerprinting reads through the stack, not just the front of it.** `differentials.md`
already has disagreement as identity, with passports and nmap. Untangle extends it in the
direction that matters for a layered deployment: the discrepancies that make a
differential exploitable also make each tier individually identifiable, so the same
property that lets an attacker smuggle a request also tells them what to smuggle it at.
The measured decay across layers — 100%, 90.3%, 50.7% — is the number to quote, and it
makes the practical point that depth is a partial defense against identification, not the
defense OWASP's advice implies. When a report answers "what does the attacker get" from an
unexploitable discrepancy, "the version of a server they cannot otherwise see" is now a
supported answer.

**Adjacent parsers in a forwarding chain need the same treatment as a signature and its
verifier.** Every proxy hop is a re-parse and a re-serialize, so the tiers form a chain in
which any one disagreement decides what the last one sees. The structural fix in
`differentials.md` — one recognizer, one canonical type, or two parsers generated from one
grammar — is the recommendation, and where a proxy must forward, the honest statement is
that the proxy's accepted language must be a subset of the origin's, not merely a
different set.

## Specific

The particular server versions and their behaviours on `GET http: H/1` and `GET /%2f H/1`
are true of those builds and are exactly the kind of fact that changes with a patch; they
are worth carrying as illustrations, not as a table to test against. `Transfer-Encoding:
;chunked` and the `boundary ="ABC"` spacing are HTTP and MIME specifics. The 13-server
request database, the 756 three-layer combinations, and the T-Reqs and Untangle tool names
are properties of this work. The named victims — Google, Atlassian, Trello, Slack, PayPal
— were fixed and are historical.

## Audit actions

- In any deployment with more than one HTTP-speaking tier, list the tiers and treat each
  as a parser in the Step 1 inventory, including caches and WAFs. The number of tiers is
  the number of chances to disagree.
- For each tier pair, establish which one decides where a message ends. Where both do,
  name the disagreement as a smuggling finding without waiting to build the exploit.
- Ask where normalization happens relative to where policy is evaluated. A deny rule, a
  route, or an authorization check matched against a path that a later tier will rewrite
  is a bypass with no exploit development required.
- For every cache in the path, find the code that computes the key and ask whether it
  decodes what the origin decodes, in the same order.
- Where a filter, WAF, or scanner sits in front of a consumer, find its behaviour on input
  it cannot parse. Forward-on-parse-failure is the finding, and it is usually the default.
- Enumerate the content types and transfer encodings the consumer will accept and compare
  with what legitimate clients send. Reject the difference at the edge; it is free surface
  reduction and it shrinks the filter's job to something enumerable.
- Where the filter and the consumer are different products, ask which content types the
  filter parses at all. A WAF that inspects urlencoded bodies and forwards XML unexamined
  has a bypass named on its own datasheet.
- Test the pair rather than each component: send the same bytes to the filter and to the
  consumer and diff the parsed result, not the verdict. This is `differentials.md`'s
  accept-set diffing aimed at the specific pair the deployment created.
- Where a discrepancy exists but no bypass follows, report it as an identification channel
  and say which tier it identifies.

## Rules

**Rule 3** throughout — this is a deck about component disagreement, at four boundaries
(proxy/origin framing, proxy/origin URI interpretation, cache-key/origin path,
WAF/framework body parsing) with an exploit shape for each. **Rule 2** in the WAF result
specifically: a filter that forwards a message it did not finish recognizing has processed
on the strength of an incomplete parse, and the disposition for "no verdict" is a security
decision. **Rule 1** by implication in the content-type finding: an endpoint accepting
three body encodings when its clients send one has an input language stronger than the job
requires, and weakening it removes the differential rather than patching it.

## Limits

- A survey deck, not a paper. The methods behind T-Reqs, the guided fuzzer and Untangle
  are not described here; the underlying publications (CCS 2021, USENIX Security 2022,
  NDSS 2024) are where any method claim must come from.
- The WAF bypass is labelled ongoing work under submission. The deck states that WAFs and
  frameworks are being tested and shows one worked example; it gives no success rates, no
  matrix of which WAF/framework pairs are affected, and no per-content-type results.
  Nothing here supports "Cloudflare can be bypassed" as a general claim — only that one
  specific malformation was not parsed by one WAF and was parsed by Express.
- The 100-website content-type study has no sampling method stated, and "convertible to
  multipart/form-data" is not defined on the slide. Treat >70% and >90% as indicative of a
  population nobody has characterized.
- The Untangle numbers are for three-layer chains built from 13 servers, in a controlled
  setup. Real chains include vendor-modified builds, WAFs, and configurations that
  suppress error bodies; the deck does not say how accuracy holds up against those, and
  the third-layer figure of 50.7% is close to a coin flip.
- The URI discrepancy table is six servers at named versions, two inputs. It is an
  illustration, not a survey, and several of the behaviours shown have since been changed
  by the vendors — the disclosure slide says as much for some, and "some were not fixed at
  all" for others, without saying which.
- No base rates. The deck does not say how often a randomly chosen two-tier deployment has
  an exploitable discrepancy, only that discrepancies are "quite common" in the fuzzing
  results.
- Everything is HTTP and its bodies. DNS, SMTP and service meshes are named as future work
  and nothing is claimed about them.

## Existing coverage

- `differentials.md` already has proxy-versus-origin as the canonical across-a-network-
  boundary case, naming `Content-Length` versus `Transfer-Encoding`, duplicated headers,
  whitespace before the colon, obsolete folding and bare CR; the canonicalization-gap
  entry covering percent-encoding and `..` segments; and "Disagreement is also identity"
  with passports and nmap. What is not there: the multi-tier chain as a structure to
  enumerate rather than a pair, normalization ordering relative to policy evaluation, the
  cache key as a parser, layer-by-layer fingerprinting with its decay figures, and the
  OWASP reverse-proxy-as-obscurity recommendation being wrong.
- `filters-and-detectors.md` has the accept-set relation, the enumerable gap list, "fail
  closed" and the note that a filter which times out returned no verdict. The
  envelope-mutation bypass is a new and cheaper entry in that gap list: not a format the
  filter cannot decode, but a malformation that stops it decoding one it otherwise
  handles. The content-type-upgrade action — compare accepted encodings against those
  clients actually send — is not there.
- `multipart-format.md` covers boundary parameter quoting and trailing whitespace,
  duplicate part names as the standard upload-filter bypass, and
  `Content-Transfer-Encoding` as the historical WAF evasion. The `boundary ="ABC"` case is
  whitespace *before* the `=` rather than in the value, which the current bullet does not
  quite name; and the file does not say that an attacker can choose multipart over
  urlencoded in the first place.
- `format-design.md`'s in-band signaling section is the general home of the `;chunked`
  chunk-extension trick.
- `session-languages.md` is where connection reuse belongs: smuggling only works because
  the connection carries a sequence, and the smuggled bytes become the prefix of someone
  else's message. The deck does not put it that way and the file does not currently use
  smuggling as its example.
- No `http-format.md` exists, so HTTP-specific material lands in `differentials.md`,
  `multipart-format.md` and `filters-and-detectors.md`.
