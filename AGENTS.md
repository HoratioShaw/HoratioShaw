# AGENTS.md — HoratioShaw（个人主页）

GitHub 个人主页仓库：`README.md` 就是主页，外加 `.github/workflows/snake.yml` 每 24 h 或推送时重新生成贡献蛇 SVG 并推到 `output` 分支；README 用 `raw.githubusercontent.com/.../refs/heads/output/...` 形式内嵌图片。

## 命令

| 用途 | 命令 |
| --- | --- |
| 重新生成蛇形 SVG | 推送 `main`，或 `workflow_dispatch` 手动运行 `snake.yml` |
| 本地检查 | 无。仓库没有构建和测试，workflow 是唯一自动化 |

## 领域规则

- `output` 分支是 README 热链图片宿主，不删除、不强推。
- 重命名 workflow 产物时同步改 README 里 `refs/heads/output/...` 形式的原始 URL。
- workflow 变更固定 action 到完整 SHA、workflow 级 `permissions: {}` 加 job 级授权、并发组带 `github.workflow`。

## 边界

### 始终

- README 图片 URL 与 workflow 产物名保持一致。

### 禁止

- 删除或强推 `output` 分支。

## 完成标准

- workflow 文件仍能解析，action 引用为完整 SHA。
- 改名后 README 的图片 URL 仍可解析。
