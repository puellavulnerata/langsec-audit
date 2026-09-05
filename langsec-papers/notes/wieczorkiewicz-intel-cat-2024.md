# wieczorkiewicz-intel-cat-2024

## What it is

Pawel Wieczorkiewicz (Open Source Security Inc.) with Rodrigo Branco and Ben Lee (Oregon
State), "On the Effectiveness of Intel's CAT as a Side-Channel Mitigation Technology",
LangSec / IEEE SPW 2024. A microarchitectural security paper with no input format, no
grammar, no parser and no recognizer anywhere in it. Intel's Cache Allocation Technology
partitions the ways of the last-level cache among classes of service; it was proposed as a
last-level-cache side-channel mitigation in the CATalyst work, and later papers cited it
as if that were established. Meanwhile Yan et al.'s "Attack Directories, not Caches"
showed a cross-core side channel that works on non-inclusive caches by evicting entries
from the *cache directory* rather than from the cache data array. The authors reproduce
Yan et al.'s attack, port it to a harder and more realistic setting — two Xen guest VMs
with no shared memory and no shared cores — turn CAT on, and show the covert channel still
works at unchanged quality and bandwidth. Intel confirmed to them that CAT is not intended
as a side-channel mitigation.

## Claims and figures

- **The reproduction under CAT** (Section III-F). CAT was configured through Xen's
  Platform Shared Resource control, giving the receiver VM 7 of the LLC's ways (CBM
  `0x7f0`) and the transmitter 4 (CBM `0x00f`) on a socket with a 33,792 KB L3 and an
  11-bit capacity bitmask, so the two occupied disjoint ways. The eviction-set generation
  algorithm broke at first — CAT had changed the effective LLC associativity from 11 to 7
  for the receiver and 11 to 4 for the transmitter — and worked once the associativity
  parameters were corrected. Generation ran 10–20% slower under partitioning, but both VMs
  could generate simultaneously because the partitioning shielded them from each other's
  noise. The covert channel was then established with "the same quality and bandwidth
  characteristics as the one without CAT partitioning."
- **Why CAT cannot help** (Section III-F). CAT partitions ways of the cache *data* array.
  The directory attack does not need access to the victim's ways; it triggers cross-core
  private-cache-to-LLC evictions that land in the attacker's own partition, where they are
  observable.
- **The root cause, quoted from Yan et al. and confirmed** (Section III-D): "the directory
  associativity is smaller than the sum of the associativities of the caches that the
  directory is supposed to support." On the reference system the directory's private-cache
  associativity is 12 and the LLC's is 11, against an L2 associativity of 16.
- **Attack mechanics** (Sections III-A, III-D, Appendix). 2 MB huge pages expose the low
  21 address bits and therefore all the cache-set index bits, which is what makes
  eviction-set construction tractable. Roughly 12 eviction-address accesses evict a line
  from the private cache to the LLC; roughly 21 evict from the LLC to DRAM. Private-to-LLC
  eviction costs 100–200 cycles against 300–400 for a DRAM round trip, so the attack uses
  the cheaper one and samples faster. Priming needs at worst LLC associativity plus L2
  associativity accesses (11 + 16 = 27). Receiver and transmitter each issue 7 to 16 cache
  accesses per bit; 7 was the empirical minimum for a signal and 16 was reliable.
- **Covert-channel bandwidth** (Table I). At a transmitter resolution of 20,000 cycles, 3%
  error and 15 Kb/s; 10,000 cycles, 4% and 30 Kb/s; 5,000 cycles, 40% and 60 Kb/s. The
  basic implementation is described as reaching about 50 Kb/s.
- **Testbed**: Intel Xeon Platinum 8175M (Skylake) at 2.50 GHz with 24 slices, Xen 4.12.1
  under SUSE Linux Enterprise 15, guests running the Kernel Testing Framework.
- **The recommendation** (Section IV): CAT should be used for performance and not as a
  side-channel mitigation; a general defence against directory attacks is still open, and
  the only stated option is marking memory holding secrets uncacheable.

## Generalizes

