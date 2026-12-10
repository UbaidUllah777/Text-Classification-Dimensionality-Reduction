# Fake Hotel Review Detection Using TF-IDF, SVD and PCA

Conestoga College | Group 2 | Text Classification with Dimensionality Reduction

**Team members:** Ubaid Ullah, Sukhchain Singh, Ved Vishal Patel, and Koushik Balne.

## Project overview

This project classifies hotel-review text as truthful (`0`) or deceptive (`1`). It compares three pipelines on the same frozen, hotel-disjoint test set:

- Multinomial Naive Bayes using sparse TF-IDF features.
- TruncatedSVD reducing TF-IDF to 100 components, followed by Logistic Regression.
- StandardScaler and 100-component PCA applied to TF-IDF, followed by Logistic Regression.

The notebook includes model evaluation, confusion matrices, feature and variance analysis, timing measurements, and five-fold hotel-grouped validation. Deceptive (`1`) is the positive class for precision, recall, and F1.

## Dataset and split

The project uses the Deceptive Opinion Spam Corpus: 1,600 reviews of 20 Chicago hotels in the raw CSV. The notebook removes four repeated occurrences, leaving **1,596 reviews**. Truthful reviews are labeled `0`; deceptive reviews are labeled `1`.

The frozen split assigns 15 hotels and 1,197 reviews to training and five separate hotels and 399 reviews to the held-out test set. The split preserves all four label/sentiment categories. TF-IDF vocabulary and IDF are fitted on training text only; test data is transformed using the fitted vectorizer.

The approved local CSV belongs at `data/deceptive-opinion.csv`. It is excluded from Git. Its approved SHA-256 is:

```text
e98f9f9497fb9e056b7f5870b2fd551e706dcca8de3fd8269f9f1f0de71e3a77
```

## Methodology

1. Audit the CSV, remove repeated text occurrences using normalized text keys, and preserve original row IDs and text.
2. Freeze a 75/25 hotel-disjoint training/test partition.
3. Fit lowercase unigram TF-IDF on training reviews. The vocabulary contains 4,454 features.
4. Fit Multinomial Naive Bayes on the sparse training features.
5. Fit TruncatedSVD on training TF-IDF, transform both partitions, and fit Logistic Regression on the 100-dimensional training representation.
6. Fit StandardScaler on training TF-IDF, apply those training statistics to both partitions, fit 100-component PCA on standardized training data, and fit Logistic Regression on the PCA scores.
7. Evaluate all three models on the same 399 held-out reviews. Separately, use five-fold `GroupKFold` validation across the 15 training hotels. Each fold fits its own vectorizer and learned preprocessing on fitting rows only; pooled scores use the 1,197 out-of-fold predictions.

Both reduced-feature Logistic Regression models use `solver="lbfgs"`, `C=1.0`, and `max_iter=1000`. PCA uses `random_state=42`. See the [notebook](Fake_Hotel_Review_Detection.ipynb) and [requirements checklist](docs/PROJECT_REQUIREMENTS.md) for implementation details.

## Held-out results

All metrics below are from the same frozen 399-review test set.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Naive Bayes | 83.96% | 78.10% | 94.50% | 85.52% |
| SVD + Logistic Regression | 82.46% | 83.85% | 80.50% | 82.14% |
| PCA + Logistic Regression | 81.95% | 84.04% | 79.00% | 81.44% |

The held-out confusion matrices, in `[[TN, FP], [FN, TP]]` order, are:

| Model | Confusion matrix |
| --- | --- |
| Naive Bayes | `[[146, 53], [11, 189]]` |
| SVD + Logistic Regression | `[[168, 31], [39, 161]]` |
| PCA + Logistic Regression | `[[169, 30], [42, 158]]` |

Naive Bayes has the highest held-out accuracy, recall, and F1. PCA has the highest precision, narrowly above SVD. Naive Bayes detects more deceptive reviews but produces more false positives. PCA has the fewest false positives, while missing more deceptive reviews than either other model.

## Hotel-grouped validation

These are **pooled out-of-fold results on the 1,197 training reviews**, not held-out test scores. The five folds hold out hotel groups from the training partition and fit preprocessing within each fitting fold.

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Naive Bayes | 85.21% | 80.79% | 92.50% | 86.25% |
| SVD + Logistic Regression | 82.71% | 85.15% | 79.33% | 82.14% |
| PCA + Logistic Regression | 80.12% | 83.77% | 74.83% | 79.05% |

