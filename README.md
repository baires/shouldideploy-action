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
    comment-on-pr: "true"
    github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Name                | Required | Default | Description                                                                                  |
| -------------------- | -------- | ------- | ---------------------------------------------------------------------------------------------- |
| `tz`                 | no       | UTC     | IANA timezone to evaluate (e.g. `America/Sao_Paulo`).                                          |
| `lang`                | no       | `en`    | Language for the returned reason message (`en`, `es`, `es-AR`, `pt`).                          |
| `date`                | no       | today   | Override date to evaluate, `YYYY-MM-DD`. Mostly useful for testing your workflow.               |
| `fail-on-no-deploy`   | no       | `true`  | When `true`, the step fails if deploying is not recommended. Set to `false` to only warn.       |
| `comment-on-pr`       | no       | `false` | When `true` (and running on a `pull_request` event), posts a sticky PR comment with the verdict and reason, updating it on reruns instead of piling up duplicates. Requires `github-token`. |
| `github-token`        | no       | `""`    | Token used to post the PR comment. Pass `${{ secrets.GITHUB_TOKEN }}` — no extra permissions needed beyond the default `pull-requests: write`. Ignored if `comment-on-pr` is `false`. |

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
    runs-on: ubuntu-slim
    steps:
      - uses: baires/shouldideploy-action@v1
```

Add this job as a required status check in your branch protection rules to actually block merges.

> **Note:** GitHub only reruns a required check when the PR is opened, reopened, or gets a new commit — it does not re-evaluate when the clock crosses into (or out of) a no-deploy window. A PR approved on a deploy-safe Thursday can still merge Friday afternoon without rerunning this check, and a check that failed on Friday will stay failed (and keep blocking the merge button) through the weekend until someone pushes a commit or reruns it manually. If you need the window enforced at the moment of merge rather than at the moment of the last push, gate the actual deploy/release job instead of (or in addition to) the PR check.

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

### Comment the verdict on the PR

Let the action post (and keep up to date) a friendly sticky comment instead of digging through logs:

```yaml
name: Should I Deploy
on: pull_request

permissions:
  pull-requests: write

jobs:
  check:
    runs-on: ubuntu-slim
    steps:
      - uses: baires/shouldideploy-action@v1
        with:
          fail-on-no-deploy: "false"
          comment-on-pr: "true"
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

The comment is upserted (matched by a hidden marker), so reruns update the same comment rather than spamming the thread.

## Releasing (maintainers)

Releases are tag-driven. Push a semver tag and [`.github/workflows/release.yml`](.github/workflows/release.yml) does the rest:

```bash
git tag v1.2.3
git push origin v1.2.3
```

That workflow will:

1. Force-move the major tag (`v1`) to point at `v1.2.3`, so existing consumers on `@v1` pick up the change automatically.
2. Create a GitHub Release for `v1.2.3` with auto-generated notes.

Consumers should always pin to the major tag (`@v1`) unless they need to lock an exact version.

## Related

- [shouldideploy.today](https://shouldideploy.today) — the website and API this action calls. ⭐ If this action saves your weekend, [give the project a star](https://shouldideploy.today)!
- [API docs](https://github.com/baires/shouldideploy#api) — full list of accepted parameters.
