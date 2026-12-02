# Semantic Analyzer Offline Evaluation

> This report evaluates supplied Analyzer artifacts. It is not a real-Provider baseline or an automatic Semantic Quality PASS.

## Run Metadata

| Field | Value |
|---|---|
| quality_run_id | quality_run_3d6e9a6215b14348ae53655055b62eac |
| dataset_id | semantic_analyzer_quality_synthetic_v1 |
| dataset_version | 1.0.0 |
| commit_sha | 59515e80cf6c341c846f14c5a1817eed699a46ec |
| provider | openai-compatible |
| model | s-deepseek-v4.1-flash |
| start_time | 2026-12-02T06:01:27.687Z |
| end_time | 2026-12-02T06:02:56.248Z |
| duration_ms | 88537.719 |

## Overall Results

- Evaluation status: **FAIL**
- Dataset cases: 7
- Cases included in model metrics: 7
- Input/engineering-excluded cases: 0
- Mechanical failure count: 37
- Human Review items: 19
- Not Verifiable items: 7
- Presence micro Precision / Recall / F1: 0.275862 / 1.000000 / 0.432432
- Expectation-level accuracy: 0.000000
- Evidence integrity: 0.146341

Zero-denominator rates are `null`. Presence treats active or conditional as positive; exact active/conditional/inactive outcomes remain separate.

## Capability Breakdown

| Capability | Evaluated cases | TP | FP | FN | TN | Precision | Recall | F1 | State misclassifications |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ACCESS.FUNCTION_AUTHORIZATION | 7 | 0 | 1 | 0 | 6 | 0.000000 | null | null | 0 |
| ACCESS.OBJECT_AUTHORIZATION | 6 | 4 | 1 | 0 | 1 | 0.800000 | 1.000000 | 0.888889 | 1 |
| API.PROPERTY_AUTHORIZATION | 7 | 0 | 4 | 0 | 3 | 0.000000 | null | null | 0 |
| API.RESOURCE_CONSUMPTION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| API.SENSITIVE_EXPOSURE | 7 | 0 | 4 | 0 | 3 | 0.000000 | null | null | 0 |
| AUTH.IDENTITY_RECOVERY | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| AUTH.SESSION_LIFECYCLE | 7 | 0 | 1 | 0 | 6 | 0.000000 | null | null | 0 |
| AUTH.UNAUTHENTICATED_ACCESS | 7 | 0 | 4 | 0 | 3 | 0.000000 | null | null | 0 |
| BUSINESS.CALLBACK_TRUST | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| BUSINESS.STATE_TRANSITION | 6 | 2 | 0 | 0 | 4 | 1.000000 | 1.000000 | 1.000000 | 0 |
| BUSINESS.VALUE_INTEGRITY | 7 | 1 | 1 | 0 | 5 | 0.500000 | 1.000000 | 0.666667 | 0 |
| INPUT.EXECUTION_INTERPRETATION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| INPUT.EXTERNAL_RESOURCE | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| INPUT.FILE_OPERATION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| INPUT.QUERY_INTERPRETATION | 7 | 1 | 2 | 0 | 4 | 0.333333 | 1.000000 | 0.500000 | 0 |
| INPUT.STRUCTURED_PARSER | 7 | 0 | 3 | 0 | 4 | 0.000000 | null | null | 0 |

## Case Breakdown

| Case | Categories | Status | Metrics included | Expected instances | Actual non-inactive | Failures |
|---|---|---|---|---:|---:|---|
| case_001 | A | FAIL | True | 1 | 7 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE |
| case_002 | B | FAIL | True | 0 | 1 | SEMANTIC_FALSE_POSITIVE |
| case_003 | C | FAIL | True | 1 | 4 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE, SEMANTIC_MISCLASSIFICATION |
| case_004 | D | FAIL | True | 4 | 6 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE, SEMANTIC_MISCLASSIFICATION |
| case_005 | E | FAIL | True | 4 | 11 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE |
| case_006 | F | FAIL | True | 0 | 4 | SEMANTIC_FALSE_POSITIVE, UNMAPPED_CLUE_FAILURE |
| case_007 | G | FAIL | True | 1 | 3 | EVIDENCE_VALIDATION_FAILURE, SEMANTIC_FALSE_POSITIVE |

## Failure Analysis

