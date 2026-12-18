# Contributing

## Contribution policy

Do not use generative AI to prepare contributions to this repository. This includes code, skill instructions, documentation, tests, and pull request descriptions. Reviewing or rewriting AI output does not make it eligible.

Every pull request must begin with a problem statement in your own words. Name the affected file or workflow, describe the current and expected behavior, and say who is affected and why it matters. Keep the diff focused, review every change, and report only checks you actually ran. Maintainers may close submissions that do not follow this policy or lack a concrete problem statement.

Follow the [Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). Keep the name and use cases in YAML frontmatter, the capability contract and gate loop common to every case in `SKILL.md`, and the autonomy contract, exploit playbook, phase details and report fields in sibling Markdown files. Keep examples in the installed directory when they teach a decision the researcher will need outside this repository.

Edit the canonical skill under `plugins/expert-bounty/skills/bountyexpert/`. Both installation methods use this directory. Keep examples fictional and include the evidence that would change a decision. Use short English sentences and avoid em dashes.

Before releasing, run `claude plugin validate .` and `claude plugin validate ./plugins/expert-bounty --profile directory` from the repository root. Install each route in a separate test profile. Invoke the command without arguments, then try the invitation example in the README. Check that it requests the scope clause and writes no packet without a preflight block, and that it separates visibility from access. Run any behavioral check against a target you are authorized to test or a local fixture. Bump the plugin version when releasing a change to the installed skill.

By submitting a contribution, you agree to the contribution terms in [LICENSE](LICENSE). The project is proprietary. Contributors do not receive redistribution rights.
