# Progressive Loading Strategy

## Stage 0: Minimal Start

起步只使用：

- 当前用户消息
- 根 `AGENTS.md`
- 现有会话中已知的最小上下文

不要一开始就读取所有 roles / playbooks。

## Stage 1: Capability Index

当任务需要路由时，先读取：

- 全局 `~/.config/opencode/manifests/capability-map.json`

目标：快速找到候选 role / mode / worker，不展开全部细节。

## Stage 2: One Role Only

根据命中结果，只读取 **1 个** role doc。

示例：

- Unity 项目 → `roles/unity-chief.md`
- repo 分析 → `roles/git-chief.md`
- 生图 → `roles/image-chief.md`

## Stage 3: One Playbook Only

只有当 role doc 还不够时，才再读取 **1 个** playbook。

示例：

- `playbooks/repo-analysis-workflow.md`
- `playbooks/obsidian-workflow.md`
- `playbooks/server-workflow.md`

## Stage 4: Spawn Worker with Narrow Scope

调用 worker 时，要在提示里明确：

- 本次目标
- 应读取的 role doc
- 如有必要，再指定 1 个 playbook
- 禁止额外扩张读取范围

## Stage 5: Synthesize Back to User

worker 只返回最小必要结果；由 `lulu` 汇总给用户。

## Anti-Patterns

- 不要预读全部 `roles/*.md`
- 不要让 worker 自由扫描所有 playbook
- 不要因为"可能会用到"就加载额外文档
- 不要把风格模式当成 worker 去调用
