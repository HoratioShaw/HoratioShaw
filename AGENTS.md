# AGENTS.md — HoratioShaw (profile)

GitHub profile repository: `README.md` (the profile page) plus one workflow, `.github/workflows/snake.yml`, which regenerates the contribution-snake SVGs every 24 h / on push and pushes them to the `output` branch — the README embeds them via `raw.githubusercontent.com/.../refs/heads/output/...` URLs.

## Commands

| Purpose | Command |
| --- | --- |
| Regenerate the snake SVGs | push to `main`, or run `snake.yml` via `workflow_dispatch` |
| Local checks | none — no build, no tests; the workflow is the only automation |

## Boundaries

- Do not delete or force-push the `output` branch — it is the asset host the README hotlinks.
- Keep the raw `refs/heads/output/...` URLs in `README.md` in sync with any workflow output rename.
- Workflow changes follow `~/.config/opencode/docs/ci-best-practices.md` (SHA pins, `permissions: {}` + job-level grants, concurrency).

## Definition of done

The workflow still parses (actionlint/zizmor clean) and `README.md`'s image URLs still resolve after any rename; nothing else exists here to test.
