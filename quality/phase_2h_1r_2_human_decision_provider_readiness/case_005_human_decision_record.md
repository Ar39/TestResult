# Phase 2H-1R-2 — Case 005 Human Decision Record

## Decision status

- **Decision ID**: `HD-2H1R2-C005`
- **Record type**: Proposed Decision pending human input; this is not a Resolution Record.
- **Reviewer**: `NOT_PROVIDED`
- **Decision**: `PENDING`
- **Decision rationale**: No explicit human decision input exists for Observation Cardinality, local Activation, relationship Evidence, or aggregation ownership.
- **Decision timestamp**: `NOT_PROVIDED`
- **Record generated at**: `2026-12-03T12:08:04Z`
- **Proposal status**: **NOT_APPROVED**
- **Ground Truth SHA256 before**: `00f71de04a26c1b065d4593886fe38acb3bb015898e22bd17815fd024fff9c88`
- **Ground Truth SHA256 after**: `00f71de04a26c1b065d4593886fe38acb3bb015898e22bd17815fd024fff9c88`
- **Ground Truth amendment**: `NO_CHANGES`
- **Capability Registry amendment**: `NO_CHANGES`

## 1. Original evidence reviewed

Paths below are relative to the `decisionPentest` repository unless stated otherwise.

| Evidence | Path / identity | SHA256 or status |
|---|---|---|
| Ground Truth | `tests/semantic_quality/dataset/cases/case_005/ground_truth.json` | `00f71de04a26c1b065d4593886fe38acb3bb015898e22bd17815fd024fff9c88` |
| Original Traffic | `tests/semantic_quality/dataset/cases/case_005/traffic.json` | `2450aff19bc928981ef86ef0f0cedf79fd2303db080b687bf069c66268760ec0` |
| Prior Human Review | `runs/quality/phase_2h_1_ground_truth_review/case_005_review.md` | Reviewed; no human approval supplied |
| Prior decision register | `runs/quality/phase_2h_1r_freeze_amendment/case_005_decision.md` | `ab3471e6874e0761fa13d2fd13b5fee203abc407d847a12ccacce1d739fafb93` |
| Provider Raw Response | `runs/quality/quality_run_65b9c160ba334ed7af607c0ffd21ea3c/raw_responses/case_005_partition_0001.json` | `efeb170bf51cc29e240e063d78d328fd4cc367f46dd8bbdff280a5dbfde0b986` |
| Deterministic parsed response | `runs/quality/quality_run_65b9c160ba334ed7af607c0ffd21ea3c/parsed_outputs/case_005_partition_0001.json` | `aa31e4b91449c8e5d9168aee540d691862fcaa0041b6f2ba0c59716325ffd241` |
| Analyzer execution | Same quality run, `case_results/case_005/analyzer/execution.json` | `FAILED`; `output_artifact=null` |
| Merge Output | Same quality run | **NOT_CREATED** because strict validation failed |
| Evaluator Output | Same quality run, `case_results/case_005/evaluation.json` | `3ea08c9f92e0abdd1e7586e46f72ebe62ec5f385e5f2d50b8b786491b9bfe0a0` |

The Provider response and parsed response are historical artifacts from `quality_run_65b9c160ba334ed7af607c0ffd21ea3c`; **no Provider call was executed in Phase 2H-1R-2**.

### Runtime evidence boundary

- The prepared execution order was Partition 1 = `case_005_t001`, Partition 2 = `case_005_t003`, Partition 3 = `case_005_t002`.
- Only Partition 1 received a Provider response. Its JSON parse succeeded, but strict validation failed because four Evidence entries used `REQUEST_RESPONSE` where the selected Capabilities do not allow it.
- Partitions 2 and 3 were `NOT_EXECUTED` under fail-fast behavior. No Raw Response exists for those partitions.
- The parsed Partition 1 response contains an active `ACCESS.OBJECT_AUTHORIZATION` candidate for `order` / `2001`, but it is explicitly marked `committed_valid_analyzer_output=false`. It is diagnostic evidence, not a valid Analyzer Output.
- No successful Merge Output exists. The Evaluator returned `CONTRACT_VALIDATION_FAILURE`, set `metrics_included=false`, and did not produce a semantic Cross-Partition score for this run.

Consequently, the historical output cannot demonstrate that all three Partitions preserve the object relationship.

## 2. Current Ground Truth and unresolved semantics

The current `expected_cross_partition_objects` entry is:

```json
{
  "object_type": "order",
  "references": ["2001"],
  "traffic_ids": ["case_005_t001", "case_005_t002", "case_005_t003"]
}
```

The Ground Truth also has three separate Object Authorization expectations, each with a local target and required request Evidence, plus one Business State Transition expectation. However, the Cross-Partition object entry does not explicitly declare:

1. whether all listed Partitions or only two are required;
2. whether each listed Partition must independently emit a local object-bearing Activation;
3. whether local Capability Evidence is sufficient for the relationship or a separate global relationship Evidence object is required;
4. whether Cross-Partition aggregation belongs to Analyzer Merge or the Evaluator.

