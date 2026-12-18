# Field guide

Each phase has a run procedure, a review criterion and an exit record. Run the procedure at the granted level from [the autonomy contract](autonomy.md); the exit record is what authorizes the next gate. Testing stops when a stop condition fires, not when the steps run out.

| Phase | Run | Review | Exit record |
|---|---|---|---|
| 0. Preparation | Write the preflight block: policy date, inclusions, exclusions, safe harbor, automation limit, rate cap, data class, level, budget. Separate histories per program. | Does a dated clause cover this asset and edition without a conflicting exclusion? | One dated scope note per program, including unresolved terms. |
| 1. Selection | Breadth: group supplied inventory by service identity, keep aliases and status, dedupe hosts to one codebase. Depth: pull one product, revision, architecture notes, release history, local version. | Is the inventory bounded, or the component versioned with a reason for the choice? | A bounded inventory or a versioned component brief. |
| 2. Surface map | From routes, API contracts, role descriptions, manifests or device docs, draw component and protocol edges; label caller, parameter type, parser, tenant boundary. | Does each edge name who trusts which input? | One page of trust edges; undocumented edges marked unknown. |
| 3. Code or traffic | Trace user input to a sensitive sink and record the control present or absent. Java/Kotlin: DTD-enabled XML, deserialization, exec. JS/TS: unguarded object keys, sandbox allowlists, dynamic eval, reused signing secrets. Python: string templates, unsafe deserialization, shell. Go/HTTP: header case and duplication, SQL string building. PHP: deserialization, dynamic include. C/C++: unbounded copy, integer width, callback lifetime. Without source, diff redacted traces. | Is there a cited control plus counterevidence, not a matched function name? | A cited control and counterevidence, or an explicit evidence gap. |
| 4. Parser agreement | Send one request the adjacent components read differently: authority, duplicate header, template data, internal metadata, path normalization. Re-send raw if a capture tool normalized it. | Do two cited interpretations exist, or is the gap explicit? | Two cited interpretations or a named gap. |
| 5. Minimum evidence | Build the smallest deterministic artifact from [the playbook](exploit.md): primitive, control run, asserted effect. Check data ownership; exclude secrets and third-party records. | Does the artifact show the exact effect claimed, and does the control run fail? | One redacted artifact with expected and observed behavior, harness and seed. |
| 6. Impact | Climb the impact ladder one rung at a time; separate the observed crossing from hypothetical consequences. Name the control that should have contained it. | Does the evidence support this rung and no higher? | An impact statement ending at the last supported rung. |
| 7. Confidence | Re-run three times with the same seed from a clean session; match versions; list confounders. Shared dependencies do not prove other installations are affected. | Are runs independent, versions matched, confounders named? | Confirmed assets listed apart from unknowns. |
| 8. Report | Lead with impact, cite component and artifact, give a concrete fix and the regression assertion. | Can a reader locate every material claim without the diary? | A draft routed to human review. |
| 9. Disclosure | Record channel, encryption requirement, triager questions, patch status, credit, advisory ID, publication terms; track payment separately. | Does a human decision back the stated milestone? | Dated handoff and closure status. No assumed deadline. |

## Decision gates

Apply to the record, not to a sequence of calls. Jump to a gate whose prerequisites already have evidence. If a prerequisite changes, revisit only what depended on it.

| Gate | Advance only when | Otherwise |
|---|---|---|
| 0. Scope | A dated clause covers the asset and edition without a conflicting exclusion, and the preflight block is written. | Hold; close on explicit exclusion. |
| 1. Selection | Records identify a bounded inventory or a versioned component. | Hold for identity; refine to the attributable part. |
| 2. Boundaries | A cited record identifies the boundary and expected flow. | Hold for the role policy or contract. Authentication alone is not a flaw. |
| 3. Hypothesis | A discrete observation, the expected control and a plausible benign alternative are recorded. | Keep a supported observation Informational. |
| 3.5 Primitive | One variable is isolated and a control run contradicts the benign alternative. | Hold; refine the payload or the parameter. |
| 4. Interpretation | The record supports the difference, or shows parser behavior is immaterial. | Hold for context; refine if normalization or version weakens it. |
| 5. Evidence | Redacted, attributable, seeded evidence documents the control failure and its control run. | Hold as Suspected; close False Positive only on matching refutation. |
| 5.5 Reproduced | Three clean seeded runs give the same result, or a code path at the affected revision fails for every reaching input. | Keep as PoC-level Suspected. One run is not reproduction. |
| 6. Impact | Evidence supports one specific consequence in the claimed context. | Narrow the impact or hold. Do not infer downstream. |
| 7. Repeatability | Independent records match in comparable conditions, and cleanup is proven. | Hold Confirmed. Copies are not independence. |
| 8. Report | Status is Confirmed, citations and redactions complete, scope still applies. | Hold the report; send an internal triage note instead. |
| 9. Follow-up | Human decisions plus patch, deployment or disclosure records back the milestone. | Keep that milestone open. |

## Work modes

Choose before touching evidence. Breadth for a supplied asset list: dedupe noisy inventory, treat one service on many hosts as one codebase, cap depth at A1 per host until one is selected. Depth for a single versioned component: follow one control end to end, all the way to A4 if the budget holds. Never run breadth at A3 across many hosts.

## Case status checklist

Record on request or at session end: scope, preflight block, workspace, identity, mode, level granted and current, budget remaining, boundary map, sink trace, parser comparison, primitive, PoC harness and seed, evidence set, impact rung, repeatability count, cleanup status, report status, patch owner, publication agreement. Mark missing items open, never complete.

Return the register, decision log and artifact manifest as one Markdown block the researcher can save.
