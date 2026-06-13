# Data Contract

## Purpose

This document defines the data boundaries and leakage-prevention rules for the
BCG-to-ECG reconstruction project. Implementations must preserve these rules
unless a reviewed change explicitly updates this contract.

## Identifiers

- `subject_id` uniquely identifies one person across all available recordings.
  Every recording and derived window from the same person must retain the same
  `subject_id`.
- `record_id`, also called `overnight_record`, uniquely identifies one overnight
  recording session for a subject. A subject may have one or more overnight
  records.
- Each BCG record must map one-to-one to its aligned ECG target record through
  the same `subject_id` and `record_id`. The mapping must be explicit in the
  manifest; it must not depend only on directory ordering or implicit filename
  sorting.

## Manifest

The manifest is a lightweight metadata index. It may contain identifiers,
relative file references, sampling rates, channel descriptions, durations,
alignment metadata, split labels, and lightweight quality-control results.

The manifest must not contain full overnight signal arrays or other large signal
payloads. File references must be relative to a configured data root rather
than hard-coded local absolute paths.

## Splitting And Leakage Prevention

- The default train/validation/test split granularity is subject-level.
- All records and all derived windows belonging to one `subject_id` must remain
  in exactly one of train, validation, or test.
- Subject-level splitting must happen before window generation. It is forbidden
  to generate all windows first and then randomly split those windows.
- Normalization statistics, filter parameters, quality-control thresholds, and
  any other data-dependent preprocessing choices must be fitted or determined
  using the training set only.
- Validation data may be used for model selection and tuning, but must not be
  used to fit training-set preprocessing statistics.
- The test set is reserved for final evaluation only. It must not be used for
  model selection, threshold tuning, preprocessing decisions, or early stopping.

Any exception to subject-level splitting requires explicit approval, a
documented scientific justification, and tests demonstrating that no subject or
record leakage occurs.

## Signal Pairing And Tensor Shape

Each BCG input window and ECG target window must come from the same aligned
`subject_id`, `record_id`, and time interval. Implementations must validate
alignment and sample counts before using a pair.

The canonical BCG and ECG tensor shape is:

```text
[batch, channels, samples]
```

Code that temporarily uses another layout must convert back at a clearly
documented boundary and test the resulting shape.

## Git And Artifact Policy

Do not commit:

- raw or processed signal data;
- subject-level diagnostic or sensitive information;
- model weights or exported models;
- experiment outputs, logs, checkpoints, or tracking-tool state;
- manifests containing full overnight signal content.

Only lightweight, non-sensitive metadata that is necessary for reproducibility
may be committed. Before committing a manifest, confirm that it contains no raw
signals, sensitive diagnostic information, or hard-coded local absolute paths.
