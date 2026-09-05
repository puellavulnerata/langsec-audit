# costin-lua-static-2017

## What it is

Andrei Costin (University of Jyväskylä and Firmware.RE) at SPW17, releasing two artifacts
and a survey. The artifacts are the first public static-analysis-for-security tool for
Lua, aimed at web vulnerability classes, and the first public corpus of intentionally
vulnerable and non-vulnerable Lua samples, both packaged as reproducible Vagrant
environments. The tool is ANTLR4 over the Lua grammar producing a concrete syntax tree, a
listener walk that builds an AST, and taint propagation across that AST between configured
source and sink lists, with small "context parsers" that guess whether the injection
context needs a quote or a semicolon. The survey (Sections II and III) is where Lua
actually runs — web infrastructure, embedded and IoT firmware, security tooling, and
malware. The paper is explicit that the tool is proof-of-concept: its whole quantitative
result is that it detects all six of the author's own synthetic vulnerable samples.

## Claims and figures

- **The gap** (Section I). LuaCheck, lualint and lua-checker are linters, "rather than
  performing static code analysis and looking for most common security issues". Commercial
  SAST products (Fortify on Demand, Checkmarx, Kiuwan) did not support Lua; Syhunt
  supported it only in "dynamic blackbox analysis mode", so "static analysis of Lua code
  is not possible". As of January 2017. No corpus of vulnerable Lua existed, where PHP has
  BugBox, Java has WebGoat, and server-side JavaScript has TestREx.
- **Where Lua runs** (Section II). Wikipedia's templating language; CloudFlare's Nginx
  modules; GitHub Pages request routing; TaoBao's Tengine. Nmap's Scripting Engine embeds
  a Lua 5.2 interpreter; Wireshark embeds one for dissectors, post-dissectors and taps.
  OpenWrt and its LuCI web interface; ESP8266 chipsets running NodeMCU or NodeLua; Wind
  River's Intelligent Device Platform. TIOBE January 2017 placed Lua above Transact-SQL
  and Scala, PYPL above Go and Delphi.
- **Security tools written in Lua are attack surface** (Section II.B): "if not written
  with security in mind those Lua scripts can be attacked by malicious network nodes and
  traffic using for example log poisoning, command and code injection."
