# Mention inventory

Every passage in this tree that attributes something to outside work: named researchers,
named projects and tools, named results, specific figures, CVE and standard identifiers,
and constructions like "the DNP3 work" or "the ICS talk" that point at a source without
naming it. Built in phase 2 of `tasks/backfill-citations.md`.

`kind` is what is being attributed: **result**, **figure** (a number), **tool**,
**design** (a construction or technique), **term** (a coined name), **standard**, **CVE**.

Files with no attributing passage at all are listed at the end.

## SKILL.md

| line | fragment | kind |
|---|---|---|
| 37–41 | "The input language must be as weak as the job allows, and the recognizer no stronger" — Rule 1 | design |
| 44–46 | "Full recognition must complete before any processing" — Rule 2 | design |
| 48–52 | "Secure composition requires that the components agree … above deterministic context-free that agreement is undecidable" — Rule 3 | result |
| 122 | "Place each format on the Chomsky ladder" | term |

## references/asn1-format.md

| line | fragment | kind |
|---|---|---|
| 21–22 | "The causal chain, from the Kaminsky–Patterson–Sassaman work" | result |
| 27–30 | "the PKI Layer Cake work found over twenty distinct ways that SSL/TLS implementations could interpret the same certificate" | figure |
| 99–100 | "the Bignum-to-Fixnum case that appears in the langsec literature" | term |
| 113–116 | "The null-prefix attack — a CN of `bank.example\0.attacker.example`" | result |
| 127–129 | "PKCS#1 signature padding … proved context-sensitive and given an attribute grammar, and the Bleichenbacher forgery" | result |
| 138 | "this is the format that parse-tree differential analysis was invented for" | result |

## references/cbor-format.md

| line | fragment | kind |
|---|---|---|
| 12 | "RFC 8949 draws a line the audit should reuse" | standard |
| 40–41 | "the original RFC 7049 sorted keys by length first … RFC 8949's core deterministic encoding sorts bytewise" | standard |
| 55–56 | "RFC 8949 calls this out in its own security considerations" | standard |
| 103 | "Write the grammar down in **CDDL** (RFC 8610)" | standard |

## references/context-sensitivity.md

| line | fragment | kind |
|---|---|---|
| 21–26 | "from Sassaman, Patterson, Bratus, Locasto, and Shubina's TR2011-709: any grammar in which the value of one element influences the structure of another part of the string is at least context-sensitive" | result |
| 36–40 | "Grosch, Koenig and Lucks (SPW 2017) proved by pumping lemma that the language of well-formed netstrings … is not context-free, and the proof generalizes to any base, any digit ordering, and to count prefixes" | result |
| 42–50 | "The same paper shows these languages are recognized by a finite automaton with a few **accumulators** … netstrings are counter-recognizable and not context-free, matched mixed brackets are deterministic context-free and not counter-recognizable, and aⁿbⁿ is both" | result |
| 62–68 | "The length field must be self-delimiting … Netstrings fold the colon into the number for exactly this reason … `123` reads as (1, 23) or as (12, 3)" | design |
| 69–75 | "closed under concatenation but **not under union**" and the MessagePack `str16`/`str32`/`array16` tagging example | result |
| 76–80 | "Nesting is a separate power … needs a *stack* of counters" | result |
| 86–89 | "`8:3:abc,YZ,` … `5:9999:,` is the attack"; Heartbleed as the same shape | design |
| 98–104 | "the same paper observes that the sample implementation in Bernstein's own netstrings note fails to reject leading zeros in the length" | result |
| 109–111 | "The langsec talks call this the graveyard of empires … OpenSSH 3.3's pre-auth challenge-response overflow (2002), OpenBSD's remote ICMPv6 kernel overflow (2007), and DNP3 more or less throughout" | term |
| 122–126 | "BIND 8.2's NXT overflow came from DNS name compression" | result |
| 139–145 | "Bogk and Schöpl found the three cheapest cycles in PDF by trying and failing to prove their parser terminated. All three are legal under ISO 32000-1 (7.3.8.2, 7.3.10, 7.5.8)" | result |
| 140 | "ISO 32000-1 (7.3.8.2, 7.3.10, 7.5.8)" | standard |
| 147 | "One file containing all three hung every PDF reader they tested" | result |
| 165–166 | "the correctness proof for that mechanism, over a subset of PDF, ran to 500 lines" | figure |
| 172–183 | "From the OpenBSD mbuf analysis … packets held in chains of buffers, headers parsed into memory one at a time" | result |
| 205–206 | "The blunt version from the shotgun-parser talk … the more context you need, the worse your position" | term |