Nothing about input languages, recognizers, or composition of parsers. Two observations
are general to security work but not to this skill's subject:

**A mitigation credited by analogy accumulates dependents.** CAT was suggested as a
directory-attack countermeasure because something *like* it could partition the directory;
subsequent papers cited it as a reason to look elsewhere for attack surface, and
deployments would have relied on it. The paper's real contribution is measuring a claim
that had been repeated rather than tested. That is a citation-hygiene point about
mitigations, and the corpus's reporting discipline already says to distinguish a
mitigation that removes a capability from one that only prices it.

**Partitioning a resource changes a parameter of the attack, not the attacker's
capability.** Enabling CAT altered the associativity the eviction-set algorithm assumed
and broke it until the constant was updated. A defence whose effect is to change a number
the attacker reads out of the hardware is a speed bump with a documented fix.

Neither is worth a line in a reference file the skill loads.

## Specific

Everything else, and it is the bulk of the paper: Intel's cache hierarchy and CAT/CMT
feature set, inclusive versus non-inclusive LLCs, directory snooping, eviction and
congruent set construction, huge pages as a way to recover physical address bits, the
`check_conflict` functions in Listings 1 and 2, the Xen PSR configuration, and every
number above. All of it is a property of Skylake-generation Intel server parts and the Xen
version tested.

## Audit actions

None that this skill's steps would produce. The paper contains no input format to place on
the Chomsky ladder, no recognizer boundary to locate, no second parser to differential
against, and no weird machine in the sense `weird-machines.md` defines — the covert
channel is a deliberately constructed communication primitive between two cooperating
processes, not latent computation reached through an input language. An auditor could take
from it only the general caution that a hardware isolation feature should not be credited
in a threat model without a citation to a measurement, which is not a LangSec finding.

## Rules

None. Nothing in the paper bears on the weakness of an input language, on whether
recognition completes before processing, or on whether two components agree about what a
byte string means. The work appeared at LangSec, which is the whole of its connection to
the subject.

## Limits

- One microarchitecture (Skylake server), one CPU part, one hypervisor version, one guest
  kernel. No AMD part, no later Intel generation, no other partitioning technology.
- The negative result is about CAT specifically. It does not establish that cache
  partitioning in general is ineffective, and Yan et al.'s suggestion — partitioning the
  *directory* — remains untested because no shipping part implements it.
- No mitigation is proposed or evaluated. The one defensive suggestion, marking secret-
  holding memory uncacheable, is cited and not measured.
- The covert channel is a channel between two cooperating parties, not a demonstrated
  extraction of a secret from an unwitting victim; the paper does not recover a key or any
  other real secret.
- The error rate at the highest bandwidth setting is 40%, so the usable figures are 15 and
  30 Kb/s rather than the 50–60 Kb/s the text and table respectively suggest.
- The claim that the directory shares the LLC's set/way parameters and hash is stated in a
  footnote as an assumption, since the implementation is proprietary.
- "Intel confirmed our conclusion" is reported in the acknowledgments with no document
  behind it.

## Existing coverage

- Grep returns no hits for `side-channel`, `covert channel`, `cache`, `microarchitecture`
  or anything adjacent anywhere in `langsec-audit/references/` or `SKILL.md`. That is not
  a gap: the skill's scope is input handling as language recognition, and this material is
  outside it by construction rather than by omission.
- `weird-machines.md` is the nearest file by subject matter — it discusses computation
  reached through mechanisms nobody designed as programmable — and its calibration section
  explicitly warns against stretching the term. A timing channel between two cooperating
  processes is not an instance of it, and citing this paper there would cost the file
  credibility for exactly the reason that section names.
- [[branco-set-theory-exploits-2018]] is the corpus's other paper from this author group
  and reached the same conclusion for the same reason: correct work about
  memory-corruption and hardware mitigations, with no input language anywhere in it.

**Verdict: does not clear the bar, and by a wide margin.** No audit question, no grep, no
measurement and no recommendation from this paper survives into an audit of input-handling
code. It should be cited nowhere.
