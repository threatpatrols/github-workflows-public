# Changelog

All notable changes to `threatpatrols/github-workflows-public` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this repository adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Initial Threat Patrols `v1.0.0` baseline of shared, 40-char SHA-pinned reusable GitHub Actions workflows:
  - Container workflows (`container-publish.yml`, `container-dockerhub-description.yml`)
  - Python workflows (`python-test.yml`, `python-build.yml`, `python-release.yml`, `python-publish.yml`)
  - Rust workflows (`rust-ci.yml`, `security-rust.yml`)
  - Security workflows (`security-python.yml`, `security-rust.yml`)
  - Zensical documentation workflows (`docs-zensical-build.yml`, `docs-zensical.yml`)
  - Self-CI meta workflows (`meta-validate.yml`, `meta-release.yml`, `meta-docs.yml`)
