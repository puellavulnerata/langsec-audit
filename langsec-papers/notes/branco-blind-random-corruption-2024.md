# branco-blind-random-corruption-2024

## What it is

Rodrigo Branco (Oregon State, Meta) and Shay Gueron (Meta, Haifa), LangSec 2024. A
five-page attack paper on memory encryption deployed without authentication — AMD SME/SEV,
Intel TME/MKTME, ARM CCA, AMD SEV-SNP, Intel TDX, plus the older Xbox, Nintendo 3DS and
Apple SEP cases the authors list from their own earlier survey. The threat model is an
attacker who can read and write DRAM *outside* the encryption boundary: a compromised
cloud provider, a malicious administrator with a debug stub or JTAG, a DMA implant, a
rogue memory controller. Such an attacker reads only ciphertext and, on writing, causes an
unpredictable change to an entire cipher block once the CPU next fetches it — hence
"blinded random block corruption", the class Branco and Gueron introduced at HOST 2016.
The contribution here is a costing argument. The industry defence of unauthenticated
memory encryption is that a ciphertext modification randomizes a whole block and therefore
crashes the system, so encryption implies integrity; the standard cryptanalytic model
borrowed from data at rest prices a targeted corruption at 2^128. Branco and Gueron
observe that the attacker does not need the block, only a field inside it, and that
choosing a block whose other fields are harmless to destroy makes the corruption
survivable and repeatable. The work factor is then the width of the target field. They
exhibit a target family in the Linux kernel and claim 2^32 calls to the corruption
primitive, achievable in under fifteen minutes of wall clock, to make an unprivileged
process root. There is no experimental section, no code and no measured result beyond that
one wall-clock sentence.

## Claims and figures

- The refuted claim is quoted from AMD's memory-encryption paper (Section 1): ciphertext
  modifications "inevitably lead to a system crash, and therefore there is an implicit
  mechanism for authentication." The paper's whole argument is that this is false whenever
  the attacker can pick which block to corrupt.
- The cost gap (Section 2): a naive data-at-rest costing gives 2^128 calls to the
  corruption primitive for AES-128; the actual cost is the width of the target field. A
  32-bit integer costs 2^32 calls, and Figure 2's `unsigned char` costs 2^8.
- Why the gap exists (Section 2): "for data-in-use encryption, the underlying data
  structure sizes are different than the block size of the encryption, and are often much
  smaller." Fetches happen on 128-bit block boundaries and a 512-bit cache line spans
  several blocks, so a variable is decrypted together with its neighbours whatever the
  alignment.
- Three prerequisites are stated explicitly (Section 2): the attacker can locate the
  target structure in memory from platform hardware; the collateral corruption of the
  other fields in the block does not force a crash; and the code path can be exercised as
  many times as the work factor requires.
- The kernel target (Section 2.1) is `task_struct`'s `struct cred`, whose consecutive
  fields are `uid, gid, suid, sgid, euid, egid, fsuid, fsgid`, all `unsigned int` through
  `kuid_t` → `uid_t` → `__kernel_uid32_t`. Because every neighbour of `euid` inside the
  block is another credential of the same task, Figure 3's point is that block alignment
  does not matter: whatever else the corruption randomizes belongs to the attacker's own
  task and does not crash the system. Randomize until `euid` reads 0.
- Locating the target (Section 2.1) is done by the attacker's own unprivileged process:
  spawn and terminate many processes to create "a visible - and predictable - pattern
  change in the memory layout" observable from outside the encryption boundary. Section
  2.2 adds two more locating techniques — generating network traffic against the VM and
  watching the corresponding small structures propagate into DMA buffers, and DRAM row
  side channels (DRAMA) to tell kernel from user memory. Read-only page permissions are no
  obstacle because the write goes to physical memory.
- The vulnerability class is named as a race (Section 1 and Impact): the attacker's
  ability to modify data at any point introduces a TOCTOU condition, and "there is no
  TOCTOU race condition issue using at rest; it only manifests with data in use."
- The primitive analysis (Impact) reuses the notation of the authors' 2018 set-theory
  paper and PaX's RAP property axes. The attacker keeps arbitrary address (AA), arbitrary
  number of times (AN) and at arbitrary time (AT) and loses arbitrary content (AC). The
  recovery is a sixth property the earlier work did not have: **non-obliviousness (NO)**,
  "the ability to notice memory changes, even without knowing what the changes are." AA +
  AN + AT + NO yields AC, and the paper concludes the attacker "achieves full control."
- The paper states that current platforms — ARM CCA, AMD SEV-SNP, Intel TDX — support
  transparent memory encryption "mostly without authentication, or with mechanisms whose
  authentication is so weak that it can not defeat a hardware-based implant as part of the
  threat model." No measurement supports the second clause.
