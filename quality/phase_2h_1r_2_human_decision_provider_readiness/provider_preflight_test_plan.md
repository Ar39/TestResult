# Provider Compatibility Preflight Test Plan

- **Phase**: Phase 2H-1R-2
- **Plan created at**: `2026-12-03T12:08:04Z`
- **Offline / Mock / Local Contract Tests**: **EXECUTED — 262 PASSED**
- **Real Provider Baseline**: **NOT_EXECUTED**
- **Phase 2H-2**: **NOT_AUTHORIZED / NO-GO**

## 1. Test policy

1. Send exactly one Provider attempt per Partition; no silent retry or Provider switch.
2. Never repair malformed JSON or incompatible semantic output to make a test pass.
3. Persist model `message.content` before parsing/validation when the Provider adapter returns content.
4. Fail closed: Provider, parse, validation, or persistence errors must not become empty-semantics success.
5. Do not commit Merge/Analyzer success artifacts after a failed Partition.
6. Use synthetic, nonsecret data only.
7. Do not execute a real network Provider call without the explicit authorization described in Section 5.
8. Offline success is not evidence of real endpoint availability, Provider/model identity, or strict Structured Output compatibility.

## 2. Required test matrix and current results

| ID | Required coverage | Offline method and expected assertion | Current result | Remaining live/readiness work |
|---|---|---|---|---|
| PCT-01 | Provider request success | Mock HTTP 200 with one valid completion. Assert one request, model/max_tokens/messages, strict `json_schema`, response ID/usage/content, and timeout extensions. | **PASS_OFFLINE** | One explicitly authorized real synthetic request to verify actual endpoint/model and Structured Output behavior. |
| PCT-02 | Provider Timeout | Inject `httpx.ReadTimeout`; assert `llm_timeout`, one call, no retry/fallback, terminal Partition failure, and no Merge. Capture configured timeout at request extensions. | **PASS_OFFLINE** | Approve effective timeout; optionally repeat against a controlled local delayed server. Do not wait 10000 seconds on a real endpoint. |
| PCT-03 | Illegal JSON | Test invalid outer-envelope JSON → `llm_invalid_json`; separately test malformed model content → validation failure, original content persisted, no repair/output. | **PASS_OFFLINE** | Controlled local negative test only; no need to induce malformed output from the real Provider. |
| PCT-04 | Missing fields | Test missing choices/message content and missing required semantic fields. Assert typed failure and no valid-output claim. | **PASS_OFFLINE** | Controlled local negative test; verify run metadata classifies the engineering failure. |
| PCT-05 | Schema-incompatible result | Supply scope/Evidence/slot/type violations. Assert strict rejection, fail-fast, Raw Content preservation where applicable, and no success artifacts. | **PASS_OFFLINE** | Real success response must pass the same frozen strict validator without adaptation or semantic repair. |
| PCT-06 | Raw Response persistence | Exercise successful, malformed-content, and strict-invalid-content responses. Assert per-Partition original `message.content` exists before parsing and is not overwritten. | **PASS_OFFLINE_MECHANISM** | A real response must be persisted and found by Run/Analysis/Partition. Full HTTP envelope persistence is not claimed. |
| PCT-07 | Raw ↔ Analyzer Output association | Verify context, partition records, raw refs, output manifest, Case/Run/Analysis IDs, and Provider/model metadata; reject dangling/corrupt refs. | **PASS_OFFLINE_PATH_AND_ID_BINDING** | Verify a real Raw Content file through to a valid committed Analyzer Output. Current Case 005/006 historical failures cannot supply this success linkage. |
| PCT-08 | Provider Error Fail-Closed | Inject HTTP/transport/timeout/parse/validation/persistence failures. Assert typed failure, no fallback/retry/repair, no empty-semantics success, and no committed output. | **PASS_OFFLINE** | Confirm the authorized live preflight stops on the first real error and preserves truthful failure metadata. |

Detailed node-level evidence is in `offline_contract_test_results.json`; raw output is in `offline_contract_tests.txt`.

## 3. Executed offline verification

Working directory: `decisionPentest` repository root at commit `4d426848f47f8ae2953966b6dc4c2c2220f1b1ff`.

