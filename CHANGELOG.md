# Changelog

## 2.0.0

The skill now executes. It reviews records, then builds and runs the smallest thing that proves or refutes each hypothesis, up to the highest impact the scope and evidence support. Reviewing without executing is a fallback, not the default.

- Changed the skill from review-only to autonomous execution. `disable-model-invocation` is now `false`.
- Added an autonomy contract (`autonomy.md`): levels A0 to A4, a declared budget, stop conditions, the evidence pipeline, state discipline and degradation behavior.
- Added an exploit playbook (`exploit.md`): a seven-step ladder, determinism rules, a per-class minimal-PoC guide and the impact ladder.
- Added a capability contract to `SKILL.md`: what the skill may do autonomously, what needs a record first, and what it never does.
- Added the scope preflight block. With no preflight block the skill sends no packets, and `automation: unknown` caps the case at A2.
- Added two gates, 3.5 Primitive and 5.5 Reproduced, bringing the total to twelve. Each gate advances only when its exit record exists.
- Reworked each phase into a run procedure, a review criterion and an exit record.
- Added an exploit-state field (`none`, `primed`, `poc`, `reproduced`, `weaponized`, `blocked`) to the hypothesis register, and an artifact manifest to the session handoff.
- Added Preconditions, PoC artifact, Repeatability and Cleanup sections to the report form, and marked each reproduction step `agent-run` or `researcher-run`.
- The Confirmed threshold now requires proven cleanup. Repeatability counts agent-run and researcher-run evidence separately.

## 1.0.0

- Added a hypothesis register and four evidence-based finding statuses.
- Added a decision gate to each phase. Missing evidence blocks advancement, and changed evidence can reopen an earlier decision.
- Added a public documentation index and a fictional false-positive review.
- Added a Steps to reproduce section to the report form. It copies researcher-written steps and never writes new ones.
- Allowed a cited deterministic code path to satisfy the repeatability gate.
- Allowed researcher-owned test data while still blocking other people's personal data.
- Defined observation, hypothesis and artifact IDs, and where the decision log is kept between sessions.
- Replies now follow the researcher's language; report drafts follow the program's language.
- Replaced the all-rights-reserved notice with a proprietary license that allows use with attribution to sudo3rs (Masriyan) and the repository URL.
- Removed references to the private source notes and renamed the daily close to a case status checklist.

The plugin manifest declares version `2.0.0`. This changelog does not imply a published tag or marketplace listing.
