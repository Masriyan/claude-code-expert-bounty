# Expert Bounty

After publication, enter these commands in Claude Code:

```text
/plugin marketplace add Masriyan/claude-code-expert-bounty
/plugin install expert-bounty@expert-bounty-marketplace
```

Run `/expert-bounty:bountyexpert` after installing this plugin. Start with the program's scope clause and a redacted observation. The skill identifies what the record establishes, lists unresolved claims and prepares a report for human review. It can also review a patch against the original finding. No additional tools or credentials are required.

The skill's limits are instructions to Claude, not a sandbox. It is told not to contact targets, follow links or run tools against them, but Claude Code's normal tools stay available under your permission settings. To enforce the limits, deny network and shell tools in your Claude Code permissions for review sessions.
