# Phase 2E — 7-case Real Provider Baseline Preflight

> 本报告记录真实 Baseline 执行前的只读预检结果。调用策略与冻结的分区行为直接冲突，因此未创建 Quality Run，未执行任何 Case，也未发起 Provider 网络请求。本报告不复用 Single Case Gate 或历史运行的指标冒充七案例 Baseline 结果。

## 1. Preflight Metadata

| Field | Value |
|---|---|
| Preflight ID | `provider_7case_baseline_preflight_20261201T084243Z` |
| Timestamp (UTC) | `2026-12-01T08:42:43Z` |
| Status | `BLOCKED` |
| Git SHA | `86ef0d8d32025eea946987c56c0b020ade3101ee` |
| Expected Git SHA | `86ef0d8d32025eea946987c56c0b020ade3101ee` |
| Tracked working tree | clean |
| Quality Run ID | 无；未创建 Quality Run |
| Baseline execution started | `false` |
| Network calls | `0` |
| Provider attempts / calls | `0 / 0` |
| Retries | `0` |
| Previous artifacts reused or modified | `false / false` |
| Provider | `openai-compatible` |
| Model | `s-deepseek-v4.1-flash` |
| Endpoint | `lab.iwhalecloud.com/gpt-proxy/v1/chat/completions` |
| Dataset | `semantic_analyzer_quality_synthetic_v1` / `1.0.0` |
| Dataset fingerprint | `d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7` |
| Ground Truth review status | `PENDING_HUMAN_REVIEW` |

## 2. Blocking Issue

**Code:** `provider_call_policy_conflicts_with_frozen_partitioning`

本次要求每个 Case 恰好执行一次真实 Provider 调用，七个 Case 的成功路径因此最多且必须共调用七次。但冻结 Dataset 中 `case_005` 的 `run_config.max_characters=2800` 会由未修改的生产 Context Builder 确定性生成三个分区，未修改的 Analyzer 会对每个分区分别调用一次 Provider。

因此：

- `case_005` 单独需要三次调用，而不是一次；
- 七个 Case 的完整成功路径需要九次调用，而不是七次；
- 同时满足“一次调用每 Case”和“保持 Dataset、Runner、Analyzer 及分区行为不变”在现有条件下不可实现；
- 将 `case_005` 强行限制为一次调用，必须改变冻结 Dataset、Case 选择或生产执行行为，均不在本次授权范围内。

按照遇到不可验证执行条件即停止的要求，预检在真实执行前终止。没有通过修改 `max_characters`、删减 Case、合并分区、复用缓存或伪造响应来规避冲突。

## 3. Per-case Call Policy Verification

| Case | Traffic | `max_characters` | 生产分区数 | 所需 Provider 调用数 | 执行状态 |
|---|---:|---:|---:|---:|---|
| `case_001` | 1 | 200000 | 1 | 1 | `NOT_EXECUTED` |
| `case_002` | 1 | 200000 | 1 | 1 | `NOT_EXECUTED` |
| `case_003` | 1 | 200000 | 1 | 1 | `NOT_EXECUTED` |
| `case_004` | 3 | 200000 | 1 | 1 | `NOT_EXECUTED` |
| `case_005` | 3 | 2800 | 3 | 3 | `NOT_EXECUTED` |
| `case_006` | 1 | 200000 | 1 | 1 | `NOT_EXECUTED` |
| `case_007` | 1 | 200000 | 1 | 1 | `NOT_EXECUTED` |
| **合计** | **12** | — | **9** | **9** | **0 个 Case 执行** |

`case_005` 的确定性分区为：

1. `case_005_t001`，1938 字符；
2. `case_005_t003`，1897 字符；
3. `case_005_t002`，2344 字符。

该 Case 的 Ground Truth 还要求 `minimum_partition_count=2`，并明确说明降低字符预算就是为了强制产生多个分区。策略冲突的阻断 Case 为 `case_005`，其余 Case 也因同一 Quality Run 未启动而全部保持 `NOT_EXECUTED`。

## 4. Gate Results

