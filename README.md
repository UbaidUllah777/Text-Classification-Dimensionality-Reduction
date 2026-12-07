# Fake Hotel Review Detection Using TF-IDF, SVD and PCA

Conestoga College · Group 2 · Text Classification with Dimensionality Reduction

**Group members** — Ubaid Ullah, Sukhchain Singh, Ved Vishal Patel, and Koushik Balne.

The project will use hotel review text to predict whether a review is truthful (0) or deceptive (1). The three planned classifiers will use the same held-out documents so their accuracy, precision, recall, F1, confusion matrices, and classifier training times can be compared directly.

| Planned model | Features |
| --- | --- |
| Multinomial Naive Bayes | Sparse TF-IDF |
| Logistic Regression | TF-IDF reduced with Truncated SVD |
| Logistic Regression | Standardized TF-IDF reduced with PCA |

## Phase 2 status

The [notebook](Fake_Hotel_Review_Detection.ipynb) contains the raw audit, cleaning, the frozen hotel-disjoint split, training review-length analysis, and sparse TF-IDF features. The [requirements checklist](docs/PROJECT_REQUIREMENTS.md) maps the evidence to the official tasks. The [team plan](TEAM_PLAN.md) lists the selected hotels, exact settings, and baseline handover.

| Phase 2 result | Verified count |
| --- | --- |
| Reviews after cleaning | 1,596 total, with 796 truthful and 800 deceptive |
| Training partition | 1,197 reviews across 15 hotels, with 597 truthful and 600 deceptive |
| Test partition | 399 reviews across five hotels, with 199 truthful and 200 deceptive |
| Sparse TF-IDF | 4,454 training vocabulary terms, with matrices of 1,197 × 4,454 and 399 × 4,454 |

ChatGPT's independent Phase 1 static review passed. The Phase 2 static review passed the audit, split, training-only TF-IDF methodology, and figures. It identified a contraction-tokenization bug. The notebook now uses an explicit Unicode escape for curly apostrophes and verifies that question marks separate words. The figures and results were regenerated locally. Final review of the correction, teammate reproduction and sign-off, and integration are pending.

## Dataset

The professor-approved Deceptive Opinion Spam Corpus contains 1,600 reviews across 20 Chicago hotels, with 400 reviews in each combination of deception label and sentiment. The local CSV belongs at `data/deceptive-opinion.csv`. The `data/` directory is ignored by Git. [Kaggle dataset](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

The authors' original v1.4 archive includes a license file specifying Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported. The raw CSV is kept local. [Original corpus archive](https://myleott.com/op_spam_v1.4.zip) · [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)

The CSV identifies all deceptive reviews as Mechanical Turk submissions and all truthful reviews as web reviews. The models may learn differences in writing style tied to how reviews were collected. A hotel-level holdout can test transfer to other hotels in the sample, while performance on other cities, platforms, time periods, or naturally occurring deceptive reviews remains unknown. [Ott et al. (2011)](https://aclanthology.org/P11-1032/) · [Ott et al. (2013)](https://aclanthology.org/N13-1053/)

## Run the notebook

1. Open a terminal at the repository root. The verified setup uses Python 3.13.7 on Windows. Create the virtual environment and install the pinned dependencies.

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

2. Create a `data` directory in the repository root. On Kaggle, select **Download** and sign in if prompted. Open the downloaded archive and extract `deceptive-opinion.csv` into `data`. If the download is unavailable, use the group's approved copy. The notebook reads `data/deceptive-opinion.csv` relative to the repository root. [Kaggle download page](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

3. From the repository root, compute the CSV's SHA-256 and compare it with the audited value in the [team plan](TEAM_PLAN.md#dataset-and-environment-setup). The notebook also verifies the checksum before loading the CSV.

   | System | Command |
   | --- | --- |
   | Windows PowerShell | `Get-FileHash -Algorithm SHA256 data/deceptive-opinion.csv` |
   | macOS | `shasum -a 256 data/deceptive-opinion.csv` |
   | Linux | `sha256sum data/deceptive-opinion.csv` |

4. Execute all cells and save the outputs to `Fake_Hotel_Review_Detection.ipynb`.

   **Windows PowerShell**

   ```powershell
   .\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace Fake_Hotel_Review_Detection.ipynb
   ```

   **macOS or Linux**

   ```bash
   .venv/bin/python -m nbconvert --to notebook --execute --inplace Fake_Hotel_Review_Detection.ipynb
   ```

## Research references

- Myle Ott, Yejin Choi, Claire Cardie, and Jeffrey T. Hancock (2011). [Finding Deceptive Opinion Spam by Any Stretch of the Imagination](https://aclanthology.org/P11-1032/)
- Myle Ott, Claire Cardie, and Jeffrey T. Hancock (2013). [Negative Deceptive Opinion Spam](https://aclanthology.org/N13-1053/)
