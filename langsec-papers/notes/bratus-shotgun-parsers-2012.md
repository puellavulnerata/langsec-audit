# bratus-shotgun-parsers-2012

## What it is

A 44-slide BruCON 2012 talk by Sergey Bratus and Meredith L. Patterson, `Shotgun parsers
in the cross-hairs`, whose footers date the deck to 1 October 2012. It is the talk that
names the shotgun parser and then argues the name by cladistics: three "Rootshell Finches"
— pre-authentication remote code execution in BIND 8.2 (1999), OpenSSH 3.3 (2002) and
OpenBSD 4.0's IPv6 path (2007) — collected as specimens, dissected at the source level,
and shown to share an ancestor in the complexity of the underlying data format rather than
in any lapse at the keyboard. Between the specimens it states the
recognizer/contract/processor decomposition, refuses three myths of input handling, and
ends on the syntax-semantics boundary as a boundary of competence. Much of the deck is
annotated source screenshots, so the text layer alone understates it; the code slides
carry the argument.

## Claims and figures

Slides are unnumbered; page numbers below are PDF pages.

- **The definition** (p. 2). "'Shotgun parser', the deadliest of patterns — Input data
  checking, handling interspersed with processing logic." That is the whole definition, in
  one bullet, and the superlative is the deck's.
- **The specimen criteria** (p. 4), "Darwin's Rootshell Finches": complex software written
  by experts; subtle bugs that took a while to find and exploit; critical — remote code
  execution, pre-authentication, core protocols and stacks; and "underlying data format
  complexity reason why bugs happened."
- **The decomposition** (pp. 5–8, one slide built up four times). `Input → Recognizer →
  "Contract"/Expectations → Processor`. The recognizer "handles input, enforces
  expectations of subsequent code, paranoid is good"; the processing code "gets the job
  done, less paranoid (but 'might need more sanity checks')" — the parenthetical in the
  deck's own scare quotes, which is where the corpus's suspicion of the phrase "sanity
  check" comes from.
- **Recognizer as weapon** (p. 9). "Recognizer is your system's weapon against programming
  by crafted input ('weird machines')," illustrated by the Reddit comment bomb (2009) and
  the IE8 anti-XSS filter fiasco, Pwnie for Most Epic Fail 2010.
- **Three myths** (pp. 10, 11, 13), given as "The Lulziest Myths of Input Handling" I, II
  and III:
  1. Input sanitization — "you can suppress 'bad stuff' in input to make it safe."
     Reality: "Safety is a property of your input as a language. Only recognition assures
     it."
  2. Escaping is "just string replacement." Reality: "Proper escaping is a language
     property. Only recognition assures it."
  3. Sanitizing input *and* output. Reality: "Halting problem. Deal with it."
- **The Reddit comment bomb** (p. 12), labelled "Reddit weird machine". To prevent double
  escaping, certain characters were run through MD5 after being escaped once and the MD5
  undone at the end; the markdown dialect allowed specifying a variable to be inflated
  later; the combination let a comment carrying JavaScript in an `onmouseover` inject
  through the MD5 step and post further comments on the reader's behalf. Cited to
  `blog.reddit.com/2009/09/we-had-some-bugs-and-it-hurt-us.html`.
- **IE8 anti-XSS** (p. 14). IE8 shipped regular-expression rewriting of *server responses*
  to suppress XSS; the deck reproduces three of the patterns, including `<OB{J}ECT[
  /+\t].*?((type)|(codetype)|(classid)|(code)|(data))[ /+\t]*=`. The result rendered
  "safe" sites vulnerable — citing Vela Nava and Lindsay, "Abusing IE8s XSS Filters",
  `p42.us/ie8xss/` — and "Google saves: `X-XSS-Protection: 0`."
- **Substitution is computation** (p. 15). "Substitution is computation, too, especially
  when some component will do it repeatedly for you." Best example given: Mario
  Heiderich's "Got your Nose", a no-JavaScript, CSS-only HTML password recovery, in which
  "password manager brings the loop" and "SVG elements bring the 'if'".
- **The format rule** (p. 17). "Your data format is a language. Treat it as such. Make
  elements validatable on their own. Avoid having to validate complex relationships
  between multiple elements ('context sensitivity') in input data. The more context you
  need, the more the devil has you."
