# KlaraDOM WCAG 2.1 AA & EU EAA Audit Gate

Block accessibility regressions in CI/CD before they reach production. Powered by **[KlaraDOM](https://klaradom.com)** — real headless Chromium + `axe-core` WCAG 2.1 Level AA auditing and source-code remediation (zero JS overlays).

## Usage

```yaml
name: KlaraDOM WCAG 2.1 AA Gate
on: [pull_request]

jobs:
  accessibility-audit:
    runs-on: ubuntu-latest
    steps:
      - name: Run KlaraDOM EAA & WCAG Gate
        uses: diesel424/klaradom-action@v1.0.0
        with:
          url: ${{ env.PREVIEW_URL }}
          api-key: ${{ secrets.KLARADOM_API_KEY }}
          mode: site
          min-score: "85"
          fail-on: "critical,serious"
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `url` | Yes | — | Target preview or production URL to audit |
| `api-key` | Yes | — | KlaraDOM CI API key (`kd_live_...`) from [klaradom.com/dashboard](https://klaradom.com/dashboard) |
| `mode` | No | `single` | `single` (1 page) or `site` (multi-page sitemap crawl) |
| `min-score` | No | `85` | Minimum WCAG 2.1 AA compliance score (`0`–`100`) |
| `fail-on` | No | `critical,serious` | Comma-separated severities that fail the PR gate |

## Outputs

- `score` — WCAG 2.1 AA compliance score (`0`–`100`)
- `report-url` — Full interactive KlaraDOM report URL
- `passed` — `true` or `false`

## Live Example PR

Inspect a real KlaraDOM remediation Pull Request in public source code: [diesel424/klaradom-wcag-demo#1](https://github.com/diesel424/klaradom-wcag-demo/pull/1).

## Security & Privacy

- Zero source-code storage on KlaraDOM servers
- Audits rendered public/preview DOM only
- Learn more at [klaradom.com/platform#security](https://klaradom.com/platform#security)
