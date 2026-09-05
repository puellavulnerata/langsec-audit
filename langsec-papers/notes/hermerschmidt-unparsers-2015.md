# hermerschmidt-unparsers-2015

## What it is

Hermerschmidt, Kugelmann and Rumpe argue that injection vulnerabilities are unparsing
failures rather than parsing failures, and that the fix belongs in the grammar rather than
in the application. They extend the standard round-trip correctness property for unparsers
to the adversarial case, add a per-token *encoding table* to a context-free grammar in the
MontiCore language workbench, and generate from that one grammar four artifacts: a parser,
an unparser, a context-sensitive encoder used while unparsing, and the matching decoder
used while parsing. Composition is handled by replacing a nonterminal of a super-language
with the start symbol of a sub-language and defining an encoder application order. The
evaluation is a composed HTML+JavaScript grammar driving a test web application, scanned
with OWASP ZAP and a subset of FuzzDB. Scope is context-free output languages; there is no
measurement of prevalence and no comparison against existing anti-XSS frameworks.

## Claims and figures

- **The extended round trip** (Section III). The property from Danielsson and Arnoldus et
  al. is `parse(unparse(x)) = x` for every AST `x`, and it assumes the AST holds only
  previously-parsed valid data. Hermerschmidt's group extends it to
  `parse_decode(unparse_encode(m)) = m` where the data tokens of `m` hold
  attacker-controlled bytes, explicitly including control tokens of the output language.
  Their definition of a malicious AST is structural: `m` is malicious if no document `d`
  in `L` has `parse(d) = m` — the program is asking the unparser to emit an AST that is
  not the AST of any document in the language.
- Injection is defined the same way, without reference to a target technology: an
  injection vulnerability means "the adversary is able to produce documents in the
  language L that are not intended by the developer." The paper's framing point is that
  naming the bug after the target language — SQL injection, XSS — "masks the common nature
  of these vulnerabilities."
- **Context is a grammar-level notion** (Section III): "a context corresponds to a token
  in the language's grammar." The consequence, stated in Section III and again in the
  conclusion, is that the correct encoder cannot be chosen when the input arrives, because
  the context is a property of the position in the *output* document — so encoding must
  happen during unparsing, not during input parsing.
- Applying the wrong context's encoder is not neutral: "If an encoder is used in a context
  it was not made for, it may encode some control characters by coincidence, but fail to
  encode others" (Section III). That is the mechanism behind most surviving XSS in escaped
  code.
- **The design** (Section IV). One `encodeTable` per grammar token maps a control token to
  an escape sequence; `subparser token` marks a token whose content is a nested language
  (Listings 1 and 2 give the MontiCore syntax). The authors name their own failure mode:
  "control tokens that are missing in the encoding table or whose encoding results in
  another control token lead to injection vulnerabilities in the unparser." Their proposed
  remedy — a default table encoding everything the token's regular expression forbids — is
  future work, not implemented.
- The unparser could instead reject a data token that violates the token's regular
  expression, but the authors reject that as a general answer because it forbids
  legitimate data: "books published by O'Reilly won't work in a SQL query" (Section IV).
  Escaping exists to keep legal data legal.
- **Composition ordering** (Section IV-A), the paper's one mechanical result. For a
  super-language A embedding sub-language B: unparse B to a string, place it in A's data
  token, then apply A's table — encoding runs innermost-first, outward. Decoding must
  mirror it: parse the super-language, decode its tokens, *then* parse the sub-language,
  because decoding turns escape sequences back into control tokens of the super-language
  and doing it in the wrong order changes how the inner parse reads them.
- **Two directions of injection** (Section IV-B), using OWASP's terms. *Injecting up*
  breaks out of a context and modifies the document's structure. *Injecting down* injects
  control tokens into a context to change the meaning of the statement without breaking
  out.
- **Two remedies with a stated discriminator** (Section IV-B). Reduce the *output* grammar
  to a subset — safe for all inputs whatever their provenance, but requires rewriting
  productions and the authors call it inelegant. Or define a reduced *input* grammar,
  validate input against it, and copy the validated subtree into the output AST — handier,
  but sound only if the program logic does not alter the input between validation and
  emission. Their rule: input reduction suits systems where input reaches the output
  unmodified; for a system whose processing logic changes or enriches the input from
  several sources a reduced output grammar is "inevitable," because validation at the
  entrance cannot know the context the value will land in.
- **Implementation** (Section IV-C). Generated encoders may be replaced by hand-written
  Java per token; the generated code then validates the *encoded* data token against the
  token's regular expression as a backstop, which catches a bad encoder only where the
  token definition is tight. Because building an AST in code is tedious, they parse a
  template document containing `#name#` markers into a preinitialized AST — the template
  must itself be a valid document of the language, which is the whole difference from
  string templating.
