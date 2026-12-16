# rocuevas9511/workflows

Central **public** repository of reusable GitHub Actions workflows (`workflow_call`), SHA- and digest-pinned so private repos can call them with minimal boilerplate and updates happen in one place.

## Reusable Security Workflow (`security.yml`)

Runs Gitleaks (full git history, redacted) and Semgrep CE (`p/default` + `p/owasp-top-ten`, OSS, no login).

### Caller template (`.github/workflows/security.yml`)

```yaml
name: Security (Gitleaks + Semgrep CE)

on:
  push:
    branches: [main, master]
  pull_request:

permissions:
  contents: read

jobs:
  security:
    uses: rocuevas9511/workflows/.github/workflows/security.yml@<COMMIT_SHA> # v1
```

Optional inputs:
- `semgrep-error` (`boolean`, default `true`): set `false` to run Semgrep in report-only mode while cleaning up existing findings.
- `semgrep-exclude-rules` (`string`, default `""`): space-separated Semgrep rule IDs to exclude.

## Updating pinned digests

Update `actions/checkout`, `ghcr.io/gitleaks/gitleaks`, and `mirror.gcr.io/semgrep/semgrep` digests in `.github/workflows/security.yml`, verify with `uvx zizmor .github/workflows`, commit, and update the `v1` tag / caller SHA.
