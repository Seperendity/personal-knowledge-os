# Knowledge Map

这个文件是全局入口。它帮助下一次讨论快速定位：当前主题是什么、知识如何组织、哪些问题值得继续追问、下一步应该更新哪里。

## Global Thesis

这个仓库的核心目标是构建个人知识体系，而不是保存资料。每天的提问、阅读和讨论都应该尽量沉淀为：

- 概念：这个问题真正涉及哪些概念？
- 机制：变量、行动者、制度或技术之间如何相互作用？
- 证据：哪些事实、论文、数据或案例支持当前理解？
- 反例：什么情况会推翻或削弱当前判断？
- 地图：这个点应该连接到哪些领域、主题和长期问题？
- 下一问：为了理解更深，下一步最值得追问什么？

## Operating Model

入口：`framework/operating-model.md`

核心方法论：

- 知识不是原始材料，而是经过提炼、链接、验证和复盘后的结构。
- 先维护领域地图，再拆分更小的专题、问题或 claim。
- 重要判断必须能追溯来源、证据或用户确认。
- 对话沉淀进入 `sessions/`，稳定知识进入 `domains/`，外部来源进入 `sources/`。
- agent 负责提问、连接、暴露不确定性和提出更新；人负责判断优先级、可信度和取舍。

## Daily Knowledge Loop

```text
user question
  -> answer with concept / mechanism / evidence / counterexample
  -> curated session note if the discussion is durable
  -> source note if external material matters
  -> domain map update
  -> open question or synthesis
```

## Domains

### Economics

入口：`domains/economics/map.md`

核心目标：建立经济分析框架，而不是保存新闻摘要。

当前主线：

- 宏观周期。
- 利率、通胀和政策传导。
- 债务周期。
- 产业结构与生产率。
- AI 对科研生产率、组织形态和经济增长叙事的影响。

### History

入口：`domains/history/map.md`

核心目标：建立历史理解框架，而不是背事件清单。

当前主线：

- 时间线与分期。
- 因果链与结构约束。
- 制度、技术、地理、思想和人物选择。
- 史料质量、解释冲突和反事实问题。

### Research

入口：`domains/research/map.md`

核心目标：提高论文阅读、科研判断、实验设计、论文写作和 agent-assisted research 的质量。

当前主线：

- 论文阅读和文献脉络。
- 科研验证和失败模式。
- 实验设计和方法论。
- 自动科研作为第一个 worked example。
- fMRI / 脑科学方法论。

### Auto-Research Worked Example

入口：`domains/research/auto-research/overview.md`

自动科研不是本仓库的总主题，而是第一个复杂主题示例。它用于练习如何把论文、系统博客、课程材料和自己的判断整理成知识脉络。

核心文档：

- `domains/research/auto-research/literature-map.md`: 论文和系统脉络。
- `domains/research/auto-research/synthesis.md`: 当前综合判断、失败模式和可追问问题。
- `sources/papers/`, `sources/courses/`, `sources/articles/`: 来源提炼。

## Core Questions

- 如何把每天的对话转化为稳定认知地图，而不是新的聊天记录？
- 一个领域的入门问题，如何被拆成概念、机制、证据、反例和下一问？
- 什么时候应该只保存 session note，什么时候应该更新 domain map？
- 哪些经济判断、历史解释或科研结论是可证伪的？
- AI agent 如何帮助学习，但不替代人的判断和责任？

## Near-Term Work

- 用 `sessions/` 记录每日讨论的精炼沉淀。
- 扩展经济和历史地图，让它们可以承接日常提问。
- 继续把 auto-research 从代码架构主题收敛为论文脉络和知识体系示例。
- 建立从论文文件夹到 source note、domain map 和 synthesis 的固定流程。
