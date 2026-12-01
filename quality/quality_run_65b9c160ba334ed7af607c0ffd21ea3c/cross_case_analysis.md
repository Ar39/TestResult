# Cross-case Error Analysis — Phase 2E 7-case Baseline

> Run: `quality_run_65b9c160ba334ed7af607c0ffd21ea3c`
> Dataset fingerprint: `d2d3787ed36066e990ba996053ed2732414767733509b40bff2c63258ee993a7`
> Ground Truth: `PENDING_HUMAN_REVIEW`
> 所有语义观察均为 provisional，不是统计推断或 release 结论。

## 1. Analysis units and denominators

本次结果至少有六个不同分母，必须分别解释：

| Unit | Result | Meaning |
|---|---:|---|
| Terminal logical Cases | 7 / 7 | Runner 完成所有 Case，成功或失败均有终态 |
| Analyzer-contract-successful Cases | 4 / 7 | 有 committed、contract-valid Output 和 Clues |
| Prepared production partitions | 9 | Context Builder 的 frozen 输出 |
| Attempted partitions | 7 / 9 | 实际进入 Provider 的分区 |
| Strict-valid attempted responses | 4 / 7 | HTTP 与 JSON 成功之后的独立 Contract 判定 |
| Strict-valid prepared partitions | 4 / 9 | 将两个未执行分区保留在完整覆盖分母中 |

HTTP transport success 是 7/7 attempted calls，不是 7/9 prepared partitions，更不是 7/7 Case Semantic Quality 成功。JSON parse success 也是 7/7 attempted responses；Strict Contract success 只有 4/7。

## 2. Capability-specific Contract failures

### 2.1 Exact failure inventory

| Case | Capability | Field | Actual value | Registry constraint | Issues |
|---|---|---|---|---|---:|
| case_003 | `ACCESS.OBJECT_AUTHORIZATION` | Evidence Source | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST, SESSION_CONTEXT` | 1 |
| case_003 | `INPUT.STRUCTURED_PARSER` | Evidence Source | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_003 | `API.PROPERTY_AUTHORIZATION` | Evidence Source | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_005 | `ACCESS.OBJECT_AUTHORIZATION` | Evidence Source, two refs | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST, SESSION_CONTEXT` | 2 |
| case_005 | `API.SENSITIVE_EXPOSURE` | Evidence Source | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_005 | `API.PROPERTY_AUTHORIZATION` | Evidence Source | `REQUEST_RESPONSE` | `REQUEST, RESPONSE, RELATED_REQUEST` | 1 |
| case_006 | `BUSINESS.STATE_TRANSITION` | Activation Scope | `REQUEST` | `ENDPOINT, FLOW` | 1 |
| **Total** |  |  |  |  | **8 = 7 Source + 1 Scope** |

这些响应都不是 malformed JSON。失败发生在 production Strict Validator 的 Capability-specific Registry 约束层，且原始 raw 和 parsed content 均已保留。三个 Case 没有 committed valid Output，因此 Evaluator 生成 `CONTRACT_VALIDATION_FAILURE` 并将其排除在模型语义指标之外。

### 2.2 Recurrence pattern

`REQUEST_RESPONSE` 出现在 case_003 和 case_005 的多个 Capability 上，说明模型倾向把“同时观察到请求与响应”直接编码为组合 Source，而没有始终遵守每个 Capability 的 allowlist。该 Source 在全局 enum 中存在并不代表它对每个 Capability 都合法。

case_006 则将一个业务状态转移绑定到单一 REQUEST，而 Registry 要求更高层的 ENDPOINT 或 FLOW Scope。这是 Scope 语义和 Target 绑定问题，不是 Evidence Ref namespace 问题。

### 2.3 case_005 fail-fast consequence

`case_005` 准备了：

1. p1 — `case_005_t001`，2022 chars；
2. p2 — `case_005_t003`，1981 chars；
3. p3 — `case_005_t002`，2428 chars。

p1 的 4 个 Strict issue 终止了 Analyzer Case。p2/p3 的 logical request 可以从 saved Context 确定性重建，但从未发送。由此产生两个重要限制：

- 不能评价 `case_005` 后两个流量记录的模型行为；
- 不能评价三分区完整执行后的 `merge_analysis_partitions` 行为。

 fail-fast 本身保持了 fail-closed 和零 retry，不应通过伪造后两个响应或把缺失输出当作全 inactive 来“补齐”指标。

## 3. Presence and over-activation

### 3.1 Aggregate observations

