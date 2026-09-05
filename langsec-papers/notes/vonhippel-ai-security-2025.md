# vonhippel-ai-security-2025

## What it is

Von Hippel and Miyazono's research report is a position paper arguing that the security of
LLM-based systems reduces to two langsec problems, because two features dominate how LLMs
are actually deployed: **structured outputs**, where the model is asked to emit JSON, XML
or a DSL payload conforming to a schema that the application then deserializes, and **tool
use**, where the model emits a textual command that causes the server to run a database
query, execute code, send mail or drive a browser. Both put a parser or an interpreter
behind a component that produces text under partial attacker influence. The paper
characterizes the two features (Section II), reports a five-person anonymous survey of Y
Combinator startup founders plus some second-hand anecdotes about industry practice
(Section III), surveys the one prior langsec-perspective work on LLMs (Section IV), and
proposes four research directions — type contracts, formal verification and
self-certification, sandboxing, and safe sublanguages (Section V and the deck). There is
no experiment, no vulnerability discovered, and no measurement of any parser.

## Claims and figures

- **Deployment prevalence (Section II).** Maitai, a service that hosts, fine-tunes, routes
  and corrects LLMs, analysed its customer traffic at the authors' request: approximately
  **21.2% of requests involve structured outputs and 32.7% involve tool calls, with
  minimal overlap between the two.**
- **Where the parser sits (Section II-A).** Structured-output parsers "are typically
  developed incrementally and in response to organic developer demand, without particular
  attention to how new features impact the language-theoretic complexity of the parser or
  its security", and structured output parsing "is conventionally done in the same place
  as the primary application logic, without any special sandboxing or isolation." The
  stated challenge is a parser that can assume nothing about the text it is fed *and* must
  produce an error message good enough to re-prompt the model with.
- **Where the tool runs (Section II-B).** The tool executes on the server hosting the rest
  of the application logic; "the tool use capabilities of the popular LLM APIs are not
  built with any kind of default isolation, nor does the corresponding documentation
  suggest it." The safety properties the authors want enforced are given as examples: "the
  `database_query` never deletes data from the database", "the `get_weather` tool invokes
  no more than 100 queries per second."
- **Table I (Section II-B), explicitly labelled theoretical:** database query → SQL
  injection; code sandbox → sandbox escape to remote code execution; email → phishing
  campaigns; web use → DDoS through excessive agent use.
- **Two named real attacks (Section V), both cited rather than reproduced.** Karliner's
  *Rules File Backdoor* uses hidden Unicode characters in Model Context Protocol
  configuration files to make coding agents generate malicious code — the authors classify
  it as the classic case where the human's interpretation of a language differs from the
  machine's, citing the Seven Turrets of Babel. Pedro et al.'s *Prompt-to-SQL* uses prompt
  injection to achieve SQL injection against an LLM application with database tool use,
  because "the tool-use invocation simply executes the raw SQL output by the AI system,
  rather than forcing it to conform to some specific, safe, predefined sublanguage first."
