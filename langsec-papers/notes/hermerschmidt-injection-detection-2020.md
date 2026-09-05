# hermerschmidt-injection-detection-2020

## What it is

A seventeen-slide deck — no accompanying paper — by Lars Hermerschmidt, Andreas Straub and
Goran Piskachev, presenting language-agnostic detection of injection vulnerabilities in
the code that *produces* output rather than the code that consumes it. Its organising
claim is the dual of the one the skill is built around: **shotgun unparsers cause
injection vulnerabilities**, in the same way and for the same reason that shotgun parsers
cause recognition failures. The method infers *unparse trees* from an unparser by dynamic
program analysis, extracts from those trees the *keywords* — bytes in the output that came
from no input and were therefore created by the unparser — and uses them and their
position in the tree to drive targeted fuzzing, evaluating success by comparing parse
trees across an unparse-parse round trip. The tool is MARGOTUA; the constructive
alternative the authors point to is McHammerCoder, the generator from the same group's
earlier grammar-side work on this problem ([[hermerschmidt-unparsers-2015]]). This deck is
the detection counterpart to that construction, and it rests on the earlier paper's result
rather than re-establishing it.

## Claims and figures

There are no numbers in the deck. What it asserts:

- **The output side of a program defines a language, and most code writes that language by
  scattering its syntax through call sites.** The worked example is GNU coreutils `ls.c`,
  where a directory header is produced by calling `quote_name` on the name and then
  pushing the literal `":\n"` at the same call site, inside an `if (recursive ||
  print_dir_name)` block. The deck pairs it with a reproduction — create a directory whose
  name contains a newline, create a second directory, pipe `ls` into `wc -l` — in which
  the line count and the entry count are no longer in correspondence.
- **Keywords are definable operationally**: the bytes of an output that have no origin in
  any input. They are created by the unparser, and their position in the unparse tree is
  exactly where they are structurally valid in the output language.
- **The round trip is the injection oracle.** Run both the original input and a modified
  input through the unparser and then a parser, and compare the structures of the
  resulting parse trees. If the tree changed shape, an injection was found — and the
  fuzzing that produced it has produced a proof-of-concept exploit at the same time.
- **Keyword-guided fuzzing beats blind fuzzing** on unparsers, because the injection
  candidates it generates are targeted at the specific delimiters that unparser emits —
  the deck's example is breaking out of string-enclosing quotation marks.
- **The method's precondition is structural variability in the output.** "Recursive
  descent unparsers" are common in ad hoc implementations and yield very accurate unparse
  trees. Template-based unparsers produce poor trees, and there the method degrades to
  ordinary taint tracking; the authors say mutation fuzzing from a sample output is the
  better tool in that case.
- **Detection is never complete**; the deck says so explicitly and directs readers to a
  constructive approach — generate the unparser from the grammar — as the actual solution.
- The causal chain the deck walks: shotgun unparsers cause injections; correct unparser
  generators are not used; input and output handling look too simple to need one, so core
  libraries are used instead; core libraries do not provide secure input handling; there
  is no awareness of the problem — and the last step loops back to the fourth.

## Generalizes

- **Every output an untrusted value flows into is a language with a grammar, and the
  writer is a recognizer's dual that deserves the same scrutiny.** Log lines, filenames
  and paths, CSV, HTTP headers, email headers, JSON assembled by concatenation, terminal
  output that another program pipes: each has delimiters, and each has code that emits
  those delimiters as literals next to data it did not check against them. This is the
  general case of which SQL and shell injection are the two famous instances.
- **Keywords give a grep.** String literals in output-producing code that are not derived
  from input are the output language's syntax. For each, the question is whether an
  input-derived field reaching the same output can contain it. That is the in-band
  signaling question — payload bytes producing a marker the reader treats as signaling —
  asked on the writing side.
- **A round-trip tree comparison localizes injections, not just differentials.** The law
  `parse(unparse(x))` preserving tree shape is the same law already used as a differential
  test; the deck's contribution is that its failures are injection points with a witness
  attached.
- **The shotgun diagnosis applies symmetrically.** "There is no unparser" beats a list of
  the places a delimiter was emitted without escaping, exactly as "there is no recognizer
  boundary" beats a list of missing checks.
- **The template-versus-recursive-descent split is a scoping fact for any output-side
  analysis**, and it is also an audit signal in its own right: an unparser whose output
  structure is fixed by a template has a smaller output language than one that builds
  structure recursively from data, and is correspondingly easier to reason about.

## Specific

