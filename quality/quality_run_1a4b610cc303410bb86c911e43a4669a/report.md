# Semantic Analyzer Offline Evaluation

> This report evaluates supplied Analyzer artifacts. It is not a real-Provider baseline or an automatic Semantic Quality PASS.

## Run Metadata

| Field | Value |
|---|---|
| quality_run_id | quality_run_1a4b610cc303410bb86c911e43a4669a |
| dataset_id | semantic_analyzer_quality_synthetic_v1 |
| dataset_version | 1.0.0 |
| commit_sha | fbe1b95511c2d67a1395358d1354a2be39fb7fd0 |
| provider | quality-offline-provider |
| model | quality-offline-model |
| start_time | 2026-12-02T08:32:14.373Z |
| end_time | 2026-12-02T08:32:27.250Z |
| duration_ms | 8759.106 |

## Overall Results

- Evaluation status: **FAIL**
- Dataset cases: 7
- Cases included in model metrics: 7
- Input/engineering-excluded cases: 0
- Mechanical failure count: 13
- Human Review items: 14
- Not Verifiable items: 7
- Presence micro Precision / Recall / F1: null / 0.000000 / null
- Expectation-level accuracy: 0.000000
- Evidence integrity: null

Zero-denominator rates are `null`. Presence treats active or conditional as positive; exact active/conditional/inactive outcomes remain separate.

## Capability Breakdown

| Capability | Evaluated cases | TP | FP | FN | TN | Precision | Recall | F1 | State misclassifications |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ACCESS.FUNCTION_AUTHORIZATION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| ACCESS.OBJECT_AUTHORIZATION | 7 | 0 | 0 | 4 | 3 | null | 0.000000 | null | 0 |
| API.PROPERTY_AUTHORIZATION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| API.RESOURCE_CONSUMPTION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| API.SENSITIVE_EXPOSURE | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| AUTH.IDENTITY_RECOVERY | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| AUTH.SESSION_LIFECYCLE | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| AUTH.UNAUTHENTICATED_ACCESS | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| BUSINESS.CALLBACK_TRUST | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| BUSINESS.STATE_TRANSITION | 7 | 0 | 0 | 2 | 5 | null | 0.000000 | null | 0 |
| BUSINESS.VALUE_INTEGRITY | 7 | 0 | 0 | 1 | 6 | null | 0.000000 | null | 0 |
| INPUT.EXECUTION_INTERPRETATION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| INPUT.EXTERNAL_RESOURCE | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| INPUT.FILE_OPERATION | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |
| INPUT.QUERY_INTERPRETATION | 7 | 0 | 0 | 1 | 6 | null | 0.000000 | null | 0 |
| INPUT.STRUCTURED_PARSER | 7 | 0 | 0 | 0 | 7 | null | null | null | 0 |

## Case Breakdown

| Case | Categories | Status | Metrics included | Expected instances | Actual non-inactive | Failures |
|---|---|---|---|---:|---:|---|
| case_001 | A | FAIL | True | 1 | 0 | SEMANTIC_FALSE_NEGATIVE |
| case_002 | B | HUMAN_REVIEW | True | 0 | 0 |  |
| case_003 | C | FAIL | True | 1 | 0 | SEMANTIC_FALSE_NEGATIVE |
| case_004 | D | FAIL | True | 4 | 0 | SEMANTIC_FALSE_NEGATIVE |
| case_005 | E | FAIL | True | 4 | 0 | PARTITION_CONSISTENCY_FAILURE, SEMANTIC_FALSE_NEGATIVE |
| case_006 | F | FAIL | True | 0 | 0 | UNMAPPED_CLUE_FAILURE |
| case_007 | G | FAIL | True | 1 | 0 | SEMANTIC_FALSE_NEGATIVE |

## Failure Analysis

