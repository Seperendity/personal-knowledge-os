# Evaluation and Review

自动科研系统的关键不是能生成多少内容，而是能否识别低质量内容并阻止它进入稳定知识。

## Evaluation Targets

### Idea

检查：

- 问题是否清楚。
- 假设是否可证伪。
- 是否有相似工作。
- 是否足够重要。
- 是否能用可行实验验证。

### Literature Grounding

检查：

- 是否找到关键相关工作。
- 是否误读来源。
- 是否夸大差异。
- 是否遗漏反例。

### Experiment Plan

检查：

- 数据和指标是否对应问题。
- baseline 是否合理。
- control 和 ablation 是否足够。
- 失败结果是否仍有解释价值。

### Implementation

未来代码阶段检查：

- 代码是否实现了声称的方法。
- 是否有运行错误。
- 是否有数据泄漏。
- 是否可复现。
- 是否保存了必要日志。

### Figures

检查：

- 坐标轴、图例、单位和标题是否清楚。
- 图表是否支持正文结论。
- 是否存在误导性可视化。
- caption 是否准确描述结果。

### Manuscript / Report

检查：

- 贡献是否清楚。
- 证据是否支持结论。
- 引用是否准确。
- 局限是否充分说明。
- 是否符合公开边界。

## Review Structure

参考 The AI Scientist 的 automated reviewer 和 Google co-scientist 的 meta-review 思路：

- 至少生成多个独立 review。
- 每个 review 输出 strengths、weaknesses、questions、limitations、ethics concerns。
- Meta-review 汇总共识和冲突。
- 人类最终决定是否采纳。

## Scores

可以使用 1-10 分，但分数只作辅助。必须同时保存文字理由。

建议维度：

- soundness
- novelty
- feasibility
- evidence strength
- presentation
- public-safety risk

## Acceptance Rule

任何自动 review 都不能直接把内容提升为稳定结论。稳定结论必须满足：

- 有来源或实验记录。
- 有反例或失败模式。
- 有 human gate。
- 已经更新相关地图。
