 GAD-IDS — Generalization-Aware Network Intrusion Detection

**Malicious Traffic Detection Using Machine Learning**  
A research prototype for studying cross-dataset generalization in network intrusion detection.

> **Research status:** Experimental research prototype. The results below are tied to their stated dataset, model version, and evaluation protocol. They should not be interpreted as evidence that the hybrid system is universally better than Random Forest or ready for production deployment.

---

## Project overview

Network Intrusion Detection Systems (NIDS) monitor network traffic and identify flows that may represent malicious activity. A model can perform well on the traffic used during development but behave differently when evaluated on traffic collected in another dataset or environment.

**GAD-IDS** investigates this generalization problem by developing models on **CIC-IDS2017** and evaluating them on the independent **CIC-IDS2018** dataset. The project studies a supervised Random Forest (RF) baseline, anomaly-detection components, and hybrid score-fusion configurations.

The main hybrid design combines three signals:

- **Random Forest:** supervised attack probability.
- **One-Class SVM:** novelty/anomaly score learned from benign traffic.
- **Autoencoder:** reconstruction error as an anomaly signal.

For the reported fusion design, the component scores are scaled and combined using **Logistic Regression** trained on out-of-fold (OOF) scores. Thresholds are calibrated using benign validation data and then kept fixed for external evaluation.

The project is an empirical evaluation of a hybrid design. It does **not** claim to introduce a new machine-learning algorithm.

## Research objectives

1. Study how models trained on CIC-IDS2017 generalize to CIC-IDS2018.
2. Compare Random Forest with RF + One-Class SVM, RF + Autoencoder, and the complete score-fusion design.
3. Use fold-wise training and out-of-fold scores when fitting the fusion model.
4. Calibrate decision thresholds using benign validation traffic rather than tuning them on the primary external test labels.
5. Report classification, ranking, false-alarm, and class-imbalance-aware metrics.
6. Examine differences between experimental versions and the trade-offs between attack recall, false positives, and analyst review workload.

## System architecture

The reported hybrid workflow is summarized below.

```mermaid
flowchart TD
    A[ CSE-CIC-IDS2017 source data ] --> B[ Feature preparation and fold-wise preprocessing ]
    B --> C[ Random Forest ]
    B --> D[ One-Class SVM ]
    B --> E[ Autoencoder ]
    C --> F[ Out-of-fold component scores ]
    D --> F
    E --> F
    F --> G[ Score scaling and Logistic Regression fusion ]
    H[ Benign-only validation data ] --> I[ Threshold calibration ]
    G --> I
    I --> J[ Frozen decision threshold ]
    K[ CSE-CIC-IDS2018 external data ] --> L[ Apply saved feature and scoring pipeline ]
    J --> M[ External evaluation ]
    L --> M
```

### Main components

| Component | Role | Output |
|---|---|---|
| Random Forest | Supervised binary classifier trained on labeled source traffic | Attack probability |
| One-Class SVM | Models the benign-data boundary | Novelty score |
| Autoencoder | Learns to reconstruct benign traffic patterns | Reconstruction error |
| StandardScaler | Puts component scores on a common scale for fusion | Scaled score vector |
| Logistic Regression | Combines the OOF component scores | Fused attack score |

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

The report describes fold-wise preprocessing, OOF score generation, fusion-model fitting, benign-validation threshold calibration, and external evaluation. The external dataset is used to assess generalization; the primary report protocol does not use its labels to select the operating threshold.

**Dataset access:** The datasets are not included in this repository. Obtain them from the Canadian Institute for Cybersecurity and follow the dataset provider's terms and citation requirements:

- [CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)
- [CSE-CIC-IDS2018](https://www.unb.ca/cic/datasets/ids-2018.html)

## Experimental versions

The report contains multiple experiment versions and analysis tracks. Their results must be read separately because they do not all use the same protocol.

### V2 — duplicate-aware primary experiment

V2 is the report's primary duplicate-aware external evaluation. Its benchmark is compared with standalone Random Forest and additional baselines on CIC-IDS2018.

### V3 — separate external evaluation

V3 is reported as a separate external evaluation. The report compares V3 with V2; it does **not** provide a matched V3-versus-Random-Forest table. Therefore, the V3 table below supports a V3-versus-V2 comparison only.

### Historical V1 and legacy three-state analysis

Historical V1 results are retained as historical records and are not combined with V2 or V3 because the report identifies a duplicate-overlap issue. The legacy three-state triage experiment is also kept separate from the binary V2 benchmark.

## Results

### 1. Primary external benchmark — V2 versus Random Forest

The following values are from the report's primary external benchmark table.

| Metric | GAD-IDS V2 | Random Forest | Better reported value |
|---|---:|---:|---|
| Accuracy | 81.31% | **84.10%** | Random Forest |
| Balanced accuracy | 59.74% | **68.35%** | Random Forest |
| Precision | 57.85% | **66.00%** | Random Forest |
| Recall | 23.81% | **42.11%** | Random Forest |
| F1-score | 33.73% | **51.42%** | Random Forest |
| False-positive rate (FPR) | **4.33%** | 5.42% | GAD-IDS V2 |
| Matthews correlation coefficient (MCC) | 0.2835 | **0.4400** | Random Forest |
| ROC-AUC | **0.8105** | 0.8100 | GAD-IDS V2 (marginal) |
| PR-AUC | **0.5851** | 0.5840 | GAD-IDS V2 (marginal) |

**Interpretation:** In this reported operating-point comparison, GAD-IDS V2 has a lower external FPR and marginally higher ROC-AUC and PR-AUC. Random Forest has higher accuracy, balanced accuracy, precision, recall, F1-score, and MCC. The ROC-AUC and PR-AUC differences are very small and should not be presented as conclusive improvements.

### 2. Corrected architecture ablation — V2

This ablation compares the standalone RF baseline, partial hybrids, and the complete V2 fusion design.

| Architecture | Accuracy | Balanced accuracy | Precision | Recall | F1-score | FPR | MCC | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Random Forest | 84.10% | 68.35% | 66.00% | **42.11%** | **51.42%** | 5.42% | **0.4400** | 0.8100 | 0.5840 |
| RF + OCSVM | 81.31% | 59.73% | 57.84% | 23.80% | 33.72% | 4.33% | 0.2834 | 0.8105 | 0.5851 |
| RF + Autoencoder | **84.12%** | 61.28% | **89.61%** | 23.23% | 36.90% | **0.67%** | 0.4070 | 0.8103 | **0.5856** |
| Full GAD-IDS V2 | 81.31% | 59.74% | 57.85% | 23.81% | 33.73% | 4.33% | 0.2835 | **0.8105** | 0.5851 |

**Interpretation:** RF + Autoencoder has the lowest FPR and highest precision in this ablation, but it also has much lower recall than Random Forest. The full V2 fusion result is close to RF + OCSVM in this table. These results show metric-specific trade-offs; they do not establish that every hybrid component improves the overall detector.

### 3. V3 versus V2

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

**Interpretation:** V3 improves on V2 for the listed threshold-based metrics, while V2 has higher ROC-AUC and PR-AUC. Do not describe this table as proof that V3 outperforms Random Forest; the report does not show a directly matched V3-versus-RF comparison.

### 4. Statistical analysis of the V2 comparison

The report includes a paired file-level bootstrap with 20,000 resamples across 10 files (seed 42). It reports:

| Difference (GAD-IDS V2 versus RF) | Mean difference | 95% confidence interval | Reported interpretation |
|---|---:|---:|---|
| FPR reduction | +1.0552 percentage points | [ +0.6793, +1.3523 ] pp | Excludes zero |
| Recall | -5.5284 percentage points | [ -13.8953, -0.6581 ] pp | Below zero |
| F1-score | -2.8884 percentage points | [ -9.1310, +0.7527 ] pp | Crosses zero |
| MCC | -0.02634 | [ -0.10052, +0.01544 ] | Crosses zero |
| ROC-AUC | -0.00075 | [ -0.00245, +0.00090 ] | Crosses zero |
| PR-AUC | +0.00060 | [ -0.00222, +0.00335 ] | Crosses zero |

This analysis supports a lower FPR for GAD-IDS V2 in the reported comparison. It does not establish a statistically conclusive improvement in F1, MCC, ROC-AUC, or PR-AUC.

### 5. Separate three-state triage experiment

The legacy three-state experiment routes uncertain flows to a review queue rather than forcing every flow into a binary attack/benign decision. The report records **68.17% attack-or-review recall** for the complete GAD system, alongside a **25.38% combined alert FPR**, **32.02% review precision**, and **1,981,999 total review alerts**.

This is a different decision policy from the binary V2 benchmark and must not be compared as though it were the same operating point. The large review queue is an important operational cost.

### 6. Additional retrospective matched-FPR diagnostic

The uploaded notebook also contains a separate retrospective comparison of saved CIC-IDS2018 predictions at several external FPR budgets. At the 5.7396% budget, the notebook reports 46.131% recall for GAD-IDS and 41.462% for RF; at the 10% budget, it reports 58.539% and 52.269%, respectively.

**Important limitation:** In this retrospective analysis, the comparison thresholds are selected using labels from the external evaluation set. These figures are therefore exploratory diagnostics, not the primary leakage-free external-test results and not valid evidence of a deployable threshold chosen without external labels. The notebook's file-level bootstrap confidence intervals for the GAD-IDS recall differences at these budgets cross zero. They should not be used as headline claims that the hybrid model definitively beats RF.

## Key findings

- The primary V2 benchmark shows a lower external FPR for the complete hybrid model than for Random Forest.
- Random Forest has substantially higher recall, F1-score, and MCC in the primary V2 comparison.
- RF + Autoencoder achieves a notably low FPR in the reported ablation, at the cost of lower recall.
- V3 improves several threshold-based metrics over V2, while V2 has higher ROC-AUC and PR-AUC.
- The three-state triage policy increases attack-or-review coverage but creates a very large analyst review queue.
- Detection varies considerably by attack family; performance on one family should not be generalized to every attack type.

## Limitations and scope

- This is a research prototype, not a production-ready NIDS deployment.
- The main cross-dataset evaluation is CIC-IDS2017 to CIC-IDS2018; performance on other datasets and live networks is not established by this work.
- Results are protocol-specific. Historical V1, duplicate-aware V2, V3, and legacy three-state experiments must remain separate.
- The reported hybrid design does not outperform Random Forest on every metric.
- The three-state review queue can impose substantial analyst workload.
- The uploaded notebook contains multiple experimental and audit sections. Its first end-to-end workflow is a smaller CIC-IDS2017 held-out FTP-Patator experiment using Random Forest and an Isolation Forest familiarity/anomaly score; it is not, by itself, a one-click reproduction of every V2/V3 CIC-IDS2018 result in the report.
- The notebook expects Google Colab/Google Drive paths and previously saved experiment artifacts. Those private artifacts and the datasets are not included here, so some result-audit cells require the corresponding files to be supplied separately.
- Do not claim encrypted-traffic detection: the notebook itself notes that the CIC-IDS2017 flow CSVs do not establish that all evaluated traffic is encrypted.
- Runtime, memory use in a real deployment, and payload inspection are outside the demonstrated scope.

## Repository contents

A clean public repository can be organized as follows. Add the files only after they have been prepared and checked.

```text
GAD-IDS/
├── README.md
├── requirements.txt                 # Add after dependency versions are checked
├── .gitignore
├── docs/
│   ├── Project_Report.pdf           # Export the final DOCX report to PDF
│   └── system_architecture.png      # Export the report architecture figure
├── notebooks/
│   └── GAD_IDS_Clean_Research_Pipeline.ipynb
├── results/
│   ├── metrics/                     # Curated, protocol-labelled result tables
│   └── figures/                     # Curated charts and confusion matrices
└── LICENSE                          # Add only after the team confirms licensing
```

Do not upload the CIC-IDS datasets, private Google Drive artifacts, credentials, or large temporary model files. Before making the repository public, review the notebook outputs for personal paths, private filenames, and any information that should not be disclosed. Keep only the results that can be explained and traced to a specific experiment protocol.

## Running the notebook

The supplied notebook was developed for Google Colab and uses Google Drive for data and artifact storage. The dataset and saved artifacts are not bundled in this repository.

1. Obtain the required CIC-IDS dataset files from the official dataset pages above.
2. Open the notebook in Google Colab.
3. Update the Drive directory and artifact paths to match your own project storage.
4. Provide the relevant source data and any saved artifacts required by the section you intend to run.
5. Read the markdown notes at the start of each experiment section and run only the cells belonging to that experiment in order.
6. Keep the V1, V2, V3, held-out-family, matched-FPR, and three-state results separate when exporting tables or plots.

The notebook is not currently documented as a single clean, end-to-end reproduction of all the report's experiments. A reproducibility pass and a checked dependency lockfile should be completed before presenting it as a one-click setup.

## Software and libraries

The report and notebook use Python and a mix of the following tools across their experiment sections:

- NumPy and pandas
- scikit-learn
- TensorFlow / Keras
- joblib
- Matplotlib
- SciPy
- XGBoost and LightGBM (for baseline and analysis sections)
- PyArrow (for some artifact/data handling sections)
- Google Colab and Google Drive for notebook execution and storage

Exact package versions have not been frozen in this repository yet. Create and test `requirements.txt` from the actual environment before claiming version-pinned reproducibility.

## References

1. I. Sharafaldin et al., “Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization,” ICISSP, 2018.
2. Canadian Institute for Cybersecurity, [CIC-IDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html).
3. Canadian Institute for Cybersecurity, [CSE-CIC-IDS2018 Dataset](https://www.unb.ca/cic/datasets/ids-2018.html).
4. L. Breiman, “Random Forests,” *Machine Learning*, 2001.
5. B. Schölkopf et al., “Estimating the Support of a High-Dimensional Distribution,” *Neural Computation*, 2001.
6. F. T. Liu et al., “Isolation Forest,” ICDM, 2008.
7. G. E. Hinton and R. R. Salakhutdinov, “Reducing the Dimensionality of Data with Neural Networks,” *Science*, 2006.
8. D. R. Cox, “The Regression Analysis of Binary Sequences,” *Journal of the Royal Statistical Society: Series B*, 1958.
9. T. Chen and C. Guestrin, “XGBoost: A Scalable Tree Boosting System,” KDD, 2016.
10. G. Ke et al., “LightGBM: A Highly Efficient Gradient Boosting Decision Tree,” NeurIPS, 2017.
11. F. Pedregosa et al., “Scikit-learn: Machine Learning in Python,” *Journal of Machine Learning Research*, 2011.
12. F. Chollet et al., “Keras,” 2015.

## Project team

- **D. Jathin Rishi**
- **N. Jayadeep**
- **S. Jaswanth**

**Project mentor:** Dr. Raju Gudla  
**Department:** Computer Science & Engineering, SRM University-AP

---

*This README summarizes the uploaded UROP project report and research notebook. Reported metrics retain their original experiment labels and protocols; exploratory notebook diagnostics are explicitly identified as such.*