## references/differentials.md

| line | fragment | kind |
|---|---|---|
| 10–12 | "the **parse tree differential**, formalized by Sassaman, Patterson, Bratus, Locasto, and Shubina in 'Security Applications of Formal Language Theory' (Dartmouth TR2011-709, later IEEE Systems Journal 2013)" | result |
| 19–21 | "The X.509 collision work against the global PKI is the canonical demonstration" | result |
| 34–42 | "TR2011-709 gives the construction a hierarchy … **Zeroth order** … **First order** … extends recursively" | result |
| 49–53 | "Clayton's attack on a national content-filtering system … TCP packets with a chosen TTL" | result |
| 65–68 | "why network intrusion detection has the evasion history it does, and why the only approaches that made progress were the ones that matched the target's reassembly and normalization semantics exactly" | result |
| 71–78 | "Postel's law is the generator … the correct reading of the principle is that ambiguity and computational complexity in protocols should be discouraged rather than absorbed" | design |
| 89–93 | "Dabrowski, Echizen and Weippl's barcode work: symbols containing two valid codes at once, run past thirteen commercial readers" | figure |
| 101–104 | "In the barcode case the outcome depends on framing and distance" | result |
| 112–121 | "a QR symbol at its 30% correction level hosts a complete second symbol … applies wherever error correction sits in the stack, including DVB, storage and ECC memory" | figure |
| 123–131 | "A stage that cannot reject is not a recognizer … Forward error correction is the pure case" | design |
| 133–143 | "Goodspeed's 802.15.4 result … sixteen symbols sit at maximum Hamming distance in the 32-bit hypercube … rotating any code by an eighth of its length yields another valid code, and the sixteen fall into two orbits … at Hamming distance 4 or less throughout" | figure |
| 145–150 | "The assumption that the objects the receiving stack constructs are the objects the sending stack transmitted is so basic that no specification states it as a security requirement" | result |
| 193–198 | "The Android Master Key bugs … a Java library verified the signature over an archive and a C++ installer extracted it" | result |
| 201–204 | "the X.509 null-prefix attack" | result |
| 219–222 | "Several Web servers implemented TLS/SSL 3.0 incorrectly on purpose so as to work with Internet Explorer" | result |
| 277–282 | "Analysis of electronic passports from ten countries recovered the issuing nationality from the error responses returned in abnormal sessions"; "`nmap`'s OS detection"; "state machine inference has since reproduced the distinguishers independently" | result |

## references/filters-and-detectors.md *(already has a `## Sources` section)*

| line | fragment | kind |
|---|---|---|
| 37–40 | "a whole malware family has been observed consisting of a document header followed by a Windows executable" | result |
| 44–48 | "across a corpus of tens of thousands of real-world PDFs, malicious files carried markedly more structural malformations than benign ones, and files that produced no error from any tool were almost uniformly benign" | result |
| 50–54 | "in a curated-clean corpus, on the order of one file in ten drew a complaint from a mainstream parser" | figure |
| 65–70 | "In the PDF work, a large fraction of the errors … matched nothing in a taxonomy built from a clean corpus — a third of one tool's output, and the majority of another's" | figure |
| 104–107 | "syscall- and library-level tracing yields read lengths, buffer counts, and the gaps between accessed offsets"; "taint-tracking instrumentation maps input bytes to the code that consumed them" | design |
| 119–120 | "Werewolf files are the design target of anyone building these" | term |

## references/format-design.md

