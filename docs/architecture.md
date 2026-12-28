# Architecture

## Current implementation

The source package currently exports only `__version__`. It has no evaluator, dataset or fixture
format, scorer, regression workflow, benchmark runner, provider integration, or runtime dependency
on `orbit-ai`. There is no supported public evaluation API.

## Deferred scope

Deterministic evaluation, dataset handling, scoring, regression workflows, and benchmarking remain
possible future responsibilities for this repository. None is implemented by the current release
candidate. A future implementation needs an explicit versioned contract, bounded data handling,
reproducibility semantics, meaningful behavioral tests, and documentation of what its scores do and
do not establish.

Provider SDKs, credentials, network transport, and vendor error translation belong in provider
adapters if a future evaluation feature needs them. Dataset examples must use synthetic or approved
public data; prompts, completions, tool results, and evaluator feedback must be treated as
potentially sensitive and untrusted.
