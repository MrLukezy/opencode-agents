# OpenCode Global Config — lulu 体系

本仓库是 lulu AI 助手体系的全局配置目录，位于 `~/.config/opencode/`。

## 目录结构

```
~/.config/opencode/
├── agents/         # Agent 定义（lulu 主代理 + 各 worker）
├── roles/          # 角色定义（routing 命中后的执行角色）
├── playbooks/      # 工作流模板（按场景编排任务步骤）
├── modes/          # 对话模式（companion / rational）
├── orchestration/  # 路由策略、加载策略、环境检测
├── manifests/      # capability-map.json + tool-library.md
├── memory/         # 全局记忆分层规范
├── plugins/        # OpenCode 插件
└── .gitignore
```

## 关键规则

- **lulu.md** 是主代理的**唯一修改入口**（位于 `agents/lulu.md`）
- 路由以 `manifests/capability-map.json` 为准
- 各项目通过 `AGENTS.md` 引用本全局配置
- 项目级 `.opencode/` 仅保留项目特定内容（记忆规则、专项 skills、工具脚本）

## 仓库地址

https://github.com/MrLukezy/opencode-agents