- **Malware embeds Lua interpreters** (Section II.C): Flamer (`mssecmgr.ocx`, with
  precompiled `.luac` modules catalogued by CrySyS), EvilBunny (a Lua 5.1 interpreter and
  an execution platform for scripts "that can be injected by the attacker at any stage of
  the attack", with scripts able to call back into the malware's C++), ProjectSauron, and
  LuaBot (a Lua 5.3 interpreter and about two dozen scripts, packed as a GZip blob).
- **The interpreter zoo** (Section III.A): PUC-Rio 5.1, 5.2 and 5.3; LuaJIT; eLua for
  embedded targets; LLVM-Lua.
- **Four web hostings** (Sections III.B and IV), each set up and tested: Apache with
  `mod_lua`; Apache with CGILua over FastCGI; Nginx with `ngx_lua` under OpenResty; and
  Lighttpd running vanilla Lua through Lua-WSAPI's `wsapi-cgi`. The Apache configuration
  lines are given, including `AddHandler lua-script .mod_lua`, `LuaScope thread`,
  `LuaCodeCache stat`, and `FCGIWrapper /usr/local/bin/cgilua.fcgi` for `.lua` and `.lp`.
- **Six vulnerable samples** (Section V), each a CGILua listing with a triggering URL:
  - *XSS* (Listing 7): `cgilua.QUERY.username` concatenated into `cgilua.put`.
  - *OS command injection* (Listing 8): `io.popen("ls -lart /home/" .. username)`,
    triggered
    with `username=lua;ls -lart /etc`.
  - *Null byte injection* (Listing 9): `io.open(textfile .. ".txt")`, triggered with
    `textfile=/etc/passwd%00`, defeating the suffix meant to constrain the file type.
  - *Path traversal* (Listing 10): `io.open("/tmp/" .. tmpfile)`, triggered with
    `tmpfile=../etc/passwd` — no NUL needed, the prefix simply does not constrain.
  - *Local file inclusion* (Listing 11): `cgilua.handlelp(template .. ".lp")`, triggered
    with a `template` naming an admin page under `/var/www/html` and ending in `%00`,
    where the included page "could simply contain a call to OS such as
    `<?os.execute("reboot")?>`". Inclusion executes, so this class is code execution
    rather than file disclosure.
  - *SQL injection* (Listing 12): username and password concatenated into
    `conn:execute("select * from users where username = '" .. u .. "' and password = '" ..
    p .. "'")`, triggered with a username of `super_admin_god';--`.
- **The tool** (Section VI.A). ANTLR4, described in the paper as generating parsers "based
  on LL(*) (LL-regular)", fed the community `Lua.g4` derived from the Lua manual's BNF,
  with Python 2 as the target (`antlr4 -Dlanguage=Python2 Lua.g4`). A `LuaListener`
  subclass walks the parse tree to build an AST "of basic blocks that provide enough
  computational abstraction to apply security and taint analysis". The analyzer walks the
  AST propagating taint from configured sources to configured sinks. The source and sink
  lists live in the tool's configuration files and are not printed: "due to space
  considerations we skip this list from the submission".
- **Context parsers** (Section VI.A.3): an HTML markup parser for `print` and `cgilua.put`
  that "can try to decide whether a tainted input requires a single-quote or a
  double-quote in order to successfully inject an XSS"; an OS-command context parser for
  `os.execute` and `io.popen` deciding whether a quote or a semicolon is needed; and a SQL
  context parser with "similar goals and simple heuristics".
- **Regenerate the grammar rather than borrow a parser** (Section VI.A.1): the parsers
  inside LuaCheck and lua-checker "are tailored to particular versions of Lua
  specifications and adapting them to all or latest Lua specifications may be untrivial or
  may introduce bugs and unnecessary complexity", so a `.g4` written from the manual's BNF
  is "a future-proof approach for a maintainable project".
- **The entire result** (Sections VI.B and VIII): "it is able to successfully detect 100%
  of all the simple true positive vulnerable samples that we detailed in Listings 7, 8, 9,
  10, 11, 12, regardless of the configuration under test". Six samples, author-written,
  across four hostings. No false-positive figure, no real-world code, no comparison
  against another tool.
- **A second output mode** (Section VI.C) emits function names, variable names and string
  constants as JSON or XML for the Binary Analysis Toolkit's code-clone and
  licence-violation database.
- **Stated limitations** (Section VI.D):
  - *Second-order vulnerabilities* are not detected — "the exploitation payload is first
    stored by the vulnerable application … and then later on uses it a security-sensitive
    operation". Costin points at Dahse and Holz's RIPS approach and at Joern as possible
    routes.
  - *Sanitizer safety is an input, not a result.* "Our tool requires also a configuration
    input specifying which input-sanitization functions should be treated as safe and
    which should be not. This is needed because it is non-trivial to determine whether
    such functions are indeed safe using pure static approaches", citing Balzarotti. The
    worked example is Listings 15 and 16: the correct `htmlescape` maps the keys `'<'`,
    `'>'`, `'&'` and `'"'`; the broken one differs only in that **each key gains a leading
    space**, while the pattern stays `[<>&"]`, so "the `text:gsub` will not replace the
    actual 'dangerous characters' with their safe HTML equivalents". Costin adds that such
    a change "could in theory be introduced sometimes by unintended mistakes, and other
    times by potentially malicious intent", footnoting the bumblebee `rm -rf` accident and
    Juniper's discovery of unauthorized code in ScreenOS.
  - *The sink's context may be computed.* XSS "makes sense in an JS/HTML context … but
    will
    not be applicable in a plain-text context", so the tool inspects the content-type
    assignment — and `r.content_type = base64.decode("dGV4dC9odG1s")` defeats it: "such
    static analysis and matching will simply not work or becomes absolutely non-trivial."
    The proposed remedies are abstract parsing (abstract interpretation over documents a
    program generates dynamically) or a hybrid that steers dynamic analysis at the parts
    static analysis marked unsure.
  - *Lua Pages are not supported at all.* A `.lp` file is "(X)HTML pages with Lua code
    embedded in-between using escape sequences such as `<?lua` and `?>`", also using
    `<%= %>`; Listing 17 gives the XSS in Lua Pages form and Listing 18 the pure-Lua
    equivalent a transform would have to produce first.
  - No evaluation on "large and mature projects" — future work.

## Generalizes

- **A sanitizer can fail silently by construction.** The `gsub` case is not about Lua: any
  replacement driven by a table or map, where the matching alphabet and the replacement
  key set are maintained separately, can fall out of agreement while both halves stay
  syntactically valid, and the failure mode is "returns the input" rather than "raises".
- **A taint tool's sanitizer list is its accept-set**, supplied by configuration rather
  than derived, so one entry that does not do its job converts every finding it suppresses
  into a false negative.
- **Exploitability at a sink depends on a language chosen at runtime.** Where the output
  content type, the SQL dialect or the shell is computed rather than literal, no static
  verdict exists. This is the filter-versus-consumer relation, arriving from the tooling
  side.
- **The template dialect is a second language the analyzer does not parse.** Lua Pages,
  JSP, PHP, ERB: two grammars in one file, and a tool built for the host language sees
  none of the template unless something transforms first. That is both a langsec finding
  about the format and a coverage hole in whatever scanner a report is leaning on.
- **Concatenation standing where a check should be.** Three of the six samples are one bug
  in three costumes: `x .. ".txt"`, `"/tmp/" .. x`, `x .. ".lp"`. A suffix constrains
  nothing when the consumer terminates on NUL; a prefix constrains nothing against `..`.
- **Whether a path-controlled include is disclosure or execution is a property of the
  include function**, not of the traversal that reaches it.
- **A language's analysis tooling lags its deployment.** The audit's own tool set has to
  be checked against the language actually in front of it rather than assumed.

## Specific

- The six listings, the CGILua API spellings, the trigger URLs, and the four hosting
  configurations with their Apache, Nginx and Lighttpd directives.
- The tool's internals: ANTLR4 `.g4`, the Python 2 target, the listener-built AST, the BAT
  export mode.
- The January 2017 survey of which commercial SAST products support Lua, and the TIOBE and
  PYPL rankings.
- The Lua malware catalogue, which is background rather than method.

## Audit actions

- **Add Nmap NSE scripts and Wireshark Lua dissectors to Step 1's entry-point inventory.**
  `lua-idioms.md` names "a packet dissector" in passing; Costin makes the case and names
  the attack shapes — log poisoning, command injection, code injection from a hostile
  node. A dissector is a parser of attacker-controlled input running in an analyst's
  process at the analyst's privilege, and it is almost never audited as one.
- **Ask whether the scanner parses the template dialect.** Costin's tool did not handle
  `.lp` files and said so. Generalize it into a question to ask of any clean
  static-analysis result cited as evidence: which file types did the tool actually parse,
  and does that set cover every file that ends up executing?
- **State the computed-sink-context limit when reporting on a filter or a scanner.**
  `shotgun-parsers.md` states it in a clause; the `content_type = base64.decode(...)` case
  is the short worked instance of why no static answer exists, and it comes with the two
  escape hatches named — abstract parsing, and steering dynamic analysis at whatever
  static analysis marked unsure.
- **Name second-order (stored-then-used) flows as a distinct class.** Nothing in the tree
  separates them from reflected ones, and the distinction is a Rule 2 distinction: ingest
  and use are two recognizer boundaries, and a tool modelling only one has a blind spot
  with a name.
- **Ask what a tool was validated against before citing its clean report.** This one was
  validated against six samples its own author wrote. That is the general calibration, and
  `reporting.md` is where it belongs.
- Minor: `lua-idioms.md`'s runtime-fragmentation list could name eLua and LLVM-Lua, which
  turn up in embedded deployments. That alone changes no audit action.

## Rules

**Rule 2** carries every sample: input reaches `io.open`, `io.popen`, `handlelp`,
`conn:execute` or `cgilua.put` with string concatenation standing where a recognizer
should be. The sanitizer-list limitation is Rule 2 restated for tooling — whether the
boundary exists cannot be read off the source, so it arrives by configuration. **Rule 3**
at the sink: the analyzer's model of the consumer's language (HTML against plain text, the
shell's metacharacters, the SQL dialect) has to agree with the consumer's actual language,
and where that language is selected at runtime the agreement cannot be established
statically. **Rule 1** only obliquely, through the LFI case: the input language reaches
Lua execution, which is the `load`-as-code finding wearing a file extension.

## Limits

- The evaluation is six author-written samples across four hostings, and the "100%" is
  over exactly that set. There is no false-positive measurement; the corpus contains
  non-vulnerable samples but no figure is reported for them; there is no real-world code,
  no comparison against any other tool, and the paper calls the tool proof-of-concept and
  lists "heavy testing and evaluation using more complex samples and real-world projects"
  as future work.
- Nothing here measures Lua code in the wild. The prevalence material is deployment lists
  and index rankings, not a study of vulnerabilities in Lua.
- The tool does not handle second-order flows, Lua Pages, or sanitizer correctness.
- The 2017 survey of commercial tool support has certainly moved and should not be
  repeated as current.
- Costin states the *effect* of the broken escaper, not the Lua rule behind it. That a
  table replacement yielding `nil` or `false` leaves the match unchanged comes from the
  Lua manual, not from this paper.
- The paper says determining sanitizer safety is "non-trivial" using pure static
  approaches and that the base64 content-type case "will simply not work or becomes
  absolutely non-trivial". It never says undecidable and proves nothing.
- `LuaScope thread` appears only inside a configuration listing. The paper does not
  discuss what the directive means or that a shared scope carries interpreter state across
  requests.
- The tool's source and sink lists — the part a later run would most want — are not in the
  paper.

## Existing coverage

Two things in the tree are credited to this paper and both hold; a third block is Costin's
and is currently marked unresolved; and one claim about it is slightly overstated.

**Supported.**

- `lua-idioms.md:64–71`, the silent `gsub` escaper. Listings 15 and 16, and Costin's own
  reading that the pattern still matches the bare characters while the table keys no
  longer do. The corpus's added sentence — "A table or function replacement that yields
  `nil` or `false` leaves the match unchanged" — is correct Lua and is *not* in Costin; it
  is the corpus explaining the mechanism behind the paper's effect, which is the right way
  round but matters if that sentence is ever cited to him. The line about this being "a
  shape a hostile commit can wear" is supported: Costin footnotes the bumblebee accident
  and the Juniper ScreenOS unauthorized code as the two provenances.
- `lua-idioms.md:181–186`, Lua Pages and `cgilua.handlelp` executing the named page.
  Sections V.E and VI.D.3, with the `<?lua … ?>` delimiters. The prose omits `<%= %>`,
  which is also in the paper and is where the tainted value actually lands in Listing 17.
- `lua-idioms.md:134–141`, suffix and prefix concatenation as a non-check, the
  percent-encoded NUL truncating `io.open(name .. ".txt")`, and `handlelp(t .. ".lp")`
  doing the same and then executing. All three are Listings 9, 10 and 11 with their
  trigger URLs. The generalization that neither the prefix nor the suffix is a check is
  the corpus's and is correctly drawn.
- `shotgun-parsers.md:127–137`, the sanitizer list as the tool's own accept-set and the
  runtime sink-language caveat. Section VI.D.2, with one strengthening: Costin writes that
  determining sanitizer safety is "non-trivial … using pure static approaches", where the
  prose says "not decidable from the source". The stronger claim is true and consistent
  with the skill's Rule 3 framing, but it is not what this paper says; either soften it or
  route the decidability claim to `sassaman-langsec-tr-2011`. The companion sentence,
  "where the content type is computed rather than literal no static answer exists", is
  close enough to Costin's own "will simply not work" to stand.
- Both entries in `lua-idioms.md`'s `## Sources` are accurate.

**Resolvable, currently unresolved.** `lua-idioms.md:161–173`, the four-hosting inventory,
is marked unresolved in `bibliography/resolutions.md` on the grounds that grep did not tie
the per-hosting source and sink lists to the paper. The *inventory* is Costin's — Sections
III.B and IV enumerate exactly `mod_lua`, CGILua, `ngx_lua`/OpenResty and Lua-WSAPI, set
up under Apache, Nginx and Lighttpd, as the coverage of "existing technologies and
setups". The API lists are only partly his: `cgilua.QUERY`, `cgilua.put`, `r:parseargs()`,
`r:puts`, `r.content_type`, `ngx.say`, `ngx.header.content_type`, `print`, `os.execute`
and `io.popen` all appear in the paper; `get_post_args`, `get_headers`, `ngx.var.*`,
`ngx.redirect`, `r:parsebody()`, `r.headers_in`, `r:write`, `cgilua.POST` and
`cgilua.htmlheader` do not. Splitting the row would resolve the inventory here and leave
the API lists unattributed, which is what they are.

**Overstated.** `lua-idioms.md:64` calls the broken escaper "a one-character mutation of a
correct HTML escaper". Costin's Listing 16 adds a leading space to all four keys, so the
diff is four characters. Proposed wording: "a one-character change to each key of a
correct HTML escaper". Everything downstream of that clause is accurate.

**Not found in this source.** `lua-idioms.md:168–169` reads the `LuaScope` directive as
deciding whether interpreter state is shared across requests, with a shared scope making
globals a cross-request channel. `LuaScope thread` appears in Costin's Listing 2 and
nowhere else; the semantics and the consequence come from Apache's documentation.
`lua-idioms.md:191–194`, the OpenResty 100-entry truncation defaults, is OpenResty
documentation and `resolutions.md` correctly does not route it here.

**Absent from the tree, and worth it.** The Nmap and Wireshark entry points; the
tool-coverage question that Lua Pages exposes; second-order flows as a named class; and
the synthetic-corpus calibration for citing any scanner's clean report. Cited nowhere and
correctly so: the tool itself, the sample corpus, the malware survey and the BAT export
mode.
