# Claude Code Expert Bounty

![Claude Code Expert Bounty banner](images/banner.png)

Turn research notes into a report a triager can check. `/bountyexpert` ties each impact claim to a specific artifact and records where that artifact stops being evidence. It works with policy excerpts, local code, redacted observations and patch notes. No scanner, API key or MCP server is required.

![Example evidence card: a patch diff supports a code change but leaves deployment open](docs/evidence.svg)

## Install the short command

From a terminal, clone the repository and copy the skill to your personal Claude Code skills directory. Use this option if you want the exact command `/bountyexpert`. If a directory with that name already exists, inspect it before replacing it.

```sh
git clone https://github.com/Masriyan/claude-code-expert-bounty
cd claude-code-expert-bounty
mkdir -p ~/.claude/skills
cp -R plugins/expert-bounty/skills/bountyexpert ~/.claude/skills/
```

Open a fresh Claude Code session and type `/bountyexpert`. For project-only use, copy the same folder into `.claude/skills/` in that project instead.

## Install from the marketplace

After this repository is published, enter these commands in Claude Code:

```text
/plugin marketplace add Masriyan/claude-code-expert-bounty
/plugin install expert-bounty@expert-bounty-marketplace
/reload-plugins
/expert-bounty:bountyexpert
```

Claude Code namespaces plugin skills. Pick one installation method; the marketplace command and the short command use the same source files. To try the marketplace before publication, use `/plugin marketplace add .` from the repository root.

<img src="images/divider.png" alt="">

## A first case

> Scope covers the desktop client. My screenshot shows one expired invitation still listed. My draft says the recipient retained access. Can I submit that claim?

The screenshot supports a claim about the list. It does not establish continued access. The review should keep those claims separate, hold the access claim, and ask whether the existing record includes an authorization decision for that invitation.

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

[Documentation index](docs/README.md) · [Worked example](docs/example-review.md) · [Changelog](CHANGELOG.md)

[Phase mapping](plugins/expert-bounty/skills/bountyexpert/phases.md) · [Report form](plugins/expert-bounty/skills/bountyexpert/report.md) · [Contributing](CONTRIBUTING.md) · [Code of Conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Support](SUPPORT.md)

[Project website](https://security-life.org/bounty-expert) · [Repository](https://github.com/Masriyan/claude-code-expert-bounty) · riyan.pratama@security-life.org

## License

Proprietary. Personal and professional use is allowed with credit to **sudo3rs (Masriyan)** and https://github.com/Masriyan/claude-code-expert-bounty. Redistribution, resale and republishing need written permission. See [LICENSE](LICENSE).

<img src="images/footer.png" alt="">
