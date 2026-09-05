# silvanovich-javascript-story-2020

## What it is

Natalie Silvanovich's LangSec 2020 talk, 28 slides, from Project Zero. The argument is
that JavaScript's vulnerability record is a consequence of features specified without
regard to how anyone would implement them, and it is made by counting bugs per feature
rather than per engine. After a snapshot of 2020 engine vulnerabilities it takes two
ES6-era feature families — `Array[@@species]` and array index accessors — and lists the
vulnerabilities each produced across V8, Chakra/Edge and JSC, then names the four
properties the two families share. Scope is browser JavaScript engines. There is no new
technique and no methodology beyond CVE enumeration plus two deployment-usage figures.

## Claims and figures

- As of May 2020 the year had produced 7 serious V8 vulnerabilities (1 exploited in the
  wild), 3 in SpiderMonkey (2 in the wild), and 4 in JSC. The count excludes internally
  discovered bugs and bugs in other features to which JavaScript contributed ("The State
  of JavaScript").
- Type confusion accounts for 3/7 of those V8 bugs, 2/3 of the SpiderMonkey bugs, and 2/4
  of the JSC bugs. About 5% of Flash vulnerabilities were in the ES4 engine, the strongly
  typed one ("Weak Typing").
- `Array[@@species]` — a static getter that lets a subclass say what `slice`, `concat` and
  friends should return — is implemented by inserting a call into script inside *every
  single* Array native call. Seven vulnerabilities are named: CVE-2017-5030,
  CVE-2017-8634, CVE-2017-7064, CVE-2016-7190, CVE-2016-7200, CVE-2017-0134, and Chrome
  bug 725865, spanning Chrome, Edge and Safari.
- Array index accessors — `Object.defineProperty(t, '2', {get: ...})` — are given nine
  named vulnerabilities, plus a further eight that additionally require array inheritance,
  again spanning all three vendors. Poisoning `Array.prototype` itself is what drives JSC
  into `JSGlobalObject::haveABadTime`.
- About 10% of web pages use array index accessors, the majority through jQuery ("Array
  Index Accessor usage"). The companion slide "Array[@@species] modification rate" is a
  chart whose value does not survive text extraction; no number is legible.
- The four reasons given for these features' bug yield: they add a call into user code
  where a developer does not expect one; they change the behaviour of methods without
  those methods' code changing; they take a lot of code to implement; and they vastly
  increase the code's range of behaviour.
- An unnamed ES committee member is quoted: "I guess we created these features without
  thinking of how we were going to implement these features."

## Generalizes

The mechanism is re-entrancy inside an operation that reads as atomic. A specification
feature that lets attacker-supplied code run in the middle of a native operation
invalidates every fact established earlier in that same operation — a cached length, a
bounds check, a type tag, a pointer into a backing store — and it does so at call sites
whose own source never changed. That is Rule 2 broken from the inside: recognition
finished, and then the input got to run before processing did. Every language and format
with user-supplied hooks has this shape: a JSON reviver, a custom deserializer, a
comparator passed to a sort, a Python `__eq__` or `__getattr__` reached during validation,
an XML entity resolver, a Java `readObject`.

The count of points at which attacker code can gain control is a property of the
specification, not of any implementation, so it bounds how good any implementation can be.
That is the reusable calibration: one defect reproduced independently in three vendors'
engines is a finding against the specification, and reporting it three times as an
implementation bug loses the argument that would fix it.

The deployment figure generalizes as an argument technique. When recommending that a
feature be removed or restricted, the number that moves the discussion is how much real
traffic uses it and where that usage comes from — here, roughly 10% of pages, mostly one
library, which is a concentrated dependency and therefore a tractable one.

## Specific

The particular hooks are JavaScript's: `Symbol.species`, index accessors installed with
`defineProperty`, `Array.prototype` poisoning and JSC's `haveABadTime`. The weak-typing
argument is about engines that speculate on types in a JIT and does not transfer to a
parser that happens to be written in JavaScript. All the CVE counts are engine
vulnerabilities, not application vulnerabilities.

## Audit actions

- For any recognizer that can call user-supplied code mid-parse, enumerate the points at
  which that happens and, for each, list what was validated before it and what is re-read
  after it. Any length, index, capacity, type tag or buffer pointer read before the hook
  and used after it is a finding whether or not a crash is demonstrable.
- In JavaScript targets, grep for `Symbol.species`, for `defineProperty` with a numeric
  key, and for loops that cache `.length` across a call that can reach user code.
- When the same defect is present in independent implementations of one specification,
  write it once against the specification and name the implementations as evidence.
- Before recommending that a format or API feature be dropped, measure its deployed usage
  and identify whether it is concentrated in a small number of libraries.

## Rules

Rule 1 primarily: a feature whose implementation cost is unbounded is computational power
handed to the input, and the talk's thesis is that the specification granted it without
pricing it. Rule 2 for the re-entrancy mechanism above. Rule 3 incidentally — engines
disagree about exactly where the hooks fire, which is why the same feature yields
differently shaped bugs per vendor.

## Limits

- No base rate. The talk counts vulnerabilities for two features and never counts the
  features of comparable complexity that produced none, so "a disproportionate number of
  bugs" is asserted rather than measured.
- The 2020 counts are a partial year, exclude internally found bugs, and are not
  normalized by engine size, code churn or researcher attention.
- The 10% usage figure carries no source, sample or date on the slide, and the
  `Array[@@species]` modification-rate chart carries no legible number at all.
- No claim that removing either feature would have prevented any specific bug; the
  conclusion is that it is "probably too late to fix JavaScript".
- Nothing here concerns JavaScript as a language for writing parsers, which is what the
  skill's Step 7 file for JavaScript is about.

## Existing coverage

`javascript-idioms.md` covers prototype pollution, coercion as a differential engine,
regex statefulness, and notes that a JSON `reviver` "runs on attacker-shaped keys before
your code sees the object" — the same mechanism, in one clause, applied to one API. It is
written for JavaScript as the host language of a parser and has nothing on re-entrancy
into a native operation as a general shape. `weird-machines.md` has "Where the machine
hides: accidental interpreters", which is adjacent but not the same claim.
`format-design.md` has the design rules and "What to recommend";
`grammar-classification.md` has "Weakening a format". Nothing in the tree currently states
that one specification defect reproduced across independent implementations should be
reported once, against the specification.
