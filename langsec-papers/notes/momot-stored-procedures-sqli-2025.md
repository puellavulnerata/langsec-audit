# momot-stored-procedures-sqli-2025

## What it is

Momot's work-in-progress paper argues that every existing defence against SQL injection
addresses how an attacker gets arbitrary queries to the database and none of them address
what happens once one does, because the web application holds a database credential whose
privilege is a superset of any user's. His proposal removes that credential's privilege
rather than trying to keep attackers away from it: define the application's whole data API
as PostgreSQL functions and stored procedures declared `SECURITY DEFINER`, grant the
application role nothing but EXECUTE on those, and pass the user's JWT as a parameter to
each one so the database verifies the token and evaluates the authorization rule itself.
The application becomes a marshalling and presentation layer whose compromise buys the
attacker only what its user was already allowed to do. The paper is a design argument with
a worked pl/pgsql listing (Section V), a comparison against six alternative controls
(Section VI), and a security analysis naming what the architecture does and does not cover
(Section VII). There is no implementation, no benchmark and no measurement.

## Claims and figures

- **The privilege the injection buys is the actual finding.** SQL injection is framed
  throughout as a confused-deputy attack (Section I): the application is confused into
  spending its privileged database access on the attacker's behalf, and "the operations
  that can be performed against data with access to the database connection has been a
  superset of those operations which can be performed via the application" (Section II).
  Exploitation "elevates privilege from the application user context into the application
  context" (Abstract).
- **Prevalence (Section I-C).** 2,503 CVE records issued in 2024 mentioned SQL injection;
  injection was in the OWASP Top 10 as at its 2021 publication; Momot notes that CWE-89's
  title — "improper neutralization of special elements" — records the historical focus on
  escaping, and that SaaS instances never reach the CVE count at all.
- **`SECURITY DEFINER` is the pivotal primitive (Section III)**, described as the SUID
  analogue: the privileged role's permissions are usable by an unprivileged caller only in
  a structured way. The specific property that makes it work is that *function parameters
  are still evaluated with the invoker's permissions*, so a caller who passes a subquery
  as a parameter — SQL generally permits subqueries to substitute for values — gets it
  refused. Momot contrasts this with the alternative of granting the caller full
  permissions and filtering their queries down to data-API calls, which "may not succeed
  at enumerating all possible ways an arbitrary query could still be made."
- **Data-tier authentication (Section IV-C).** Per-user database roles are rejected
  (Section IV-A: roles live outside the relations, databases with millions of roles are
  unusual and poorly supported, and mediating the connection becomes awkward); binding the
  user's session to the connection is rejected (Section IV-B: it needs a
  connection-identifier relation consulted on nearly every operation, and it breaks
  connection pooling). What is left is passing the token to every procedure. Momot cites
  pure-SQL JWT verification implementations for both PostgreSQL (`pgjwt`) and Oracle
  PL/SQL (`jwt_ninja`). Scoping authorization to a single request means no other user can
  inject data into an authenticated channel, and connections stay poolable.
- **Four verification objectives, three of them mechanical (Section V-A).** Because
  standard SQL offers no type system that can express the layering, Momot recommends a
  Hungarian-notation-style prefix — `API` for exposed data-API functions, `Auth` for the
  authorization layer — so a static check can establish that (1) the application user may
  call only `API*`; (2) every `API*` function begins with one or more `Auth*` calls, or an
  annotation that no authorization applies; (3) all authorization happens at the beginning
  and no authorization decision is made after non-authorization logic starts, "this
  prevents shotgun parsing, making the next step much more tractable." He states these
  three "are regular in complexity and have no runtime components" and are therefore
  deterministically checkable by static analysis. (4) that the rules embody the intent of
  the security model is not mechanically verifiable, but linear manual review suffices
  because each rule reduces to "callers may perform this operation given these
  authorizations, with parameters such that…".
- **Two analyses suffice for a database built this way (Section VII):** that every
  function performs the intended operations and is predicated on authentication where
  required, and — *only for those functions containing an execute primitive*, meaning the
  pl/pgsql `EXECUTE` keyword or any DDL statement — that the reachable operations are
  within intent. To keep the second tractable the allowed execution "should be as
  computationally simple as possible… and in no case should it be more complex than
  deterministic context-free", ideally simple enough for inductive logic or exhaustive
  enumeration.
