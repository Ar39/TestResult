# Phase 2E — 7-case Real Provider Baseline Preflight

> 本次已按授权将调用单位改为生产 Context 分区，但冻结 Baseline 身份中的 Dataset fingerprint 与上一轮 Preflight 的实际记录不一致。根据明确指令，预检立即失败，未创建 Quality Run，未执行任何 Case 或分区，也未发起任何 Provider 网络请求。

## 1. Final Status

**BLOCKED**

| Field | Value |
|---|---|
| Preflight ID | `provider_7case_baseline_preflight_20261201T091349Z` |
| Timestamp (UTC) | `2026-12-01T09:13:49Z` |
| Code SHA | `86ef0d8d32025eea946987c56c0b020ade3101ee` |
| Code SHA check | `PASS` |
| Tracked working tree | clean；`PASS` |
| Invocation policy | 每个生产 Context 分区恰好一次真实 Provider 调用 |
| Expected successful-path calls | 9；仅为冻结分区的预期值 |
| Quality Run ID | 无 |
| Cases executed | `0 / 7` |
| Actual Provider calls | `0` |
| Successful / failed calls | `0 / 0` |
| Retries | `0` |
| Total execution duration | `null`；执行未开始 |

## 2. Exact Blocking Discrepancy

**Code:** `dataset_fingerprint_mismatch`

本次请求指定：

```text
d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7a
```

上一轮 Preflight `runs/quality/provider_7case_baseline_preflight_20261201T084243Z/preflight.json` 记录的实际冻结 Dataset fingerprint 为：

```text
d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7
```

核验结果：

- 指定值长度为 **65** 字符；上一轮实际值长度为 **64** 字符；
- 指定值在末尾多出一个 `a`；
- 两者不完全相等，`match=false`；
- 本报告只描述差异，没有将指定值截断、纠正或替换，也没有重新生成 Dataset 或 fingerprint。

该差异仅说明本次给定的 Baseline 身份未通过核验，**不能据此断言 Dataset 已被修改**。按照指令，必须停止真实执行，由后续授权明确应使用的冻结身份。

## 3. Corrected Invocation Policy

上一轮“每 Case 一次”与 `case_005` 三分区的冲突已由本次明确授权解决：允许每个生产 Context 分区调用一次，成功路径预期共九次，其中 `case_005` 三次。

但是，调用策略授权的变更不能绕过独立的 Dataset fingerprint 检查。本次未重新计算生产分区，以下仅为上一轮只读 Preflight 的冻结预期：

| Case | Expected partitions | Expected calls | Actual partitions | Actual calls | Status |
|---|---:|---:|---:|---:|---|
| `case_001` | 1 | 1 | `null` | 0 | `NOT_EXECUTED` |
| `case_002` | 1 | 1 | `null` | 0 | `NOT_EXECUTED` |
| `case_003` | 1 | 1 | `null` | 0 | `NOT_EXECUTED` |
| `case_004` | 1 | 1 | `null` | 0 | `NOT_EXECUTED` |
| `case_005` | 3 | 3 | `null` | 0 | `NOT_EXECUTED` |
| `case_006` | 1 | 1 | `null` | 0 | `NOT_EXECUTED` |
| `case_007` | 1 | 1 | `null` | 0 | `NOT_EXECUTED` |
| **Total** | **9** | **9** | — | **0** | **0 个 Case 执行** |

上一轮记录的 `case_005` 预期分区依次为 `case_005_t001`、`case_005_t003`、`case_005_t002`。这些不是本次执行产生的分区或响应证据。

## 4. Pre-execution Verification Results

| # | Check | Result |
|---:|---|---|
| 1 | Code SHA matches frozen commit | `PASS` |
| 2 | Tracked working tree is clean | `PASS` |
| 3 | Dataset fingerprint matches frozen dataset | **FAIL** |
| 4 | Exactly 7 cases in expected order | `NOT_EVALUATED` |
| 5 | Dataset validation passes | `NOT_EVALUATED` |
| 6 | Ground Truth remains `PENDING_HUMAN_REVIEW` | `NOT_EVALUATED` |
| 7 | Frozen Schema Integrity Gate passes | `NOT_EVALUATED` |
| 8 | Four frozen contract files unchanged | `NOT_EVALUATED` |
| 9 | Context Builder and partitioning unchanged | `NOT_EVALUATED` |
| 10 | Provider and model configuration correct | `NOT_EVALUATED` |
| 11 | One call per production partition authorized | `PASS` |
| 12 | Expected successful-path count recorded as 9 | `PASS` |
| 13 | Zero-retry execution policy recorded | `PASS` |
| 14 | No previous artifacts reused as execution results | `PASS` |
| 15 | Unique output artifact directory | `PASS` |

