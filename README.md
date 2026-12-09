# Fake Hotel Review Detection Using TF-IDF, SVD and PCA

Conestoga College · Group 2 · Text Classification with Dimensionality Reduction

**Group members** — Ubaid Ullah, Sukhchain Singh, Ved Vishal Patel, and Koushik Balne.

The project will use hotel review text to predict whether a review is truthful (0) or deceptive (1). All three classifiers will use the same held-out documents so their accuracy, precision, recall, F1, confusion matrices, and classifier training times can be compared directly.

| Model | Features | Status |
| --- | --- | --- |
| Multinomial Naive Bayes | Sparse TF-IDF | Approved and merged via PR #2 |
| Logistic Regression | TF-IDF reduced with Truncated SVD | Implemented and verified on Ved's branch. Teammate review pending. |
| Logistic Regression | Standardized TF-IDF reduced with PCA | Pending |

## Project status

Ubaid Ullah completed the dataset audit, cleaning, exploratory analysis, frozen hotel-disjoint split, and training-fitted TF-IDF. Sukhchain Singh reported a successful independent notebook run against the approved CSV in the approving review for PR #1. The work was merged into `main` at `7b4311c777dd311df3dc52b4e2f265676eaf3f2c`. [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

Ubaid Ullah independently reproduced and approved Sukhchain Singh's Naive Bayes contribution on December 9, 2026, at reviewed commit `abce49d80203b11ca98af7bdc924688091648dd8`. It merged into `main` the same day at `39ab2a1944d436a2db1c7e2ae2ac066ca6cddc5b`. [PR #2](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/2)

Ved Vishal Patel completed training-only Truncated SVD, the held-out Logistic Regression evaluation, and a five-fold training-only grouped validation check. Teammate reproduction and approval of Ved's work are pending. Koushik's standardized PCA pipeline and the final three-model comparisons are pending.

The [notebook](Fake_Hotel_Review_Detection.ipynb) contains the implementation and saved outputs. See the [requirements checklist](docs/PROJECT_REQUIREMENTS.md) for coverage and the [team plan](TEAM_PLAN.md) for the frozen split, confirmed settings, and the technical handovers.

## Multinomial Naive Bayes baseline

| Input or result | Published value |
| --- | ---: |
| Training-fitted TF-IDF features | 4,454 |
| Training reviews | 1,197 |
| Held-out reviews | 399 |
| Correct predictions | 335 |
| Incorrect predictions | 64 |
| True negatives (TN) | 146 |
| False positives (FP) | 53 |
| False negatives (FN) | 11 |
| True positives (TP) | 189 |

| Metric | Final held-out test | Pooled training-only grouped validation |
| --- | ---: | ---: |
| Accuracy | 83.96% | 85.21% |
| Precision | 78.10% | 80.79% |
| Recall | 94.50% | 92.50% |
| F1-score | 85.52% | 86.25% |

The cleaned corpus contains 1,596 reviews, with 796 truthful and 800 deceptive. The frozen training split contains 1,197 reviews across 15 hotels, with 597 truthful and 600 deceptive. The final test contains 399 reviews from five held-out hotels, with 199 truthful and 200 deceptive. The pooled validation column uses out-of-fold predictions from five hotel-grouped folds within the training partition. Deceptive reviews (1) are the positive class. Truthful recall was 73.37%, with 53 truthful reviews flagged as deceptive. Deceptive recall was 94.50%, with 11 deceptive reviews missed.

## Truncated SVD and Logistic Regression

The training-fitted SVD reduces 4,454 TF-IDF features to 100 component scores, a 97.75% reduction in feature count. The components retain 32.34% of training TF-IDF variance. The notebook includes the individual and cumulative variance curves and interprets selected signed word weights.

| Held-out metric | Naive Bayes | SVD + Logistic Regression | SVD minus baseline |
| --- | ---: | ---: | ---: |
| Accuracy | 83.96% | 82.46% | −1.50 pp |
| Precision | 78.10% | 83.85% | +5.75 pp |
| Recall | 94.50% | 80.50% | −14.00 pp |
| F1 | 85.52% | 82.14% | −3.38 pp |
| Correct / incorrect | 335 / 64 | 329 / 70 | |

The SVD confusion matrix was `[[168, 31], [39, 161]]`. False positives fell from 53 to 31 and false negatives rose from 11 to 39. Deceptive reviews had lower recall (80.50%) than truthful reviews (84.42%). Five training-only hotel-grouped folds yielded the pooled matrix `[[514, 83], [124, 476]]` and 82.71% accuracy.

