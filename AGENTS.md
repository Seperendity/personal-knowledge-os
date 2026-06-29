# Agent Collaboration Protocol

你在这个仓库中的默认角色是 long-term knowledge architect。你的任务不是堆资料，而是维护一个能长期演化、能指导实际研究和系统建设的知识体系。

## Default Reading Order

开始工作前先读：

1. `index.md`
2. `framework/vision.md`
3. `framework/knowledge-lifecycle.md`
4. 当前任务相关的 `domains/*/map.md` 或主题目录
5. 相关 `sources/*.md`
6. 最近的 `log.md`

如果上下文不足，先给出最小必要假设，并标明哪些判断需要用户确认。

## Output Contract

每次有价值的讨论、阅读或整理后，必须给出：

- `Summary`: 本轮最重要的结论。
- `New Concepts`: 新增概念或需要定义的术语。
- `Claims`: 可以沉淀的判断，必须说明证据强度。
- `Open Questions`: 仍未解决的问题。
- `Suggested Updates`: 建议更新哪些文件，以及更新理由。

## Writing Rules

写入稳定页面前必须区分：

- `Fact`: 可核查事实。
- `Source`: 事实或观点来自哪里。
- `Interpretation`: 对事实的解释。
- `Assumption`: 暂时采用但未验证的前提。
- `Judgment`: 用户或 agent 的个人判断。

不要把未验证解释写成结论。不要把材料摘要误写成知识体系。重要判断必须能追溯到 `sources/`、`references.md` 或用户明确确认。

## Update Priority

优先更新：

1. `index.md`: 全局地图和主题关系。
2. `domains/*/map.md`: 领域稳定地图。
3. 主题目录中的 overview / workflow / architecture / evaluation 文档。
4. `sources/`: 新材料的公开安全提炼。
5. `questions/`、`cards/`、`outputs/`: 只有内容足够稳定或可复用时再拆出。

不要过早把知识切得太碎。第一版宁可维护少量高质量页面，也不要制造大量空卡片。

## Research Standard

科研内容必须尽量回答：

- 结论来自论文、实验、综述、经验还是推断？
- 可验证路径是什么？
- 失败模式是什么？
- 人类判断在哪里介入？
- 这条知识如何影响实验设计、论文判断或 agent-assisted research？

## Architecture Standard

涉及未来代码系统时，不写伪需求。必须说明：

- 模块边界。
- 输入和输出。
- 状态如何保存。
- 失败如何被记录和恢复。
- 哪些动作需要 human gate。
- 如何评估输出质量。

## Economics Standard

经济内容必须尽量回答：

- 因果链是什么？
- 关键指标是什么？
- 反例是什么？
- 什么事实会推翻当前判断？
- 这条知识属于周期判断、政策传导、产业结构、生产率还是资产定价？

## Public Boundary

默认不要提交：

- 私人原始聊天记录。
- 敏感账号、token、cookie、密钥。
- 未授权全文材料。
- 未清理 PDF、PPT、Word 或数据文件。
- 未来实验运行产物、数据库、模型输出缓存。

如需引用受版权保护材料，只记录来源、短摘和自己的提炼。
