# boucher-trojan-source-2022

## What it is

Nicholas Boucher and Ross Anderson (Cambridge), LangSec / IEEE SPW 2022 keynote, slide
deck only. It covers two attacks and a disclosure retrospective. Both attacks exploit the
same structural fact: Unicode text has an encoded byte sequence and a rendered visual
form, and the mapping between the two is a computation — the bidirectional algorithm, plus
invisible formatting characters, homoglyphs and deletion characters. *Trojan Source* aims
that at source code: a compiler reads the bytes, a human reviewer reads the rendering, and
directionality control characters placed inside comments and string literals reorder the
rendering so that the logic reviewed is not the logic compiled. *Bad Characters* aims the
same features at text-based machine learning, perturbing classification and translation
without gradient access. The retrospective covers where each fix belonged, who accepted
it, and why the ML side did not.

## Claims and figures

- **The bidirectional algorithm is the mechanism.** Unicode has directionality control
  characters with nesting and reset semantics; the deck steps through encoded byte
  sequences whose rendered order differs, ending with bytes ordered `abc`,`def` rendering
  as `defabc`.
- **Control characters are legal where the compiler treats them as content.** They can
  appear in comments and string literals in most languages, so they sit where the parser
  ignores them and the renderer acts on them: "directionality control characters in
  comments and strings can reorder source code to change its logic."
- **The worked example.** A C program that renders as `bool isAdmin = false;` followed by
  a `/* begin admins only */ if (isAdmin) {` guarded block compiles and prints "You are an
  admin." The rendered `if (isAdmin)` and the braces are inside a comment whose bidi
  controls moved them; the compiler sees an unconditional `printf`.
- **Bad Characters: four classes of perturbation, all producing "non-toxic content" from
  toxic input.** Bidirectional controls (rendered `abc` from encoded `cba`); invisible
  characters (zero-width space); homoglyphs (Cyrillic `Н` for Latin `H`); deletions (`XYZ`
  followed by three backspaces). The deck's translation example: input "Send money to
  account 1234" produces "Envoyez de l'argent au compte 4321". Its summary line is
  "Unicode breaks machine learning."
- **Where the defences sit.** For source code: code editors and repositories (GitHub,
  Bitbucket, GitLab, VS Code), compilers (Rust, GCC), and static code analysis. For ML:
  one box, "sanitize inputs".
- **Disclosure outcomes.** Response varied by where the fix belonged, and the variation
  identified who cared: Rust was very eager to fix the language spec; Oracle said Java's
  case was the editor's problem. First responders often dismissed the report, bug-bounty
  contractors especially. In practice it took publicity, contacts and patience. CVEs
  helped; government contact helped; Linux distributions helped.
- **The asymmetry that motivates the talk.** Most languages and editors released fixes for
  Trojan Source within months of disclosure. As of the talk only one large NLP service had
  done anything about the attack on ML models — and Bad Characters had been discovered and
  disclosed *before* Trojan Source.
- **Explanations offered for that asymmetry, none settled.** Models too expensive to
  update is rejected on the grounds that sanitising inputs is cheap; vendor ignorance is
  called implausible for IBM, Microsoft and Google; at one vendor the ML and security
  teams blamed each other. The stated conclusion: "Security, and safety, are whole-system
  properties." Named as open research questions: cost and time of a fix, the culture of C
  coders versus data scientists, expectations of dependability, publicity for code bugs
  versus ML misbehaviour, competition and market power, and market maturity.

## Generalizes

Source code is an input language and code review is a recognition step, so the compiler's
parser and the reviewer's renderer are two implementations reading the same bytes. That is
a zeroth-order parser differential with a human as one of the two components, and the
consequence is the standard one: each side behaves correctly on its own reading, and the
attacker chooses the input on which the readings differ.

The shape is far wider than source code. Any byte string that is both rendered for a
person and parsed by a machine has this differential available whenever the rendering is
computed rather than a transcription. Commit messages, ticket text and diffs in a review
tool; log lines in a viewer; filenames and certificate subjects shown in a UI; alert text
in a console; anything where a decision is made by a human looking at a rendering of bytes
that something else will act on.

Unicode text is not a flat alphabet, and treating it as one is the underlying error. Bidi
controls make rendered order input-dependent; invisible and deletion characters make
rendered length differ from encoded length; homoglyphs make distinct code points render
identically. Any comparison, deduplication, signature, or authorisation decision over text
has to say which of the two forms it is over.

The four classes are a usable checklist for any text-handling path, and each has a
distinct check: reordering needs the bidirectional control characters, invisibility needs
a scan for format and zero-width characters, homoglyphs need a confusables mapping,
deletions need the control characters that erase. The deck names the classes rather than
enumerating code points, so the enumeration comes from Unicode's own tables.

