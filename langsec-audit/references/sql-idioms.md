# SQL idioms

Read this during Step 7 whenever the code builds SQL, in whatever host language, and read
`shell-idioms.md` alongside it if the same code also builds commands. Like shell, SQL is
usually not the language the parser is written in — it is the language the parser is
writing *into*. So the audit target is the boundary between the application's data and the
database's grammar, and the recurring finding is that the boundary is a string operation.

`unparsing.md` has the general argument this file is one instance of: why the correct
escape is a property of position in the output grammar, and why escaping anywhere but at
the point of emission is structurally wrong.

The database also has its own recognizers — for numbers, for collated text, for JSON path
expressions — and those disagree with the application's. Both halves belong in the report.

## Parameters are the recognizer boundary; escaping is not

A placeholder is a type boundary: the value travels beside the statement rather than
inside it, so it cannot become syntax no matter what it contains. An escaping function is
an attempt to write a recognizer for the database's grammar in the application, and it is
wrong for the same reason every hand-written recognizer for a strong language is wrong.

Three ways a codebase has parameters and still concatenates:

- **Emulated prepares.** A client library that builds the final string itself and sends
  one round trip — PDO's `ATTR_EMULATE_PREPARES`, on by default in some configurations —
  is doing escaping while presenting the parameterized API. The historical
  GBK/`addslashes` bypass, where a multibyte character absorbed the escaping backslash, is
  only reachable with client-side interpolation and a charset the client does not know
  about. Check that the connection charset is set by the driver's own call rather than by
  issuing `SET NAMES`, which changes the server's view and not the client's.
- **Identifiers cannot be parameterized.** Table names, column names, `ORDER BY` targets,
  and `ASC`/`DESC` are syntax, so a placeholder is not available and someone interpolates.
  The fix is an allowlist mapping input tokens to literal identifiers written in the
  source — not quoting, not a regex on the identifier.
- **Dynamic SQL behind a procedure.** `EXECUTE`, `sp_executesql`, and `EXECUTE IMMEDIATE`
  reintroduce concatenation inside something that looks like a safe API. `sp_executesql`
  takes parameters; passing them is the fix, and a stored procedure that concatenates is
  the same finding as an application that does.

**Second-order injection** is the case that survives a first pass: a value stored safely
via a parameter, then read back and concatenated into a later query. Grep for query
construction from database reads, not just from request handlers.

## ORM and query-builder surfaces

Raw fragments (`.raw()`, `whereRaw`, `literal`, `@Query` with concatenation) are the
obvious ones. The subtler finding is a query DSL that accepts an object parsed straight
from JSON, where a key that the developer expected to be a column name can be an operator
instead — the SQL analogue of NoSQL operator injection. That is the no-validated-type
finding: a `dict` from `json.loads` reaching a place where its *keys* are syntax.

## The database's own coercions

These produce accepted-language differences with no injection involved, and they are the
half of this file that gets skipped.

- **Implicit string-to-number comparison.** In MySQL's default configuration `'1abc' = 1`
  is true and `'  1' = 1` is true. Comparing a string column to an integer coerces the
  whole column, which changes which rows match and defeats an index at the same time.
- **Collation is case- and accent-insensitive by default** in several engines, so a lookup
  for a username matches values the application considers distinct. `utf8mb4_general_ci`
  makes `Admin` and `admin` the same row; some collations fold further. Authentication and
  uniqueness checks are the places this matters, and a `UNIQUE` index under a
  case-insensitive collation is enforcing a different constraint than the application's
  validator.
- **Trailing-space semantics.** In `PAD SPACE` collations `'admin '` compares equal to
  `'admin'`, so a value the application rejected as distinct is the same key to the
  database.
- **Silent truncation.** MySQL outside strict mode truncates an over-length value on
  insert instead of failing, which historically let a registration of `'admin' + spaces +
  'x'` become the row `'admin'`. Check the SQL mode, and check that the application's
  length validation and the column width agree.
- **Unicode normalization and homoglyphs.** Normalize once, at the recognizer, before the
  uniqueness check — never rely on the database to make that decision, because its rules
  are collation-dependent and differ from the application's.