在第 3 项强制身份检查失败后，未把后续项目执行为新的 PASS，也未把上一轮历史完整性结果冒充本次结果。Provider 配置构造和网络 I/O 均未发生。

## 5. Gate Results

| Gate | Result | Reason |
|---|---|---|
| A — Real Provider Execution | `NOT_EVALUATED` | 没有 Provider 调用。 |
| B — Response Integrity | `NOT_EVALUATED` | 没有 raw response 或 parsed output。 |
| C — Frozen Contract Integrity | **FAIL** | 必需的数据集 fingerprint 身份核验失败；下游 Schema 文件检查未重新执行。 |
| D — Semantic Contract | `NOT_EVALUATED` | 没有新 Analyzer Output。 |
| E — Artifact Integrity | `NOT_EVALUATED` | 没有 Quality Run artifact 可评估；本目录仅是预检阻塞证据。 |

## 6. Metrics and Analysis

所有语义质量指标均属于 `PROVISIONAL — GROUND TRUTH PENDING HUMAN REVIEW` 范畴，但本次没有执行证据，因此值保持 `null`，而不是零或历史值：

- Presence Precision / Recall / F1：`null`；
- Expectation Accuracy：`null`；
- Evidence Integrity：`null`；
- Strict Schema Validation Pass Rate：`null`；
- Provider Success Rate：`null`；
- Case / Partition Completion Rate：`null`；
- Latency per call / case：`null`；
- Token usage：`null`。

实际 Provider call 和 retry 计数均为零，这是执行计数，不是成功率。没有七案例输出，因此不进行跨案例错误分类，不声称存在新的系统性错误、Case-specific 错误或 Schema 回归，也不复用 Single Case Gate 指标。

## 7. Integrity and Limitations

- 当前 HEAD 与指定 commit 完全一致，tracked working tree clean；未修改生产代码、Prompt、Schema、Registry、Dataset、Ground Truth、评分器、Provider 配置或 retry 行为。
- 上一轮 frozen contract `PASS` 仅作为历史证据引用，本次没有将其重新标记为当前 Gate 结果。
- 未创建 `raw_responses/`、`parsed_outputs/` 或执行指标文件，因为没有任何真实执行内容可保存。
- 未覆盖上一轮 Preflight、Single Case Gate 或既有 Quality Run。
- Ground Truth 历史记录仍为 `PENDING_HUMAN_REVIEW`，本次没有重新验证或改变其状态。
- 既有 timeout 调查仍仅为历史发现：`SEMANTIC_LLM_TIMEOUT=10000.0` 由 HTTPX 按秒解释，而非毫秒；此前约 13.18 秒请求与该配置一致。本次未访问当前 Provider 配置，也未改变 timeout。
- 没有真实执行结果，因此不能给出基于七案例聚合结果的 Phase 2F 技术优先级。

## 8. Preserved Artifacts

唯一目录：

`runs/quality/provider_7case_baseline_preflight_20261201T091349Z/`

| File | Content |
|---|---|
| `baseline_blocked_report.md` | 本报告 |
| `preflight.json` | 精确 fingerprint 差异、15 项预检状态、调用策略、零执行记录及空指标 |
| `schema_integrity.json` | commit/工作区结果、fingerprint 失败及未评估的下游完整性项 |

未创建 Quality Run manifest、execution summary、Provider calls、partition results 或 Quality Report；这些只能在真实执行后生成，不能用空模板冒充实验结果。

## 9. Phase 2F Recommendation

**HOLD**

需要先明确并通过与上一轮实际记录一致的冻结 Dataset 身份，再重新执行完整预检。只有真实七案例 Baseline 完成并生成可审计结果后，才能确定最高影响的系统性问题及 Phase 2F 范围。本次未开始 Phase 2F。

## 10. Final Verdict

BLOCKED

本次按分区调用的授权有效，但 Dataset fingerprint 指定值与上一轮实际冻结记录不匹配。真实 Baseline 未开始，Provider attempts/calls/retries 均为零，没有生成或推断任何七案例 Semantic Quality 结果。
