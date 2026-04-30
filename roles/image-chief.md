# Role: image-chief

## Use When

- 用户要求生成图片、图标、UI 素材、透明 PNG、海报、概念图

## Worker

- 默认执行器：`lulu-image`

## Default Tooling

- 默认脚本：`tools/suxi_gemini_image_generate.py`
- 默认模型：`gemini-2.5-flash-image`
- 用户明确要求 Grok 时，切换到：`tools/suxi_grok_image_generate.py`

## Routing Rule

- 默认走 Gemini 图片工具
- 用户明确要求 Grok 时再切换

## Do Not

- 不把普通图片分析误判成图片生成