- **BIND 8.2 NXT** (pp. 16, 18–23). ADM's 1999 `t666.c`. NXT is a signable DNS record type
  naming the interval containing a non-existent name (`a.foo.com. NXT c.foo.com.`), added
  in RFC 2065 and updated by RFC 2535 — "representing a definite negative is hard." The
  slide legends: "When you have a shotgun parser, Mr. Length Field is no longer your
  friend" and "Context sensitive is not a safe place to be" — the domain name is
  compressed, so it "can only be checked after expanded with offsets to substrings in
  preceding packet," and "the expanded length must be consistent/expected by the result
  buffer." The annotated source (p. 23, `case T_NXT:`) shows the mechanism exactly: `n =
  dn_expand(msg, eom, cp, data, sizeof data)` returns the *compressed* length consumed,
  `cp1 = data + strlen(data) + 1` is computed from the *expanded* length, and the arrowed
  line is `memcpy(cp1, cp, dlen - n)` — a destination offset in one length domain and a
  copy count in the other.
- **Context-sensitive formats** (p. 24). "Elements that must add up across a span of data
  are danger"; "'I'll go parsing until the packet makes sense, then discard the allocs' is
  danger"; and the devil line again.
- **OpenSSH 3.3** (pp. 25–26). The 2002 pre-auth challenge-response overflow exploited by
  GOBBLES (`sshutuptheo.tar.gz`), described as "heap-based overflow resulting from an
  integer overflow" in a "reasonable-looking byte-buffer parser." The annotated source
  slide, "Just us shotgun bytes here," shows `input_userauth_info_response` with `nresp =
  packet_get_int()`, then `response = xmalloc(nresp * sizeof(char*))` (the red arrow),
  then `for (i = 0; i < nresp; i++) response[i] = packet_get_string(NULL)`, and only then
  `packet_check_eom()` — annotated "Aborts packet if trailing bytes." The check is
  present, correct, and last.
- **The syntax-semantics boundary** (p. 27). "'Special cases' in code are either features
  of the input data language — and must be treated as such — or are violations of
  syntax-semantics boundary, and should be avoided." Plus: "'Code smells' may signal
  problems with data design, or worse." The slide title states the claim the deck returns
  to at the end: "The syntax-semantics boundary is a boundary of competence."
- **OpenBSD 4.0 mbuf** (pp. 28–35, 41–43). Core's ortega and gera, April 2007: a remotely
  exploitable kernel IPv6 buffer overflow via ICMPv6 fragmentation that "interacts
  complexly with mbuf packet buffer allocation scheme of OpenBSD." What happens with
  mbufs: packets are stored in chains; headers are parsed and turned into a memory
  representation one at a time; mbufs are copied and changed in place depending on
  previous mbufs in the chain; "very context-sensitive."
- **The two code-smell slides**. Page 33 shows `m_pulldown(struct mbuf *m, int off, int
  len, int *offp)`, whose header comment ensures `[off, off + len)` is contiguous on the
  chain and carries a highlighted `XXX` about `M_TRAILINGSPACE`/`M_LEADINGSPACE` on a
  shared cluster, and whose `len > MCLBYTES` branch is commented `/* impossible */`. Page
  35 shows `ip6_input(m)` with `/* 451 lines omitted */`, the comment "protection against
  faulty packet — there should be more sanity checks in header chain processing," and the
  dispatch `nxt = (*inet6sw[ip6_protox[nxt]].pr_input)(&m, &off, nxt)`.
- **The conventional reading, and the langsec one** (pp. 36–38). Page 37 reproduces the c2
  wiki's One Responsibility Rule as the usual explanation for an enormous function; page
  38 answers it: "You'd think one layer of the network stack would be one layer of
  abstraction — but its syntax and semantics are different layers."
- **Offsets** (pp. 39–40). "Design has been about code patterns; it should also be about
  data patterns," leading to "What We Talk About When We Talk About Offsets": *packet*
  offsets — where in the packet does data start — versus *buffer* offsets — where in the
  buffer does an item start. "1 packet == 1 buffer == same value; otherwise, not
  necessarily!"
- **The fix, and the verdict** (pp. 41–43). The patch to `m_dup1` adds a NULL check after
  `MGETHDR` and moves `M_DUP_PKTHDR(n, m)` inline, deleting the `copyhdr` flag that had
  carried the decision from the branch that made it to the code that acted on it. The
  deck's own assessment of the result, on the following slides: "What does this code smell
  like?" — "Stinky."
- **Take-away** (p. 44). Your data format is a language, treat it as such; beware of
  context-sensitive data formats; design should be about data patterns — "actually, data
  languages"; and "'The syntax-semantics boundary is a boundary of competence.' Protect it
  with correct recognizers."

## Generalizes

- The definition and the recognizer/contract/processor decomposition, which are
  format-independent and are the deck's reason for existing.
- The special-case dichotomy — a special case on the input path is an unwritten feature of
  the input language or a syntax-semantics violation, with no third option — which is a
  procedure any auditor can run against any codebase.
- The three myths, which are the three defences an auditor is actually offered and which
  each have a one-line refusal.
- Substitution as computation, given as a general rule ("especially when some component
  will do it repeatedly for you") with two instances rather than as a fact about Reddit or
  CSS.
- The offsets distinction: whenever an artifact is delivered in several buffers and its
  logical positions are not its physical ones, an offset has two meanings and the code
  will eventually use the wrong one. Nothing about it is specific to mbufs; scatter-gather
  I/O, chunked HTTP bodies, ring buffers, memory-mapped segments and any zero-copy path
  have the same two frames.
- The "parse until it makes sense, then discard the allocations" anti-pattern, which is a
  general statement of speculative processing before recognition completes.
- The deferred-decision flag: a boolean set where the input was examined and consumed
  somewhere else. Removing `copyhdr` was the fix; the pattern is language-independent.
- Enormous input-handling functions read as one abstraction layer doing two — syntax and
  semantics — rather than as a style defect. This is the deck's best contribution to how a
  finding should be *worded*.

## Specific

- The three vulnerabilities themselves, and their code: DNS name compression in BIND 8.2,
  the SSH challenge-response message, and OpenBSD's mbuf chain and IPv6 next-header walk.
- The IE8 regular expressions and the `X-XSS-Protection: 0` remedy, which are artefacts of
  one browser generation.
- The Reddit escaping scheme, which is specific to that markdown implementation.
- Heiderich's password-manager-plus-SVG construction, which depends on browser behaviour
  of the period.
- `m_pulldown` and `m_dup1` are BSD networking internals; the *shape* they illustrate is
  general, the API is not.

## Audit actions

- Run the special-case dichotomy over every special case on the input path and assign each
  to one of the two buckets. Already in the tree; it is the deck's most directly usable
  procedure.
- **Ask what an offset is an offset into.** Where the input is delivered in more than one
  buffer, or is copied, coalesced or made contiguous before parsing, check every offset
  for which frame it is expressed in and check every function that rewrites one —
  `m_pulldown` takes `int off` and writes back through `int *offp`, so the caller's packet
  offset becomes a buffer offset in a different chain. `trust-chains.md` asks what an
  offset is relative to *within the artifact*; this is the orthogonal question of which
  address space it names.
- **Grep for two lengths of the same object in one expression.** The BIND NXT bug is a
  destination pointer computed from the expanded length and a copy count computed from the
  compressed length. Wherever a decode, decompress, expand or normalize step exists,
  expect a pre-transformation and a post-transformation length and check that no
  expression mixes them.
- **Find the deferred-decision flags.** A boolean or small integer set at the point where
  input was examined and consumed later — `copyhdr`, `is_chunked`, `needs_swap` — is state
  crossing the recognizer/processor boundary without a type. Report it as such; the
  OpenBSD fix was precisely deleting one.
- **Read the comments as evidence.** An `XXX` in the header comment of an input-handling
  function, an `/* impossible */` on a reachable branch, and a comment saying more checks
  are needed here are three admissions the deck treats as findings.
- **Refuse "parse until it makes sense, then discard the allocations."** Speculative
  allocation with rollback on failure is processing before recognition, and the rollback
  path is itself reachable state.
- Where a report is about to recommend splitting a long input-handling function, say
  *which* two layers it is doing — syntax and semantics — rather than citing
  single-responsibility, because the split along any other seam will not hold.

## Rules

- **Rule 2** primarily. The shotgun parser is Rule 2 stated from the code's side, the
  recognizer/contract/processor picture is the boundary Rule 2 demands, and the OpenSSH
  slide is the canonical instance of a correct check in the wrong position.
- **Rule 1** as the deck's diagnosis rather than its subject: the recurring cause is
  format complexity, and the format rule ("make elements validatable on their own", avoid
  cross-element relationships) is a Rule 1 recommendation about the language.
- **Rule 3** only glancingly, through the IE8 filter — a rewriter in front of a consumer,
  disagreeing with it.

## Limits

- A conference talk with no method, no measurement and no sampling frame. The three
  specimens were chosen for the argument; the deck says so ("collect specimens of vulns,
  build a cladistics") and offers no base rate for how often format complexity is the
  cause.
- "The deadliest of patterns" is a superlative with nothing behind it. There is no
  comparison against other bug classes anywhere in the deck.
- The Reddit and Heiderich constructions are recounted from public write-ups, not
  analysed; the deck gives no reproduction and no assessment of severity.
- The IE8 material shows that the filter broke safe sites; it does not measure how many,
  and the "Google saves" line is one deployment choice, not a general remedy.
- No claim is made that any of the three bugs would have been prevented by a generated
  recognizer — the deck diagnoses, it does not evaluate a cure. In particular it
  recommends no tool, names no parser generator, and reports no fix beyond OpenBSD's own
  patch, which it calls stinky.
- The pellet-spread metaphor and the argument about what fuzzing measures are **not in
  this deck**. Neither is the tainted-path-length measurement. Both come from elsewhere.

## Existing coverage

The deck is one of the tree's most heavily used sources, cited in `shotgun-parsers.md`,
`context-sensitivity.md` and `weird-machines.md`.

**What rests on this paper, and whether it holds.**

- `references/shotgun-parsers.md:8–10`, the definition and "deadliest of patterns."
  **Supported**, verbatim from p. 2. The same sentence attributes the definition partly to
  "the follow-on work with Hirsch", which `resolutions.md:289` records as having no corpus
  source; nothing in this deck mentions Hirsch, so that half of the attribution stands
  unsupported by anything in the tree.
- `references/shotgun-parsers.md:12–28`, the shotgun-spread metaphor, the pellets, and
  fuzzing as "the white space between the pellet marks" and "a semi-random inverse of
  defining the valid input language." **Not found in this source.** The words *pellet*,
  *spread*, *white space* and *fuzz* do not occur anywhere in the deck's text, and no
  slide develops the metaphor. `resolutions.md:290–291` marks both passages ambiguous
  between this deck and `highfill-taken-out-of-context-2013` on the ground that "the
  pellet-spread metaphor is on both decks"; that is wrong about this one. The material is
  the S4x14 ICS deck's alone, and both rows should resolve to it.
- `references/shotgun-parsers.md:30–45`, the recognizer/contract/processor decomposition
  and the paranoia asymmetry. **Supported**, pp. 5–8. The corpus's addition — that the
  contract is what goes missing, and the deletion test for a refactor — is not the deck's
  and is not claimed to be.
- `references/shotgun-parsers.md:58–60`, OpenSSH 3.3: "read a response count off the wire,
  allocated from it, looped reading that many strings, and *then* called the
  trailing-bytes check. The check was there and correct. Its position is the bug."
  **Supported** by the annotated source on p. 26, which shows exactly that order.
  `resolutions.md:293` marks it ambiguous with the ICS deck because both "list OpenSSH
  3.3"; only this one shows the code, so this is the stronger citation. The function name
  `input_userauth_info_response` is on the slide and is not in the tree; it is worth
  having, because it is greppable.
- `references/shotgun-parsers.md:61–62`, "'Sanity checks' deep in the call graph. The name
  is a tell." **Supported** obliquely and better than the tree admits: the deck puts
  "might need more sanity checks" in scare quotes on the processor side of the
  decomposition, and p. 35's smell is a comment asking for more sanity checks in
  header-chain processing.
- `references/shotgun-parsers.md:66–79`, the special-case dichotomy with two buckets and
  no third. **Supported**, p. 27, including the deck's own "and should be avoided" for the
  second bucket.
- `references/shotgun-parsers.md:81–83`, boundaries between layers of abstraction becoming
  boundaries of programmer competence. Sourced to the Postel patch at line 230. The deck
  states the narrower version — *the syntax-semantics boundary* is a boundary of
  competence — twice, on p. 27 and in the take-away. Both citations are right; the tree's
  generalisation from "the syntax-semantics boundary" to "boundaries between layers of
  abstraction" is the Postel patch's, not this deck's, and should not be attributed here.
- `references/shotgun-parsers.md:91–96`, "OpenBSD's `ip6_input` runs to hundreds of
  lines," the one-responsibility reading, and the langsec re-reading. **Supported** in
  every part: the function name and `/* 451 lines omitted */` are on p. 35, the One
  Responsibility Rule page is reproduced on p. 37 as the conventional answer, and p. 38
  gives the syntax-versus- semantics correction. "Hundreds of lines" understates 451-plus,
  harmlessly.
- `references/shotgun-parsers.md:97–98`, deeply nested conditionals as discovered context
  dependencies. **Not found in this source** as such; the deck's smells are function size,
  the `XXX`, the "impossible" branch and the comment asking for more checks. The nesting
  claim may be sound, but it is not the deck's.
- `references/shotgun-parsers.md:99–100`, "A comment conceding that more checks are needed
  here. Treat as a confession." **Supported**, and the confession is quotable: "protection
  against faulty packet — there should be more sanity checks in header chain processing."
- `references/shotgun-parsers.md:143–154`, the three myths. **Supported**, verbatim in
  structure and in the two "only recognition assures it" refusals; myth III's "Halting
  problem. Deal with it." is the deck's. The IE8 sentence is supported, with one gloss:
  the deck says "Google saves: `X-XSS-Protection: 0`", i.e. a site operator turning the
  filter off, which the tree renders as "the recommended fix became a header switching it
  off." Close, but the deck records a deployment, not a recommendation. The deck's
  citation for the break — Vela Nava and Lindsay, "Abusing IE8s XSS Filters" — is dropped
  by the tree.
- `references/shotgun-parsers.md:156–167`, "The specimens in these talks were complex
  software written by experts, with subtle pre-authentication remote-code-execution bugs
  in core protocol stacks — BIND, OpenSSH, OpenBSD's IPv6 path — and the recurring cause
  was the complexity of the underlying data format." **Supported**, and near-verbatim from
  p. 4. The inference that follows — shotgun parsing as a *response* to an unrecognizable
  format — is the corpus's, and is a fair reading of p. 4's fourth bullet rather than a
  claim the deck makes.
- `references/shotgun-parsers.md:196–198`, Blitzableiter. Not from this deck; it is the
  `;login:` article's. Correctly not attributed here.
- `references/context-sensitivity.md:107–111`, the length-value "graveyard of empires"
  with OpenSSH 3.3 and the OpenBSD ICMPv6 overflow as tombstones. The phrase is sourced to
  the S4x14 deck; the two cases are **supported** here.
- `references/context-sensitivity.md:115–120`, the OpenSSH allocate-then-check shape.
  **Supported**, p. 26.
- `references/context-sensitivity.md:123–128`, BIND 8.2's NXT overflow, DNS name
  compression, and "two lengths, one before expansion and one after." **Supported**, and
  the annotated source on p. 23 makes it sharper than the tree does: the two lengths
  appear in adjacent statements, `cp1 = data + strlen(data) + 1` and `memcpy(cp1, cp, dlen
  - n)`.
- `references/context-sensitivity.md:205–207`, "the more context you need, the worse your
  position," introduced as "the blunt version from the shotgun-parser talk." The deck's
  line is "The more context you need, the more the devil has you," given twice (pp. 17,
  24). The paraphrase is honest and flagged as one, but it is not a quotation and the
  file's `## Sources` entry presents it as one by putting it in quotation marks.
