# chandler-ids-test-data-2023

## What it is

Jared Chandler (Tufts) and Adam Wick (Fastly) report on SoundTheAlarm, an SMT-based tool
that takes a signature-based IDS rule and synthesizes a packet that satisfies it, and on
what a survey of how such rules are actually written says about extending it. The
motivating problem is that a shared IDS rule arrives without the traffic that motivated
it, because malicious captures identify the compromised organization, the targeted system,
or the collection method and sensor placement, so nobody publishes them; the rule's
recognition capability therefore has to be taken on faith. Their inversion of the usual
langsec framing is on the first page: for a PDF parser the danger is being too permissive,
but for an IDS "risk occurs when a malicious packet passes through unrecognized", because
an IDS tries to recognize only the illegitimate traffic and assumes everything else is
benign. The paper has three parts: the failure cases from an earlier evaluation of
SoundTheAlarm (Section III), a measurement of the 30,710-rule Proofpoint Emerging Threats
Suricata ruleset (Section IV), and a proof-of-concept extension with early results
(Sections V and VI). It is explicitly a research report and a roadmap.

## Claims and figures

**The rule language has no grammar (Section II-A).** "A limitation of Suricata is the lack
of an official grammar describing the rule syntax despite the maturity of the platform",
with footnotes to an open Redmine issue and a forum thread asking for one. Rule authors
work from documentation, example rules and repeated trial and error. Keywords have been
introduced and later deprecated across the platform's life, and there is no way to check
whether a rule using deprecated syntax still works.

**The synthesis method (Section II-B, Equations 1–6, Fig. 5).** Concrete strings come from
`content` keywords by copying and from `pcre` keywords by generating an instance. Their
positions become integer variables constrained by six inequalities encoding the rule's
position keywords — `Content_width = Content_end − Content_start`, `Content_start <
Content_end`, `Payload_start + offset ≤ Content_start`, `Payload_start + depth ≥
Content_end`, `Previous_end + distance ≤ Content_start`, `Previous_end + within ≥
Content_end` — and Z3 solves for a layout. Gaps are filled with random bytes or copied
from a user-supplied example. Generated messages are wrapped in transport-layer protocols
to make stateful packet sequences.

**Syntactically valid rules can be logically unsatisfiable (Section III-E).** The paper's
worked pairs: `content:"a";depth:1,content:"b";depth:1;` and
`content:"a";depth:1,content:"cb";depth:2;` can never be satisfied, while
`content:"foo";offset:0; content:"a";content:"b";` and `pcre:"fooba+r";offset:0;` are
fine. Such a rule loads without complaint and detects nothing forever. Failure to
synthesize a message is the tool's signal that this has happened.

**The IDS gives the rule author no feedback (Section III-E).** Given a rule and a capture,
the engine reports only whether some traffic triggered it — nothing else. Rule development
is therefore trial and error, which is tolerable for a single content match and is not as
rules grow; and both over-specific rules (catching one variant, missing the rest) and
over-general rules (alerting on benign traffic) are hard to foresee from that interface.

**Rules die silently when the engine's own parser changes (Section III-B).** Several rules
escaped characters that Suricata's signature parser ignores; a bug in that parser's escape
handling was later reported and fixed, and afterwards the packets those rules used to
match no longer match. "However, as the rules are syntactically valid, they load correctly
even though they will never detect their intended threats." The authors propose
synthesis-driven regression testing across IDS upgrades.

**A live engine bug found by the method (Section VI).** Rules matching whitespace inside
the `http.uri` named buffer — the example is `http.uri; content:"Flash Player.exe";` —
produced messages that satisfied the rule but did not trigger the IDS. This is a known
Suricata bug then under review (Redmine 2881, PR 8509), and its consequence is stated
plainly: "at present all rules using white-space in the `http.uri` named buffer will fail
to match, allowing the malicious traffic to slip by undetected."

