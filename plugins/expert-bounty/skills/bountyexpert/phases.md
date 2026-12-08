# Field guide

Each row gives the decision to make from existing records and the condition for finishing it. Operational testing steps are represented by review criteria rather than executable procedures.

| Phase | Review | Exit record |
|---|---|---|
| 0. Preparation | Record policy date, inclusions, exclusions, safe harbor, automation limits, sensitive-data rules, researcher identification requirements, and time budget. Keep histories separate. Record timestamps and a private reference to source IP if relevant. | One dated scope note per program, including unresolved terms. |
| 1. Selection | In breadth mode, group supplied inventory by service identity, retaining aliases and existing status, title, and screenshot references. In depth mode, identify one product, revision, architecture notes, release history, and local environment version. | A bounded inventory or a versioned component brief, with a reason for the choice. |
| 2. Surface map | From web routes, API contracts, role descriptions, mobile manifests, or device documentation, draw component and protocol edges. Label caller, expected parameter type, parser, and tenant boundary. | One page showing who trusts which input. Mark undocumented edges unknown. |
| 3. Code or traffic | Check whether user input reaches a sensitive sink without the expected control. Java and Kotlin: XML parsers with DTD or external entities enabled, object deserialization, command execution. JavaScript and TypeScript: user-controlled object keys without prototype guards, custom sandbox allowlists, dynamic code execution, signing secrets reused for other purposes. Python: templates built from user input, unsafe deserialization, shell execution. Go and HTTP layers: case-sensitive or duplicate header handling, SQL built with string formatting. PHP: deserialization and dynamic includes. C and C++: unbounded copies, unchecked integer sizes, object lifetimes in callbacks. If source is unavailable, compare existing redacted traces. | A cited control and counterevidence. A matched function name alone is insufficient. |
| 4. Parser agreement | Compare documented handling of URL authority, headers, template data, internal metadata and routing paths across adjacent components. Note where a capture tool normalized the record. | Two cited interpretations or an explicit evidence gap. |
| 5. Minimum evidence | Assess whether the smallest existing screenshot, log line or code excerpt supports the exact effect claimed. Check ownership of test data. Exclude secrets and third-party records. | One redacted reference with expected and observed behavior. |
| 6. Impact | Separate the observed boundary failure from hypothetical consequences involving sessions, interpreters, service identity, or tenant isolation. Identify the control that should contain the effect. | An impact statement ending at the last supported consequence. |
| 7. Confidence | Check for independent clean-session evidence, version match and confounders. Shared dependencies do not prove other installations are affected. | Confirmed assets listed separately from unknowns; severity rationale or score deferred. |
| 8. Report | Lead with impact, cite the component and artifact, give the maintainer a concrete fix and expected regression result. | A reader can locate each material claim without the research diary. |
| 9. Disclosure | Record the official channel, encryption requirement, triager questions, patch status, credit, advisory ID and agreed publication terms. Track payment separately if applicable. | Dated handoff and closure status. No assumed publication deadline. |

## Decision gates

Apply these to the supplied record, not to a sequence of tool calls. Jump to a relevant gate if its prerequisites already have evidence. If a prerequisite changes, revisit only the decisions that depended on it.

| Gate | Advance only when | Otherwise |
|---|---|---|
| 0. Scope | A dated policy clause covers the asset and edition without a conflicting exclusion. | Hold on ambiguity; close the scope review on explicit exclusion. |
| 1. Selection | Supplied records identify a bounded inventory or a versioned component. | Hold for the missing identity or refine to the part with reliable attribution. |
| 2. Boundaries | A cited record identifies the boundary and expected access or data flow. | Hold for the existing role policy or contract; authentication alone does not imply a flaw. |
| 3. Hypothesis | A discrete observation, expected control and plausible alternative are recorded. | Keep a supported observation Informational if it does not support a failure hypothesis. |
| 4. Interpretation | The record supports the claimed difference, or shows parser behavior is immaterial to the hypothesis. | Hold for context; refine if normalization or differing versions weaken the claim. |
| 5. Evidence | Redacted, attributable evidence documents the alleged control failure. | Hold a concrete but inconclusive hypothesis; close as False Positive only on matching refutation. |
| 6. Impact | The evidence supports a specific security consequence in the claimed context. | Narrow the impact or hold. Do not infer downstream effects. |
| 7. Repeatability | Independent records support the same failure in comparable conditions, or a cited code path at a named revision makes the failure deterministic for every input that reaches it. | Hold the Confirmed label if the event is isolated, the second record is a copy, or the code citation does not match the affected version. |
| 8. Report | The hypothesis is Confirmed, citations and redactions are complete, and scope still applies. | Hold the vulnerability report or share an explicitly labeled internal triage note. Send drafts to a human reviewer only. |
| 9. Follow-up | Human decisions and the relevant patch, deployment, or disclosure records support the stated milestone. | Keep the specific milestone open. Human owners handle submission and publication. |

## Work modes

Choose a mode before reviewing evidence. Use breadth mode for a supplied asset list: deduplicate noisy inventory records and treat one service on many hosts as one codebase. Use depth mode for a single versioned component: follow one control through it.

## Case status checklist

When the researcher asks for a status summary or ends a session, record: scope, workspace, identity requirement, mode, boundary map, code or trace citation, parser comparison, minimum evidence, impact limit, independent confirmation status, report status, patch owner and publication agreement. Mark missing items open rather than complete.
