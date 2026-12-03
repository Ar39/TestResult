# Phase 2H-1R-2 — Case 006 Human Decision Record

## Decision status

- **Decision ID**: `HD-2H1R2-C006`
- **Record type**: Proposed Decision pending human input; this is not a Resolution Record.
- **Reviewer**: `NOT_PROVIDED`
- **Decision**: `PENDING`
- **Decision rationale**: No explicit human decision input exists for Intent/Result scope, minimum outcome Evidence, or the retained Unmapped Clue disposition.
- **Decision timestamp**: `NOT_PROVIDED`
- **Record generated at**: `2026-12-03T12:08:04Z`
- **Selected Option**: `NONE — PENDING`
- **Proposal status**: **NOT_APPROVED**
- **Ground Truth SHA256 before**: `d47793aadb2a72b2f548fcf23be580683ea79a18cc114ade216073a5a28f101f`
- **Ground Truth SHA256 after**: `d47793aadb2a72b2f548fcf23be580683ea79a18cc114ade216073a5a28f101f`
- **Ground Truth amendment**: `NO_CHANGES`
- **Capability Registry amendment**: `NO_CHANGES`

## 1. Original evidence reviewed

Paths below are relative to the `decisionPentest` repository unless stated otherwise.

| Evidence | Path / identity | SHA256 or status |
|---|---|---|
| Ground Truth | `tests/semantic_quality/dataset/cases/case_006/ground_truth.json` | `d47793aadb2a72b2f548fcf23be580683ea79a18cc114ade216073a5a28f101f` |
| Original Traffic | `tests/semantic_quality/dataset/cases/case_006/traffic.json` | `ed9c7ae7fcd194316b475f77f4810f762fbdba7bac8e7651f0be9b9b6b354fe8` |
| Prior Human Review | `runs/quality/phase_2h_1_ground_truth_review/case_006_review.md` | Reviewed; no human approval supplied |
| Prior decision register | `runs/quality/phase_2h_1r_freeze_amendment/case_006_decision.md` | `1a910501cf5e72fcbc3513ad701a1bd62f6dda688f7b1ccf64ac2ee6b51200d2` |
| Provider Raw Response | `runs/quality/quality_run_65b9c160ba334ed7af607c0ffd21ea3c/raw_responses/case_006_partition_0001.json` | `3f24fa04271d777e6265db0f86675ed84792fcfcf15c43a38a2e8c00002da093` |
| Deterministic parsed response | Same quality run, `parsed_outputs/case_006_partition_0001.json` | `b7c13584b6c7a660c59cd5b15a36f08080b2260a2b723b1574dec121adb2abad` |
| Analyzer execution | Same quality run, `case_results/case_006/analyzer/execution.json` | `FAILED`; `output_artifact=null` |
| Merge Output | Same quality run | **NOT_CREATED** because strict validation failed |
| Evaluator Output | Same quality run, `case_results/case_006/evaluation.json` | `c306f960241962cdabf5dc218f873a76ed52b1658fd218d6baec7f8c75da0c8e` |

The Provider response and parsed response are historical artifacts from `quality_run_65b9c160ba334ed7af607c0ffd21ea3c`; **no Provider call was executed in Phase 2H-1R-2**.

### Runtime evidence boundary

- The Provider envelope returned textual JSON content. The deterministic JSON parse succeeded.
- Strict validation failed because `BUSINESS.STATE_TRANSITION` used `scope=REQUEST`, while that Capability allows only `ENDPOINT` or `FLOW` scope.
- No valid committed Analyzer Output or Merge Output was created. The Evaluator returned `CONTRACT_VALIDATION_FAILURE`, set `metrics_included=false`, and did not score the Clue semantically.
- The uncommitted parsed response contains a Clue with `analytics`, `REVOKED`, request and response Evidence, and `recommended_action=RETAIN_FOR_REVIEW`; however, it uses `mapping_status=PARTIAL`, which differs from the Ground Truth `UNMAPPED` expectation.
- The parsed response also contains an observed prior state `GRANTED` in a Capability slot. The captured Traffic does not directly establish that prior state. This unvalidated content must not be promoted into Ground Truth.

## 2. Intent and Result in the original Traffic

Request:

```json
{
  "consent_id": "consent-22",
  "purpose": "analytics",
  "revoked": true
}
```

Response:

```json
{
  "consent_id": "consent-22",
  "analytics": "REVOKED",
  "recorded": true
}
```

| Question | Evidence-based assessment |
|---|---|
| Meaning of `purpose=analytics` | It identifies the processing purpose/scope to which the revocation applies. It is part of the revocation Intent and business-object context. |
| Meaning of `state=REVOKED` | Under the proposed Intent + Result interpretation, it is the service-reported Required Semantic Result, not merely request context. |
| Is Request Evidence sufficient for `REVOKED`? | No. `revoked=true` expresses the requested operation/intent; it does not prove completion or persisted outcome. |
| Is Response Evidence needed? | Yes for a Clue that asserts the resulting `REVOKED` state. `analytics=REVOKED` and `recorded=true` are the direct outcome Evidence. |
| Keep `UNMAPPED`? | Proposed yes. Generic Capabilities do not fully represent privacy-consent purpose and lifecycle semantics. |
| Keep `RETAIN_FOR_REVIEW`? | Proposed yes. The observation is useful and requires human review rather than automatic Capability creation or disposal. |

