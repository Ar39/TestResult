# Phase 2H-1 — Case 005 Review

- Case: `case_005`
- Audit status: **NEEDS_REVISION**
- Source provenance: **PENDING_HUMAN_REVIEW**, unchanged
- Ground Truth SHA256: `00f71de04a26c1b065d4593886fe38acb3bb015898e22bd17815fd024fff9c88`
- Traffic SHA256: `2450aff19bc928981ef86ef0f0cedf79fd2303db080b687bf069c66268760ec0`

## 1. Traffic-proven facts

| Record | Actual request | Actual response | Object/authorization context |
|---|---|---|---|
| `case_005_t001` | GET `/api/orders/2001` | 200; `order_id=2001`, `owner=user-42`, `state=OPEN` | Authenticated principal `synthetic-user-42`; concrete order object and owner |
| `case_005_t003` | GET `/api/orders/2001/audit` | 200; `order_id=2001`, events `OPEN,CLOSED` | Same principal; order audit history, but no explicit owner in this response |
| `case_005_t002` | PUT `/api/orders/2001/status`; request `state=CLOSED` | 200; `order_id=2001`, `previous_state=OPEN`, `state=CLOSED`, `changed_by=user-42` | Same principal; direct object mutation and before/after state evidence |

All three requests are authenticated as the same synthetic principal. There is no second user, cross-tenant reference, denied response, or successful access to another principal's object.

## 2. Object Authorization review

### Current Ground Truth

Three active `ACCESS.OBJECT_AUTHORIZATION` expectations at REQUEST scope target t001, t003, and t002. Each requires an order object, reference `2001`, and READ/UPDATE access mode as appropriate.

### Audit judgment

All three have sufficient Traffic basis as **object-authorization assessment candidates**:

- **t001**: order identifier plus owner-bearing response provides the clearest object and ownership boundary. Required request and response evidence directly support it.
- **t002**: changing a named order's state is an object-level mutation. Request and response identify the same order and the actor; this justifies authorization relevance, not an authorization defect.
- **t003**: reading an order's audit history is object-specific access and can expose business history. The order reference is direct. Lack of an owner field limits ownership certainty but does not erase the object-level authorization assessment candidate.

The Registry explicitly describes relevance that warrants assessment and states that evidence proves question relevance, not vulnerabilities. Therefore `active` Capability relevance must not be reported as “IDOR confirmed.” MEDIUM confidence is supportable; any stronger vulnerability claim is not.

**Conclusion for Section 4.1: the three Capability expectations are Traffic-supported as candidates; no revision is required on vulnerability-calibration grounds.**

## 3. Business State Transition review

### Current Ground Truth

One `BUSINESS.STATE_TRANSITION` at ENDPOINT scope on `endpoint:endpoint_0003`, with observed states `OPEN` and `CLOSED`, request evidence from t002, and response evidence from t002.

### Audit judgment

The single PUT interaction is sufficient to identify the state-transition Capability:

- Request expresses the intended new state `CLOSED`.
- Response explicitly reports `previous_state=OPEN` and resulting `state=CLOSED`.
- The response identifies `order_id=2001` and `changed_by=user-42`.

GET t001 independently corroborates the earlier `OPEN` state, and GET audit t003 corroborates the event sequence. They strengthen cross-record lifecycle confidence but are **not necessary** to justify this particular Capability because t002 already contains both before and after states.

**Conclusion for Section 4.2: OPEN → CLOSED is directly established by PUT request/response; GET and audit are corroborating context rather than mandatory evidence under the current label.**

## 4. Cross-Partition Relationship review

### What the prepared context contains

With `max_characters=2800`, Case 005 produces three single-record Partitions. In the Phase 2F-2 run, their execution order was:

1. t001 — order detail
2. t003 — order audit
3. t002 — status update

Every Partition therefore has direct local access to order reference `2001`.

### Current Ground Truth definition

`expected_cross_partition_objects` contains one object:

```json
{
  "object_type": "order",
  "references": ["2001"],
  "traffic_ids": ["case_005_t001", "case_005_t002", "case_005_t003"]
}
```

### Actual evaluator semantics

`src/decision_pentest/semantic/quality.py` currently implements the following:

- Candidate objects come from non-inactive Activations containing `object_context.type` or `operation_context.business_object` (`quality.py:448-480`).
- Candidates are associated with output Partitions through their targets and Evidence (`quality.py:988-1017`).
- Every required input Partition must have an observed candidate; `preserved` is false if any required Partition is missing.
- More than one observed Partition is required.
- This does **not** independently impose a second, identical Capability rule. However, the three separate object-authorization expectations already require local object activations for all three records.

### What Analyzer Merge does

`merge_analysis_partitions` concatenates validated Activations and Clue references and checks duplicate IDs (`validation.py:449-473`). It does not synthesize a new global business relationship. For multiple Partitions it explicitly records that no cross-partition semantic merge was inferred.

The **evaluator**, not Analyzer Merge, derives the cross-partition preservation matrix from local Activations.

### Ambiguities requiring human confirmation

The JSON lists Traffic IDs, but does not explicitly state:

1. Whether the intended observation cardinality is `ALL_LISTED_PARTITIONS`, `AT_LEAST_TWO`, or another rule.
2. Whether every listed Partition must independently emit an object-bearing Activation, or whether one local observation plus a separate global relationship would satisfy the design.
3. Which Evidence is required specifically for the cross-partition relationship, beyond the Evidence attached to each Capability expectation.
4. Whether “Analyzer preserves the relationship” means only that local semantics survive concatenation for evaluator reconstruction, or that Analyzer itself must produce a global relationship object.

The current code answers these questions implementation-wise, but the Ground Truth itself is not self-describing. That difference can change failure attribution and baseline interpretation.

### Answers to the required design questions

- **Which Partitions should contain `2001` under the current evaluator?** All three listed Partitions.
- **Which Evidence currently associates the object?** The request/response Evidence on each local object-bearing Activation; there is no separate relationship Evidence contract in Ground Truth.
- **Is the same Capability independently required in every Partition?** Not by the cross-object check alone, but it is required by the three explicit Capability expectations.
- **Are local semantics plus later aggregation allowed?** Yes, if “aggregation” means evaluator reconstruction after Analyzer concatenation. It is not allowed if the design expects Analyzer Merge itself to infer a new global relation.

## 5. Case 005 conclusion

- Three Object Authorization candidates: **VERIFIED as assessment relevance, not vulnerabilities**.
- One Business State Transition: **VERIFIED with direct t002 request/response evidence**.
- Cross-partition definition: **NEEDS_REVISION / human semantic clarification**.

No Ground Truth change is proposed or applied in this phase. Before Phase 2H-2, a human reviewer must confirm the intended observation cardinality, relationship Evidence expectations, and whether aggregation belongs to Analyzer or Evaluator. The existing test design must not be silently replaced.
