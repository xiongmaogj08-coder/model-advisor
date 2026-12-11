# model-advisor

**AI 模型选型与订阅配额省流顾问 Skill** | *Model Routing & Quota Optimization Skill for Antigravity & AI Coding Agents (Gemini 4 / Claude)*

自动根据任务复杂度与上下文长度，推荐最省订阅配额的 AI 模型与思考档位，避免“杀鸡用牛刀”白烧额度，也避免复杂任务选错模型反复返工。

## 为什么使用？

- **省订阅配额**：默认优先性价比最高的 Gemini 4 系列，珍贵的 Claude 配额仅作最后兜底。
- **极简不废话**：严格 3 行以内输出（推荐模型、理由、省配额提示），不污染上下文。
- **防误耗额度**：附带具体任务时，若建议切换模型或开启 Orchestrator，会先暂停等你切换再执行。

## 模型选型矩阵

| 任务场景 | 推荐模型 / 模式 | 选型逻辑 |
| :--- | :--- | :--- |
| 简单执行 / 文件读写 / 高频小改 / 跑测试 | **Gemini 4 Hydrogen** | 最快、最省配额 |
| 常规业务开发 / 多文件重构 / 日常主力 | **Gemini 4 Neon (Medium/High)** | 性价比与能力均衡，默认首选 |
| 复杂架构设计 / 疑难 Bug / 超长上下文 (>272K) | **Gemini 4 Carbon**（或 **Orchestrator**: Carbon/Neon + Hydrogen） | 强推理且 1M 内无阶梯涨价 |
| Carbon 仍攻克不了的极难单点问题 (≤100K) | **Claude Opus 5.5 / Sonnet 5.5** | 仅作最终兜底，建议先精简上下文 |

## 快速安装

### Antigravity

将本仓库克隆到全局 skills 目录即可自动生效：

```bash
git clone https://github.com/xiongmaogj08-coder/model-advisor.git ~/.gemini/config/skills/model-advisor
```

*(Windows PowerShell 路径：`C:\Users\<你的用户名>\.gemini\config\skills\model-advisor`)*

## 使用方式

- **显式调用**：直接输入 `/model-advisor` 或 `/model-advisor 帮我重构支付模块`
- **自然语言触发**：对话中询问“这个任务用哪个模型合适？”、“怎么更省配额？”时自动触发。

### 输出示例

```text
- 推荐模型与档位：Gemini 4 Neon (Medium)
- 推荐理由：涉及 5-8 个文件的常规业务重构，中等上下文与复杂度。
- 省配额提示：若仅做局部字段替换，可先切 Hydrogen 定位文件。
```

## 自定义

直接编辑 [SKILL.md](./SKILL.md) 即可按你的订阅套餐调整模型列表、上下文阈值或兜底策略。
