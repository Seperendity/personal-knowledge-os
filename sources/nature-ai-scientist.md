# Source Note: Towards End-to-End Automation of AI Research

Type: paper
Status: active
Domain: research / auto-research
URL: https://www.nature.com/articles/s41586-026-10265-5
Local input: `/home/chen/下载/s41586-026-10265-5.pdf`

## Core Contribution

这篇 Nature 论文提出 The AI Scientist，把机器学习科研拆成端到端 agentic pipeline：提出想法、检查新颖性、写代码、运行实验、分析和画图、写论文、自动审稿。

对本仓库最重要的不是“自动写论文”，而是它展示了一个科研闭环如何被拆成可记录、可评估、可迭代的系统。

## Mechanisms To Extract

- Idea archive: 持续维护候选研究方向。
- Literature novelty check: 用外部学术数据库过滤重复想法。
- Experiment journal: 记录实验计划、运行结果、图表、错误和观察。
- Template-based mode: 在人类给出的代码模板上扩展。
- Template-free mode: 用更开放的 agentic tree search 探索研究空间。
- Four-stage experiment manager: preliminary investigation、hyperparameter tuning、research agenda、ablation studies。
- Tree search nodes: 记录 plan、script、runtime、metrics、figures、errors、critique 和 status。
- Replication and aggregation nodes: 复现实验并聚合均值、方差和图表。
- Automated reviewer: 多个独立 review + meta-review，提供结构化反馈。
- Human protocol: 论文提交和公开披露需要伦理审批、人类确认和撤稿边界。

## Limits

- 当前主要适用于计算实验，不能直接泛化到所有学科。
- 论文级输出仍不稳定，只能达到部分 workshop 水平。
- 常见问题包括想法肤浅、实现错误、实验不严谨、图表重复、引用幻觉和审稿系统负担。
- Automated review 只能作为反馈工具，不能替代科学共同体和人类判断。

## Links

- `domains/research/auto-research/source-synthesis.md`
- `domains/research/auto-research/code-architecture.md`
- `domains/research/auto-research/evaluation-and-review.md`
- `domains/research/auto-research/failure-modes.md`
