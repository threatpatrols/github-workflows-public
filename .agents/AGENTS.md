# github-workflows-public — Repo-Local Agent Guide

> Shared engineering rules and skills live in `../agents-home/AGENTS.md` and `../agents-home/.agents/`.

## Purpose

Central public library of reusable, security-hardened GitHub Actions workflows for **Threat Patrols** (`https://github.com/threatpatrols/github-workflows-public`).

## Non-Negotiable Constraints

1. **Flat `.github/workflows/` layout:** GitHub Actions requires reusable `workflow_call` files directly under `.github/workflows/`.
2. **40-character commit SHA pinning:** Every external `uses:` reference MUST be pinned to a full 40-char SHA with a `# vX.Y.Z` comment.
3. **Minimal permissions & safe checkout:** Top-level `permissions: {}` on every workflow; `persist-credentials: false` on `actions/checkout`.
4. **Backwards-compatible inputs:** Within a major version (`v1.x`), inputs are strictly additive with backwards-compatible defaults.

## Verification Gate

```bash
make validate     # flat layout + 40-char SHA check + actionlint
make docs-build   # isolated uv Zensical --clean --strict build
```