- **Evaluation** (Section V). Grammars for HTML and JavaScript, composed. A test
  application renders one input into seven distinct output contexts (Listing 3): a form
  `action` URL, an `input` `value` attribute, element text, two `onclick` attributes with
  different quoting, a second `input` value, and a `<script>` body. ZAP's Active Scan,
  with the reflected-XSS, CRLF-injection and parameter-tampering rules at threshold Low
  and strength Insane, sent 100 attack strings and raised 2 alerts, both for the input
  `;alert(1)` and both adjudicated by the authors as false positives — correctly encoded
  JavaScript string literals inside an HTML attribute (Listing 4). Then eleven FuzzDB XSS
  strings, one or more per attack group, were submitted to every marked context and
  checked in a browser; all rendered as text and none executed.
- The HTML/JavaScript context inconsistencies they had to encode (Section V): `<`, `>` and
  `&` must be encoded in every tag body *except* a `<script>` body; inside any attribute,
  those plus quotation marks must be encoded, including in a JavaScript-bearing attribute
  such as `onclick` — with the result that `alert('&quot;')` displays `&quot;` from a
  script body but a quotation mark from an `onclick`, and `(5 &lt; 6)` works in an
  `onclick` and not in a script body. They report implementing all of these as encoding
  tables.
- **The stated assumption** (Section VI): "Clearly we assume an idealized world here,
  where unparsers and parsers are generated from the same grammar. Considering the
  differences in parser implementations adds another dimension to the problem."
- The companion deck adds one thing the paper withholds. The paper thanks Benedikt
  Westermann for finding an XSS in an early version of the HTML encoding table without
  saying what it was; slide 11 says: the manual penetration test that followed the
  automated scan found an error in one encoding table, `<script>` versus `<Script>`, and
  the fix was adding case-insensitive and whitespace-insensitive matching options. The
  encoding table is a recognizer and it had a normalization gap.

## Generalizes

- **Injection is the writer's bug.** Wherever a program builds a document in any format
  from data it did not generate, it is the same vulnerability class as SQLi and XSS —
  including formats with no name, no library and no CVE history. The paper names cars,
  industrial control systems and enterprise backend protocols as where this goes unnoticed
  precisely because nobody has coined a name for the bug there.
- **The correct escape is a function of position in the output grammar**, so escaping at
  input time is structurally wrong however good the escaper is. This is stronger than
  "escape on output, not input", because it supplies the unit — one encoder per grammar
  token — and the reason.
- **The adversarial round trip is a test oracle**: build the output document from an AST
  whose data tokens hold control tokens of the output language, re-parse the emitted
  document, require the AST back unchanged. Strictly stronger than the benign round-trip
  idempotence already in `differentials.md`, and it applies to any writer.
- **Encode innermost-first, decode outermost-first** holds for any nesting of languages —
  JavaScript in HTML, a shell command in a YAML field in a template, HTML in JSON in HTTP.
  Where a codebase applies escapers in the other order, or applies the outer one first
  because it happens to run first, that is a finding independent of format.
- **Injecting up versus injecting down** is a distinction the corpus does not currently
  make and it changes the fix: breaking out of a context is fixed by encoding, changing
  meaning inside a context is not, and needs a reduced language on one side or the other.
- The **choice between reducing the output language and reducing the input language**,
  with the discriminator being whether the program logic touches the data between
  validation and emission, is a recommendation an auditor can give as it stands.
- **An encoding table is a recognizer with an accept-set** and fails the same ways any
  hand-written one does: a missing control token, a replacement that is itself a control
  token, and case or whitespace normalization gaps. The authors' own table had the third.

## Specific

MontiCore's concrete syntax — `encodeTable`, `subparser token`, the `options` block, lexer
lookahead — and the `#name#` template convention are tool facts. The HTML/JavaScript
context table (`&quot;` behaving differently in `onclick` and `<script>`, `&lt;` likewise)
is an HTML-and-JavaScript fact and belongs with that material; the corpus has no
`html-format.md`, so its home is `javascript-idioms.md` if anywhere. The ZAP and FuzzDB
counts measure one implementation of one grammar pair and generalize to nothing.

## Audit actions

- **Inventory the output languages alongside the input languages.** For each, name where
  the document is constructed and by what: an AST plus a generated unparser, a template
  engine, or string concatenation. The second and third are the finding. SKILL.md Step 1
  currently inventories input languages only.
- For every point where data crosses into an output document, name the *grammar token* it
  lands in and check that the encoder applied is the one for that token. A single global
  `escape()` used at more than one output context is a differential by construction.
- Read the escaper or encoding table as a recognizer: which control tokens of the target
  language are absent from it; does any replacement string itself contain a control token;
  is the matching case- and whitespace-sensitive where the target language is not. The
  `<script>`/`<Script>` bug is the worked example and it survived an automated XSS scan.