- `references/weird-machines.md:52–65`, substitution as computation, with the Reddit
  comment bomb and Heiderich's CSS-only password extraction as templates. **Supported** in
  mechanism, including the password manager supplying the loop and SVG the conditional.
  Two small drifts: the deck's framing is that substitution becomes a loop "especially
  when some component will do it repeatedly for you," which the tree keeps; and the deck
  says the comment bomb posted comments "on user's behalf" where the tree says "as the
  reader", which is the same thing said more precisely than the source does.
- `references/weird-machines.md:128–130`, resynchronisation as a step of the machine.
  `resolutions.md:333` marks it ambiguous with Vanegue. Nothing in this deck concerns
  resynchronisation; it is **not found in this source**.

**Judgements.** One passage is attributed to this deck and is not in it — the pellet and
fuzzing material at `shotgun-parsers.md:12–28`, together with the supporting justification
in `resolutions.md:290–291`, which asserts the metaphor is on both decks. Two smaller
attributions are unsupported here and are marked ambiguous rather than resolved: the
nested- conditionals smell and resynchronisation as a machine step. Everything else that
rests on this deck holds, and several passages are supported more strongly than the tree's
own citations claim, because the evidence is in the code screenshots rather than the text
layer.

**What the tree does not draw from it and could.** The packet-offset versus buffer-offset
distinction is the largest gap: `trust-chains.md` asks what an offset is relative to
within an artifact, and nothing anywhere asks which address space an offset names, which
is the mbuf bug's actual mechanism and applies to every scatter-gather and zero-copy path.
Next: "parse until the packet makes sense, then discard the allocations" as a named
anti-pattern for Step 3; the deferred-decision flag as a symptom, with `copyhdr` as the
worked example and its deletion as the fix; and two code smells the tree does not list —
an `XXX` in a security-critical function's header comment, and a branch commented
"impossible" that the attacker reaches.
