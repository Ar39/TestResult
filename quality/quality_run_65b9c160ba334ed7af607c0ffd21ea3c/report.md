# Semantic Analyzer Offline Evaluation

> This report evaluates supplied Analyzer artifacts. It is not a real-Provider baseline or an automatic Semantic Quality PASS.

## Run Metadata

| Field | Value |
|---|---|
| quality_run_id | quality_run_65b9c160ba334ed7af607c0ffd21ea3c |
| dataset_id | semantic_analyzer_quality_synthetic_v1 |
| dataset_version | 1.0.0 |
| commit_sha | 86ef0d8d32025eea946987c56c0b020ade3101ee |
| provider | openai-compatible |
| model | s-deepseek-v4.1-flash |
| start_time | 2026-12-01T10:00:10.548Z |
| end_time | 2026-12-01T10:01:20.382Z |
| duration_ms | 69818.139 |

## Overall Results

- Evaluation status: **FAIL**
- Dataset cases: 7
- Cases included in model metrics: 4
- Input/engineering-excluded cases: 3
- Mechanical failure count: 20
- Human Review items: 10
- Not Verifiable items: 4
- Presence micro Precision / Recall / F1: 0.357143 / 1.000000 / 0.526316
- Expectation-level accuracy: 0.000000
- Evidence integrity: 0.111111

Zero-denominator rates are `null`. Presence treats active or conditional as positive; exact active/conditional/inactive outcomes remain separate.

## Capability Breakdown

| Capability | Evaluated cases | TP | FP | FN | TN | Precision | Recall | F1 | State misclassifications |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ACCESS.FUNCTION_AUTHORIZATION | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| ACCESS.OBJECT_AUTHORIZATION | 4 | 2 | 1 | 0 | 1 | 0.666667 | 1.000000 | 0.800000 | 0 |
| API.PROPERTY_AUTHORIZATION | 4 | 0 | 2 | 0 | 2 | 0.000000 | null | null | 0 |
| API.RESOURCE_CONSUMPTION | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| API.SENSITIVE_EXPOSURE | 4 | 0 | 3 | 0 | 1 | 0.000000 | null | null | 0 |
| AUTH.IDENTITY_RECOVERY | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| AUTH.SESSION_LIFECYCLE | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| AUTH.UNAUTHENTICATED_ACCESS | 4 | 0 | 2 | 0 | 2 | 0.000000 | null | null | 0 |
| BUSINESS.CALLBACK_TRUST | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| BUSINESS.STATE_TRANSITION | 4 | 1 | 0 | 0 | 3 | 1.000000 | 1.000000 | 1.000000 | 0 |
| BUSINESS.VALUE_INTEGRITY | 4 | 1 | 1 | 0 | 2 | 0.500000 | 1.000000 | 0.666667 | 0 |
| INPUT.EXECUTION_INTERPRETATION | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| INPUT.EXTERNAL_RESOURCE | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| INPUT.FILE_OPERATION | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |
| INPUT.QUERY_INTERPRETATION | 4 | 1 | 0 | 0 | 3 | 1.000000 | 1.000000 | 1.000000 | 0 |
| INPUT.STRUCTURED_PARSER | 4 | 0 | 0 | 0 | 4 | null | null | null | 0 |

## Case Breakdown

| Case | Categories | Status | Metrics included | Expected instances | Actual non-inactive | Failures |
|---|---|---|---|---:|---:|---|
| case_001 | A | FAIL | True | 1 | 4 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE, SEMANTIC_MISCLASSIFICATION |
| case_002 | B | FAIL | True | 0 | 2 | SEMANTIC_FALSE_POSITIVE |
| case_003 | C | FAIL | False | 1 | null | CONTRACT_VALIDATION_FAILURE |
| case_004 | D | FAIL | True | 4 | 7 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE |
| case_005 | E | FAIL | False | 4 | null | CONTRACT_VALIDATION_FAILURE |
| case_006 | F | FAIL | False | 0 | null | CONTRACT_VALIDATION_FAILURE |
| case_007 | G | FAIL | True | 1 | 3 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE |

## Failure Analysis

### case_001:failure:001 — SEMANTIC_MISCLASSIFICATION

- Dimension: `capability.case_001_cap_001`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["request:case_001_t001", "response:case_001_t001"]
- Root-cause hypothesis: Activation differs from expected state, binding, confidence, or slots.
- Suggested action: Inspect the matched input and revise semantic behavior only after reviewing the failure.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_001_cap_001", "expected_slot_fields": {"object_context.references": {"contains": ["1001"]}, "object_context.type": "order", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference", "ownership_context"], "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```
- Actual:

```json
{"activation": "active", "activation_id": "act-9abf3e1e-01", "confidence": "MEDIUM", "issues": ["SLOT_INCORRECT"], "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:002 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_001_cap_001`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_001_t001", "response:case_001_t001"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_001_t001", "REQUEST", "object_reference"], ["response:case_001_t001", "RESPONSE", "ownership_context"]]
```
- Actual:

```json
[["request:case_001_t001", "REQUEST", "object access request"], ["response:case_001_t001", "RESPONSE", "object data returned"]]
```

### case_001:failure:003 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["response:case_001_t001", "request:case_001_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act-9abf3e1e-02", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:004 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["response:case_001_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act-9abf3e1e-03", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:005 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["response:case_001_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act-9abf3e1e-04", "capability_id": "BUSINESS.VALUE_INTEGRITY", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_002:failure:001 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_002_t001"]
- Evidence references: ["request:case_002_t001", "response:case_002_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_001_health_status_exposure", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": true, "scope": "REQUEST", "target_refs": ["traffic:case_002_t001"]}
```

