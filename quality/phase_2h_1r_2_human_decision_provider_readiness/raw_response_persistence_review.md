# Raw Response Persistence Review

- **Reviewed at**: `2026-12-03T12:08:04Z`
- **Implementation**: `src/decision_pentest/semantic/storage.py`
- **Storage implementation SHA256**: `e2cef009b409c8f547b0467fb0a218861770df7195cb50b72794e10eb69c85a8`
- **Analyzer implementation SHA256**: `905df405cd84fa586ae4b8bb81f549cc1336bf30796e66d0692e4981336466ce`
- **Offline mechanism verification**: **PASS**
- **This-phase live Provider execution**: `NOT_EXECUTED`
- **Live end-to-end persistence verification**: **NOT_VERIFIED**
- **Full HTTP envelope persistence**: **NOT_IMPLEMENTED / NOT_CLAIMED**

## 1. What is persisted

`SemanticAnalysisStore.write_raw_response` stores:

```json
{"content": "<unmodified model message.content text>"}
```

at:

```text
runs/<run_id>/analyses/<analysis_id>/raw/<partition_id>.json
```

This is the original model **message.content**, including malformed model JSON. It is not the complete raw HTTP response envelope, response headers, status line, Provider error body, or wire bytes.

The Provider adapter returns an `LLMResponse` only after validating the outer HTTP/Chat Completions envelope. Therefore:

- malformed **model message.content** reaches the Analyzer and is persisted before model JSON parsing;
- invalid outer-envelope JSON, missing `choices`, transport errors, HTTP errors, and timeouts raise `LLMError` before the Analyzer receives content, so no per-partition Raw Content file is claimed for those failures;
- `provider_calls.json` in the historical run explicitly records `full_http_envelopes_persisted=false`.

Reviews and future tests must not conflate these two meanings of “Raw Response.”

## 2. Ordering and fail-closed behavior

`src/decision_pentest/semantic/analyzer.py:248-305` performs the following order:

1. Provider `analyze` returns content.
2. Response ID and token usage are recorded.
3. `write_raw_response` persists the unmodified content.
4. `parse_model_json` parses it.
5. Strict transport/Registry/partition validation runs.
6. Only validated Partitions reach `merge_analysis_partitions`.
7. `write_success` commits Output, Clues, and finally the SUCCEEDED Execution marker.

On parse/validation failure, the Raw Content remains for diagnosis, `output_artifact` is null, and no success Merge Output is committed. Storage is non-overwriting and uses staged success commits.

## 3. Run ID, Case, Partition, Provider, and Model binding

| Binding | Mechanism | Assessment |
|---|---|---|
| Run ID / Analysis ID | Directory hierarchy plus `run.json`, `execution.json`, and quality `run_metadata.json` | Present |
| Partition | Raw filename and `partition_id` in context/execution partition records | Present |
| Case | Quality run metadata maps Case → Analyzer Run/Analysis; context maps Partition → Traffic IDs | Present through external metadata |
| Provider / Model | Analyzer execution and quality run metadata record both | Present through external metadata |
| Raw → Analyzer Output | Execution `artifact_manifest.raw_responses`, raw refs in partition records, shared run/analysis/partition identity, and Output manifest | Present for successful committed outputs through path/ID association |
| Raw file self-description | Raw JSON contains only `content` | **Not self-describing; requires adjacent metadata** |
| Cryptographic Raw → Output binding | Historical offline parsed artifacts include raw file/content hashes; production success manifest is primarily path/ID based | **Not a complete end-to-end cryptographic chain** |

The `analysis_id` inside unvalidated model content is not treated as trustworthy provenance by itself.

## 4. Historical artifact verification

The following historical production artifacts were located by Run ID and compared byte-for-byte with the quality-run Raw Response copies:

### Case 005

- Analyzer Run: `run_20261201_180050`
- Analysis: `quality_analysis_2e5e7dfa0e2e420cb24ed8502863fb99`
- Partition: `...:partition:0001`
- Traffic: `case_005_t001`
- Provider / Model: `openai-compatible` / `s-deepseek-v4.1-flash`
- Raw file SHA256: `efeb170bf51cc29e240e063d78d328fd4cc367f46dd8bbdff280a5dbfde0b986`
- Copy comparison: **MATCH**
- Strict validation: **FAIL**; no committed Analyzer/Merge Output
- Partitions 2/3: **NOT_EXECUTED**, so no Raw Response is expected

### Case 006

- Analyzer Run: `run_20261201_180059`
- Analysis: `quality_analysis_7b32d2073a8341c2a4274f86d153c400`
- Partition: `...:partition:0001`
- Traffic: `case_006_t001`
- Provider / Model: `openai-compatible` / `s-deepseek-v4.1-flash`
- Raw file SHA256: `3f24fa04271d777e6265db0f86675ed84792fcfcf15c43a38a2e8c00002da093`
- Copy comparison: **MATCH**
- Strict validation: **FAIL**; no committed Analyzer/Merge Output

These historical files demonstrate that Raw Content artifacts existed in a prior real run. They do not constitute a new live persistence test in this phase, and neither Case provides a successful Raw → valid Analyzer Output example because both failed strict validation.

The offline parsed artifacts contain `source_raw_response_ref`, raw file/content hashes, and `committed_valid_analyzer_output=false`. They are deterministic diagnostic parses, not repaired Analyzer Outputs.

## 5. Offline tests executed in this phase

The 262-test offline run passed. Relevant coverage includes:

- successful multi-Partition Raw Content persistence and manifest association;
- malformed model JSON preserved before parse failure;
- strict-invalid model output preserved without repair;
- no Merge/Success Output after Provider, parse, or validation failure;
- dangling and invalid raw references rejected by the Quality Runner;
- staged, non-overwriting success persistence.

See `offline_contract_test_results.json` and `offline_contract_tests.txt`.

## 6. Verdict and remaining gate

- **Raw message.content persistence mechanism**: `PASS_OFFLINE`.
- **Run/Case/Partition/Provider/Model association**: `PASS_STATIC_AND_OFFLINE`, using external metadata.
- **Historical Raw artifacts**: `VERIFIED_BYTES_AND_REFERENCES` for the reviewed files.
- **This-phase real Provider Raw Response persistence**: `NOT_EXECUTED`.
- **Live Raw → valid Analyzer Output end-to-end verification**: `NOT_VERIFIED`.
- **Full HTTP envelope persistence**: not present and not claimed.

Before Phase 2H-2, a separately authorized limited live preflight must persist a real response, locate it by Run/Analysis/Partition, verify Provider/model/Case bindings, and associate it with a valid committed Analyzer Output without fallback or repair. Until then, Raw Response Persistence is a **blocking readiness item**, despite the passing offline mechanism tests.
