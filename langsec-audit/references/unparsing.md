# Unparsing: the output side of the boundary

Read this during Step 1 whenever the code under audit *builds* something another component
will parse — a query, a command line, a path, a filter expression, a markup fragment, a
document in a format nobody has named. The rest of the skill treats the program as a
reader; this file treats it as a writer.

The framing is Erik Poll's. Input flaws come in two kinds: **processing flaws**, where the
component's own parser mishandles the bytes, and **forwarding flaws**, where the component
parses correctly and hands a well-formed string to a back-end whose functionality is now
exposed to the attacker without constraint. Everything else in this skill is about the
first kind. SQL injection, command injection, XSS, LDAP and SMTP injection, and every
unnamed instance in an industrial protocol are the second.

Two consequences set the terms for the whole file. In a processing flaw the abusable
behaviour was introduced *by accident*; in a forwarding flaw it was introduced
*deliberately* and exposed by accident, which is why the resulting machine is, as Poll
puts it, often not very weird — it is a SQL database doing what a SQL database does. And
full recognition of the component's own input does not prevent a forwarding flaw. **A
clean recognizer boundary is not an answer to this class**, so an audit that establishes
one and stops has not finished.

## The scoping question Step 1 does not ask

For every attacker-controlled input, ask whether this component **consumes** it,
**forwards** it, or both. Record where the data leaves as well as where it enters, and
name the back-end language it lands in.

A forwarding sink whose target language nobody has named is the same finding as a format
with no written grammar, and for the same reason: the accepted language is whatever the
back-end happens to accept, nobody has enumerated it, and it changes when the back-end is
upgraded. Report it at the same severity.

The inventory is cheap and the audit is not complete without it. Grep the output side:
string concatenation and format strings that build a document, `println`-family calls onto
a document stream, template engines and their autoescape setting, and any escaper invoked
anywhere other than immediately at the point of emission.

## Escaping at the input boundary is wrong however good the escaper

This is the load-bearing argument and it is structural, not a matter of care.

Hermerschmidt, Kugelmann and Rumpe put it precisely: a context *is* a token in the output
language's grammar. Which characters must be escaped, and how, is a property of the
position the value will occupy in the emitted document. At the input boundary you know the
data is untrusted and you do not yet know where it will land — the same string may end up
in a path name, a URL, a SQL query and a fragment of markup, each needing a different
encoder. At the output boundary you know the position and not the provenance. Neither end
has both halves, which is why the remedies that work supply the missing half with types
rather than with a better escaper.

Applying the wrong context's encoder is not merely ineffective. It "may encode some
control characters by coincidence, but fail to encode others" — which is the mechanism
behind most surviving injection in code that visibly escapes.

So:

- **A single global `escape()` reached from more than one output context is a differential
  by construction.** Find it by call site, not by reading its body.
- **Escaping performed at the input boundary is a finding on its own terms**, before
  anyone asks whether the escaper is correct. PHP's `magic_quotes` is the canonical
  instance and was removed from the language for exactly this reason.
- **One generic sanitiser ahead of several different back-ends is a second finding**, by
  the same argument one level up.

## The adversarial round trip

The benign property — parse what you emitted and get the same tree — is weak, because it
holds trivially for data that contains no control tokens. Hermerschmidt's group extends it
to the case that matters: build the output document from an AST whose *data* tokens hold
control tokens of the output language, emit it, re-parse, and require the AST back
unchanged.

Their definition of a malicious tree is worth carrying because it needs no notion of
attacker intent: a tree is malicious when no document in the language parses to it. The
program is asking the writer to emit something that is not the parse of anything.

This measures the property rather than a payload list, which is why it beats a scanner: in
their own evaluation an active scan at maximum strength raised two alerts, both false
positives, and the encoding-table bug in their implementation was found afterwards by
hand. Recommend the round trip; treat a clean scanner run as unevidenced.

Where languages nest, the order is fixed and getting it backwards fails silently. **Encode
innermost-first, outward**: unparse the inner language to a string, place it in the outer
language's data token, then apply the outer token's encoder. **Decode outermost-first**,
because decoding turns escape sequences back into control tokens of the outer language and
doing it early changes how the inner parse reads them. Check any codebase that composes
escapers against this, including the common accident of applying the outer escaper first
because it happens to run first.

## Which direction the injection goes

The distinction changes the fix, so put it in the finding.

**Injecting up** breaks out of a context and alters the document's structure. Encoding
fixes it; a correct encoder for that grammar token makes it unreachable.

**Injecting down** stays inside the context and changes the meaning of the statement
without breaking out. Encoding does not fix it, because nothing is escaped that would not
legally appear there. The fix is a narrower language on one side or the other.

