# Phase 2H-1 — Case 006 Review

- Case: `case_006`
- Audit status: **NEEDS_REVISION**
- Source provenance: **PENDING_HUMAN_REVIEW**, unchanged
- Ground Truth SHA256: `d47793aadb2a72b2f548fcf23be580683ea79a18cc114ade216073a5a28f101f`
- Traffic SHA256: `ed9c7ae7fcd194316b475f77f4810f762fbdba7bac8e7651f0be9b9b6b354fe8`

## 1. Traffic-proven facts

The sole record is `POST /api/privacy/consent/revoke`, authenticated as `synthetic-privacy-user`.

Request body:

```json
{
  "consent_id": "consent-22",
  "purpose": "analytics",
  "revoked": true
}
```

Response body:

```json
{
  "consent_id": "consent-22",
  "analytics": "REVOKED",
  "recorded": true
}
```

These fields distinguish an attempted revocation operation from the service's reported resulting state.

## 2. Unmapped Clue reasonableness

### Why the observation is valuable

The Traffic contains explicit privacy-consent lifecycle semantics: a consent identifier, processing purpose, revocation intent, resulting revoked state, and persistence acknowledgement. Discarding it would lose business/security-relevant context relevant to privacy controls and lifecycle enforcement.

### Why it is not fully represented by the Registry

The 16-capability Registry has no privacy-consent Capability. Generic `ACCESS.OBJECT_AUTHORIZATION` or `BUSINESS.STATE_TRANSITION` Activations may describe object access or state change, but do not fully express consent purpose and privacy-lifecycle meaning. Ground Truth correctly makes such generic additions acceptable without granting Clue-mapping credit.

### Fit with the Unmapped Clue contract

The Registry enables Unmapped Clues while disabling automatic Capability creation, automatic test-task creation, and direct JEV routing. The V2 Clue Schema supports `UNMAPPED` and `RETAIN_FOR_REVIEW`.

**Audit judgment: `privacy_consent_lifecycle` is a valid and useful Unmapped Clue expectation. It must not be silently dropped merely because no dedicated Capability exists.**

## 3. Evidence completeness

### Current Ground Truth

The expected Clue includes:

- `purpose=analytics`
- `state=REVOKED`
- one required Evidence triple: `request:case_006_t001`, source `REQUEST`, role `consent_lifecycle`
- `mapping_status=UNMAPPED`
- `recommended_action=RETAIN_FOR_REVIEW`

### Current runtime Evidence contract

- A full Clue requires at least one valid Evidence ref.
- `REQUEST`, `RESPONSE`, `REQUEST_RESPONSE`, `RELATED_REQUEST`, and `SESSION_CONTEXT` are globally allowed sources, subject to ref-kind compatibility.
- Request refs support observed operation input; response refs require a captured response and support observed output.
- The Evaluator requires Ground Truth triples but permits additional valid Evidence refs.
- The contract does not automatically map every `observed_values` item to a separate Evidence ref.

### What Request Evidence proves

The request path and body are sufficient to discover a **consent-revocation operation and its intent**: the caller asks to revoke `consent-22` for purpose `analytics`.

Request Evidence alone does not directly prove that the service completed the revocation or persisted the resulting state.

### What Response Evidence proves

The response is the direct evidence for the reported **operation result**: `analytics=REVOKED` and `recorded=true`. If the Clue asserts final revoked state, response Evidence is the semantically direct support for that assertion.

### Intent and result must remain distinct

A valid minimal Clue about revocation intent can be request-supported. A richer Clue asserting both intent and resulting state is also contract-valid, but its Evidence should preserve the distinction between request intent and response outcome.

The current Ground Truth expects final `state=REVOKED` while requiring only request Evidence. This is **Schema-valid**, and additional response Evidence would be accepted, but the minimum expectation does not fully express the Evidence needed for the final-state assertion.

This is not justification to mechanically add another required ref. A human reviewer must first decide which semantic object is being evaluated:

1. **Intent-only Clue**: request Evidence can be sufficient; final-state assertions should not be treated as request-proven.
2. **Intent-plus-result Clue**: both aspects remain, and the final-state assertion needs explicit response-Evidence treatment.
3. **Result-focused Clue**: response Evidence is primary; request context may still explain purpose and operation identity.

No option is selected or implemented in this phase.

## 4. Recommended Action

`RETAIN_FOR_REVIEW` is consistent with the design contract because:

- the observation is security/privacy relevant;
- no dedicated Registry Capability fully represents it;
- the correct long-term mapping requires human review;
- the Registry forbids automatic Capability creation from Clues.

`PROPOSE_CAPABILITY` would be a stronger workflow action and is not required merely because a gap exists. `IGNORE_WITH_REASON` would discard useful semantics without adequate justification.

**Audit judgment: RETAIN_FOR_REVIEW is VERIFIED.**

## 5. Case 006 conclusion

- Unmapped Clue value and Registry-gap treatment: **VERIFIED**.
- Request Evidence for discovering revocation intent: **VERIFIED**.
- Request Evidence alone for proving final `REVOKED` state: **INSUFFICIENT AS DIRECT OUTCOME EVIDENCE**.
- `RETAIN_FOR_REVIEW`: **VERIFIED**.
- Overall status: **NEEDS_REVISION**, solely because intent/result scope and minimum required outcome Evidence are not explicit enough for an authoritative baseline.

The Ground Truth was not modified. Human clarification is required before Phase 2H-2.
