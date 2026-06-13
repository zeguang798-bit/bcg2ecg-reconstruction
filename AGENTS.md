# AGENTS.md

## Project goal

This project reconstructs ECG signals from overnight BCG signals using BCG signals and deep learning models.

## Rules for Codex

- Do not change train/validation/test split logic without explicit approval.
- Do not introduce data leakage.
- Use subject-level train/validation/test splits by default.
- Never create windows first and then randomly split those windows.
- Keep every record and derived window from the same subject in exactly one split.
- Fit or determine normalization statistics, filter parameters, quality-control
  thresholds, and other data-dependent preprocessing choices from the training
  set only.
- Use the test set only for final evaluation, never for model selection or
  preprocessing decisions.
- Do not hard-code absolute local paths.
- Do not commit raw data, processed data, model weights, or experiment outputs.
- Do not use `Dataset/Code/` as a formal source directory. Refactor reusable
  legacy logic into `src/bcg2ecg/`.
- Prefer small, reviewable changes.
- Add or update tests when changing data splits, windowing, preprocessing,
  evaluation metrics, model code, or training code.
- Follow the definitions and leakage-prevention rules in `docs/data_contract.md`.

## Validation

Before finishing every task:

- `git diff`
- relevant tests
- whether tensor shapes are correct
- whether data leakage may occur
- explain remaining risks and any validation that was not run
