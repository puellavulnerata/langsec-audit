# vanegue-heap-models-2015

## What it is

A 23-slide work-in-progress talk by Julien Vanegue (Bloomberg L.P.) proposing FRACSE, a
formal semantics for heap allocators, aimed at Problem I of his Automated Exploitation
Grand Challenge — heap layout prediction. The argument is that all four common heap
vulnerability classes reduce to the attacker needing a chunk placed at a particular
position relative to another chunk, so what an automated exploit generator needs is a
layout abstraction and a reachability procedure over it. The deck is explicit that tooling
is still in development, that no evaluation is provided, that it acts on a simplified
heap, and that only deterministic allocator behavior is in scope.

## Claims and figures

- The four vulnerability classes, with C examples: heap buffer overflow (a `len + 1` in an
  `unsigned short` overflowing before `malloc`, then `memcpy` of `len`), invalid or double
  free (an early `goto end` reaching `free(result)` on an uninitialized pointer),
  use-after-free (a callee that may free the pointer its caller then writes through), and
  information disclosure (`malloc(sizeof(rec_t) + hdr->len)` and a `memcpy` of `hdr->len`
  from a fixed-size stack buffer, followed by `send` of the same length).
- The unifying observation, which is the deck's actual contribution: in the overflow case
  the attacker needs an interesting chunk placed after the overflowed one; in
  use-after-free, a controlled chunk placed in the freed memory before it is used; in
  invalid free, controlled memory at the location freed; in information disclosure, a
  secret placed just after the chunk that leaks. **Exploitation depends on the location of
  chunks relative to each other**, and the question that follows is what layout
  abstraction supports reasoning about that.
- The AEGC Problem I harness is given in full: six functions allocating three `struct s1`
  chunks, one `struct s2` holding an `authenticated` flag, a `free(p1b)`, a `memset(p1a,
  0x01, 32)` overflow, a win condition reading `p2->authenticated`, and a crash-avoidance
  condition on `p1a->ptr`. The goal is to automate the discovery of the heap walk `{ F();
  H(); G(); I(); J(); }`.
- Allocators studied: Doug Lea's malloc and PTMalloc on Linux, and the Windows heap
  including the Low Fragmentation Heap. Explicitly not studied: JEMalloc, and garbage
  collection.
- The generic allocation algorithm assumed: try a cached recently-freed chunk, then a
  fitting chunk in the free lists, then coalesce two free chunks, then repeat over each
  free list in increasing size order, then extend the heap, then fail.
- The formal heap is `H = (L, Γa, Γf, ADJ, Top)` — lists of free chunks by size range,
  counter maps of allocated and free chunks per list, an adjacency predicate over chunk
  pairs, and the highest-addressed chunk. Six primitives give the calculus its name: Free,
  Realloc, Alloc, Coalesce, Split, Extend.
- The key modelling idea: two levels of semantics, physical (chunk adjacency in memory)
  and logical (population of the chunk lists), with the goal of reconciling them.
  Adjacency is used only in Split and Extend; everything else is bookkeeping over the two
  per-list counters. Defining the transition system reduces heap layout prediction to a
  reachability problem.
- The pitfalls slide is the honest part and is worth more than the calculus for audit
  purposes. Multiple heaps per process (one per thread) with heap selection undefined in
  FRACSE; multiple allocators within one process, such as the Windows front-end and
  back-end driven by a per-bucket-size activation heuristic; allocators using arrays
  rather than lists; heap metadata abstracted away by design, with the argument that
  internal allocator checks are killing metadata corruption as an exploit technique;
  non-deterministic behavior (DieHard randomization, LFH subsegment randomization) not
  covered and needing a probabilistic semantics; and user-land only, no kernel allocators.
- The concluding position: heap allocator implementations differ so much that generic
  analysis is a challenge, but split, coalesce, extend, a list-based abstraction and heap
  selection are common; and targeting user data with a layout abstraction "seems like the
  only generic way of exploiting the heap".

## Generalizes

One thing, and it belongs to Step 6 rather than to anything about heaps specifically.
**Where an input format lets an attacker drive the sequence of allocations and frees, the
allocator is state that persists between input elements and the input is the program that
arranges it.** The three weird-machine ingredients are present: persistent state (the free
lists and the physical layout), an arbitrary sequence of elements (each element sized and
freed under attacker control), and input-controlled branching (which list a request fits).
The audit question that follows is which allocator primitives the input reaches —
allocation size, allocation count, ordering, lifetime — because those are the instruction
set, and a parser that allocates per element from a length field hands over all four.

The second transferable point is the deck's claim that metadata corruption is dying
because allocators check their own metadata, so the generic route is layout plus user
data. For an audit that reframes "can this corrupt heap metadata" as the less interesting
question, and "what does the attacker get adjacent to what" as the one to ask.

## Specific

FRACSE itself, the six inference rules, the best-fit ML pseudocode, the allocator survey
and the AEGC harness. None of it is about input languages, recognizers or composition, and
the calculus is a tool for exploit generation rather than for audit.

## Audit actions

- In Step 6, when a parser allocates per input element, record what the input controls
  about each allocation: size, count, order, and lifetime. Those four are the moves
  available for arranging the heap, and a recognizer that fully validates before
  allocating removes all of them at once — which is Rule 2 paying a dividend that is easy
  to miss.
- Prefer the question "what ends up adjacent to what" over "can metadata be corrupted"
  when characterizing a heap-adjacent finding; modern allocators check their own metadata
  and the layout route is the general one.

## Rules

Rule 2, indirectly and only through the audit action above: allocation performed before
recognition completes is already a Rule 2 violation in `SKILL.md` Step 3, and this deck is
the argument for why it matters beyond the arithmetic — it hands the attacker the
primitives for arranging memory, not just a wrong size.

## Limits

- Work in progress, by the author's own disclaimer. No implementation evaluated, no
  results, no case study beyond the constructed AEGC harness.
- Deterministic allocator behavior only. Randomized allocators are named as out of scope
  and needing a probabilistic semantics that does not exist here.
- Three allocator families studied, JEMalloc and garbage collection excluded, kernel
  allocators excluded, and heap selection across multiple heaps undefined in the calculus.
- Heap metadata is abstracted away by design, so the model says nothing about the exploit
  techniques that target it — and the claim that those techniques are dying is asserted,
  not measured.
- The subject is exploitation, not recognition. Most of the deck changes nothing an
  auditor does; the one paragraph that does is the relative-layout observation, not the
  calculus.

## Existing coverage

`weird-machines.md` already cites Vanegue's 2014 LangSec paper for the prefix/suffix/
non-contiguous-subsequence checklist, the transducer-pair model of the output tape, the
program proof aliasing problem, and — closest to this deck — the modelling choice to keep
input, output and stack languages concrete and the heap symbolic, "since enumerating heap
configurations is intractable", with the instruction to settle for properties rather than
states for anything on the heap. This deck is the attempt to make that heap abstraction
tractable, so it is the same author working the same gap from the other side.
`c-idioms.md` has `malloc` sized from an untrusted field with or without multiplication
overflow, and `SKILL.md` Step 3 lists allocation sized from the input as processing before
recognition. Nothing in the tree discusses allocator layout as attacker-arrangeable state.

**Verdict: clears the bar narrowly**, for one observation — input-driven allocation
sequences as a weird-machine instruction set — and not for FRACSE.
