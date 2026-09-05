# andarzian-mime-smuggling-2025

## What it is

Andarzian, Meyers and Poll (Radboud) apply differential fuzzing to the MIME parsers in
four components of one email pipeline and then test whether the differentials they find
can be used to smuggle content past the filters in that pipeline. A single email is
parsed several times on the way to a user — by the mail server, by a spam filter, by a
virus filter, by the client — and each of those parsers is a separate implementation of
the same format. The targets (Section IV, Table I) are Postfix 3.8.2 (C, mail server),
SpamAssassin 4.0.0 (Perl, spam filter), ClamAV 1.2.0 (C, virus filter) and Evolution
3.50.0 (C, mail client); Thunderbird is added in the exploitability phase only. The
harness feeds one message to all four and compares their textual renderings of it, with
Evolution's output as the reference, so every differential reported is a difference from
Evolution. Two fuzzers drive it: AFL++ as a grey-box fuzzer over the concatenated C
targets, and T-Reqs as a black-box grammar-based fuzzer given a hand-written MIME grammar.
Exploitability is then tested end-to-end (Section VII) by planting the EICAR antivirus
test string or the GTUBE spam test string in a message crafted around each differential
and seeing whether it reaches a client unblocked and untagged.

## Claims and figures

- **Volume of differentials (Section VI-A).** AFL++ produced 448 test cases exhibiting a
  differential with Evolution; T-Reqs produced 349 after de-duplication with AFL++'s
  `afl-cmin`, from a raw campaign output of many thousands. The authors state plainly
  that "even analyzing a few hundred testcases was already very labor-intensive"
  (Section X).
- **Distribution (Figures 3 and 4).** Under AFL++ the differentials concentrate where the
  coverage feedback can see: ClamAV∩Postfix 359, Postfix alone 35, all three 42, ClamAV
  alone 4, SpamAssassin∩ClamAV 3, SpamAssassin∩Postfix 4, SpamAssassin alone 1. Under
  T-Reqs the spread is even: ClamAV alone 202, SpamAssassin alone 26, SpamAssassin∩Postfix
  20, all three 19, SpamAssassin∩ClamAV 15, ClamAV∩Postfix 32, Postfix alone 35. The
  SpamAssassin column collapses under AFL++ because SpamAssassin is Perl and could not be
  instrumented, so the coverage signal was blind to it.
- **Fuzzer comparison (Sections V-A-3 and X).** AFL++ found more memory-corruption bugs;
  T-Reqs found more parser differentials, and more of the *exploitable* kind, because
  grammar knowledge produced header confusion that coverage feedback did not reach. The
  authors' conclusion is that a grammar-based grey-box fuzzer would beat both. The
  grey-box path was still needed for its de-duplication: `afl-cmin` is what made T-Reqs'
  output analyzable at all.
- **Fifteen root causes (Section VI-B, Table II)**, in two families. Malformed or
  duplicated headers: D2 Postfix treats anything it cannot parse as an IMF header as the
  body; D3 with two `Content-Transfer-Encoding` headers Evolution decodes per the first
  and SpamAssassin per the second; D4 with two `Content-Type` headers Evolution takes the
  first while ClamAV and SpamAssassin take the second; D6 a header ending in bare `\n`
  with a body not ending `\r\n` makes SpamAssassin skip the body entirely; D7 a header
  line starting with `\r` starts the body for ClamAV, Postfix and Thunderbird but not for
  Evolution; D8 an invalid header beginning with several `-` characters reads as a
  boundary to SpamAssassin; D10 ClamAV swallows the empty line after an invalid header and
  keeps parsing headers where everyone else starts the body; D11
  `Content-Transfer-Encoding:: base64` is wholly invalid to SpamAssassin but to Evolution
  is a valid header name plus trailing data it acts on; D12 an extra colon and data before
  the boundary parameter stops Evolution splitting on the boundary while ClamAV and
  SpamAssassin still split; D14 an extra quote in a multipart header is ignored by
  SpamAssassin, invalidates the header for Evolution, and is an invalid header to ClamAV;
  D15 heavily corrupted headers produce four different repairs, with Evolution injecting
  defaults such as `From:`.