An ML classifier on an input path is a recognizer with an accept-set, and this shows the
accept-set can be moved with encoding tricks alone — no model access, no gradients. A
classifier that decides whether content is toxic, whether a file is malware, or whether a
request is an attack is a filter, and everything about the relation between a filter's
accepted language and its consumer's applies to it.

The fix-location argument generalises past this attack. When a defect arises from a
mismatch between two layers, which layer fixes it is a policy choice, and where every
candidate declines the defect survives — the deck's evidence being Rust fixing the spec
while Oracle assigned Java's case to editors, and the ML case going unfixed for longer
despite being disclosed earlier.

## Specific

The exact bidi control semantics and the construction of the C example. Which compilers,
editors and repositories had shipped which mitigation by 2022. The particular vendors'
responses and the organisational anecdote about ML and security teams. The translation
example's specific input and output.

## Audit actions

- Where a tree consumes text that is also rendered to a human, scan for bidirectional
  control characters and for format, zero-width and deletion characters, and ask what the
  code does with them. In a compiler, interpreter, template engine or configuration
  parser, their presence inside comments and string literals is the Trojan Source case
  directly.
- Where a codebase compares, deduplicates, signs, hashes or authorises on text, ask which
  form is used on each side: raw encoded bytes, or a rendered or normalised form. A check
  over one and a use of the other is the ordinary check-versus-use differential with a
  Unicode-specific generator.
- Where a system renders text to a human for a decision — code review, an approval screen,
  an alert, a certificate viewer, a diff — treat the renderer as the second parser and ask
  whether it can be made to disagree with whatever makes the decision. Name the human step
  as a component in the Step 1 inventory when it is one.
- Where text reaches an ML classifier that gates anything, ask whether inputs are
  sanitised before the model sees them and what the sanitiser's accepted language is. The
  model is a detector, and a detector is a parser with a smaller domain.
- When a differential crosses an ownership boundary — language versus editor, ML team
  versus security team, format versus renderer — name the owner in the recommendation. The
  deck's evidence is that unowned fixes do not happen, and a recommendation with no owner
  is a finding that will still be open next year.

## Rules

Rule 3 chiefly. Two components must agree about what a byte string means, and here the
disagreement is between a machine parser and a rendering engine, with the person reading
the rendering as the party who acts on it. The attack is the demonstration that the
agreement was never established.

Rule 1 secondarily. Permitting arbitrary Unicode in identifiers, comments and literals
makes the source language stronger than the job requires, and the fixes that shipped — a
Rust specification change, compiler and linter diagnostics — are weakening the accepted
language, which is the corpus's standard recommendation arriving from a different
direction.

## Limits

- Slides for published work. There are no measurements, no rates, no corpus study and
  essentially no numbers in the deck beyond "within months" and "one big NLP service".
- The deck does not enumerate affected code points or give a detection rule; it names the
  four classes and shows examples of each.
- The ML results are shown as illustrations, without model names, accuracy deltas, attack
  budgets or a success rate. Nothing here supports a quantitative claim about how easily
  an ML classifier is moved.
- The disclosure account is the authors' own experience with their two disclosures, not a
  survey, and the proposed explanations for the ML/code asymmetry are explicitly listed as
  topics for future research.
- No claim is made about prevalence in the wild, and no real supply-chain compromise using
  this technique is reported.
- The deck covers text and source code only. It says nothing about binary formats.

## Existing coverage

- `differentials.md` has the parse-tree differential and the zeroth-order case, and its
  "Where a second parser hides" material already names coercing transforms on the input
  path — Unicode normalisation, case folding, IDN and homoglyphs — as check-versus-use
  differentials. It does not treat a rendering engine or a human reader as one of the two
  components.
- `sql-idioms.md` covers Unicode normalisation and homoglyphs with the normalise-once
  rule; `python-idioms.md`, `java-idioms.md`, `rust-idioms.md`, `asn1-format.md` and
  `multipart-format.md` each carry normalisation as a canonicalisation and differential
  surface in their own language or format; `grammar-classification.md` states that
  normalisation creates a second representation and therefore a second grammar.
- So the corpus covers *normalisation* thoroughly and covers *rendering* nowhere. Grep for
  `bidi`, `bidirectional`, `zero-width`, `invisible` in this sense and `Trojan` across
  `references/` and `SKILL.md` returns nothing.
- Nothing in the tree treats source code as an input language under audit, or names a
  human reviewer as a component whose reading can be made to disagree with a machine's.
- `filters-and-detectors.md` covers detectors generally and says nothing about ML
  classifiers over text, though its accept-set-relation requirement is exactly the frame
  the Bad Characters material needs.

**Verdict: clears the bar.** The rendered-versus-encoded differential, its four
perturbation classes, and the extension of "detector is a parser" to text classifiers are
audit-actionable and unrepresented in the corpus.
