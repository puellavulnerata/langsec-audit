# langsec-opening-words-2015

## What it is

Two slides of opening remarks from the LangSec SPW 2015 organizers, roughly 130 words in
total, framing the workshop's themes for that year. Two framings are given at length — a
type-theory connection and a verification connection — and seven further themes are listed
without elaboration. No method, no result, no citation, no code.

## Claims and figures

- The type-theory framing: a parser eliminates strings and introduces types for the rest
  of the program, "consuming strings, constructing well-typed objects." Entire classes of
  weakness follow either from incorrect string elimination — misrecognition — or from
  creation of the wrong type.
- The worked example of the second kind, given in full: an X.509 bignum emitted into a
  narrow integer "despite its correct recognition as a string (string is eliminated,
  fixnum is introduced instead of a bignum)."
- The verification framing: parsers create the well-formed preconditions that correctness
  proofs need, verified compilers reason from the AST onward, "verified parsers are rare
  (exploitable parsers are not :))", and verifying parsers therefore has the largest
  available security gain because it covers "almost every crafted input vuln."
- The remaining 2015 themes, listed and not discussed: the correctness-security gap, heap
  allocator semantics, automatic synthesis of grammars, lowering parser verification
  costs, Rust, unparsers, and session languages.

## Generalizes

Nothing that is not already in the skill. The two-kinds split — misrecognition versus
correct recognition into the wrong type — is the distinction SKILL.md Step 3 already
draws, and the bignum example is the one `asn1-format.md` already works through.

## Specific

Nothing. There is no format, no code and no measurement here to be specific about.

## Audit actions

None. Every action this material would motivate is already in the skill, stated at more
length and with the mechanism attached.

## Rules

Rule 2, in the weak sense that the whole document is about the recognizer boundary and
what crosses it. The type-introduction framing is the "data type that can only hold valid
input" question from Step 3 stated as a slogan.

## Limits

- Two slides of workshop framing. Not a paper, not a claim anyone defended, no evidence
  for any assertion in it, including "verified parsers are rare."
- The "almost every crafted input vuln" figure is rhetorical; no population, no count, no
  source.
- Nothing about how to tell a correct type introduction from an incorrect one, which is
  the part an auditor would need.

## Existing coverage

- SKILL.md Step 3 already carries both halves: "Is there a data type that can only hold
  valid input, and is it the type the rest of the code assumes?", and "A parse can also
  succeed on well-formed input and construct the wrong thing — an unbounded ASN.1 integer
  landing in a platform-width int."
- `asn1-format.md`, "INTEGER is the canonical wrong-type bug", has the mechanism, the
  negative-serial-number consequence, and names this as "the Bignum-to-Fixnum case that
  appears in the langsec literature and in Step 3." If that sentence ever wants a citable
  SPW statement of the example, this deck is one; it is the only use this document has.
- `parser-combinators.md` carries the verified-parser material in far more depth,
  including "'Verified' is a scoped claim; find the scope."

**Verdict: does not clear the bar.** Nothing here changes an audit action. Cite nowhere,
except possibly as provenance for the bignum-to-fixnum example.