- **Composition of API functions is not a threat (Section VII).** A user chaining data-API
  functions, or querying the result of a table-valued function, makes the database compute
  more but reaches only operations that were already performable client-side.
- **JWT-borne SQLi is neutralized (Section VII).** Valid tokens issued with SQL payloads
  in a claim are a known JWT attack surface; here the token is a data string in transit
  that the database parses as JSON, so the code-data boundary holds.
- **The six alternatives and why each falls short (Section VI):**
  - *Application firewalls (VI-A).* A WAF is a validating parser, and works as a
    validation layer "if, and only if, its definitions represent a correct and restrictive
    parser for the application's valid input grammar." Real ones are unrelated to the
    application's input semantics and computation model, so both false positives and false
    negatives follow from "a fundamental differential between the firewall's definition of
    malicious input and what input might be malicious in the context of the application at
    hand." ML WAFs magnify the problem: no work in that vein takes application
    specifications or code as input.
  - *Delegated authorization microservices (VI-B).* These encapsulate policy evaluation
    but offer no structural protection: whichever component holds the data connection
    still has at least the union of all operations required by all its callers, so an
    injection that produces a positive authorization decision still succeeds.
  - *Row-level security (VI-C).* PostgreSQL's `CREATE POLICY` is a query-modification
    approach that assumes every application user has a unique database identity and that
    every rule can be expressed as a where-condition or check constraint. Momot's
    encapsulation example is an update-timestamp column, which no security mechanism can
    enforce — it needs a trigger — and which gets worse as soon as some user may override
    it. A policy-modified query "may appear superficially to be a self-contained query,
    but will return different results based on outside factors unrelated to the selection
    parameters in the query"; citing Wang et al. (VLDB 2007), he says this annuls the
    soundness of the DBMS.
  - *Input sanitization (VI-D).* Filtering control characters fails because SQL is
    human-readable and those characters legitimately appear in data, so escaping follows;
    escaping is bypassed by double escaping or by splitting a multi-character control
    token such as `--` with characters the filter will remove. Momot notes it is common to
    hunt bypasses by fuzzing precisely because proving nothing in the string executes is
    hard, and that the technique violates encapsulation by exposing SQL grammar to the
    application — the reason a field forbids "special characters".
  - *Parameterized queries (VI-E).* Effective against injection but leave the application
    holding both the credential and the authorization duty. Three attacker classes
    survive: one with remote code execution on the application server, even confined to
    its own worker; one who can disclose configuration including the database password and
    reach the database by any channel; one who can modify the application. Dynamic
    construction also persists where it is genuinely needed — user-chosen table names and
    where-clauses, which would otherwise be a combinatorial explosion of statements — and
    a stored procedure containing `EXECUTE` is injectable like anything else.
  - *Identifier masking (VI-F).* SQLrand (Boyd and Keromytis, 2004) appends a random
    string to every SQL identifier and strips it in a validating proxy. It does not
    protect against payloads that name no identifiers; the string is configured in the
    application, so a local file disclosure discloses it; unlimited guessing attempts make
    it valid until reconfiguration. Worse, the proxy is a second SQL parser: "parser
    differentials between the validating proxy and the DBMS are probable unless the same
    parser can be used in both cases… it is therefore not out of the question that there
    could be SQL injection in the validating proxy."
  - *Control-flow analysis (VI-G).* AMNESIA and WASP check whether a query could have been
    constructed by the application. Two problems: not all injection produces queries the
    application would not make — an attacker may want queries they are not *allowed* to
    make, or the same queries out of order or with invalid parameters — so a working model
    would have to include the likely Turing-complete application code plus the data plus
    the authorization logic, and could end up more complex than the application it guards;
    and it only applies where the target is amenable to the static analyzer. Momot's own
    inference closes the section: "If it is possible to build a model of all queries
    generated by an application, it follows that it should be possible to incorporate
    these queries into the schema of the database and dispense with the complexity of the
    checker."
