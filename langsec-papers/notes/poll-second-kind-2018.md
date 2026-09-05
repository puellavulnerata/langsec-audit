# poll-second-kind-2018

## What it is

Erik Poll (Radboud University), LangSec / IEEE SPW 2018. Explicitly a systematisation
paper with no new results or implementation. Poll splits input-handling flaws in two:
**processing flaws**, where the program's own handling of input goes wrong — buffer
overflows in parsers, parser differentials, logic errors — and **forwarding flaws**, where
input is passed on to a back-end whose language it is written in, which is SQL injection,
XSS, command injection, path traversal, LDAP injection. He observes that nearly all
LangSec work, and nearly all the LangSec workshop, addresses the first, and that the
taxonomy of LangSec errors and remedies in Momot, Bratus, Hallberg and Patterson's "Seven
Turrets of Babel" has no entry for the anti-patterns and remedies of the second. The body
of the paper surveys those anti-patterns and remedies and places them in
language-theoretic terms.

## Claims and figures

- **The distinguishing property** (Section II-B). A forwarding flaw needs no parser bug:
  the back-end parses and processes its input correctly. The problem is that its
  functionality is exposed to the attacker without constraint. So the weird machine here
  "is often not quite so weird" — it provides the normal functionality of a SQL database
  or an operating system. Poll's contrast: in a processing flaw the abusable behaviour was
  introduced *by accident*; in a forwarding flaw it was introduced *deliberately* and
  exposed by accident.
- **Forwarding is a subset of injection** (Section II-B). In-band signalling attacks —
  blue boxes for phone phreaking — are injection but not forwarding, because the abused
  interface is directly reachable rather than reached by something forwarding to it.
- **Malicious attachments** (Section II-C). A Word document with a PowerShell macro is
  ordinary OS command injection. Poll notes attackers prefer it to parser bugs because a
  parser-bug payload depends on a specific flaw in a specific viewer and is harder to
  craft than a macro: exploiting a feature beats exploiting a bug.
- **Two shared root causes** (Section II-D): the expressive power of the back-end input
  languages, and the sheer number of them — SQL, OS commands, path names, LDAP, XML, HTML
  with CSS and JavaScript inside it.
- **Input or output problem?** (Section II-E). A forwarding flaw spans two systems and is
  simultaneously both, because the back-end's input language is the front-end's output
  language. Poll declines to assign blame and reframes: choosing a powerful generic
  interface between the two — arbitrary SQL, say — places on the front-end the
  responsibility for ensuring no input can subvert it.
- **Shotgun parsing is present but may be unavoidable** (Section III-A, repeated in the
  conclusion). Part of the parsing happens in the back-end rather than in the application,
  which is the shotgun-parsing anti-pattern; but the back-end exists to process data and
  has to parse to do it, so "eliminate the shotgun parser" is not an available
  recommendation here in the way it is for processing flaws.
- **Filtering and sanitisation are different operations, and the terms are conflated**
  (Section III-B). Filtering rejects invalid input; sanitisation (also called escaping or
  encoding) transforms it. Escaping is context-sensitive, so one generic escaper cannot be
  right for several back-ends. The structural argument is placement: at the point of
  input, where you know the data is untrusted, you do *not* yet know the context it will
  be used in — the same string might end up in a path name, a URL, a SQL query and a
  fragment of HTML, each needing different escaping. PHP's `magic_quotes` is the named
  anti-example; it was deprecated in PHP 5.3.0 and removed in 5.4.0 in 2012. Poll notes
  canonicalisation is a third aspect of validation and sets it aside.
