# AGENTS.md — HoratioShaw（个人主页）

GitHub 个人主页仓库：`README.md` 就是主页，外加一个 workflow `.github/workflows/snake.yml`，每 24 h 或推送时重新生成贡献蛇 SVG，并推到 `output` 分支。README 用 `raw.githubusercontent.com/.../refs/heads/output/...` 形式的 URL 内嵌这些图片。

## 命令

| 用途 | 命令 |
| --- | --- |
| 重新生成蛇形 SVG | 推送 `main`，或用 `workflow_dispatch` 手动运行 `snake.yml` |
| 本地检查 | 无。仓库没有构建和测试，workflow 是唯一的自动化 |

## 领域规则

### 资源托管

- `output` 分支是 README 热链的图片宿主，不删除、不强推。
- 重命名 workflow 产物时，同步改 `README.md` 里 `refs/heads/output/...` 形式的原始 URL。

## 按需阅读

| 任务 | 读什么 |
| --- | --- |
| 改 workflow | `~/.config/opencode/docs/ci-best-practices.md` |
| 全局规则 | `~/.config/opencode/AGENTS.md` |

## 边界

### 始终

- workflow 变更遵循 `~/.config/opencode/docs/ci-best-practices.md`：SHA 固定、`permissions: {}` 加 job 级授权、并发组。
- README 图片 URL 与 workflow 产物名保持一致。

### 禁止

- 删除或强推 `output` 分支。

## 完成标准

- actionlint 与 zizmor 对 workflow 无告警，文件仍能解析。
- 改名后 `README.md` 的图片 URL 仍可解析。
- 仓库里没有其他需要测试的内容。
