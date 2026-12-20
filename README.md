# rocuevas9511/workflows

Central **public** repository of reusable GitHub Actions workflows (`workflow_call`), SHA- and digest-pinned so private repos can call them with minimal boilerplate and updates happen in one place.

## Reusable Security Workflow (`security.yml`)

Runs Gitleaks (full git history, redacted) and Semgrep CE (`p/default` + `p/owasp-top-ten`, OSS, no login). Both scans run in a single job (`scan`) on one runner.

### Caller template (`.github/workflows/security.yml`)

```yaml
name: Security (Gitleaks + Semgrep CE)

on:
  pull_request:
  schedule:
    - cron: "0 6 * * 1"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
  cancel-in-progress: true

jobs:
  security:
    uses: rocuevas9511/workflows/.github/workflows/security.yml@<COMMIT_SHA> # v1
```

Optional inputs:
- `semgrep-error` (`boolean`, default `true`): set `false` to run Semgrep in report-only mode while cleaning up existing findings.
- `semgrep-exclude-rules` (`string`, default `""`): space-separated Semgrep rule IDs to exclude.

## Renovate Preset (`default.json`)

Caller repos can inherit this repo's shared Renovate preset to keep GitHub Actions SHA-pinned and auto-merge `rocuevas9511/workflows` bumps once CI passes:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>rocuevas9511/workflows"]
}
```

## Updating pinned digests

Open a PR updating `actions/checkout`, `ghcr.io/gitleaks/gitleaks`, or `mirror.gcr.io/semgrep/semgrep` digests in `.github/workflows/security.yml`. `validate.yml` runs `zizmor`, `actionlint`, and a live smoke test of `security.yml` before merge. After merging to `main`, move the `v1` tag (`git tag -f v1 && git push origin +refs/tags/v1:refs/tags/v1`); Renovate will roll out the new SHA to caller repos automatically.