- **String concatenation is unparsing** (Section III-C). Given that LangSec is about
  parsing, Poll's observation is that building a query by concatenation is the inverse
  operation, and "the whole problem with forwarding attacks is that the back-end service
  may parse query strings in a different way than intended". He contrasts two models: Su
  and Wassermann (POPL'06) traced user input through the application at run time and
  flagged a query whose *parse-tree shape* changed, which is a negative security model
  applied at run time; parameterised queries are a positive model applied at compile time.
- **Strings as the general anti-pattern** (Section III-D), which Poll argues is more
  general than concatenation, for three reasons: one type used for names, file names,
  addresses, URLs, HTML and JavaScript hides both the intended use and whether the value
  was validated; strings are by definition unparsed data, so a program using them parses
  at run time, and the same string may reach several different parsers; and a string
  parameter in an interface usually hides a whole language with expressive power nobody
  needed. He notes Arce et al.'s "Avoiding the Top 10 Software Security Design Flaws"
  warns only about strings that mingle data and control in APIs, and says he would go
  further: structured types are preferable everywhere, and the host language's memory
  safety does not change the argument.
- **Remedies** (Section IV). Reduce expressive power — parameterised queries cut both the
  power of the interface and the amount of run-time parsing. Use types to distinguish
  *languages* (HTML from URL from file name). Use types, or type qualifiers, to
  distinguish *trust levels* (compile-time constant from tainted input), which Poll traces
  to Denning's 1977 information-flow work and through Jif, SPARTA on the Checker
  Framework, Microsoft's SAL for C/C++, and SPARK/Ada. The two uses are orthogonal and
  combine. Beyond types, Wyvern's type-specific languages embed the back-end languages
  natively in the programming language, so the programmer gets the syntactic convenience
  of strings over structured data.
- **Why output escaping can work where input escaping cannot** (Section IV-E). Samuel,
  Saxena and Song's context-sensitive auto-sanitisation for web templating (CCS'11,
  implemented for Google Closure Templates) uses type qualifiers to distinguish constants
  from unsanitised variables, so type inference can trace which sanitisations have run
  and, given the use context, insert the ones still needed. That is exactly the
  information `magic_quotes` did not have. Google's wider approach (Kern, CACM 2014) adds
  inherently safe API wrappers and types such as `SafeHtml`, constructible only through a
  limited set of constructions, which is what makes the type's guarantee sound. The
  Trusted Types for DOM Manipulation proposal (WICG, 2017) extends the pattern by
  replacing the DOM's string-based APIs with typed ones.
- **The struggle is not over** (Section IV-E). Lekies et al.'s script gadgets (CCS'17)
  break XSS mitigations by reusing code already on the page; Poll calls them "an excellent
  example of yet another weird machine".
- The slide deck adds one thing the paper does not: `printf(user_input)` as a forwarding
  flaw with **no serialisation in the front-end at all**, showing that unparsing is the
  usual route into the class but not a necessary one.

## Generalizes

The **processing/forwarding split is a scoping question**, and it applies to any component
in any domain: for each attacker-controlled input, does this component consume it, forward
it, or both? An audit that only asks the first question produces a report that reads as
complete and is not, and the two halves have different fixes.

**Escaping placement generalizes as a rule**: filtering belongs at input, where trust is
known; sanitisation belongs at output, where the use context is known. A codebase that
escapes at the input boundary is structurally wrong regardless of whether its escaper is
correct, and a single generic sanitiser sitting in front of several back-ends is wrong by
the same argument. The converse problem at the output boundary — knowing the context but
not the data's origin — is what type qualifiers supply, which is the mechanism behind
every remedy in Poll's Section IV.

**Injection is a differential between an unparser and a parser.** The front-end
serialises, the back-end parses, and the flaw is that they disagree about what the byte
string means. That puts the whole class under Rule 3 rather than leaving it as a hygiene
issue, and it predicts where to look: wherever one component composes a string another
component will parse.

**Strings are the output-side twin of the no-validated-type failure.** The audit already
asks whether there is a type that can only hold valid input; Poll's argument is that the
same question applies on the way out, and that an interface parameter typed as a string is
carrying a language nobody wrote down.

The **calibration** generalizes and is the most immediately useful thing in the paper: on
a forwarding path, "remove the shotgun parser" is not available, so the recommendation has
to be to narrow the interface rather than to restructure the parsing.

## Specific

Wyvern, Trusted Types, `SafeHtml`, Closure Templates and `magic_quotes` are web-stack
instances. The mechanism — types carrying language identity and trust level, with a
restricted set of constructors — transfers; the artifacts do not. The PHP version numbers,
the OWASP Top 10's placement of injection and XSS, and the argument about whether XSS
deserves its own entry are context rather than audit material.

## Audit actions

- At Step 1, record for every attacker-controlled input where it *leaves* the component as
  well as where it enters, and name the back-end language it lands in. A forwarding sink
  whose target language nobody has named is the same finding as a format with no grammar.
- Locate every escaping or sanitising call and ask two questions about each: is it at the
  input boundary or the output boundary, and is the use context determined at that point?
  Input-side escaping is a finding on its own terms. One generic sanitiser ahead of
  several different back-ends is a second.
