# shouldideploy-action

The official GitHub Action for [shouldideploy.today](https://shouldideploy.today) — blocks (or warns on) PRs and deploy jobs based on whether it's a good time to deploy, according to the time-honored rules (no Fridays, no weekends, no afternoons, no holidays).

## Usage

Minimal:

```yaml
- uses: baires/shouldideploy-action@v1
```

With all options:

```yaml
- uses: baires/shouldideploy-action@v1
  with:
    tz: America/Sao_Paulo
    lang: pt
    date: "2024-12-25"
    fail-on-no-deploy: "true"
```

## Inputs

| Name                | Required | Default | Description                                                                                  |
| -------------------- | -------- | ------- | ---------------------------------------------------------------------------------------------- |
| `tz`                 | no       | UTC     | IANA timezone to evaluate (e.g. `America/Sao_Paulo`).                                          |
| `lang`                | no       | `en`    | Language for the returned reason message (`en`, `es`, `es-AR`, `pt`).                          |
| `date`                | no       | today   | Override date to evaluate, `YYYY-MM-DD`. Mostly useful for testing your workflow.               |
| `fail-on-no-deploy`   | no       | `true`  | When `true`, the step fails if deploying is not recommended. Set to `false` to only warn.       |

## Outputs

| Name            | Description                                                      |
| ---------------- | ------------------------------------------------------------------ |
| `should-deploy`  | `"true"` or `"false"` — the raw recommendation.                   |
| `reason`         | The human-readable reason returned by shouldideploy.today.        |

## Examples

### Block a PR outright

```yaml
name: Should I Deploy
on: pull_request

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: baires/shouldideploy-action@v1
```

Add this job as a required status check in your branch protection rules to actually block merges.

### Warn only, don't block

```yaml
- id: deploy-check
  uses: baires/shouldideploy-action@v1
  with:
    fail-on-no-deploy: "false"

- name: Post reason
  if: steps.deploy-check.outputs.should-deploy == 'false'
  run: echo "Heads up: ${{ steps.deploy-check.outputs.reason }}"
```

## Related

- [shouldideploy.today](https://shouldideploy.today) — the website and API this action calls.
- [API docs](https://github.com/baires/shouldideploy#api) — full list of accepted parameters.