**Two assumptions about rules that turned out to be wrong (Sections III-A, III-C,
III-D).** Content elements are usually but not necessarily written in the order they
appear in the byte string; only `distance` and `within` force an element to follow the
previous match. Regular expressions using `^` and `$` are interpreted by Suricata as
anchoring to the start and end of the buffer, which is a positioning constraint hidden
inside the regex and expressible instead as `offset` and `endswith`. And some rules
deliberately point `content` and `pcre` at overlapping regions, so that the cheap literal
match rejects a packet before the expensive regex runs.

**The corpus (Section IV-A).** The Proofpoint Emerging Threats Community Ruleset, begun in
2003, described as the largest public collection of signatures for both Snort and
Suricata; the Suricata 5.0 version, more than 30,000 signatures spanning more than 12
years. The framing worth keeping is theirs: the rules, "when thought of as individual
parser programs written by users in a domain specific language", show which constructs
practitioners actually use.

**Distribution measurements (Section IV, Figs. 6–9, Tables I–II).**

- By protocol (Fig. 7): 18,321 HTTP rules — about 60% of the dataset — against 6,143 DNS
  and 6,246 for all other protocols combined. HTTP, DNS and TLS together are 86% of the
  ruleset.
- Over time (Fig. 6): 6,333 rules were ported from Snort as the 2010 basis set, and the
  large 2022 increase is DNS and TLS-certificate rules naming specific domains and
  certificates, generated automatically from threat-intelligence feeds.
- Content elements per rule (Fig. 8): 13,429 rules (44%) have exactly one; 17,254 (56%)
  have two or more; 27 have no payload feature at all. Across the corpus there are 84,601
  instances of `content` against only 6,448 of `pcre`, which the authors attribute to
  discomfort with regular expressions, citing two studies of regex difficulty.
- Bytes described (Fig. 9): a `content` element describes 33.3 packet bytes on average and
  a `pcre` element 65.6 — the latter estimated by generating 100 strings per regex with
  `exrex` and averaging their lengths — so a rule describes 45.8 packet bytes on average.
- Position keywords (Table I): **18,019 rules use no content-position keyword at all**,
  relying on `content` and `pcre` matches that may appear anywhere in the packet, which
  the authors flag as the over-generality risk: "without ordering constraints the rules
  may be overly general, allowing for matches the author did not intend." The remaining
  12,691 use at least one. Individual uses: `distance` 19,026, `within` 7,740, `depth`
  5,823, `offset` 995. Both breakdowns total 30,710 rules.
- Named buffers (Table II): HTTP has 24 distinct buffers used 31,521 times, dominated by
  `http.uri` (10,426) and `http.method` (6,449), then `http.request_body` (2,916),
  `http.host` (2,668), `http.header_names` (2,550) and `http.user_agent` (2,354). DNS uses
  exactly one buffer, `dns.query`, 5,959 times. TLS uses 7 buffers 2,109 times, led by
  `tls.sni` (929) and `tls.cert_subject` (816).

**Early results (Section VI).** Support was added for the three most-used named buffers —
`http.uri`, `http.method`, `http.host` — by generating a parsable protocol instance and
inserting synthesized content at the right place (Fig. 10). The evaluation set was the
6,689 rules using one of those buffers and no unsupported keyword; on 2× Xeon 2.20 GHz
with 12 GB RAM, SoundTheAlarm synthesized a message that triggered Suricata for 6,145 of
them, 91.8%.

**Proposed extensions (Section V).** Byte-value-level constraints, to handle overlapping
content and the data-dependency keywords `isdataat`, `byte_jump` and `byte_test`;
minimizing Levenshtein distance from a template message so synthesized traffic is
human-believable; and *maximizing* pairwise Levenshtein distance across a set of
synthesized examples so they are usefully dissimilar. The example is
`content:"foo";content:"oobar";`, matched by `foobar`, `fooobar`, `foooobar`,
`fooabcoobar`, `oobarfoo` and `oobarabcfooxyz` — pumping one character produces a set of
examples that teaches the rule author nothing.

## Generalizes

