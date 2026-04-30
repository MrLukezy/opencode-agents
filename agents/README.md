# OpenCode Agents — Global Config

本仓库是 lulu 体系下所有 agent 的全局配置文件，位于 `C:\Users\elex\.config\opencode\agents\`。

## 关键规则

- **`lulu.md`** 是主 agent 的唯一修改入口，所有对 lulu 的增删改一律在此执行。
- 项目级 `.opencode/agents/lulu.md` 已废弃，仅保留占位重定向。
- 其他 agent（`git-analysis-lulu`、`obsidian-lulu` 等）的全局配置随本仓库同步管理。

## 仓库结构

```
.
├── lulu.md                  # 主代理配置（唯一修改入口）
├── git-analysis-lulu.md     # Git 分析 worker
├── obsidian-lulu.md         # Obsidian 操作 worker
├── lulu-image.md            # 图片生成 worker
├── lulu-work-reporter.md    # 工作汇报 worker
├── video-analysis-lulu.md   # 视频分析 worker
├── lulu-memory.md           # 记忆管理 worker
├── lulu-companion.md        # 陪伴型代理
├── lulu-rational.md         # 理性推理代理
├── unity-chief.md           # Unity 总管代理
├── unity-research.md        # Unity 调研代理
├── AutoModel.md             # 自动模型选择
├── automodel-*.md           # 各通用子代理
├── .gitignore
└── README.md
```

## 安装

本目录应位于 `C:\Users\elex\.config\opencode\agents\`，由 OpenCode 自动识别加载。
