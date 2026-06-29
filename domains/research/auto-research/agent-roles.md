# Agent Roles

自动科研不应由单个万能 agent 完成。更好的结构是 supervisor 协调多个专门角色，并在关键节点交给人类判断。

## Roles

### Supervisor

负责整体流程、预算、阶段推进和冲突处理。

不直接做最终科学判断，只组织证据。

### Generation Agent

生成候选问题、假设和研究方向。

输出必须结构化：问题、假设、动机、预期证据、潜在失败模式。

### Reflection Agent

批判候选想法。

重点检查：是否肤浅、是否不可证伪、是否缺少机制、是否有明显反例。

### Ranking Agent

对候选想法排序。

排序标准：

- 重要性。
- 新颖性。
- 可行性。
- 可验证性。
- 与用户长期目标的关系。

### Evolution Agent

改进候选想法。

动作：

- 合并两个相关想法。
- 缩小过大的问题。
- 增加实验对照。
- 将模糊假设变成可证伪假设。

### Literature / Proximity Agent

负责文献 grounding。

输出：

- 相似工作。
- 差异点。
- 可能重复处。
- 仍未解决的空白。

### Experimenter Agent

负责实验设计或未来实验代码实现。

输出：

- 实验计划。
- 数据和指标。
- 对照和消融。
- 预期结果。
- 失败时如何解释。

### Reviewer Agents

多个独立 reviewer 分别检查：

- soundness
- novelty
- implementation risk
- presentation
- ethics and public boundary

### Meta-Reviewer

整合多个 reviewer 的意见，形成最终 review。

职责不是“投票”，而是识别共识、冲突和需要人类判断的问题。

### Human Scientist

最终决策者。

必须确认：

- 什么问题值得做。
- 哪些结论可以写入稳定知识。
- 什么内容可以公开。
- 是否运行实验、提交论文或发布输出。

## Role Design Rule

每个 agent 都应有清楚的输入、输出和失败模式。不要用角色名掩盖不清楚的责任边界。
