# AGENTS.md

## Project goal

This project reconstructs ECG signals from overnight BCG signals using BCG signals and deep learning models.

## Rules for Codex

- Do not change train/validation/test split logic without explicit approval.
- Do not introduce data leakage.
- Do not hard-code absolute local paths.
- Do not commit raw data, processed data, model weights, or experiment outputs.
- Prefer small, reviewable changes.
- Add or update tests when changing data processing, model code, training code, or evaluation code.

## Validation

Before finishing a coding task, check:

- `git diff`
- relevant tests
- whether tensor shapes are correct
- whether data leakage may occur