- **A detection rule is a program in a language, and it can recognize the empty
  language.** Any rule, signature, filter or policy DSL — WAF rules, YARA, Sigma, SIEM
  correlations, allow/deny lists, packet filters — admits entries that are syntactically
  valid, load cleanly, and can never match. A loader checks syntax, not satisfiability, so
  nothing in the normal operation of the system reports the condition. The general test is
  constructive: **demand a witness input for every rule**, produced by solving the rule
  rather than by remembering the incident. A rule with no witness is coverage that exists
  only on a spreadsheet.
- **A rule's meaning is fixed by the engine's parser, so a filter's accepted language
  drifts under its own maintenance.** Two documented instances here point the same way,
  and one of them is a currently shipping bug that silently voids an entire class of
  rules. Neither is visible from the rule text, from the rule loader, or from any test
  that does not actually fire the rule against this build. The recommendation that follows
  is regression testing of the rule set against every engine upgrade, and it needs
  *generated* witnesses precisely because the original evidence cannot be shared.
- **Finding #1 applies to the security control's configuration language too.** A mature
  rule engine with no written grammar for its rule syntax has the same problem as a data
  format with none: the accepted language is whatever the parser happens to accept, nobody
  has enumerated it, and it moves with each release. Deprecated-but-still-loading keywords
  are the visible symptom.
- **A predicate over a bag of substrings is not a recognizer for a message.** Where a
  filter's rules impose no position or ordering constraints, they accept a far larger
  language than their author had in mind — 18,019 of 30,710 rules here. The audit question
  for any content-matching filter is which of its rules constrain structure and which
  merely require presence.
- **Test data for a detector is withheld for non-technical reasons, and synthesis is the
  way around that.** Sensitivity of captures, not difficulty of collection, is why
  detection content ships untested. Generating an input from the rule discloses nothing
  about anyone's network, which makes "can you show me a packet that fires this rule?" a
  question a vendor or a threat-intel feed can actually be asked.
- **A cheap prefilter overlapping an expensive matcher is a deliberate staging with a
  differential risk.** The two must agree about the region they cover; the paper's authors
  hit this as a wrong assumption in their own tool before recognizing it as a rule-writing
  idiom.
- **Both directions of wrongness are real for a filter and they need different evidence.**
  Over-specific misses variants; over-general alerts on benign traffic. Synthesis
  addresses only the first by exhibiting what the rule describes; nothing here measures
  the second.

## Specific

- The Suricata and Snort rule vocabulary: `content`, `pcre`, `offset`, `depth`,
  `distance`, `within`, `endswith`, `isdataat`, `byte_jump`, `byte_test`, `nocase`,
  `fast_pattern`, named buffers and their names, and `^`/`$` meaning buffer anchors rather
  than line anchors.
- Every distribution number is a property of the Proofpoint Emerging Threats ruleset under
  Suricata 5.0 and does not describe rule sets for other engines or other publishers.
- The specific engine bugs — the signature-parser escape handling, and whitespace in
  `http.uri` — are Suricata's, though the shape of both transfers.
- The SMT encoding as positioning constraints over pre-generated strings, and its
  consequence that regex-derived strings cannot take other constraints into account.

## Audit actions

- For any detection, filtering or policy rule set in scope, ask for a witness input per
  rule and for the date it was last verified against the running engine build. Absence of
  both is the finding: the rule set's real coverage is unmeasured, and the report should
  say so rather than list the rules.
- Ask whether the rule engine's own rule syntax has a written grammar, and what happens to
  rules using deprecated constructs. Loading successfully is not evidence of matching.
- Grep the rule set for entries with no positional or ordering constraint and report the
  fraction. In this corpus it was 59%. Those rules recognize "these bytes appear
  somewhere", which is a different language from the one their author described in the
  comment field.
- Check whether rule regression testing is part of the engine upgrade procedure. A rule
  set that has never been re-verified after an engine upgrade has an unknown number of
  rules that stopped matching at some upgrade nobody correlated.
- Where a rule set was authored against captures nobody kept, treat the captures as the
  missing artifact and recommend synthesized witnesses as the replacement, noting that
  they test satisfiability and engine behaviour, not realism.
- Where a filter runs a cheap literal prefilter before an expensive matcher, check that
  both are aimed at the same bytes of the same normalized buffer.