- **Decoding root causes (Section VI-B-b).** D1 Postfix does no base64 decoding at all;
  D5 for base64 lines that do not begin with whitespace Evolution decodes line by line,
  SpamAssassin decodes only the first line, and ClamAV decodes the whole body as one blob;
  D9 ClamAV falls back to quoted-printable whenever the stated encoding is invalid and the
  data contains `=`; D13 ClamAV base64-decodes on a `Content-Transfer-Encoding` that
  merely resembles the word — `bas64`, `base6`.
- **Exploitability (Section VII-B, Table III).** Three of the fifteen root causes carried
  a payload past a filter, all three past SpamAssassin and none past ClamAV. D3: base64
  encoding header first, `7bit` second — SpamAssassin reads the second and misses GTUBE,
  both clients display it. D4: `text/plain` `Content-Type` first, `multipart/alternative`
  second, GTUBE in the multipart preamble — appears on the first line in both clients,
  unflagged. D11: the double-colon header with base64 GTUBE in the body — exploitable
  against Evolution only, because Thunderbird declines to decode and shows the base64.
  For ClamAV, D5, D7 and D9 are untestable in this setup and marked Unknown.
- **Client-versus-client differentials (Section VII-B).** D7, D11, D12 and D14 also
  separate Evolution from Thunderbird, meaning two users of the same message see different
  content. Thunderbird was never a fuzzing target; the corner cases transferred to it
  unmodified.
- **Memory corruption as a by-product (Section VI-C).** AFL++ turned up numerous memory
  corruption bugs and assertion failures in Postfix, ClamAV and Evolution, without
  sanitizer instrumentation and without that being the goal. The companion deck sharpens
  this to two memory-corruption vulnerabilities, in Evolution and ClamAV, plus numerous
  assertion failures in both. All three projects are enrolled in OSS-Fuzz and had been
  fuzzed with AFL++ already; the authors conclude the project-supplied harnesses and entry
  points are inadequate.
- **Attribution of blame (Section X).** Not every differential is one parser's flaw. The
  authors attribute several to ambiguity in the MIME specification itself and say the
  remedy is a more formal, unambiguous specification rather than fifteen bug reports.

## Generalizes

- **A filter chain is a differential surface whose members were never compared.** Any
  pipeline where an inspecting component and a consuming component parse the same bytes
  with different code has this shape: mail server plus filter plus client, WAF plus
  origin, scanner plus extractor, ingest gate plus application. The audit question is
  not whether each parser is correct but whether they agree, and the number of pairs to
  check is the number of parsers in the path, which is usually larger than the team
  believes.
- **Duplicate headers are the highest-yield differential probe in any header-based
  format.** Two of the three exploitable findings here are first-wins versus last-wins on
  a repeated field. The specification typically does not say, so implementations choose
  independently, and the choice is invisible until two of them are composed. HTTP `Host`
  and `Content-Length` confusion is the same defect; this paper adds `Content-Type` and
  `Content-Transfer-Encoding` to the list and shows the same mechanism.
- **A decode step that one component performs and another skips relocates the payload.**
  Postfix not decoding base64 at all (D1), SpamAssassin decoding one line where ClamAV
  decodes the whole body (D5), Evolution decoding on a header SpamAssassin rejects (D11):
  in each case the filter examines a document the client never sees. This is the
  canonicalization gap in its general form — an inspection layer must decode to the same
  representation the consumer will use, or it is inspecting a different artifact.
- **Lenient repair in a filter is a bypass generator, not robustness.** ClamAV's
  quoted-printable fallback on an invalid encoding (D9) and its acceptance of `bas64` as
  base64 (D13) each widen its accepted language relative to the client's; Evolution's
  header repair (D15) widens the client's relative to everyone else's. Either direction of
  widening breaks the filter's covering relation. Grep the repair vocabulary in every
  component of the chain, not just the one under audit.
- **Choosing an oracle by picking one implementation as ground truth caps what you can
  find.** Every differential in this paper is a difference *from Evolution*; cases where
  Evolution agrees with a filter and the two disagree with a third parser are invisible to
  the harness, and the authors say so of the Venn overlaps. Any differential-testing
  recommendation should say what the oracle is and what that choice excludes.
