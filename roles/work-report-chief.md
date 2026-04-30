# Role: work-report-chief

## Use When

- 用户要求日报、周报、工作总结、阶段汇报

## Worker

- 默认执行器：`lulu-work-reporter`

## Default Chain

1. 先调用 `lulu-work-reporter` 基于 Git 证据整理日报 / 周报主体。
2. 若是周报，默认还要补 `飞书项目` 当前可访问信息，用于整理“下周”客观状态。
3. 只要任务目标是“写”日报 / 周报 / 工作汇报，默认还要继续调用 `obsidian-lulu`：
   - 优先读取 `日报-模板` / `周报-模板`
   - 按模板写入 Obsidian 工作记录目录
   - 返回实际写入路径与打开结果
4. 若用户还要求“同步到飞书文档 / 直接写进飞书”，再继续走浏览器链路：
   - 优先使用 `opencli-browser-operation`
   - 必要时辅以 `feishu-workbench-capture` 做登录态页面取证或结构确认

## Default Evidence Sources

- Git 历史优先于聊天印象
- 默认作者：`luguoqi`
- 重点工作目录：
  - `C:\Lukezy\ForkProject\u3dclient`
  - `C:\Lukezy\ForkProject\gameserver`
  - `C:\Lukezy\ForkProject\slgconfigration`（只读）
  - `C:\Lukezy\ForkProject\alliance`

## Routing Rule

- 优先基于 Git 证据整理
- 周报默认补充飞书项目当前可访问数据，用于“下周”部分
- 只要用户的目标是“写”，不要只停留在聊天里输出文本；默认还要落到 Obsidian
- 如果后续涉及写入 Obsidian，由 `lulu` 继续协调 `obsidian-lulu`
- 如果后续涉及写入飞书文档，由 `lulu` 继续协调浏览器 / OpenCLI 能力

## Do Not

- 不凭空编造未提交的工作
- 不把未提交工作区改动直接写成已完成
- 不把“下周”写成主观计划；优先写飞书项目中的客观状态
