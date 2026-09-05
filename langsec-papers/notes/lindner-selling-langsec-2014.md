# lindner-selling-langsec-2014

## What it is

A keynote deck by Felix "FX" Lindner (Recurity Labs) at SPW14, subtitled "Tales from the
Alchemist's Apprentice". It is about **adoption**, not about auditing: why Blitzableiter —
a working, free, well-tested Flash normalizer — was never used, why the word "LangSec"
gets people to hang up, and which business arguments do get a format or a grammar agreed.
Three parts: format normalization and its commercial failure; three arguments FX makes to
businesses (stability, code generation, liability); and a wish list for academia. The
Goethe framing device runs through it. About twenty slides, no data, no methodology, no
findings. Read for phase 2 in full.

## Claims and figures

No measurements. The citable content is FX's account of Blitzableiter's record and his
three business arguments.

- **Blitzableiter's design is four steps: "Read, Recognize, Remove, Rebuild."** It is a
  defense layer for the Adobe Flash SWF format, supporting both AVM1 and AVM2 code,
  released under GPLv3 in 2010.
- **Its operational record, stated with the qualifier that matters**: it "successfully
  prevents all exploits since release, without a single change, **iff their class was in
  scope**", making it a "predictable and deterministic defense component"; and "as a
  byproduct, vulnerabilities exploiting bug classes not covered are significantly harder
  to exploit". Output quality is claimed to be "above all of Adobe's own tools, according
  to Adobe's own tests". It was integrated for firewall and proxy use over ICAP and into
  NoScript for Firefox.
- **It was never adopted.** FX's slide is headed "#FAIL": "Nobody ever uses
  Blitzableiter"; papers and talks were given and "people are nodding and don't get it";
  he attributes it to "decades of conditioning by the detection paradigm industry — anti-
  virus, IDS, IPS and all the other expensive ways to get pwned" and to his own failure
  "to overcome the 'scanning' notion".
- **The vocabulary is a barrier.** "Impossible to convey how practical LangSec is if the
  recipient repudiates theory"; "formally verified is tainted with #FAIL" except among
  verification people; "automaton is not a word for many people"; "grammar reminds people
  of their ugly Russian language teachers at school". His half-joking substitute is
  "Language-practical Security".
- **The generator argument.** "Grammars scare people. Generating code automatically makes
  them wanting grammars." Product houses in enterprises already know the cost of not
  having a grammar — "hence XML" — so offering a process that produces agreed interface
  grammars is a cost argument, and "if you save someone money, they don't ask how you did
  that".
- **The stability argument.** API changes are expensive (the Apple iOS address book API is
  the named example) and API changes forced by security are worse; stable APIs increase
  development agility, unstable ones cause "an explosion of development cost".
- **The Agreement Machine**, a five-step process: list the information to handle, strongly
  type every field, send to all product groups, request signoff, and repeat until signed
  off; then generate code for every product group ("Nail it"). The slide's worked example
  shows one field converging across four rounds from `Name var String` to `Name UTF8[200]`
  and `SpargelSize` from `var int` to `unsigned int32`. FX adds the concession:
  "Unfortunately, MLP pointed out NP."
- **Agreement does not scale, and the industry's workaround is to abandon it.**
  "Standardization Committees have the same problem: n²." "The standard solution is to
  agree on disagreement, also known as Vendor Extension. IPv6 is a prime example."
- **The liability argument.** "Lack of Product Liability is the root cause — the business
  case is in selling broken software." Liability will arrive as regulation, and it "flips
  the business case towards selling working software"; LangSec is what then allows small
  components to be composed safely.
- **"The Stack Is A Lie."** Systems are composed, not stacked; composition works best when
  the properties of the instruments are known; the slide extends the OSI model upward with
  Political and Financial layers and asks for "a standard reference model: The LangSec
  Orchestra".
- **The academic wish**: FX seconds Andreas Bogk's proof-engineering request, because "the
  Agreement Machine only works if we can automatically and reliably tell language
  complexity."

## Generalizes

- **A vendor-extension mechanism or private-use range in a specification is documented
  evidence that the parties did not agree.** FX's framing — committees "agree on
  disagreement" because pairwise agreement is n² — turns Rule 3 into a place to look: the
  extension registry is exactly the region of the format where no two implementations were
  ever required to interpret bytes identically, so it is where differentials concentrate.
- **The recommendation that gets accepted is code generation; the grammar arrives as a
  side effect.** A report that asks a team to write down a grammar is asking for work with
  no visible return. A report that asks them to generate the parser gets the grammar
  anyway, and can be argued on maintenance cost rather than on correctness.
- **A normalizer's failure mode is adoption, not correctness.** Blitzableiter is the
  strongest available demonstration that the transform-and-regenerate recommendation works
  and still does not get deployed. When making that recommendation, expect the objection
  to be the detection paradigm — "why not just scan it?" — and answer that rather than the
  technical one.