- **The PostgreSQL escalation surface the architecture depends on (Section VII-A),** given
  non-exhaustively: `search_path` rebinding, where a user permitted to define schema
  objects in an earlier schema can rebind operators or functions that a more privileged
  caller invokes; `CREATE EXTENSION`, given that several routes including the large-object
  API can write arbitrary bytes to the server's disk; `pg_execute_server_program`; and
  `COPY`, both for server-side file read and write and for `COPY TO STDOUT`, which yields
  response injection if the application trusts the standard output of the process handling
  the connection. The conclusion is that the data-API user should be permitted no
  operation except calling the data API, which PostgreSQL's default-deny permission model
  supports.
- **The retrofit condition (Section VIII).** An existing application can be converted if
  the non-data components of the queries it makes are a finite enumerable set — which
  Momot argues (citing Poll) they arguably should be anyway — and if its authorization
  rules can be evaluated by the database.

## Generalizes

- **Injection is a privilege question as well as a grammar question, and the two have
  different fixes.** Parameterization closes the grammar half; the credential's privilege
  is untouched. The measurable quantity is the difference between what the shared
  credential may do and what any single user is authorized to do, and it is a finding on
  its own, before any injection has been found. This holds for every backend a service
  reaches with one shared credential — object store, message bus, internal API, directory
  service — not only for SQL.
- **Rule 2 has an authorization form, and it has the same failure mode.** Momot's
  verification objective 3 — authorization decisions complete before any non-authorization
  logic begins, and none after — is the recognizer-boundary test transposed, and he names
  the failure as shotgun parsing himself. Authorization scattered through business logic
  is the same finding as validation scattered through processing, and the same report
  wording applies: there is no authorization boundary, rather than a list of checks
  missing at each site.
- **Where the host language cannot express a trust boundary in its type system, a naming
  convention makes the boundary mechanically checkable, and that check is cheap.** The
  general form is: pick a lexical marker for each layer, then assert reachability and
  ordering properties over the markers. The properties worth asserting are regular, so the
  checker is a grep-grade tool rather than a program analysis, and it survives maintenance
  in a way review comments do not. This is worth recommending in any codebase where a
  security-relevant layering exists only as a convention.
- **A defence that decides whether a query "could have been produced by the application"
  must model the application.** When the model has to include the application's code, its
  data and its authorization logic, it is not a recognizer and it may exceed the
  application in complexity. This is the IDS lesson in an injection setting, and Momot's
  corollary is the useful part: if you *can* enumerate the queries, materialize them
  instead of checking against them.
- **"Is the set of statement shapes this application emits finite and enumerable?" is a
  good audit question for any strong sink language.** If yes, the code should emit only
  those shapes, as templates with typed holes; if no, that is the finding, because nothing
  downstream can recognize the residue.
- **The subject of an authorization decision should be derived from the verified
  credential inside the trusted layer, never taken as a caller-supplied parameter.** The
  deck's example makes this concrete: the row to update is looked up from the token's
  subject and the identity column is deliberately excluded from the copied fields, so the
  caller cannot reassign it. Any procedure that takes both a token and a target identifier
  has to compare them, and that comparison is a place to check.
- **A validating proxy in front of a parser for the same strong language is a second
  parser for that language.** SQLrand's proxy is the instance; the general statement is
  already in the corpus, and this supplies a named example where the proxy itself can be
  injected.
- **State the computational bound on whatever dynamic construction survives.** Momot's "in
  no case more complex than deterministic context-free" is a usable recommendation wording
  for any residual dynamic-query, dynamic-command, or dynamic-template path.

## Specific

- `SECURITY DEFINER`'s exact semantics — the definer's rights for the body, the
  *invoker's* rights for parameter evaluation, hence subqueries-as-parameters refused — is
  PostgreSQL's. Momot says the approach could apply to any database offering a JWT-parsing
  function, user functions and procedures, and a restrictive permission model, but he
  demonstrates only PostgreSQL and names only one Oracle JWT implementation.
- `pgjwt` and `jwt_ninja` as the in-database JWT verifiers; PostgREST's transaction-scoped
  claims via `current_setting()`, whose weakness (the library, not the database, validates
  the JWT and checks revocation, so injected SQL on that connection can forge trusted
  authentication data, impersonate a user, or resurrect a revoked token) is a fact about
  PostgREST.
