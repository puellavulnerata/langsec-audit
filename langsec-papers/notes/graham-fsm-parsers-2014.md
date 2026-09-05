# graham-fsm-parsers-2014

## What it is

Graham and Johnson's research report attacks a piece of folklore: that finite state
machine parsers cannot be used for real Internet protocols because they are too slow, do
not scale, are not expressive enough, and are painful to write. Their evidence is three
production systems Graham wrote — masscan, an Internet-wide port scanner; robdns, a DNS
server; and an Aho-Corasick string matcher inside masscan — whose parsers are hand-written
DFAs that consume input one byte at a time, sequentially, without backtracking, and are
laid out with the microarchitecture in mind: fall-through instead of branching where the
automaton is linear, a compressed input alphabet so the transition table fits in L1, and
no buffering. The methodological contribution is a lower bound. The inner loop of a
table-driven DFA is one x86 instruction whose next iteration depends on the previous load,
so the floor is the L1 cache hit latency in cycles per byte — which turns "is this parser
fast enough" into a measurement against hardware rather than against a rival
implementation. Scope: a research report with microbenchmarks across six processors, plus
application-level timings for X.509 certificate parsing and DNS zone-file loading. The
authors are explicit that it is not yet a full research project.

## Claims and figures

- Framing (§I): "a firewall ... is precisely a trust-creating parser for Internet
  protocols," and "parsers imbue input with trust." Two requirements follow: correctness,
  so only valid input is blessed, and efficiency, which includes memory as well as cycles.
- masscan (§I) covers the entire IPv4 address space in under 6 minutes at 10 million
  packets per second from one machine, "an order of magnitude faster than alternatives
  such as nmap and Zmap."
- Branch elimination (§III-A): real protocol DFAs are "surprisingly linear," so where a
  state has exactly one valid successor they omit the `break` and fall through to the next
  case. This "take[s] the branch prediction unit out of the equation entirely," keeps
  speculative execution correct, and preserves instruction-cache locality. Table II gives
  pipeline depths as the reason it matters: AMD Bobcat 15 stages, AMD Bulldozer 16–19, ARM
  Cortex-A8 13, Cortex-A9 8, IBM Power8 16, Intel Core 14–19, Intel Silvermont 16.
- Memory (§III-B): masscan bypasses the kernel network stack, taking raw packets directly
  to user memory, which avoids mode switches and the pipeline flush each one costs. It
  "discards all fragmented packets with the understanding that the sending machine will
  just re-send the packets whole," which "allows masscan to parse every frame
  sequentially, without the need to buffer anything: the only memory it must devote to any
  given connection is a few integers indicating its current state in the parser."
- **Per-connection parser state (§III-B, §IV-B).** "Due to using nested state machines,
  our X.509 parser requires 58 bytes per TCP connection to store its current state," plus
  100 bytes to buffer extracted fields. At 10 million concurrent connections that is 580
  MB. "In contrast, the Linux kernel uses in excess of 2 kilobytes per TCP connection —
  not counting buffers for storing packet fragments. masscan is two orders of magnitude
  more efficient in its use of memory."
- Why block parsing is expensive for X.509 (§IV-B): "Certificates are so large that they
  typically cross TCP packet boundaries," so a block parser such as OpenSSL's must
  allocate a large buffer and copy multiple packets into it; SSL may fragment a
  certificate on top of TCP fragmentation, so multiple buffers and many copies are
  involved.
- Aho-Corasick (§III-C): given a set of signature strings the algorithm produces a DFA
  that "recognizes the language of all input strings that contain one or more of the
  search strings within it," which the paper observes "is precisely what intrusion
  detection systems and antivirus software do." masscan uses it to find fields within HTTP
  headers and X.509 certificates. Hand-written parsers were preferred where the matched
  bytes needed further processing, such as converting ASCII integers to binary.
- Input token translation (§III-D): the input alphabet is 256 values but most are unused
  in a valid parse, so the transition table is sparse and evicts useful L1 entries.
  Translating the raw byte to "a tightly-packed space of tokens that are meaningful in
  this particular parse" before the table lookup reduces the table's footprint "by at
  least 50%" for printable ASCII.
- **The lower bound (§III-E).** `state = table[state][c]` compiles to a single x86
  instruction, and unrolled, each instruction depends on the previous load. "Therefore, we
  conclude that the absolute lower bound on parser execution is c cycles per byte, where c
  is the L1 cache hit rate in cycles." The corollary is a budget: if L1 latency is c
  cycles, roughly c instructions of other work — token translation, match checking — fit
  between consecutive table lookups for free.
