# Rank 8 — Historical GAD-IDS V1 External Evaluation

This folder preserves the original V1 CIC-IDS2018 external-evaluation tables as a **historical / exploratory result set**. It must remain separate from the duplicate-aware V2 benchmark, the corrected V2 ablation, and the separate V3 evaluation.

## Evidence and provenance

The uploaded research notebook records the three original V1 CSV artifacts as `PASS` in its final research-readiness audit (Cell 400):

- `gad_ids_cicids2018_external_overall_v1.csv`
- `gad_ids_cicids2018_external_per_file_v1.csv`
- `gad_ids_cicids2018_external_attack_family_v1.csv`

The notebook's embedded outputs in Cell 219 include the rendered overall, per-file, and attack-family result tables. The CSVs in this bundle are faithful transcriptions of those embedded output tables. The manifest records the original Google Drive paths' filenames, file sizes reported in the notebook, audit status, and the reconstruction method. The original Drive CSV bytes were not directly attached to this conversation, so this bundle does not claim to be a byte-for-byte copy of those files.

## Experiment context

- Training / model-development dataset: CIC-IDS2017
- External evaluation dataset: CIC-IDS2018
- Selected features: 76
- External rows: 6,659,532
- Benign rows: 5,329,008
- Attack rows: 1,330,524
- Folds: 5
- Models shown in the saved table: Five-Fold Random Forest and Learned RF+OCSVM+AE Fusion
- Thresholds: frozen from CIC-IDS2017 validation; the notebook states CIC-IDS2018 was not used for training or threshold tuning

## Overall result highlights

| Metric | Five-Fold RF | Learned RF+OCSVM+AE Fusion |
|---|---:|---:|
| Accuracy | 80.6704% | 84.5573% |
| Balanced accuracy | 60.0824% | 69.9649% |
| Precision | 53.3636% | 66.5461% |
| Recall | 25.7928% | 45.6610% |
| F1 | 34.7766% | 54.1599% |
| FPR | 5.6280% | 5.7312% |
| MCC | 0.272973 | 0.464199 |
| ROC-AUC | 0.801111 | 0.805566 |
| PR-AUC | 0.572022 | 0.574251 |

In this historical V1 output, the learned fusion has higher recall, F1, precision, balanced accuracy, MCC, ROC-AUC, and PR-AUC, while its FPR is slightly higher than the RF baseline (5.7312% vs 5.6280%). Do not describe this as an improvement on every metric.

## Critical interpretation caveat

The final project report classifies V1 as historical and says its duplicate-overlap issue means its results should not be combined with V2/V3 or used for the main conclusions (Chapter 7, Section 7.8). These tables are included for transparency and research history, not as the primary validated result of the current duplicate-aware V2 design.
