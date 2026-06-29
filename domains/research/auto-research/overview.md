# Auto Research Overview

自动科研是本仓库第一版核心样例。它不是简单记录“AI 能写论文”，而是把科研过程拆成可观察、可记录、可评估、可由人类把关的系统。

## Why It Matters

自动科研同时影响四件事：

- 科研方法论：如何从问题、假设、实验、结果到论文。
- Agent 系统设计：如何编排多个 agent、状态、工具和人工审批。
- 知识库维护：如何把对话和阅读变成长期可用的地图。
- 经济叙事：如果科研成本下降，可能改变生产率和创新扩散。

## Source Anchors

- Nature The AI Scientist：端到端科研闭环、idea archive、novelty check、实验树、自动审稿、失败模式和伦理边界。
- Google AI co-scientist：多 agent 科研协作，强调 hypothesis generation、reflection、ranking、evolution、meta-review 和人类验证。
- Agentic AI System Course：harness、state、delegation、human-in-the-loop、observability 等工程原则。
- Karpathy LLM Wiki：raw material 与 distilled wiki 分层，持续维护 index 和 schema，避免每次检索从零开始。

## Three-Layer Model

### Knowledge Layer

保存研究问题、概念、来源、论点、反例、失败模式和开放问题。

### System Layer

设计未来自动科研 agent/code 系统的模块边界、状态流、权限边界和评估闭环。

### Output Layer

生成综述、研究计划、实验设计、审稿意见、报告和可分享文章。

## Current Files

- `source-synthesis.md`: 四类参考材料的综合提炼。
- `code-architecture.md`: 未来代码系统架构原则。
- `agent-roles.md`: 多 agent 角色设计。
- `workflows.md`: 自动科研流程。
- `evaluation-and-review.md`: 质量评估和审稿机制。
- `failure-modes.md`: 失败模式。
- `safety-and-ethics.md`: 安全和伦理边界。