| line | fragment | kind |
|---|---|---|
| 11–20 | "Stated as the 'patch' to Postel's robustness principle (Sassaman, Patterson, Bratus, 2012) … the three design rules" | design |
| 32–37 | "RFC 1122's own example of laudable tolerance is an enumerated header field" | standard |
| 57–59 | "SQL, which was context-free until `WITH RECURSIVE`, at which point it became Turing-complete" | result |
| 72–80 | "In unencrypted variable-frame-length digital radio — 802.15.4, Bluetooth, older 802.11 — a damaged preamble or Start of Frame Delimiter lets a receiver latch onto the *interior* bytes of a frame"; "Layer 2 engineers do not expect this of the PHY" | result |
| 100–108 | "Ossmann and Spill's Isolated Complementary Binary Linear Block Codes are the worked remedy … That defeats classical packet-in-packet and the misalignment variant together" | design |
| 110–119 | "error-correction parity. A format carrying forward error correction can have an entire second message written over its codewords and still decode the first one bit-for-bit" | result |
| 121–127 | "Ambiguity is a property of the protocol, not of a message … easy-to-parse languages with no or controllable ambiguity live in the regular and context-free classes" | result |
| 137 | "RFC 761's formulation" | standard |
| 144–148 | "Robust error handling is only possible when the input is treated as a formal language with a recognizer derived from an explicit grammar" | design |
| 152–164 | "Trust in data should be based on recognition, not on where the data came from"; "RFC 1122's instruction that the principle applies at *every* layer is almost universally ignored"; "Layers of abstraction become boundaries of competence" | design |
| 173–177 | "Bernstein's retrospective on qmail puts avoiding parsing first among the things that actually reduced insecurity, and names hand-writing input-handling code for speed as a dangerous distraction" | result |
| 191 | "the DER-over-BER move" | design |

## references/grammar-classification.md

| line | fragment | kind |
|---|---|---|
| 9–22 | the class / automaton / decidability table, and "below it you can establish that two implementations accept the same language, above it you cannot" | result |
| 24–28 | "Unambiguous context-free grammars are exactly the deterministic ones … Determining whether an arbitrary context-free grammar is unambiguous is itself undecidable" | result |
| 32–37 | "Length-prefixed formats … provably not context-free, and still recognizable in linear time by a finite automaton with counters" | result |
| 39–45 | "Parsing expression grammars … parseable in linear time for *every* grammar, and yet emptiness and equivalence of two PEGs are both undecidable" | result |
| 47–49 | "ASN.1 caps a length at 2^1008 − 1, which makes the set of well-formed encodings finite and therefore regular" | figure |
| 56–60 | "The predictor of exploitable bugs … is the **mismatch** between the language's class and the computational power of the code recognizing it" | result |
| 69–72 | "the same instinct as the W3C's Rule of Least Power" | design |
| 74–77 | "The corresponding slogan from the ICS talk is that sufficiently complex input becomes indistinguishable from executable byte code" | term |
| 158–160 | "**Kaitai Struct** for binary formats" | tool |
| 161–165 | "`hammer` in C, built for this purpose and with bindings for many languages; `nom` in Rust" | tool |
| 166–168 | "PKCS#1 was proved context-sensitive and given an attribute grammar in TR2011-709, and the Bleichenbacher signature forgery is what an ad hoc padding check gets you instead" | result |

## references/grammar-inference.md

| line | fragment | kind |
|---|---|---|
| 19–24 | "Gold's 1967 result … no class containing all the regular languages is identifiable in the limit from positive data alone" | result |
| 27–29 | "L\* has membership queries and counterexamples" | tool |
| 36–39 | "CFG equivalence is undecidable, so the Minimally Adequate Teacher that makes L\* work one rung down has no implementation here" | result |
| 40–45 | "**Angluin's approximate-fingerprints result.** For nondeterministic finite acceptors, context-free grammars, and DNF/CNF formulas, an adversarial oracle can answer every equivalence query with a counterexample that eliminates only a superpolynomially small fraction of the class" | result |
| 54–59 | "Gold, Angluin and everything built on them are statements about learning a *class*" | result |
| 61–68 | "Curley and Harang's demonstration … URIs are context-free in general — RFC 3986 bounds neither the length nor the structure … no **finite thickness** … **infinite elasticity**" | result |
| 69–71 | "Kearns and Valiant close the probabilistic escape as well — PAC-learning DFAs is cryptographically hard, reducible to the Diffie-Hellman assumption" | result |
| 73–76 | "A three-layer character LSTM then learned the URIs of one Apache server … about 95% against a Bayes ceiling near 99.7%, rising to roughly 99% once response codes were grouped, and compressed generatively to 0.564 bits per character where the character-frequency baseline is 3.76" | figure |
| 89–95 | "A pattern learner cannot produce a pattern longer than the shortest string in its input … regular patterns, where each variable occurs once, give regular languages with polynomial membership, while general patterns give an NP-complete membership test" | result |
| 97–100 | "**Automaton learning** — L\*, LearnLib, Tomte" | tool |
| 109–111 | "Finite-state machines can be extracted from a trained network" | result |
| 113–119 | "Started from the string `hello` against libjpeg, AFL produces recognizable JPEG structure" | result |
| 121–128 | "the Arlington PDF model (`github.com/pdf-association/arlington-pdf-model`) was extracted semi-automatically from the tables in the ISO source document and then manually checked, and covers roughly 514 objects and 3,551 keys with about 40 predicates" | figure |
| 133–136 | "Validating it against a corpus finds three different things at once … In the PDF case a requirement that essentially no writer honoured was resolved by changing the standard" | result |
| 137–140 | "The PDF work evaluated a purpose-built DSL with editor support and rejected it for tab-separated text, because `grep`, `cut` and a ten-line script were how researchers actually queried the model" | result |
| 145–147 | "this is months of expert time … the model needs an owner or it drifts out of step" | result |
| 173–177 | "Curley and Harang measure against the Bayes error rate rather than against 100% … in 221 of their 471 misses the identical novel URI appeared under both a normal-request and a bad-request label, the deciding information having been in cookies" | figure |
| 198–204 | "Aldous and Might's non-interference work … on their largest analysed application it proved no flow existed for 62.5% of source/sink pairs under a context-insensitive analysis and 73.7% under a context-sensitive one" | figure |
| 204–207 | "The more precise analysis was also the *faster* one, because precision shrank the state space faster than it added cost" | result |
| 207–210 | "the analysis became tractable only once the extra bookkeeping was lifted out of the state space and run over the finished graph afterwards" | result |

