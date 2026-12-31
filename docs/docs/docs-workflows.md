# Docs Workflows

Reusable [Zensical](https://github.com/zensical/zensical) documentation build and GitHub Pages deployment workflows using isolated `uv` environments:

- **`.github/workflows/docs-zensical-build.yml`** — Read-only build verification (`permissions: contents: read`). Safe for build-only callers, pre-release repositories, and pull requests from forks.
- **`.github/workflows/docs-zensical.yml`** — Single-build Zensical (`zensical build --clean --strict`) and GitHub Pages artifact deployment via `actions/configure-pages`, `actions/upload-pages-artifact`, and `actions/deploy-pages` (`permissions: contents: read`, `pages: write`, `id-token: write` — no `contents: write` or `gh-pages` branch required).

## Caller Examples

### Build + Deploy to GitHub Pages (Fork-PR Safe)

Split read-only pull request verification (`docs-zensical-build.yml`) from Pages deployment (`docs-zensical.yml`) so fork pull requests pass cleanly while pushes to `main` deploy to GitHub Pages via OIDC:

```yaml
name: Docs

on:
  push:
    branches: ["main"]
    paths:
      - "docs/**"
      - "README.md"
      - ".github/workflows/docs.yml"
  pull_request:
    branches: ["main"]
    paths:
      - "docs/**"
      - "README.md"
      - ".github/workflows/docs.yml"
  workflow_dispatch:

permissions: {}

jobs:
  docs-build:
    if: github.event_name == 'pull_request'
    uses: threatpatrols/github-workflows-public/.github/workflows/docs-zensical-build.yml@<40-char-sha> # v1.0.0
    permissions:
      contents: read

  docs-deploy:
    if: github.event_name == 'push' || github.event_name == 'workflow_dispatch'
    uses: threatpatrols/github-workflows-public/.github/workflows/docs-zensical.yml@<40-char-sha> # v1.0.0
    permissions:
      contents: read
      pages: write
      id-token: write
    with:
      deploy: true
    # secrets:
    #   GOOGLE_ANALYTICS_KEY: ${{ secrets.GOOGLE_ANALYTICS_KEY }}
```

> **Note:** `docs-zensical.yml` builds the site **once** in `build` (`contents: read`), uploads `${{ inputs.docs_dir }}/site` via `actions/upload-pages-artifact`, and deploys the artifact in `deploy` (`pages: write`, `id-token: write`). Because `deploy` declares `pages: write` and `id-token: write`, GitHub Actions requires callers of `docs-zensical.yml` to grant those permissions even when `deploy: false`; use `docs-zensical-build.yml` for read-only callers and fork PRs.

### Build-Only (Pre-Release Repositories & Fork PRs)

Use `docs-zensical-build.yml` when you only need `contents: read` (no GitHub Pages deployment):

```yaml
name: Docs

on:
  push:
    branches: ["main"]
    paths:
      - "docs/**"
      - "README.md"
      - ".github/workflows/docs.yml"
  pull_request:
    branches: ["main"]
    paths:
      - "docs/**"
      - "README.md"
      - ".github/workflows/docs.yml"
  workflow_dispatch:

permissions: {}

jobs:
  docs:
    uses: threatpatrols/github-workflows-public/.github/workflows/docs-zensical-build.yml@<40-char-sha> # v1.0.0
    permissions:
      contents: read
```

## Inputs (`docs-zensical.yml` & `docs-zensical-build.yml`)

| Input | Workflows | Type | Default | Description |
| --- | --- | --- | --- | --- |
| `docs_dir` | Both | `string` | `"docs"` | Relative path to the Zensical `uv` project directory |
| `python_version` | Both | `string` | `"3.12"` | Python version used to build the site |
| `strict` | Both | `boolean` | `true` | Run `zensical build --clean` with `--strict` |
| `deploy` | `docs-zensical.yml` | `boolean` | `false` | Upload Pages artifact and deploy via `actions/deploy-pages` |
| `deploy_environment` | `docs-zensical.yml` | `string` | `"github-pages"` | GitHub Environment name for the deploy job |

## Secrets

| Secret | Required | Description |
| --- | --- | --- |
| `GOOGLE_ANALYTICS_KEY` | No | When non-empty, injected at build time via a temporary `zensical.toml` overlay (`[project.extra.analytics]` with `provider = "google"`) and cleaned up immediately on exit |

## Expected Repository Layout

```text
docs/
├── zensical.toml
├── pyproject.toml
├── uv.lock
└── docs/
    ├── index.md
    └── assets/
        ├── css/extra.css
        └── img/logo.svg
```

Ensure `.gitignore` ignores both `docs/site/` and `docs/.cache/`.

Recommended lean `docs/pyproject.toml`:

```toml
[project]
name = "<repo>-docs"
version = "0.1.0"
description = "<Title> Documentation"
requires-python = ">=3.12, <4"
dependencies = [
    "zensical>=0.1.5",
]

[tool.uv]
exclude-newer = "14 days ago"
```

## GitHub Pages Setup

In the caller repository, configure **Settings → Pages → Build and deployment → Source** to **GitHub Actions** (no `gh-pages` branch is needed), and ensure the `github-pages` environment (or custom `deploy_environment`) allows deployments from `main`.
