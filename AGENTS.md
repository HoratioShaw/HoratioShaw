# AGENTS.md — HoratioShaw（个人主页）

GitHub 个人主页仓库：`README.md` 是主页；`.github/workflows/snake.yml` 每天或推送时重新生成贡献蛇 SVG 并推到 `output` 分支，README 用 `raw.githubusercontent.com/.../refs/heads/output/...` 内嵌图片。

## 命令

- 无本地构建/测试；重新生成蛇形 SVG：推送 `main` 或手动 `workflow_dispatch` 运行 `snake.yml`。
- 检查：确认 workflow YAML 可解析、action 引用为完整 SHA、README 图片 URL 与产物名一致。

## 硬约束

- `output` 分支是 README 热链图片宿主：不删除、不强推。
- 重命名 workflow 产物时同步改 README 的 `refs/heads/output/...` 原始 URL。
- workflow 变更：action 固定到完整 SHA；workflow 级 `permissions: {}` + job 级最小授权；并发组带 `github.workflow`。

## 验证

- workflow 可解析且 action 为完整 SHA；改名后 README 图片 URL 可解析。未运行的检查注明。
