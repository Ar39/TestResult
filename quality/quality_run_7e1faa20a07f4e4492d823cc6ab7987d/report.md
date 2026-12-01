# Semantic Analyzer Offline Evaluation

> This report evaluates supplied Analyzer artifacts. It is not a real-Provider baseline or an automatic Semantic Quality PASS.

## Run Metadata

| Field | Value |
|---|---|
| quality_run_id | quality_run_7e1faa20a07f4e4492d823cc6ab7987d |
| dataset_id | semantic_analyzer_quality_synthetic_v1 |
| dataset_version | 1.0.0 |
| commit_sha | 4075bacce4047eb729dd12f644a0b2455968de5b |
| provider | openai-compatible |
| model | s-deepseek-v4.1-flash |
| start_time | 2026-11-30T08:59:22.619Z |
| end_time | 2026-11-30T08:59:30.992Z |
| duration_ms | 8351.852 |

## Overall Results

- Evaluation status: **FAIL**
- Dataset cases: 1
- Cases included in model metrics: 0
- Input/engineering-excluded cases: 1
- Mechanical failure count: 1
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
| case_001 | A | FAIL | False | 1 | null | CONTRACT_VALIDATION_FAILURE |

## Failure Analysis

### case_001:failure:001 — CONTRACT_VALIDATION_FAILURE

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

## Registry Gaps

No Ground Truth Registry gaps were declared.

## Human Review / Not Verifiable

| Case | Status | Dimension | Reason |
|---|---|---|---|
| — | — | — | No review items recorded. |

Harness completion is not a Semantic Quality PASS; Human Review remains authoritative