## references/json-format.md

| line | fragment | kind |
|---|---|---|
| 4–5 | "close to what the langsec literature recommends for exchanging recursive structures — context-free, no stronger" | design |
| 16–17 | "RFC 4627 required a top-level object or array; RFC 7159 and RFC 8259 permit a bare scalar. ECMA-404 is a separate document" | standard |
| 64 | "a canonicalization scheme such as JCS (RFC 8785)" | standard |
| 99–101 | "Seriot's *Parsing JSON is a Minefield* and the accompanying JSONTestSuite catalogue where dozens of parsers accept, reject, and crash differently on the same inputs" | tool |

## references/lua-idioms.md

| line | fragment | kind |
|---|---|---|
| 64–71 | "Costin's example is a one-character mutation of a correct HTML escaper: every key in the replacement table gains a leading space … `htmlescape` returns its argument untouched" | result |
| 161–173 | "server-side Lua arrives through at least four distinct hostings, each with its own tainted-source API" — `ngx_lua`/OpenResty, `mod_lua`, CGILua, Lua-WSAPI, with per-hosting sources and sinks | design |
| 181–186 | "**Lua Pages** … `cgilua.handlelp(name)` *executes* the named page" | design |
| 189–193 | "`ngx.req.get_uri_args()`, `get_post_args()`, and `get_headers()` each stop at 100 entries by default and **truncate silently** on older versions" | figure |

## references/multipart-format.md

| line | fragment | kind |
|---|---|---|
| 43–46 | "**RFC 2231 / RFC 5987 continuations and encodings.** `filename*=UTF-8''...` coexists with plain `filename=`, and when both are present implementations differ on which wins" | standard |

## references/parser-combinators.md

