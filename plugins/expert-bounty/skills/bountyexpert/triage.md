# Hypothesis register and decision rules

A gate authorizes an editorial decision; the level authorizes the action. Do not send a packet above the granted level, and do not advance a gate without its exit record. Steps the agent ran are recorded verbatim; steps the researcher supplied are preserved in their order and marked `researcher-run`.

## One hypothesis per claimed security effect

| Field | Record |
|---|---|
| ID and context | Stable ID, program, component, version, environment, role |
| Hypothesis | One falsifiable sentence naming the expected control and the alleged failure |
| Alternatives | At least one plausible benign explanation, or why none fits |
| Primitive | The isolated variable, the control run, and the result of each |
| Evidence and counterevidence | Artifact IDs, provenance, `agent-run`/`researcher-run`, dates, independence |
| Decision criteria | What supports, what refutes, which facts remain unknown |
| Exploit state | `none` / `primed` / `poc` / `reproduced` / `weaponized` / `blocked` |
| Disposition | Status, gate, decision, rationale, next owner, reopen condition |

Use `O-` for observations, `H-` for hypotheses, `E-` for artifacts. A narrowed claim gets a suffix (`H-01a`) and links back. Never reuse an ID in a case.

Keep every decision in a dated log with `gate | decision | artifact IDs | reason | next owner`. Reassess only on a new record, a corrected interpretation or a changed context. Do not silently rename a refuted claim into a confirmed one.

## The log lives outside the skill

At the end of a review, return the register, the decision log and the artifact manifest as one Markdown block. At the start of a later session, ask for that block and treat it as prior record. On request write to `cases/<program>/log.md` and append; never rewrite earlier entries. Without a prior log, do not claim a case is stalled or unchanged.

## Classify the hypothesis

| Status | Threshold | Handling |
|---|---|---|
| Confirmed | Evidence shows the control failure, supports a specific impact, and either reproduces in comparable conditions or cites a code path at the affected revision that fails for every reaching input. Alternatives addressed, cleanup proven. | Draft the supported claim only; route to human review. |
| Suspected | A concrete observation supports a potential failure but primitive, impact or repeatability is open. | Hold or refine; name one missing record and its owner. |
| Informational | The observation is supported, no impact established, no active hypothesis. | Keep as context. Not a verified vulnerability. |
| False Positive | Context-matched counterevidence refutes the hypothesis, such as a documented expectation plus evidence the control held. | Close, keep the refutation and the reopen condition. |

No evidence is not counterevidence. Inconclusive results, version mismatch, scope exclusion, duplicate or an expired budget are not False Positives. Keep eligibility apart from technical status. Two copies of one event are not repeatability.

## Exploit state

| State | Meaning | Next |
|---|---|---|
| none | No artifact | Build a primitive |
| primed | Variable isolated, control run pending or failing | Discriminate |
| poc | Deterministic artifact with asserted effect | Reproduce three times |
| reproduced | Three clean seeded runs | Climb one rung |
| weaponized | Highest supported rung reached and cleanup proven | Report gate |
| blocked | A stop condition fired | Record it; do not retry unchanged |

State moves only on an artifact. A successful command is not a state change by itself.

## Choose the next decision

Use **Advance** when the gate's exit record exists, **Hold** when a named fact is missing, **Refine** when a narrower claim is warranted, **Close** when scope excludes the case or the review is finished. An unchanged record with the same blocker stays on hold. Do not advance because a tool reported success or a file was produced.

Example: an expired invitation still visible is Informational. An authentication requirement alone does not prove a role failure - hold the boundary claim and request the role policy. If a paired read shows a foreign object resolving, open a separate Suspected hypothesis with its own primitive; do not upgrade the invitation claim.
