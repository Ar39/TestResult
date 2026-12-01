# Phase 2E — 7-case Real Provider Baseline

> **Execution: PARTIAL · Gate verdict: FAIL · Semantic Quality evaluation: FAIL**
>
> Ground Truth 仍为 `PENDING_HUMAN_REVIEW`。本报告中的语义指标均为 **PROVISIONAL — GROUND TRUTH PENDING HUMAN REVIEW**。Harness 完成、HTTP 200、JSON 可解析、Strict Contract 通过和 Semantic Quality 通过是不同判定，不得互相替代。

## A. Execution Summary

### Run identity

| Field | Value |
|---|---|
| Quality Run ID | `quality_run_65b9c160ba334ed7af607c0ffd21ea3c` |
| Artifact root | `runs/quality/quality_run_65b9c160ba334ed7af607c0ffd21ea3c/` |
| Harness status | `COMPLETED` |
| Execution status | `PARTIAL`：9 个 prepared partitions 中仅 7 个实际执行 |
| Evaluation status | `FAIL` |
| Commit | `86ef0d8d32025eea946987c56c0b020ade3101ee` |
| Dataset | `semantic_analyzer_quality_synthetic_v1` / `1.0.0` |
| Dataset fingerprint | `d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7` |
| Cases / synthetic traffic records | 7 / 11 |
| Provider / Model | `openai-compatible` / `s-deepseek-v4.1-flash` |
| Start / end (UTC) | `2026-12-01T10:00:10.548Z` / `2026-12-01T10:01:20.382Z` |
| Quality Run duration | `69818.139 ms` |
| Analyzer latency total | `67944.746 ms` |
| Provider attempts / calls | `7 / 7` |
| Observed HTTP transport success | `7 / 7`，实际 CLI `httpx` log 均为 `HTTP/1.1 200 OK` |
| Retry / Provider switch | `0 / 0`；`allow_retry=false`、`allow_provider_switch=false` |
| Token usage | prompt `122737`；completion `13763`；total `136500` |
| Unreported usage calls | `0` |

唯一真实执行命令为：

```bash
uv run decision-pentest semantic-quality run --dataset tests/semantic_quality/dataset
```

未使用 `--case`、`--resume`、Mock、Fixture Provider、缓存响应、历史响应、输出修复或第二次真实 Run。失败 Case 未重跑。所有后续 Parser/Validator、请求重建、评分和报告工作均为离线操作，Provider 调用数为 0。

### Preflight and frozen policy

修正授权后的 preflight 位于 `../provider_7case_baseline_preflight_20261201T094959Z/`，结果为 **20/20 PASS**：

- HEAD 与 frozen commit 一致，tracked working tree clean。
- Dataset ID、版本、7 个 Case 顺序、fingerprint 和 `PENDING_HUMAN_REVIEW` 状态一致；未重新生成或修改 Dataset。
- Dataset CLI validation 通过；四个 frozen contract Git blob hash 一致。
- Context Builder、Endpoint Grouper、Prompt、Strict Schema、Validator、Provider、Analyzer、Runner、Evaluator、Report 和 CLI hash 一致。
- 离线回归测试为 `182 passed, 0 failed`。
- Provider constructor 预检无网络 I/O；API key 仅检查存在性，未打印或写入 artifact。
- 9 个 production-shaped partitions 均通过 Token Budget preflight。
- 授权单位是“每个生产 Context partition 一次真实调用”，不是强制每个逻辑 Case 一次调用，也不是强制必须凑足 9 次。

`SEMANTIC_LLM_TIMEOUT=10000.0` 直接传入 HTTPX，单位是 **seconds**。它不是 10 秒；本次观察到的约 7.4–12.2 秒 Provider latency 未接近该配置超时。

### Why execution is PARTIAL

生产 Analyzer 对每个 partition 执行“调用 → 保存 raw content → JSON parse → Strict Validation”。任一 partition Strict Validation 失败会终止当前 Case，不会继续后续 partitions，也不会自动 retry。