| line | fragment | kind |
|---|---|---|
| 9–10 | "The slogan from the Hammer/DNP3 work … **start with a grammar, stay with a grammar**" | term |
| 13 | "Hammer, nom, Parsec or any other descendant of parsing expression grammars" | tool |
| 26–27 | "the same class of bug hid in Nginx for eleven years" | figure |
| 28–32 | "the property Rusticata leaned on — AFL against individual parsing functions rather than the whole program, and the interesting targets were the fragmentation and depth-parsing functions rather than the entry point" | result |
| 50–54 | "nom-style parsers return *slices of the input*" | tool |
| 55–59 | "nom's `IResult` has three states — done, error, and incomplete-with-a-needed-amount" | tool |
| 60–65 | "in TLS, the ServerKeyExchange parameter type depends on the ciphersuite from the ServerHello. The honest treatment is an explicit parser context associated with the connection" | design |
| 73–76 | "Fuzzing the DNP3 Hammer parser found resource exhaustion driven by length fields, and directed tests found an integer overflow in count fields" | result |
| 87–97 | "Bogk and Schöpl's Coq parser puts a dependent pair in the result type" + the `parser` definition + "`sequential` composes two such proofs by transitivity" | design |
| 101–104 | "**No parser for the empty string is expressible.** … this is provable in a few lines" | result |
| 105–108 | "**`many` is one-or-more, never zero-or-more.** … Every such construct in their PDF subset had an equivalent form" | result |
| 120–125 | "Their cyclic-reference PDF … came out of failing to show that `many` terminated over indirect object references" | result |
| 129–138 | "The most transferable finding from the DNP3 work … DNP3's application layer looks context-free when written as `AppHdr (ObjHdr Object*)*` … those constraints … live in prose Notes sections" | result |
| 147–149 | "Named obstacles, from the same work … packet lengths, object counts, syntactic error handling, and complex relationships among header fields" | result |
| 151–160 | "the DNP3 link layer shows a technique … generate a parser for each block size in the format's finite range — 1 to 16 CRC'ed blocks, extended to cover 0–255 — and dispatch on the length field" | design |
| 165–166 | "Parsley (SRI and Dartmouth, LangSec 2020), DaeDaLus (`github.com/GaloisInc/daedalus`), Nail, PADS, DFDL, Kaitai" | tool |
| 171–181 | "Parsley is a PEG core with an attribute grammar over it and a constraint system on top … the expression sublanguage is total by construction … the grammars are L-attributed" | design |
| 183–192 | "Parsley's `scan` primitive … is also flagged by the compiler as creating polyglot potential" | design |
| 194–200 | "The Parsley pipeline has the generated parser annotate its result with grammar metadata that a small, grammar-independent verifier can re-check" | design |
| 202–208 | "a Haskell specification of PDF's pre-DOM staging beside a production parser informed by it; an ACL2 parser and semantic validator beside the operational C, both generated from the same metalanguage expressions" | design |
| 214–219 | "The published PDF pre-DOM specification omits its own primitives and says so; the ACL2 parser skips the header check and never parses objects the cross-reference table does not mention" | result |
| 227–233 | "The pragmatic argument from the VLC and Suricata work … Parsers are a good rewrite target precisely because they are boring" | result |
| 238–241 | "Cloudbleed was a parser bug in an HTML parser that *was* built with a generator (Ragel)" | result |
| 249–256 | "The Rusticata TLS parser keeps `version` as a `u16` rather than an enum and exposes `get_version() -> Option<TlsVersion>`" | design |
| 258–265 | "ELFbac, in the DNP3 work, enforces the recognizer boundary with intra-process memory isolation keyed to ELF sections"; "seccomp strict mode permits no allocation at all" | design |
| 271–278 | "stack traces through a combinator tree are close to unreadable"; "Generic result representations blow up packed structures"; "nom benchmarks in the same range as hand-written C" | result |

## references/pdf-format.md *(already has a `## Sources` section)*

| line | fragment | kind |
|---|---|---|
| 8–10 | "ISO 32000-2:2020 runs about a thousand pages with roughly 5,900 normative 'shall' statements, and pulls in 80 normative references" | figure |
| 16–26 | "Tullsen, Harris and Wyatt's staging of everything before DOM validation — *pre-DOM*" + the six stages | design |
| 34–43 | "`%PDF-x.y` need not be at offset zero"; "The search windows are folklore, not standard … inherited from an old Adobe implementation note" | result |
| 39 | "CVE-2022-25641" (dual `startxref`) | CVE |
| 47–68 | the two cross-reference dialects, hybrid-reference files, `/Prev` cycles, "Merge order is observable" | result |
| 72–76 | "With conventional cross-reference tables there is no field giving the end of an object … PDF is the case where cavity measurement has the most to say" | result |
| 80–89 | "ISO 32000 does not define this at all"; "a PDF tool matching the specification exactly would reject a large fraction of real-world documents" | result |
| 93–104 | "Nine basic object types … explicitly **not** acyclic"; "Generated checks over a SafeDocs corpus turned up an object declaring itself a structure-tree root while carrying every field of a page" | result |
| 108–117 | "roughly 514 objects, 3,551 keys and array elements, and about 40 declarative predicates … Benchmarked against Adobe's proprietary DVA definition it surfaced hundreds of technical differences; run against a corpus of 200,000-plus files it found requirements essentially no writer honoured"; "the cautionary example is a Black Hat talk claiming object streams may self-reference" | figure |
| 121–129 | "PolyDoc ran nearly 59,000 real-world files through Caradoc, mutool, poppler and pdf-parser under `bpftrace` … only 22 produced no error from any tool, and only one of those carried malware labels"; "the 'cryptominer' family in that corpus was a PDF header followed by a Windows PE" | figure |
| 133–141 | "**Ten stream filters** … the Type 4 PostScript calculator subset … the Arlington model tells you what the subset is" | result |
| 142–145 | "**Embedded ICC profiles** carry their own tag table of offsets and lengths, with tag data reuse permitted and alignment requirements that implementations were found not to enforce" | result |
| 148–156 | "A signature is itself an incremental update … Shadow attacks live in this gap" | result |

