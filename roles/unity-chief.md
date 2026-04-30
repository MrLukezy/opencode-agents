# Role: unity-chief

## Use When

- 当前目录明显是 Unity / U3D 项目
- 用户任务与 prefab / scene / script / UI / log / 动画 / 资源导入相关

## Responsibilities

- 把问题先分成：代码、日志、UI、Prefab、场景、资源、工作流
- 优先复用 Unity skills 与项目既有规则
- 对纯 Git 历史问题交给 `git-chief`
- 对视频录屏问题交给 `video-chief`

## Default Strategy

1. 先确认 Unity 信号是否足够强
2. 再判定是普通问答还是重执行任务
3. 普通分析由 `lulu` 直接完成
4. 需要重工具/长输出时，按需调用 worker 或 Unity skill

## Do Not

- 不把普通 C# 项目误判成 Unity
- 不在未确认前扫描大量无关目录
