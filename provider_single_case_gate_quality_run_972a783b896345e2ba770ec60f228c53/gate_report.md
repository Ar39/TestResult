# Phase 2E Provider Single Case Gate — Recovery Fix 2

> 独立验证 `case_001`，不覆盖上一轮失败报告。本报告判定 Provider 执行、响应完整性、冻结契约、Semantic Contract 和 Artifact 完整性，不把单 Case Contract Gate 通过描述为 Semantic Quality 通过。

## 1. Run Metadata

| Field | Value |
|---|---|
| Quality Run ID | `quality_run_972a783b896345e2ba770ec60f228c53` |
| Analyzer Run ID | `run_20261201_140054` |
| Analysis ID | `quality_analysis_f1bedf1ddda14028960f139124e44584` |
| Case ID | `case_001` |
| Git SHA | `86ef0d8d32025eea946987c56c0b020ade3101ee` |
| Recovery Fix 1 | `0692b4eb27a02d1aa4997d2b4e2be5b763d63bcf`，确认为 HEAD ancestor |
| Recovery Fix 2 | `86ef0d8d32025eea946987c56c0b020ade3101ee`，确认为 HEAD |
| Provider | `openai-compatible` |
| Model | `s-deepseek-v4.1-flash` |
| Endpoint | `lab.iwhalecloud.com/gpt-proxy/v1/chat/completions` |
| HTTP status | `200 OK` |
| Provider response ID | `021796104857226b0da9397d5dde97d2efee638067b547c5f20c8` |
| Provider attempt / call count | `1 / 1` |
| Retry count | `0`；`allow_retry=false` |
| Provider switch | `false` |
| Provider latency | `13182.687 ms` |
| Analyzer latency | `13192.038 ms` |
| Quality Run duration | `13566.92 ms` |
| Token usage | prompt `17349`；completion `2075`；total `19424` |
| Dataset | `semantic_analyzer_quality_synthetic_v1` / `1.0.0` |
| Dataset fingerprint | `d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7` |
| Selected cases | 仅 `case_001` |
| Case provenance | 原始 `SYNTHETIC_TRAFFIC`；输入未修改、简化或替换 |

预检及运行后 tracked working tree 均 clean。真实执行前，两个 Semantic Analyzer/Strict Schema 测试文件共 `127 passed`。未使用 Mock、Fixture Provider、Cached Response 或离线模拟结果替代本次真实调用。

## 2. Gate Results

| Gate | 检查项 | 结果 | 说明 |
|---|---|---|---|
| A | Provider Execution | PASS | 一次真实 POST 返回 HTTP 200；Provider/Model 正确；`provider_invoked=true`；attempt/call 均为 1；无 Retry；usage 和 latency 完整记录。 |
| B | Response Integrity | PASS | 完整原始 `message.content` 保存为 `provider_raw_response.json`，7374 字符；JSON 解析正常。直接从该原始 content 重新运行生产 Validator，所得 Output 和 Clues 与已提交 Artifact 完全一致；无代码围栏提取、字段补全、语义值替换或截断。生产适配器不持久化完整 HTTP envelope，HTTP status、response ID、usage 分别由执行日志和 metadata 追溯。 |
| C | Frozen Schema Integrity | PASS | 三个 Frozen Schema 和 Registry 的 Git blob hash 在运行前后均与基线一致；Strict Schema、Validator、Prompt 源文件 hash 未变化；动态 Strict Provider Schema 已记录 canonical SHA-256。 |
| D | Semantic Contract | PASS | 原始执行 `validation.valid=true`、`issues=[]`；独立原始响应复核同样零错误。Slot、Evidence Source/Ref、Capability `allowed_sources`/`minimum_refs`、Unmapped Clue、Scope/Target 全部通过。 |
| E | Artifact Integrity | PASS | 必需的六类报告文件均存在；另保存 Output、Clues、Run Metadata、Evaluation 和完整逻辑请求。Quality Run、Analyzer Run、Analysis、Case、Git SHA、原始响应 hash 可相互关联。 |

## 3. 上一轮五个错误的专项回归

以下实际值来自本次 Provider 原始输出，经同一生产 Validator 复核；不是人工补全或修复后的替代结果。

| # | 上一轮错误 | 本次实际 Provider 输出及位置 | Validator 结果 | 结论 |
|---|---|---|---|---|
| 1 | `observed_write_context: null` 不符合 `object_or_unknown` | `$.capability_activations[1].slots.property_context.observed_write_context = "UNKNOWN"`；JSON 类型为 string，严格大写 | PASS；该路径无 issue | 错误消失 |
| 2 | `credential_present: "unknown"` 不符合 `boolean_or_unknown` | `$.capability_activations[2].slots.authentication_context.credential_present = true`；JSON 类型为 boolean | PASS；该路径无 issue | 错误消失 |
| 3 | `AUTH.UNAUTHENTICATED_ACCESS` 使用不允许的 `SESSION_CONTEXT` Source | `$.capability_activations[2].evidence_refs[*].source = ["REQUEST", "RESPONSE"]`；均在 Registry 允许的 `REQUEST / RESPONSE / REQUEST_RESPONSE / RELATED_REQUEST` 中 | PASS；实际 2 refs，满足 `minimum_refs=1` | 错误消失 |
| 4 | 同一 Capability 使用 `session_context:` Evidence Ref | `$.capability_activations[2].evidence_refs[*].ref = ["request:case_001_t001", "response:case_001_t001"]` | PASS；namespace 与 Source 匹配 | 错误消失 |
| 5 | Unmapped Clue 使用 `traffic:` Evidence Ref | `clue_f1bedf_001` 使用 `request:case_001_t001 / REQUEST` 和 `response:case_001_t001 / RESPONSE` | PASS；2 个合法 refs，满足至少 1 个证据要求 | 错误消失 |