- Deck-only material. The talk supplies the software-side template the paper leaves
  implicit: a `preauth_flag` global consulted before the authentication routine, so any
  non-zero value skips authentication and no control over the plaintext is needed. It also
  argues that memory encryption does not buy obliviousness — an administrator who can
  interact with the machine normally (ssh, fetch a hosted page, touch the login prompt)
  and simultaneously watch which encrypted blocks change can localize structures without
  ever reading one — and it closes with "There is no confidential computing in a general
  purpose platform in 2024," on the ground that the cloud provider is also the hardware
  provider and attestation covers neither a memory interposer nor special commands to the
  memory controller.

## Generalizes

**A transformation stage with no failure mode is not a recognizer.** SKILL.md Step 1
already says this; unauthenticated decryption is the purest available instance. AES in a
chaining mode is a total function on 128-bit strings: it always succeeds, always returns a
block, and has no way to say no. It therefore hands the consumer objects no writer ever
produced — here, a `struct cred` the kernel never wrote. The same shape covers any unwrap
step whose API has no error return: a decompressor that cannot fail, a charset transcoder
with a replacement character, a base64 decoder that skips what it does not recognize.
Adding authentication is exactly the Rule 1 move of shrinking the accepted language from
all 2^128 blocks to the tiny set a legitimate writer produced.

**Cost the attack at the granularity of the target, not the granularity of the
protection.** This is the paper's transferable core. Whenever a protection mechanism
operates on a unit larger than the value it is protecting — a cipher block over a struct
field, a checksum over a record, a signature over a container, an address-space
randomization slide over the one pointer the attacker needs — the naive work factor is the
protection unit's and the real one is the target's. The audit question is small and always
askable: what is the unit of protection, what is the unit of meaning, and which one did
the cited work factor count?

**Repeatability plus a coarse observable converts a blind primitive into a chosen one.**
The attack needs no control over the value written, only the ability to write again and to
tell when the value is the wanted one. That is `weird-machines.md`'s Observables line at
its weakest possible setting — the observable is "something changed" — and it is still
enough. Two audit consequences. First, for any primitive that yields an uncontrolled
value, ask whether failure is silent and whether the attempt can be repeated; silent and
repeatable means the attacker eventually chooses the value. Second, this is the reason a
parser that resynchronizes after a bad element is worse than one that rejects totally:
resynchronization is repeatability, and any distinguishable outcome — an error code, a
timing difference, a crash versus no crash — is the observable that completes the pair.

**Ask what shares the protection unit with a security-critical field.** The attack works
because `euid`'s neighbours inside the block are the same task's other credentials, which
the attacker is content to destroy. Turn that around: for any field that carries a
security decision, ask what else lives in its cipher block, cache line, page, allocation
or record, and whether an attacker would mind that neighbourhood being destroyed. A field
whose neighbours are all expendable is a cheap target; a field packed beside something the
attacker needs intact is an expensive one.

**When a design cites a mechanism as supplying a property, check whether the mechanism's
own specification claims it.** "Encrypted, therefore authentic" is a documented vendor
claim here, and the paper's job is to refute it. The same shape appears in
`jin-ebpf-verification-2024` as a defensive component justified by a substrate guarantee
the same work shows to be unsound. Confidentiality is not integrity, integrity is not
authentication, and authentication is not recognition; each step is separately worth
checking, and the corpus currently collapses the first two.

## Specific

The 128-bit AES block, the 512-bit cache line, and the arithmetic built on them. The
product names — SME, SEV, SEV-SNP, MKTME, TME, TDX, ARM CCA — and the survey of
unauthenticated deployments. `task_struct`, `struct cred`, `kuid_t`/`uid_t`/
`__kernel_uid32_t` and setting `euid` to zero. The fork-and-exit layout-diagnosis
technique, DRAMA row side channels, the VMware debug feature, and the cold-boot and
Thunderbolt-DMA background. The fifteen-minute figure and the insider-at-a-cloud-provider
threat model. None of it transfers to an input-handling audit; only the reasoning above
does.

## Audit actions

- Where SKILL.md Step 1 records that bytes arrived "decrypted", ask which mode. An
  unauthenticated mode is a stage with no failure mode, so the recognizer boundary is not
  there and nothing downstream may assume the plaintext was ever written by a legitimate
  writer.
- Separate the three claims that get run together: confidentiality, integrity and
  authenticity. Where a design skips a check because the data was "encrypted", establish
  which of the three the cipher mode in use actually provides.
- Where any work factor is cited — in a design document, a threat model, a risk acceptance
  — ask what the attacker actually needs. Compare the width of the field that decides the
  outcome against the width of the unit the protection covers, and report the gap when the
  citation counted the latter.
- For any protection that operates on a unit larger than a field, enumerate what shares
  that unit with each security-critical field, and ask whether the neighbourhood is
  expendable from the attacker's point of view.