- Measurements (§IV-A, Table III), six processors, timed with `rdtsc`, Aho-Corasick
  searching for six words in the King James Bible: Intel Westmere 2.13 GHz, L1 4 cycles,
  4.3 Gbps theoretical, measured 4.068 cycles/byte and 4.21 Gbps — within 2% of
  theoretical. AMD Bulldozer 4 GHz, L1 4 cycles, 8 Gbps theoretical, 4.974 cycles/byte,
  6.46 Gbps. Intel Ivy Bridge 2.5 GHz, 5 Gbps theoretical, 5.015 cycles/byte, 3.99 Gbps.
  Intel Sandy Bridge 3.2 GHz, 6.4 Gbps theoretical, 5.033 cycles/byte, 5.07 Gbps. AMD
  Bobcat 1.6 GHz, 4.3 Gbps theoretical, 6.770 cycles/byte, 1.89 Gbps. Intel Atom Cedarview
  1.6 GHz, 4.3 Gbps theoretical, 14.257 cycles/byte, 895 Mbps — "barely 20% of the
  theoretical maximum," attributed to Cedarview being an in-order architecture.
- DNS zone files (§IV-C): the `.com` zone file contains 200 million domains and is over 8
  GB. "BIND can take 2000 seconds to parse and load this file"; yadifa and knot-dns "can
  load it in about 450 seconds." Their prototype loads it in 233 seconds on a 2.13 GHz
  Westmere with a single thread, of which 42 seconds is parsing and the rest is inserting
  into an in-memory database. On a 3.2 GHz Ivy Bridge, their DNS parse takes 35 seconds of
  user time against 103 seconds for `wc` on the same file — a byte-at-a-time protocol
  parser beating the standard word-count utility by a factor of three.
- Future work (§V): they have not yet extracted and compared the parsing routines of
  nginx, Apache, openssl, Yadifa and Knot, and have not quantified the individual
  optimizations. They want a generator that emits DFA parsers tuned to hardware
  parameters.

## Generalizes

- **The rebuttal itself is the deliverable.** "A finite automaton is too slow for this"
  and "an automaton cannot express our protocol" are the objections an audit meets
  whenever it recommends weakening a recognizer or generating one from a grammar. Here are
  measured counterexamples on X.509 over TCP, HTTP headers and 8 GB of DNS zone data, from
  someone whose whole business is throughput.
- **The benchmark to ask for.** For any table-driven recognizer the honest comparison is
  cycles per byte against the machine's L1 hit latency, not against the incumbent
  implementation. That gives an audit a number to request, an upper bound to compare
  against, and a way to convert "fast enough" from an opinion into a measurement. It also
  bounds the argument in the other direction: an implementation already near the floor has
  no headroom to recover by hand-rolling something less legible.
- **Parser state per connection is a measurable structural property.** Bytes of state per
  connection distinguishes a streaming recognizer from a buffering one, and the gap here
  is two orders of magnitude. Where a parser holds kilobytes per connection, ask what is
  being buffered and whether the format requires it.
- **Streaming buys memory and costs the whole-input recognition property.** This is the
  Step 3 hard case seen from the performance side. masscan can stream X.509 because it
  extracts fields for a census; a component that must accept or reject a whole certificate
  cannot draw the boundary in the same place. State the trade rather than the win.
- **A fixed per-connection state budget is a bound on the accepted language.** Fifty-eight
  bytes of nested-state-machine state encodes a maximum nesting depth, so the recognizer
  accepts a bounded-depth subset of the format. The paper presents the number purely as a
  memory result and does not draw this conclusion; an auditor should, and should ask what
  the bound is and what happens at it.
- **Fragment policy is an accept-set decision, not an optimization.** Dropping fragmented
  packets so that no reassembly buffer is needed gives a parser whose accepted language
  differs from that of the stack it is watching. For a scanner that is harmless; for
  anything in the filter or detector role it is the classic evasion gap. The report opens
  by calling a firewall a trust-creating parser and describes IDS requirements, then
  presents fragment- dropping as pure engineering without connecting the two — the
  connection is the audit's to make (`filters-and-detectors.md`).
- **Alphabet compression is a homomorphism on the input alphabet.** Folding 256 byte
  values into a packed token space is safe only if the map is injective on the bytes the
  grammar distinguishes; two bytes sharing a token can no longer be told apart downstream.
  The paper presents the translation purely as a cache optimization and does not raise the
  risk, so treat this as an inference the mechanism licenses rather than a finding of
  theirs.
- **Aho-Corasick states what a signature engine's accepted language is.** A signature
  scanner recognizes "all strings containing any signature as a substring" — regular,
  generated mechanically from the signature set, and therefore comparable against another
  implementation. That is a precise thing to write in a report about an IDS or antivirus
  path, in place of describing it as pattern matching.

## Specific

- The per-processor table, the pipeline depths, `mov ebx[eax+ecx],%eax`, the fall-through
  switch construction, and the King James Bible benchmark.
- masscan's kernel bypass and user-space TCP stack; robdns; DNS zone-file syntax and the
  `.com` load timings.
- The specific figures 58 bytes, 100 bytes, 2 KB, 580 MB. They are the shape of an
  argument, not portable constants.

## Audit actions