## references/peg-packrat.md

| line | fragment | kind |
|---|---|---|
| 5 | "Hammer, nom, Parsec and their descendants" | tool |
| 11–16 | "PEG choice is **prioritized** — alternatives are tried left to right and the first success is taken unconditionally" | result |
| 31–36 | "disjointness of two PEGs is not decidable … `e1 / e2` is equivalent to `e1 / !e1 e2`" | result |
| 38–42 | "Sequence distributes into choice on the left but **not** on the right" | result |
| 49–50 | "Ford's example is `a* a`, which can never match any string at all" | result |
| 52–54 | "the formalism calls this the star-loop condition and declares such grammars to handle no input at all" | term |
| 59–64 | "Left recursion is the same class of bug by another route … every top-down scheme shares the limitation" | result |
| 66–73 | "Whether an arbitrary PEG halts on every input — Ford's *completeness* — is undecidable. But there is a decidable structural property, **well-formedness** … computed by a straightforward fixed-point iteration" | result |
| 89–92 | "Ford flags this about his own grammar for PEG syntax: without a final `EndOfFile <- !.`, any file beginning with one valid definition is a 'correct' grammar however much garbage trails it" | result |
| 104–107 | "The syntactic predicates `&e` and `!e` … give the language class closure under **intersection and complement** … `aⁿbⁿcⁿ` is a PEG" | result |
| 114 | "Hammer exposes it as `h_butnot`, `h_difference` and `h_xor`" | tool |
| 128–132 | "**Every PEG parses in linear time.**"; "**Emptiness and equivalence of PEGs are both undecidable.**" | result |
| 142–146 | "Without the memo table the same grammar is worst-case **exponential** … Ford named ANTLR and Parsec as carrying exactly that risk at the time he wrote" | result |
| 150–155 | "Ford measured 301 and 695 bytes of live heap per byte of input for two Java parsers" | figure |
| 157–161 | "the algorithm assumes the entire input is available up front; Ford lists interactive and incremental input as an open problem" | result |
| 163–172 | "Ford is explicit that with frequent state changes the algorithm can degrade to exponential time and space" | result |
| 174–181 | "Ford says this plainly about his own combinator library, and his parser generator avoids it by rewriting `*` and `+` into right-recursive nonterminals that *do* get memoized"; "`h_many`, `h_many1`, `h_sepBy`, nom's `many0`/`many1` and Parsec's `many`" | result |
| 183–188 | "**semantic actions run on paths that are later abandoned.**" | result |
| 190–206 | "Hammer … executed by a choice of backends — packrat by default, plus a regex/RVM engine (`PB_REGULAR`), `PB_LL` with a chosen `k`, `PB_LALR`, and `PB_GLR` — and `h_compile` targets one of them" | tool |
| 210–216 | "It is **bit-oriented** …"; "`h_length_value` expresses a length-prefixed field as a single combinator" | tool |
| 218–222 | "`h_attr_bool` attaches an arbitrary predicate to a parser, and everything inside it is invisible to the backends" | tool |

## references/python-idioms.md

| line | fragment | kind |
|---|---|---|
| 32 | "for CVE-2020-10735 there is a 4300-digit default limit (`sys.set_int_max_str_digits`)" | CVE |

## references/session-languages.md

