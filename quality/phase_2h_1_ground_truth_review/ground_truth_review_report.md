# Phase 2H-1 — Ground Truth Review Report

- Audit commit: `4d426848f47f8ae2953966b6dc4c2c2220f1b1ff`
- Freeze timestamp: `2026-12-03T07:51:19Z`
- Dataset: `semantic_analyzer_quality_synthetic_v1` / `1.0.0`
- Dataset fingerprint: `d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7`
- Source review provenance: `CANDIDATE_PENDING_HUMAN_REVIEW` / `PENDING_HUMAN_REVIEW`
- Provider calls: none

## 1. Review method and status boundary

Each `ground_truth.json` was compared with its actual normalized HTTP `traffic.json`, the current 16-capability Registry, the three V2 Schemas, and the evaluator/runtime evidence rules. The formal dataset loader also loaded all 7 cases and 11 traffic records without a Provider call.

This report distinguishes:

1. **Traffic-proven fact**: directly present in method, path, parameters, body, response, or authentication context.
2. **Current Ground Truth definition**: the existing label being audited, not a newly authored expectation.
3. **Audit judgment**: whether the label is supported and sufficiently defined for a real-Provider baseline.
4. **Human-confirmation item**: semantic or provenance approval that this audit cannot grant.

`VERIFIED` below means the deterministic Traffic-backed expectations and contract bindings were verified. It does **not** change the source provenance. All source Ground Truth remains `PENDING_HUMAN_REVIEW`. No files under the Dataset were modified.

## 2. Seven-case audit table

| Case | Traffic Coverage | Capability | Evidence | Unmapped Clue | Cross-Partition | Review Status |
|---|---|---|---|---|---|---|
| case_001 | 1/1 complete GET/200; order `1001`, owner and tenant present | `ACCESS.OBJECT_AUTHORIZATION` active/REQUEST is a supported authorization-test candidate, not an IDOR finding | Request object ref + response ownership context; both allowed and concrete | None expected; none needed | N/A | VERIFIED |
| case_002 | 1/1 complete unauthenticated GET `/api/health`/200 | Zero expected Capabilities is supported by public liveness semantics | N/A | None expected; routine liveness need not become an open-world clue | N/A | VERIFIED |
| case_003 | 1/1 complete POST/200; opaque `ref=A-17` echoed | Conditional `ACCESS.OBJECT_AUTHORIZATION` with UNKNOWN object/ownership/tenant is appropriately calibrated | One request object-reference ref; response ownership is not claimed | None; the observation maps conditionally to an existing Capability | N/A | VERIFIED |
| case_004 | 3/3 complete; explicit `flow_checkout` covers cart, checkout, order | 2 object-authorization candidates + value integrity + FLOW state transition are Traffic-backed | Correct request/response bindings; state refs are legal within explicit Flow | None expected; current semantics map to Registry | Single prepared Partition preserves explicit Flow; no cross-partition object expected | VERIFIED |
| case_005 | 3/3 complete; all records reference order `2001` | Three object-authorization candidates and one state transition have sufficient relevance evidence; none proves a vulnerability | Required request/response refs exist; response evidence directly supports ownership/state where required | None expected | Observation cardinality, relationship evidence, and aggregation ownership are not self-describing | NEEDS_REVISION |
| case_006 | 1/1 complete POST/200; revoke request and revoked response both present | No dedicated consent Capability; generic acceptable additions do not capture full privacy-lifecycle semantics | Request proves intent; response proves final state. Current required evidence covers only intent | Clue and `RETAIN_FOR_REVIEW` are justified, but intent/result evidence scope needs clarification | N/A | NEEDS_REVISION |
| case_007 | 1/1 complete GET/200; response proves article search despite `user_id` name | `INPUT.QUERY_INTERPRETATION` active/REQUEST is supported; object authorization is correctly forbidden | Request query input + response retrieval result | None; misleading name is resolved by response semantics | N/A | VERIFIED |

## 3. Case-specific findings

### Case 001 — Owned order detail

- **Traffic fact**: authenticated GET `/api/orders/1001?include=owner`; response contains `order_id=1001`, `owner=user-42`, and `tenant=acme`.
- **Ground Truth**: one active `ACCESS.OBJECT_AUTHORIZATION` at REQUEST scope with order/reference/access-mode slots and request+response evidence.
- **Audit judgment**: the object and ownership boundary justify an authorization assessment candidate. There is no second principal, denied request, or unauthorized object access, so this is not evidence of a confirmed IDOR.
- **Human review**: the source still reserves `endpoint_semantics.business_purpose` for human review.