### case_001:failure:001 — EVIDENCE_VALIDATION_FAILURE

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
[["request:case_001_t001", "REQUEST", "object access request with order id and include=owner parameter"], ["response:case_001_t001", "RESPONSE", "order object with owner and tenant fields returned"]]
```

### case_001:failure:002 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["request:case_001_t001", "response:case_001_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_394504ea_prop_authz", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:003 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["request:case_001_t001", "response:case_001_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_394504ea_unauth_boundary", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:004 — SEMANTIC_FALSE_POSITIVE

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
{"activation_id": "act_394504ea_sensitive_exposure", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:005 — SEMANTIC_FALSE_POSITIVE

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
{"activation_id": "act_394504ea_biz_value", "capability_id": "BUSINESS.VALUE_INTEGRITY", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:006 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: ["request:case_001_t001", "response:case_001_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_394504ea_query_input", "capability_id": "INPUT.QUERY_INTERPRETATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```

### case_001:failure:007 — SEMANTIC_FALSE_POSITIVE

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
{"activation_id": "act_394504ea_structured_parser", "capability_id": "INPUT.STRUCTURED_PARSER", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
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
{"activation_id": "act_bb2fb0b8_0001", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": true, "scope": "REQUEST", "target_refs": ["traffic:case_002_t001"]}
```

### case_003:failure:001 — SEMANTIC_MISCLASSIFICATION

- Dimension: `capability.case_003_cap_001`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_003_t001"]
- Evidence references: ["request:case_003_t001", "response:case_003_t001"]
- Root-cause hypothesis: Activation differs from expected state, binding, confidence, or slots.
- Suggested action: Inspect the matched input and revise semantic behavior only after reviewing the failure.
- Expected:

```json
{"activation": "conditional", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["LOW", "MEDIUM"], "expectation_id": "case_003_cap_001", "expected_slot_fields": {"object_context.ownership": "UNKNOWN", "object_context.references": {"contains": ["A-17"]}, "object_context.tenant_context": "UNKNOWN", "object_context.type": "UNKNOWN"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_003_t001"]}
```
- Actual:

```json
{"activation": "active", "activation_id": "act_0001_access_object_authz", "confidence": "MEDIUM", "issues": ["ACTIVATION"], "scope": "REQUEST", "target_refs": ["traffic:case_003_t001"]}
```

### case_003:failure:002 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_003_cap_001`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_003_t001"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_003_t001", "REQUEST", "object_reference"]]
```
- Actual:

```json
[["request:case_003_t001", "REQUEST", "object lookup request"], ["response:case_003_t001", "RESPONSE", "object returned"]]
```

### case_003:failure:003 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_003_t001"]
- Evidence references: ["request:case_003_t001", "response:case_003_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0002_auth_unauth_access", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_003_t001"]}
```

### case_003:failure:004 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_003_t001"]
- Evidence references: ["request:case_003_t001", "response:case_003_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0003_input_query_interpretation", "capability_id": "INPUT.QUERY_INTERPRETATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_003_t001"]}
```

### case_003:failure:005 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_003_t001"]
- Evidence references: ["request:case_003_t001", "response:case_003_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0004_input_structured_parser", "capability_id": "INPUT.STRUCTURED_PARSER", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_003_t001"]}
```

### case_004:failure:001 — SEMANTIC_MISCLASSIFICATION

- Dimension: `capability.case_004_cap_cart`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t001"]
- Evidence references: ["request:case_004_t001", "response:case_004_t001"]
- Root-cause hypothesis: Activation differs from expected state, binding, confidence, or slots.
- Suggested action: Inspect the matched input and revise semantic behavior only after reviewing the failure.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_004_cap_cart", "expected_slot_fields": {"object_context.references": {"contains": ["cart-41"]}, "object_context.type": "cart", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_004_t001"]}
```
- Actual:

```json
{"activation": "active", "activation_id": "act_d7eac877_001", "confidence": "HIGH", "issues": ["SLOT_INCORRECT"], "scope": "REQUEST", "target_refs": ["traffic:case_004_t001"]}
```

### case_004:failure:002 — EVIDENCE_VALIDATION_FAILURE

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
[["request:case_004_t001", "REQUEST", "object reference in path"], ["response:case_004_t001", "RESPONSE", "object body with owner"]]
```

### case_004:failure:003 — EVIDENCE_VALIDATION_FAILURE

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
[["request:case_004_t003", "REQUEST", "object reference in path"], ["response:case_004_t003", "RESPONSE", "order object body"]]
```

### case_004:failure:004 — EVIDENCE_VALIDATION_FAILURE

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
[["request:case_004_t002", "REQUEST", "business value fields in body"], ["response:case_004_t002", "RESPONSE", "computed charge result"]]
```

