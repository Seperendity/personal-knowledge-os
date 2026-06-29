# Source Note: Google AI Co-Scientist

Type: research blog / system description
Status: active
Domain: research / auto-research
URL: https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/

## Core Contribution

Google AI co-scientist 的核心启发是多 agent 科研协作。系统不是让单个模型一次性输出答案，而是把科研假设的生成、批判、排序、演化和综合拆给不同 agent，并把人类科学家放在验证和决策位置。

## Mechanisms To Extract

- Generation: 产生候选假设。
- Reflection: 对候选假设进行批判和修正。
- Ranking: 根据科学价值、可行性和证据排序。
- Evolution: 改进、组合或变异高潜力假设。
- Proximity / grounding: 与已有知识和文献保持距离感，避免重复或脱离事实。
- Meta-review: 汇总多个 agent 的观点，给人类科学家提供更稳健的建议。
- Human scientist: 最终验证、实验和责任承担者。

## Limits

- 多 agent 不自动保证正确；多个 agent 可能共享同一盲点。
- Ranking 的标准如果不清楚，会把看起来有趣但不可验证的想法推到前面。
- Meta-review 可能掩盖少数但重要的反对意见。

## Links

- `domains/research/auto-research/agent-roles.md`
- `domains/research/auto-research/evaluation-and-review.md`
- `domains/research/auto-research/workflows.md`
