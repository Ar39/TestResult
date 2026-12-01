# Semantic Analyzer Offline Evaluation

> This report evaluates supplied Analyzer artifacts. It is not a real-Provider baseline or an automatic Semantic Quality PASS.

## Run Metadata

| Field | Value |
|---|---|
| quality_run_id | quality_run_b031b3a6282e439092d55185c26858fc |
| dataset_id | semantic_analyzer_quality_synthetic_v1 |
| dataset_version | 1.0.0 |
| commit_sha | e6fba8ebc6e1d05ad2fef8966e6e24018e878c0c |
| provider | openai-compatible |
| model | s-deepseek-v4.1-flash |
| start_time | 2026-11-30T06:24:10.926Z |
| end_time | 2026-11-30T06:24:12.093Z |
| duration_ms | 1150.764 |

## Overall Results

- Evaluation status: **FAIL**
- Dataset cases: 7
- Cases included in model metrics: 0
- Input/engineering-excluded cases: 7
- Mechanical failure count: 7
- Human Review items: 0
- Not Verifiable items: 0
- Presence micro Precision / Recall / F1: null / null / null
- Expectation-level accuracy: null
- Evidence integrity: null

Zero-denominator rates are `null`. Presence treats active or conditional as positive; exact active/conditional/inactive outcomes remain separate.

## Capability Breakdown

| Capability | Evaluated cases | TP | FP | FN | TN | Precision | Recall | F1 | State misclassifications |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| ACCESS.FUNCTION_AUTHORIZATION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| ACCESS.OBJECT_AUTHORIZATION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| API.PROPERTY_AUTHORIZATION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| API.RESOURCE_CONSUMPTION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| API.SENSITIVE_EXPOSURE | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| AUTH.IDENTITY_RECOVERY | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| AUTH.SESSION_LIFECYCLE | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| AUTH.UNAUTHENTICATED_ACCESS | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| BUSINESS.CALLBACK_TRUST | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| BUSINESS.STATE_TRANSITION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| BUSINESS.VALUE_INTEGRITY | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| INPUT.EXECUTION_INTERPRETATION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| INPUT.EXTERNAL_RESOURCE | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| INPUT.FILE_OPERATION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| INPUT.QUERY_INTERPRETATION | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |
| INPUT.STRUCTURED_PARSER | 0 | 0 | 0 | 0 | 0 | null | null | null | 0 |

## Case Breakdown

| Case | Categories | Status | Metrics included | Expected instances | Actual non-inactive | Failures |
|---|---|---|---|---:|---:|---|
| case_001 | A | FAIL | False | 1 | null | CONTEXT_BUDGET_FAILURE |
| case_002 | B | FAIL | False | 0 | null | CONTEXT_BUDGET_FAILURE |
| case_003 | C | FAIL | False | 1 | null | CONTEXT_BUDGET_FAILURE |
| case_004 | D | FAIL | False | 4 | null | CONTEXT_BUDGET_FAILURE |
| case_005 | E | FAIL | False | 4 | null | CONTEXT_BUDGET_FAILURE |
| case_006 | F | FAIL | False | 0 | null | CONTEXT_BUDGET_FAILURE |
| case_007 | G | FAIL | False | 1 | null | CONTEXT_BUDGET_FAILURE |

## Failure Analysis

### case_001:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

### case_002:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

### case_003:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

### case_004:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

### case_005:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

### case_006:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

### case_007:failure:001 — CONTEXT_BUDGET_FAILURE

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
"analysis is not a committed success: llm_context_window_exceeded"
```

## Registry Gaps

No Ground Truth Registry gaps were declared.

## Human Review / Not Verifiable

| Case | Status | Dimension | Reason |
|---|---|---|---|
| — | — | — | No review items recorded. |

Harness completion is not a Semantic Quality PASS; Human Review remains authoritative