Current implementation observations, which are **not** human decisions:

- `quality.py` requires an observed candidate in every listed input Partition and more than one observed Partition.
- Candidate objects come from non-inactive Activations with `object_context.type` or `operation_context.business_object`.
- `merge_analysis_partitions` concatenates validated Activations and Clue references, rejects duplicate IDs, and explicitly infers no Cross-Partition semantic merge.
- The Evaluator derives the preservation matrix from the merged local Activations and Partition bindings.

## 3. Proposed Decision — NOT APPROVED

The following is a review proposal only:

| Dimension | Proposed decision |
|---|---|
| Observation Cardinality | `ALL_LISTED_PARTITIONS` |
| Local Activation | Every relevant listed Partition must have its own local, non-inactive, object-bearing Activation for `order` / `2001`. |
| Evidence binding | Each local Activation must bind Evidence to the original Traffic for that same Partition; a reference borrowed only from another Partition does not satisfy the local observation. |
| Global Relationship Evidence | No additional independent global Relationship Evidence triple is required beyond the Partition-local Evidence. |
| Aggregation owner | The Evaluator derives the Cross-Partition Relationship Matrix from Partition-local Activations and their Partition bindings. |
| Analyzer Merge | Analyzer Merge performs structural concatenation, ID uniqueness checks, and preservation of validated local semantics only. It must not add semantic inference or synthesize a global relationship. |

### Proposal rationale

Each synthetic request directly names order `2001`, so each Partition has a local basis for an object observation. Requiring local observations avoids converting one Partition's observation into unsupported global knowledge. Keeping aggregation in the Evaluator preserves the current Analyzer/Merge boundary and makes the Benchmark rule deterministic without inventing a new Analyzer schema object.

This rationale does **not** constitute human approval.

## 4. Difference from current Ground Truth

| Dimension | Current Ground Truth | Proposal difference |
|---|---|---|
| Cardinality | Three Traffic IDs are listed, but cardinality is not named. | Makes `ALL_LISTED_PARTITIONS` explicit; no reduction to `AT_LEAST_TWO_PARTITIONS`. |
| Local Activation | Three explicit Object Authorization expectations independently require local Activations; the Cross-Partition entry itself is less explicit. | States the local object-bearing Activation requirement directly as part of Cross-Partition semantics. |
| Evidence | Capability-specific request Evidence is required; the Cross-Partition entry has no distinct Evidence rule. | Explicitly requires same-Partition original-Traffic binding and explicitly rejects a new global-Evidence requirement. |
| Aggregation | Notes require object identity to survive Merge but do not name the semantic aggregation owner. | Assigns relationship-matrix derivation to the Evaluator and restricts Merge to structure. |

The proposal primarily clarifies and ratifies much of the current implementation; it does not silently rewrite the existing test. If approved, the exact Ground Truth representation and any code/test patch must be recorded in the subsequent Resolution Record and approved amendment.

## 5. Impact if a human approves the proposal

### Semantic Analyzer

- Every listed Partition must emit a valid local object-bearing Activation with the correct object reference and same-Partition Evidence.
- The Analyzer must not infer a workflow or global relationship merely from the shared order identifier.
- A missing local Activation in any required Partition is a semantic miss, not something Merge may repair.

### Analyzer Merge

- Current structural behavior is aligned with the proposal: concatenate validated outputs, preserve IDs/references, reject collisions, and add no Cross-Partition semantics.
- No global relationship object should be introduced merely to satisfy this Case.

### Evaluator

- Requiring every listed Partition matches the existing `required_partitions - observed_partitions` check. The additional `len(observed_partitions) > 1` condition is redundant for this three-Partition expectation but does not weaken it.
- The approved contract must make same-Partition Evidence binding explicit. Current candidate reconstruction relies strongly on Activation targets; reviewers must decide whether existing validation plus Capability Evidence checks are sufficient or whether a dedicated Cross-Partition Evidence assertion/test is required.
- The Evaluator, not Merge, remains responsible for the Relationship Matrix.

### Benchmark Scorer

- `preserved=true` requires local observations for `case_005_t001`, `case_005_t002`, and `case_005_t003`; missing any one fails the Cross-Partition expectation.
- No separate global Relationship Evidence score is added.
- Existing Capability, Evidence, negative-expectation, and Human Review checks remain independent and are not relaxed.
- Any approved Ground Truth byte change requires a new Dataset fingerprint and regression evidence. No score improvement is a reason to alter the rule.

## 6. Required human action

Use `human_decision_input.md` with Decision ID `HD-2H1R2-C005` and select exactly one of:

- `APPROVE_PROPOSED`
- `REJECT_PROPOSED`
- `MODIFY_PROPOSED` — modified content and rationale are mandatory
- `DEFER` — Case 005 remains blocked

Until explicit input is supplied, this Case remains **PENDING**, no Resolution Record is generated, Ground Truth remains unchanged, and Phase 2H-2 remains **NO-GO**.