`case_005` 按 frozen `max_characters=2800` 准备了 3 个 partitions，但 partition 1 出现 4 个严格校验错误，因此：

- partition 1 已真实调用并保留 raw/parsed/validation 证据；
- partition 2 (`case_005_t003`) 和 partition 3 (`case_005_t002`) **从未调用**；
- 后两者没有 HTTP status、response ID、latency、token usage、raw response 或 parsed output；
- 它们不能被计为失败响应、空响应、零 token 或语义 FN/FP。

因此本次不是完整的 9/9 prepared-partition baseline，而是 **7/9 attempted、7/7 attempted HTTP success、4/7 attempted Strict-valid** 的真实执行记录。

## Gate Results

### Overall Gates A–E

| Gate | Result | Evidence-based decision |
|---|---|---|
| A — Provider Execution | **PARTIAL** | 7 次实际请求均为 HTTP 200，Provider/Model、response ID、latency 和 usage 完整，零 retry；但 `case_005` p2/p3 未执行，故不能判为 9/9 完整执行。 |
| B — Response Integrity | **PASS** | 7/7 完整 `message.content` 均保存并可由生产 Parser 解析；独立 Strict Revalidation 精确复现原结果；4 个成功 Case 的 Output 和 Clues 与 committed artifacts 完全一致。 |
| C — Frozen Schema Integrity | **PASS** | Preflight 和 post-run 的四个 frozen contracts、12 个实现文件 Git blob hash 全部一致；Dataset fingerprint、HEAD 和 tracked tree 未变化。 |
| D — Semantic Contract | **FAIL** | 仅 4/7 attempted responses 通过 Strict Validation；`case_003`、`case_005`、`case_006` 共产生 8 个原始 issue。 |
| E — Artifact Integrity | **PASS** | 7 个 Case、9 个 prepared partitions、7 份 raw、7 份 parsed、9 份逻辑请求、验证、指标和哈希均可关联；未执行分区有显式记录；最终 secret scan 与文件清单见 `artifact_integrity.json`。 |

总体 **Gate verdict = FAIL**，因为 Gate A 不是完整 PASS 且 Gate D FAIL；这与 Harness `COMPLETED` 并不矛盾。

### Per-case Gates A–E

| Case | A Provider | B Response | C Frozen | D Contract | E Artifacts | 备注 |
|---|---|---|---|---|---|---|
| case_001 | PASS | PASS | PASS | PASS | PASS | Contract 成功；Semantic Quality 仍 FAIL |
| case_002 | PASS | PASS | PASS | PASS | PASS | Contract 成功；Semantic Quality 仍 FAIL |
| case_003 | PASS | PASS | PASS | **FAIL** | PASS | 3 个 disallowed Evidence Source |
| case_004 | PASS | PASS | PASS | PASS | PASS | 单分区包含完整 checkout flow；Quality 仍 FAIL |
| case_005 | **PARTIAL** | PASS | PASS | **FAIL** | PASS | p1 有 4 个 Source issue；p2/p3 未执行 |
| case_006 | PASS | PASS | PASS | **FAIL** | PASS | 1 个 disallowed Capability Scope |
| case_007 | PASS | PASS | PASS | PASS | PASS | Contract 成功；Semantic Quality 仍 FAIL |

`case_005` 的 Gate B 仅评价实际存在的 p1 响应；未执行分区没有可供完整性判定的响应，已单列为 `NOT_EXECUTED`。

## B. Case Results