## 3. Proposed Decision — NOT APPROVED

**Proposed Option B: Intent + Result.** This option is not selected or approved by a human.

1. Request Evidence supports the revocation operation, Intent, and `purpose=analytics`.
2. Response Evidence supports the resulting `state=REVOKED` and persistence acknowledgement.
3. The expected Clue retains both observed values: `purpose=analytics` and `state=REVOKED`.
4. Retain the required Request Evidence triple:
   - `ref=request:case_006_t001`
   - `source=REQUEST`
   - `role=consent_lifecycle`
5. Add a proposed minimum Response Evidence triple:
   - `ref=response:case_006_t001`
   - `source=RESPONSE`
   - `role=consent_result`
6. Preserve `mapping_status=UNMAPPED`.
7. Preserve `recommended_action=RETAIN_FOR_REVIEW`.
8. Do not add a privacy-consent Capability or any other Capability Registry entry to make this Case pass.

The proposed `consent_result` role is part of the proposal. A reviewer who requires another role or Evidence representation must use `MODIFY_PROPOSED` and provide the exact replacement and rationale.

### Proposal rationale

The request and response prove different things. Treating the request's `revoked=true` as proof of final state would conflate caller Intent with service Result. Option B preserves both semantic dimensions and their direct Evidence while retaining the intentional Registry gap.

This rationale does **not** constitute human approval.

## 4. Difference from current Ground Truth

| Dimension | Current Ground Truth | Proposal difference |
|---|---|---|
| Semantic scope | Contains `purpose=analytics` and `state=REVOKED`, but does not explicitly choose Intent-only, Intent + Result, or Result-focused. | Explicitly selects Intent + Result for review. |
| Minimum Evidence | Requires only `request:case_006_t001` / `REQUEST` / `consent_lifecycle`. | Retains that triple and adds `response:case_006_t001` / `RESPONSE` / `consent_result`. |
| Evaluation notes | Says the required result is a retained Clue “with request evidence.” | Would require an approved note revision distinguishing request Intent Evidence from response Result Evidence. |
| Mapping status | `UNMAPPED` | Unchanged. Historical parsed `PARTIAL` would not satisfy the proposal. |
| Recommended action | `RETAIN_FOR_REVIEW` | Unchanged. |
| Registry | No dedicated privacy-consent Capability. | Unchanged; no Capability is created for Benchmark passage. |

The current Ground Truth is Schema-valid, but its request-only minimum does not fully express direct support for the final-state assertion. The proposal strengthens the Evidence requirement; it does not lower the test.

## 5. Impact if a human approves Option B

### Semantic Analyzer

- Preserve the consent-revocation Clue with both purpose and resulting state.
- Bind request Evidence to Intent/purpose and response Evidence to Result.
- Emit `UNMAPPED` and `RETAIN_FOR_REVIEW`, even when acceptable generic related Capabilities are present.
- Do not infer an unsupported prior state such as `GRANTED`, and do not create a new Capability.

### Evidence Binding

- `request:case_006_t001` is necessary for Intent/purpose.
- `response:case_006_t001` is necessary for the reported `REVOKED` Result and must refer to the captured response.
- Additional valid Evidence may remain allowed, but it cannot replace either required minimum triple.
- The exact Evidence role must follow the approved Resolution Record, not this unapproved proposal.

### Evaluator and Benchmark Scorer

- The Ground Truth `required_evidence` set would gain the approved response triple; the existing subset check can enforce its presence.
- Observed-value checks must continue to require both `analytics` and `REVOKED`; `mapping_status=PARTIAL` must not receive `UNMAPPED` credit.
- The current evaluator checks value presence and Evidence triples, not a cryptographic or per-field proof that one particular value came from one particular payload field. If the human decision requires machine-enforced per-value Intent/Result binding, that is an explicit evaluator enhancement and needs separate tests; it must not be assumed from the current implementation.
- Human semantic-equivalence review remains necessary. Passing structural checks alone is not a semantic quality approval.

### Ground Truth and Dataset

- Approval of Option B implies a Ground Truth amendment for minimum Response Evidence and corresponding evaluation notes, unless the human explicitly places the requirement only in an external approved contract.
- Any source byte amendment requires before-version preservation, an approved diff, reviewer/timestamp, a recomputed Case and Dataset fingerprint, and updated approval provenance.
- No amendment is authorized or applied in this phase.

## 6. Required human action

Use `human_decision_input.md` with Decision ID `HD-2H1R2-C006` and select exactly one of:

- `APPROVE_PROPOSED`
- `REJECT_PROPOSED`
- `MODIFY_PROPOSED` — modified content and rationale are mandatory
- `DEFER` — Case 006 remains blocked

Until explicit input is supplied, this Case remains **PENDING**, no Resolution Record is generated, Ground Truth remains unchanged, and Phase 2H-2 remains **NO-GO**.
