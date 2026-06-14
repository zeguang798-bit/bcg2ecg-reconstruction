# Review of Previous Exploration

## Status And Scope

The previous exploration was completed before the current `AGENTS.md` and
`docs/data_contract.md` were established. Its methods, parameters, and reported
results have not been validated under the current data contract. They must be
treated as exploratory evidence and design hypotheses, not as formal project
performance conclusions.

This review is based only on the written exploration summary. The previous
scripts, reports, generated data, model weights, and experiment outputs were not
inspected. No statement in this document verifies their implementation or
results.

## Reusable Design Conclusions

The following conclusions are suitable for guiding new implementation and
evaluation design:

- Use BCG timestamps as the authoritative target-window time axis and align ECG
  by timestamp rather than sample index alone.
- Detect timestamp gaps and exclude or explicitly mark affected intervals.
- Perform subject-level splitting before generating windows. Keep all records
  and overlapping windows from one subject in exactly one split.
- Fit normalization statistics, quality thresholds, filters with
  data-dependent parameters, and learned quality models using training subjects
  only.
- Reserve the test set for final evaluation. Use validation subjects for model
  selection and tuning.
- When an SQA model selects data for a downstream model, use out-of-fold SQA
  scores for the downstream training samples.
- Evaluate BCG peak timing with one-to-one ECG/BCG peak matching. Average heart
  rate error alone is insufficient.
- Report macro-subject metrics and coverage alongside pooled metrics.
- Separate deployable BCG-only results from oracle timing, oracle shift, oracle
  state, or ECG-assisted upper bounds.
- Treat invalid-reference regions and motion-artifact regions separately rather
  than accepting them as ordinary training targets.
- Prefer a timing-first investigation: quality assessment and abstention,
  uncertainty-aware R-peak timing, then waveform synthesis.

Previous exploration suggests that preserving signed BCG morphology and
explicit periodicity information may be useful. It also suggests that uncertain
absolute timing may limit direct waveform reconstruction. Both observations
remain hypotheses that require leakage-free validation.

## Baseline Starting Parameters

The following values are reasonable initial configuration candidates because
they support a small, testable baseline. They are not validated optimal values:

| Item | Initial candidate |
| --- | --- |
| Target window length | 10 seconds |
| Window step | 5 seconds |
| Target sampling rate | 125 Hz |
| Samples per target window | 1,250 |
| Minimum valid coverage | 0.80 |
| Optional long-context input | 30 seconds |
| Canonical tensor layout | `[batch, channels, samples]` |
| Candidate BCG cardiac band | 3-12 Hz |
| Candidate ECG QRS reference band | 8-30 Hz |

Candidate preprocessing comparisons may include:

- a single filtered BCG channel;
- signed broadband, signed cardiac-band, and derivative BCG channels;
- per-window robust normalization using median and MAD;
- a simple BCG-only periodicity SQA baseline.

Initial evaluation should use simple, transparent baselines before introducing
complex sequence, distillation, or state-conditioned models.

## High-Risk Issues

### Leakage And Evaluation Contamination

- Historical heldout subjects may have been reused for epoch selection,
  threshold tuning, or repeated method decisions, so they cannot be assumed to
  be an untouched final test set.
- Subject-level splitting and split-before-windowing were not verified for every
  previous experiment.
- Overlapping windows may have crossed evaluation boundaries or inflated the
  apparent amount of independent evidence.
- SQA scores used by downstream models may not always have been generated out
  of fold.
- Preprocessing parameters, decoder calibration, quality thresholds, and model
  selection may have used validation or heldout information.

### Reference And Preprocessing Risks

- ECG reference peaks were internally constructed and have not been
  independently validated under the current workflow.
- Timestamp alignment, clock-offset correction, gap handling, and
  invalid-reference handling require explicit tests.
- Full-record normalization may use future information and may be unsuitable
  for prospective or real-time deployment.
- Global quality thresholds may not transfer across subjects.
- Old processed artifacts cannot be assumed to preserve correct subject IDs,
  timestamps, split provenance, or preprocessing provenance.

### Interpretation Risks