仅 case_001、002、004、007 进入模型指标：

- TP / FP / FN / TN = **5 / 9 / 0 / 50**；
- micro Precision = **0.35714285714285715**；
- micro Recall = **1.0**；
- micro F1 = **0.5263157894736842**；
- unexpected activation failure records = **10**。

9 个 Presence FP cells 是 Case × Capability 单元；10 个 `SEMANTIC_FALSE_POSITIVE` 是具体 unexpected activation failure records。同一 Case/Capability 可有多个实例，因此二者不相等。

| Capability | Presence TP | FP | FN | 观察 |
|---|---:|---:|---:|---|
| `ACCESS.OBJECT_AUTHORIZATION` | 2 | 1 | 0 | 有正确对象边界识别，也出现额外激活 |
| `API.PROPERTY_AUTHORIZATION` | 0 | 2 | 0 | 两个 evaluated Cases 中出现额外属性授权语义 |
| `API.SENSITIVE_EXPOSURE` | 0 | 3 | 0 | 当前最明显的 FP 类别之一 |
| `AUTH.UNAUTHENTICATED_ACCESS` | 0 | 2 | 0 | 包括 health-check trap 上的 forbidden activations |
| `BUSINESS.STATE_TRANSITION` | 1 | 0 | 0 | case_004 Presence 正确，但 Evidence 并未完全支持 Ground Truth |
| `BUSINESS.VALUE_INTEGRITY` | 1 | 1 | 0 | 正确识别 checkout 客户端值，也从 response-only 值过度推断 |
| `INPUT.QUERY_INTERPRETATION` | 1 | 0 | 0 | case_007 保留预期激活 |

0 FN 只描述这 4 个 evaluated Cases 和当前未审定 Ground Truth。case_003、005、006 无有效输出，不能据此声称整个七案例 Dataset 没有漏报。

### 3.2 Case contrasts

- **case_001：** 正确激活 Object Authorization，但额外激活 Property Authorization、Sensitive Exposure 和 Value Integrity。Value Integrity 的输入主要是 response 中的业务值，与 case_004 的客户端提交值不同，提示模型可能把“存在业务值”与“客户端可篡改值边界”混同。
- **case_002：** 在 health-check trap 上产生 Sensitive Exposure 和 Unauthenticated Access，均被 Ground Truth 明确禁止。该 Case 没有预期正例，因此 Presence Recall/F1 为 null，而不是 0。
- **case_004：** 正确保留 Object Authorization、Value Integrity 和 State Transition 等预期语义，同时增加 Property Authorization 和两个 Unauthenticated Access 实例。7 个实际非 inactive activations 对应 4 个预期实例，说明 Presence 成功不代表 expectation/evidence 完整正确。
- **case_007：** 保留 Query Interpretation，但增加 Object Authorization 和 Sensitive Exposure。说明正确正例与额外正例可以同时存在。

## 4. Expectation and Slot fidelity

6 个 Ground Truth expectations 中，完全正确数为 **0**。这不等于所有 Activation 都错误，而是完整 expectation 还包含 Scope、Target、confidence、required evidence 和精确 Slot fields。

case_001 的唯一 `SEMANTIC_MISCLASSIFICATION` 来自精确 Slot 表达：

- expected `object_context.references` 包含独立元素 `"1001"`；
- actual 为 `["order_id=1001"]`；
- `object_context.type="order"` 和 `operation_context.access_mode="READ"` 正确。

因此该 Activation 的 Presence 是 TP，但 expectation 不是 fully correct。后续不应仅通过字符串包含或宽松归一化把这种差异隐藏掉，应先由人工确认 Ground Truth 所需的引用表达。

case_004 的 Presence 和多个 Capability 选择提供正面信号，但 0/4 expectations fully correct 表明 Evidence Role/Source 绑定仍是主要阻碍。

## 5. Evidence semantics

### 5.1 Valid references are not sufficient evidence

Aggregate Evidence metrics：

| Metric | Value |
|---|---:|
| Activation count | 16 |
| Evidence units | 18 |
| Supported units | 2 |
| Evidence integrity | 0.1111111111111111 |
| Fully supported activations | 0 / 16 |
| Invalid references | 0 |
| Wrong-scope evidence | 0 |
| Missing required evidence units | 9 |
| Unbound evidence | 25 |
| Additional evidence | 20 |

