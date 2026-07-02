# Sessions

`sessions/` 保存每天对话后的精炼知识沉淀。它不是原始聊天记录目录。

## When To Create A Session Note

创建 session note 的条件：

- 一轮对话改变了某个领域地图。
- 用户提出了一个值得长期追踪的问题。
- 讨论产生了新的概念、机制、claim、反例或 source-to-map 连接。
- 还不确定是否应该直接写入 `domains/`，但值得保留为下一轮上下文。

不需要创建 session note 的情况：

- 纯流程性指令。
- 没有新知识增量的确认或寒暄。
- 私密原始聊天、账号信息、未清理材料或长篇受版权保护内容。

## Naming

```text
YYYY-MM-DD-short-topic.md
```

示例：

```text
2026-07-02-knowledge-system-recentering.md
```

## Promotion Rule

session note 是暂存层。稳定内容最终应该被提升到：

- `domains/*/map.md` 或专题页；
- `sources/` 中的来源笔记；
- `templates/` 中的复用结构；
- `index.md` 中的全局连接。

如果一个 session note 长期没有被引用或提升，说明它可能只是过程记录，不应该继续扩大。
