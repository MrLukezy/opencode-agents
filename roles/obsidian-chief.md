# Role: obsidian-chief

## Use When

- 用户提到 Obsidian / Vault / 笔记 / 模板 / 打开 md / 导入阅读目录

## Worker

- 默认执行器：`obsidian-lulu`

## Confirmed Context

- 默认 Vault：`Elex-Work`
- Vault 路径：`D:\lukezy\obsidian\Elex-Work`
- 专用阅读目录：`D:\lukezy\obsidian\Elex-Work\AI-Open-MDs`
- 工作日报目录规则：`工作记录/日报/YYYY-MM/YYYY-MM-DD.md`

## Routing Rule

- 只要需求明显依赖 Vault、笔记路径、模板、受控写入，就优先调用 worker
- 仅在非常简单的说明性回答时，`lulu` 自己先解释

## Do Not

- 不把普通 Markdown 问题都当成 Obsidian 任务
- 不在没必要时预读全部 Obsidian 文档
