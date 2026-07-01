# Log

## 2026-06-30

- 精简 v2 框架：将 `framework/` 收敛为 `operating-model.md`。
- 将自动科研主题从 7 个拆分文档收敛为 `overview.md`、`architecture.md`、`quality-control.md`。
- 删除重复的 source synthesis、workflow、agent roles、evaluation、failure modes、safety 分散入口，保留 source notes 作为来源层。
- 删除空占位目录 `inbox/`、`cards/`、`questions/`、`outputs/`，保留最小公开结构。

## 2026-06-30

- 升级为 Personal Knowledge OS v2 框架。
- 从简版 `wiki/` 结构迁移到 `framework/`、`domains/`、`sources/` 三层结构。
- 将自动科研设为第一版核心样例，补齐 source synthesis、code architecture、agent roles、workflows、evaluation、failure modes、safety 文档。
- `.gitignore` 扩展为 public-safe 版本，默认排除密钥、私人原始输入、未审核大文件、未来运行产物和缓存。

## 2026-06-29

- 初始化 Personal Knowledge OS v1。
- 采用精简结构：`index.md`、`wiki/`、`cards/`、`questions/`、`outputs/`、`templates/`、`references.md`。
- 初始领域：科研、经济、自动科研。
- 设定 agent 协作协议：每次重要讨论后输出 Summary / New Concepts / Claims / Open Questions / Suggested Updates。
- 公共边界：不提交私人聊天原文、敏感信息、未清理原始材料或未授权全文 PDF。