- Oracle-aligned or ECG-assisted results are upper bounds, not deployable
  performance.
- Low heart-rate error does not demonstrate accurate beat-to-beat R-peak
  timing.
- Shifted waveform similarity does not demonstrate accurate absolute ECG phase.
- Pooled metrics may be dominated by subjects with many usable windows.
- Subjects with few usable windows may produce unstable subject-level metrics.
- Historical results may depend on undeclared environment, seed, configuration,
  or model-selection differences.

No historical metric should be promoted to a formal project result until it is
reproduced under the current data contract and evaluation protocol.

## Content That Must Be Revalidated

### Data And Reference Construction

- BCG and ECG records map one-to-one through explicit `subject_id` and
  `record_id` metadata.
- BCG timestamps, ECG timestamps, internal gaps, and clock discontinuities are
  handled correctly.
- ECG interpolation or alignment to the BCG time axis preserves target timing.
- Heartbeat annotations and three-lead ECG evidence produce reliable reference
  R peaks.
- Invalid-reference and motion-artifact rules are deterministic, documented,
  and tested.

### Leakage Controls

- Subject-level split occurs before window generation.
- Every subject and every overlapping window belongs to only one split.
- All data-dependent preprocessing is fitted inside the training partition or
  training fold.
- SQA-selected downstream training data uses out-of-fold SQA predictions.
- Validation data alone controls model selection and tuning.
- The final test set remains untouched until final evaluation.

### Parameters And Methods

- Window length, step, valid-coverage threshold, and optional long context.
- Filter bands and normalization strategy.
- Signed multiband inputs versus simpler BCG representations.
- Periodicity-based SQA and any quality-selection operating point.
- Peak-heatmap, cross-modal distillation, state-conditioned timing, and direct
  waveform reconstruction approaches.
- Timing-first waveform synthesis using only deployable predicted timing.

### Metrics And Claims

- One-to-one peak matching behavior and matching tolerance.
- Per-subject and macro-subject timing metrics.
- Correlation and PRD measured without oracle alignment.
- Accuracy-versus-coverage behavior for SQA and abstention.
- Clear separation of deployable, calibration-assisted, and oracle results.
- Final claims on an untouched subject-level test set.

## Impact On The Project Skeleton

The next project skeleton should establish data and evaluation boundaries before
adding complex models. Recommended module responsibilities are:

```text
src/bcg2ecg/
  data/
    manifest.py          # Lightweight metadata and explicit record pairing
    splits.py            # Deterministic subject-level splits
    alignment.py         # Timestamp alignment and gap handling
    reference.py         # ECG reference construction
    preprocessing.py     # Explicit fit/transform boundaries
    quality.py           # Quality and invalid-region rules
    windowing.py         # Window generation after splitting
  evaluation/
    peak_matching.py     # One-to-one event matching
    metrics.py           # Per-subject, macro, pooled, and coverage metrics
    protocol.py          # Separation of deployable and oracle evaluation
  utils/
    reproducibility.py   # Seeds and run provenance
```

The first tests should verify:

- no subject overlap between splits;
- no window generation before split assignment;
- no overlapping windows crossing splits;
- correct timestamp alignment and gap exclusion;
- preprocessing fit uses training data only;
- deterministic one-to-one peak matching;
- correct macro-subject aggregation;
- out-of-fold SQA requirements;
- oracle metrics cannot be reported as deployable metrics.

Old exploration code should not be copied into `src/bcg2ecg/`. Any useful idea
must be reimplemented against the current interfaces, data contract, and tests.

## Key Decisions Requiring User Confirmation

1. Will deployment process a complete overnight BCG record offline, or must it
   support prospective or real-time processing? This determines whether any
   full-record operation is acceptable.
2. May the deployable system use a short personal ECG calibration period, or
   must inference remain entirely BCG-only?
3. Should the first formal evaluation use a fixed subject-level
   train/validation/test split, nested subject-level cross-validation, or both?
4. What annotation or review process is available to independently validate the
   constructed ECG R-peak reference?
5. Which primary endpoint should guide early development: absolute R-peak
   timing, ECG waveform similarity, rhythm utility, or a defined combination?