For injecting down there are two remedies with a stated discriminator, and the
discriminator is the useful part. Reduce the **output** grammar to a subset — safe
whatever the data's provenance, and it requires rewriting productions. Or define a reduced
**input** grammar, validate against it, and copy the validated subtree into the output
tree — cheaper, and sound only if the program logic does not alter the data between
validation and emission.

So the audit question is mechanical: **does anything modify the value between the input
recognizer and the writer?** If it does — enrichment from another source, a
transformation, a merge — input-side validation cannot be the defence and the
recommendation is to constrain the output grammar. That is the more expensive answer and
it is the one to give.

## The encoding table is a recognizer

Whatever form the escaping takes — a table, a switch, a regular expression, a library call
— read it as a recognizer with an accept-set and check it the way you would check any
hand-written one:

- Which control tokens of the target language are **absent** from it?
- Does any replacement string itself contain a control token of that language?
- Is the matching case- and whitespace-sensitive where the target language is not?

The third is the worked example, and it is instructive because the authors found it in
their own implementation: an HTML encoding table matched `<script>` and not `<Script>`.
The fix was case- and whitespace-insensitive matching. An automated XSS scan had already
passed.

Hermerschmidt's group also names the general failure of their own design: control tokens
missing from a table, or encoded into another control token, reintroduce the vulnerability
in the generated unparser. The approach relocates trust from the application developer to
the grammar author. It does not remove it, and an audit should say so.

## Strings are the output-side twin of "no validated type"

Step 7 asks whether a type exists that can only hold valid input. Poll's argument is that
the same question applies on the way out, and that it is more general than string
concatenation.

One type used for names, file names, addresses, URLs, markup and code hides both the
intended use and whether the value was ever validated. Strings are by definition unparsed
data, so a program passing them parses at run time, possibly several times in different
parsers. And a string parameter in an interface usually carries a whole language with
expressive power nobody needed.

Report the **type**, not only the concatenation site, and ask what it would take to make
the parameter structured: a parameterised query, an argument vector rather than a command
line, a typed wrapper such as `SafeHtml` or Trusted Types.

Where a project has adopted typed wrappers, **audit the constructors, not the uses**. The
guarantee is exactly the set of ways a value of that type can be made, and one raw escape
hatch voids it everywhere. This is the same reasoning `shotgun-parsers.md` applies to a
sanitiser list, arriving from the writer's side.

## Why this class does not go away, and what to compute instead

Alata and Gimenez supply the theorem, and it explains why every generation of escaping
technology has failed the same way.

Call a template *intent-secure* when no completion of its blanks can change the structure
the developer intended. **No infinite regular language has an intent-secure grammar** —
the pumping lemma gives, for any grammar generating it, an injection and a longer
injection valid in the same template, and no choice of grammar escapes it. Any language
containing an infinite regular sublanguage inherits the property. **With two or more
blanks, no infinite context-free language has one either**: such a language is
self-embedding, so filling two blanks can shift a subtree down a level. Only the finite
ones survive.

The ubiquitous such sublanguage is the **separated list**, which is why the catalogue of
injection techniques is shorter than it looks. `(<Condition> OR)* <Condition>`, `(<Query>
;)* <Query>`, `(<Command> ;)* <Command>`, `(--<Parameter> )*`, `(<Email> %0A cc:)*
<Email>` — classic, piggy-backed and UNION-based SQL injection are each one of these, and
so are OS command chaining and SMTP header injection. Two things follow. **A
separated-list production reachable from a blank is a grammar-level, inspectable target**;
you do not need a payload, you need the production. And **a two-blank template is a
strictly stronger finding than a one-blank template.**

What stops this being despair is the decidability split. Intent-security of a *language*
is undecidable from LR(0) upward, so no automated proof that a query language is safe is
available. But intent-equivalence of a *single template* is decidable in the cases that
occur — regular and LR(0) for any intent, context-free for terminal-only intents, which is
what a developer's intent almost always is. **Per-template analysis is available;
language-level guarantees are not.**

Their follow-on work makes that operational, and it is the one place in this skill where
an absence claim is exactly rather than approximately available. Given the target grammar
and the template with its blanks marked, the set of structure-changing completions is
computed exactly, soundness and completeness both machine-checked; intersect it with the
filters the code applies and the output is a count. In their PHP scenario a field
constrained to exactly fourteen characters still admits **182 structure-changing tokens**,
`AND` and `OR` among them. The corpus otherwise sorts every accept-set artifact into an
over- or an under-approximation (`grammar-inference.md`); this is neither, which is what
makes an empty result worth having.

The audit action:

- Write the template down explicitly, with blanks marked. Most codebases already contain
  it as the format string, and producing that artifact is the part an auditor can do
  unaided.
- For each blank, ask what the *language of the blank* is rather than whether known
  payloads are blocked.