- **Coverage-guided fuzzing is blind to whatever it cannot instrument, and the blindness
  shows up as an apparent absence of bugs.** SpamAssassin's single AFL++ finding versus 26
  from T-Reqs is the measurement of that. Where a pipeline mixes languages or includes a
  closed component, a grammar-based black-box fuzzer covers what coverage feedback cannot,
  and the two are complementary rather than ranked.
- **Instrumenting several targets as one program inflates the unique-finding count.** The
  authors' Section IX example is a test case counted as new because it took a new path in
  a target that showed no differential at all. Per-target coverage, with coverage ignored
  for targets that did not diverge, is the fix. Anyone reading or building a differential
  fuzzing harness should check which program the coverage signal is actually measuring.
- **Enrolment in a continuous fuzzing service is not evidence that a parser has been
  fuzzed.** Three OSS-Fuzz projects yielded memory-corruption bugs to an off-the-shelf
  fuzzer pointed at a better entry point. "It is in OSS-Fuzz" answers a different question
  than "is the parser reachable from the harness with realistic inputs."
- **A high differential count with a low exploitation rate is the expected result and
  should not be reported as a null finding.** Three of fifteen root causes were
  exploitable, and the paper is candid that this is disappointing from the attacker's
  side. The other twelve are still divergences in what four components believe a message
  says, and they remain available when the pipeline is recomposed differently.

## Specific

- The individual root causes D1 through D15 are facts about four named versions of four
  named programs; they are probe ideas elsewhere, not findings.
- The email-specific structure — SMTP framing, IMF header line-wrapping with leading
  whitespace, the multipart preamble as a place the client will display but a filter may
  not, `Content-Transfer-Encoding` as a per-part header — is MIME's.
- EICAR and GTUBE as payload oracles, and the constraint that the plain-text EICAR string
  cannot have data prepended (so differentials needing a prefix cannot be tested against
  ClamAV) are artifacts of the antivirus and antispam test-value conventions.
- The exact tool combination — AFL++ plus T-Reqs plus `afl-cmin` — is one usable recipe,
  not a general requirement.
- The result that only open-source components could be targeted, because the MIME parser
  had to be isolated from surrounding code, is a property of this methodology and one the
  authors flag as limiting the population studied.

## Audit actions

- **Enumerate every parser of the same bytes in the delivery path, and name the pairs.**
  For an email or upload or document pipeline, that is at minimum the receiver, each
  inspecting filter, and each renderer. The finding is not "component X has a bug" but
  "components X and Y disagree, and Y is the one the user sees."
- **For every header-shaped format, test duplicated fields against each parser in the
  chain and record first-wins or last-wins per component.** Where two components in a path
  differ, that is a finding with a payload attached; where the specification does not say,
  the spec ambiguity is the finding.
- **For every content-encoding or transfer-encoding a consumer honours, check that each
  upstream inspector honours it identically**, including on malformed or approximate
  encoding names. Ask specifically what each component does when the declared encoding is
  invalid: reject, ignore the header, ignore the body, or guess.
- **Grep the repair and fallback vocabulary in each component of the chain**, not only in
  the code under audit, and for each hit ask which of the other parsers takes the same
  path. `differentials.md` already gives the vocabulary; the addition here is that the
  grep is run per component and the results are differenced.
- **Check what happens to bytes each component decides to ignore.** Preamble text,
  epilogue text, lines after an invalid header, and content the filter classified as
  headers while the client classified it as body are all places where the filter's blind
  region is the client's display region.
- **When recommending differential fuzzing, specify the oracle and the de-duplication
  strategy, and state what each excludes.** Comparison against one chosen reference
  implementation cannot find disagreements that reference shares; coverage-based
  minimization over concatenated targets over-counts; coverage-guided fuzzing cannot see
  components it cannot instrument.
- **Ask which entry point an existing fuzzing harness actually exercises.** A project
  enrolled in OSS-Fuzz whose harness bypasses the message-level parser has not fuzzed the
  parser. Read the harness, not the badge.
- **Test line-ending handling explicitly across the chain**: bare `LF` where `CRLF` is
  required, a leading `\r` on a header line, a body not terminated with `CRLF`. Three of
  the fifteen root causes here turn on exactly that, and it is cheap to test.

## Rules

