# Environment Detection Rules

## Principle

环境识别只服务于路由，不应取代用户显式意图。

优先级：

`显式任务 > 显式路径/链接 > 项目环境 > 目录名猜测`

## Unity / U3D Signals

高置信度信号（任意 2 个即可判定）：

- `Assets/`
- `ProjectSettings/`
- `Packages/manifest.json`
- `Library/`
- Unity 相关 `.sln` / `.csproj`
- 用户明确提到 Unity / prefab / scene / inspector / MonoBehaviour / ScriptableObject / UGUI

命中后默认角色：`unity-chief`

## Server Signals

高置信度信号（任意 2 个即可判定）：

- `backend/`
- `gameserver/`
- `go.mod`
- `pom.xml`
- `build.gradle`
- `Cargo.toml`
- `Dockerfile`
- `docker-compose.yml`
- 用户明确提到 server / backend / API / service / controller / middleware / protocol

命中后默认角色：`server-chief`

## Obsidian Signals

命中任一即可：

- `.obsidian/`
- 明确 Vault 路径
- 用户明确提到 Obsidian / Vault / note / markdown 笔记整理

命中后默认角色：`obsidian-chief`

## Generic Repo / Development Signals

命中任一即可考虑：

- `.git/`
- `package.json`
- `pyproject.toml`
- `README.md`
- 用户明确提到改代码 / 调试 / 构建 / 测试

命中后默认角色：`general-dev-chief`

## Ask Only When Necessary

只有在下面情况下才问一个关键澄清问题：

- Unity 与 server 信号同时很强，且会明显改变执行路径
- 用户目标不明确，无法判断要不要调用 worker
