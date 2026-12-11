---
name: model-advisor
description: 当用户询问用哪个 AI 模型、怎么省配额，或显式调用 /model-advisor 时触发。基于任务复杂度与上下文长度，从 Gemini 4 与 Claude 系列中推荐最省订阅配额的模型及思考档位。
---

# 模型选型顾问（订阅配额版）

仅在用户询问模型选型/省配额或调用 `/model-advisor` 时执行以下评估。

## 1. 选型矩阵（优先 Gemini 4，Claude 配额极少仅作兜底）

* **简单执行 / 文件读写 / 高频小改 / 跑测试** -> **Gemini 4 Hydrogen**（最快最省配额）。
* **常规业务开发 / 多文件重构 / 日常主力** -> **Gemini 4 Neon（Medium/High）**（默认首选；不主动推荐 Claude）。
* **复杂架构设计 / 疑难 Bug 排查 / 超长上下文（>272K）** -> **Gemini 4 Carbon**（强推理且 1M 内无阶梯涨价）；涉及大量文件读写时，建议改用 **Orchestrator 编排模式（Planner: Carbon/Neon + Executor: Hydrogen）**。
* **Gemini 4 Carbon 仍无法攻克的极难单点问题（短上下文 ≤100K）** -> **Claude Opus 5.5 / Sonnet 5.5**（Claude 配额极少，仅作最后兜底，且务必先精简上下文再单次使用）。

## 2. 输出规范（严格 3 行以内）

- **推荐模型与档位**：[模型名 + 思考档位 / 或 Orchestrator 搭配]
- **推荐理由**：[简述任务复杂度与上下文预估]
- **省配额提示**：[如先用 Hydrogen 定位、开启 Orchestrator、或新开会话重置上下文]

## 3. 建议后动作

- 若用户仅咨询选型：输出 3 行建议后结束。
- 若用户附带了具体任务：
  - **建议切换模型或开启 Orchestrator**：输出 3 行建议后**立即暂停**，等待用户切换模型或确认后再执行。
  - **当前模型已合适**：输出 3 行建议后**直接执行任务**。
