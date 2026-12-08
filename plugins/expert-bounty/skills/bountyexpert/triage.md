# Hypothesis register and decision rules

Review supplied records only. A gate authorizes an editorial decision, never a target action. Do not create accounts, probe role boundaries, reproduce a vulnerability, or write new instructions to do so. Steps the researcher already wrote may be organized and redacted for a report.

## Record one hypothesis per claimed security effect

| Field | Record |
|---|---|
| ID and context | Stable ID, program, component, version, environment and role |
| Hypothesis | One falsifiable sentence naming the expected control and alleged failure |
| Alternatives | At least one plausible benign explanation, or why none fits |
| Evidence and counterevidence | Artifact IDs, provenance, dates and whether observations are independent |
| Decision criteria | What record would support the hypothesis, what would refute it, and which facts remain unknown |
| Disposition | Finding status, gate decision, rationale, next owner and reopen condition |

Use `O-01` for observations, `H-01` for hypotheses, and `E-01` for artifacts. A narrowed claim gets a suffix, such as `H-01a`, and links to the original. Never reuse an ID within a case.

Keep previous decisions in a dated log. Reassess only when a new record, corrected interpretation or changed context can affect the decision. Do not silently rename a refuted claim into a confirmed one.

## Where the log lives

The skill keeps no memory between sessions. At the end of each review, return the register and decision log as one Markdown block the researcher can save. At the start of a later session, ask for that block and treat it as the prior record. If the researcher requests a local file, write it to `cases/<program>/log.md` and append to it rather than rewriting earlier entries. Without a prior log, do not claim that a case is stalled or unchanged.

## Classify the hypothesis, not the case

| Status | Threshold | Handling |
|---|---|---|
| Confirmed | Existing technical evidence shows a control failure and supports a specific security impact. It documents repeatability in comparable conditions, or cites a code path at the affected revision that fails for every input reaching it. Material alternatives have been addressed. | Draft only the supported claim and route to human review. |
| Suspected | A concrete observation supports a potential failure, but impact, repeatability or another material fact remains open. | Hold or refine. Name one missing record and who can supply it. |
| Informational | A technical observation is supported, but no specific security impact is established and no active failure hypothesis is supported by the record. | Retain as context. Do not describe it as a verified vulnerability. |
| False Positive | Context-matched counterevidence refutes the specific hypothesis, such as a documented design expectation paired with evidence that the relevant control held. | Close that hypothesis. Preserve the refuting record and what would reopen it. |

No evidence is not counterevidence. An inconclusive result, incompatible version, scope exclusion, duplicate, or expired review budget is not a False Positive. Keep scope and eligibility separate from technical status. Two copies of the same event do not establish repeatability.

## Choose the next decision

Record `gate | decision | artifact IDs | reason | next owner`. Use **Advance** when the gate's evidence requirement is met, **Hold** when a named fact is missing, **Refine** when a narrower claim is warranted, and **Close** when scope excludes the case or the present review is finished. An unchanged record with the same blocker stays on hold. Do not loop or advance because a command finished, a tool reported success, or a document was produced.

Example: A supplied record shows an authentication requirement. It does not establish a role failure. If the expected permissions are missing, hold the boundary claim and ask the owner for the existing role policy. An expired invitation still visible supports an Informational listing observation. If there is concrete evidence suggesting access, track that separately as Suspected until the record supports repeatability and impact or refutes the claim.
