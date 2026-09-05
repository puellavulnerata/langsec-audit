# cifuentes-secure-programming-language-2022

## What it is

Cristina Cifuentes and Gavin Bierman (Oracle Labs), LangSec / IEEE SPW 2022 keynote, slide
deck presenting their SNAPL 2019 paper of the same name. The argument: three vulnerability
categories — buffer errors, injections, and information leaks — account for roughly half
of the labelled exploited vulnerabilities in the NVD, all three are programming-language
issues, a secure language is one giving first-class support for preventing all three, and
no mainstream language does. The deck then surveys the abstractions that exist for each
category — managed memory and ownership/lifetimes for buffer errors, taint tracking and
built-in sanitisation for injections, policy annotations and policy-agnostic programming
for information leaks — placing each in a performance-overhead versus cognitive-load
space, and closes by arguing that security abstractions belong in language design because
most of the world's 18.5 million developers are not security experts.

## Claims and figures

- **NVD 2013–2017.** 5899 exploited vulnerabilities from buffer errors, 5851 from
  injection errors, 3106 from information leak; together 53% of labelled exploited
  vulnerabilities in NVD, based on NIST's top vulnerability categories.
- **NVD 2018–2019.** 5970 injection, 4651 buffer errors, 1980 information leak; 45% of
  labelled exploited vulnerabilities. Injection overtakes buffer errors between the two
  windows.
- **Age of the categories.** Buffer overflow used in the Morris worm, 1988; cross-site
  scripting exploits in the 1990s; SQL injection explained in the literature in 1998.
- **Mainstream languages, TIOBE as of January 2019.** Java, C, C++, Python, C#, PHP,
  JavaScript, Ruby. Of these, Java, C# and JavaScript prevent buffer errors; Ruby, JS 1.1
  (as a library) and PHP have something aimed at injections; none has first-class
  information-leak prevention. The deck's summary: "our mainstream languages are not
  secure languages."
- **Rust.** Ownership plus lifetimes and borrowing (shared borrow `&T` cannot mutate,
  mutable borrow `&mut T` cannot alias, at most one mutable reference to a resource), no
  garbage collection. Guarantees listed: no buffer overflows, no null pointer dereference,
  no double free, no use after free, no stale pointers, no data races, no arithmetic
  overflows, warnings for uninitialised memory and variables. `unsafe` must be opted into,
  for calling foreign code, calling unsafe code, and dereferencing a raw pointer; it is
  needed to interface with native C and to implement low-level libraries, and it can void
  the guarantees.
- **Perl taint mode, introduced in Perl 3, 1989.** Default-tainted sources: all
  command-line arguments, environment variables, locale information, results of some
  system calls (`readdir()`, `readlink()`), the variable of `shmread()`, messages returned
  by `msgrcv()`, the password, gcos and shell fields returned by the `getpwxxx()` calls,
  and all file inputs. Tainted data may not be used directly or indirectly in any command
  that invokes a sub-shell, nor in any command that modifies files, directories or
  processes — **except** arguments to `print` and `syswrite`, and symbolic methods and
  symbolic subreferences; and **hash keys are never tainted**.
- **Ruby.** Extends Perl's taint mode with four SAFE levels: 0, no safety; 1, disallows
  use of tainted data by potentially dangerous operations, and is the default on Unix when
  a Ruby script runs setuid; 2, prohibits loading program files from globally-writable
  locations; 3, all newly created objects are considered tainted. Programmatic taint and
  untaint methods exist; the deck's worked example untaints form data after a
  `%r{^[-+*/\d\seE.()]*$}` sanity check before `eval`.
- **The joint verdict on both taint modes.** Neither can track XSS, because taint is not
  tracked to `print` and `syswrite`; neither tracks indirect or implicit data flows; and
  neither is suitable to prevent today's cloud injections.