| Case | Analyzer | Prepared / attempted | Strict-valid | Analyzer latency ms | Total tokens | Metrics included | Mechanical failures | Human Review / Not Verifiable | Failure |
|---|---|---:|---:|---:|---:|---|---:|---:|---|
| case_001 | SUCCEEDED | 1 / 1 | 1 | 10898.415 | 19226 | yes | 5 | 3 / 1 | 无 Contract failure；语义失败见指标 |
| case_002 | SUCCEEDED | 1 / 1 | 1 | 7408.950 | 18405 | yes | 2 | 2 / 1 | 无 Contract failure；语义失败见指标 |
| case_003 | FAILED | 1 / 1 | 0 | 8980.498 | 19190 | **no** | 1 | 0 / 0 | `semantic_validation_failed`: 3 issues |
| case_004 | SUCCEEDED | 1 / 1 | 1 | 11640.755 | 21391 | yes | 7 | 2 / 1 | 无 Contract failure；语义失败见指标 |
| case_005 | FAILED | 3 / 1 | 0 | 8149.211 | 18974 | **no** | 1 | 0 / 0 | p1 `semantic_validation_failed`: 4 issues |
| case_006 | FAILED | 1 / 1 | 0 | 12216.025 | 20254 | **no** | 1 | 0 / 0 | `semantic_validation_failed`: 1 issue |
| case_007 | SUCCEEDED | 1 / 1 | 1 | 8650.892 | 19060 | yes | 3 | 3 / 1 | 无 Contract failure；语义失败见指标 |
| **Total** | **4 succeeded / 3 failed** | **9 / 7** | **4** | **67944.746** | **136500** | **4 / 7** | **20** | **10 / 4** | **8 Strict issues** |

三个 Contract-failed Case 的 `CONTRACT_VALIDATION_FAILURE` 是工程失败记录，不计入模型 Presence FN/FP，也不被当成全 inactive 输出。每 Case 的 execution、evaluation、raw/parsed/request refs 和独立 Gate 判定见 `case_results.json`。

## C. Partition Results

| Case / partition | Traffic IDs | Chars | Executed | HTTP | Provider latency ms | Total tokens | JSON parse | Strict result |
|---|---|---:|---|---:|---:|---:|---|---|
| case_001 p1 | `case_001_t001` | 2072 | yes | 200 | 10889.256 | 19226 | PASS | PASS |
| case_002 p1 | `case_002_t001` | 1833 | yes | 200 | 7402.603 | 18405 | PASS | PASS |
| case_003 p1 | `case_003_t001` | 2227 | yes | 200 | 8969.996 | 19190 | PASS | **FAIL — 3 issues** |
| case_004 p1 | `case_004_t001,t002,t003` | 5731 | yes | 200 | 11627.886 | 21391 | PASS | PASS |
| case_005 p1 | `case_005_t001` | 2022 | yes | 200 | 8139.259 | 18974 | PASS | **FAIL — 4 issues** |
| case_005 p2 | `case_005_t003` | 1981 | **NOT_EXECUTED** | — | — | — | N/A | N/A |
| case_005 p3 | `case_005_t002` | 2428 | **NOT_EXECUTED** | — | — | — | N/A | N/A |
| case_006 p1 | `case_006_t001` | 2448 | yes | 200 | 12205.218 | 20254 | PASS | **FAIL — 1 issue** |
| case_007 p1 | `case_007_t001` | 2177 | yes | 200 | 8642.913 | 19060 | PASS | PASS |

完整 partition ID、response ID、token budget、usage、raw/parsed/request linkage 和逐 issue allowed values 见 `partition_results.json`。

### Strict Contract failures

所有数字均来自原始 execution 和独立 revalidation；总计 **8 = 7 Source + 1 Scope**，不是 8 个 Source，也不是 9 个错误。