- For every primitive an audit reports, record two things beyond the primitive itself:
  whether the attempt can be repeated without a fatal outcome, and what the attacker can
  observe about the result. A repeatable primitive with even a one-bit observable should
  be reported as though the attacker controls the value.
- Treat total rejection versus resynchronization as a question about repeatability, not
  only about state hygiene: a recognizer that resynchronizes gives the attacker unlimited
  attempts, and the value it eventually accepts is chosen rather than random.

## Rules

**Rule 2** chiefly, in its "authentication is not recognition" form: recognition is
skipped because the bytes arrived over what the design treats as a protected channel, and
the channel here is the memory bus. **Rule 1** in one narrow sense — an authenticated mode
weakens the language the consumer will accept from every 128-bit string to those a
legitimate writer produced, and the paper is the bill for not doing that. Rule 3 does not
apply. A finding written from this paper alone would be a threat-model or cost-model
finding rather than a language-recognition one; the paper contains no format, no grammar
and no parser, and its LangSec connection is the primitive notation it inherits from the
authors' 2018 work.

## Limits

- No experiment is reported. There is no evaluation section, no platform named for the
  demonstration, no kernel version, no code and no measurement other than the single
  sentence "our experiments suggest that a real-world attacker with these prerequisites in
  hand can achieve 32 bits of work in less than 15 minutes on a wall clock."
- 2^32 is a derived bound, not a measured trial count, and it assumes the corruption
  primitive can be driven at whatever rate makes fifteen minutes plausible; no rate is
  given.
- The attacker required is very strong: read and write access to DRAM outside the
  encryption boundary, plus the ability to locate a specific kernel structure from that
  position. The paper argues this is realistic for a cloud insider; it does not
  demonstrate the access.
- The claim that shipping platforms' authentication "can not defeat a hardware-based
  implant" is asserted, not evaluated. SEV-SNP and TDX integrity and replay protection are
  named and dismissed in one clause. Anyone citing this paper against a specific platform
  is going beyond it.
- One target family is exhibited. Nothing establishes how common blocks are whose
  non-target fields are safe to randomize, in the Linux kernel or anywhere else; the
  paper's "an entire family of such targets" refers to the adjacent credential fields of
  one structure.
- The locating steps — fork-and-exit layout diagnosis, DMA-buffer observation, DRAMA — are
  described in prose only, with no success rate, no resolution and no experiment.
- The listed `task_struct` and `cred` definitions are from an lxr.free-electrons.com
  snapshot of an unstated kernel version; the surrounding field layout is what the attack
  depends on and it is not a stable property.
- Out of scope entirely: any defence short of hardware authentication. The conclusion is
  that "a real-world solution to this real-world hardware problem needs to be in
  hardware," and no software mitigation, layout change, or detection approach is
  evaluated.

## Existing coverage

- SKILL.md Step 1 already requires recording what happened to the bytes before the code
  saw them, names "decrypted" in that list, and already states that "a stage with no
  failure mode is not a recognizer, and it hands the next layer objects no sender ever
  sent." Unauthenticated decryption is the sharpest instance of that sentence in the
  corpus.
- SKILL.md Step 3 and `format-design.md`'s "Authentication is not recognition" already
  cover recognition skipped because the message "arrived over an authenticated or
  encrypted channel." The increment is that *encrypted* and *authenticated* are two
  different things and the corpus currently states them as one phrase.
- `grammar-classification.md` already carries "sign exactly the bytes that get parsed, and
  parse exactly the bytes that were signed" and the checksums-over-a-subset red flag. The
  granularity argument here is the same relation with the units transposed: the protected
  unit is larger than the meaningful one rather than smaller.
- `weird-machines.md`'s report template already requires Observables and already
  distinguishes a machine that can be programmed adaptively from a blind one; its
  structural fix list already ends with "reject totally at the first error rather than
  resynchronizing." This paper supplies the extreme calibration for both — a one-bit
  observable plus unlimited retries is control.
- `branco-set-theory-exploits-2018` already records the AA/AC/AO/AN/AT axes and the
  judgement that the five-axis checklist is the only salvageable part of that paper.
  Non-obliviousness is a sixth axis from the same authors and the only genuinely new item
  this paper adds to that checklist.
- `jin-ebpf-verification-2024` already records the shape "a defensive component justified
  by a property of its substrate that the same work shows to be unsound."
- Nothing in the tree covers: cipher-block granularity versus field granularity as a
  costing question; repeatability plus a coarse observable as the pair that converts a
  random primitive into a chosen one; or the co-location question about what shares a
  protection unit with a security-critical field.

**Verdict: clears the bar narrowly.** There is no parser, format or grammar in the paper,
and most of what it says the corpus already says. Three things are worth carrying: the
granularity-of-costing question, the repeatability-plus-observable pair, and the
distinction between encrypted and authenticated that the corpus currently runs together.
Each is a sentence or two, and none of them needs the memory-encryption setting to be
stated.
