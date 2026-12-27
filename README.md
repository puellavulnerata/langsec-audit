# LangSec Audit

**Audit input handling as language recognition, not just as a search for bugs.**

`langsec-audit` is a read-only AI agent skill for applying [Language-Theoretic
Security (LangSec)](https://langsec.org/) to real code. It helps an agent reason
about the languages a program accepts, the power of its recognizers, and what
happens when components disagree about the meaning of the same input.

## Why LangSec?

An input-handling vulnerability is often a symptom of a deeper architectural
problem. Fixing one unchecked length or one malformed field may stop a particular
failure while leaving the underlying class of failures intact.

LangSec asks three questions:

- Is the accepted input language no more expressive than necessary, and is the
  recognizer appropriately constrained?
- Is the whole input recognized and validated before the program acts on it?
- Do the components that exchange input agree on its meaning?

This shifts the review from individual defects to the design decisions that
make those defects possible.

## Install

With the [Agent Skills CLI](https://skills.sh/):

```sh
npx skills add puellavulnerata/langsec-audit --skill langsec-audit
```

The installer discovers the skill and lets you select your agent and installation
scope. Installation has been verified with Claude Code and Codex selected.
The skill was developed for Claude Code; behavior and permission enforcement
in other clients may differ.

For a manual Claude Code installation, run the following from the root of a
checkout of this repository:

```sh
mkdir -p ~/.claude/skills
cp -r langsec-audit ~/.claude/skills/
```

The skill lives in the [`langsec-audit/`](langsec-audit/) directory. The separate
research-paper corpus is for maintaining and extending the skill, not required
for an ordinary audit.

## Use it

Ask your agent to audit a specific input boundary, file, subsystem, or repository:

> Perform a LangSec audit of the protocol decoder and the state machine that
> consumes its output. Identify the input languages and trust boundaries,
> check whether recognition completes before processing, and look for parser
> differentials. Report findings and coverage without modifying the code.

Or simply ask for a code review of input-handling code. The skill is designed to
activate when the relevant parser, decoder, or protocol-handling work is
recognized, even if the request does not explicitly mention LangSec.

Useful targets include:

- Parsers, lexers, deserializers, and file-format readers.
- Protocol handlers and state machines driven by untrusted messages.
- Binary formats, length-prefixed messages, TLV, ASN.1/DER, protobuf, JSON,
  XML, and HTTP.
- Trust boundaries where software interprets the structured output of an LLM
  or a tool call, rather than merely relaying it.

The audit is intended to be read-only and reports findings in the conversation.
Review the installed skill and retain appropriate client permissions; a
skill's instructions alone are not a sandbox.

## What makes a LangSec finding different?

Consider a hypothetical service in which an ingress gateway validates a JSON
job request, but the worker independently parses the original request body.
Suppose one parser keeps the first occurrence of a duplicate member and the
other keeps the last.

An ordinary review might concentrate on the correctness of each parser in
isolation. A LangSec review asks whether the composition has a single,
consistent interpretation of the input.

A simplified illustrative finding might look like this:

| | |
| --- | --- |
| **Finding** | Parser differential at the gateway/worker boundary |
| **Rule** | Components must agree on input interpretation |
| **Consequence** | The gateway can validate one job configuration while the worker acts on a different configuration, even though neither parser has a memory-safety defect. |
| **Evidence to establish** | Inspect the actual duplicate-member policies and compare the results of both recognizers on the same input. Distinguish an observed disagreement from a hypothesis. |
| **Local fix** | Reject duplicate members consistently at the boundary. |
| **Structural fix** | Define the accepted message language, validate it before dispatch, and pass an unambiguous validated representation to downstream consumers. |

The point is not merely to find another malformed request. It is to identify
the design that permits conflicting interpretations, and remove that class of
failure. This is an invented example, not a reported vulnerability in a real
project.

## How it works

The workflow starts by establishing the scope, attacker-controlled inputs, and
trust boundaries, then works through seven stages:

1. Inventory the input languages.
2. Classify their grammars and recognizers.
3. Check recognition before processing.
4. Examine the session language and valid transitions.
5. Look for parser differentials.
6. Identify potential weird machines — unintended computational behavior
   exposed through the system's inputs and states.
7. Review implementation-language idioms and library behavior.

The [reporting guide](langsec-audit/references/reporting.md) distinguishes
what was examined from what was merely identified, observed findings from
hypotheses, and local fixes from structural fixes. An unexamined subsystem
should never be mistaken for a clean one.

## Research and maintenance

The skill draws on the LangSec research literature, including work on formal
language theory, shotgun parsing, parser differentials, and weird machines.

| Path | Purpose |
| --- | --- |
| [`langsec-audit/SKILL.md`](langsec-audit/SKILL.md) | The audit workflow and routing instructions |
| [`langsec-audit/references/`](langsec-audit/references/) | Topic, format, and implementation-language guidance loaded on demand |
| [`langsec-audit/bibliography/`](langsec-audit/bibliography/) | Source and claim-verification records |
| [`langsec-audit/evals/`](langsec-audit/evals/) | Prompt-based regression evals for framing and coverage |
| [`langsec-audit/tasks/`](langsec-audit/tasks/) | Maintenance procedures |
| [`langsec-papers/`](langsec-papers/) | Research corpus used in maintaining the reference material |

The [skill's own README](langsec-audit/README.md) contains further information
about its layout, installation, citation practices, and evals. The current
evals are prompt-and-expectation pairs, not runnable vulnerability fixtures.

For more about the underlying research, see [langsec.org](https://langsec.org/).

## Contributing

Useful proposals include source-backed improvements to the audit method,
additional format or language-specific guidance, and evals that expose gaps in
the skill's reasoning. When reporting a problem, include a minimal,
non-sensitive example and explain what the audit missed or misclassified.

## Licence

The skill is authored by [Andrea Shepard](https://github.com/puellavulnerata)
and licensed under the [BSD 2-Clause licence](langsec-audit/LICENSE).
The licence covers the skill; consult the original sources for the reuse
terms of third-party research papers and slides.
