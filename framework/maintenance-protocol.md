# Maintenance Protocol

这个文件规定 agent 如何维护仓库。

## Default Workflow

1. 先读 `AGENTS.md`、`index.md` 和相关 domain map。
2. 如果任务涉及新材料，先写或更新 `sources/*.md`。
3. 再更新领域页或主题页。
4. 如果改变了全局结构，更新 `index.md` 和 `log.md`。
5. 最后输出 Summary / New Concepts / Claims / Open Questions / Suggested Updates。

## Update Levels

### Minor update

修正措辞、补充链接、记录小问题。通常只改一个页面，不需要更新 `log.md`。

### Structural update

新增主题、调整目录、改变框架、引入重要来源。必须更新 `index.md` 和 `log.md`。

### Source update

新增外部材料。必须先进入 `sources/`，再判断是否影响 `domains/`。

### Output update

形成文章、报告、讲稿或综述。放入 `outputs/`，并从相关领域页链接过去。

## Review Discipline

Agent 写入稳定页面前必须检查：

- 是否把事实、解释、假设和判断混在一起。
- 是否能追溯来源。
- 是否遗漏反例或失败模式。
- 是否提交了不该公开的原始材料。
- 是否更新了入口地图。

## Naming

- 文件名使用 kebab-case。
- 主题目录优先使用 `overview.md`、`workflows.md`、`failure-modes.md` 等稳定名称。
- 不为一次性想法创建目录。
