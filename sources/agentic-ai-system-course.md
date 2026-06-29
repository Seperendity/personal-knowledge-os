# Source Note: Agentic AI System Course

Type: course / engineering reference
Status: active
Domain: agent systems / auto-research
URL: https://github.com/bryanyzhu/agentic-ai-system-course

## Core Contribution

该课程适合作为 agent 系统工程化参考。它的价值不在于某个单独 prompt，而在于提醒我们：长期可用的 agent 需要 harness、state、delegation、human-in-the-loop、observability 和 evaluation。

## Mechanisms To Extract

- Harness: 统一运行入口、配置、工具注册和错误处理。
- State and persistence: 保存任务状态、历史决策和中间产物。
- Delegation: 用角色拆分复杂任务，避免单 agent 线性承担所有责任。
- Human-in-the-loop: 对高风险动作设置人工审批。
- Observability: 记录 trace、日志、失败和成本。
- Evaluation: 用可检查标准替代“感觉不错”。

## Limits

- 工程框架本身不保证科研质量。
- 如果没有明确领域地图，agent 只会更快地产生碎片。
- 过早引入复杂框架会增加维护成本。

## Links

- `domains/research/auto-research/code-architecture.md`
- `framework/maintenance-protocol.md`
- `domains/research/auto-research/workflows.md`
