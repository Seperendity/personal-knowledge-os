# Auto Research Code Architecture

第一版不实现代码。本文件定义未来代码 scaffold 的模块边界和设计原则，后续实现时应以此为顶层设计。

## Architecture Goal

构建一个 research agent system，而不是聊天机器人。系统必须能保存状态、追踪来源、运行或描述实验、评估输出、记录失败，并在关键节点要求人类确认。

## Proposed Modules

### Harness

统一运行入口。

职责：

- 加载配置。
- 注册模型和工具。
- 管理运行目录。
- 记录 trace 和日志。
- 提供 dry-run / execute 两种模式。
- 执行 public-safety 和 human-gate 检查。

### Research Orchestrator

科研流程协调器。

职责：

- 接收研究问题。
- 调度不同 agent。
- 维护阶段状态。
- 控制预算、时间和停止条件。
- 把结果写回 artifact store 和 knowledge layer。

### Idea Archive

候选想法库。

每个 idea 至少记录：

- title
- research question
- hypothesis
- motivation
- expected evidence
- novelty notes
- feasibility
- failure modes
- status
- links to sources

### Literature / Proximity

文献和相似性检查模块。

职责：

- 检索相关工作。
- 记录相似论文。
- 说明当前想法与已有工作的差异。
- 标记可能重复、过宽或证据不足的想法。

### Experiment Planner

实验计划模块。

职责：

- 把 hypothesis 转成可执行实验计划。
- 明确数据、指标、对照、消融和复现实验。
- 标记哪些步骤只是设计，哪些可以真正运行。

### Execution Sandbox

未来运行实验的隔离环境。

职责：

- 只在明确 execute 模式下运行。
- 限制文件写入、网络访问和运行时间。
- 保存 stdout、stderr、metrics 和错误。
- 不覆盖源数据。

### Experiment Tree

实验搜索状态。

参考 The AI Scientist，节点应记录：

- stage
- parent node
- plan
- code intent
- execution status
- metrics
- figures
- errors
- reviewer feedback
- human notes

阶段：

- preliminary investigation
- hyperparameter tuning
- research agenda
- ablation studies
- replication
- aggregation

### Artifact Store

保存中间产物和输出索引。

职责：

- 保存结构化 JSON/JSONL/SQLite 状态。
- 保存图表、报告、review、trace 的路径。
- 区分 public-safe artifact 和 local-only artifact。

### Reviewer System

自动评估模块。

职责：

- 对 idea、实验计划、图表、报告做独立 review。
- 支持多个 reviewer。
- 生成 meta-review。
- 输出弱点、风险、问题和改进建议。

### Human Gate

人工审批模块。

必须审批：

- 发布或提交论文。
- 公开 sensitive judgment。
- 写入长期稳定结论。
- 运行高成本或高风险实验。
- 删除、移动或覆盖重要数据。

### Observability

可观测性模块。

职责：

- 记录 agent 输入输出摘要。
- 记录工具调用、错误、耗时和成本。
- 记录每次判断的来源和置信度。
- 支持复盘失败案例。

## State Flow

```text
question
  -> idea archive
  -> literature/proximity check
  -> experiment plan
  -> experiment tree
  -> metrics/figures/artifacts
  -> reviewer ensemble
  -> meta-review
  -> human gate
  -> domain knowledge update or output
```

## Design Constraints

- 默认不自动运行实验。
- 默认不写入公开结论，除非有来源和 human gate。
- 默认不提交 raw data、PDF、运行产物或密钥。
- 所有模块都必须能解释自己的输入、输出和失败。
