# Rust Workflows

Reusable workflows for Threat Patrols Rust CLI and library repositories (`arpwitch`, `patchng`, and future Rust projects).

## `rust-ci.yml`

Runs Linux formatting, Clippy, build/test, optional host smoke test, optional binary artifact upload, and an optional macOS matrix job (`clippy`, `cargo test --locked`, release build, and optional macOS smoke command).

### Caller Example

```yaml
name: CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

permissions: {}

jobs:
  ci:
    uses: threatpatrols/github-workflows-public/.github/workflows/rust-ci.yml@<40-char-sha> # v1.0.0
    permissions:
      contents: read
    with:
      binary_name: "patchng"
      use_make_targets: true
      run_smoke: true
      run_info: true
```

### Inputs

| Input | Type | Default | Description |
| --- | --- | --- | --- |
| `binary_name` | `string` | `""` | Binary filename produced by build; when set, uploaded as `<binary_name>-linux-amd64` artifact. |
| `use_make_targets` | `boolean` | `true` | Run `make fmt-check`, `make clippy`, `make build`, optional `make smoke` / `make info`. Set `false` for pure `cargo` mode. |
| `run_smoke` | `boolean` | `true` | Run `make smoke` in Make mode. |
| `run_info` | `boolean` | `true` | Run `make info` in Make mode. |
| `artifact_path` | `string` | `""` | Explicit artifact path (defaults to `./<binary_name>`). |
| `artifact_retention_days` | `number` | `14` | Artifact retention days on Linux binary upload. |
| `run_macos` | `boolean` | `false` | Run clippy, tests, and release build on `macos-latest`. |
| `macos_smoke_command` | `string` | `""` | Optional bash smoke command after macOS release build. |

### Cargo Mode + macOS Example

For repositories without `Makefile` targets (or to add a macOS matrix job):

```yaml
jobs:
  ci:
    uses: threatpatrols/github-workflows-public/.github/workflows/rust-ci.yml@<40-char-sha> # v1.0.0
    permissions:
      contents: read
    with:
      binary_name: "my-tool"
      use_make_targets: false
      run_macos: true
      macos_smoke_command: "./target/release/my-tool --version"
```

## `security-rust.yml`

Runs `cargo-deny` (`check advisories licenses sources`, requires `deny.toml`), `actionlint`, Trivy filesystem vulnerability scanning, and OSSF Scorecard (non-PR events). See [Security Workflows — `security-rust.yml`](security-workflows.md#security-rustyml) for the full inputs reference and job permissions breakdown.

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
