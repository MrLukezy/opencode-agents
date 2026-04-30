# Playbook: repo-analysis-workflow

## Remote Link

1. 先看 README、主页、目录、提交页、Issue/PR
2. 给出项目定位、成熟度、是否值得深挖

## Local Repo / Deep Analysis

1. 看仓库状态、分支、远端
2. 看顶层结构和关键入口
3. 看近期历史与当前分支差异
4. 围绕用户问题做定向深挖

### Recommended Commands

- `git status --short --branch`
- `git remote -v`
- `git branch -vv --all`
- `git log --oneline --decorate --graph -n 30`
- `git log --stat -n 15`
- `git diff --stat <base>...HEAD`
- `git log --oneline <base>..HEAD`

## Output

- 仓库概览
- 当前 Git 状态
- 历史脉络
- 当前分支变化
- 针对问题的结论
