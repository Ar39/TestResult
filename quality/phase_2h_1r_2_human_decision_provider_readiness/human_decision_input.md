# Phase 2H-1R-2 — Human Decision Input Template

> **Status: UNFILLED TEMPLATE — NOT A HUMAN DECISION**
>
> No human decision input had been received when this file was generated. Completing this template outside the agent session and returning it as an explicit project-owner decision is required before any Resolution Record or Ground Truth amendment is created.

## Instructions

1. Use an unambiguous reviewer identity and an ISO-8601 UTC timestamp. Do not use `Claude`, `Codex`, `automation`, or a job name as the human Reviewer.
2. For each proposed Case decision, select exactly one of `APPROVE_PROPOSED`, `REJECT_PROPOSED`, `MODIFY_PROPOSED`, or `DEFER`.
3. A rationale is mandatory for every decision.
4. `MODIFY_PROPOSED` requires the complete modified semantic content and the reason for each modification.
5. `DEFER` keeps the corresponding Case blocked. Rejection also blocks Phase 2H-2 until a new approved proposal exists.
6. Deterministic audit `PASS`/`VERIFIED` is not human approval.
7. No source Ground Truth, Dataset Manifest, Capability Registry, Prompt, or frozen Provider configuration may be changed until the applicable decision and amendment scope are explicitly approved.

---

## A. Case 005 — Cross-Partition Semantics

- **Decision ID**: `HD-2H1R2-C005`
- **Proposal under review**: `case_005_human_decision_record.md`
- **Reviewer identity**: `<REQUIRED>`
- **Decision timestamp (UTC)**: `<REQUIRED>`
- **Decision — choose one**: `<APPROVE_PROPOSED | REJECT_PROPOSED | MODIFY_PROPOSED | DEFER>`
- **Rationale**: `<REQUIRED>`

### Required only for MODIFY_PROPOSED

Provide a complete replacement for every changed item; unchanged items may be incorporated by explicit reference.

- **Observation Cardinality**: `<MODIFIED VALUE OR UNCHANGED>`
- **Independent local object-bearing Activation rule**: `<MODIFIED RULE OR UNCHANGED>`
- **Partition-local Evidence binding rule**: `<MODIFIED RULE OR UNCHANGED>`
- **Independent global Relationship Evidence rule**: `<MODIFIED RULE OR UNCHANGED>`
- **Cross-partition aggregation owner**: `<MODIFIED OWNER OR UNCHANGED>`
- **Analyzer Merge responsibility**: `<MODIFIED RESPONSIBILITY OR UNCHANGED>`
- **Modification rationale**: `<REQUIRED FOR MODIFY_PROPOSED>`
- **Exact authorized Ground Truth/evaluator amendment, if any**: `<EXACT PATCH OR EXTERNAL-ONLY DECISION>`

---

## B. Case 006 — Intent and Result Semantics

- **Decision ID**: `HD-2H1R2-C006`
- **Proposal under review**: `case_006_human_decision_record.md` — proposed Option B, Intent + Result
- **Reviewer identity**: `<REQUIRED>`
- **Decision timestamp (UTC)**: `<REQUIRED>`
- **Decision — choose one**: `<APPROVE_PROPOSED | REJECT_PROPOSED | MODIFY_PROPOSED | DEFER>`
- **Rationale**: `<REQUIRED>`

### Required only for MODIFY_PROPOSED

- **Selected semantic scope (Intent-only / Intent + Result / Result-focused / other)**: `<REQUIRED>`
- **Semantic role of `purpose=analytics`**: `<REQUIRED>`
- **Semantic role of `state=REVOKED`**: `<REQUIRED>`
- **Minimum Request Evidence triple(s)**: `<REQUIRED>`
- **Minimum Response Evidence triple(s), or explicit rejection with rationale**: `<REQUIRED>`
- **`mapping_status` decision**: `<REQUIRED>`
- **`recommended_action` decision**: `<REQUIRED>`
- **Capability Registry decision**: `<NO_CHANGES OR EXACT APPROVED CHANGE>`
- **Modification rationale**: `<REQUIRED FOR MODIFY_PROPOSED>`
- **Exact authorized Ground Truth/evaluator amendment, if any**: `<EXACT PATCH OR EXTERNAL-ONLY DECISION>`

---

## C. Ground Truth Approval and Amendment Scope

These decisions are separate from A and B. Approving a proposal does not automatically approve every Ground Truth case or authorize source-provenance edits.

- **Reviewer identity**: `<REQUIRED>`
- **Decision timestamp (UTC)**: `<REQUIRED>`
- **Approval scope — choose one**: `<EXTERNAL_RECORD_ONLY | AUTHORIZE_SOURCE_PROVENANCE_UPDATE | DEFER>`
- **Scope rationale**: `<REQUIRED>`