- The PostgreSQL escalation list — `search_path` rebinding, `CREATE EXTENSION`, the large
  object API, `pg_execute_server_program`, `COPY` file access and `COPY TO STDOUT` — is a
  PostgreSQL hardening checklist.
- pl/pgsql exception semantics: `RAISE EXCEPTION` in a sub-procedure halts the calling
  procedure, which is what lets the authorization check be factored out and still be
  total.
- `CREATE POLICY FOR SELECT` / `FOR UPDATE` and the query-modification implementation of
  row-level security are PostgreSQL's spelling of a general idea.

## Audit actions

- **Enumerate the grants on the credential the application uses, and diff them against the
  union of operations any single user is authorized to perform.** Report the difference as
  the blast radius of any injection, and report it even where you found no injection. If
  the credential is the schema owner or a superuser, that is the finding.
- **Locate the authorization boundary the way Step 3 locates the recognizer boundary** —
  by file and function — and establish that no side effect precedes it. Authorization
  predicates evaluated partway through a handler, or re-evaluated later on a value the
  handler has already used, are shotgun authorization; say so in those terms.
- **Grep schema files for `SECURITY DEFINER` and `DEFINER =`** and, for each hit, ask
  three questions: does the body begin with an authorization call; does it contain
  `EXECUTE`, `EXECUTE IMMEDIATE`, or any DDL; and does it take the acting identity as a
  caller-supplied parameter instead of deriving it from a verified token. A definer-rights
  procedure that trusts a caller-supplied user id is a privilege-escalation primitive with
  a friendly name.
- **Where a definer-rights routine exists, check that `search_path` is set explicitly on
  it** and that the application role cannot create objects in any schema the routine
  resolves through. Rebinding an operator or a function under a privileged caller bypasses
  every check the routine performs.
- **Check the application role against the escalation list** rather than assuming a
  non-superuser role is contained: `CREATE EXTENSION`, `pg_execute_server_program`, `COPY`
  to or from server files, large-object writes. Check separately that the application does
  not read the connection process's standard output as data, which `COPY TO STDOUT` turns
  into response injection.
- **Where a token or session record is the identity source, check it is parsed as data.**
  A claim value interpolated into a query is injection carried by a validly signed token,
  and it passes every signature check on the way in.
- **Where row-level security is the control, ask whether every application user has a
  distinct database identity.** If they do not, the policy is being evaluated against a
  role shared by everyone. Note separately that a policy-modified query returns results
  determined by state outside the query text, so reading the query tells you less than it
  appears to.
- **Count the distinct statement shapes the application can emit,** ignoring parameter
  values. If the count is finite, recommend materializing them as parameterized templates
  in one module or as procedures in the schema. If it is not finite, that is a Rule 1
  finding against the application's design, not a hardening task.
- **Where the control is a WAF, a query allow-lister, a taint-based query checker or a
  validating proxy, state its accept-set relative to the application's** and say what has
  to be true for the relation to hold. For a proxy, add that it is a second SQL parser and
  ask which parser it uses.

## Rules

Rule 1 carries the paper: SQL is "a powerful, almost general-purpose programming language"
used as a data interchange format, and the recommendation is to subset the exposed
language — a fixed set of typed operations — rather than replace SQL or filter it. The
explicit "no more complex than deterministic context-free" bound on residual dynamic
execution is a Rule 1 statement about the recognizer as well as the language. Rule 2
appears in an authorization guise: verification objective 3 requires that authorization
complete before any other logic, and `RAISE EXCEPTION` supplies the total, loud rejection
the rule asks for. Rule 3 is the frame for the whole of Section VI: the WAF, the
sanitizer, the SQLrand proxy and the taint-model checker are each a second recognizer of
SQL that must agree with the DBMS about what a byte string means, and none of them can be
shown to.

## Limits

- **Work in progress, and labelled as such.** No implementation is presented beyond one
  pl/pgsql listing, no benchmark, no measured reduction in vulnerabilities, no case study,
  no comparison run. Every claim of comparative advantage is argued, not measured.
- **The categorical claim is conditional.** Section VII states both analyses are
  predicated on a complete threat model, "and therefore this does not provide an absolute
  guarantee against security issues, but rather only guarantees that those considered in
  the threat model are detectable."
