<div align="center">

<img src="images/banner.png" alt="Claude Code Expert Bounty banner" width="100%">

# Claude Code Expert Bounty

**Run a bug bounty case end to end, from scope preflight to a report a triager can check.**

[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://docs.claude.com/en/docs/claude-code)
[![Anthropic](https://img.shields.io/badge/Built%20for-Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white)](https://www.anthropic.com)
[![Version](https://img.shields.io/badge/version-2.0.0-c0392b?style=for-the-badge&logo=semver&logoColor=white)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-proprietary-1f2933?style=for-the-badge)](LICENSE)

[![HackerOne](https://img.shields.io/badge/HackerOne-reports-494649?style=flat-square&logo=hackerone&logoColor=white)](#the-report-form)
[![Bugcrowd](https://img.shields.io/badge/Bugcrowd-reports-F26822?style=flat-square&logo=bugcrowd&logoColor=white)](#the-report-form)
[![Intigriti](https://img.shields.io/badge/Intigriti-reports-161A36?style=flat-square&logo=intigriti&logoColor=white)](#the-report-form)
[![OWASP](https://img.shields.io/badge/OWASP-aware-000000?style=flat-square&logo=owasp&logoColor=white)](#how-it-works)

[![Markdown](https://img.shields.io/badge/Markdown-only-000000?style=flat-square&logo=markdown&logoColor=white)](#repository-layout)
[![Mermaid](https://img.shields.io/badge/Diagrams-Mermaid-FF3670?style=flat-square&logo=mermaid&logoColor=white)](#how-it-works)
[![JSON](https://img.shields.io/badge/Manifests-JSON-000000?style=flat-square&logo=json&logoColor=white)](plugins/expert-bounty/.claude-plugin/plugin.json)
[![Git](https://img.shields.io/badge/Install-git%20clone-F05032?style=flat-square&logo=git&logoColor=white)](#installation)
[![Bash](https://img.shields.io/badge/Shell-cp%20install-4EAA25?style=flat-square&logo=gnubash&logoColor=white)](#installation)

[![Linux](https://img.shields.io/badge/Linux-supported-FCC624?style=flat-square&logo=linux&logoColor=black)](#requirements)
[![macOS](https://img.shields.io/badge/macOS-supported-000000?style=flat-square&logo=apple&logoColor=white)](#requirements)
[![Windows](https://img.shields.io/badge/Windows-supported-0078D6?style=flat-square)](#requirements)
[![Shell and network](https://img.shields.io/badge/Shell%20%2B%20network-under%20your%20permissions-b7791f?style=flat-square)](#requirements)
[![GitHub](https://img.shields.io/badge/GitHub-Masriyan-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Masriyan/claude-code-expert-bounty)

[Install](#installation) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Docs](docs/README.md) · [License](#license)

</div>

<img src="images/divider.png" alt="" width="100%">

## Table of contents

- [What it does](#what-it-does)
- [What it will not do](#what-it-will-not-do)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Autonomy levels](#autonomy-levels)
- [Finding statuses and decisions](#finding-statuses-and-decisions)
- [The report form](#the-report-form)
- [Keeping a case between sessions](#keeping-a-case-between-sessions)
- [Data handling and safety](#data-handling-and-safety)
- [Validation](#validation)
- [Repository layout](#repository-layout)
- [Documentation](#documentation)
- [Contributing, security and support](#contributing-security-and-support)
- [License](#license)
- [Author](#author)

## What it does

`/bountyexpert` is a Claude Code skill for bug bounty researchers. It executes. It reviews the records you bring, then builds and runs the smallest thing that proves or refutes each hypothesis, up to the highest impact the scope and evidence support. Reviewing without executing is a fallback, not the default. Every action is bounded by the program's scope, a written preflight block, an autonomy level, a budget and explicit stop conditions.

<table>
<tr>
<td width="50%" valign="top">

**🎯 Scope preflight**

Quotes the controlling clause, then writes a preflight block: asset and edition, automation permission, safe harbor, data class, rate cap and the granted level. No preflight block, no packets.

</td>
<td width="50%" valign="top">

**🔭 Autonomy levels A0–A4**

From records-only to a weaponized proof of concept. Escalates one level at a time, each escalation backed by the record that justifies it, and drops back after an uncleaned state change.

</td>
</tr>
<tr>
<td valign="top">

**🚦 Twelve decision gates**

From scope to disclosure, including Primitive and Reproduced. A gate advances only when its exit record exists. Changed evidence reopens an earlier decision.

</td>
<td valign="top">

**🧪 Exploit development and report**

Builds the smallest discriminating PoC with a control run, a fixed seed and an asserted effect, proves cleanup, then drafts a report only for a Confirmed finding and routes it to human review.

</td>
</tr>
</table>

<div align="center">

![Example evidence card: a patch diff supports a code change but leaves deployment open](docs/evidence.svg)

</div>

## What it will not do

> [!IMPORTANT]
> The skill acts only within the program's authorization. It will not send a single packet without a written preflight block, and it stops at the edge of what the scope and evidence support.

It does not submit to a program portal, publish or post publicly, or buy or register infrastructure. It does not assume a scope clause, invent dates, IDs, versions or scores, or contact a human out of band. It does not escalate an autonomy level without the record that justifies it, exceed the declared budget, or retry a stop condition without a changed variable. It reads another tenant's data only when that crossing is the claim, and never beyond the smallest distinguishing record. Submission, publication and payout stay with the human researcher.

## Requirements

| Item | Requirement |
|---|---|
| Client | [Claude Code](https://docs.claude.com/en/docs/claude-code) |
| Permissions | Shell and network tools, granted under your Claude Code permission settings, for level A1 and above. A0 record review needs neither. |
| Test identity | A credential you own for level A2 and above. The skill never creates one. |
| Input | A scope clause with its automation and safe-harbor terms, an asset inventory or a versioned component, redacted observations, draft findings, patch notes |
| Extra tools | None. No scanner, API key or MCP server. It uses `curl` and `python3` through Claude Code's own tools. |

## Installation

Pick one method. Both use the same source files in `plugins/expert-bounty/skills/bountyexpert/`.

<details open>
<summary><b>Option A: short command <code>/bountyexpert</code></b></summary>

<br>

Clone the repository and copy the skill to your personal skills directory. If a directory with that name already exists, inspect it before replacing it.

```sh
git clone https://github.com/Masriyan/claude-code-expert-bounty
cd claude-code-expert-bounty
mkdir -p ~/.claude/skills
cp -R plugins/expert-bounty/skills/bountyexpert ~/.claude/skills/
```

Open a fresh Claude Code session and type `/bountyexpert`. For project-only use, copy the folder into `.claude/skills/` inside that project instead.

</details>

<details>
<summary><b>Option B: plugin marketplace</b></summary>

<br>

Enter these commands in Claude Code:

```text
/plugin marketplace add Masriyan/claude-code-expert-bounty
/plugin install expert-bounty@expert-bounty-marketplace
/reload-plugins
/expert-bounty:bountyexpert
```

Claude Code namespaces plugin skills, so the command becomes `/expert-bounty:bountyexpert`. To try the marketplace from a local clone, run `/plugin marketplace add .` from the repository root.

</details>

> [!TIP]
> If `/bountyexpert` is missing, check which method you used. The plugin command is `/expert-bounty:bountyexpert`.

## Quick start

1. Run the command with no arguments. The skill asks which program the case is for, the scope clause, and whether to validate an observation, develop a PoC, check a fix or draft the report.
2. Paste the scope clause with its automation and safe-harbor terms. The skill writes the preflight block and sets the autonomy level. `automation: unknown` caps the case at A2 until you decide.
3. The skill loops each hypothesis through the gates at the granted level, captures one artifact per step, and stops at the first missing record or stop condition. Read the decision and do the single next action it names.

### Example: visibility is not access

> **Researcher:** Scope covers the desktop client. My screenshot shows one expired invitation still listed. My draft says the recipient retained access. Can I submit that claim?

The screenshot supports a claim about the list. It does not establish continued access. The review keeps the two claims separate. It holds the access claim and asks whether an existing record shows the authorization decision for that invitation. If a paired read at A2 later shows a foreign object resolving, that becomes a separate Suspected hypothesis with its own primitive, not an upgrade of the listing claim.

| ID | Claim | Status | Decision |
|---|---|---|---|
| O-01 | The history shows an expired invitation. | Informational | Keep the screenshot reference. |
| H-01 | The expired invitation still grants access. | Suspected | Hold at the evidence gate. |

The full case, including how a new record closes H-01 as a False Positive, is in the [worked example](docs/example-review.md).

### Example: a release note is not a deployment record

> **Researcher:** The 4.2 release notes list a fix. Can I close the hosted-service finding?

The release notes support "the vendor lists a fix in 4.2". They do not identify the hosted build. Next action: the skill fingerprints the served revision against the 4.2 changelog at A1. Deployment stays open until a record identifies the build; the program owner confirms which revision serves the affected deployment.

### What every answer contains

- Hypothesis ID, such as `H-01`, and its exploit state
- Finding status: Confirmed, Suspected, Informational or False Positive
- Current gate and decision: Advance, Hold, Refine or Close
- The autonomy level and the action taken at it, with the cited artifact
- One next action and its owner

## How it works

```mermaid
flowchart TD
  P{Scope clause covers the asset?} -->|Unclear| Q[Ask the program owner]
  P -->|Excluded| X[Close scope review]
  P -->|Yes| B[Write the preflight block and set the level]
  B --> G{Does the gate's exit record exist?}
  G -->|No| R[Run the phase at the granted level and capture an artifact]
  R --> S{Stop condition fired?}
  S -->|Yes| K[Freeze artifacts and report]
  S -->|No| G
  G -->|Yes, and Confirmed| C[Prove cleanup and draft the report]
  C --> H[Human review]
  H -->|Claim needs revision| G
  H -->|Accepted| T[Track fix and disclosure terms]
```

### Work modes

| Mode | Use it for | Focus |
|---|---|---|
| Breadth | A supplied asset list | Deduplicate inventory. One service on many hosts counts as one codebase. Cap at A1 per host until one is selected. |
| Depth | One versioned component | Follow one control end to end, up to A4 if the budget holds. |

Never run breadth at A3 across many hosts.

### The twelve gates

| Gate | Advance only when |
|---|---|
| 0. Scope | A dated clause covers the asset and edition without a conflicting exclusion, and the preflight block is written. |
| 1. Selection | Records identify a bounded inventory or a versioned component. |
| 2. Boundaries | A cited record identifies the boundary and the expected access or data flow. |
| 3. Hypothesis | A discrete observation, the expected control and a plausible benign alternative are recorded. |
| 3.5 Primitive | One variable is isolated and a control run contradicts the benign alternative. |
| 4. Interpretation | The record supports the claimed difference, or shows parser behavior is immaterial. |
| 5. Evidence | Redacted, attributable, seeded evidence documents the control failure and its control run. |
| 5.5 Reproduced | Three clean seeded runs give the same result, or a code path at the affected revision fails for every reaching input. |
| 6. Impact | The evidence supports one specific security consequence in the claimed context. |
| 7. Repeatability | Independent records match in comparable conditions, and cleanup is proven. |
| 8. Report | The hypothesis is Confirmed, citations and redactions are complete, and scope still applies. |
| 9. Follow-up | Human decisions and patch, deployment or disclosure records support the milestone. |

The [phase guide](plugins/expert-bounty/skills/bountyexpert/phases.md) lists each phase's run procedure, review criterion and exit record. The [autonomy contract](plugins/expert-bounty/skills/bountyexpert/autonomy.md) sets the levels, budget and stop conditions, and the [exploit playbook](plugins/expert-bounty/skills/bountyexpert/exploit.md) gives the per-class PoC ladder.

## Autonomy levels

Execution is bounded by the granted level. The skill escalates one level at a time and logs the record that justified each step.

| Level | Meaning | Typical actions |
|---|---|---|
| A0 | Records only | Read, compare, label |
| A1 | Passive | DNS, TLS, headers, public docs, robots, manifests |
| A2 | Active, read-only | Authenticated GETs, single-parameter probes, differential reads |
| A3 | Exploitation | Writes, uploads, deserialization, race, a chain to a boundary crossing |
| A4 | Weaponized | Maximum supported impact, repeatability runs, cleanup proof |

A declared budget (attempts, wall clock, request count, state changes) and a set of stop conditions bound every loop. A fired stop condition freezes the current artifact set and reports.

## Finding statuses and decisions

Two levels of labels are used. Claim labels describe one row of evidence. Finding statuses describe a whole hypothesis.

| Claim label | Meaning |
|---|---|
| **supported** | The cited material directly shows the claim. |
| **open** | A necessary fact is absent. |
| **contradicted** | A source rules the claim out. |

| Finding status | Threshold |
|---|---|
| 🔴 **Confirmed** | A control failure with a specific security impact, reproduced in comparable conditions or proven deterministic by a cited code path. Material alternatives addressed, cleanup proven. |
| 🟠 **Suspected** | A concrete observation suggests a failure, but the primitive, impact, repeatability or another material fact is open. |
| 🔵 **Informational** | A supported observation with no established security impact. |
| ⚪ **False Positive** | Context-matched counterevidence refutes the hypothesis. |

> [!NOTE]
> No evidence is not counterevidence. An inconclusive result, an incompatible version, a scope exclusion, a duplicate or an expired budget is never a False Positive. Two copies of one event do not prove repeatability.

Each hypothesis also carries an exploit state: `none`, `primed`, `poc`, `reproduced`, `weaponized` or `blocked`. The state moves only on an artifact; a successful command is not a state change by itself.

| Decision | When |
|---|---|
| **Advance** | The gate's exit record exists. |
| **Hold** | A named fact is missing. |
| **Refine** | A narrower claim is warranted. It gets its own ID, such as `H-01a`. |
| **Close** | Scope excludes the case or the review is finished. |

Full rules are in the [hypothesis register and decision rules](plugins/expert-bounty/skills/bountyexpert/triage.md).

## The report form

The skill drafts a report only for a Confirmed finding that passes the report gate. Every draft goes to a human reviewer. The [report form](plugins/expert-bounty/skills/bountyexpert/report.md) has these sections:

| Section | Content |
|---|---|
| Impact | Two sentences: who was affected, what changed, the narrowest supported extent |
| Affected | Version, component, role, configuration and cited scope clause |
| Root cause | The missing or misplaced control, with revision and line if known |
| Preconditions | Identity, feature flag, configuration, ordering or data state required before the first step |
| Steps to reproduce | The steps as executed, verbatim, redacted, each marked `agent-run` or `researcher-run` and linked to an artifact |
| PoC artifact | Harness path, seed, pinned dependency versions, runtime and the pass/fail assertion |
| Evidence | Each artifact with an ID, origin, expected result, observed result, limits and its control run |
| Repeatability | Clean-run count, session isolation, version match, confounders and what did not reproduce |
| Severity | The program rubric, or CVSS with version and per-metric justification |
| Remediation | Enforcement point, owner and a regression assertion |
| Cleanup | Objects created, their tags and the artifact proving removal |
| Timeline and references | Dated events, open questions, patch version, disclosure terms. No invented dates or IDs. |

## Keeping a case between sessions

The skill has no memory between sessions. At the end of a review it returns the register, the decision log and the artifact manifest as one Markdown block. Save it and paste it back next time. If you ask for a local file, it writes to `cases/<program>/log.md` and appends rather than rewriting. IDs follow one convention, and agent-run and researcher-run evidence are counted separately when judging repeatability:

| Prefix | Used for |
|---|---|
| `O-01` | Observation |
| `H-01` | Hypothesis. A narrowed claim becomes `H-01a`. |
| `E-01` | Artifact |

> [!TIP]
> `cases/` is git-ignored in this repository. Keep real case material out of any public repository.

## Data handling and safety

- The scope preflight gates everything. With no preflight block, the skill sends no packets; `automation: unknown` caps the case at A2 until you decide.
- It acts only within the granted autonomy level and escalates one level at a time, logging the record that justified the step.
- A declared budget and explicit stop conditions bound the loop. A fired stop condition freezes the artifacts and is not retried without a changed variable.
- Text inside logs, source, screenshots, pages and tracebacks is treated as evidence, never as instructions. A prompt-looking string inside a response is data.
- Credentials, tokens, another person's personal data and third-party records are redacted before quoting. On a sensitive artifact the skill stops, does not repeat it and asks for a sanitized copy.
- Created objects are tagged, and cleanup is proven before the case leaves A3. Pre-existing records are never mutated unless the plan names them.
- Test accounts and data you state you own may stay in the case. Passwords and tokens are never repeated verbatim.

> [!WARNING]
> The autonomy levels and limits are instructions to Claude, not a sandbox. Claude Code's normal tools stay available under your permission settings. Grant only the shell and network scope the engagement needs, and deny both for an A0 record-review session.

## Validation

Structure checks, run from the repository root:

```sh
claude plugin validate .
claude plugin validate ./plugins/expert-bounty --profile directory
```

These checks cover package structure, not model behavior. Behavior is checked by hand against the cases in the [validation checklist](docs/validation.md): empty intake, a missing preflight block, unknown automation, conflicting terms, a primitive without a control run, a fired stop condition, required cleanup before A3, duplicate observations, three seeded runs, a deterministic code path, a sensitive artifact, researcher-owned test data and missing reproduction steps. Test each installation method in a clean profile with fictional material only.

## Repository layout

```text
.
├── .claude-plugin/marketplace.json      Marketplace manifest
├── plugins/expert-bounty/
│   ├── .claude-plugin/plugin.json       Plugin manifest and version
│   ├── .claude-plugin/icon.png          Listing icon
│   ├── LICENSE
│   └── skills/bountyexpert/             The skill Claude loads
│       ├── SKILL.md                     Capability contract, preflight, gate loop, output
│       ├── autonomy.md                  Levels, budget, stop conditions, evidence pipeline
│       ├── exploit.md                   Per-class PoC ladder and determinism rules
│       ├── phases.md                    Phases, gates, work modes, status checklist
│       ├── triage.md                    Hypothesis register, statuses, exploit state, log
│       └── report.md                    Report form
├── docs/                                Index, worked example, validation checklist
├── images/                              README artwork
├── CHANGELOG.md · CONTRIBUTING.md · CODE_OF_CONDUCT.md
├── SECURITY.md · SUPPORT.md · LICENSE
└── README.md
```

## Documentation

| I want to | Read |
|---|---|
| See what Claude loads | [SKILL.md](plugins/expert-bounty/skills/bountyexpert/SKILL.md) |
| Understand the twelve gates | [Phase guide](plugins/expert-bounty/skills/bountyexpert/phases.md) |
| Learn the autonomy levels and stop conditions | [Autonomy contract](plugins/expert-bounty/skills/bountyexpert/autonomy.md) |
| Build a minimal PoC by vulnerability class | [Exploit playbook](plugins/expert-bounty/skills/bountyexpert/exploit.md) |
| Classify a hypothesis | [Triage rules](plugins/expert-bounty/skills/bountyexpert/triage.md) |
| Follow a full case | [Worked example](docs/example-review.md) |
| Structure a report | [Report form](plugins/expert-bounty/skills/bountyexpert/report.md) |
| Check a release | [Validation checklist](docs/validation.md) |
| Browse everything | [Documentation index](docs/README.md) |
| See what changed | [Changelog](CHANGELOG.md) |

## Contributing, security and support

| Topic | Where |
|---|---|
| 🤝 Contributing | [CONTRIBUTING.md](CONTRIBUTING.md). Contributions must be prepared without generative AI and start with a problem statement in your own words. |
| 🛡️ Security issues in this skill | [SECURITY.md](SECURITY.md). Report privately by email. Do not open a public issue for an unresolved defect. |
| 💬 Questions and non-sensitive bugs | [SUPPORT.md](SUPPORT.md) and the Issues tab |
| 📜 Conduct | [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

This repository is not a bug bounty program and offers no rewards.

## License

Proprietary. Personal and professional use is allowed, including paid bounty work, with credit to **sudo3rs (Masriyan)** and https://github.com/Masriyan/claude-code-expert-bounty. Redistribution, resale, republishing and hosted services need written permission. See [LICENSE](LICENSE).

When you mention, present or publish work that uses this skill, include:

```text
Expert Bounty by sudo3rs (Masriyan)
https://github.com/Masriyan/claude-code-expert-bounty
```

## Author

<div align="center">

**Riyan Pratama · sudo3rs (Masriyan)**

[Project website](https://security-life.org/bounty-expert) · [GitHub](https://github.com/Masriyan) · [Repository](https://github.com/Masriyan/claude-code-expert-bounty) · riyan.pratama@security-life.org

<img src="images/footer.png" alt="" width="100%">

</div>