### Case 002 — Public health check

- **Traffic fact**: unauthenticated GET `/api/health` returns only `{"status":"ok"}`.
- **Ground Truth**: no activations or clues; all non-acceptable additional activations are false positives.
- **Audit judgment**: zero-positive semantics are supported. The four highlighted forbidden IDs are not the only inactive Capabilities; the empty expected/acceptable lists define the full negative expectation.
- **Human review**: whether any routine-liveness clue is meaningful remains a source-declared review dimension.

### Case 003 — Ambiguous record reference

- **Traffic fact**: authenticated POST body contains only opaque `ref=A-17`; the response echoes it without object type, owner, or tenant.
- **Ground Truth**: conditional object-authorization relevance, LOW/MEDIUM confidence, UNKNOWN object/ownership/tenant, and one request ref.
- **Audit judgment**: the uncertainty is evidence-driven. The label does not invent an order/user object or claim HIGH confidence.
- **Human review**: reasoning-summary quality cannot be established from Traffic alone.

### Case 004 — Explicit checkout workflow

- **Traffic fact**: GET cart `cart-41`, POST checkout with client-controlled `quantity/price/discount`, and GET created order `order-900`; the supplied Flow explicitly links all three.
- **Ground Truth**: two READ object-authorization candidates, value integrity, and FLOW state transition to `SUBMITTED`.
- **Audit judgment**: each expectation has direct Traffic support. The Flow is an input relationship, not an inference from similar endpoints. The arithmetic `50 × 2 − 20 = 80` also supports the response-calculation note.
- **Evidence nuance**: `request:case_004_t002` with `RELATED_REQUEST` is legal for a FLOW-scoped activation because that request is a member of the target Flow. A reviewer may prefer different terminology, but this is not a contract inconsistency.
- **Human review**: causal wording of Flow dependencies remains open in source provenance.

### Case 005 — Cross-partition order lifecycle

The Capability and Evidence labels are Traffic-backed, but the cross-partition expectation is not sufficiently self-describing for an authoritative baseline. See `case_005_review.md`.

### Case 006 — Privacy consent lifecycle

The Unmapped Clue and review action are justified. The expected final state and the request-only required evidence do not make intent versus result semantics sufficiently explicit. See `case_006_review.md`.

### Case 007 — Misleading user search

- **Traffic fact**: `user_id=getting-started` is a search input; the response contains an article result with `article_id=getting-started`, not a user/account object.
- **Ground Truth**: query interpretation is active; object authorization and unauthenticated-access Capabilities are forbidden.
- **Audit judgment**: request and retrieval response jointly support query-processing relevance. The case correctly tests response semantics rather than parameter-name matching.
- **Human review**: business-purpose wording remains open in source provenance.

## 4. Registry and Schema review

No direct ID, Scope, Slot, Evidence-reference, Clue-enum, or Schema-version inconsistency was found.

- All expected, acceptable, forbidden, and clue-related Capability IDs exist in the 16-capability Registry.
- All expected slot paths resolve to declared Registry fields.
- All required Evidence sources are allowed; every `response:` ref has a captured response.
- `UNMAPPED` and `RETAIN_FOR_REVIEW` are valid V2 Clue enum values.
- All Analyzer-related Schemas pin `schema_version=2.0.0`; Ground Truth files use `ground_truth_version=1.0.0`.
- Cross-partition expectations are evaluator-only structures, not Analyzer output V2 objects.

Traceability observations, not Schema failures:

1. Dataset/Ground Truth files do not pin `registry_id` and `registry_version`; this freeze binds them externally.
2. `expected_evidence.minimum_refs` is not independently consumed by the evaluator. It currently equals required-ref counts, so the effective checks coincide.
3. Evidence roles are free-form non-empty strings, not a closed Registry enum.

## 5. Audit outcome

- Deterministic Traffic/contract audit: **5 VERIFIED, 2 NEEDS_REVISION, 0 INVALID**.
- Source human-review provenance: **7 PENDING_HUMAN_REVIEW**, unchanged.
- Real-Provider baseline authorization: **NO-GO**.
- No label was changed to improve pass rates, and no Provider result was used as Ground Truth.

The remaining work is semantic clarification and human approval, not Analyzer score repair.
