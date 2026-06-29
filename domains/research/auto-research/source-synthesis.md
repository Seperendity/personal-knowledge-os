# Auto Research Source Synthesis

这个文件综合四类参考材料，提炼自动科研框架的设计原则。

## 1. Nature: The AI Scientist

核心贡献：把机器学习研究拆成端到端系统流程，而不是单点工具。

可迁移机制：

- Idea archive: 持续维护候选研究方向，而不是一次性头脑风暴。
- Novelty check: 用文献检索排除明显重复想法。
- Experiment journal: 每次实验记录计划、代码意图、指标、图表、错误和观察。
- Experiment tree: 用树搜索探索不同实验分支，而不是线性执行单一路径。
- Stage manager: preliminary investigation、hyperparameter tuning、research agenda、ablation studies 四阶段推进。
- Replication / aggregation: 用不同随机种子复现实验，并聚合均值、方差和图表。
- Plot review: 图表不是附件，而是科学证据的一部分，需要检查坐标、图例、指标和叙述是否一致。
- Automated reviewer: 多个独立 review + meta-review 可以作为初筛和反馈工具。
- Human gate: 论文提交、伦理、公开披露和最终科学判断必须有人类负责。

关键局限：

- 想法可能肤浅或重复。
- 代码实现可能和方法描述不一致。
- 图表和统计可能支持不了结论。
- 引文可能幻觉或误用。
- 自动论文可能污染审稿系统。
- 当前更适合计算实验，不等于适合所有学科。

## 2. Google AI Co-Scientist

核心贡献：把科研 agent 设计成多 agent 协作系统，而不是单个万能助手。

可迁移机制：

- Generation: 产生候选假设。
- Reflection: 批判和修正候选假设。
- Ranking: 根据证据、可行性和重要性排序。
- Evolution: 对高潜力假设做组合、变异和改进。
- Proximity / literature grounding: 对照已有知识，避免重复和脱离现实。
- Meta-review: 汇总多个 agent 的判断，形成更稳健的建议。
- Human scientist: 人类科学家验证、选择和承担责任。

对本仓库的启发：agent 不应只回答问题，还应维护候选假设、反例、排序理由和验证路径。

## 3. Agentic AI System Course

核心贡献：把 agent 从 prompt 技巧推进到工程系统。

可迁移机制：

- Harness: 统一配置、模型调用、工具注册、错误处理和运行入口。
- State and persistence: 保存上下文、任务状态、历史决策和中间产物。
- Delegation: 把复杂任务拆给不同角色，而不是让单 agent 线性完成。
- Human-in-the-loop: 对高风险动作设置人工审批。
- Observability: 保留 trace、日志、评估指标和失败记录。
- Evaluation: 把“看起来不错”转化为可检查的标准。

对本仓库的启发：未来代码必须先有运行骨架和状态设计，再谈复杂智能。

## 4. Karpathy LLM Wiki

核心贡献：把 LLM 知识维护成一个 wiki，而不是每次都从搜索和聊天重新开始。

可迁移机制：

- Raw material 与 distilled wiki 分层。
- Index 和 schema 持续维护。
- Agent 可以帮助更新，但必须有清楚的结构和责任边界。
- 知识库应服务未来检索、学习和输出，而不是只保存一次性对话。

对本仓库的启发：自动科研主题也应先形成稳定 map，再把代码、实验和输出挂接到 map 上。

## Synthesis

最佳框架不是“自动生成论文”，而是“可验证的科研闭环”：

1. 维护问题和假设空间。
2. 用文献和已有知识过滤重复想法。
3. 设计可运行、可记录、可复现实验。
4. 用图表、统计、消融和复现检验证据。
5. 用 reviewer 和 meta-review 找缺陷。
6. 由人类决定是否采纳、发布或继续。

因此，本仓库的自动科研框架应优先设计状态、日志、评估和人类介入点，而不是急于写一个端到端自动论文生成器。
