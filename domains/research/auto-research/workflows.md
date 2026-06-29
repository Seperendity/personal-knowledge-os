# Auto Research Workflows

这个文件定义自动科研主题的工作流。第一版是文档流程，未来可以映射到代码模块。

## Workflow 1: Source to Knowledge

用于阅读论文、课程、博客或代码仓库。

1. 建立 source note。
2. 提炼核心机制、局限、失败模式。
3. 判断它影响哪些领域 map。
4. 更新主题 synthesis。
5. 更新 `index.md` 或 `log.md`，如果结构发生变化。

输出：

- `sources/*.md`
- 主题 synthesis 或 map 更新
- open questions

## Workflow 2: Conversation to Framework

用于把重要对话沉淀为知识。

1. 总结本轮讨论目标。
2. 提取新概念、claims、open questions。
3. 区分事实、解释、假设和判断。
4. 判断是否进入稳定页面。
5. 提出下一步更新。

禁止直接提交私人聊天全文。

## Workflow 3: Research Question to Idea Archive

用于生成研究方向。

1. 用户给出主题或问题。
2. Generation agent 生成候选假设。
3. Reflection agent 批判。
4. Literature agent 检查相似工作。
5. Ranking agent 排序。
6. Human scientist 选择是否推进。

输出：

- 候选 idea。
- 被拒绝 idea 的理由。
- 需要补充阅读的来源。

## Workflow 4: Idea to Experiment Plan

用于把 idea 转成实验计划。

1. 明确 hypothesis。
2. 定义数据和指标。
3. 设计 baseline、control、ablation。
4. 定义成功和失败条件。
5. 标记成本、风险和 human gate。

输出：

- 实验计划。
- 验证路径。
- 失败解释。

## Workflow 5: Experiment to Evidence

未来代码系统使用。

1. 在 sandbox 中运行实验。
2. 保存 metrics、figures、logs、errors。
3. 做 plot review。
4. 做 replication 和 aggregation。
5. Reviewer ensemble 检查。
6. Meta-review 总结。
7. Human gate 决定是否写入结论。

输出：

- 实验树节点。
- artifact index。
- review 和 meta-review。
- 领域页面更新建议。

## Workflow 6: Evidence to Output

用于形成报告、文章或论文草稿。

1. 汇总来源和实验证据。
2. 写出 thesis。
3. 列出支持证据和反例。
4. 独立 reviewer 检查。
5. human gate 确认公开边界。
6. 放入 `outputs/`。
