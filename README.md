# Reproducible code for HRV-FormerXAI

This package reproduces the experiments reported in *Interpretable
Cross-Subject Stress Recognition from ECG-Derived HRV via Attention-SHAP
Co-Attribution*.

The package contains the exact preprocessing, feature extraction, model,
training, transfer, attribution, statistical analysis, quality assurance, and
figure-generation code used for the archived results. It contains no server
credentials, private data, or manually entered prediction files.

## Scope

The evaluation covers three public datasets, five random seeds, five models,
leave-one-subject-out evaluation with a subject-disjoint validation
participant, cross-dataset transfer, attribution agreement, insertion/deletion
perturbation, randomly initialized controls, cross-seed controls, and SHAP
background-size sensitivity.

See [DATASETS.md](DATASETS.md) for download locations and the required raw-data
layout. See [EXPECTED_RESULTS.md](EXPECTED_RESULTS.md) for the archived result
summary and interpretation boundaries.

## Validated platform

- Ubuntu 22.04
- Python 3.12.3
- PyTorch 2.8.0 with CUDA 12.8
- Four NVIDIA RTX 6000D GPUs
- 22 CPU cores and 110 GB RAM

The full package snapshot from the archived run is stored in
`environment_reference.txt`.

Final summary tables and the QA manifest from the archived run are included in
`reference_outputs/`. They allow regenerated summaries to be compared without
redistributing the raw public datasets or the full checkpoint archive.

## Installation

Create and activate an isolated Python 3.12 environment, then run:

```bash
chmod +x install_environment.sh
./install_environment.sh
```

For a CUDA 12.8 installation, PyTorch may alternatively be installed from its
official CUDA index before running the remaining installation steps:

```bash
python3 -m pip install torch==2.8.0 --index-url https://download.pytorch.org/whl/cu128
```

The installer runs `verify_setup.py`, which checks required imports, the 22 HRV
features, and the 142,458 trainable parameters of HRV-FormerXAI.

## Full reproduction

Place the public archives under one directory using the layout in
`DATASETS.md`. From this code directory, run:

```bash
chmod +x run_all_real.sh run_attribution_followup.sh run_finalize_results.sh
DATA_ROOT=/absolute/path/to/stress_raw \
WORK_ROOT="$PWD" \
PYTHON_BIN=python3 \
N_GPUS=4 \
CPU_JOBS_PER_SHARD=6 \
./run_all_real.sh
```

`run_all_real.sh` performs the complete pipeline. It preprocesses all datasets,
runs every model and protocol, executes the transfer experiments, computes the
attribution controls, blocks finalization until every expected result cell is
present, and then creates statistical summaries, a QA manifest, an environment
snapshot, and publication figures.

The default parallel configuration matches the archived four-GPU run. `N_GPUS`
also controls the number of CPU result shards. At least three visible GPUs are
required by the transfer stage of the current orchestration script. Individual
Python programs can be launched separately when fewer GPUs are available.

## Output structure

```text
cache_baseline/                 Derived participant-level HRV epochs
runs_baseline/
├── ecg_loso/                   Primary WESAD and SWELL-KW predictions
├── within_wesad/               WESAD-only predictions
├── within_swell/               SWELL-KW-only predictions
├── within_nurse/               Nurse-only predictions
├── merged_46/                  Heterogeneous merged predictions
├── transfer/                   Cross-dataset transfer predictions
├── ecg_attribution/            Attention and DeepLIFT-SHAP outputs
├── randomized_attribution/     Randomly initialized controls
├── background_10/              Ten-background sensitivity outputs
├── background_50/              Fifty-background sensitivity outputs
├── *_summary/                  Statistical summaries
├── figures/                    Regenerated publication figures
├── qa_manifest.json            Dataset, result-count, and hash audit
├── environment_freeze.txt      Installed package snapshot
└── FINALIZED_UTC.txt            Finalization timestamp
```

Prediction files retain the held participant, validation participant, seed,
targets, probabilities, and validation-selected threshold. HRV-FormerXAI
checkpoint files retain the trained model state required for attribution.

## Protocol safeguards

- HRV features are computed from 60-second windows at a 10-second stride.
- Each model epoch contains 12 successive windows and spans 170 seconds.
- Participant normalization uses only explicitly designated baseline epochs.
- The held participant's target labels are not used for fitting, early
  stopping, or threshold selection.
- One same-dataset participant from the outer training set is selected
  deterministically for validation.
- All reported comparisons use identical held-participant partitions.
- Finalization stops until all declared result cells are present.

## File map

- `hrv_features.py`: exact 22-feature HRV implementation.
- `real_data.py`: raw parsing, artifact correction, label mapping, calibration,
  participant eligibility, and epoch construction.
- `real_models.py`: HRV-FormerXAI, 1-D CNN, and LSTM definitions.
- `real_train.py`: LOSO training with a subject-disjoint validation participant
  for neural models.
- `real_tabular.py`: matched random-forest and XGBoost baselines.
- `real_transfer.py`: cross-dataset transfer evaluation.
- `real_attribution.py`: attention back-projection, DeepLIFT-SHAP, AAM, and
  insertion/deletion AUC.
- `real_summarize.py`: pooled metrics and participant-paired Holm tests.
- `real_summarize_attribution.py`: attribution and control summaries.
- `real_summarize_auxiliary.py`: transfer and background sensitivity summaries.
- `real_qa.py`: environment, cache, result-count, and raw-file hash audit.
- `make_real_figures.py`: compact six-figure result set generated only from
  archived output files.
- `make_submission_figures.py`: complete 16-figure submission set. The two
  method schematics encode the implemented protocol; all fourteen result
  figures are computed directly from archived CSV or NPZ outputs, with no
  placeholder metrics.
- `audit_bib.py`: DOI and title-matching audit for the manuscript bibliography.
- `config_real.yaml`: machine-readable protocol specification.
- `run_all_real.sh`: complete orchestration entry point.

## Integrity and limitations

Overlapping epochs increase the number of predictions but not the number of
independent participants. The three datasets differ in sensors, signal
representations, task contexts, and stress definitions. Their labels are not
treated as measurement-equivalent. Attribution agreement is reported with
controls and is not interpreted as causal or clinical validation.