For every row, replace `PENDING` with `APPROVE_GROUND_TRUTH`, `REJECT_GROUND_TRUTH`, or `DEFER`, and supply a rationale. `DEFER` is blocking.

| Decision ID | Case | Human decision | Rationale |
|---|---|---|---|
| `HD-2H1R2-GT-C001` | case_001 | `<REQUIRED>` | `<REQUIRED>` |
| `HD-2H1R2-GT-C002` | case_002 | `<REQUIRED>` | `<REQUIRED>` |
| `HD-2H1R2-GT-C003` | case_003 | `<REQUIRED>` | `<REQUIRED>` |
| `HD-2H1R2-GT-C004` | case_004 | `<REQUIRED>` | `<REQUIRED>` |
| `HD-2H1R2-GT-C005` | case_005 | `<REQUIRED>` | `<REQUIRED>` |
| `HD-2H1R2-GT-C006` | case_006 | `<REQUIRED>` | `<REQUIRED>` |
| `HD-2H1R2-GT-C007` | case_007 | `<REQUIRED>` | `<REQUIRED>` |

If any Ground Truth bytes are authorized to change, attach the exact approved diff, before-version reference, reviewer, timestamp, and rationale. A new Case/Dataset fingerprint must then be computed from the changed bytes; the old fingerprint must not be retained as if content were unchanged.

---

## D. Provider Configuration Decisions

### D1. Timeout

- **Decision ID**: `HD-2H1R2-PROVIDER-TIMEOUT`
- **Verified current value**: `SEMANTIC_LLM_TIMEOUT=10000` seconds = 2h 46m 40s
- **Unapproved proposal**: `120.0` seconds; explicit unit `seconds`
- **Reviewer identity**: `<REQUIRED>`
- **Decision timestamp (UTC)**: `<REQUIRED>`
- **Decision — choose one**: `<APPROVE_PROPOSED_120_SECONDS | KEEP_CURRENT_10000_SECONDS | MODIFY_PROPOSED | DEFER>`
- **Modified value and explicit unit, if applicable**: `<VALUE_AND_UNIT>`
- **Rationale**: `<REQUIRED>`
- **Authorization to update the formal frozen preflight configuration**: `<YES_EXACT_SCOPE | NO>`

### D2. Prompt Version

- **Decision ID**: `HD-2H1R2-PROMPT-VERSION`
- **Unapproved proposal**: label `semantic_analyzer_prompt_v2`, bound to unchanged SYSTEM_PROMPT SHA256 `e13d2569c139d4dcd67a575e989c3ff470f2a32b1df54e57dd905ea9c99ab062`
- **Reviewer identity**: `<REQUIRED>`
- **Decision timestamp (UTC)**: `<REQUIRED>`
- **Decision — choose one**: `<APPROVE_PROPOSED | REJECT_PROPOSED | MODIFY_PROPOSED | DEFER>`
- **Modified version/binding, if applicable**: `<VALUE>`
- **Rationale**: `<REQUIRED>`
- **Prompt content change authorized?**: `<NO | YES_WITH_EXACT_SEPARATE_AMENDMENT>`

### D3. Provider-default Temperature

- **Decision ID**: `HD-2H1R2-PROVIDER-TEMPERATURE`
- **Current request behavior**: Temperature omitted; effective value is Provider default
- **Reviewer identity**: `<REQUIRED>`
- **Decision timestamp (UTC)**: `<REQUIRED>`
- **Decision — choose one**: `<APPROVE_PROVIDER_DEFAULT | REQUIRE_EXPLICIT_NUMERIC_VALUE | DEFER>`
- **Explicit numeric value, if required**: `<VALUE>`
- **Rationale**: `<REQUIRED>`

---

## E. Real Provider Preflight Authorization

No real Provider call is authorized by this template's existence. If live execution is requested, the project owner must explicitly supply all fields below. Approval of offline tests, Case semantics, or configuration values is **not** live-call authorization.

- **Explicit authorization statement**: `<I AUTHORIZE THE LIMITED REAL PROVIDER PREFLIGHT / I DO NOT AUTHORIZE>`
- **Reviewer identity**: `<REQUIRED>`
- **Authorization timestamp (UTC)**: `<REQUIRED>`
- **Approved Provider / model / endpoint identity**: `<REQUIRED>`
- **Approved synthetic Case and Partition scope**: `<REQUIRED>`
- **Maximum real Provider calls**: `<REQUIRED POSITIVE INTEGER>`
- **Maximum token/cost budget**: `<REQUIRED>`
- **Approved Timeout in seconds**: `<REQUIRED>`
- **Data-sensitivity confirmation**: `<CONFIRM SYNTHETIC/NONSECRET DATA ONLY>`
- **Raw message.content persistence approved**: `<YES | NO>`
- **Authorization rationale/scope limits**: `<REQUIRED>`

Only after explicit input is returned may the corresponding Resolution Records be generated. No section of this template has been completed by automation.
