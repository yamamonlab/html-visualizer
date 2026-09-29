# Releasing HTML Visualizer

This repository contains only HTML Visualizer. Tags `vX.Y.Z` are the only semantic version source of truth. (Until 2026-09-29 the Skill lived in `yamamonlab/biz-terrace-ai-skills` under `skills/html-visualizer/` with `html-visualizer-vX.Y.Z` tags.)

## Release states

- **VALIDATED** — deterministic repository checks pass.
- **EVALUATED** — representative model-output comparisons have also been performed and recorded.

A release must be VALIDATED. EVALUATED is strongly recommended for minor and major releases, but the two states must never be conflated.

## Versioning

Use semantic versioning:

- **PATCH** — contradiction fixes, wording clarifications, accessibility fixes, validator fixes, or equivalent behavior-preserving corrections.
- **MINOR** — backward-compatible new capability, renderer support, diagram type, or evaluation coverage.
- **MAJOR** — intentional breaking changes to output contracts, mode semantics, evidence semantics, or routing boundaries.

## Release procedure

1. Merge changes to `main` through a pull request.
2. Confirm `node scripts/validate.mjs` passes in CI.
3. For behavior changes, run representative model-output evaluation and record the result.
4. Update `CHANGELOG.md`.
5. Create an annotated release tag such as `v2.0.0`.
6. Publish release notes that distinguish deterministic validation from model evaluation.
7. Downstream consumers should pin a tag or commit rather than following `main` in production or event materials.

## Event usage

Participant-facing links point to the repository top (`https://github.com/yamamonlab/html-visualizer`), so people always get the latest version. Record what an event actually used with an annotated tag such as `bizterrace-2026-09-29`, and cite that tag only where reproducibility matters (expected outputs, evaluation records).