`invalid_reference_count=0` 和 `wrong_scope_evidence_count=0` 说明 Contract-successful Output 中的 refs 通常指向真实、允许范围内的输入。但 Evaluator 要求的是 Ground Truth evidence triples：`(ref, source, canonical role)`。Free-text role 与 canonical role 不一致时，即使 ref 本身有效，也不能支持对应语义单元。

### 5.2 Recurring role mismatches

- case_001 使用 `object access request` / `object data returned`，而 Ground Truth 要求 `object_reference` / `ownership_context`。
- case_004 使用 `object reference in path`、`object ownership data`、`business value fields` 等描述性文本，而 Ground Truth 使用 canonical roles。
- case_007 的 query 输入和检索结果描述没有精确匹配 `query_input` / `retrieval_result`  triples。

这提示两个需要分开的调查方向：模型是否应被明确引导到 canonical role vocabulary，以及 Ground Truth/Evaluator 是否应接受经人工审核的同义表达。未经审查直接添加字符串归一化可能提高分数却削弱评价含义。

### 5.3 RELATED_REQUEST and flow evidence

case_004 的 State Transition Ground Truth 要求：

- `request:case_004_t002 + RELATED_REQUEST + state_transition`；
- `response:case_004_t003 + RESPONSE + state_observation`。

实际将前一请求标为 `REQUEST`，并使用 `checkout submit step` 等 free-text role。由于 `case_004` 显式提供 `flow_checkout`，`RELATED_REQUEST` 具有实际 flow 语义，不能简单视作与 `REQUEST` 可互换的字符串。

## 6. Human Review and Unmapped Clues

Review queue 共 14 个条目，其中 **10 HUMAN_REVIEW + 4 NOT_VERIFIABLE**；不能把 14 全部称为 Human Review。

| Case | HUMAN_REVIEW | NOT_VERIFIABLE |
|---|---:|---:|
| case_001 | 3 | 1 |
| case_002 | 2 | 1 |
| case_003 | 0 | 0 |
| case_004 | 2 | 1 |
| case_005 | 0 | 0 |
| case_006 | 0 | 0 |
| case_007 | 3 | 1 |
| **Total** | **10** | **4** |

case_001 和 case_007 的 unexpected Unmapped Clues 仍需人工判断。它们不能自动算作正确新发现，也不能仅因不在 Ground Truth 中便自动丢弃。三个 Contract-failed Case 没有 committed clue artifact，parsed raw 中的 clue-like content 不进入正式语义评价。

## 7. What this run does and does not establish

### Established

- 在 frozen commit、Dataset、Prompt、Schema、Registry、Provider configuration 和零 retry 政策下，完成了一次真实七案例 Quality Run。
- 7 个 attempted Provider calls 均为 HTTP 200，raw response、response ID、latency 和 usage 可追溯。
- 所有 attempted raw responses 都是可解析 JSON；4 个通过完整 Strict Contract，3 个因明确 Registry 约束失败。
- 独立离线 revalidation 可精确重现执行结果，offline evaluate/report 字节确定。
- 现有 Evaluator 能区分工程失败与模型语义失败，并避免把无有效输出的 Case 当成全 inactive。

### Not established

- 不是 9/9 partitions 的完整执行，不是 `case_005` 跨分区 merge 验证。
- 不是 Semantic Quality PASS、Human Quality PASS、release Gate 或校准结论。
- 不证明模型在其他 Provider、Model、Prompt、Dataset 或真实流量上的表现。
- 不对 3 个 excluded Cases 的 FP/FN、Evidence 或 Slot 质量作推断。
- 不具统计代表性，不进入 Planner 集成验证。

## 8. Recommended Phase 2F order

1. **Contract adherence first：** 针对 per-Capability allowed Source/Scope 检查 Prompt 和动态 Strict Provider Schema 的约束表达，添加 focused tests，保持 Validator fail-closed，不自动修复模型值。
2. **Complete evaluability second：** 后续另行授权的同 frozen baseline 应先确认 7/7 Cases Strict-valid、9/9 partitions attempted，再进行可比较的语义分析。
3. **Evidence semantics third：** 人工审定 canonical roles、`RELATED_REQUEST` 和可接受表达，避免仅靠归一化抬高指标。
4. **Over-activation fourth：** 在完整可评估后针对 Sensitive Exposure、Unauthenticated Access、Property Authorization 和 response-only Value Integrity 做校准。
5. **Human review throughout：** 审查 Ground Truth、10 个 Human Review、4 个 Not Verifiable 和 unexpected Clues 后，才可讨论质量通过或更广泛推广。

以上是建议，不代表 Phase 2F 已启动。