- `NULL` is not equal to anything, including itself, so `NOT IN (subquery)` returns no
  rows when the subquery yields a NULL. That is a logic failure that reads as a filter
  working.

## Power creep inside the database

- `WITH RECURSIVE` made SQL Turing-complete; triggers and rules reach the same place by
  another route in some dialects. A format that can loop can exhaust the server, and
  validation of the full language is undecidable — the reason the recommendation for
  user-supplied SQL is never "filter it better."
- **JSON columns and path expressions are a second parser inside the database**, with its
  own grammar, its own duplicate-key rule, and its own numeric limits, none of which match
  the application's JSON library. Where a document is validated in the application and
  queried by path in the database, that is a differential to test.
- Comment syntaxes differ (`--`, `#`, `/* */`) and MySQL's versioned comments
  `/*!50000 … */` execute their contents on some servers and not others. Any sanitizer
  that strips comments is a second parser of SQL and disagrees with the real one; report
  the sanitizer, not the bypass.
- Multi-statement execution is a per-driver flag. Where it is on, one injection point
  yields arbitrary statements rather than a modified clause.

## A finding that precedes any injection

There is a report-worthy defect here that needs no injection to be found, and it is
usually easier to establish than an injection is. **Diff the grants held by the
application's database credential against the union of operations any single user is
permitted to perform.** Whatever is in the first set and not the second is what an
injection would buy — and the gap is a finding on its own terms, because it is the
difference between a bug and an incident.

Momot's construction takes this to its conclusion: move the API definition and the
authorization into the database schema, so the application has no query to build and
therefore none to inject into. The cost is that the schema becomes the application's
interface and the team has to be willing to own it there, which is a larger organisational
change than a code fix. `unparsing.md` treats removing the boundary as one of the general
remedies.

Three specifics worth checking wherever stored procedures are the answer:

- **`SECURITY DEFINER` evaluates parameters with the invoker's rights**, so a procedure
  that is safe when called by the application is not automatically safe when called by
  whoever can reach it.
- **The escalation surface inside the database is real** and is what a grant diff is
  measuring against: `search_path` rebinding, `CREATE EXTENSION`,
  `pg_execute_server_program`, and `COPY` / `COPY TO STDOUT` as a response-injection
  route.
- **Row-level security has a soundness cost** — it moves an authorization decision into
  the query planner, and the planner is not a component most audits have a model of.

Note the tension with this file's opening argument, and say which object you mean when
reporting: a SQL *engine* accepts a language far stronger than context-free, which is why
sanitisers cannot recognize it; the *template* an application builds is context-free,
which is what makes the analysis in `unparsing.md` possible. Both are true of different
things.

## The structural recommendation

This is the case `format-design.md` calls *recognizing a subset you define*. The
application does not need to accept SQL; it needs a small, fixed set of query shapes with
typed holes. Generate or hand-write those as parameterized templates in one module, give
the database a least-privileged account per role, and delete any code path that constructs
a statement from strings. A sanitizer that "handles" SQL is trying to recognize a
Turing-complete language and should be replaced rather than improved.

## Grep starting points

```
# string-built statements
grep -rnE '(SELECT|INSERT|UPDATE|DELETE|WHERE|ORDER BY).*(\+|\|\||\.|%s|\$\{|f")'
grep -rniE '"\s*\+\s*\w+\s*\+\s*"' 

# raw escape hatches in ORMs
grep -rnE '\.raw\(|whereRaw|literal\(|createNativeQuery|@Query\(|executeSql'

# escaping standing in for parameters
grep -rniE 'escape_string|addslashes|quote\(|sanitiz'

# dynamic SQL inside the database
grep -rniE 'EXECUTE IMMEDIATE|sp_executesql|EXEC\s*\(|PREPARE .* FROM'

# driver configuration that changes the boundary
grep -rniE 'EMULATE_PREPARES|multiStatements|allowMultiQueries|SET NAMES'
```

## Sources

- F. D. Momot. Work in Progress: Removing the Vulnerable Webapp — Combining JWT and Stored
  Procedures to Foil SQL Injection. LangSec / IEEE SPW 2025 — the grant diff as a finding
  before any injection, authorization completing before other logic, `SECURITY DEFINER`
  semantics, the PostgreSQL escalation checklist, and row-level security's soundness cost.