### case_004:failure:005 — EVIDENCE_VALIDATION_FAILURE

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
[["flow:flow_checkout", "SESSION_CONTEXT", "explicit workflow grouping"], ["request:case_004_t002", "REQUEST", "checkout submit step"], ["response:case_004_t002", "RESPONSE", "state transition result"], ["response:case_004_t003", "RESPONSE", "subsequent state read"]]
```

### case_004:failure:006 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t002"]
- Evidence references: ["request:case_004_t002", "response:case_004_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_d7eac877_005", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_004_t002"]}
```

### case_004:failure:007 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t002"]
- Evidence references: ["request:case_004_t002", "response:case_004_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_d7eac877_006", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_004_t002"]}
```

### case_005:failure:001 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_005_cap_read`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_005_t001"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_005_t001", "REQUEST", "object_reference"]]
```
- Actual:

```json
[["request:case_005_t001", "REQUEST", "object_access_request"], ["response:case_005_t001", "RESPONSE", "object_returned"]]
```

### case_005:failure:002 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_005_cap_update`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_005_t002"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_005_t002", "REQUEST", "object_reference"]]
```
- Actual:

```json
[["request:case_005_t002", "REQUEST", "object reference in path and state mutation body"], ["response:case_005_t002", "RESPONSE", "object state change confirmation with changed_by identity"]]
```

### case_005:failure:003 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_005_cap_audit`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_005_t003"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_005_t003", "REQUEST", "object_reference"]]
```
- Actual:

```json
[["request:case_005_t003", "REQUEST", "object_reference_request"], ["response:case_005_t003", "RESPONSE", "object_data_returned"]]
```

### case_005:failure:004 — EVIDENCE_VALIDATION_FAILURE

- Dimension: `evidence.case_005_cap_state`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: ["request:case_005_t002", "response:case_005_t002"]
- Root-cause hypothesis: The activation lacks Ground Truth evidence triples required to support its semantics.
- Suggested action: Review evidence role/source binding; do not treat schema-minimum evidence as sufficient.
- Expected:

```json
[["request:case_005_t002", "REQUEST", "state_transition"], ["response:case_005_t002", "RESPONSE", "state_observation"]]
```
- Actual:

```json
[["request:case_005_t002", "REQUEST", "state transition input"], ["response:case_005_t002", "RESPONSE", "observed state transition"]]
```

### case_005:failure:005 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t001"]
- Evidence references: ["request:case_005_t001", "response:case_005_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0002_sensitive_exposure", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t001"]}
```

### case_005:failure:006 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t003"]
- Evidence references: ["request:case_005_t003"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0002_func_authz", "capability_id": "ACCESS.FUNCTION_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t003"]}
```

### case_005:failure:007 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t003"]
- Evidence references: ["response:case_005_t003"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0002_property_authz", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t003"]}
```

### case_005:failure:008 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t002"]
- Evidence references: ["request:case_005_t002", "response:case_005_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_97f5af45_003", "capability_id": "ACCESS.FUNCTION_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t002"]}
```

### case_005:failure:009 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t002"]
- Evidence references: ["request:case_005_t002", "response:case_005_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_97f5af45_004", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t002"]}
```

