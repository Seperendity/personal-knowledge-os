# Knowledge Lifecycle

这个文件定义新材料如何从输入变成稳定知识。

## 1. Capture

输入可以来自论文、课程、博客、代码仓库、对话或实验结果。

默认入口：

- 临时材料：`inbox/`
- 外部材料提炼：`sources/`
- 领域框架更新：`domains/`

不要提交原始 PDF、私人对话全文、密钥或未审核数据。

## 2. Source Note

每个重要外部材料先写 source note，而不是直接改领域结论。

Source note 应包含：

- 材料是什么。
- 它解决什么问题。
- 核心机制或观点。
- 可迁移到本仓库的原则。
- 局限和失败模式。
- 应更新哪些领域页面。

模板：`templates/source-note.md`

## 3. Extraction

从 source note 中抽取四类对象：

- Concept: 新概念或需要定义的术语。
- Claim: 可沉淀的判断。
- Question: 长期问题。
- Model: 可复用的因果、流程或系统模型。

第一版不急着拆成大量文件。只有跨页面重复使用时才放入 `cards/`。

## 4. Synthesis

当多个来源指向同一主题时，写 synthesis。

Synthesis 不应只是多篇材料摘要，而应回答：

- 这些来源共同说明了什么？
- 它们冲突在哪里？
- 哪些原则可以迁移到个人知识体系？
- 哪些结论仍需要验证？

自动科研的综合入口：`domains/research/auto-research/source-synthesis.md`

## 5. Architecture

当主题涉及未来系统建设时，必须补 architecture 文档。

Architecture 文档应说明：

- 模块边界。
- 输入输出。
- 状态和日志。
- 失败恢复。
- 人类审批点。
- 评估方式。

自动科研架构入口：`domains/research/auto-research/code-architecture.md`

## 6. Review

重要更新后做 review：

- 本轮新增了什么？
- 哪些判断证据不足？
- 哪些页面需要同步更新？
- 哪些内容可能违反 public-safe 边界？

模板：`templates/research-review.md`
