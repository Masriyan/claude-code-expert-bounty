# [Product and component]: [observed control failure]

**Impact.** Two sentences: who was affected, what changed, the narrowest supported extent. Counts only if measured. Stop at the last rung the evidence supports.

**Affected.** Version, component, role, configuration and the cited scope clause.

**Root cause.** The missing or misplaced control, with revision and line, or the observed behavior separated from the unknown implementation cause.

**Preconditions.** Identity, feature flag, configuration, ordering or data state required before the first step. State if any is unverified.

**Steps to reproduce.** The steps as executed, in order, commands verbatim, secrets and third-party data redacted, each step linked to the artifact ID showing its result. Mark each `agent-run` or `researcher-run`. If none were run, write "Missing: to be executed" and keep the report gate on Hold.

```
# E-01 - agent-run - exit 0 - seed 20261218
$ <command verbatim>
expected: <...>
observed: <...>
```

**PoC artifact.** Harness path, seed, pinned dependency versions, runtime, and the assertion that decides pass or fail. One command reproduces the effect without manual editing.

**Evidence.** One ID per redacted artifact: origin, expected, observed, limits. Note the control run and its result. Record independent confirmation as unavailable when none was supplied.

**Repeatability.** Number of clean runs, session isolation, version match, confounders, and what did not reproduce.

**Severity.** Program rubric; if CVSS, state the version and justify each metric against measured preconditions. Leave the score open when a necessary precondition is unknown.

**Remediation.** Enforcement point, owner, and a regression assertion stating what must remain true after the fix.

**Cleanup.** Objects created, their tags, and the artifact proving removal. State pre-existing records that were left untouched.

**Timeline and references.** Dated events, open triage questions, patch version, disclosure agreement, advisory references. Invent nothing.
