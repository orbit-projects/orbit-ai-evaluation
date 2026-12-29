# Changelog

All notable changes to `orbit-ai-evaluation` are documented here.

## [0.1.0a1] - Unreleased

### Changed

- Remove workspace-specific development install commands and current registry-status claims.
- Point package metadata source, issue, and documentation links to the Orbit Projects repository.

### Added

- Added pre-alpha evaluation development and release guidance, including dataset privacy and
  reproducibility boundaries.
- Clarified workspace installation and current PyPI status.
- Established the initial repository boundary and development policy.

### Changed

- Use the upstream Orbit AI repository in CI and allow pip-audit to skip editable workspace
  dependencies.
- Upgrade setuptools before the Python 3.11 dependency audit to avoid the runner's vulnerable
  preinstalled version.
- State that evaluation APIs are deferred, describe the version-only package accurately, and
  remove unused runtime dependencies and CI checkouts.