- `ls` and its directory-header syntax are one instance; the finding is about coreutils'
  output language, not about a class of programs.
- MARGOTUA, McHammerCoder and the unparse-tree inference machinery are the authors' tools.
- The precondition that inputs and outputs are textual is stated; nothing here is claimed
  for binary output formats.

## Audit actions

- **Add the output side to Step 1's inventory.** For each artifact the code produces that
  something downstream parses, name the output language and its defining artifact, exactly
  as for inputs. Most such languages will have none written down, which is finding #1 in
  the same form.
- **Find the unparser, or report that there is none.** One function producing the whole
  artifact from a validated type is the healthy shape. Delimiters written as literals at
  call sites, format strings interleaving syntax with data, and string concatenation
  building structure are the shotgun-unparser shape, and should be reported as a
  structural finding rather than as a list of unescaped sites.
- **Grep the writer for its keywords** — the literal delimiters, separators, terminators,
  quotes and markers it emits — and for each, check whether any input-derived value on the
  same path can contain those bytes. Newline into a line-oriented format, comma or quote
  into CSV, `:` and `\n` into header syntax, path separators into a path.
- **Test the round trip and compare structure, not bytes.** For an input the writer
  accepts, `parse(unparse(x))` should have the same tree shape as `x`. Failures are
  injection points and come with the input that triggers them.
- Where the code writes a language with a generator available, recommend generating the
  writer from the same grammar as the reader; `differentials.md` already requires this
  when both directions exist, and here it is the primary recommendation rather than a
  fallback.
- Do not accept escaping-by-replacement as the answer on the output side any more than on
  the input side.

## Rules

Rule 3 principally: the writer and every downstream reader must agree on the output
language, and a writer that emits syntax ad hoc has no stated language to agree about.
Rule 1 secondarily: an output language should be as weak as the job allows, and one whose
syntax is producible from data is stronger than intended. The material also gives Rule 2 a
mirror worth stating — output should be generated from a validated type in one pass, not
assembled incrementally from unvalidated pieces — but the deck does not put it that way.

## Limits

- Slides only, and the authors state plainly that this is **not a quantitative
  evaluation**. There are no counts, no rates, no corpus and no named case studies.
- The vulnerabilities found in the case studies are described as *implanted*. Nothing in
  the deck claims a real-world vulnerability was discovered by the method.
- "Very accurate UPTs" and "significantly improve fuzzing" are the authors' summaries with
  no measurement behind them.
- The method requires the unparser to be available for dynamic analysis and requires a
  parser for the output language to compare trees against. Where the downstream consumer's
  parser is not available, the oracle is not either.
- Template-based unparsers are out of scope by the authors' own account, and
  template-based output is common.
- The deck's `ls` reproduction is presented as commands and a printed number with no
  narration; the mechanism — a newline inside a name traversing a line-oriented output
  language — is what transfers, and the exact counts are not worth citing.
- Detection is stated to be incomplete in principle. Any recommendation built on this
  should be a testing recommendation, not an assurance claim.

## Existing coverage

- Nothing in `references/` uses the word *unparser*, and no file treats output production
  as a language-definition problem in its own right. Within this corpus,
  [[hermerschmidt-unparsers-2015]] is the substantive treatment and the note to build any
  reference-file prose from; this deck adds the detection side and the shotgun-unparser
  framing, and its evidence is much weaker. `sql-idioms.md` and `shell-idioms.md` are the
  two output languages the tree covers, and both are framed exactly this way — "not the
  language the parser is written in but the language it writes *into*" — which is the
  general frame this deck supplies and which currently has no home.
- `shotgun-parsers.md` names the escaping myths: input sanitization, escaping as string
  replacement, and filtering both ends. It has the Reddit comment-bomb round-trip escaping
  failure. All of that is the input side; the structural claim that scattered *emission*
  is the same defect as scattered *validation* is not stated.
- `format-design.md` has in-band signaling — whether payload bytes can produce a delimiter
  — as a format-design question, which is the keyword question seen from the format's side
  rather than the writer's.
- `differentials.md` has round-trip idempotence `parse(serialize(parse(x))) == parse(x)`
  and byte-level canonicality as differential tests, and the structural fix requiring
  reader and writer to be generated from one grammar. The round trip as an *injection*
  oracle with a tree comparison, and the failing case as a proof of concept, is not there.
- `SKILL.md` Step 5 tells the auditor to look for re-serialization as a second model of
  the format; that is the closest the skill comes, and it treats the writer as a
  differential risk rather than as a recognizer boundary of its own.
