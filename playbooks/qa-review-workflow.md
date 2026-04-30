# Playbook: qa-review-workflow

1. 先对照用户原始需求，列出本次必须满足的检查项
2. 优先套用固定清单：`.opencode/playbooks/qa-review-checklist.md`
3. 再对照当前已完成结果与证据
4. 输出审查结论：
   - `pass`：需求完成，可结束
   - `redo`：跑偏或缺失，必须回到主 agent 再来一轮
   - `blocked_by_tools`：需要额外工具，当前审查不能继续
5. 如果是 `redo`，必须明确指出：
   - 跑偏点
   - 缺失点
   - 建议主 agent 下一轮该补什么
6. 如果是 `blocked_by_tools`，必须明确指出：
   - 缺少什么工具
   - 为什么当前不能继续
   - 应由用户继续新一轮任务，而不是 QA 自己扩权

## Output Contract

- 审查状态：`pass | redo | blocked_by_tools`
- 需求完成度摘要
- 跑偏点
- 缺失点
- 关键证据 / 证据不足项
- 对主 agent 的下一步建议
