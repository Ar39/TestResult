# Provider Timeout Configuration Review

- **Phase**: Phase 2H-1R-2
- **Reviewed at**: `2026-12-03T12:08:04Z`
- **Frozen configuration reviewed**: `quality/phase_2h_1r_freeze_amendment/provider_preflight_amendment.json`
- **Frozen configuration SHA256**: `e1e0c5b0ed8890bab628d0295e78dce0f79b851942f8b81b5951cbefa1342871`
- **Frozen configuration modified**: **NO**
- **Live Provider execution**: `NOT_EXECUTED`
- **Readiness status**: **PENDING / BLOCKED FOR PHASE 2H-2**

## 1. Verified configuration-to-client chain

| Layer | Verified evidence | Result |
|---|---|---|
| Prior preflight record | `provider_preflight_amendment.json`, `request_configuration.timeout_seconds` | `10000.0` |
| Environment | `decisionPentest/.env:12` | `SEMANTIC_LLM_TIMEOUT=10000` |
| Example/default | `decisionPentest/.env.example:15`; `src/decision_pentest/config.py:78-83` | Example `90`; parsed with `float(...)`; positive values required |
| Settings field/type | `src/decision_pentest/config.py:79` | `semantic_timeout`, Python `float` |
| HTTP Client argument | `src/decision_pentest/semantic/llm.py:85-89` | `httpx.AsyncClient(timeout=self.settings.semantic_timeout, ...)` |
| HTTPX unit | HTTPX request timeout extensions | Seconds for connect/read/write/pool |
| Actual offline probe | `provider_timeout_probe.json` | `10000.0` reached all four request timeout extensions |

The offline probe instantiated the real `Settings` and `OpenAICompatibleProvider`, monkeypatched only `httpx.AsyncClient.post`, captured the constructed request, and returned a synthetic local response. It printed no credential and performed no network call.

Verified request extensions:

```json
{
  "connect": 10000.0,
  "read": 10000.0,
  "write": 10000.0,
  "pool": 10000.0
}
```

Existing test `tests/test_semantic_llm.py::test_structured_request_and_response` independently asserts the same configuration-to-request mechanism with a 12-second test value, including all four timeout stages.

## 2. Unit conclusion

There is no millisecond conversion or unit mismatch in the code path: the environment value is interpreted as seconds and passed directly to HTTPX, whose timeout values are seconds.

Therefore, `10000.0` means:

- **10,000 seconds**
- **166 minutes 40 seconds**
- **2 hours 46 minutes 40 seconds**

It does **not** mean 10 seconds. Although the prior field name `timeout_seconds` is technically accurate, the magnitude is almost certainly unsuitable for an interactive/preflight bounded request and must be explicitly reviewed rather than silently accepted.

HTTPX configures per-operation timeouts; this is not a guaranteed hard wall-clock deadline for every possible end-to-end operation. No retry is configured, but connect/read/write/pool phases are distinct.

## 3. Proposal — NOT APPROVED

A separate non-authoritative proposal is recorded in `provider_preflight_proposed.json`:

```json
{
  "proposal_status": "NOT_APPROVED",
  "proposed_timeout": {
    "timeout_seconds": 120.0,
    "timeout_unit": "seconds",
    "environment_variable": "SEMANTIC_LLM_TIMEOUT",
    "environment_value_after_approval_only": "120",
    "application_status": "NOT_APPLIED"
  }
}
```

### Rationale for 120 seconds

- Historical structured calls in the reviewed run completed in approximately 7–13 seconds.
- Two minutes provides substantial headroom for a larger structured response while preventing a stalled operation from waiting nearly three hours.
- The existing no-retry policy makes an explicit, comprehensible timeout especially important.

This is an engineering recommendation, not a human decision. A project owner may approve it, keep the current value with rationale, modify it with an explicit unit, or defer it using `human_decision_input.md`.

## 4. Application boundary

- The formal frozen preflight file was not edited.
- `.env` was not edited.
- `Settings`, Provider code, and Prompt content were not edited.
- The proposed 120-second value is not active.
- Before any real Provider preflight, the Timeout decision and the exact effective value must be confirmed and captured in the new run metadata.

## 5. Timeout readiness verdict

**Current-value traceability: PASS.** The actual value and unit are proven through to the mocked HTTP request.

**Provider Timeout Readiness for Phase 2H-2: PENDING / BLOCKED.** The current value is 2h46m40s and the proposed replacement has no human approval. No silent remediation was applied.
