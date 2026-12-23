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

## Reusable Lint Workflow (`lint.yml`)

Runs ruff on Python and biome on TS/JS in a single job, skipping a language the repo doesn't use. Callers use the same template as above, with `lint.yml` in the `uses:` line and `push` to the default branch added if wanted.

- **Blocking (ruff):** `E9`, `F`, `RUF100` (dead `noqa`), `PGH003`/`PGH004` (blanket `type: ignore`/`noqa`).
- **Blocking (biome):** `noUnusedImports`, `noUnusedVariables`.
- **Report-only, in the job summary:** ruff `B`, `C4`, `SIM`, `UP`; biome recommended rules.

`RUF100` treats a `noqa` for any rule outside the blocking set (such as `E402`) as dead. Excludes and per-file ignores come from the repo's own ruff/biome config. Optional input: `lint-error` (`boolean`, default `true`); set `false` for report-only while cleaning up.

## Renovate Preset (`default.json`)

Caller repos can inherit this repo's shared Renovate preset to keep GitHub Actions SHA-pinned and auto-merge `rocuevas9511/workflows` bumps once CI passes:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>rocuevas9511/workflows"]
}
```

## Updating pinned digests

Open a PR updating `actions/checkout`, `ghcr.io/gitleaks/gitleaks`, or `mirror.gcr.io/semgrep/semgrep` digests in `.github/workflows/security.yml`, or the ruff digest and biome version + SHA-256 in `lint.yml`. `validate.yml` runs `zizmor`, `actionlint`, and live smoke tests of both workflows before merge. After merging to `main`, move the `v1` tag (`git tag -f v1 && git push origin +refs/tags/v1:refs/tags/v1`); Renovate will roll out the new SHA to caller repos automatically.