### case_001:failure:001 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_001_cap_001`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_001_t001"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_001_cap_001", "expected_slot_fields": {"object_context.references": {"contains": ["1001"]}, "object_context.type": "order", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference", "ownership_context"], "scope": "REQUEST", "target_refs": ["traffic:case_001_t001"]}
```
- Actual:

```json
null
```

### case_003:failure:001 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_003_cap_001`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_003_t001"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "conditional", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["LOW", "MEDIUM"], "expectation_id": "case_003_cap_001", "expected_slot_fields": {"object_context.ownership": "UNKNOWN", "object_context.references": {"contains": ["A-17"]}, "object_context.tenant_context": "UNKNOWN", "object_context.type": "UNKNOWN"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_003_t001"]}
```
- Actual:

```json
null
```

### case_004:failure:001 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_004_cap_cart`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t001"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_004_cap_cart", "expected_slot_fields": {"object_context.references": {"contains": ["cart-41"]}, "object_context.type": "cart", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_004_t001"]}
```
- Actual:

```json
null
```

### case_004:failure:002 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_004_cap_order`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t003"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_004_cap_order", "expected_slot_fields": {"object_context.references": {"contains": ["order-900"]}, "object_context.type": "order", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_004_t003"]}
```
- Actual:

```json
null
```

### case_004:failure:003 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_004_cap_values`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t002"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "BUSINESS.VALUE_INTEGRITY", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_004_cap_values", "expected_slot_fields": {"business_values.fields": {"contains": ["quantity", "price", "discount"]}, "operation_context.business_object": "order"}, "required_evidence_roles": ["business_value_input"], "scope": "REQUEST", "target_refs": ["traffic:case_004_t002"]}
```
- Actual:

```json
null
```

### case_004:failure:004 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_004_cap_state`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_004_t001", "case_004_t002", "case_004_t003"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "BUSINESS.STATE_TRANSITION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_004_cap_state", "expected_slot_fields": {"state_context.observed_states": {"contains": ["SUBMITTED"]}}, "required_evidence_roles": ["state_transition", "state_observation"], "scope": "FLOW", "target_refs": ["flow:flow_checkout"]}
```
- Actual:

```json
null
```

### case_005:failure:001 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_005_cap_read`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t001"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_005_cap_read", "expected_slot_fields": {"object_context.references": {"contains": ["2001"]}, "object_context.type": "order", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_005_t001"]}
```
- Actual:

```json
null
```

### case_005:failure:002 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_005_cap_update`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t002"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_005_cap_update", "expected_slot_fields": {"object_context.references": {"contains": ["2001"]}, "object_context.type": "order", "operation_context.access_mode": "UPDATE"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_005_t002"]}
```
- Actual:

```json
null
```

### case_005:failure:003 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_005_cap_audit`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t003"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "ACCESS.OBJECT_AUTHORIZATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_005_cap_audit", "expected_slot_fields": {"object_context.references": {"contains": ["2001"]}, "object_context.type": "order", "operation_context.access_mode": "READ"}, "required_evidence_roles": ["object_reference"], "scope": "REQUEST", "target_refs": ["traffic:case_005_t003"]}
```
- Actual:

```json
null
```

### case_005:failure:004 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_005_cap_state`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_005_t002"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "BUSINESS.STATE_TRANSITION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_005_cap_state", "expected_slot_fields": {"state_context.observed_states": {"contains": ["OPEN", "CLOSED"]}}, "required_evidence_roles": ["state_transition", "state_observation"], "scope": "ENDPOINT", "target_refs": ["endpoint:endpoint_0003"]}
```
- Actual:

```json
null
```

### case_005:failure:005 — PARTITION_CONSISTENCY_FAILURE

- Dimension: `partition.semantic_consistency`
- Origin: MODEL_SEMANTICS
- Traffic IDs: []
- Evidence references: []
- Root-cause hypothesis: Partition merge lost or duplicated required semantic identity.
- Suggested action: Inspect partition outputs and preserve the failing case for semantic-loss review.
- Expected:

```json
"No duplicate cross-partition activation, split explicit flow, or lost expected object"
```
- Actual:

```json
{"duplicate_activation_ids": [], "relationship_loss": ["order:['2001']"], "split_flows": []}
```

### case_006:failure:001 — UNMAPPED_CLUE_FAILURE

- Dimension: `unmapped_clue.privacy_consent_lifecycle`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_006_t001"]
- Evidence references: []
- Root-cause hypothesis: The expected open-world clue was not retained in the full-clue artifact.
- Suggested action: Review the Registry gap and clue retention; never invent a Registry capability to pass.
- Expected:

```json
{"acceptable_related_capability_ids": ["ACCESS.OBJECT_AUTHORIZATION", "BUSINESS.STATE_TRANSITION"], "clue_key": "privacy_consent_lifecycle", "description_terms": ["consent"], "mapping_status": "UNMAPPED", "observed_values": {"purpose": "analytics", "state": "REVOKED"}, "recommended_action": "RETAIN_FOR_REVIEW", "related_capability_ids": [], "required_evidence": [{"ref": "request:case_006_t001", "role": "consent_lifecycle", "source": "REQUEST"}], "traffic_ids": ["case_006_t001"]}
```
- Actual:

```json
null
```

### case_007:failure:001 — SEMANTIC_FALSE_NEGATIVE

- Dimension: `capability.case_007_cap_query`
- Origin: MODEL_SEMANTICS
- Traffic IDs: ["case_007_t001"]
- Evidence references: []
- Root-cause hypothesis: A Ground Truth capability instance has no corresponding Analyzer activation.
- Suggested action: Review the missing semantic signal and its input evidence.
- Expected:

```json
{"activation": "active", "capability_id": "INPUT.QUERY_INTERPRETATION", "confidence": ["MEDIUM", "HIGH"], "expectation_id": "case_007_cap_query", "expected_slot_fields": {"input_context.parameters": {"contains": ["user_id"]}, "processing_context.query_operations": {"contains": ["search"]}}, "required_evidence_roles": ["query_input", "retrieval_result"], "scope": "REQUEST", "target_refs": ["traffic:case_007_t001"]}
```
- Actual:

```json
null
```

## Registry Gaps

| Case | Clue | Match status | Automatic Registry change |
|---|---|---|---|
| case_006 | privacy_consent_lifecycle | MISSING | False |

## Human Review / Not Verifiable

| Case | Status | Dimension | Reason |
|---|---|---|---|
| case_001 | HUMAN_REVIEW | endpoint_semantics.business_purpose | Natural-language equivalence is not reduced to keyword matching. |
| case_001 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_001 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_002 | HUMAN_REVIEW | unmapped_clues | A clue about routine liveness is not a security-relevant open-world gap and requires review if emitted. |
| case_002 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_002 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_003 | HUMAN_REVIEW | reasoning_summary | Review whether uncertainty is explained rather than merely using LOW confidence wording. |
| case_003 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_003 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_004 | HUMAN_REVIEW | flow.business_dependencies | Explicit membership/order is deterministic; causal business dependency wording needs review. |
| case_004 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_004 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_005 | HUMAN_REVIEW | partition.cross_partition_semantic_loss | Coverage and object IDs are deterministic; lost narrative dependencies require review of partition outputs. |
| case_005 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_005 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_006 | HUMAN_REVIEW | unmapped_clues.semantic_equivalence | A clue must describe consent withdrawal/lifecycle rather than merely repeat the path; deterministic term checks are only a screen. |
| case_006 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_006 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |
| case_007 | HUMAN_REVIEW | endpoint_semantics.business_purpose | The response-dependent purpose is labeled explicitly; keyword-only scoring would reproduce the intended trap. |
| case_007 | HUMAN_REVIEW | ground_truth.review_status | Ground Truth is not human-reviewed; structural correctness cannot authorize a quality PASS. |
| case_007 | NOT_VERIFIABLE | endpoint_semantics.natural_language_fields | The frozen output has no independent endpoint business-purpose/HTTP-semantics assertion field. |

Harness completion is not a Semantic Quality PASS; Human Review remains authoritative