- When a team refuses a generated or automaton-based recognizer on performance grounds,
  ask for cycles per byte and compare it to the L1 hit latency of the target machine. Cite
  Westmere at 4.068 cycles/byte against a 4-cycle L1 — within 2% of the hardware floor —
  and the DNS parser that reads the `.com` zone file in 35 seconds of user time where `wc`
  takes
103. If they cannot produce a cycles-per-byte figure, the performance objection is
       untested.
- Measure per-connection or per-artifact parser state. Where it is kilobytes, find what is
  buffered and why; where it is bytes, confirm the code is genuinely streaming and go to
  the next check.
- Where a parser streams, name the property of the format that makes streaming safe, and
  ask what happens when a later element invalidates an earlier one. If the answer is that
  it cannot, get that in writing from the specification.
- Where a filter, detector, scanner or monitor refuses or ignores a construct the
  protected consumer accepts — fragments, an encoding, a nesting depth, a size — enumerate
  the difference. That set is the bypass, and dropping fragments is the oldest member of
  it.
- Where a fixed-size state buffer holds nested parser state, work out the maximum nesting
  depth it can represent and report that as the depth bound of the accepted language.
- Where an input byte is mapped through a lookup table before dispatch, check that the map
  is injective on every byte the grammar treats as distinct.
- Where a signature or pattern engine sits on the input path, describe its accepted
  language as the substring closure of its signature set, and compare it with the
  consumer's language rather than with a list of what it catches.
- Where a recognizer is hand-written as a switch with deliberate fall-through, note that
  the correspondence between the code and the automaton is now implicit; a missing `break`
  is indistinguishable from an intentional one, so the grammar has to live somewhere else.

## Rules

Rule 1 chiefly, from the practical side: this is the evidence an audit needs when it
recommends a recognizer no stronger than the language and is told the weak recognizer will
not perform. Rule 2 appears mostly as tension — streaming, fragment-dropping and partial
field extraction are all ways of not recognizing the whole input, and the paper treats
them as engineering wins without weighing what they cost. Rule 3 through the accept-set
difference the fragment policy creates between a watching parser and the stack it watches.

## Limits

- A research report, explicitly "not a full-fledged research project." The comparison
  against extracted parsing routines from nginx, Apache, openssl, Yadifa and Knot is
  planned, not done, and the individual optimizations are not quantified.
- The measurement that reaches within 2% of the hardware floor is an Aho-Corasick string
  matcher over English prose, not a protocol parser. The protocol parsers are reported
  only as application-level wall-clock times.
- The DNS comparison is against whole-server load times on "similar hardware," and the
  authors say outright: "There is no way to directly compare the parsing efficiency with
  the other DNS servers." The 42-seconds-of-parsing figure is their own instrumentation of
  their own program.
- The benefit does not transfer to in-order cores. On Cedarview the same parser reached
  about 20% of theoretical.
- Correctness is asserted, not evaluated. "Correctness is reasonably straightforward" is
  the paper's entire treatment: no fuzzing, no differential testing against OpenSSL, and
  no statement of which X.509 or DNS constructs these parsers accept or reject.
- The parsers do partial extraction for a census rather than full recognition, so the
  memory comparison with OpenSSL is between components doing different amounts of work.
  The 58-byte figure is X.509 parser state; masscan's own connection tracking is not
  included in it, and the two-orders-of-magnitude claim compares that against the kernel's
  whole per-connection TCP footprint.
- Nothing here argues that a hand-written FSM is safer than a generated one, and the
  paper's own future work is a parser generator. Read as support for the automaton, not
  for writing it by hand.
- The paper says nothing about what happens on rejection, on resynchronization, or on
  error paths — which is where `weird-machines.md` says the entrances are.

## Existing coverage

- `grammar-classification.md` has the ladder with regular languages recognized by a finite
  state machine in linear time and decidable equivalence, and the "Writing the grammar
  down" vehicles. It has no performance material.
- `parser-combinators.md` carries the honest-costs list, including "Sequential
  alternatives are slower than a table dispatch" and nom benchmarking in the range of
  hand-written C, and the scope-the-fix-to-the-parser argument for recommending a rewrite.
  The cycles-per-byte floor would sharpen the same discussion.
- `shotgun-parsers.md` has the closest existing performance argument: Mongrel's
  Ragel-based HTTP parser turned out better than Apache at rejecting bad requests and was
  deployed in front of it for a performance win.
- `filters-and-detectors.md` states the filter/consumer accept-set relation, resource
  limits as policy, and format dispatch — the frame into which the fragment-dropping
  observation belongs. `differentials.md` has the IDS evasion history and matching the
  target's reassembly; `session-languages.md` has the observer's automaton against the
  endpoint's.
- `SKILL.md` Step 3 has the streaming caveat this paper's design tests, and Step 7's
  "resources sized by the input" is the counterpart to its per-connection state
  measurement.
- Not covered anywhere: cycles per byte against L1 latency as the benchmark to demand;
  parser state per connection as a measurement to take; and Aho-Corasick as the statement
  of what language a signature engine accepts.
