# walker-nv-2020

## What it is
David Walker's LangSec 2020 keynote (57 slides) on NV, a language for modelling and
verifying network control planes, joint work with Nick Giannarakis, Devon Loehr, Tim Thijm
and Aarti Gupta at Princeton with Ryan Beckett (Microsoft) and Ratul Mahajan (UW). The
problem is that router configurations are large, distributed, low-level, multi-vendor and
written in ad hoc dialects, and that misconfiguration produces outages and route hijacks.
The approach has two halves: model every vendor dialect uniformly as a routing algebra so
one analysis serves all of them, and then make the analysis scale by abstract
interpretation over that algebra. This is network verification, not input handling; it
appears at LangSec as an instance of language-based security applied to a domain the
workshop does not usually cover.

## Claims and figures
- The uniform model is the routing algebra of Griffin (2002) and Sobrinho (2005): a
  topology `(V, E)` plus an algebra `(S, ⊕, f, init)`, where `S` is the set of routes
  (protocol messages), `⊕ : S → S → S` merges two routes by selecting the preferred one,
  `f : E → S → S` transfers a route across an edge, and `init : V → S` gives each node its
  initial route. A solution is a labelling where further propagation causes no change.
- The idealized-BGP instance: `S = {∞} ∪ {(preference, path, set of tags)}`, `⊕` selects
  the higher preference and shorter path, `f` appends the source to the path and adjusts
  preference and tags per configuration.
- The complaint against vendor configuration languages, stated as a four-way contrast:
  they are ad hoc, non-uniform, non-compositional and complex, with **23+ commands to set
  protocol fields**, where NV is standard, uniform, compositional and concise with **one
  command to get a record field**.
- NV is a small functional language: node and edge declarations, record types for routes,
  `init`, `f` and `merge` functions, a `solution` expression, and `assert` on a property
  of the solution. `symbolic` declarations introduce unknowns — an unknown route from a
  neighbouring AS, or an unknown failed edge — turning a simulation into a verification
  question discharged by Z3. Two worked properties: can a peer hijack a network's prefix,
  and is the network fault-tolerant to one link failure.
- More realistic models are records of per-protocol records — OSPF with administrative
  distance, weight, area type and area id; BGP with administrative distance, local
  preference, AS-path length, communities and origin — with the routing information base
  as a dictionary from IPv4 prefix to RIB entry.
- The scaling problem is stated with a graph: existing control-plane simulators and
  verifiers (CBGP, Batfish, ARC, Minesweeper) run to hundreds of seconds at 600–700
  routers with 32GB of RAM, against a large modern datacenter of 10,000; and AWS grew 228×
  in a decade.
- Abstract interpretation over the routing algebra replaces concrete route values with
  abstract ones — for a reachability property, tags abstracted to true / false / `*` and
  `pref × path` abstracted to length — and merges lift to the abstraction. On the
  datacenter example this takes the analysis from **n²√n to n√n**.
- Evaluation on synthetic datacenters: concrete simulation time grows to about 90 seconds
  at 500 routers while abstract stays flat near zero, for verifying all-pairs
  connectivity.
- Evaluation on **127 production networks at Microsoft**, running BGP, OSPF, connected and
  static routes with redistribution, custom preference, tags, regex filters and ACLs, at
  **1K to 100K lines of configuration per device** and **10 to 1000 routers** per network:
  **half the networks see more than 50× speedup** over concrete simulation, and speedup
  grows with network size. On precision, the abstraction **proves reachability for all
  destinations in 95% of networks**, and for the remaining 5% proves it for the majority
  of destinations.
- Closing conjecture: researchers solved stateless data-plane verification around
  2008–2014 and will solve basic control-plane verification around 2014–2023.

## Generalizes
The transferable observation is one the corpus already makes in other words: where many
implementations speak dialects of one conceptual language, the tractable move is to
compile them all into a single uniform description and reason there, not to write an
analysis per dialect. NV is that move for router configurations, as an ASN.1-to-ILS
staging or a data-definition language is for wire formats. Walker's version adds the
honest cost: the uniform model is an *idealization*, and its fidelity to each vendor's
actual behaviour is assumed rather than proved.

The other portable point is a calibration on what an incomplete abstraction reports. The
95%/5% split is a sound over-approximation failing to prove something, not a
counterexample: the 5% are networks where the abstraction lost too much, not networks that
are broken. That is the same distinction `grammar-inference.md` already draws between
over- and under-approximating analyses, and this is a clean instance of it with numbers.

## Specific
Everything else. Routing algebras, BGP route attributes, route hijacking, link-failure
tolerance, the datacenter topology that makes the abstraction pay, the multi-terminal BDD
representation of prefix dictionaries, and the Microsoft measurements are facts about
network control planes. The n²√n → n√n complexity result depends on the datacenter's
specific symmetric structure.

## Audit actions
Effectively none for an input-handling audit. Two marginal ones, offered without
enthusiasm:
- Where a system's behaviour is determined by configuration written in a vendor dialect,
  the configuration is an input language with a grammar and a recognizer, and a
  fall-through such as the `default permit` in the talk's route-map is a default-allow
  decision of the kind `filters-and-detectors.md` treats. That is a real observation, and
  it is not what this deck is about.
- When a report cites a sound analysis's coverage, distinguish "proved for 95%" from
  "found a problem in 5%", and say which.

## Rules
Rule 3, at a stretch: the property being verified is that independently configured routers
converge on the routing outcome the operator intended, which is components agreeing about
the meaning of the messages they exchange. The talk does not frame it that way and the
mechanism — a fixpoint over a routing algebra — has nothing to do with recognizers.

## Limits
The verification is of a *model* of the control plane, not of router firmware: NV models
protocol behaviour and configuration semantics, and nothing in the deck establishes that
the model matches any vendor's implementation. It covers control plane only, not the data
plane. The properties demonstrated are reachability and single-link fault tolerance. The
symbolic-unknown technique is discharged by Z3 and the deck gives no figures for how it
scales, only for simulation. The 50× and 95% figures are for one company's 127 networks
and one property class; they are not a base rate for network configuration generally.
Nothing here is about parsing, message formats, or attacker-supplied input to a program.

## Existing coverage
Nothing in `references/` covers routing, network configuration, or control-plane
verification, and nothing should — the skill's scope is input handling at a trust
boundary. The two ideas that do overlap are already present and better sourced elsewhere:
`grammar-inference.md` has the over- versus under-approximation distinction, including
Aldous and Might's percentage-of-pairs-proved framing, which is the same shape as the 95%
result; and the compile-many-dialects-to-one-description move appears in
`parser-combinators.md` (data-definition languages) and in the ASN.1 staging material.
This keynote clears no bar. Its numbers are not usable in an input-handling audit and its
method does not change one.
