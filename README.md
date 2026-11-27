# Malicious Traffic Detection Using Machine Learning

### GAD-IDS — Generalization-Aware Network Intrusion Detection

A research project investigating cross-dataset generalization in network intrusion detection through supervised learning, anomaly detection, and hybrid score fusion.

> **Research status:** Experimental research prototype. Results are reported with their dataset, model version, and evaluation protocol. The hybrid system is not claimed to outperform Random Forest on every metric and is not presented as a production-ready network security product.

---

## Project overview

Network Intrusion Detection Systems (NIDS) monitor network traffic and identify flows that may represent malicious activity. A detector that performs well on its development data may behave differently when evaluated on traffic collected in another dataset or environment.

**GAD-IDS** studies this generalization problem by developing models using **CIC-IDS2017** and evaluating them on the independent **CIC-IDS2018** dataset. The project compares a supervised Random Forest (RF) baseline with anomaly-detection components and hybrid score-fusion configurations.

The reported full hybrid design combines three signals:

- **Random Forest:** supervised attack probability.
- **One-Class SVM (OCSVM):** novelty/anomaly score learned from benign traffic.
- **Autoencoder (AE):** reconstruction error used as an anomaly signal.

For the reported fusion design, the component scores are scaled and combined using **Logistic Regression** trained on out-of-fold (OOF) scores. Decision thresholds are calibrated using validation data and frozen before external evaluation.

The contribution is an empirical evaluation of a hybrid design and its trade-offs. The project does **not** claim to introduce a new machine-learning algorithm.

## Research objectives

1. Study how models developed on CIC-IDS2017 generalize to CIC-IDS2018.
2. Compare Random Forest with RF + OCSVM, RF + Autoencoder, and the complete hybrid score-fusion design.
3. Use fold-wise training and out-of-fold scores when fitting the fusion model.
4. Calibrate decision thresholds using validation data rather than tuning them on the primary external test labels.
5. Report classification, ranking, false-alarm, and class-imbalance-aware metrics.
6. Examine differences between V1, duplicate-aware V2, V3, and separate legacy analyses without combining results from different protocols.

## System architecture

The reported GAD-IDS architecture and evaluation flow are shown below.

![GAD-IDS system architecture](docs/GAD-IDS_Architecture.png)

### Main components

| Component | Role | Output |
|---|---|---|
| Random Forest | Supervised binary classifier trained on labeled source traffic | Attack probability |
| One-Class SVM | Models the benign-data boundary | Novelty/anomaly score |
| Autoencoder | Learns to reconstruct benign traffic patterns | Reconstruction error |
| StandardScaler | Scales component scores for fusion | Scaled score vector |
| Logistic Regression | Combines OOF component scores | Fused attack score |

## Datasets and experiment design

| Item | Reported setup |
|---|---:|
| Development dataset | CIC-IDS2017 |
| External evaluation dataset | CIC-IDS2018 |
| Selected flow features | 76 |
| Cross-validation folds | 5 |
| Out-of-fold score rows | 60,822 |
| Validation rows | 16,658 |
| CIC-IDS2018 external records | 6,659,532 |
| External benign records | 5,329,008 |
| External attack records | 1,330,524 |
| External attack prevalence | 19.98% |

The reported cross-dataset workflow uses fold-wise preprocessing, OOF score generation, fusion-model fitting, validation-based threshold calibration, and external evaluation. In the primary frozen external evaluation, the saved thresholds are applied to CIC-IDS2018 without external threshold tuning.

The datasets are **not included** in this repository. Obtain them from the Canadian Institute for Cybersecurity and follow the provider's terms and citation requirements:

- [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)
- [CSE-CIC-IDS2018](https://www.unb.ca/cic/datasets/ids-2018.html)

## Experimental versions and protocol separation

The project report and research notebook contain several experiment versions and analysis tracks. Their results must be read separately because they do not all use the same protocol.

### V2 — duplicate-aware primary experiment

V2 is the primary duplicate-aware external evaluation described in the report. It compares the complete hybrid model with Random Forest and additional baselines on CIC-IDS2018. The notebook includes a frozen external-evaluation workflow using 76 features, five saved folds, and saved thresholds.

### V3 — separate external evaluation

V3 is reported as a separate external evaluation and is compared with V2. The report does **not** provide a directly matched V3-versus-Random-Forest benchmark. The V2–V3 table therefore supports conclusions about V3 versus V2 only.

### Historical V1 and legacy analyses

Historical V1 results are retained as historical records and are not combined with V2 or V3 because the report identifies a duplicate-overlap issue. The legacy three-state triage experiment and standalone-baseline evaluation are also kept separate from the primary binary V2 benchmark.

The experiment lineage is summarized below.

![GAD-IDS experiment lineage](docs/GAD-IDS_Experiment_Lineage.png)

---

## Results

### Rank 1 — Main external evaluation: GAD-IDS V2 vs RF, LightGBM, and XGBoost

<sup>**Status: Completed — frozen CIC-IDS2018 external evaluation with independent metric audit.**</sup>

The primary external evaluation covers **6,659,532 CIC-IDS2018 records across 10 files**. It compares GAD-IDS V2 with Random Forest, LightGBM, and XGBoost using the 76-feature setup and saved thresholds.

| Metric | GAD-IDS V2 | Random Forest | LightGBM | XGBoost |
|---|---:|---:|---:|---:|
| Accuracy | 81.31% | **84.10%** | 82.09% | 81.25% |
| Balanced accuracy | 59.74% | **68.35%** | 60.88% | 59.22% |
| Precision | 57.85% | **66.00%** | 62.68% | 57.93% |
| Recall | 23.81% | **42.11%** | 25.56% | 22.51% |
| F1-score | 33.73% | **51.42%** | 36.32% | 32.43% |
| False-positive rate (FPR) | 4.33% | 5.42% | **3.80%** | 4.08% |
| Matthews correlation coefficient (MCC) | 0.2835 | **0.4400** | 0.3181 | 0.2754 |
| ROC-AUC | **0.81052** | 0.80998 | 0.78466 | 0.78163 |
| PR-AUC | **0.58506** | 0.58401 | 0.49551 | 0.48404 |

**Where GAD-IDS V2 is better than Random Forest in this benchmark:**

- FPR is **4.3309%** versus **5.4154%**, a reduction of **1.0845 percentage points**.
- Specificity is **95.6691%** versus **94.5846%**, an increase of **1.0845 percentage points**.
- The hybrid model produces **230,796 false positives**, compared with **288,587** for RF — **57,791 fewer false alarms** on this external set.
- ROC-AUC is **0.81052** versus **0.80998**; PR-AUC is **0.58506** versus **0.58401**. These ranking-metric differences are marginal.

**Where Random Forest is better:** RF has higher accuracy, balanced accuracy, precision, recall, F1-score, and MCC. In particular, recall is **42.11%** for RF compared with **23.81%** for GAD-IDS V2. The result is a trade-off, not universal hybrid-model superiority.

#### Rank 1 evidence and independent audit

The uploaded research notebook contains a dedicated **V2 frozen CIC-IDS2018 external evaluation** section. Its protocol specifies one external inference pass, 76 features, five folds, saved thresholds, no retraining, and no external threshold tuning.

A separate **independent metric audit** then:

1. Found and loaded **10 saved per-file prediction files** (`*_v2_predictions.npz`).
2. Checked prediction lengths, finite values, and probability ranges for GAD-IDS, RF, XGBoost, and LightGBM.
3. Independently recalculated the confusion-matrix and ranking metrics from the saved predictions.
4. Aggregated the predictions across all 10 files and saved separate per-file and overall independent-audit CSVs.
5. Loaded the original overall-metrics CSV and the independent-audit CSV in a later verification section; the displayed overall values agree to the shown precision.

The notebook's generic master-inventory checker retained the preliminary text **“Previously reported; verify source artifact”** for Rank 1. That check is not a reliable negative finding: the Rank 1 inventory entry lists directory names, while its helper searches for matching file names. The dedicated Rank 1 audit section provides the more specific evidence described above. Accordingly, Rank 1 is recorded here as **completed with independent metric audit**.

The original prediction arrays and model artifacts remain in the experiment's Google Drive storage and are **not bundled** in this GitHub repository.

### Rank 2 — Corrected architecture ablation: V2

This duplicate-aware V2 ablation compares standalone RF, partial hybrids, and the complete GAD-IDS fusion design.

| Architecture | Accuracy | Balanced accuracy | Precision | Recall | F1-score | FPR | MCC | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Random Forest | 84.10% | 68.35% | 66.00% | **42.11%** | **51.42%** | 5.42% | **0.4400** | 0.8100 | 0.5840 |
| RF + OCSVM | 81.31% | 59.73% | 57.84% | 23.80% | 33.72% | 4.33% | 0.2834 | 0.8105 | 0.5851 |
| RF + Autoencoder | **84.12%** | 61.28% | **89.61%** | 23.23% | 36.90% | **0.67%** | 0.4070 | 0.8103 | **0.5856** |
| Full GAD-IDS V2 | 81.31% | 59.74% | 57.85% | 23.81% | 33.73% | 4.33% | 0.2835 | **0.8105** | 0.5851 |

**Interpretation:** RF + Autoencoder has the lowest FPR and highest precision in this ablation, but substantially lower recall than RF. The full V2 fusion result is very close to RF + OCSVM in this table. These are metric-specific trade-offs; the results do not establish that every hybrid component improves the overall detector.

### Rank 3 — V3 versus V2

The report treats V3 as a separate external evaluation and compares it with V2 as follows.

| Metric | GAD-IDS V2 | GAD-IDS V3 | Better reported value |
|---|---:|---:|---|
| Accuracy | 81.31% | **82.09%** | V3 |
| Balanced accuracy | 59.74% | **60.66%** | V3 |
| Precision | 57.85% | **63.07%** | V3 |
| Recall | 23.81% | **24.97%** | V3 |
| F1-score | 33.73% | **35.78%** | V3 |
| FPR | 4.33% | **3.65%** | V3 |
| MCC | 0.2835 | **0.3158** | V3 |
| ROC-AUC | **0.8105** | 0.7974 | V2 |
| PR-AUC | **0.5851** | 0.5072 | V2 |

**Interpretation:** V3 improves on V2 for the listed threshold-based metrics, while V2 has higher ROC-AUC and PR-AUC. Do not describe this table as proof that V3 outperforms RF; the report does not show a directly matched V3-versus-RF comparison.

### Rank 4 — Attack-family analysis

The report includes a legacy V2 three-state attack-family analysis. Selected attack-or-review recall values are:

| Attack family | Attack-or-review recall |
|---|---:|
| Bot | 98.95% |
| DDoS-LOIC-HTTP | 93.35% |
| DDoS-HOIC | 82.34% |
| DoS-Hulk | 0.44% |
| SSH-Bruteforce | 0.066% |
| FTP-BruteForce | 0.00% |
| SlowHTTPTest | 0.00% |

These are family-level triage values from the legacy three-state analysis, not binary V2 recall values. They show that detection performance varies substantially by attack family.

### Rank 5 — Separate three-state triage experiment

The legacy three-state system routes uncertain traffic to a review queue instead of forcing every flow into a binary attack/benign decision.

| Complete GAD-IDS legacy three-state metric | Reported value |
|---|---:|
| Confirmed attack recall | 20.47% |
| Attack-or-review recall | 68.17% |
| Combined alert FPR | 25.38% |
| Review precision | 32.02% |
| Total review alerts | 1,981,999 flows |

The larger attack-or-review coverage comes with a substantial analyst workload. This policy is different from the binary V2 benchmark and should not be compared as if it used the same operating point.

### Rank 6 — Paired file-level bootstrap analysis

The report records a paired file-level bootstrap with **20,000 resamples across 10 files (seed 42)**.

| Difference (GAD-IDS V2 versus RF) | Mean difference | 95% confidence interval | Reported interpretation |
|---|---:|---:|---|
| FPR reduction (RF FPR − GAD FPR) | +1.0552 percentage points | [+0.6793, +1.3523] pp | Excludes zero |
| Recall difference | −5.5284 percentage points | [−13.8953, −0.6581] pp | Below zero |
| F1-score difference | −2.8884 percentage points | [−9.1310, +0.7527] pp | Crosses zero |
| MCC difference | −0.02634 | [−0.10052, +0.01544] | Crosses zero |
| ROC-AUC difference | −0.00075 | [−0.00245, +0.00090] | Crosses zero |
| PR-AUC difference | +0.00060 | [−0.00222, +0.00335] | Crosses zero |

This file-level analysis supports a reduction in FPR across the evaluated files. It does not establish a statistically conclusive improvement in F1, MCC, ROC-AUC, or PR-AUC. The bootstrap mean FPR reduction is a file-level summary and is distinct from the pooled 1.0845 percentage-point difference in Rank 1.

### Rank 7 — Standalone baseline comparison

A separate legacy evaluation compares Logistic Regression, Decision Tree, and Random Forest. Its values are retained as a standalone-baseline analysis and are not mixed with the primary duplicate-aware V2 benchmark.

| Model | Accuracy | Balanced accuracy | Precision | Recall | F1-score | FPR | MCC | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 76.80% | 48.68% | 9.31% | 1.84% | 3.08% | 4.48% | −0.0542 | 0.5897 | 0.2666 |
| Decision Tree | 75.13% | 53.23% | 28.89% | 16.74% | 21.20% | 10.29% | 0.0806 | 0.5194 | 0.2357 |
| Random Forest | 80.75% | 60.38% | 53.72% | 26.46% | 35.45% | 5.69% | 0.2788 | 0.8057 | 0.5833 |

### Rank 8 — Historical GAD-IDS V1

V1 is retained as a historical/exploratory version. The report and notebook identify a duplicate-overlap issue, so V1 results are not combined with V2 or V3 and are not used for the main conclusions.

### Rank 9 — Held-out attack-family experiment: FTP-Patator

The notebook includes a separate CIC-IDS2017 held-out-family workflow in which FTP-Patator is excluded from supervised training and reserved for testing. This is a distinct experiment from the CIC-IDS2017-to-CIC-IDS2018 V2/V3 benchmark. The final master research-results inventory does not provide consolidated numerical result rows for Rank 9, so no Rank 9 performance claim is made here.

---

## Master research inventory — Ranks 1–14

The notebook uses ranks to indicate the **importance/order of research areas**, not a ranking of model performance.

| Rank | Research area | Dataset / scope | Status | Notes |
|---:|---|---|---|---|
| 1 | Main external evaluation: GAD-IDS V2 vs RF, LightGBM, and XGBoost | CIC-IDS2018 | **Completed — independent metric audit recorded** | 10 saved per-file predictions; independent per-file and overall metrics; matching overall CSVs. |
| 2 | Corrected architecture ablation: RF vs RF+OCSVM vs RF+AE vs full GAD-IDS | CIC-IDS2018 | Completed — corrected results | Duplicate-aware V2 pooled ablation; preserve per-file and pooled results separately. |
| 3 | Architecture comparison: GAD-IDS V2 vs V3 | CIC-IDS2018 | Completed | Separate V3 external evaluation; report supports V3-versus-V2, not V3-versus-RF. |
| 4 | Per-file and attack-family performance | CIC-IDS2018 | Previously evaluated | Includes legacy three-state family analysis; do not mix with binary V2 metrics. |
| 5 | Confirmed attack / review / benign auto-clear | CIC-IDS2018 | Completed — legacy V2 | Three-state policy; review workload is a key limitation. |
| 6 | Paired file-level bootstrap | CIC-IDS2018 | Completed — exploratory | 20,000 resamples, 10 files, seed 42; interpret metric-specific confidence intervals. |
| 7 | Logistic Regression vs Decision Tree vs Random Forest | CIC-IDS2018 | Completed — legacy evaluation | Keep separate from the primary V2 benchmark. |
| 8 | Original GAD-IDS V1 | CIC-IDS2018 | Completed — historical | Duplicate-overlap issue; do not combine with V2/V3. |
| 9 | FTP-Patator held-out attack-family generalization | CIC-IDS2017 | Previously evaluated; consolidated numerical result not recorded in final inventory | Separate held-out-family workflow; no headline metric claim here. |
| 10 | Two-threshold abstention and coverage-risk | CIC-IDS2017 | Planned | Not yet verified. |
| 11 | Five-seed validation: RF, LightGBM, XGBoost, and MLP | CIC-IDS2017 | Planned | Not yet completed. |
| 12 | Feature ablation: with vs without Destination Port | CIC-IDS2017 | Planned | Not yet completed. |
| 13 | Independent second-dataset generalization | CIC-IoT-2023 or UNSW-NB15 | Planned | Not yet completed. |
| 14 | Split-conformal uncertainty estimation | Future extension | Planned | Not yet completed. |

**Rank 1 inventory note:** The generic inventory checker reports a preliminary “verify source artifact” status because its Rank 1 artifact list contains directory names while its lookup helper searches for file names. The dedicated V2 evaluation and independent-audit cells provide direct evidence of the 10 prediction files and the independently saved and reloaded metric CSVs. The README status above is based on those specific evaluation/audit records, not on the generic directory-name check.

Ranks 10–14 are future work and must not be presented as completed achievements.

## Key findings

- In the primary V2 external benchmark, GAD-IDS has a lower FPR than RF and produces fewer false alarms, but RF has substantially higher recall, F1-score, and MCC.
- The pooled V2 ROC-AUC and PR-AUC advantages over RF are very small; the file-level bootstrap intervals for those differences cross zero.
- RF + Autoencoder achieves a notably low FPR in the reported ablation, at the cost of lower recall.
- V3 improves several threshold-based metrics over V2, while V2 has higher ROC-AUC and PR-AUC.
- The legacy three-state triage policy increases attack-or-review coverage but creates a large review queue.
- Detection varies considerably by attack family; performance on one family should not be generalized to every attack type.

## Limitations and scope

- This is a research prototype, not a production-ready NIDS deployment.
- The primary cross-dataset evaluation is CIC-IDS2017 to CIC-IDS2018; performance on other datasets and live networks is not established by this work.
- Results are protocol-specific. Historical V1, duplicate-aware V2, V3, the held-out FTP-Patator workflow, and legacy three-state experiments must remain separate.
- The reported hybrid design does not outperform Random Forest on every metric.
- The three-state review queue can impose substantial analyst workload.
- The consolidated notebook contains multiple experimental and audit sections. It should not be described as a one-click reproduction of every model-training run: some sections depend on saved Google Drive models, prediction files, and experiment artifacts that are not bundled here.
- The notebook's initial held-out FTP-Patator workflow is separate from the later V2/V3 CIC-IDS2018 work.
- Do not claim encrypted-traffic detection: the notebook notes that CIC-IDS2017 flow CSVs do not by themselves establish that all evaluated traffic is encrypted.
- Runtime and memory performance in a live deployment, payload inspection, and production integration are outside the demonstrated scope.

## Repository contents

The repository is organized around the project report, visual documentation, and consolidated research notebook:

```text
GAD-IDS/
├── README.md
├── docs/
│   ├── GAD-IDS_Project_Report.pdf
│   ├── GAD-IDS_Architecture.png
│   └── GAD-IDS_Experiment_Lineage.png
└── notebooks/
    ├── GAD_IDS_Clean_Research_Pipeline.ipynb
    └── README.md
```

The CIC-IDS datasets, raw prediction arrays, saved model checkpoints, and private Google Drive experiment artifacts are not included. Do not upload credentials, private datasets, temporary files, or large artifacts that are not needed to understand or reproduce a documented result.

## Running the notebook

The supplied notebook was developed for Google Colab and uses Google Drive for data and artifact storage. Required datasets and some saved experiment artifacts are not bundled in this repository.

1. Obtain the required CIC-IDS dataset files from the official dataset pages above.
2. Open the notebook in Google Colab.
3. Review the notebook's opening notes and the markdown/context for the specific experiment section you intend to run.
4. Update the Drive directory and artifact paths to match your own storage.
5. Supply the required source data and any saved models, prediction files, or intermediate artifacts required by that section.
6. Run only the relevant experiment section in its intended order. Do not assume that every section can be rerun from the uploaded notebook alone without the original Drive artifacts.

## Tools and libraries

The report identifies the following tools and libraries:

- Python
- NumPy
- pandas
- scikit-learn
- TensorFlow / Keras
- joblib
- Matplotlib
- Google Colab and Google Drive for notebook execution and experiment storage

A pinned `requirements.txt` has not yet been added. Dependency versions should be taken from the environment used for the final reproducibility setup rather than guessed.

## Project team

**Project title:** Malicious Traffic Detection Using Machine Learning  
**System:** Generalization-Aware Network Intrusion Detection (GAD-IDS)  
**Institution:** SRM University-AP, Department of Computer Science & Engineering  
**Project mentor:** Dr. Raju Gudla  
**Project team:** D. Jathin Rishi, N. Jayadeep, S. Jaswanth

## References

1. I. Sharafaldin et al., “Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization,” ICISSP, 2018.
2. Canadian Institute for Cybersecurity, [CIC-IDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html).
3. Canadian Institute for Cybersecurity, [CSE-CIC-IDS2018 Dataset](https://www.unb.ca/cic/datasets/ids-2018.html).
4. L. Breiman, “Random Forests,” *Machine Learning*, 2001.
5. B. Schölkopf et al., “Estimating the Support of a High-Dimensional Distribution,” *Neural Computation*, 2001.
6. G. E. Hinton and R. R. Salakhutdinov, “Reducing the Dimensionality of Data with Neural Networks,” *Science*, 2006.
7. D. R. Cox, “The Regression Analysis of Binary Sequences,” *Journal of the Royal Statistical Society: Series B*, 1958.
8. T. Chen and C. Guestrin, “XGBoost: A Scalable Tree Boosting System,” KDD, 2016.
9. G. Ke et al., “LightGBM: A Highly Efficient Gradient Boosting Decision Tree,” NeurIPS, 2017.
10. F. Pedregosa et al., “Scikit-learn: Machine Learning in Python,” *Journal of Machine Learning Research*, 2011.
11. F. Chollet et al., “Keras,” 2015.

---

*This README summarizes the project report and the uploaded research notebook. When presenting any result, retain its experiment version, dataset, split/threshold protocol, and stated limitations.*