- Grep for string-typed parameters in interfaces that carry a language — a query, a path,
  a command line, a fragment of markup, a format string — and report the *type*, not only
  the concatenation site. The follow-up question is what it would take for the parameter
  to be structured: a parameterised query, an argument vector rather than a command line,
  a typed wrapper.
- Ask whether the front-end unparses at all. Where it does, add the pair (this unparser,
  that back-end parser) to Step 5's inventory of second parsers, alongside the in-tree
  cases.
- Where a project has adopted typed wrappers — `SafeHtml`, Trusted Types, a tagged newtype
  — audit the **constructors**, not the uses. The guarantee is exactly the set of ways a
  value of that type can be made, and one raw escape hatch voids it everywhere.
- Do not recommend removing the shotgun parser on a forwarding path. Recommend reducing
  the expressive power of the interface, and say which constructs of the back-end language
  the narrower interface makes unreachable.

## Rules

**Rule 1** principally: the back-end's input language is far more powerful than what the
front-end needs from it, and every remedy in Section IV is a way of weakening it —
parameters, structured types, a native embedding. **Rule 3** for the mechanism: the flaw
is disagreement between the front-end's unparse and the back-end's parse. **Rule 2** only
negatively, and this is worth saying in a report: full recognition of the front-end's own
input does not prevent a forwarding flaw, so a clean recognizer boundary is not an answer
to this class.

## Limits

- An SoK with no new results, no implementation and no measurement (Section I). Nothing
  here supports a quantitative claim of any kind — no base rates, no prevalence, no
  effectiveness.
- Poll says he is "only connecting some dots I happen to be aware of; there may well be
  others", and the conclusion asks the audience for more anti-patterns and remedies. The
  survey is not claimed to be complete.
- No evidence is offered that typed APIs eliminate the class in practice, and the paper
  cites script gadgets as evidence that DOM-based XSS survives its mitigations.
- The assumption that the back-end parses correctly is stated as a simplification in
  Section II-B and set aside. Real back-ends have parser bugs, and a real audit has to
  consider both.
- The distinction is not perfectly sharp, and Poll says so: in-band signalling is
  injection but not forwarding, and in reflected XSS the browser is both front-end and
  back-end.
- The remedies are all preventive design measures. The paper offers no guidance on
  assessing an existing codebase, no detection technique, and no way to tell how much of
  an existing interface's expressive power is actually reachable.

## Existing coverage

- `shotgun-parsers.md` "Three myths to refuse" already rejects input sanitization,
  escaping as string replacement, and sanitizing-input-plus-output, and its taint-tool
  section already makes the point that exploitability depends on the sink's language at
  run time. What Poll adds is the *reason* input escaping cannot work — the use context is
  unknown at that point — and the corresponding positive case for output escaping when
  types supply the context.
- `sql-idioms.md` opens with Poll's framing almost verbatim ("usually not the language the
  parser is written in — it is the language the parser is writing into") and its first
  section is "Parameters are the recognizer boundary; escaping is not".  `shell-idioms.md`
  does the same for command lines, including that no escaping function can be safe because
  it would have to be a full shell parser.
- `format-design.md` "In-band signaling" lists SQL and command injection and format
  strings as one shape, with an escaping function standing in for a recognizer — which is
  the paper's Section II-B observation that in-band signalling is injection without
  forwarding.
- `SKILL.md` Step 7 already treats shell and SQL as "different in kind", and its recurring
  "no validated type" failure is the input-side half of Poll's strings argument.
- `weird-machines.md` covers substitution-as-computation with the Reddit comment bomb and
  Heiderich's CSS-only extraction, which are script-gadget-adjacent. It does not state
  Poll's framing that a forwarding flaw's weird machine is *intended* functionality
  exposed by accident, as against accidental functionality introduced by a bug.
- `differentials.md` "Where a second parser hides" names "a parser and its serializer,
  which encodes an implicit second model of the format", but that is round-tripping inside
  one system; the front-end-unparser versus back-end-parser pair is not covered there.
- Nothing in the tree covers the processing/forwarding split as a scoping question at Step
  1, the input-versus-output escaping placement argument, types for language identity and
  trust level as orthogonal axes, or the calibration that shotgun parsing is unavoidable
  on a forwarding path.