| Gate | 检查项 | 结果 | 说明 |
|---|---|---|---|
| A | Provider Execution | `NOT_EVALUATED` | 未发起请求；无 HTTP 状态、响应 ID、usage 或 latency 可作为 Baseline 结果。 |
| B | Response Integrity | `NOT_EVALUATED` | 未产生 Provider 响应；未创建或改写 raw response。 |
| C | Frozen Schema Integrity | `PASS` | 三个冻结 V2 Schema 和 Capability Registry 的实际 Git blob SHA1 均与预期一致；记录实现亦固定于指定 commit。 |
| D | Semantic Contract | `NOT_EVALUATED` | 没有新 Analyzer Output，无法执行本 Baseline 的契约判定。 |
| E | Artifact Integrity | `NOT_EVALUATED` | 没有 Quality Run artifact 可判定；本目录仅保存真实预检与阻塞证据。 |

冻结文件的预期与实际 Git blob SHA1：

| Frozen input | Git blob SHA1 | 结果 |
|---|---|---|
| `semantic_analyzer_output_v2.schema.json` | `10e76248eb91bc5e38b53c7dd2b4626726e18d94` | unchanged |
| `unmapped_clue_v2.schema.json` | `488633933167b9f4a5d9ea3e60dc094193c1af52` | unchanged |
| `runtime_question_v2.schema.json` | `932e539f88b6079c53a8e0ef811c9d72222a9e6a` | unchanged |
| `capability_registry.json` | `c87c695ca5e0ad8979dbca0f32ac4a3c8af1477c` | unchanged |

Dataset 校验结果为 `PASS`，Case 数和顺序保持为七个；`protected_diff_empty=true`。详细 hash 和实现版本见 `schema_integrity.json`。

## 5. Timeout / Latency Investigation

当前 `SEMANTIC_LLM_TIMEOUT` 的有效配置值为 `10000.0`。生产 Adapter 将该值直接传给 HTTPX，而 HTTPX 的单位是**秒**，不是毫秒；connect/read/write/pool 四项 timeout 均为 `10000.0` 秒。

此前 Single Case Gate 的 Provider latency 为 `13.182687` 秒，与上述 transport timeout 一致。该延迟不构成“超过 10 秒 wall-clock timeout”的证据，也不表明 telemetry 不一致。此前将其描述为 `10000 ms` 不准确，但本次未改变配置或代码。

此项调查只解释既有单案例记录，不产生任何七案例 Baseline 执行结果。

## 6. Aggregate Metrics and Quality Conclusion

| Metric | Baseline value |
|---|---|
| Capability precision | `null` |
| Capability recall | `null` |
| Capability F1 | `null` |
| Expectation accuracy | `null` |
| Evidence integrity | `null` |
| Contract failure count | `null` |
| Provider failure count | `null` |

没有真实七案例执行，因此不计算、不推断、不填零，也不从历史运行复制聚合指标。当前证据只能证明预检发现了一个确定性的调用策略冲突，**不能**用于判断 Semantic Quality、系统性模型失败模式或统计代表性。

此前 `case_001` Single Case Gate 的 Contract PASS 和 Semantic Quality FAIL 仍是独立历史结果，不是本 Baseline 的部分执行结果，未纳入本报告指标。

## 7. Resolution Options

1. **授权现有冻结流水线按分区调用**：每分区一次真实 Provider 调用、零 retry，完整成功路径共九次，其中 `case_005` 三次；其余执行和评估行为保持不变。
2. **坚持每 Case 恰好一次调用**：必须另行授权修改 Dataset 或执行行为，并以新的 Baseline SHA、Dataset/实现完整性审查和预检重新建立实验条件。这超出当前冻结评估阶段。

在两个互斥条件得到解决且真实七案例 Baseline 完成前，**不应开始 Phase 2F**。

## 8. Preserved Artifacts

目录：

`runs/quality/provider_7case_baseline_preflight_20261201T084243Z/`

| File | Content |
|---|---|
| `baseline_blocked_report.md` | 本阻塞报告 |
| `preflight.json` | 调用策略核验、逐 Case 分区、零执行状态、timeout 调查、Gate 状态和解决选项 |
| `schema_integrity.json` | commit、工作区、冻结契约、Registry 和实现文件完整性记录 |

未创建 Quality Run 目录，未生成 Baseline raw response、Analyzer Output、Evaluation 或聚合报告。已有历史 artifact 未复用、未覆盖、未修改。

## 9. Final Verdict

BLOCKED

阻断原因仅为：冻结的 `case_005` 三分区行为要求三次 Provider 调用，完整七案例成功路径要求九次调用，与每 Case 恰好一次、总计七次的策略直接冲突。真实 Baseline 未开始，所有 Case 均为 `NOT_EXECUTED`，Provider attempts/calls/retries 均为零，Semantic Quality 与 Phase 2F 均未获得新的执行结论。