- **Confidentiality and integrity only.** Availability is out. Function composition makes
  the database do work on the caller's behalf and is argued to be safe with respect to the
  data, not with respect to load. Timing attacks and query-composition attacks are named
  and excluded, with only a speculative note that history-dependent authorization rules
  might address some of the latter.
- **The verification story rests on a naming convention.** Momot is explicit that standard
  SQL has no type system able to express the layering; the mechanical check exists only as
  long as the convention is followed, and objective 4 — that the rules match intent —
  stays manual.
- **The residual dynamic-SQL surface is unbounded in principle.** Any data-API function
  containing `EXECUTE` or DDL reopens the problem, and the paper's answer is a
  tractability recommendation, not a mechanism that enforces it.
- **The JWT claim assumes the in-database verifier is correct.** `pgjwt` is a third-party
  extension that the paper cites and does not analyze; revocation checking is shown only
  as a comment in the listing.
- **`SECURITY DEFINER` is itself an escalation primitive,** and the containment depends on
  a PostgreSQL hardening checklist the paper gives non-exhaustively and does not verify.
- **Retrofit is gated and expensive.** It requires the non-data components of the
  application's queries to be a finite enumerable set and the authorization rules to be
  evaluable in the database; the paper concedes significant engineering effort, and does
  not address migration, testing, deployment, observability, or the operational cost of
  business logic living in the schema.
- **2,503 is a count of CVE records mentioning SQL injection in 2024,** not a count of
  distinct vulnerable products or of exploited instances, and the paper says SaaS
  instances are excluded from it entirely.
- **Prior work is thin by the author's own account** — "very little prior research
  concerns the encapsulation of a data API or a similar structure in a database" — so the
  comparative claims in Section VI are against a literature Momot characterizes as sparse.

## Existing coverage

- `sql-idioms.md` is the destination for most of this and already has: parameters as the
  recognizer boundary and escaping as a hand-written recognizer for a strong language;
  dynamic SQL behind a procedure, with the explicit note that "a stored procedure that
  concatenates is the same finding as an application that does"; identifiers not being
  parameterizable; second-order injection; `WITH RECURSIVE` making SQL Turing-complete and
  full validation undecidable; the structural recommendation to generate a small fixed set
  of query shapes with typed holes and to "give the database a least-privileged account
  per role"; and grep patterns for `EXECUTE IMMEDIATE`, `sp_executesql` and `PREPARE …
  FROM`. What it does not have: the privilege of the credential as a finding independent
  of any injection; the confused-deputy framing; `SECURITY DEFINER` and its
  parameters-evaluated-as-invoker property; data-tier authentication; the authorization
  boundary as the Rule 2 analogue; the naming-convention-as-mechanical-boundary technique;
  the PostgreSQL escalation surface (`search_path` rebinding, `COPY`,
  `pg_execute_server_program`, `CREATE EXTENSION`); or row-level security in any form.
- `format-design.md` has "Recognize a subset you define, rather than validating the
  format" with SQL named as the canonical case, which is exactly this paper's move, and
  "Authentication is not recognition," which is the shape of the WAF and proxy critiques.
- `shotgun-parsers.md` already carries the load-bearing general result: a monitor placed
  in front of a vulnerable parser must compute equivalently to it, trading an undecidable
  validation problem for an undecidable equivalence problem, "which is why 'add a WAF' is
  not this recommendation." Momot's Sections VI-A and VI-G are that argument instantiated
  for SQL, and VI-G adds the constructive corollary the file does not have.
- `filters-and-detectors.md` states the covering relation between a filter's accept-set
  and the consumer's, which is what Momot means by the WAF's "fundamental differential."
- `differentials.md` has JWT algorithm confusion and unverified header fields; it does not
  have a claim value reaching a query as syntax.
- `json-format.md` notes that JSON in a JWT payload is a second parser with its own rules,
  which is adjacent to the paper's argument that parsing the token as JSON inside the
  database preserves the code-data boundary.
- Nothing anywhere in the tree mentions confused deputies, `SECURITY DEFINER`, row-level
  security, or the privilege held by a database credential.
