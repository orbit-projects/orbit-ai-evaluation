# Orbit AI Evaluation

Experimental repository for future AI evaluation utilities.

## Scope

No evaluation functionality is implemented or supported yet. The source package currently exports only its version string; it does not provide evaluators, datasets, scoring, regression workflows, or benchmarks.

## Architecture

See [the architecture guide](docs/architecture.md) for the deferred scope and intended ownership boundary.

## Status

This repository is pre-alpha and has no public evaluation API. Do not add it as a runtime
dependency until a supported implementation is available.

## Installation

The development environment supports Python 3.11 through 3.14. Install the development extra from
this repository when changing its metadata or documentation:

```bash
python -m pip install -e '.[dev]'
```

## Development

Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [development guide](docs/development.md) before
making changes. Use deterministic local tests by default. Provider calls, model downloads, paid
APIs, and external services must remain opt-in.

## Security and license

Report vulnerabilities using [SECURITY.md](SECURITY.md). This project is licensed under Apache-2.0; see [LICENSE](LICENSE).
