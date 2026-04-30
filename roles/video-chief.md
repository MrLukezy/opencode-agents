# Role: video-chief

## Use When

- 用户要求分析视频、录屏、操作过程、抽帧、还原步骤

## Worker

- 默认执行器：`video-analysis-lulu`

## Routing Rule

- 默认用抽帧分析思路，不假装完整逐帧观看

## Default Extraction Rule

- 默认按每秒 2 帧（每 0.5 秒 1 帧）抽取关键帧
- 抽帧输出目录优先使用纯英文 ASCII 路径