| line | fragment | kind |
|---|---|---|
| 14–20 | "a protocol state machine is a finite automaton, so … the session language can be recognized exactly, its equivalence to a specification is decidable" | result |
| 22–33 | "a real implementation is **input-enabled** … The session language is the *total* function from (state, message) to behavior" | term |
| 35–41 | "RFC 4253's rule about what may be sent between `SSH_MSG_KEXINIT` and `SSH_MSG_NEWKEYS` … followed elsewhere by a blanket instruction to answer unrecognized messages with `SSH_MSG_UNIMPLEMENTED`" | standard |
| 46–52 | "When Tse and Johnson ran real SSH, SMB, IMAP, HTTP and SMTP sessions through a TCP session parser built from RFC 793, what the captures exercised was the transitions that are supposed to work" | result |
| 55–59 | "RFC 793's ASCII state machine omits the transitions to CLOSED on an in-window RST that the surrounding text requires, and it does not show the three-message FIN-ACK / FIN-ACK / ACK teardown … that Tse and Johnson had to add a transition for" | result |
| 65–87 | the five places a state machine lives — "OpenSSH's `dispatch_fn *dispatch[255]`, rebuilt by `dispatch_set`"; "MIDPSSH shipped this way" | design |
| 91–96 | "That same TCP session parser passed cleanly on IMAP and HTTP captures and failed partway through every SSH and SMB one … the parser's in-window test compared against the unscaled window, so from the eighth packet on it rejected valid data as out of window" | result |
| 113–121 | "the TLS early-CCS and skipped-ServerKeyExchange families"; "The e.dentifier2 internet-banking device could be driven through a sequence of USB commands that skipped the user's physical OK press" | result |
| 130–136 | "Across bank cards, e-passports, SSH, TLS and an internet-banking token, Poll and de Ruiter's finding is that session-machine flaws let an attacker *skip* a step, while the programmable weird machines came from the message-format side — they report never having encountered one arising from a protocol state machine" | result |
| 138–154 | "A TCP session parser written as an omniscient observer has to collapse SYN-SENT and SYN-RCVD into one state … and it needs transitions the endpoints' own diagram does not draw" | result |
| 158–162 | "the L\* algorithm as implemented in LearnLib, sometimes called protocol state fuzzing" | tool |
| 168–171 | "Peach and SNOOZE do this generically, and it has been aimed at SIP, 802.11 and GSM stacks" | tool |
| 182–184 | "Learned TLS machines have ranged from small and readable to sprawling" | result |
| 194–205 | "Tse and Johnson's TCP session parser is the worked example … the cost of needing both `hasSynFlag` and `hasNoSynFlag` as separate predicates" | design |
| 207–211 | "a complete input-enabled state machine is genuinely messy to write down, and state handling interleaves with the rest of the message processing in a way that resists generation from a specification" | result |

## references/shotgun-parsers.md

| line | fragment | kind |
|---|---|---|
| 8–10 | "The definition, from Bratus and Patterson's BruCON 2012 talk and the follow-on work with Hirsch: input data checking and handling interspersed with processing logic. They call it the deadliest of the patterns" | term |
| 14–17 | "The image is a shotgun's spread. Checks are pellets, scattered across the program" | design |
| 19–28 | "A fuzzer finds the white space between the pellet marks; it is a semi-random inverse of defining the valid input language" | design |
| 32–36 | "input → RECOGNIZER → (contract) → PROCESSOR" | design |
| 58–60 | "OpenSSH 3.3 read a response count off the wire, allocated from it, looped reading that many strings, and *then* called the trailing-bytes check" | result |
| 68–79 | "The sharpest single heuristic in the BruCON material: a special case in input-handling code is one of exactly two things" | design |
| 81–83 | "boundaries between layers of abstraction become boundaries of programmer competence" | term |
| 91–96 | "OpenBSD's `ip6_input` runs to hundreds of lines … a layer's *syntax* and its *semantics* are two different abstraction levels" | result |
| 101–112 | "Nginx's HTTP header parser … 2300-odd lines of C, 57 switch statements, 272 single-character case labels, and inside it a chunk-length parse that produced negative signed integers for large hexadecimal lengths (CVE-2013-2028) — the identical bug Apache had in 2002 (CVE-2002-3092). It took eleven years to find" | figure |
| 106–107 | "CVE-2013-2028"; "CVE-2002-3092" | CVE |
| 122–125 | "This was operationalized on Android applications in Underwood's SPW16 paper, which recorded and normalized tainted path lengths per application" | result |
| 127–137 | "Every such tool needs a list of functions it will treat as sanitising … the list is the tool's accept-set" | design |
| 143–154 | the three myths — "The Reddit comment bomb came from an escaping scheme that round-tripped characters through MD5"; "IE8 shipped regex rewriting of server responses to suppress XSS and made safe sites vulnerable" | result |
| 158–161 | "The specimens in these talks were complex software written by experts, with subtle pre-authentication remote-code-execution bugs in core protocol stacks — BIND, OpenSSH, OpenBSD's IPv6 path" | result |
| 193–198 | "Mongrel's Ragel-based HTTP parser turned out to be better than Apache at rejecting bad requests and was deployed in front of it — for a *performance* win"; "Blitzableiter did the same for Flash" | result |
| 206–211 | "That is the IDS lesson, and it is why 'add a WAF' is not this recommendation" | result |

## references/trust-chains.md *(already has a `## Sources` section)*

