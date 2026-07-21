# HGPS MT-EXO Digital Modeling

Reproducible source data and analysis code supporting patient-anchored,
posterior-conditioned state-space modeling and virtual target-trial analyses
in Hutchinson–Gilford progeria syndrome (HGPS).

## Archived release

The definitive archived computational package is available from Zenodo.

- Version: 1.1.0
- DOI: https://doi.org/10.5281/zenodo.21441255

## Computational framework

The scientific estimands and treatment-effect-blind model-selection rules
were inherited from V46.8.6-HF1. Execution, verification, validation,
uncertainty quantification, and cluster-aware output generation were
performed using the V46.9.0 computational layer.

## Reproducibility

- Base random seed: 20260712
- Model-initialization seeds: 1576049766, 948584124, 1771841343, 1932295410, and 1569514248
- Common global candidate checkpoint: epoch 30
- Final checkpoint construction: arithmetic weight averaging across epochs 26–30
- Trainable parameters per selected checkpoint: 2,838,181
- Python: 3.11
- CUDA: 12.8
- GPU used for the archived execution: NVIDIA GeForce RTX 5090

Evaluation-profile banks, posterior-draw order, and stochastic streams were
shared across model members; only model initialization differed.

## Repository contents

This repository is intended to provide the maintained, human-readable source
code, configuration files, reproducibility documentation, validation
utilities, and non-sensitive example inputs associated with the archived
computational package.

The immutable version-locked package and audited outputs are preserved in
Zenodo version 1.1.0.

## Data availability

Patient-derived raw clinical data and other restricted materials are not
included in this public repository. The deposited materials contain no
directly identifiable patient information.

Access to restricted patient-derived data is subject to institutional review
board approval, applicable informed-consent conditions, and safeguards
against re-identification in the context of an ultra-rare disease.

## License

Software components in this repository are licensed under the MIT License.

Documentation, non-sensitive synthetic inputs, source-data tables, provenance
records, and non-code outputs included in the corresponding Zenodo archive are
licensed under the Creative Commons Attribution 4.0 International License
where specified.

Third-party software and dependencies remain subject to their respective
original licenses.

## Citation

Please cite the archived Zenodo release:

Lee, Sang Hun. *Patient-Anchored Posterior-Conditioned Computational Framework
for Hutchinson–Gilford Progeria Syndrome Virtual-Cohort Analysis*. Version
1.1.0. Zenodo. https://doi.org/10.5281/zenodo.21441255
