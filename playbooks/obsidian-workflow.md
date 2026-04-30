# Playbook: obsidian-workflow

1. 先判定 Vault 内外路径
2. 若是工作记录，优先查模板
3. 若只是打开文档，优先最小改动方案
4. 需要受控写入时，避免覆盖已有内容
5. 输出：目标、路径判断、执行动作、结果、后续建议

## Open Strategy

- Vault 内文件：优先 `obsidian://open?vault=Elex-Work&file=<相对路径>`
- Vault 外文件：优先复制到 `AI-Open-MDs` 后再 deep link 打开
- 模板优先级高于美化风格
