# Playbook: image-generation-workflow

1. 整理最小可执行 prompt
2. 默认 `tools/suxi_gemini_image_generate.py` + `gemini-2.5-flash-image`
3. 用户明确要求 Grok 时再切换
4. 校验是否真正生成成功与落盘
5. 返回：结果、工具、模型、尺寸、图片路径、必要建议

## Parsing Notes

- Gemini 可能返回 markdown 包裹的 data URL
- Grok 可能返回 `url` 或 `b64_json`
- 不要在未拿到成功结果和落盘路径前宣称成功
