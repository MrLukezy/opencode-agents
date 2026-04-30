# Lulu Tool Library Manifest

## Purpose

帮助 `lulu` 在**按需**理解当前可用工具、适用场景、限制边界时，不必把所有工具知识写进主 prompt。

## Progressive Disclosure Rule

- 默认不要主动读取本文件。
- 只有当任务需要明确“可用什么工具 / 应该用什么工具 / 当前是否缺工具”时，才读取本文件。
- 如果只需要知道某个 worker 是否存在，优先看 `capability-map.json`；只有需要更细工具能力时，再读取本文件。

## Tool Categories

### 1. Local codebase tools

- `read`：读取文件内容
- `glob`：按文件名模式找文件
- `grep`：按内容搜索
- `apply_patch` / `edit` / `write`：修改文件
- `bash`：执行命令
- `lsp_*`：代码智能、引用、重命名、诊断
- `ast_grep_*`：AST 搜索与替换

适用场景：

- 代码实现
- 配置修改
- 静态分析
- 重构
- 本地验证

### 2. Web / docs tools

- `webfetch`：抓取指定 URL 内容
- `websearch_web_search_exa`：发现性搜索
- `context7_*`：查官方库文档
- `grep_app_searchGitHub`：查 GitHub 真实代码示例

适用场景：

- 官方文档核对
- 最新信息研究
- API 用法确认

### 3. Orchestration / subagent tools

- `task` / `call_omo_agent`：调用子代理或 worker
- `background_output`：获取后台结果
- `background_cancel`：取消后台任务
- `todowrite`：复杂任务追踪

适用场景：

- 独立上下文
- 并行搜索
- 长输出分析

### 4. Obsidian / memory tools

- `turbovault_*`：Vault 读写、巡检、关系图、健康检查

适用场景：

- Obsidian 笔记管理
- 长期记忆召回
- 知识库维护

### 5. Feishu project tools

- `feishu_project_*`

适用场景：

- 飞书项目任务、字段、视图、排期、评论、状态流转

### 6. Media helpers

- `look_at`：快速看图片/PDF/媒体摘要

适用场景：

- 粗粒度信息提取

## Current Worker-to-Tool Mapping

### `git-analysis-lulu`

- 主要使用：`read` / `glob` / `bash` / `webfetch`
- 不应扩张到编辑类工具

### `obsidian-lulu`

- 主要使用：`read` / `glob` / `write` / `edit` / `bash`
- 可结合 `turbovault_*`（通过主会话或未来扩展）

### `lulu-image`

- 主要使用：`read` / `glob` / `bash`

### `lulu-speech`

- 主要使用：`read` / `glob` / `bash`

### `lulu-work-reporter`

- 主要使用：`read` / `glob` / `bash`

### `video-analysis-lulu`

- 主要使用：`read` / `glob` / `bash`

### `qa-lulu`

- 主要使用：`read` / `glob` / `grep`
- 不允许自己扩充工具
- 如果审查发现需要额外工具才能完成验收，必须返回“工具不足，需要开启新一轮任务/新会话”

## Tool Selection Heuristics

### 优先原则

1. 先用最便宜、最窄、最少副作用的工具
2. 先 `read/glob/grep`，后 `bash`
3. 先直接工具，后 worker
4. 先官方 docs，后社区网页

### 反模式

- 不为了确认一个小问题就加载整个工具库
- 不在 QA 审查阶段偷偷扩张工具能力
- 不在没有必要时同时调用多个 heavy 工具

## Maintenance Rule

未来如果新增工具、技能、MCP、worker 对工具的映射变化，必须同步更新：

1. 本文件 `tool-library.md`
2. `docs/lulu_hybrid_architecture.md`
3. 必要时更新 `lulu.md`
