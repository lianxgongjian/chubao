# gh_actions_test

出包机器人前期用的 GitHub Actions 测试仓库：验证「建分支 → 触发 workflow → 查状态 → 取消」全链路。

## 结构

```
.github/workflows/build.yml   手动触发的模拟构建
README.md
```

## workflow 说明

- 触发方式：仅 `workflow_dispatch`（由机器人调 REST API 触发）
- 输入参数（都可选）：
  - `sleep_seconds`：模拟构建时长，默认 30（测取消时传 120）
  - `simulate_failure`：模拟失败，默认 false
  - `note`：备注，写进产物
- 流程：checkout → 打印构建信息 → sleep → 生成 `dist/package.txt` → 上传 artifact

## 必须注意

- 这个 workflow 文件**必须存在于仓库的默认分支**，`workflow_dispatch` 才能被调用。
- 测试分支从默认分支拉出来后，天然就带着这个文件。

## 后续机器人会用到的配置

```
GITHUB_OWNER=<你的用户名或组织>
GITHUB_REPO=gh_actions_test
GITHUB_SOURCE_BRANCH=main
GITHUB_WORKFLOW=build.yml
GITHUB_TOKEN=<Fine-grained PAT: Contents R/W + Actions R/W>
```