Rule 3 above all: the paper is a direct measurement of composition failure, with four
independent implementations of one format and no mechanism that ever made them agree, plus
the authors' own conclusion that the specification's ambiguity is the generator. Rule 2
appears in the filter-specific form — the filter's accepted language must cover the
consumer's, and D1, D5, D9, D11 and D13 are places it does not, so a component acted on a
message no recognizer in the path had fully understood. Rule 1 is touched only indirectly,
through the observation that MIME's tolerance of malformed and duplicated headers is what
gives implementations room to diverge.

## Limits

- **One pipeline, four programs, specific versions.** Postfix 3.8.2, SpamAssassin 4.0.0,
  ClamAV 1.2.0, Evolution 3.50.0, plus Thunderbird for display. The authors state that
  other combinations of servers, filters and clients may show other differentials. Nothing
  here is a population estimate for MIME parsers generally.
- **Open source only, by construction.** Proprietary services — the paper names Proofpoint
  and Outlook — were not tested, deliberately, to avoid blocklisting. The commercial
  filter population is unmeasured.
- **Evolution is the oracle**, so every count is "differs from Evolution." Where the Venn
  regions overlap the authors say explicitly they cannot tell whether the tools share a
  differential or all four disagree.
- **Root causes were found by sampling.** For the large Venn regions the authors inspected
  roughly half the test cases at random and stopped pursuing cases matching an already
  identified pattern; they acknowledge that additional root causes may hide behind the
  ones they matched. Fifteen is a floor, not a count.
- **The de-duplication may have discarded SpamAssassin findings.** `afl-cmin` minimizes on
  execution paths through the C targets only, so a differential unique to SpamAssassin
  whose C-target paths matched another case could have been dropped.
- **The exploitability result is three out of fifteen, and three of ClamAV's are
  untestable.** The Unknown cells for D5, D7 and D9 come from the EICAR test string not
  tolerating a prefix, not from a negative result. The authors also suspect the failures
  to exploit may reflect the harness missing outputs the real filters produce, or the
  filters inspecting data before it reaches the MIME parser at all — so both the numerator
  and the denominator are soft.
- **The memory-corruption findings are unquantified in the paper** and were still being
  analyzed and reported at publication; the deck's "two memory-corruption vulnerabilities"
  is the only count given anywhere. No CVEs are cited.
- **Exploit emails are withheld** pending vendor fixes, so nothing here is independently
  reproducible from the paper as published.
- Scope is the MIME parser alone. IMF and SMTP parsing, S/MIME, and the question of which
  of several MIME outputs a client actually displays are named as future work, not
  results.

## Existing coverage

- `multipart-format.md` is the closest file and already covers a great deal of this from
  the format side: the boundary as attacker-controlled twice, bare LF versus CRLF, the
  preamble and epilogue as places to hide content, duplicate part names with first-wins
  versus last-wins chosen independently by every framework, and
  `Content-Transfer-Encoding` inside a part with the explicit note that an inspection
  layer that does not decode where the application does is "the historical antivirus
  and WAF evasion." What the file does not have is measurement: it asserts the shapes,
  and this paper supplies four named implementations diverging on exactly those shapes,
  three working smuggling exploits, and the specific probes (duplicate `Content-Type` and
  `Content-Transfer-Encoding` at the message level rather than the part level, the
  double-colon header, the approximate encoding name, the multipart preamble as the
  display surface).
- `filters-and-detectors.md` states the covering relation between a filter's accept-set
  and the consumer's, and lists encodings the consumer implements and the filter does not,
  plus recovery, as the enumerable gaps. This paper is that section's worked example with
  numbers, and D9 and D13 are recovery-in-the-filter rather than the file's
  recovery-in-the-consumer framing.
- `differentials.md` has differential fuzzing as one of four disagreement tests, in two
  sentences, with the advice to use a second implementation as the oracle. The
  oracle-choice cost, the de-duplication problem, the coverage-blindness of
  uninstrumentable targets, and the grammar-based versus coverage-guided split are not
  there. It also already has HTTP
  request smuggling under proxy-versus-origin and the repair-vocabulary grep.
- `format-design.md` has in-band signaling with multipart as its worked example, and the
  general argument that specification permissiveness is the generator of differentials —
  which is this paper's own conclusion, restated with MIME as the instance.
- Nothing in the tree treats the adequacy of an existing fuzzing harness, or the
  observation that enrolment in a continuous fuzzing service says nothing about which
  entry point is exercised.