- **Jeeves and Jacqueline** (Jean Yang's 2015 thesis). Faceted values `<s | ns>(p)`,
  equivalent to `if (p) s else ns`, tracked by the language runtime; Jeeves extends Python
  with them and the Jacqueline web framework extends them into databases, where a faceted
  record is stored as two rows carrying a facet id and a policy so that faceted queries
  work through `WHERE` and `JOIN`. Policies are written outside the application code and
  enforced by the runtime, so application and database code need not be trusted. Reported
  results: 1.75x overhead on stress tests; at par for viewing profiles for a single user;
  faster for viewing profiles for a single paper in a conference management system,
  because policies resolve once; policy code 106 LOC centralised versus 130 LOC spread
  through the code; auditing policy code 200 LOC versus 575 LOC, a 65% reduction in the
  application-specific trusted code base. Status: academic prototype, evaluated on a
  conference management system, a health record manager and a course manager.
- **Other language-level work named.** Project Verona (Parkinson et al., Microsoft, 2019):
  data race freedom, concurrent owners, linear regions; memory outside a region is
  inaccessible, and inaccessible once the region is freed; compartmentalisation for legacy
  resources. Pony (Clebsch et al., Imperial, 2014): actors for concurrency, a
  data-race-free type system, reference capabilities attached to the path to an object.
- **Practical obstacles named.** Interoperability and FFI versus the properties each
  language provides, addressed in the literature by multi-lingual compilers and runtimes
  and by linking types; the complexity of modifying a VM, addressed by fully abstract
  compilation that preserves security properties.
- **Scale argument.** 18.5 million software developers worldwide (IDC, 2014): 11M
  professional, 7.5M hobbyist. "Security is not just for expert developers."

## Generalizes

Two specific Perl facts change what an auditor checks and are not in the corpus. Taint is
not enforced on `print` and `syswrite`, so a taint-mode program that emits tainted data
into a response body, a template, a header or a log is entirely unconstrained by taint
mode — which is why neither Perl nor Ruby taint has ever addressed XSS. And hash keys are
never tainted, so round-tripping a value through a hash key launders it as thoroughly as a
permissive untainting regex does, without anyone writing a regex.

The general form behind both is worth more than either: a language-level taint mechanism
has an accept-set of *sinks*, and everything outside that set is out of scope by design,
not by oversight. Ask which sinks a taint mechanism covers before treating "taint mode is
on" as a recognizer boundary. This is the same move the corpus already makes for
static-analysis sanitiser lists — the tool's sanitiser list is the tool's own accept-set —
applied one level down, to the language runtime.

Neither taint mode tracks implicit flows, so a tainted value that only selects a branch
which writes a constant arrives at the sink clean. That is the standing limit of every
data-flow-only mechanism, and it should be stated whenever one is offered as a boundary.

The performance-overhead versus cognitive-load frame is a usable way to state the honest
cost of any recommendation that changes a language or adds an enforcement mechanism, and
Jeeves supplies a worked pair of numbers on both axes: 1.75x worst-case overhead against a
65% reduction in the application-specific trusted code base. A recommendation that reports
only one of the two is advocacy.

The centralise-the-policy argument is the recognizer-boundary argument one level up. The
value of one place where the policy lives is the same value as one place where recognition
happens, and both are measured the same way — by how much code stops needing to be
trusted.

## Specific

The NVD proportions describe labelled entries in one database over two windows and are
properties of a corpus of reports, not of any codebase. The TIOBE ranking is January 2019.
Rust's, Verona's and Pony's feature lists are language facts. The Jeeves numbers are from
its own evaluation on three academic applications. The Ruby SAFE-level semantics are a
summary from a secondary source (a Programming Ruby extract) with no version attached.

## Audit actions

- In a Perl program running with `-T`, do not treat taint mode as a recognizer boundary
  until the sinks it does not cover have been checked. Trace tainted values to `print` and
  `syswrite` and to anything reached after passing through a hash key; both launder
  without an untainting regex anywhere in the code, so the untainting-regex audit
  (`perl-idioms.md`) is necessary and not sufficient.
- For any taint-based mechanism — language feature, runtime, or static analysis tool — ask
  for the source list and the sink list, and ask whether implicit flows are tracked. Put
  the answer in the report: an untracked sink is a hole in the boundary, not a gap in the
  tool's coverage, and it is a structural finding.
- When recommending a language, runtime or enforcement change, state both axes: what it
  costs at runtime and how much code it removes from the trusted base. Jeeves supplies the
  shape of a defensible pair of numbers.
- Where a Rust component is offered as evidence of memory safety, ask what is inside
  `unsafe` and what crosses the FFI, since the guarantees are voided at both
  (`rust-idioms.md`).

## Rules

None of the three directly. The material is about language design rather than about
recognising an input language: injection is treated as a defect category, not analysed as
a composition failure between a host language and an embedded one.

Rule 2 obliquely, through the taint sink list: where the mechanism enforces is where the
boundary actually is, and the exempt sinks are where processing happens on unrecognised
data.

## Limits

- Slides, and a re-presentation of a 2019 SNAPL position paper at a 2022 venue. Every
  language-support claim is a January 2019 snapshot and the deck says so in its own
  footers.
- The NVD figures count labelled entries in one database, described as "exploited
  vulnerabilities" without the deck defining exploited, and cover only NIST's top
  vulnerability categories — the deck's own asterisk. They are not incidence in any
  deployed population and support no claim about any codebase's risk.
- The Perl and Ruby taint descriptions are summarised from a secondary source and are not
  versioned; the deck does not say which Perl or Ruby releases the described behaviour
  holds for, so the `print`/`syswrite` exemption and the untainted-hash-keys rule need
  confirmation against the documentation for the release under audit before either goes in
  a report as fact.
- Jeeves is stated as an academic prototype; the 1.75x and 65% figures come from its own
  evaluation on three applications and nothing says how they scale.
- No language is claimed to prevent all three categories. The conclusion is that none
  does.
- Nothing in the deck concerns parsing, input languages, grammars, recognition, or
  composition. The one worked example of an injection is `eval` on CGI form data.

## Existing coverage

- `perl-idioms.md` "Taint mode, and how it gets laundered" already covers `-T`, treats the
  untainting regex as the recognizer that inherits every property of one, and makes the
  absence of taint mode a structural finding for a program that shells out. It names the
  blocked sinks as `open`, `system`, `exec`, backticks and `eval`. It does not mention the
  `print`/`syswrite` exemption or that hash keys are never tainted — the two things in
  this deck that change an audit action.
- `shotgun-parsers.md` "A quantitative handle: tainted path length" and its source note on
  a taint tool's sanitiser list being the tool's own accept-set already carry the general
  "ask for the sink list" argument for static analysis tools.
- `rust-idioms.md` covers `unsafe` on the input path and requires an explicit note per
  block; `sql-idioms.md` covers parameterised queries and emulated prepares.
- There is no `ruby-idioms.md`, and Ruby is not in SKILL.md Step 7's language list, so the
  SAFE-level material has nowhere to land.
- Nothing in the tree covers information-flow policy languages, faceted values, or
  language choice as a recommendation, and nothing should on this evidence.

**Verdict: does not clear the bar, with one exception.** The `print`/`syswrite` exemption
and untainted hash keys belong in `perl-idioms.md` as two more laundering paths beside the
untainting regex, subject to confirming them against the Perl documentation. The NVD
counts, the language survey, the abstraction-space framing and the Jeeves numbers change
no audit action and should be cited nowhere.
