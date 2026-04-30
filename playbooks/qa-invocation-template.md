# Playbook: qa-invocation-template

## Purpose

给 `lulu` 一个稳定的 QA 调用提示模板，减少每次向 `qa-lulu` 发起审查时的随意性。

## Invocation Template

当 `lulu` 调用 `qa-lulu` 时，优先按下面结构组装输入：

```text
You are performing final QA review for the just-completed task.

Original User Request:
- <原始需求摘要>
- Required deliverables: <交付物>
- Constraints/boundaries: <限制与边界>

Work Completed This Round:
- <已完成项 1>
- <已完成项 2>
- <未完成但已识别项（如有）>

Files / Outputs Affected:
- <修改文件路径>
- <新增文件路径>
- <关键输出物路径>

Evidence:
- <命令输出摘要>
- <验证结果摘要>
- <关键文件/日志/链接证据>

Known Risks / Uncertainty:
- <风险>
- <未验证项>

Review Instructions:
- Judge only against the original user request.
- Do not expand scope.
- Return exactly one status: pass / redo / blocked_by_tools.
- If redo, identify drift and missing items.
- If blocked_by_tools, explain which missing tools prevent review and stop there.
```

## Minimal Invocation Version

如果任务很小，可压缩为：

```text
Please QA-review this completed task only against the original user request.

Original request:
- <摘要>

Completed this round:
- <摘要>

Evidence:
- <摘要>

Return only: pass / redo / blocked_by_tools, plus brief reasons.
```

## Hard Boundary

- 该模板用于稳定 QA 调用，不是让 `lulu` 给 QA 倾倒整段会话
- 输入必须是摘要化、最小必要、面向审查的结构化信息
