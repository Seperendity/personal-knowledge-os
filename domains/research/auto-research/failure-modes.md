# Failure Modes

这个文件记录自动科研和 agent 维护知识库的常见失败模式。

## Idea Failures

- 想法听起来新，但其实只是已有工作的改写。
- 问题太大，无法设计可证伪实验。
- 假设缺少机制，只是相关性猜测。
- 趣味性高但科研价值低。

## Literature Failures

- 漏掉关键论文。
- 误读论文贡献。
- 引用不存在或引用不支持当前说法。
- 只找支持材料，不找反例。

## Experiment Failures

- 实验没有真正测试假设。
- baseline 太弱。
- 指标选择错误。
- 数据泄漏。
- 结果不可复现。
- 消融不足，无法判断哪个组件有效。

## Implementation Failures

- 代码运行了，但实现的不是方法描述。
- Debug patch 改变了实验含义。
- 随机种子、环境和依赖未记录。
- 报错被隐藏或被错误解释。

## Figure and Reporting Failures

- 图表坐标、图例或单位不清楚。
- 图表和正文结论不一致。
- 只展示成功案例。
- 把边际结果写成强结论。

## Review Failures

- Reviewer 过度宽容。
- 多个 reviewer 共享同一盲点。
- Meta-review 抹平重要分歧。
- 分数被当成真理，文字理由被忽略。

## Knowledge Base Failures

- 把对话摘要当成稳定知识。
- 忘记更新 `index.md`。
- 只增加页面，不维护关系。
- 没有记录来源。
- 未区分事实、解释、假设和判断。

## Public Boundary Failures

- 提交原始 PDF 或私人聊天。
- 把未公开研究想法写得过细。
- 暴露本地路径、账号或实验数据。
- 将未审核模型输出公开发布。