- Transcribe the filters as languages: `strlen(x)==14` is Σ¹⁴; `preg_match("/^[0-9-]*$/")`
  is `[0-9-]*`; a whitelist regex is itself.
- Report a count of reachable structure-changing tokens, not a proof-of-concept string.
- Where the intersection is empty, **state the exact scope**: this template, this grammar,
  this filter. It is not a claim about the deployed parser unless the grammar is that
  parser's language.
- Where the interpolation sits inside a protocol conversation rather than a single
  statement, ask whether a completion can produce the *command* separator — CRLF in SMTP,
  a statement terminator in SQL, an argument boundary in a command line. A blank inside
  `MAIL FROM:<□>` that admits a whole `RCPT TO:` command is the shape.

## What to recommend, and what it costs

**Do not recommend removing the shotgun parser.** On a forwarding path it is not
available: part of the parsing happens in the back-end by design, because the back-end
exists to process the data and must parse to do it. Poll is explicit about this and it is
the most immediately useful calibration in the class.

Recommend instead, in this order:

- **Reduce the expressive power of the interface**, and say which constructs of the
  back-end language the narrower interface makes unreachable. Parameterised queries cut
  both the power of the interface and the amount of run-time parsing. An argument vector
  removes the shell's language entirely rather than escaping it.
- **Remove the boundary where the architecture allows it.** Momot's construction puts the
  API definition and the authorization in the database schema, so there is no
  application-built query to inject into. The cost is that the schema becomes the
  application's interface and the team must be willing to own it there.
- **Types carrying language identity and trust level**, with a restricted set of
  constructors. The two uses are orthogonal and combine.
- **Generate the writer from the grammar that generates the reader**, where a
  data-definition language is already in use (`parser-combinators.md`).

The honest costs. The guarantee from generated unparsers assumes parser and unparser come
from the *same* grammar, and Hermerschmidt's group says so directly; against a real
browser's HTML parser, which is not generated from anyone's grammar and which repairs
rather than rejects, the round-trip property does not hold. Nothing in this literature
addresses parsers that repair, and that is how most real XSS survives correct escaping.
The theorem work models SQL as context-free, which is the right model for a *template* and
not the right model for a SQL engine — `sql-idioms.md` treats the engine, where the
language is far stronger, and a report drawing on both must say which object it means. And
the exact-intersection tooling has been demonstrated at second-scale on real grammars but
is not something most teams will adopt this quarter; the artifact it needs — the
written-down template — is worth asking for whether or not they do.

## Sources

- E. Poll. LangSec Revisited: Input Security Flaws of the Second Kind. LangSec / IEEE SPW
  2018 — the processing/forwarding split as a scoping question, why input-side escaping
  cannot work, strings as the general anti-pattern, and the calibration that "remove the
  shotgun parser" is unavailable on a forwarding path. An SoK: no measurements of any
  kind.
- L. Hermerschmidt, S. Kugelmann, B. Rumpe. Towards More Security in Data Exchange:
  Defining Unparsers with Context-Sensitive Encoders for Context-Free Grammars. LangSec /
  IEEE SPW 2015 — a context as a grammar token, the adversarial round trip, composition
  ordering, injecting up versus down, the two reduction remedies with their discriminator,
  and the `<script>`/`<Script>` gap in their own encoding table.
- T. Bieschke, L. Hermerschmidt, B. Rumpe, P. Stanchev. Eliminating Input-Based Attacks by
  Deriving Automated Encoders and Decoders from Context-Free Grammars. LangSec / IEEE SPW
  2017 — keyword-substring closure, where escaping whole keywords is unsound because three
  leaves holding no keyword can unparse into one; and decode-exactly-once.
- E. Alata, P.-F. Gimenez. Towards Programming Languages Free of Injection-Based
  Vulnerabilities by Design. LangSec / IEEE SPW 2025 — intent-security, the pumping-lemma
  results for one and two blanks, the separated-list catalogue, and the split between
  decidable per-template analysis and undecidable language-level guarantees.
- E. Alata, P.-F. Gimenez. JunId: Empowering Static Analysis with Asymptotically Optimal
  Intersection with Incomplete Sentences. LangSec / IEEE SPW 2026 — the exact completion
  set with machine-checked soundness and completeness, and the 182-token count through a
  fourteen-character field.
- F. D. Momot. Work in Progress: Removing the Vulnerable Webapp. LangSec / IEEE SPW 2025 —
  removing the boundary rather than escaping at it.
- L. Hermerschmidt, A. Straub, G. Piskachev. Language-Agnostic Injection Detection.
  LangSec / IEEE SPW 2020 — inventorying output languages, and grepping the writer's own
  emitted literals. Its case-study vulnerabilities were implanted by the researchers.