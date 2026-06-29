# Personal Knowledge OS

这是一个 public-safe 的个人知识体系脚手架。它的目标不是保存资料，而是把长期阅读、研究和对话沉淀成可复用的判断框架、问题树、系统设计和输出。

第一版以「自动科研」作为样例主题：不直接写运行代码，而是先把知识体系和未来代码系统的顶层框架设计清楚。后续真正写代码时，应按这里的模块边界、状态流、评估机制和人类介入点来填充。

## Design Thesis

知识体系由三层组成：

- `sources/`: 对外部材料的公开安全提炼，保留来源和局限。
- `domains/`: 稳定知识地图，按主题组织概念、问题、系统框架和失败模式。
- `framework/`: 维护这个知识体系的方法论，包括生命周期、协作协议和公开边界。

人和 agent 的分工：

- 人负责判断优先级、确认结论、决定公开边界。
- agent 负责阅读、提炼、链接、复盘、更新地图。
- 原始材料不是知识，经过结构化后的概念、论点、反例、验证路径和输出才进入稳定页面。

## Structure

```text
.
├── AGENTS.md
├── CLAUDE.md
├── index.md
├── log.md
├── references.md
├── framework/
├── domains/
├── sources/
├── templates/
├── inbox/
├── cards/
├── questions/
└── outputs/
```

核心入口：

- `index.md`: 全局知识地图。
- `framework/vision.md`: 这个仓库为什么存在。
- `framework/knowledge-lifecycle.md`: 新材料如何变成稳定知识。
- `domains/research/auto-research/overview.md`: 自动科研主题入口。
- `domains/research/auto-research/code-architecture.md`: 未来自动科研代码系统的架构原则。

## Working Loop

1. 新材料先进 `inbox/` 或直接交给 agent。
2. agent 先读 `AGENTS.md`、`index.md`、相关 `domains/*/map.md` 和 `sources/`。
3. 对材料做 source note，再提炼到 domain map 或主题页面。
4. 每次重要讨论结束后输出 `Summary / New Concepts / Claims / Open Questions / Suggested Updates`。
5. 结构性更新写入 `log.md`。

## Public Boundary

这个仓库按可公开分享标准维护。不要提交私人聊天原文、账号信息、密钥、未清理原始材料、未授权全文 PDF 或实验运行产物。
