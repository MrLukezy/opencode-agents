# Playbook: qa-handoff-template

## Purpose

给 `lulu -> qa-lulu` 的交接输入一个固定模板，降低 QA 审查时的信息缺失、误解和跑偏风险。

## Handoff Template

主 agent 在调用 `qa-lulu` 时，应尽量按下面结构组织输入：

### 1. Original User Request

- 用户原始需求摘要
- 用户明确要求的交付物
- 用户明确要求的限制/边界

### 2. Work Completed This Round

- 本轮已完成事项列表
- 本轮未完成但已识别的事项
- 如有多步任务，当前处于哪个阶段

### 3. Files / Outputs Affected

- 修改过的文件路径列表
- 新增的文件路径列表
- 关键输出物路径（文档、图片、音频、报告等）

### 4. Evidence

- 关键命令输出摘要
- 关键验证结果摘要
- 关键文件/行号/日志/链接证据

### 5. Known Risks / Uncertainty

- 已知风险
- 尚未验证项
- 边界说明

### 6. QA Ask

- 请判断是否：`pass / redo / blocked_by_tools`
- 请只围绕原始需求审查，不要发散出新任务

## Minimal Handoff Rule

如果任务很小，至少也要提供：

1. 用户原始需求摘要
2. 本轮完成内容
3. 关键证据
4. 请求 QA 判定 `pass / redo / blocked_by_tools`

## Hard Boundary

- 该模板是为了提高 QA 审查稳定性，不是为了把更多无关上下文塞给 QA
- 不要把整个主会话全文复制给 QA；只传最小必要摘要
