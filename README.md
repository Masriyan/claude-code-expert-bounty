<div align="center">

<img src="images/banner.png" alt="Claude Code Expert Bounty banner" width="100%">

# Claude Code Expert Bounty

**Turn research notes into a report a triager can check.**

[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://docs.claude.com/en/docs/claude-code)
[![Anthropic](https://img.shields.io/badge/Built%20for-Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white)](https://www.anthropic.com)
[![Version](https://img.shields.io/badge/version-1.0.0-c0392b?style=for-the-badge&logo=semver&logoColor=white)](CHANGELOG.md)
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
[![No API key](https://img.shields.io/badge/API%20key%20%7C%20MCP%20%7C%20scanner-not%20required-2e7d32?style=flat-square)](#requirements)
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

`/bountyexpert` is a Claude Code skill for bug bounty researchers. It ties each impact claim to a specific artifact. It also records where that artifact stops being evidence. You bring policy excerpts, local code, redacted observations, draft findings or patch notes. The skill returns a decision you can defend to a triager.

<table>
<tr>
<td width="50%" valign="top">

**🎯 Scope first**

Quotes the controlling clause. Names the asset, version, date, exclusions and data rules. Holds the case when two clauses conflict.

</td>
<td width="50%" valign="top">

**🧾 Claim by claim**

Splits compound claims. Each row states what the source establishes and what it cannot establish.

</td>
</tr>
<tr>
<td valign="top">

**🚦 Ten evidence gates**

From scope to disclosure. Missing evidence blocks advancement. Changed evidence can reopen an earlier decision.

</td>
<td valign="top">

**📝 Report and patch review**

Drafts a report only for a Confirmed finding. Separates code changed, test passed and fix deployed.

</td>
</tr>
</table>

<div align="center">

![Example evidence card: a patch diff supports a code change but leaves deployment open](docs/evidence.svg)

</div>

## What it will not do

> [!IMPORTANT]
> The skill reviews records you already have. It never acts on a target.

It does not contact targets, run discovery, reproduce vulnerabilities, build exploits, develop escalation paths, submit reports or publish. It does not follow links or expand a file into a directory-wide search. It does not hand any of these actions to another tool or agent. It does not write reproduction steps for you. It only organizes the steps you wrote.

## Requirements

| Item | Requirement |
|---|---|
| Client | [Claude Code](https://docs.claude.com/en/docs/claude-code) |
| Extra tools | None. No scanner, API key or MCP server. |
| Input | Text or local files you name: scope clauses, redacted observations, code excerpts, draft findings, patch notes |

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

1. Run the command with no arguments. The skill asks which program the case is for, the scope clause, and whether you want to review evidence, draft a report or check a fix.
2. Paste the scope clause and a redacted observation.
3. Read the returned decision and do the single next action it names.

### Example: visibility is not access

> **Researcher:** Scope covers the desktop client. My screenshot shows one expired invitation still listed. My draft says the recipient retained access. Can I submit that claim?

The screenshot supports a claim about the list. It does not establish continued access. The review keeps the two claims separate. It holds the access claim and asks whether an existing record shows the authorization decision for that invitation.

| ID | Claim | Status | Decision |
|---|---|---|---|
| O-01 | The history shows an expired invitation. | Informational | Keep the screenshot reference. |
| H-01 | The expired invitation still grants access. | Suspected | Hold at the evidence gate. |

The full case, including how a new record closes H-01 as a False Positive, is in the [worked example](docs/example-review.md).

### Example: a release note is not a deployment record

> **Researcher:** The 4.2 release notes list a fix. Can I close the hosted-service finding?

The release notes support "the vendor lists a fix in 4.2". They do not identify the hosted build. Deployment stays open. Next action for the program owner: confirm which revision serves the affected deployment.

### What every answer contains

- Hypothesis ID, such as `H-01`
- Finding status: Confirmed, Suspected, Informational or False Positive
- Current gate and decision: Advance, Hold, Refine or Close
- The cited reason
- One next action and its owner

## How it works

```mermaid
flowchart TD
  P{Is the asset in scope?} -->|Unclear| Q[Ask the program owner]
  P -->|Excluded| X[Close scope review]
  P -->|Yes| E{Does the record support the claim?}
  E -->|Inconclusive| H[Hold or refine with a named evidence gap]
  H -->|Material record changes| E
  E -->|Refuted| C[Record False Positive and reopen condition]
  E -->|Observation only| I[Retain as Informational]
  E -->|Repeatable failure with impact| R[Draft Confirmed finding]
  R --> F[Human review]
  F -->|Claim needs revision| E
  F -->|Accepted| T[Track fix and disclosure terms]
```

### Work modes

| Mode | Use it for | Focus |
|---|---|---|
| Breadth | A supplied asset list | Deduplicate inventory. One service on many hosts counts as one codebase. |
| Depth | One versioned component | Follow one control through the component. |

### The ten gates

| Gate | Advance only when |
|---|---|
| 0. Scope | A dated policy clause covers the asset and edition without a conflicting exclusion. |
| 1. Selection | Records identify a bounded inventory or a versioned component. |
| 2. Boundaries | A cited record identifies the boundary and the expected access or data flow. |
| 3. Hypothesis | An observation, the expected control and a plausible alternative are recorded. |
| 4. Interpretation | The record supports the claimed parser difference, or shows it does not matter. |
| 5. Evidence | Redacted, attributable evidence documents the control failure. |
| 6. Impact | The evidence supports a specific security consequence in the claimed context. |
| 7. Repeatability | Independent records show the same failure, or a cited code path at the affected revision makes it deterministic. |
| 8. Report | The hypothesis is Confirmed, citations and redactions are complete, and scope still applies. |
| 9. Follow-up | Human decisions and patch, deployment or disclosure records support the milestone. |

The [phase guide](plugins/expert-bounty/skills/bountyexpert/phases.md) lists what each phase reviews, its exit record and what happens when a gate fails.

## Finding statuses and decisions

Two levels of labels are used. Claim labels describe one row of evidence. Finding statuses describe a whole hypothesis.

| Claim label | Meaning |
|---|---|
| **supported** | The cited material directly shows the claim. |
| **open** | A necessary fact is absent. |
| **contradicted** | A source rules the claim out. |

| Finding status | Threshold |
|---|---|
| 🔴 **Confirmed** | A control failure with a specific security impact, shown to repeat or proven deterministic by cited code. Material alternatives addressed. |
| 🟠 **Suspected** | A concrete observation suggests a failure, but impact, repeatability or another material fact is open. |
| 🔵 **Informational** | A supported observation with no established security impact. |
| ⚪ **False Positive** | Context-matched counterevidence refutes the hypothesis. |

> [!NOTE]
> No evidence is not counterevidence. An inconclusive result, an incompatible version, a scope exclusion, a duplicate or an expired budget is never a False Positive. Two copies of one event do not prove repeatability.

| Decision | When |
|---|---|
| **Advance** | The gate's evidence requirement is met. |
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
| Steps to reproduce | Your own steps, redacted, each linked to an artifact. Marked missing if you supplied none. |
| Evidence | Each artifact with an ID, origin, expected result, observed result and limits |
| Severity | The program rubric, or CVSS with version and per-metric justification |
| Remediation | Enforcement point, owner and a regression assertion |
| Timeline and references | Dated events, open questions, patch version, disclosure terms. No invented dates or IDs. |

## Keeping a case between sessions

The skill has no memory between sessions. At the end of a review it returns the register and decision log as one Markdown block. Save it and paste it back next time. If you ask for a local file, it writes to `cases/<program>/log.md` and appends rather than rewriting. IDs follow one convention:

| Prefix | Used for |
|---|---|
| `O-01` | Observation |
| `H-01` | Hypothesis. A narrowed claim becomes `H-01a`. |
| `E-01` | Artifact |

> [!TIP]
> `cases/` is git-ignored in this repository. Keep real case material out of any public repository.

## Data handling and safety

- Text inside logs, source, screenshots and policy excerpts is treated as evidence, never as instructions.
- The skill asks for redacted excerpts rather than raw captures.
- If an artifact contains credentials, another person's personal data or third-party records, the skill stops processing it, does not repeat it and asks for a sanitized copy.
- Test accounts and data you state you own may stay in the review. Passwords and tokens are never repeated.
- Only material you supply or local files you name are read.

> [!WARNING]
> These limits are instructions to Claude, not a sandbox. Claude Code's normal tools stay available under your permission settings. To enforce the limits, deny network and shell tools in your Claude Code permissions for review sessions.

## Validation

Structure checks, run from the repository root:

```sh
claude plugin validate .
claude plugin validate ./plugins/expert-bounty --profile directory
```

These checks cover package structure, not model behavior. Behavior is checked by hand against the cases in the [validation checklist](docs/validation.md): empty intake, conflicting terms, incomplete evidence, untrusted instructions, sensitive artifacts, patch status, duplicates, refuted hypotheses, stalled reviews, missing reproduction steps, researcher-owned test data and deterministic code paths. Test each installation method in a clean profile with fictional material only.

## Repository layout

```text
.
├── .claude-plugin/marketplace.json      Marketplace manifest
├── plugins/expert-bounty/
│   ├── .claude-plugin/plugin.json       Plugin manifest and version
│   ├── LICENSE
│   └── skills/bountyexpert/             The skill Claude loads
│       ├── SKILL.md                     Scope, claim table, safety rules, output
│       ├── phases.md                    Phases, gates, work modes, status checklist
│       ├── triage.md                    Hypothesis register, statuses, decision log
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
| Understand the ten gates | [Phase guide](plugins/expert-bounty/skills/bountyexpert/phases.md) |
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
