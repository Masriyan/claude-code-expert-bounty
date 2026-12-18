# Expert Bounty

After publication, enter these commands in Claude Code:

```text
/plugin marketplace add Masriyan/claude-code-expert-bounty
/plugin install expert-bounty@expert-bounty-marketplace
```

Run `/expert-bounty:bountyexpert` after installing this plugin. Start with the program's scope clause and its automation and safe-harbor terms. The skill writes a preflight block, sets an autonomy level, then loops each hypothesis through the gates: it builds and runs the smallest proof of concept that proves or refutes the claim, up to the highest impact the scope and evidence support, proves cleanup, and drafts a report for human review. It can also review a patch against the original finding.

For level A1 and above it needs Claude Code's shell and network tools, and a test identity you own for A2 and above. It uses `curl` and `python3`; no scanner, API key or MCP server is required.

The autonomy levels and limits are instructions to Claude, not a sandbox. The skill is told not to submit, publish, buy infrastructure, assume a scope clause, or exceed the granted level, but Claude Code's normal tools stay available under your permission settings. Grant only the shell and network scope the engagement needs, and deny both for an A0 record-review session.
