# Security Workflows

Reusable security scanning workflows with least-privilege permissions and full 40-character SHA pinning.

## `security-python.yml`

Runs three independent security checks for Python repositories:

1. `dependency-scan` (`contents: read`): Trivy filesystem vulnerability scan (`CRITICAL,HIGH`, fails build by default).
2. `codeql` (`actions: read`, `contents: read`, `security-events: write`): CodeQL Python static analysis.
3. `scorecard` (`contents: read`, `id-token: write`, `security-events: write`): OSSF Scorecard on non-PR events (`persist-credentials: false`, SARIF upload).

### Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `trivy_severity` | `string` | `"CRITICAL,HIGH"` | Comma-separated Trivy severity filter |
| `trivy_exit_code` | `string` | `"1"` | Exit code when Trivy detects matching vulnerabilities |
| `run_trivy` | `boolean` | `true` | Enable Trivy filesystem scan |
| `run_codeql` | `boolean` | `true` | Enable CodeQL Python scan |
| `run_scorecard` | `boolean` | `true` | Enable OSSF Scorecard on non-PR events |
| `scorecard_publish_results` | `boolean` | `true` | Publish Scorecard results to OpenSSF public API |

### Caller Example

```yaml
name: security

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  schedule:
    - cron: "0 5 * * 1"
  workflow_dispatch:

permissions: {}

jobs:
  security:
    uses: threatpatrols/github-workflows-public/.github/workflows/security-python.yml@<40-char-sha> # v1.0.0
    permissions:
      actions: read
      contents: read
      id-token: write
      security-events: write
```

## `security-rust.yml`

Runs four independent security checks for Rust repositories:

1. `cargo-deny` (`contents: read`): Runs `cargo-deny` advisories, licenses, and sources checks (requires a `deny.toml` in the caller repository when `run_cargo_deny: true`).
2. `actionlint` (`contents: read`): Lints repository GitHub Actions workflow files.
3. `dependency-scan` (`contents: read`): Trivy filesystem vulnerability scan (`CRITICAL,HIGH`, fails build by default).
4. `scorecard` (`contents: read`, `id-token: write`, `security-events: write`): OSSF Scorecard on non-PR events (`persist-credentials: false`, SARIF upload).

### Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `run_cargo_deny` | `boolean` | `true` | Run `cargo-deny` advisories, licenses, and sources check (requires `deny.toml`) |
| `cargo_deny_command` | `string` | `"check advisories licenses sources"` | Arguments passed to `cargo-deny` |
| `run_actionlint` | `boolean` | `true` | Lint repository GitHub Actions workflows with `actionlint` |
| `run_trivy` | `boolean` | `true` | Enable Trivy filesystem vulnerability scan |
| `trivy_severity` | `string` | `"CRITICAL,HIGH"` | Comma-separated Trivy severity filter |
| `trivy_exit_code` | `string` | `"1"` | Exit code when Trivy detects matching vulnerabilities |
| `run_scorecard` | `boolean` | `true` | Enable OSSF Scorecard on non-PR events |
| `scorecard_publish_results` | `boolean` | `true` | Publish Scorecard results to OpenSSF public API |

### Caller Example

```yaml
name: security

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  schedule:
    - cron: "0 5 * * 1"
  workflow_dispatch:

permissions: {}

jobs:
  security:
    uses: threatpatrols/github-workflows-public/.github/workflows/security-rust.yml@<40-char-sha> # v1.0.0
    permissions:
      contents: read
      id-token: write
      security-events: write
    with:
      run_cargo_deny: true
```