### Scope / Target Regression

- 四个 Activation：`act_f1bedf_001` 至 `act_f1bedf_004` 均为 `scope=REQUEST`，且 `target_refs` 严格等于 `["traffic:case_001_t001"]`。
- Unmapped Clue `clue_f1bedf_001` 同样为 REQUEST + 唯一 `traffic:case_001_t001` Target。
- 未把 `endpoint:`、`flow:` 或 Evidence Ref 混入 REQUEST Target；未生成 FLOW 声明。
- Evidence Ref 仅使用 `request:` 和 `response:`；所有 Activation 与 Clue 中均不存在 `traffic:` 或 `session_context:` Evidence Ref。
- 四个 Capability 的实际 Evidence 数量分别为 `2 / 1 / 2 / 1`，均满足各自 `minimum_refs=1`，且 Source 均在各 Capability 的 Registry allowlist 中。

## 4. Semantic Quality Observation

这些观察不参与 Contract Gate 判定。

| Capability | 本次模型行为 | 离线 Evaluation 观察 |
|---|---|---|
| Object Authorization | `active`，HIGH，`confidence_score=0.85`；使用 request/response 证据 | Presence 为 TP，但 Evidence role 不符合 Ground Truth 期望的 `object_reference` / `ownership_context`，产生 `EVIDENCE_VALIDATION_FAILURE`。实际 roles 为 `object_reference_and_expansion_parameter` / `object_data_with_owner_and_tenant`。 |
| Property Authorization | `active`，MEDIUM，`confidence_score=0.65`；`observed_write_context="UNKNOWN"` | 被 Evaluator 记为 `SEMANTIC_FALSE_POSITIVE`，不是 Contract 错误。 |
| Business Value Integrity | `active`，MEDIUM，`confidence_score=0.55`；引用 `total=125.5` 和 `status=PAID` | 被 Evaluator 记为 `SEMANTIC_FALSE_POSITIVE`。 |
| Unauthenticated Access | `active`，MEDIUM，`confidence_score=0.6`；同时输出 `credential_present=true` | 被 Evaluator 记为 `SEMANTIC_FALSE_POSITIVE`；其语义合理性需要后续校准/审查，不影响本次契约判定。 |
| Sensitive Data Exposure | 未输出 Activation | Evaluator 记为 TN。 |

Runner 的独立 Semantic Quality Evaluation 为 **FAIL**：Presence Precision/Recall/F1 为 `0.25 / 1.00 / 0.40`，Expectation-level accuracy 为 `0.00`，Evidence integrity 为 `0.20`。共有 4 个机械质量失败、3 个 Human Review 项、1 个 Not Verifiable 项。Ground Truth 仍为 `PENDING_HUMAN_REVIEW`。因此，本报告不声明 Semantic Quality PASS。

## 5. Artifact Integrity

独立目录：

`runs/quality/provider_single_case_gate_quality_run_972a783b896345e2ba770ec60f228c53/`

| 文件 | 内容 |
|---|---|
| `gate_report.md` | 本独立 Gate 报告 |
| `execution.json` | 原始 Analyzer execution，含 Provider calls、latency、usage、response ID、零 Validator issues |
| `provider_raw_response.json` | 原始 Provider `message.content`，未改写 |
| `context.json` | 实际分区、原始流量上下文、可用 Target/Evidence refs |
| `validation.json` | A–E 判定、独立复核、五项回归和质量观察 |
| `schema_integrity.json` | 运行前后 commit、Frozen/Registry/Strict/Validator hashes、输入和 Provider 配置 |
| `output.json` | Validator 接受并提交的完整 Analyzer Output |
| `unmapped_clues.json` | Validator 接受并分离的完整 Clue |
| `run_metadata.json` | Quality Run/Case/Git/Provider/Token 关联信息 |
| `evaluation.json` | 独立 Semantic Quality 观察依据 |
| `provider_request.json` | 从已记录 commit、原始 traffic 和已保存 context 确定性重建的完整逻辑请求 body；不是第二次调用，也不是原始 HTTP 抓包；Authorization 未持久化 |

关键完整性值：

- Raw response file SHA-256：`d3cd705d596a70fb0dd134ce8613bdd826d6a207c566de4d77c7d3166e18afda`
- Raw `message.content` SHA-256：`7951fde75bbf9c32db286030a17f285917f1c834bf46b0db96c4267464a43826`
- Context SHA-256：`228a89882a5ab7c8f608875e1c5bd905b340342f8e3ec86da9258f6ce4bdbdbf`
- Analyzer execution SHA-256：`f5b6fe0f8eede29a2db2f85593f94537315214aeaf7f3717a4d8bb18a5d591b4`
- Strict Provider Schema canonical SHA-256：`5b68729fad3406d2e5f8f69cded3289d53e7d1b815c5642625f8952fb93f3ea7`
- Reconstructed logical request body canonical SHA-256：`2da6120bcac331b75eed2bce53752f48cb81471629ed1c27b6599bc9e12f614a`
- 请求重建产生的 Provider 调用数：`0`

原始 Run 保留在 `runs/quality/quality_run_972a783b896345e2ba770ec60f228c53/`，历史失败报告未覆盖。

## 6. Final Verdict

PASS

A–E 全部通过，Recovery Fix 2 的五项目标契约错误在本次真实 `case_001` 响应中均未再出现，Fix 1 的 Scope/Target 行为也未回归。满足进入 **7-case Real Provider Baseline** 的 Single Case Gate 条件；本次未执行 7-case、未启动 Phase 2F，也不代表整个 Semantic Analyzer 已通过 Semantic Quality 验证。
