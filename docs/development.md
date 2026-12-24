# Development guide

This repository is pre-alpha. Its README and architecture guide describe intended evaluation and
testing capabilities; they do not establish that dataset formats, scorers, regression workflows,
or benchmark runners are implemented. Check the source, tests, and changelog before describing
available behavior.

## Environment and checks

Use Python 3.11 through 3.14. From the Orbit workspace root, install the sibling AI contracts and
this package's development tools:

```bash
python -m pip install --upgrade pip
python -m pip install 'setuptools>=84.1,<85'
python -m pip install -e ./orbit-ai -e './orbit-ai-evaluation[dev]'
```

Run the same checks as CI from `orbit-ai-evaluation`:

```bash
python -m pytest -q
python -m ruff check src tests
python -m ruff format --check src tests
python -m mypy
python -m build
pip-audit --skip-editable --progress-spinner off
```

CI runs these checks on Python 3.11, 3.12, 3.13, and 3.14. Dependency auditing excludes editable
workspace packages and audits installed non-editable dependencies.

## Evaluation and data handling

- Keep evaluation contracts provider-neutral and separate metric/scoring interfaces from provider
  adapters and runtime execution.
- Make dataset schema, versioning, split assignment, and normalization explicit. Tests and examples
  must use synthetic or approved public data, never customer prompts, outputs, or credentials.
- Keep scores reproducible: document randomness, model/provider configuration, and any
  nondeterministic factors. Use deterministic fixtures and fakes in default tests.
- Bound input size, output size, and execution time for evaluation cases. Make network access,
  model downloads, paid APIs, and live provider calls opt-in.
- Treat prompts, completions, tool results, and evaluator feedback as untrusted and potentially
  sensitive. Do not log raw content by default; report aggregates without leaking examples.
- Distinguish offline scoring and benchmark evidence from real-world quality, safety, or provider
  compatibility claims. State the dataset and execution limits of reported results.
- Update the changelog and compatibility notes when a dataset format or score contract changes.

## Release readiness

The project has not been published to PyPI. Before a release, verify documented functionality
against implementation, run the full Python matrix, build and inspect wheel and source archive
contents, and review dependency and data-handling boundaries. Do not advertise PyPI installation
until a published artifact is verified there.