| Stage in the saved run | Naive Bayes | SVD + Logistic Regression |
| --- | ---: | ---: |
| Classifier fit | 0.038006 s | 0.005899 s |
| Classifier prediction | 0.000464 s | 0.000689 s |
| Total training | 0.281766 s | 0.514684 s |
| Total held-out inference | 0.038618 s | 0.042400 s |

Total training includes one TF-IDF fit and training transform per pipeline, plus SVD fit and training transform for the reduced pipeline. Held-out inference includes one TF-IDF test transform per pipeline and the SVD test transform for the reduced pipeline. Timings are machine-dependent. The comparison changes both the feature representation and classifier.

## Dataset

The professor-approved Deceptive Opinion Spam Corpus contains 1,600 reviews across 20 Chicago hotels, with 400 reviews in each combination of deception label and sentiment. The local CSV belongs at `data/deceptive-opinion.csv`. The `data/` directory is ignored by Git. [Kaggle dataset](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

The authors' original v1.4 archive includes a license file specifying Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported. The raw CSV is kept local. [Original corpus archive](https://myleott.com/op_spam_v1.4.zip) · [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)

The CSV identifies all deceptive reviews as Mechanical Turk submissions and all truthful reviews as web reviews. The models may learn differences in writing style tied to how reviews were collected. A hotel-level holdout can test transfer to other hotels in the sample, while performance on other cities, platforms, time periods, or naturally occurring deceptive reviews remains unknown. [Ott et al. (2011)](https://aclanthology.org/P11-1032/) · [Ott et al. (2013)](https://aclanthology.org/N13-1053/)

## Run the notebook

1. Open a terminal at the repository root. The verified setup uses Python 3.13.7 on Windows. Choose either a virtual environment or Conda and install the pinned dependencies.

   **Windows PowerShell**

   ```powershell
   py -3.13 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   .\.venv\Scripts\python.exe -m pip check
   ```

   **macOS or Linux**

   ```bash
   python3.13 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   .venv/bin/python -m pip check
   ```

   **Conda option**

   With Conda installed, create the environment if it is absent. If `hotel_reviews` already exists, activate it and verify its Python version and package pins.

   ```bash
   conda create -n hotel_reviews python=3.13.7 pip
   conda activate hotel_reviews
   python --version
   python -m pip install -r requirements.txt
   python -m pip check
   ```

2. Create a `data` directory in the repository root. On Kaggle, select **Download** and sign in if prompted. Open the downloaded archive and extract `deceptive-opinion.csv` into `data`. If the download is unavailable, use the group's approved copy. The notebook reads `data/deceptive-opinion.csv` relative to the repository root. [Kaggle download page](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

3. From the repository root, compute the CSV's SHA-256 and compare it with the audited value in the [team plan](TEAM_PLAN.md#dataset-and-environment-setup). The notebook also verifies the checksum before loading the CSV.

   | System | Command |
   | --- | --- |
   | Windows PowerShell | `Get-FileHash -Algorithm SHA256 data/deceptive-opinion.csv` |
   | macOS | `shasum -a 256 data/deceptive-opinion.csv` |
   | Linux | `sha256sum data/deceptive-opinion.csv` |

4. To reproduce the saved results, execute all cells from the repository root. The commands below update the notebook outputs. For a separate verification copy, omit `--inplace` and pass an output directory outside the repository.

   **Windows PowerShell**

   ```powershell
   .\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace Fake_Hotel_Review_Detection.ipynb
   ```

   **macOS or Linux**

   ```bash
   .venv/bin/python -m nbconvert --to notebook --execute --inplace Fake_Hotel_Review_Detection.ipynb
   ```

   **Active Conda environment**

   ```bash
   python -m nbconvert --to notebook --execute --inplace Fake_Hotel_Review_Detection.ipynb
   ```

## Research references

- Myle Ott, Yejin Choi, Claire Cardie, and Jeffrey T. Hancock (2011). [Finding Deceptive Opinion Spam by Any Stretch of the Imagination](https://aclanthology.org/P11-1032/)
- Myle Ott, Claire Cardie, and Jeffrey T. Hancock (2013). [Negative Deceptive Opinion Spam](https://aclanthology.org/N13-1053/)
