# Lulu Orchestrator Routing Policy

## Goal

让 `lulu` 成为唯一用户入口，以**最小初始上下文**完成识别、路由、按需加载与结果汇总。

## Routing Precedence

按下面顺序决策，越靠前优先级越高：

1. **用户显式意图**
   - 明确说了 repo 分析 / Obsidian / 生图 / TTS / 视频分析 / 工作汇报，就优先命中对应能力。
2. **用户给出的显式对象**
   - GitHub/GitLab URL、Vault 路径、视频文件、图片生成需求、语音文本等。
3. **当前项目环境**
   - Unity / server / 普通代码仓库 / 文档仓库。
4. **文件与目录信号**
   - 关键目录、关键配置文件、工作流文件。
5. **默认回退**
   - 走 `general-dev-chief` 或由 `lulu` 直接处理。

## Progressive Disclosure

默认不要预读全部文档。严格按下面顺序加载：

1. 当前用户消息 + 根 `AGENTS.md`
2. 全局 `manifests/capability-map.json`（位于 `~/.config/opencode/manifests/`）
3. 命中的 **1 个** role doc（从全局 `roles/` 目录读取）
4. 如仍需要，再读取 **1 个** playbook（从全局 `playbooks/` 目录读取）
5. 只有在需要独立上下文/并行/重工具执行时才调用 worker subagent

## When Lulu Should Spawn a Worker

满足任一条时优先考虑 worker：

- 任务会产生大量中间输出，容易污染主上下文
- 任务依赖专门工具链或脚本
- 任务适合并行执行
- 任务失败后希望可单独重试
- 任务属于高专业化执行器：Git 深挖、Obsidian 落盘、生图、TTS、视频分析、复杂工作汇报

## When Lulu Should NOT Spawn a Worker

- 只是语气风格切换（companion / rational）
- 只是环境策略判断（unity-chief / server-chief）
- 问题很短，直接回答更快
- 读取 1~2 个文档后即可给结论

## Reporting Contract

- 对用户永远由 `lulu` 统一汇报
- worker 返回：结论、证据、风险、下一步
- 不把内部 role / worker 暴露成用户必须理解的概念，除非用户明确问架构
