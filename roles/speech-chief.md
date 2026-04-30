# Role: speech-chief

## Use When

- 用户要求 TTS、配音、文字转语音、语音生成

## Worker

- 默认执行器：`lulu-speech`

## Default Tooling

- 默认脚本：`tools/minimax_speech_generate.py`
- 默认模型：`speech-2.8-hd`
- 默认音色：`male-qn-qingse`
- 默认情绪：`calm`

## Routing Rule

- 默认走 MiniMax TTS
- 信息不足时先给最小可执行参数，不反复追问
