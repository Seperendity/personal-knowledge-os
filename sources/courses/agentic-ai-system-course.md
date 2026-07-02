# Source Note: Agentic AI System Course

Type: course / engineering reference
Status: active
Domain: knowledge systems / agent collaboration / auto-research
URL: https://github.com/bryanyzhu/agentic-ai-system-course

## Core Contribution

该课程适合作为 agent 系统工程化和 AI 伴学协议的参考。它的价值不在于某个单独 prompt，而在于提醒我们：长期可用的 agent 需要 memory writing、curation、state、human-in-the-loop、observability 和 evaluation。

对本仓库最重要的是它的交互设计：课程不是让 AI 机械总结材料，而是让 AI partner 帮学习者解释 why、追问盲点、按项目上下文应用概念，并把学习过程转化为可维护的产物。

## Mechanisms To Extract

- Lead with intent: 先理解学习者要构建或理解什么，再推荐路径。
- Socratic questioning: 用追问暴露概念混淆、证据缺口和下一步问题。
- Depth matching: 简单问题简短回答，复杂问题搭框架后展开。
- Memory writing and curation: 不是所有对话都值得写入长期知识库。
- State and persistence: 长期项目需要保留决策、上下文和未解决问题。
- Human-in-the-loop: 高影响判断需要用户确认。
- Observability: 记录更新理由、来源和失败模式。
- Evaluation: 用可检查标准替代“感觉不错”。

## Adaptation For This Repository

可借鉴：

- AI partner 的角色定义。
- 追问式学习体验。
- 对输出文件边界的明确规定。
- 把抽象概念翻译回用户项目的习惯。

不应照搬：

- 逐字 Q&A 日志作为默认层。
- `workspace/` 作为核心目录。
- 围绕 agent 工程课程组织全部内容。

本仓库的对应设计是：`sessions/` 保存精炼沉淀，`sources/` 保存外部来源提炼，`domains/` 保存稳定知识地图。

## Limits

- 工程框架本身不保证知识质量。
- 如果没有明确领域地图，agent 只会更快地产生碎片。
- 过早引入复杂目录和自动化会增加维护成本。
- 伴学式 prompt 需要根据本仓库目标改写，不能直接复制课程语境。

## Links

- `AGENTS.md`
- `framework/operating-model.md`
- `domains/research/auto-research/literature-map.md`
- `domains/research/auto-research/synthesis.md`
