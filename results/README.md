# GAD-IDS Experimental Results

This folder contains metric tables and visualizations transcribed from the final project report and the uploaded research notebook. Results from different experiment versions and protocols are deliberately kept separate.

## Results included

| Rank | Result | Files | Protocol note |
|---:|---|---|---|
| 1 | Main external benchmark: GAD-IDS V2, Random Forest, LightGBM and XGBoost | `metrics/rank1_main_external_benchmark.csv`; `figures/rank1_main_external_benchmark.png` | Original reported duplicate-aware V2 external benchmark on CIC-IDS2018; independent metric audit artifacts are documented in the notebook. |
| 2 | Corrected architecture ablation | `metrics/rank2_corrected_architecture_ablation.csv`; `figures/rank2_architecture_ablation.png` | Corrected duplicate-aware V2 protocol. |
| 3 | V2 versus V3 | `metrics/rank3_v2_vs_v3_comparison.csv`; `figures/rank3_v2_vs_v3_comparison.png` | Separate V3 external-evaluation protocol; not a direct V3-versus-RF comparison. |
| 4 | Attack-family attack-or-review recall | `metrics/rank4_attack_family_recall.csv`; `figures/rank4_attack_family_coverage.png` | Legacy V2 three-state family analysis, not binary V2 metrics. |
| 5 | Three-state triage metrics and queue counts | `metrics/rank5_three_state_triage_metrics.csv`; `metrics/rank5_three_state_queue_counts.csv`; `figures/rank5_three_state_triage.png` | Legacy V2 three-state protocol; review workload is material. |
| 6 | Paired file-level bootstrap | `metrics/rank6_paired_file_bootstrap.csv` | 20,000 resamples, 10 files, seed 42; exploratory robustness analysis. |
| 7 | Standalone model baselines | `metrics/rank7_legacy_single_model_baselines.csv` | Separate legacy evaluation; do not combine with Rank 1. |
| 8 | Original GAD-IDS V1 historical external evaluation | `metrics/rank8_historical_v1/` and `figures/rank8_historical_v1_*.png` | Historical / exploratory V1 output. Keep separate because the final report identifies a duplicate-overlap issue. |

## Rank 8 — Historical V1

The research notebook's final readiness audit (Cell 400) marks all three V1 external-result CSV artifacts as `PASS`: overall metrics, per-file metrics, and attack-family metrics. The notebook's embedded output tables (Cell 219) preserve the corresponding displayed values. The Rank 8 CSVs in this bundle are transcribed from those embedded tables; the original Google Drive CSV byte streams were not attached directly to this conversation. See `metrics/rank8_historical_v1/rank8_v1_artifact_manifest.csv` for provenance.

The historical V1 output compares a five-fold Random Forest with a learned RF+OCSVM+AE fusion. On its overall external table, fusion has higher recall (45.6610% vs 25.7928%) and F1 (54.1599% vs 34.7766%), but also a slightly higher FPR (5.7312% vs 5.6280%). This is not a universal win.

**Critical caveat:** the final project report, Chapter 7, Section 7.8, says V1 is historical and affected by duplicate overlap; it must not be combined with V2/V3 or used for the main conclusions. The files are included for transparency and project history.

## Important interpretation notes

- **Rank 1:** GAD-IDS V2 reports a lower FPR than RF (4.33% vs 5.42%) and marginally higher ROC-AUC (0.8105 vs 0.8100) and PR-AUC (0.5851 vs 0.5840). RF has stronger recall, F1, precision, balanced accuracy and MCC.
- **Rank 2:** RF+AE has the lowest FPR in the corrected ablation (0.67%) and highest precision (89.61%), but recall is lower (23.23%) than RF (42.11%). RF+AE is an ablation, not the complete GAD-IDS model.
- **Rank 3:** V3 improves several threshold-based metrics over V2, while V2 has higher ROC-AUC and PR-AUC. This does not prove V3 beats RF.
- **Ranks 4–5:** legacy three-state analyses. Attack-or-review recall includes cases sent for human review and is not confirmed automatic detection.
- **Rank 6:** file-level bootstrap supports a consistent FPR reduction in the reported 10-file sample; other metric differences remain exploratory or inconclusive.
- **Rank 7:** legacy standalone baseline table; separate from the primary Rank 1 benchmark.
- **Rank 8:** historical V1; separate from the current V2 and V3 protocols.

## Dataset context

The project report describes CIC-IDS2017 as the source/model-development dataset and CIC-IDS2018 as the external evaluation dataset. The main report summary lists 76 selected features, five folds, 60,822 OOF score rows, 16,658 validation rows and 6,659,532 external records (19.98% attack prevalence). Historical V1 also uses an external CIC-IDS2018 evaluation, but it is a distinct earlier protocol.

## Reproducibility and scope

These files are convenient result summaries and plots. They do not contain the original datasets, raw prediction arrays, model checkpoints or the complete training artifacts. The figures were generated from the listed tables. Uploading these tables does not by itself make the experiments reproducible. Refer to the project report and research notebook for methodological details.