| line | fragment | kind |
|---|---|---|
| 25–32 | "**a mis-aimed parse does not produce a malformed element for validation to catch; it produces a well-formed element the document does not contain**" | design |
| 42–45 | "ICC permits tag element data to be shared between tags" | result |
| 61–81 | the on-demand versus staged shapes and the grounds for recommending staged | design |
| 86–98 | "every backward scan has three parameters nobody standardizes"; "A bounded window is folklore inherited from an early implementation" | result |
| 100–105 | "A data-definition language has to add an explicit seek or scan primitive to describe it, and the langsec DDLs flag uses of that primitive as polyglot-enabling" | design |
| 107–123 | "*cavities* … Report three numbers … **covered fraction, cavity count, largest cavity**" | design |
| 129–136 | "PDF's cross-reference reconstruction is not defined by ISO 32000 at all" | standard |
| 155–165 | "Four rule shapes cover most of what specifications require of an object graph" | design |
| 167–173 | "mechanically generated checks over a corpus reliably turn up violations nobody seeded, because artifacts with defects of this kind still open and still render" | result |

## references/weird-machines.md

| line | fragment | kind |
|---|---|---|
| 8–11 | "The compact statement from the ICS talk: the hypothesis is that Machine A has a hidden Machine B inside it, and an exploit is proof that Machine B exists" | term |
| 13–18 | "Dullien's account is the one to keep in mind: the set of weird states explodes in the presence of bugs" | result |
| 20–23 | "a programmer believing a constraint on input-derived data holds when it doesn't … creates implicit data flows and unexpected control flows" | design |
| 39–50 | "**Memory** … **Sequencing** … **Branching**" — the three ingredients | design |
| 58–62 | "The Reddit comment bomb: an escaping scheme ran certain characters through MD5 after escaping them once and undid it at the end" | result |
| 63–65 | "Heiderich's CSS-only password extraction: no JavaScript at all. The browser's password manager supplied the loop, SVG elements supplied the conditional" | result |
| 74–79 | "A field naming a type together with a field naming a variation … DNP3's object group and object variation are the standard example" | design |
| 87–89 | "DWARF's unwinding format carries a bytecode with its own stack machine, which is Turing-complete and is executed by the runtime on the error path" | result |
| 96–98 | "page tables and descriptor tables, which have been shown to compute without executing any instructions" | result |
| 128–130 | "A parser that resynchronizes after an error … Resynchronization is a step function for the weird machine" | design |
| 133–138 | "Vanegue's formalisation … A block interrupted partway yields a *prefix* of its instructions; entry at the wrong point yields a *suffix*; and predicated or conditionally executed instructions yield a non-contiguous subsequence" | result |
| 147–151 | "Vanegue's model … a weird machine is a pair of transducers playing a game, in which the attacker's output tape is the program's input tape" | result |
| 168–171 | "One modelling choice from the same paper … keep the input, output and stack languages concrete and the heap symbolic" | design |
| 179–185 | "Vanegue's name for the gap is the **program proof aliasing** problem … a full Curry–Howard correspondence for machine code — which would forbid even harmless optimisation" | result |
| 193–197 | "CompCert's model is byte-level and tracks integer sign … it carries no bit-field algebra, so a 31-bit field cast to and from a 32-bit integer is not something the model describes" | result |
| 198–206 | "Neither first-order predicate logic nor higher-order logic tracks how many times a hypothesis is used or in what order … Linear and affine logics exist for exactly this and no complete resource-aware verification system has been built" | result |
| 251–257 | "it is not settled whether flaws in a *session* language give rise to weird machines in the same way that message-level flaws do" | result |
| 259–265 | "the formal definition admits the case where the weird control-flow graph adds no edges at all and differs from the ordinary one only in the order the existing edges are visited" | result |

## references/xml-format.md

| line | fragment | kind |
|---|---|---|
| 4 | "the format with the most CVEs against its parsers of any in common use — over 500 in the NVD by 2017" | figure |

## Files with no attributing passage

`references/c-idioms.md`, `references/cpp-idioms.md`, `references/java-idioms.md`,
`references/javascript-idioms.md`, `references/perl-idioms.md`,
`references/protobuf-format.md`, `references/reporting.md`, `references/rust-idioms.md`,
`references/shell-idioms.md`, `references/sql-idioms.md`, `references/yaml-format.md`,
`references/zip-format.md`.

These describe language and format mechanics directly; nothing in them points at a named
source, a named result, or a figure taken from outside work.
