# Playbook: video-analysis-workflow

1. 先获取基础元信息
2. 默认按抽帧而不是假设完整观看
3. 关键帧识别页面、按钮、文字、鼠标动作
4. 还原操作链路
5. 输出：结论、操作流程、判断依据、不确定点

## Extraction Defaults

- 默认抽帧频率：每秒 2 帧
- 若缺少 ffmpeg，优先 Python + OpenCV
- 输出目录优先使用英文路径，避免中文路径问题