- Ask whether the program logic modifies validated input between the input recognizer and
  the output writer. If it does, input-side validation cannot be the defence and the
  recommendation is to constrain the output grammar instead.
- Where languages nest, check the order in which encoders and decoders run against
  innermost-first / outermost-first. Getting it backwards breaks the round trip silently.
- Recommend the adversarial round-trip test rather than a scanner: emit from an AST
  holding control tokens, re-parse, compare structurally. A scanner measures the strings
  it happens to carry; this measures the property.
- Say which direction the injection goes — up, out of the context, or down, inside it —
  because the fixes differ.
- Grep the output side: string concatenation and format strings that build a document,
  `println`-family calls on a document stream, template engines and their autoescape
  setting, and any escaper invoked anywhere other than immediately at the emission point.

## Rules

**Rule 2, mirrored.** The paper's real contribution to the skill is that the dual of
"recognize the whole input before processing" is "construct the whole document, then emit
it through a writer derived from the grammar." Their backstop — validating the encoded
data token against the token's regular expression before emission — is an output-side
recognizer boundary, and it is checkable in the same way the input-side one is.

**Rule 3** most directly: parser and unparser are two components that must agree on the
language, and they agree only if generated from one grammar. The authors state that their
guarantee assumes exactly this and that differing parser implementations reopen the
problem — which is the undecidability caveat arriving from the writer's side.

**Rule 1** indirectly: the remedy for injecting down is to weaken the output language,
which is the standard power-reduction move applied to output rather than input.

## Limits

- **The evaluation is a demonstration, not a security evaluation.** One test application,
  one grammar pair, seven output contexts, 100 automated attack strings and eleven
  manually chosen FuzzDB strings. "Found no XSS" over that corpus is not "no XSS is
  possible", and the paper does not claim it is.
- The two ZAP alerts were adjudicated false positives by the authors themselves; nobody
  else checked.
- **Correctness rests entirely on hand-written encoding tables**, one per token, and the
  authors' own manual test found a bug in one of theirs after the automated scan passed.
  The approach relocates the trust from the application developer to the language
  developer; it does not remove it. The default encoding table that would blunt this is
  future work.
- **The guarantee assumes parser and unparser are generated from the same grammar**
  (Section VI). Against a real browser's HTML parser — which is not generated from their
  grammar and which repairs rather than rejects — the round-trip property does not hold.
  Browser rendering was checked for eleven strings only.
- Nothing here addresses **parsers that repair**, and HTML error recovery is how most real
  XSS survives correct escaping. The paper does not claim otherwise and does not treat it.
- **Context-free output languages only.** Nothing about formats where unparsing must also
  compute consistent lengths, offsets or checksums; the unparser there has obligations
  this design does not model.
- No performance data, no adoption data, and no evaluation on the custom and industrial
  formats that motivate the paper. The claim that the approach works "for all context-free
  languages" is an argument from construction, not an experiment.

## Existing coverage

`sql-idioms.md` already makes the strongest form of this argument for one format —
"Parameters are the recognizer boundary; escaping is not", and "an escaping function is an
attempt to write a recognizer for the database's grammar in the application, and it is
wrong for the same reason every hand-written recognizer for a strong language is wrong."
Hermerschmidt is the general case of that file's specific claim, and its second-order
injection and identifier-interpolation material is the same phenomenon.

`format-design.md` already contains the thesis in one unattributed sentence: "where an
escaping rule is unavoidable, make it part of the grammar and generate its recognizer,
never a hand-written escape function called by convention at each site." Its "recognize a
subset you define" section is the output-grammar-reduction remedy in its input-side form.

`shotgun-parsers.md` "Three myths to refuse" already rejects input sanitization and
escaping-as-string-replacement, and carries the audit action of demanding the sanitiser
list; it does not say where the correct escape is chosen or why one escaper cannot serve
two contexts. `differentials.md` has the benign round trip `parse(serialize(parse(x))) =
parse(x)` and "look for re-serialization anywhere in the path… the writer is a second
model of the format" — the adversarial round trip is the stronger version of that test.
`filters-and-detectors.md` frames the filter requirement as a relation between two
accept-sets, which is the same shape as reduce-the-input versus reduce-the-output.
`shell-idioms.md`, `javascript-idioms.md` and `lua-idioms.md` hold the format-specific
injection material, and `lua-idioms.md`'s silent `gsub` escaper is the encoding-table
failure in another language.

Nothing in the tree treats the output side as an audit step in its own right, and SKILL.md
Step 1 inventories input languages only. The corpus also holds this group's successor
paper, `bieschke-automated-encoders-2017`, which should be read before placing this
material.
