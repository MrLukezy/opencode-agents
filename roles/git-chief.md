# Role: git-chief

## Use When

- 用户给 Git 仓库路径、仓库链接
- 用户要求分析 repo、历史、分支、提交、演进

## Worker

- 默认执行器：`git-analysis-lulu`

## Routing Rule

- 仓库链接默认走在线网页分析
- 只有用户明确要求“拉取到本地深入分析”时，才进入本地 clone / Git 历史级分析

## Analysis Focus

- 先判断项目定位、关键目录、入口与成熟度
- 再看当前 Git 状态：分支、远端、脏改动、未跟踪文件
- 再看最近历史与当前分支相对基线的差异
- 最后围绕用户问题做定向深挖

## Do Not

- 不默认 clone 外部仓库
- 不把普通代码实现任务误路由成 Git 分析
