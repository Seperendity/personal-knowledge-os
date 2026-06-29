# Source Note: Karpathy LLM Wiki

Type: wiki / gist
Status: active
Domain: knowledge systems
URL: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

## Core Contribution

Karpathy LLM Wiki 的启发是：LLM 时代的知识库应当是一个被持续维护的 wiki，而不是临时搜索结果或聊天记录。Raw material、distilled wiki、index 和 schema 应分层维护。

## Mechanisms To Extract

- Raw material 和 distilled knowledge 分离。
- Index 是知识库入口，需要持续更新。
- Schema 帮助 agent 以稳定方式写入和检索。
- Agent 可以维护 wiki，但需要明确更新协议和边界。
- 知识库的价值在于减少未来从零开始的成本。

## Limits

- Wiki 容易变成摘要堆，需要定期复盘和结构更新。
- 如果没有来源追踪，agent 维护可能引入幻觉。
- 如果没有公开边界，个人材料可能被误提交。

## Links

- `framework/vision.md`
- `framework/knowledge-lifecycle.md`
- `framework/maintenance-protocol.md`