- **"Iff their class was in scope" is the qualifier every normalizer claim needs.** A
  recognizer that rebuilds an artifact stops the exploit classes its grammar covers, and
  merely raises the cost of the ones it does not. State the scope, not the outcome.

## Specific

- Everything about Blitzableiter is about SWF, AVM1/AVM2 and the 2010 threat environment.
  The claim that it prevented all in-scope exploits without a change is FX's, made in 2014
  about a format Adobe has since retired.
- The three business arguments are pitched at European enterprise software buyers in 2014.
  The liability argument in particular is a prediction, not an observation.
- The terminology complaints ("automaton is not a word for many people") are about the
  audience FX was selling to, not a general finding about readers of an audit report.
- Helmbrecht's Law — "whoever uses a car-comparison or crash testing analogy in a
  discussion about software security, is immediately wrong" — is a rhetorical rule, cited
  here only because the deck states it.
- The Agreement Machine's five steps are an organizational process for a product house
  with multiple internal groups. It is not a technique an auditor applies to a codebase.

## Audit actions

Three, all small:

- When a format has a vendor-extension mechanism, an experimental range, a private-use
  range, or an "implementations SHOULD ignore what they do not recognize" clause, treat it
  as the first place to hunt for differentials rather than as a benign extensibility
  feature, and check what each component does with an unknown instance — reject, ignore,
  preserve, or re-emit.
- When recommending a normalizer or a validating front end, state the scope as the exploit
  *classes* the recognizer's grammar covers, never as an outcome, and say what happens to
  everything outside it. "Prevents all exploits" is not a claim any recognizer supports;
  "prevents every exploit whose class is in the grammar" is.
- When recommending that a team write a grammar, pitch the generated parser rather than
  the grammar, and cost it against API churn rather than against vulnerabilities. This
  changes how a `parser-combinators.md` recommendation is worded, not what it recommends.

## Rules

- **Rule 3**, for the vendor-extension point: composition requires agreement, agreement
  between n parties is n² pairwise negotiations, and the standards process resolves that
  by writing the disagreement into the specification.
- **Rule 1** in passing, through the appeal for automatic language-complexity
  classification: the deck concedes that Step 2's classification is not mechanizable
  today, which the corpus already treats as given.
- Rule 2 is not addressed. Blitzableiter is a recognizer that completes before rebuilding,
  but the deck does not argue the point.

## Limits

- A sales talk, with no evidence. Every claim about Blitzableiter's efficacy is the
  author's own, about his own product, without a corpus, a test set, a comparison, or a
  citation to Adobe's tests. The "output quality above all of Adobe's own tools, according
  to Adobe's own tests" claim is hearsay as presented and should not be repeated as a
  measurement.
- No base rate, no population, no method. Nothing here supports any statement about how
  often normalization is deployed, how often vendor extensions produce differentials, or
  how effective the three business arguments are.
- The liability argument is a 2014 prediction about regulation. Do not cite it as a fact
  about the present.
- The adoption failure is one product in one market. It supports "expect this objection",
  not "normalization does not get adopted".
- Almost nothing in the deck is about code. An auditor reading it gains three phrasings
  and one place to look; that is the whole of it.

## Existing coverage

- `shotgun-parsers.md` line 196 already names Blitzableiter as precedent for recipe 6,
  "Front it with a validating recognizer", alongside Mongrel's Ragel HTTP parser, and
  lines 200–211 already carry the three constraints on that recommendation — reject rather
  than rewrite, be strictly more restrictive, be a recognizer rather than a detector. The
  deck adds the "iff their class was in scope" qualifier and the adoption story, nothing
  structural.
- `filters-and-detectors.md` lines 139–144 already make "Transform rather than inspect —
  parse, validate, and regenerate from the validated parse" the strongest recommendation
  in the file, and already say it is the most expensive. Blitzableiter is that
  recommendation's best-documented instance, and the cost the file does not name is the
  one FX reports: it does not get deployed.
- `differentials.md` line 206 covers specification ambiguity and "implementations SHOULD
  ignore unknown fields", and `format-design.md` lines 39–56 give the extension-point test
  and recommend turning extension mechanisms into a registry of fixed-length enumerated
  values. Neither says that a vendor-extension mechanism is itself the record of a failed
  agreement, which is the deck's one genuinely new framing.
- `parser-combinators.md` lines 227–235 already reason about which rewrite argument a
  maintainer will accept ("scope the fix to the parser, not the application"). The
  generator argument belongs beside it if anywhere.
- `grammar-classification.md` treats classification as a judgement the auditor makes and
  justifies in a sentence; the deck's request for automatic complexity determination is
  consistent with that and adds nothing.
- Nothing in the tree covers vocabulary, adoption, or how to sell a finding beyond what
  `reporting.md` says about calibration, and the deck's terminology advice is about
  pitching a product rather than writing a report.