- **Structured-output frameworks do not guarantee the structure (Section V).** OpenAI's
  JSON mode is named as one that does not. The failure modes of the usual
  try/catch-`JSON.parse`-and-coerce pattern are enumerated: the catch branch, an undefined
  object, or "an object matching the schema but with undefined values (e.g. `"name":
  undefined`)". BAML is cited as the counter-example with a strict Rust type system and
  dependent types in progress; Willard and Louf's constrained generation, in which the LLM
  drives a pushdown automaton so it can only produce words in the language, is cited as
  the same problem attacked from the generation side. The authors suggest extending type
  contracts to arbitrary predicates (ACL2's `:output-contracts`) and "up the Chomsky
  hierarchy."
- **Survey (Section III, Table II, n=5 YC-backed founders, administered over Bookface):**
  5/5 use an AI-enabled IDE; 4/5 employ human code review; 2/5 use AI code review tools;
  1/5 uses AI testing tools; 0/5 allow autonomous production changes; 4/5 use structured
  outputs or DSLs; 1/5 developed a custom parser; 1/5 allows AI resource allocation; 3/5
  believe AI limitations persist by 2030; 4/5 express security concerns. The authors call
  the sample "very small and… anecdotal at best."
- **Two second-hand anecdotes (Section III).** A founder outside the survey described an
  automated system in which LLMs modify code in response to runtime exceptions, with
  changes merged automatically into production on a successful test against whatever input
  caused the exception. Conversations with the CEO of a major AI laboratory suggested some
  organizations are reducing hiring on the belief that agents can fully automate most
  software engineering.
- **Prior work (Section IV).** The only prior work the authors know of analysing LLMs from
  a langsec perspective is Lintilhac, Ackerman and Cybenko's TEAIS, which studied neither
  tool use nor structured outputs. They also note a GitHub project named LangSec, a
  policy-based safety system for text-to-SQL, whose authors they believe are unaware of
  the field and whose name they take to be coincidental.
- **Cross-field constraints (deck).** The deck gives the constraint examples the paper
  does not: the `imports` list should include every package used in the `code` entry; each
  `<a href="…">` in the `html` block should point to a key in the `urls` list with
  corresponding metadata; the payload should parse into a specialized DSL controlling a
  robot arm.
- **The four asks (deck).** Verified parsers solving common structured-output needs;
  sandboxing-by-default for custom parsers; a policy language plus enforcement for tool
  use; safe sublanguages for common use-cases, SQL named.

## Generalizes

- **An LLM in the data path is an attacker-influenced byte source, and everything
  downstream of it parses untrusted input.** This is the transferable claim. Whenever any
  part of a prompt derives from untrusted text — a user message, a retrieved document, a
  file in the repository, a configuration file, a web page an agent fetched — the model's
  output is downstream of that text and inherits its trust level. A codebase that contains
  no parser of its own but calls `JSON.parse` on a model response is doing input handling.
- **The model is a stage with no failure mode.** It always produces output; there is no
  reject. Step 1 already tells the auditor to mark which stages can fail and which cannot,
  and to note that a stage with no failure mode "hands the next layer objects no sender
  ever sent." An LLM is the purest instance of that shape, and the same reasoning applies
  to any repair, transcoding, or best-effort normalization stage.
- **A tool-call argument is a value that arrived through a component nobody audited, and
  the code that uses it is a sink like any other.** Where the argument becomes SQL, a
  shell word, a path, a URL or code, the finding is the ordinary injection finding; the
  novelty is only the route by which the attacker's bytes reached the sink. Conversely, a
  tool whose implementation executes model-emitted SQL or code verbatim is not a sink with
  an injection bug — it is an interpreter for whatever language the model can be made to
  emit.
- **Parse-then-coerce is the no-validated-type failure in its LLM spelling.** An object
  that matches the schema's *shape* while carrying `undefined` members passes every
  structural check and fails at the first consumer that assumed a value. The general
  statement — the boundary must produce a type that can only hold valid data, not a shape
  assertion over a decoder's output — is already the corpus's, and this supplies the
  current spelling.
- **Cross-field constraints in a schema are context-sensitive and no per-field validator
  decides them.** "Every package used in `code` appears in `imports`" is exactly the
  informal test the skill applies first: an element cannot be validated on its own, so
  element-local checks are incomplete by construction. Schema languages of the JSON Schema
  family cannot express these, so the check either exists somewhere in the processing code
  or does not exist.
- **Constraining generation is not recognition.** An automaton driving the decoder
  constrains what the model can emit; it does not constrain what arrives at the parser,
  because a network, a proxy, a cache, a retry path or a different model version sits
  between them. Generation-side enforcement and receive-side recognition are two
  components that must agree about the language, which is Rule 3, and the receiving parser
  must still exist.
- **"We prompted it to return only JSON" is the authentication-is-not-recognition
  finding.** Trust based on where the bytes came from — our own model, our own vendor, our
  own prompt — rather than on recognition.
- **An error path that re-prompts the model with the input that failed is a loop the
  attacker can drive**, and it is stated here as a design requirement rather than noticed
  as a risk. Any repair-and-retry loop needs a step bound and a bound on what the retry
  may spend.

## Specific

- The 21.2% / 32.7% split is one routing vendor's customer traffic at one point in early
  2025, with no denominator, date range, or definition of "request" published.
- The n=5 survey and both anecdotes are about a specific population — venture-backed San
  Francisco startups reachable through Y Combinator's private network — at one moment.
- The named frameworks and their properties as of early 2025 — OpenAI JSON mode not
  guaranteeing schema conformance, BAML's Rust type system, jsonformer, LangChain,
  Outlines, structured-logprobs — are a snapshot that will not age well.
- The claim that the popular LLM tool-use APIs ship without default isolation, and that
  their documentation does not suggest any, is an observation about specific vendors'
  products and docs at the time of writing.
- The Rules File Backdoor is specific to Model Context Protocol configuration files and
  the agents that read them.
- The LogoFAIL scenario — a prompt-injected boot-image description exploiting a UEFI image
  parser — is a constructed hypothetical, not an observed attack.

## Audit actions

- **In Step 1, list the model as an attacker-controlled input source** whenever any prompt
  component derives from untrusted text, and follow its output to every place it is
  parsed, deserialized, matched, or dispatched on. Name the entry point the same way you
  would name the first function to touch bytes off a socket.
- **Find where model output is turned into a typed object and check what guarantees the
  step actually makes.** Grep for a parse call wrapped in a try/catch whose result is then
  cast or spread; ask whether the object is validated against the schema after parsing or
  only shape-checked, and what a missing or `undefined` member does at the first consumer.
- **Ask whether the output schema carries relationships between fields**, and if it does,
  find where those are checked. If the answer is the schema library, the answer is wrong.
- **Enumerate the tools, and for each name the sink language and whether the argument is
  used as a value or as syntax.** A tool that runs a model-emitted query, command, path or
  program is the finding; a tool that binds model-supplied values into a fixed statement
  shape is an ordinary parameterization question and is audited with `sql-idioms.md` or
  `shell-idioms.md`.
- **Ask what isolation the tool executor has** — process, filesystem, network,
  credentials, data scope, per-call and per-session quantity bounds — and record "none" as
  the observed default rather than assuming a platform default exists.
- **Check the failure path.** If a parse failure re-prompts the model, ask what bounds the
  number of retries and what the retried request may spend.
- **Where the model output is trusted because of its source rather than because it was
  recognized, report that as a Rule 2 finding** with the ordinary wording.

## Rules

Rule 2 principally, in the scoping sense: a component that cannot fail sits between the
attacker's text and the application's parser or interpreter, and in the tool-use case the
action happens before anything has recognized what the model emitted. Rule 1 is what the
paper's recommendations are about — safe sublanguages, constrained generation, verified
parsers for the common cases — all of which weaken the language the model is permitted to
emit rather than hardening the consumer of a strong one; the authors' own summary of
Prompt-to-SQL is that the tool executed raw SQL instead of "forcing it to conform to some
specific, safe, predefined sublanguage first." Rule 3 appears twice: between the
generation-side constraint and the receive-side parser, and between a structured-output
framework's type system and whatever eventually consumes the object.

## Limits

- **A position paper.** No experiment, no implementation, no vulnerability found, no
  measurement of any parser or framework. The tool-use exploit table is labelled
  theoretical by the authors. Nothing here supports a claim that structured-output parsers
  are in fact buggy at any particular rate; the assertion that they are ad hoc is an
  observation, not a survey.
- **n=5, self-selected, one accelerator, administered by an author with platform access.**
  The authors say the results should be "viewed as anecdotal at best." No percentage in
  Table II supports an inference about industry practice; a single respondent is 20%.
- **The prevalence figures come from one vendor with no methodology given.** 21.2% and
  32.7% are Maitai's customer traffic; there is no sample description, no time window, and
  no statement of what counts as a request. They are the only quantitative claim in the
  paper and should be attributed to Maitai wherever used, not stated as an industry rate.
- **Both named attacks are secondary citations.** The Rules File Backdoor and
  Prompt-to-SQL are described from other people's work and neither is reproduced, extended
  or measured here.
- **No defence is evaluated.** BAML, constrained decoding, sandboxing and self-certifying
  proofs are pointed at as directions. The authors say explicitly that whether AI systems
  can consistently prove nontrivial theorems about software "remains an open question."
- **The prior-work survey is stated as best-effort** — "the only prior work we are aware
  of" — and by the paper's own account the field it is calling to action barely exists
  yet, so absence of prior work is not evidence that the problems are unaddressed
  elsewhere under other names.
- **Nothing here is about model behaviour.** The paper does not measure how often models
  can be induced to emit malformed structured output, which is what would turn the
  argument into a rate. The authors flag exactly that as low-hanging follow-on work.

## Existing coverage

- **Nothing in `langsec-audit/references/` mentions LLMs, AI, prompt injection, structured
  outputs, tool use, or agents.** Grepping the tree for those terms returns only
  `session-languages.md`'s reference to the L\* algorithm and `grammar-inference.md`'s
  PAC-learning discussion, both unrelated. The corpus has several LLM papers indexed
  (`anantharaman-zero-shot-ddl-2025`, `zheng-parval-2025`, `lintilhac-teais-2024`,
  `ramananandro-legacy-to-verified-2025`, `vanegue-autospecification-2026`), all of which
  use LLMs as a tool for parser work rather than treating LLM output as an input language.
- Every mechanism this paper needs is already in the tree, which is the point: `SKILL.md`
  Step 1 has "a stage with no failure mode is not a recognizer, and it hands the next
  layer objects no sender ever sent"; Step 7 has "no validated type — … a `dict` straight
  out of a JSON decoder"; `format-design.md` has "Authentication is not recognition" and
  "Recognize a subset you define"; `context-sensitivity.md` has the each-element-alone
  test that cross-field schema constraints fail; `sql-idioms.md` and `shell-idioms.md` are
  the sinks a tool call reaches; `json-format.md` covers the receiving parser's own
  defaults; `parser-combinators.md` covers the generated-recognizer recommendation.
- The gap this paper fills is therefore routing, not machinery: the skill has no statement
  that a model's output is an attacker-influenced byte stream and that a tool-call
  argument list is a message in a language, and nothing in `SKILL.md`'s scoping paragraph
  or in the frontmatter description would cause the skill to fire on a codebase whose only
  parser is `JSON.parse(completion)`.