| Case | Location | Capability | Actual | Registry allowed | Count |
|---|---|---|---|---|---:|
| case_003 | `capability_activations[0].evidence_refs[0].source` | `ACCESS.OBJECT_AUTHORIZATION` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST, SESSION_CONTEXT` | 1 |
| case_003 | `capability_activations[2].evidence_refs[0].source` | `INPUT.STRUCTURED_PARSER` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_003 | `capability_activations[4].evidence_refs[0].source` | `API.PROPERTY_AUTHORIZATION` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_005 | `capability_activations[1].evidence_refs[0].source` | `ACCESS.OBJECT_AUTHORIZATION` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST, SESSION_CONTEXT` | 1 |
| case_005 | `capability_activations[1].evidence_refs[1].source` | `ACCESS.OBJECT_AUTHORIZATION` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST, SESSION_CONTEXT` | 1 |
| case_005 | `capability_activations[2].evidence_refs[0].source` | `API.SENSITIVE_EXPOSURE` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_005 | `capability_activations[3].evidence_refs[0].source` | `API.PROPERTY_AUTHORIZATION` | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_006 | `capability_activations[3].scope` | `BUSINESS.STATE_TRANSITION` | `REQUEST` | `ENDPOINT, FLOW` | 1 |

## D. Aggregate Quality Metrics

> 本节仅使用现有生产 Evaluator 和 frozen Ground Truth，未改评分。**PROVISIONAL — GROUND TRUTH PENDING HUMAN REVIEW**。仅 4 个 Contract-successful Case 进入模型语义指标；小样本不具统计代表性。

### Aggregate

| Metric | Value |
|---|---:|
| Evaluated / engineering-excluded Cases | 4 / 3 |
| Presence TP / FP / FN / TN | 5 / 9 / 0 / 50 |
| Presence micro Precision | 0.35714285714285715 |
| Presence micro Recall | 1.0 |
| Presence micro F1 | 0.5263157894736842 |
| Presence macro Precision / Recall / F1 | 0.4523809523809524 / 1.0 / 0.8666666666666667 |
| Fully correct expectations | 0 / 6 |
| Expectation-level accuracy | 0.0 |
| Evidence supported units | 2 / 18 |
| Evidence integrity | 0.1111111111111111 |
| Fully supported activations | 0 / 16 |
| Mechanical failure records | 20 |
| Human Review / Not Verifiable | 10 / 4 |

Presence 将 active 或 conditional 视为 positive，inactive 为 negative；精确三态结果仍独立保留。零分母指标为 `null`，未写成 0。Presence 的 0 FN 只适用于 4 个 evaluated Cases，不能推广到 3 个 excluded Cases 或未执行 partitions。

### Per-case semantic metrics

| Case | Included | TP / FP / FN / TN | Precision | Recall | F1 | Expectation accuracy | Evidence integrity |
|---|---|---:|---:|---:|---:|---:|---:|
| case_001 | yes | 1 / 3 / 0 / 12 | 0.25 | 1.0 | 0.40 | 0.0 — 0/1 | 0.20 — 1/5 units |
| case_002 | yes | 0 / 2 / 0 / 14 | 0.0 | null | null | null — 0/0 | 0.0 — 0/2 units |
| case_003 | **no** | excluded | null | null | null | null | null |
| case_004 | yes | 3 / 2 / 0 / 11 | 0.60 | 1.0 | 0.75 | 0.0 — 0/4 | 0.0 — 0/7 units |
| case_005 | **no** | excluded | null | null | null | null | null |
| case_006 | **no** | excluded | null | null | null | null | null |
| case_007 | yes | 1 / 2 / 0 / 13 | 0.3333333333333333 | 1.0 | 0.50 | 0.0 — 0/1 | 0.25 — 1/4 units |

### Failure records and evidence

| Category | Records | Origin |
|---|---:|---|
| `SEMANTIC_FALSE_POSITIVE` | 10 | Model semantics |
| `EVIDENCE_VALIDATION_FAILURE` | 6 | Model semantics |
| `CONTRACT_VALIDATION_FAILURE` | 3 | Engineering / non-evaluable artifact |
| `SEMANTIC_MISCLASSIFICATION` | 1 | Model semantics |

9 个 micro Presence FP cells 与 10 个 `SEMANTIC_FALSE_POSITIVE` failure records 是不同统计单位，不能互相替换。Evidence 汇总为：`invalid_reference_count=0`、`wrong_scope_evidence_count=0`、`missing_evidence_count=9`、`unbound_evidence_count=25`、`unsupported_activation_count=16`。完整逐 Capability、expectation、slot、clue 和 failure 数据保存在字节等同于 `metrics.json` 的 `quality_metrics.json`。

## E. Cross-case Error Analysis

详细分析见 `cross_case_analysis.md`。主要结论：

1. **当前最直接的可评估性瓶颈是 Capability-specific Contract adherence。** 三个 Case 因 7 个 disallowed Source 和 1 个 disallowed Scope 被排除；这不是 HTTP、JSON parse 或 Token Budget 失败。
2. **Fail-fast 放大了分区覆盖率损失。** `case_005` 的第一个响应失败后，剩余两个 partitions 没有执行，因此本次不能评价其跨分区 merge 行为。
3. **Over-activation  recurring。** 四个 evaluated Cases 共出现 9 个 Presence FP cells，主要涉及 Sensitive Exposure、Unauthenticated Access、Property Authorization、Object Authorization 和 Value Integrity。
4. **Evidence Ref 可解析不等于 Evidence 支持 Ground Truth 语义。** invalid ref 和 wrong-scope evidence 均为 0，但 Evidence Integrity 仅 2/18；主要差异是 free-text Evidence Role 与 Ground Truth canonical role 不一致。
5. **仍有精确 Slot 和 Source 语义偏差。** `case_001` 将预期元素 `1001` 写成 `order_id=1001`；`case_004` 将 state-transition 所需 `RELATED_REQUEST` 写成 `REQUEST`。
6. **未映射线索需要审查。** `case_001` 和 `case_007` 的 unexpected Unmapped Clues 属于 Human Review，不应自动视为无意义，也不应自动视为正确新发现。

## F. Integrity Verification

### Raw response and independent revalidation

| Case | Raw content chars | Raw response file SHA-256 | Parsed canonical SHA-256 | Strict |
|---|---:|---|---|---|
| case_001 | 7096 | `a9ff4f275cde8865b53031179a295bbd8cf602cc895090a1ed039655d904972f` | `bf9e6138bc97e8c763ed25defe75c182ce97914e34c3b1bb8535acf2847fd21b` | PASS |
| case_002 | 4368 | `47f2443c55951a6d9d3d4eafb6fed674e3981ca8f55280b0efb2c7b8f891751e` | `265110324f64194b266e86eee6b4de6cbe2c9e47dd34183bb6a34b14c04f6526` | PASS |
| case_003 | 6806 | `fa03dbaf8f2153891144d6ef078edec4c049c0bf586a6acd74dc0b97bb468f95` | `9aef7f964506b8997adf75ba1327ea96c32f398d85e3fecbdc737a09b1aa433c` | FAIL — 3 |
| case_004 | 9703 | `3d2b0443ff611347c9d423494da2e5818eb49fef876cc8046476c4bb001357f4` | `ceba85650e5405ebb3c699a1a8db89472da10b237927231cda462f0c98723496` | PASS |
| case_005 p1 | 6288 | `efeb170bf51cc29e240e063d78d328fd4cc367f46dd8bbdff280a5dbfde0b986` | `87a15eb31434d97171a4bc95974843125293842859b160304e848c00f06dc8e5` | FAIL — 4 |
| case_006 | 9882 | `3f24fa04271d777e6265db0f86675ed84792fcfcf15c43a38a2e8c00002da093` | `fd7983cca0d779739686bb935b2fbf835f61be7b62609b1329036cbf44c166c5` | FAIL — 1 |
| case_007 | 5960 | `7ae786a334bcffe10fcafbb090051576a6481d1bfbc529459c3cc14424d2fc03` | `04fcaa4472f163db9e138b8522c4f81b35b69920d66c350a811987a35f0cc8a7` | PASS |

独立离线复核结果：**7 raw、7 JSON parse PASS、4 Strict-valid、3 Strict-failed、8 原 issue 精确复现、4/4 Output equality、4/4 Clues equality、2 unexecuted、0 Provider calls**。Raw `message.content` SHA-256、response ID 和逐 issue 详情见 `validation_results.json`。

`raw_responses/` 是生产 raw artifacts 的逐字节副本；`parsed_outputs/` 是生产 `parse_model_json` 的独立解析结果。严格失败的 parsed content 只是证据，**不是** committed valid Analyzer Output，也不是修复后的输出。生产 Adapter 不持久化完整 HTTP envelope；HTTP 200 来自实际执行 CLI log，response ID、latency、usage 来自 execution metadata。`provider_requests/` 是确定性逻辑请求重建，不是 HTTP 抓包，且不含 Authorization。

### Deterministic offline evaluation/report

在已有两次重复验证之外，artifact 汇编后再次执行了 offline `evaluate` 和 `report`。以下文件执行前后 SHA-256 全部一致：

| Artifact | SHA-256 |
|---|---|
| `run_metadata.json` | `5af45b0c90231ef63ebfd426cadc3a8bafb90892843c04c769217b8fe5eed9a3` |
| `metrics.json` | `3625bb2a04fc87f9647eab00a91eb7b299f1dea86b60f1a11407762045bb3680` |
| `failures.json` | `c70d09c65c8c24af56fadc074dd6f12d76369146cb601f739c61b106b80c2692` |
| `report.md` | `bffe7e8f990c19ff761e7f19c6b38b19fc36e4a0916e565156bb461cbb7e3ca5` |
| `case_001/evaluation.json` | `518f1464654deb73ef92082418e14de17442e3196a8a737740566c4e338ff54f` |
| `case_002/evaluation.json` | `4af39dfdefe9748925c8030109ad479bbb0d8bac13e2d2d8d03f9b8da521fda7` |
| `case_003/evaluation.json` | `ecff0d6fdc2be07b0c0692265893e41d76e63036869bc1a12c8e23be2f2ddeef` |
| `case_004/evaluation.json` | `2dceed07bb1e44122901cb71e4c453f3705a03c7fc98f6faab6d6ee6107cebd1` |
| `case_005/evaluation.json` | `3ea08c9f92e0abdd1e7586e46f72ebe62ec5f385e5f2d50b8b786491b9bfe0a0` |
| `case_006/evaluation.json` | `c306f960241962cdabf5dc218f873a76ed52b1658fd218d6baec7f8c75da0c8e` |
| `case_007/evaluation.json` | `8def557efeeb7722b495dc62b3345108f942cac1481b787e713b29df03568e8f` |

### Frozen files and working tree

Post-run Dataset validation 再次返回相同 7-case fingerprint。以下 Git blob SHA-1 与 preflight 完全一致：

| Frozen file | Git blob SHA-1 |
|---|---|
| `semantic_analyzer_output_v2.schema.json` | `10e76248eb91bc5e38b53c7dd2b4626726e18d94` |
| `unmapped_clue_v2.schema.json` | `488633933167b9f4a5d9ea3e60dc094193c1af52` |
| `runtime_question_v2.schema.json` | `932e539f88b6079c53a8e0ef811c9d72222a9e6a` |
| `capability_registry.json` | `c87c695ca5e0ad8979dbca0f32ac4a3c8af1477c` |

`context.py`、`grouper.py`、`prompts.py`、`strict_schema.py`、`validation.py`、`llm.py`、`analyzer.py`、`quality_runner.py`、`quality.py`、`quality_metrics.py`、`quality_report.py` 和 `cli.py` 的 post-run hash 也全部与 preflight 一致。HEAD 仍为 `86ef0d8d...`，`git diff --check` 和 `git status --short` 无输出，tracked working tree clean。

先前两个 blocked preflight 目录和 Single Case Gate 目录在汇编前后逐文件 SHA-256 不变。最终全量 artifact hash、历史证据 hash、raw/copy equality、linkage 和 secret scan 结果见 `artifact_integrity.json`。

### Consolidated artifact inventory

| Artifact | Content |
|---|---|
| `run_manifest.json` | Run identity、来源和派生 artifact 索引 |
| `preflight.json` / `schema_integrity.json` | 20/20 PASS preflight 及其 frozen hash 证据的逐字节副本 |
| `execution_summary.json` | PARTIAL 执行状态、计数、Gate A–E 和非声明边界 |
| `provider_calls.json` | 7 次真实调用及 HTTP/log、response、latency、usage、raw/parsed linkage |
| `case_results.json` | 7 个 Case 的执行、质量、排除原因和逐 Case Gate |
| `partition_results.json` | 9 个 prepared partitions，含 2 个 `NOT_EXECUTED` |
| `raw_responses/` | 7 份原始 `message.content` wrapper 的逐字节副本 |
| `parsed_outputs/` | 7 份 deterministic parsed content，含 Strict-invalid 证据 |
| `provider_requests/` | 9 份 reconstructed logical requests；其中 2 份明确未发送 |
| `validation_results.json` | 独立生产 Parser/Validator 复核、原 issue 对照和 hashes |
| `quality_metrics.json` | 现有 `metrics.json` 的逐字节副本 |
| `quality_report.md` | 本报告 |
| `cross_case_analysis.md` | 跨 Case 错误与语义观察 |
| `artifact_integrity.json` | 最终 hash manifest、linkage、determinism、历史和 secret-scan 证据 |

## G. Phase 2F Recommendation

本节仅为建议，**未启动 Phase 2F，未修改实现，也未进行额外 Provider 调用**。

1. **P0：先解决 Capability-specific Source/Scope adherence，恢复完整可评估性。** 针对每个 Capability 的 `allowed_sources` 和 allowed Scope 检查 Prompt 与动态 Strict Provider Schema 是否把 Registry 约束无歧义地传达给模型；为 `REQUEST_RESPONSE` 误用和 `BUSINESS.STATE_TRANSITION` 的 `REQUEST` Scope 添加 focused Validator/Provider-schema tests。若上游 strict-schema 方言不支持所需条件约束，应保持生产 Validator fail-closed，通过明确 Prompt 和测试改善，不放宽 frozen Registry/Contracts。
2. **P0：保持零自动修复和失败可审计性。** 不应把 `REQUEST_RESPONSE` 自动拆成/替换为其他 Source，也不应把 REQUEST Scope 自动改成 ENDPOINT/FLOW。任何后续真实重跑都需要独立授权，并应先验证 7/7 Case Strict-valid、9/9 prepared partitions attempted，再比较语义指标。
3. **P1：处理 Evidence Role 语义，而非只做字符串归一化。** 在人工确认 Ground Truth 后，明确 canonical evidence roles 和可接受表达；避免通过宽松 synonym mapping 机械提高分数。重点复核 `RELATED_REQUEST`、state transition、object reference 和 ownership context。
4. **P1：在完整可评估后校准 over-activation。** 优先使用 health-check trap、response-only business values、property exposure 和 unauthenticated boundary 样本分析 Precision；当前 0 FN 不能抵消 3 个 Case 被排除和 2 个 partitions 未执行造成的覆盖缺口。
5. **P1：完成 Ground Truth Human Review。** 审查 10 个 Human Review 和 4 个 Not Verifiable 项、unexpected Unmapped Clues 及 `order_id=1001` 等精确 Slot 表达。审查前不得把 provisional metrics 转成质量通过、校准结论或 release Gate。
6. **不在本阶段进入 Planner 或真实流量。** 当前证据只支持该 frozen synthetic Dataset 的一次真实 Provider 执行及其离线评估，不支持统计泛化、release 决策或真实业务风险结论。

## Final Verdict

- **Harness:** `COMPLETED`
- **Execution:** `PARTIAL` — 7/9 prepared partitions attempted；2 个明确 `NOT_EXECUTED`
- **Transport:** 7/7 attempted calls HTTP 200；0 retries；usage 7/7 reported
- **Response integrity / independent revalidation:** PASS
- **Strict Semantic Contract:** FAIL — 4/7 attempted responses valid；8 issues = 7 Source + 1 Scope
- **Offline Semantic Quality evaluation:** FAIL — 仅 4/7 Cases 可进入模型指标，Ground Truth 未人工审定
- **Overall Gate verdict:** FAIL
- **Phase 2F:** 仅给出建议，未开始
