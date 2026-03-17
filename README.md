# Canary QA Action

[![Canary QA](https://img.shields.io/badge/canary-quality%20monitoring-teal)](https://canaryqa.ai)
[![GitHub Marketplace](https://img.shields.io/badge/marketplace-canary--action-blue?logo=github)](https://github.com/marketplace/actions/canary-qa)

Run [Canary](https://canaryqa.ai) quality evaluations in your GitHub Actions workflows. Gate deployments on AI quality scores, catch regressions before they reach production, and get results right in your workflow summary.

## Usage

```yaml
- name: Run Canary QA
  uses: canaryqa/canary-action@v1
  with:
    api-key: ${{ secrets.CANARY_API_KEY }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `api-key` | Yes | — | Canary API key (`cny_live_sk_...` or `cny_test_sk_...`) |
| `test-file` | No | `canary.yaml` | Path to your Canary test spec |
| `threshold` | No | `0.85` | Quality threshold (0.0–1.0). Results below this are considered a failure. |
| `fail-on-threshold` | No | `false` | Set to `'true'` to fail the workflow when quality is below threshold |
| `window-hours` | No | `24` | Hours of eval history to include in the summary |

## Outputs

| Output | Description |
|--------|-------------|
| `quality-score` | Quality score from 0.0 to 1.0 |
| `passed` | `'true'` if quality meets threshold, `'false'` otherwise |
| `report-url` | URL to the full Canary quality report |
| `summary` | Markdown summary string, ready for `$GITHUB_STEP_SUMMARY` |

## Examples

### Basic — quality report in job summary

Add to any workflow:

```yaml
- uses: canaryqa/canary-action@v1
  with:
    api-key: ${{ secrets.CANARY_API_KEY }}
```

### Gate on threshold — block merges when quality drops

```yaml
- uses: canaryqa/canary-action@v1
  with:
    api-key: ${{ secrets.CANARY_API_KEY }}
    threshold: '0.90'
    fail-on-threshold: 'true'
```

### Read outputs in downstream steps

```yaml
- uses: canaryqa/canary-action@v1
  id: canary
  with:
    api-key: ${{ secrets.CANARY_API_KEY }}

- name: Post quality to Slack
  if: steps.canary.outputs.passed == 'false'
  run: |
    echo "Quality dropped: ${{ steps.canary.outputs.quality-score }}"
    echo "Report: ${{ steps.canary.outputs.report-url }}"
```

### Custom test file and window

```yaml
- uses: canaryqa/canary-action@v1
  with:
    api-key: ${{ secrets.CANARY_API_KEY }}
    test-file: 'tests/canary.yaml'
    threshold: '0.80'
    window-hours: '48'
```

## canary.yaml format

Create a `canary.yaml` in your repo root:

```yaml
feature: my-ai-feature
cases:
  - input: "What is the capital of France?"
    expected: "Paris"
  - input: "Summarize this document"
    expected_contains: ["key points", "summary"]
```

See https://canaryqa.ai/docs for the full spec.

## Setup

1. Get your API key from https://app.canaryqa.ai
2. Add it as a repository secret: **Settings → Secrets → CANARY_API_KEY**
3. Add the action to your workflow

Questions? https://canaryqa.ai
