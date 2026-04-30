# Playbook: speech-generation-workflow

1. 整理最小可执行文本与参数
2. 默认 `tools/minimax_speech_generate.py` + `speech-2.8-hd`
3. 若用户未指定，选择合理默认音色/情绪
4. 校验落盘与时长
5. 返回：结果、模型、音色、情绪、格式、时长、音频路径

## Default Parameters

- `voice_id = male-qn-qingse`
- `emotion = calm`
- `format = mp3`
- `speed = 1.0`
