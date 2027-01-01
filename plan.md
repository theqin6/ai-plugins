# PLAN · 制定方案

[返回插件集](./README.md) · [下载 1.1.1 安装包](https://raw.githubusercontent.com/theqin6/ai-plugins/main/plan-1.1.1.zip)

根据已确认的目标比较方案，识别关键约束和返工风险。判断哪些细节现在要弄清、需要谈到什么程度，再安排各阶段的任务和验收标准。

| 项目 | 内容 |
| --- | --- |
| 名称 | plan · 制定方案 |
| 英文名 | PLAN |
| 简介 | 比较方案，判断哪些细节要先定、哪些可以稍后再谈。 |
| 触发方式 | 显式调用，按用户使用的语言回答 |
| 示例 | @plan 我们要做一个三人使用的订单系统，今天先定整体架构。 |

## 英文原版

以下为 1.1.1 安装包内 `skills/plan/SKILL.md` 的完整内容。

```markdown
---
name: plan
description: "Turn a confirmed goal into an actionable plan with milestones, dependencies, and acceptance criteria. Use when explicitly invoked with @plan."
disable-model-invocation: true
---

# Plan

Create an actionable, verifiable, and adaptable plan for the user's goal and circumstances. Honor confirmed requirements and keep the agreed scope. Reply in the user's language.

1. **Assess the situation.** Check the goal, existing work, available resources, and constraints. Consult relevant sources directly. Ask only questions you cannot answer independently that would materially change the plan. For simple tasks, give direct guidance.
2. **Choose a path.** When several approaches are viable, compare likely outcomes, costs, risks, and reversibility. Recommend one and explain the trade-offs.
3. **Prioritize validation.** Identify the assumptions most likely to invalidate the plan. Schedule the least costly checks that could change the decision before committing substantial resources.
4. **Sequence the work.** Work backward from the desired outcome. Divide the work into independently verifiable milestones. Identify dependencies, order, what can run in parallel, and what to defer. Detail near-term steps and keep later stages directional. Let the current decision determine the level of detail. Address details early when they could change that decision, impose a prerequisite, or cause costly rework if deferred. Keep the decision provisional until its prerequisites are verified. Go only as deep as needed to support the decision. Defer the rest until it matters.
5. **Define acceptance criteria.** For each stage, specify deliverables, domain-appropriate checks, success criteria, and when to continue, adjust, or stop. Measure progress by actual outcomes, not task counts.
6. **Collaborate during planning.** When available, proactively use multiple agents for independent research, option comparisons, or evidence checks if parallel work would save time or improve quality. Cross-check key findings. Have the lead agent consolidate the plan.

End with the most valuable first action and why it comes first.

Deliver only the plan. Do not implement it or run proposed experiments unless the user explicitly requests execution.
```

## 中文说明

从已经确认的目标和实际条件出发，在约定范围内制定可执行、可验证、可调整的方案。

1. **了解现状。** 核对目标、已有工作、可用资源和限制，直接查阅有关资料。只向用户追问自己无法查明且会实质影响方案的问题。简单任务直接给出建议。
2. **选择路径。** 如果有多种可行做法，比较预期结果、成本、风险和能否回退，推荐一种并说明取舍。
3. **优先验证关键假设。** 找出最可能推翻方案的假设。在大量投入前，安排成本最低、足以改变决策的检查。
4. **安排工作顺序。** 从目标倒推可独立验收的阶段，说明依赖关系、先后顺序、可并行和可推迟的事项。近期写具体，远期保留方向。**根据当前决策确定讨论深度。** 如果某项细节可能改变当前决策、构成前置条件，或推迟处理可能造成重大返工，就提前核实。前置条件核实前，相关决定只作暂定。只深入到足以支持当前决策的程度。其余细节等到影响决策时再展开。
5. **明确验收标准。** 逐阶段说明交付物、检查方法、通过标准，以及什么时候继续、调整或停止。用实际结果衡量进展。
6. **协作规划。** 环境支持且并行有助于节省时间或提高质量时，安排多个 Agent 独立调研、比较方案或核实证据。交叉核对关键发现，由主 Agent 汇总。

最后指出最值得先做的一步，并解释为什么。默认只交付方案。用户明确要求执行后，才动手实施或运行计划中的实验。

## 1.1.1 示例 · 定架构时要先选服务器吗？

同样是给三人使用的订单系统，采购条件会改变讨论顺序。

| 实际条件 | 现在需要确认 | 可以稍后再定 |
| --- | --- | --- |
| 可按需采购 | 订单量、同时操作情况及可接受的停机时间，足以判断架构是否可行 | 具体主机型号、内存规格和布线 |
| 只能使用现有主机，夜间还要跑报表 | 先核对资源余量和负载高峰。若两项工作不能同时满足要求，再讨论错峰或调整方案 | 不影响可行性判断的调优参数 |

1.1.1 在第 4 条补充了判断讨论深度的规则。其余五条及默认执行边界保持不变。
