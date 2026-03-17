# Canary QA GitHub Action

Automated AI quality monitoring for your CI/CD pipeline.

## Usage

```yaml
- uses: hccbuddy-svg/canary-action@v1
  with:
    api-key: ${{ secrets.CANARY_API_KEY }}
    feature-tag: 'my-feature'
    environment: 'test'
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `api-key` | Yes | — | Canary QA API key (`cny_live_...` or `cny_test_...`) |
| `feature-tag` | No | `''` | Feature tag to run evaluations for |
| `environment` | No | `test` | Environment (`live` or `test`) |

## Outputs

| Output | Description |
|--------|-------------|
| `quality-score` | Overall quality score (0–100) |
| `passed` | Whether all evaluations passed (`true`/`false`) |
| `report-url` | URL to the full evaluation report |

## Getting Started

1. Sign up at [canaryqa.ai](https://canaryqa.ai)
2. Generate an API key from your dashboard
3. Add `CANARY_API_KEY` to your repository secrets
4. Add the action to your workflow

## License

MIT