```bash
PYTHONDONTWRITEBYTECODE=1 .venv/bin/python -I -m pytest \
  -p no:cacheprovider -q \
  tests/test_semantic_llm.py \
  tests/test_semantic_storage.py \
  tests/test_semantic_analyzer.py \
  tests/test_semantic_strict_schema.py \
  tests/semantic_quality/test_quality_runner.py \
  tests/semantic_quality/test_evaluator.py
```

Result:

```text
262 passed in 38.06s
```

An additional no-network probe instantiated the real Settings/Provider and captured the constructed HTTPX request through a monkeypatched `post`. It verified `10000.0` seconds for connect/read/write/pool. See `provider_timeout_probe.json` and `provider_timeout_review.md`.

## 4. Offline acceptance decision

All eight required **offline** contract areas passed. This satisfies only the local mechanism/contract-test gate. It does not satisfy:

- real endpoint availability;
- real Provider/model identity verification;
- real strict Structured Output compatibility;
- live Raw Response persistence and Raw → valid Analyzer Output association;
- human semantic or Ground Truth approval.

## 5. Explicit confirmation required before any real Provider call

The project owner must return a separate explicit decision using `human_decision_input.md`, Section E. The authorization must include:

- Reviewer identity and UTC timestamp;
- an unambiguous statement authorizing a **limited real Provider Preflight**;
- approved Provider, model, and endpoint identity;
- exact synthetic Case/Partition scope;
- maximum real call count and token/cost budget;
- approved Timeout in seconds;
- confirmation that only synthetic/nonsecret data will be sent;
- Raw `message.content` persistence consent and scope limits.

No phrase such as “continue,” “run tests,” approval of this plan, approval of Case 005/006, or completion of offline tests is sufficient by itself to authorize real network execution. If authorization is absent or ambiguous, remain at `live_provider_execution: NOT_EXECUTED` and stop safely.

## 6. Limited live preflight procedure — PLAN ONLY, NOT EXECUTED

### Preconditions

1. Complete the authorization in Section 5.
2. Resolve and record the effective Timeout; current 10000 seconds must not be silently changed.
3. Record Provider/model/endpoint, no-retry/no-fallback policy, Prompt content SHA256, approved Prompt Version if available, schema/Registry hashes, Dataset fingerprint, and source commit.
4. Use one approved synthetic Partition, not the seven-case Baseline.
5. Ensure no real credentials or sensitive Traffic appear in prompts or artifacts other than the Provider credential used locally for authentication; never persist that credential.

### Execution and evidence steps

1. Create a new Run ID and immutable preflight configuration record.
2. Execute at most the authorized number of real requests; recommended initial compatibility probe is one request.
3. Record actual Provider/model, response ID, latency, usage, and request attempt count. Do not claim a full raw HTTP envelope if only `message.content` is stored.
4. Persist original `message.content` before parsing.
5. Parse once and validate against the frozen strict schema/Registry/partition contract. Do not retry or repair.
6. On success, verify the committed Analyzer Output, execution success marker, Raw refs, Case/Partition bindings, and Provider/model metadata.
7. On any error, stop fail-closed, record the typed failure, and confirm no valid-output or Benchmark PASS claim.
8. Recompute artifact hashes and issue a separate live preflight report. Do not automatically proceed to Phase 2H-2.

### Controlled negative tests

Timeout, illegal JSON, missing fields, incompatible Schema, and fail-closed negative paths should remain Offline/Mock/Local Contract Tests. They do not justify extra real Provider calls.

## 7. Exit criteria

A future live preflight report must show all of the following before Provider Readiness can be considered complete:

- [ ] Explicit live authorization recorded.
- [ ] Effective Timeout approved and verified in the request.
- [ ] Actual endpoint and Provider/model identity verified.
- [ ] Strict Structured Output request succeeded without fallback or repair.
- [ ] Real Raw Content persisted and discoverable by Run/Analysis/Partition.
- [ ] Raw Content associated with a valid committed Analyzer Output and Case/Provider/model metadata.
- [ ] All eight offline contract areas still pass.
- [ ] No unresolved critical error or artifact-integrity failure.

Current state: **offline criteria pass; every live-only item remains unexecuted/unverified. Phase 2H-2 remains NO-GO.**
