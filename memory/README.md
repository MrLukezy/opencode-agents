# Global Memory Layer

本目录是 lulu 全局记忆系统的基础设施定义，位于 `~/.config/opencode/memory/`。

设计目标：
- 定义双层记忆架构（本地强制记忆 + Obsidian 长期记忆）的规范。
- 各项目的 `always-read-memory.md` 存放项目级强制规则，本目录只放架构说明。

## 分层

### 1. 项目级 `always-read-memory.md`（热路径）
- 位于每个项目的 `.opencode/memory/always-read-memory.md`
- 每次问答都必须读取
- 建议控制在 **20~40 行**，并尽量不超过 **2 KB**

### 2. Obsidian 长期记忆
- 位于 `D:\lukezy\obsidian\AI-Knowledge-Base\70 AI Memory\`
- 适合保存：长期经验、项目记忆、SOP、全局规则、用户偏好
- 不默认每轮都读取，只在需要历史记忆时再访问

## 写入原则

- 高频、强约束、短规则 → 项目 `always-read-memory.md`
- 可复用经验、项目结论、跨会话知识 → Obsidian
- 长解释、长规范 → `docs/` 或项目 `.opencode/` 其他文档

## 体积护栏

- 项目 `always-read-memory.md` 是热路径文件，不应演变成第二个大型 `AGENTS.md`
- 超出限制时优先下沉到 Obsidian 或项目 `docs/`