## Rules

- **Rule 3** is where most of this lands, in three separate pairings that must agree: the
  rule author's intent against the engine's semantics (the escape and whitespace bugs);
  the rule against the same rule under the next engine version; and — the pairing
  `filters-and-detectors.md` is built on — the detector's accepted language against the
  protected consumer's.
- **Rule 1** in the filter's own direction: a rule with no position constraints exercises
  more recognition power over a larger language than the job needs, and the cost is paid
  in false positives rather than in exploits.
- **Rule 2** only in the relational form: an IDS is not a consumer, so the internal
  recognize-then-process discipline is not the requirement here.

## Limits

- One publisher's ruleset, one engine, one version. Nothing measures Snort's own
  extensions, Zeek, YARA or any commercial rule set.
- The 91.8% is on a filtered subset: rules using `http.uri`, `http.method` or `http.host`
  and no unsupported keyword, which is 6,689 of 30,710 rules, about 22% of the corpus. It
  is not 91.8% of the ruleset, and the paper does not claim it is.
- The success criterion is "synthesized a message that triggered Suricata", not
  "synthesized realistic malicious traffic". Subject-matter-expert evaluation of realism
  was planned as follow-on work in the earlier paper and has not been done.
- **The paper never counts unsatisfiable rules in the corpus.** The impossible rules in
  Section III-E are constructed illustrations. There is no base rate here for how often
  the condition occurs in a real rule set, and a report should not imply one.
- Nothing measures over-generality against real traffic. That 18,019 rules use no position
  keyword is a count of rules, not a false-positive rate.
- The escape-character explanation is offered as a belief — "we believe these rules were
  written before a bug ... was reported" — not verified per rule.
- The `pcre` byte-count figure is an estimate from 100 `exrex`-generated strings per
  regex, not a measurement of matching traffic.
- The tool covers `content`, `pcre` and the four position keywords; long-distance
  dependencies (`isdataat`, `byte_jump`, `byte_extract`), IP TTL and most named buffers
  are unsupported. Twenty-one of the 24 HTTP buffers remain unimplemented.
- No timing is reported for the 6,689-rule run. "Generally in less than a second" refers
  to the earlier, smaller evaluation, and the authors say the timings may not hold as
  byte-value synthesis is added.
- Explicitly a research report and roadmap; Sections V and VI are proposals plus one
  proof-of-concept.

## Existing coverage

- `filters-and-detectors.md` is where this belongs and already covers a great deal of it:
  the accept-set relation as the requirement for a filter, format dispatch, resource
  limits and fail-closed, malformation as a signal with a base rate, and — closest to this
  paper — "Classify errors; do not grep for messages", whose argument is that a rule keyed
  to a tool's unstable output silently stops firing at the next upgrade, and which
  recommends versioning the mapping with the tool. Chandler and Wick's escape and
  whitespace bugs are the same failure reached from the rule side. What the file does not
  have: rule satisfiability, witness generation, rule regression testing across engine
  upgrades, or the rule language as an object of audit in its own right.
- `differentials.md`, "Do not fix a differential with a monitor", has the IDS evasion
  history and the undecidable-equivalence argument against monitors. `shotgun-parsers.md`
  ends its front-end recommendation with the same point ("That is the IDS lesson, and it
  is why 'add a WAF' is not this recommendation"). `session-languages.md`, "The observer's
  automaton is not the endpoint's", is the state-machine-side version. All three concern
  the detector-versus- consumer gap; none concerns whether an individual rule works at
  all.
- `parser-combinators.md` already carries Suricata twice: the pragmatic argument from the
  VLC and Suricata work about generated parsers, and "Accepting invalid values
  deliberately", whose example is that an analyzer or IDS often must not reject because it
  needs to see the malformed message. Neither touches the rule DSL.
- `grammar-inference.md` and `SKILL.md` Step 1 have the no-written-grammar finding for
  data formats; applying it to a rule engine's configuration language is not in the tree.
- Nothing anywhere in `references/` covers synthesis of test inputs from a specification
  of what to match, which is this paper's actual technique.