PCA's grouped-validation accuracy, recall, and F1 are lower than both alternatives. Its precision is between SVD and Naive Bayes. Grouped validation adds evidence about transfer among hotels in this corpus; it is a separate estimate from evaluation on the frozen held-out set.

## Explained variance

At 100 components, PCA retained 18.80% cumulative explained variance and TruncatedSVD retained 32.34%. PCA was fitted to centered, standardized TF-IDF; TruncatedSVD was fitted to the original sparse, uncentered TF-IDF. These percentages describe differently preprocessed inputs and should not be treated as directly equivalent. Neither method uses class labels to choose components, so explained variance alone does not determine classification performance.

## Limitations

The corpus links deceptive reviews to Mechanical Turk and truthful reviews to review websites. Models may learn collection-source writing patterns as well as patterns associated with deception. Hotel-disjoint evaluation measures transfer within this Chicago corpus; it does not establish generalization to other cities, markets, platforms, time periods, or naturally occurring deceptive reviews. These results do not establish production readiness. Timing measurements depend on the machine and execution environment.

## Repository structure

```text
.
|-- Fake_Hotel_Review_Detection.ipynb
|-- README.md
|-- TEAM_PLAN.md
|-- requirements.txt
|-- data/
|   `-- deceptive-opinion.csv       # approved local file; ignored by Git
`-- docs/
    `-- PROJECT_REQUIREMENTS.md
```

## Set up and run

The verified environment uses **Python 3.13.7** on Windows. From the repository root, create the environment and install the pinned dependencies:

```powershell
py -3.13 --version
py -3.13 -m venv .venv-py313
.\.venv-py313\Scripts\python.exe -m pip install -r requirements.txt
.\.venv-py313\Scripts\python.exe -m pip check
.\.venv-py313\Scripts\python.exe -m ipykernel install --user --name group2-mlp-py313 --display-name "Python 3.13.7 - Group 2 MLP"
```

Use Python 3.13.7 for the environment. If the launcher selects a different 3.13 release, create the environment with the path to the verified 3.13.7 interpreter.

The data originates from the Deceptive Opinion Spam Corpus by Ott and colleagues; this project uses the professor-approved CSV distributed through the [Kaggle dataset page](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus). Sign in to Kaggle if prompted, download the approved CSV, and place it at `data/deceptive-opinion.csv`. Verify the file before running:

```powershell
Get-FileHash -Algorithm SHA256 data\deceptive-opinion.csv
```

The expected SHA-256 is `e98f9f9497fb9e056b7f5870b2fd551e706dcca8de3fd8269f9f1f0de71e3a77`. Do not continue if the hash differs. If Kaggle access or download is unavailable, contact Group 2 or the instructor to arrange a direct handover of the group's approved copy through an appropriate private course channel. The group retains that copy locally at `data/deceptive-opinion.csv`; it is ignored by Git and is not publicly downloadable. After receiving a copy, place it at the path above and verify its hash. The raw CSV is not committed here.

Start Jupyter from the repository root so the notebook's relative dataset path resolves:

```powershell
.\.venv-py313\Scripts\python.exe -m jupyter notebook
```

Open `Fake_Hotel_Review_Detection.ipynb`, select **Python 3.13.7 - Group 2 MLP**, then choose **Restart Kernel and Run All Cells**. This updates the notebook's saved outputs. The notebook verifies the CSV and frozen partition checksums during execution.

All four contributions were independently reviewed, approved, and merged. For Koushik's final contribution, `UbaidUllah777` independently reproduced commit `94adc972b51f0c4c1d904631696e2e4111b8db30` and approved PR #4. The approved integrated implementation is on `main` at `d388e55cdbcc2d5a35b8fd4c3db70bf27764a1e4`. The [team plan](TEAM_PLAN.md#koushiks-pca-review-and-integration-record) records the runtime evidence. Presentation delivery, final submission, and confirmation of the required submission format remain pending. [PR #4](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/4)

## References

- [Deceptive Opinion Spam Corpus on Kaggle](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)
- Ott, Choi, Cardie, and Hancock (2011), [Finding Deceptive Opinion Spam by Any Stretch of the Imagination](https://aclanthology.org/P11-1032/)
- Ott, Cardie, and Hancock (2013), [Negative Deceptive Opinion Spam](https://aclanthology.org/N13-1053/)
- The authors' original corpus archive includes a CC BY-NC-SA 3.0 license file. Kaggle-specific license metadata has not been independently verified. See the [original archive](https://myleott.com/op_spam_v1.4.zip) and [license terms](https://creativecommons.org/licenses/by-nc-sa/3.0/).