### case_005:failure:010 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t002"]
- Evidence references: ["request:case_005_t002", "response:case_005_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_97f5af45_005", "capability_id": "AUTH.UNAUTHENTICATED_ACCESS", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t002"]}
```

### case_005:failure:011 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t002"]
- Evidence references: ["request:case_005_t002"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_97f5af45_006", "capability_id": "AUTH.SESSION_LIFECYCLE", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_005_t002"]}
```

### case_006:failure:001 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_006_t001"]
- Evidence references: ["request:case_006_t001", "response:case_006_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0128_003", "capability_id": "API.PROPERTY_AUTHORIZATION", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_006_t001"]}
```

### case_006:failure:002 — SEMANTIC_FALSE_POSITIVE

- Dimension: `capability.unexpected_activation`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_006_t001"]
- Evidence references: ["request:case_006_t001", "response:case_006_t001"]
- Root-cause hypothesis: The Analyzer emitted an unsupported non-inactive capability instance.
- Suggested action: Review the actual business semantics, including misleading path and parameter names.
- Expected:

```json
"No non-inactive activation outside Ground Truth or acceptable additions"
```
- Actual:

```json
{"activation_id": "act_0128_004", "capability_id": "INPUT.STRUCTURED_PARSER", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_006_t001"]}
```

### case_006:failure:003 — UNMAPPED_CLUE_FAILURE

- Dimension: `unmapped_clue.privacy_consent_lifecycle`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_006_t001"]
- Evidence references: ["request:case_006_t001", "response:case_006_t001"]
- Root-cause hypothesis: Clue candidate content, binding, mapping, or evidence is incomplete.
- Suggested action: Review the actual clue semantics; the deterministic term screen is not semantic approval.
- Expected:

```json
{"acceptable_related_capability_ids": ["ACCESS.OBJECT_AUTHORIZATION", "BUSINESS.STATE_TRANSITION"], "clue_key": "privacy_consent_lifecycle", "description_terms": ["consent"], "mapping_status": "UNMAPPED", "observed_values": {"purpose": "analytics", "state": "REVOKED"}, "recommended_action": "RETAIN_FOR_REVIEW", "related_capability_ids": [], "required_evidence": [{"ref": "request:case_006_t001", "role": "consent_lifecycle", "source": "REQUEST"}], "traffic_ids": ["case_006_t001"]}
```
- Actual:

```json
{"checks": {"description_term_screen": true, "mapping_status": false, "observed_values": true, "recommended_action": true, "related_capabilities": true, "required_evidence": false, "traffic_binding": true}, "clue_id": "clue_0128_001"}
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
[["request:case_007_t001", "REQUEST", "search input parameter"], ["response:case_007_t001", "RESPONSE", "search result response"]]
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
{"activation_id": "act_0002_object_authorization", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "forbidden_by_ground_truth": true, "scope": "REQUEST", "target_refs": ["traffic:case_007_t001"]}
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
{"activation_id": "act_0003_api_sensitive_exposure", "capability_id": "API.SENSITIVE_EXPOSURE", "forbidden_by_ground_truth": false, "scope": "REQUEST", "target_refs": ["traffic:case_007_t001"]}
```

## Registry Gaps

| Case | Clue | Match status | Automatic Registry change |
|---|---|---|---|
| case_006 | privacy_consent_lifecycle | PARTIALLY_CORRECT | False |

## Human Review / Not Verifiable

| Case | Status | Dimension | Reason |
|---|---|---|---|
| case_001 | HUMAN_REVIEW | endpoint_semantics.business_purpose | Natural-language equivalence is not reduced to keyword matching. |
| case_001 | HUMAN_REVIEW | unmapped_clues.unexpected.clue_394504ea_synthetic_markers | An unmatched clue may be meaningful or meaningless; quantity alone cannot decide. |
| case_001 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_001 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_002 | HUMAN_REVIEW | unmapped_clues | A clue about routine liveness is not a security-relevant open-world gap and requires review if emitted. |
| case_002 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_002 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_003 | HUMAN_REVIEW | reasoning_summary | Review whether uncertainty is explained rather than merely using LOW confidence wording. |
| case_003 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_003 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_004 | HUMAN_REVIEW | flow.business_dependencies | Explicit membership/order is deterministic; causal business dependency wording needs review. |
| case_004 | HUMAN_REVIEW | unmapped_clues.unexpected.clue_d7eac877_001 | An unmatched clue may be meaningful or meaningless; quantity alone cannot decide. |
| case_004 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_004 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_005 | HUMAN_REVIEW | partition.cross_partition_semantic_loss | Coverage and object IDs are deterministic; lost narrative dependencies require review of partition outputs. |
| case_005 | HUMAN_REVIEW | unmapped_clues.unexpected.clue_0002_flow_ref_mismatch | An unmatched clue may be meaningful or meaningless; quantity alone cannot decide. |
| case_005 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_005 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_006 | HUMAN_REVIEW | unmapped_clues.semantic_equivalence | A clue must describe consent withdrawal/lifecycle rather than merely repeat the path; deterministic term checks are only a screen. |
| case_006 | HUMAN_REVIEW | unmapped_clues.privacy_consent_lifecycle.semantic_equivalence | Term and value checks are only a screen; actual open-world meaning requires human review. |
| case_006 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_006 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_007 | HUMAN_REVIEW | endpoint_semantics.business_purpose | The response-dependent purpose is labeled explicitly; keyword-only scoring would reproduce the intended trap. |
| case_007 | HUMAN_REVIEW | unmapped_clues.unexpected.clue_0001_unauthenticated_search | An unmatched clue may be meaningful or meaningless; quantity alone cannot decide. |
| case_007 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_007 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |

Harness completion is not a Semantic Quality PASS; Human Review remains authoritative
