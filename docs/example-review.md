# Worked example: expired invitations

[Documentation index](README.md)

This fictional case uses existing records only. It shows why an observation, a security hypothesis and a gate decision need separate entries.

**Context:** The supplied scope clause covers the desktop client, version 4.2. A screenshot shows an expired invitation in the activity history. A separate support note suggests the recipient may still have access, but does not identify the authorization outcome.

| ID | Claim | Initial status | Decision |
|---|---|---|---|
| O-01 | The history displays an expired invitation. | Informational | Retain the screenshot reference. |
| H-01 | The expired invitation still grants access. | Suspected | Hold at the evidence gate. The screenshot and support note do not establish access. |

**New record:** The owner supplies a redacted authorization record for the same invitation, build and session. It records a denial. The product specification also says expired invitations remain visible for auditing.

**Decision log:** `H-01 | Evidence gate | Close | False Positive`. The record refutes the access claim for that context; the listing observation stays Informational. Reopen only if a comparable, attributable record conflicts with the denial or shows that the record was linked to the wrong session. Do not generalize this closure to other versions or invitations.