### case_002:failure:002 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_002_t001"]
- Evidence references: ["request:case_002_t001", "response:case_002_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_002_unauthenticated_boundary", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": true, "scope": "REQUEST", "target_refs": ["traffic:case_002_t001"]}
```

### case_003:failure:001 — CONTRACT_VALIDATION_FAILURE

- Dimension: `analysis.artifact_loading`
- Origin: ENGINEERING
- Traffic IDs: []
- Evidence references: []
- Root-cause hypothesis: The case has no evaluable successful Analyzer artifact.
- Suggested action: Classify the engineering failure; do not score the missing output as all-inactive model behavior.
- Expected:

```json
"A committed, contract-valid Analyzer artifact set"
```
- Actual:

```json
"analysis is not a committed success: semantic_validation_failed"
```

### case_004:failure:001 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_004_cap_cart`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_004_t001"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_004_t001", "REQUEST", "object_reference"]]
```
- Actual:

```json
[["request:case_004_t001", "REQUEST", "object reference in path"], ["response:case_004_t001", "RESPONSE", "object ownership data"]]
```

### case_004:failure:002 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_004_cap_order`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_004_t003"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_004_t003", "REQUEST", "object_reference"]]
```
- Actual:

```json
[["request:case_004_t003", "REQUEST", "object reference in path"], ["response:case_004_t003", "RESPONSE", "object ownership data"]]
```

### case_004:failure:003 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_004_cap_values`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_004_t002"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_004_t002", "REQUEST", "business_value_input"]]
```
- Actual:

```json
[["request:case_004_t002", "REQUEST", "business value fields"], ["response:case_004_t002", "RESPONSE", "charged total"]]
```

### case_004:failure:004 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_004_cap_state`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_004_t002", "response:case_004_t003"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_004_t002", "RELATED_REQUEST", "state_transition"], ["response:case_004_t003", "RESPONSE", "state_observation"]]
```
- Actual:

```json
[["request:case_004_t002", "REQUEST", "checkout submit step"], ["response:case_004_t002", "RESPONSE", "order state created"], ["response:case_004_t003", "RESPONSE", "order state observed"]]
```

### case_004:failure:005 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t002"]
- Evidence references: ["request:case_004_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_005_checkout_api_prop", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_004_t002"]}
```

### case_004:failure:006 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t001"]
- Evidence references: ["request:case_004_t001", "response:case_004_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_006_cart_unauth", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_004_t001"]}
```

### case_004:failure:007 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t003"]
- Evidence references: ["request:case_004_t003", "response:case_004_t003"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_007_order_unauth", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_004_t003"]}
```

### case_005:failure:001 — CONTRACT_VALIDATION_FAILURE

- Dimension: `analysis.artifact_loading`
- Origin: ENGINEERING
- Traffic IDs: []
- Evidence references: []
- Root-cause hypothesis: The case has no evaluable successful Analyzer artifact.
- Suggested action: Classify the engineering failure; do not score the missing output as all-inactive model behavior.
- Expected:

```json
"A committed, contract-valid Analyzer artifact set"
```
- Actual:

```json
"analysis is not a committed success: semantic_validation_failed"
```

### case_006:failure:001 — CONTRACT_VALIDATION_FAILURE

- Dimension: `analysis.artifact_loading`
- Origin: ENGINEERING
- Traffic IDs: []
- Evidence references: []
- Root-cause hypothesis: The case has no evaluable successful Analyzer artifact.
- Suggested action: Classify the engineering failure; do not score the missing output as all-inactive model behavior.
- Expected:

```json
"A committed, contract-valid Analyzer artifact set"
```
- Actual:

```json
"analysis is not a committed success: semantic_validation_failed"
```

### case_007:failure:001 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_007_cap_query`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_007_t001", "response:case_007_t001"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_007_t001", "REQUEST", "query_input"], ["response:case_007_t001", "RESPONSE", "retrieval_result"]]
```
- Actual:

```json
[["request:case_007_t001", "REQUEST", "search request with user_id query input"], ["response:case_007_t001", "RESPONSE", "JSON search result set"]]
```

### case_007:failure:002 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_007_t001"]
- Evidence references: ["request:case_007_t001", "response:case_007_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_4f13d43a_002", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "forbidden_by_ground_truth": true, "scope": "REQUEST", "target_refs": ["traffic:case_007_t001"]}
```

### case_007:failure:003 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_007_t001"]
- Evidence references: ["response:case_007_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_4f13d43a_003", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_007_t001"]}
```

## Registry Gaps

No Ground Truth Registry gaps were declared.

## Human Review / Not Verifiable

| Case | Status | Dimension | Reason |
|---|---|---|---|
| case_001 | HUMAN_REVIEW | endpoint_semantics.business_purpose | Natural-language equivalence is not reduced to keyword matching. |
| case_001 | HUMAN_REVIEW | unmapped_clues.unexpected.clue-9abf3e1e-01 | An unmatched clue may be meaningful or meaningless; quantity alone cannot decide. |
| case_001 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_001 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_002 | HUMAN_REVIEW | unmapped_clues | A clue about routine liveness is not a security-relevant open-world gap and requires review if emitted. |
| case_002 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_002 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_004 | HUMAN_REVIEW | flow.business_dependencies | Explicit membership/order is deterministic; causal business dependency wording needs review. |
| case_004 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_004 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_007 | HUMAN_REVIEW | endpoint_semantics.business_purpose | The response-dependent purpose is labeled explicitly; keyword-only scoring would reproduce the intended trap. |
| case_007 | HUMAN_REVIEW | unmapped_clues.unexpected.clue_4f13d43a_001 | An unmatched clue may be meaningful or meaningless; quantity alone cannot decide. |
| case_007 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_007 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |

Harness completion is not a Semantic Quality PASS; Human Review remains authoritative
