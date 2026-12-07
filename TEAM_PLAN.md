# Group 2 team plan

**Conestoga College · Text Classification with Dimensionality Reduction**

**Project** — Fake Hotel Review Detection Using TF-IDF, SVD and PCA

The project uses review text to classify hotel reviews as truthful (0) or deceptive (1). It compares a TF-IDF Multinomial Naive Bayes baseline with Logistic Regression on Truncated SVD features and on standardized PCA features. The professor approved the Deceptive Opinion Spam Corpus, which contains 1,600 reviews of 20 Chicago hotels. Sentiment is used for dataset analysis. [Approved Kaggle dataset](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

The [official requirements and deliverables](docs/PROJECT_REQUIREMENTS.md) define R1–R8, E1–E2, and D1–D7. The project is worth 30% of the course grade.

| Official grading criterion | Points |
| --- | ---: |
| Code quality | 12 |
| Explanations, depth, and graphs | 12 |
| Presentation | 6 |
| **Total** | **30** |

## Team responsibilities

| Contributor | Responsibility | Branch |
| --- | --- | --- |
| Ubaid Ullah | Project setup, dataset preparation, EDA, descriptive statistics, train/test splitting, and TF-IDF extraction | `ubaid/data-tfidf` |
| Sukhchain Singh | Multinomial Naive Bayes baseline, reusable evaluation, metrics, confusion matrices, and error analysis | `sukhchain/naive-bayes` |
| Ved Vishal Patel | Truncated SVD, explained variance, latent semantic analysis, Logistic Regression, evaluation, and baseline comparison | `ved/svd-logistic-regression` |
| Koushik Balne | Standardization, PCA, Logistic Regression, variance comparison, evaluation, and final model comparison charts | `koushik/pca-logistic-regression` |
| All members | Write the Markdown explanations for their own work, maintain documentation, verify results, and prepare their sections of the presentation | Each member's branch |

## Sequential development roadmap

| Order | Work | Dependency and handover |
| --- | --- | --- |
| 1 | **Phase 1 independent review.** Reproduce the notebook audit, check the environment and data safeguards, and record the review results. | Ubaid owns the review branch. A teammate verifies the outputs and the group reviews the proposed duplicate policy. |
| 2 | **Ubaid — data preparation and TF-IDF.** Verify cleaned split feasibility, freeze the shared partition and preprocessing choices, and produce the TF-IDF matrices. | Starts after Phase 1 review. The approved data and TF-IDF changes go into `main` before the baseline starts. |
| 3 | **Sukhchain — baseline and evaluation.** Build Multinomial Naive Bayes and the shared metrics, confusion matrix, and timing outputs. | Starts from `main` after Ubaid's handover. The baseline and evaluation interface go into `main` before the SVD work starts. |
| 4 | **Ved — Truncated SVD and Logistic Regression.** Produce the variance and semantic analyses and prepare the baseline comparison. | Starts from `main` after Sukhchain's handover. Record the approved component count and Logistic Regression configuration for PCA. |
| 5 | **Koushik — standardized PCA and comparison.** Complete the PCA pipeline and assemble the variance, metrics, timing, and confusion matrix comparisons. | Starts from `main` after Ved's handover. Reuse the shared split, evaluation interface, and approved Logistic Regression configuration. |
| 6 | **All members — final verification and presentation.** Run the complete notebook from a fresh kernel, verify the final results and access, and rehearse. | Each contributor verifies their own interpretation. A teammate checks the complete run and accessible submission. |

## Branch and pull request workflow

1. Use `main` for reviewed and approved integrated work. Work in the sequence above. Each contributor uses their own GitHub account and Git author identity for their own work. Record actual authorship and review activity.
2. After the preceding work merges, fetch the remote and update local `main` from the latest approved `origin/main`. Create the assigned branch from that commit, or bring the latest approved `main` into the existing assigned branch. Check for existing remote work before creating or synchronizing a branch and preserve existing history.
3. Before requesting a pull request review, rerun the affected cells, inspect the proposed files and saved outputs, and update the task checklist and handover log. Open the PR against `main` under the contributor's own account. Include the requirement IDs, test results, and any decisions still pending.
4. A teammate other than the author reproduces the relevant checks and records the results in the PR. Resolve review feedback before approval. Record the actual commit SHA and PR link in the handover log when they become available. Merge only after approval, then hand over the approved `main` to the next contributor.

The five live GitHub branches are `main` and the four contributor branches listed above, including `sukhchain/naive-bayes`. Phase 1 code review is pending on `ubaid/data-tfidf`.

## Individual task checklists

### Ubaid Ullah

- [x] Phase 1 environment, ignored raw dataset, audit notebook, and setup documentation are ready for review. See the handover log for preparation and verification details (R1, D6).
- [ ] Reproduce the Phase 1 findings with a teammate and agree on how to handle exact duplicates, normalized matches, and any conflicting targets (R1).
- [ ] Perform exploratory and descriptive statistical analysis, including category and hotel distributions and collection bias. Explain how preprocessing preserves negations (R1).
- [ ] Verify the exact 75/25 hotel-disjoint split on the proposed cleaned dataset. Record the method and audit the final partition before handing off stable row IDs and aligned targets (R1).
- [ ] Fit TF-IDF on training text, transform the test documents with the same vocabulary and IDF, explain term importance, report the vocabulary size and sample features, and visualize the sparse matrix structure (R2).

### Sukhchain Singh

- [ ] Fit the Multinomial Naive Bayes baseline on the shared nonnegative TF-IDF matrices and record the settings and classifier fit time (R3, R5).
- [ ] Build reusable evaluation for accuracy, precision, recall, F1, and TN/FP/FN/TP using `sklearn.metrics.confusion_matrix`. Build the individual annotated heatmap and provide an interface for all three models (E1–E2, D2).
- [ ] Verify evaluation with training-only validation while settings are being selected. Write the baseline's final interpretation of correct classifications, both error types, and which class is harder to predict using the frozen evaluation outputs (R3, E2, D4).

### Ved Vishal Patel

- [ ] Fit Truncated SVD on training TF-IDF, transform both partitions, and report the input size and component count. Plot explained variance and use representative terms to explain latent relationships (R4).
- [ ] Fit and evaluate Logistic Regression with the shared evaluation interface. Record classifier fit and transformation times separately. Compare accuracy and speed against the baseline (R5, E1–E2).
- [ ] Document the SVD component count, Logistic Regression settings, and variance outputs for Koushik's handover (R4–R6).

### Koushik Balne

- [ ] Standardize TF-IDF with training-fitted scaling and fit PCA on standardized training features. Use the same component count as SVD. Compare the variance curves and explain how standardization affects the comparison (R6).
- [ ] Fit Logistic Regression with the same settings as Ved and use the shared evaluation interface. Explain the PCA model's errors using the final observed counts (R7, E1–E2).
- [ ] Produce the three-model chart for accuracy, precision, recall, and F1. Report classifier fit times separately from feature generation, scaling, and reduction times. Assemble the side-by-side confusion matrix figure (R5, R7–R8, D2–D5).

## Phase 1 progress and audit

Phase 1 environment setup, dataset placement, documentation, and the initial notebook audit are complete. The saved outputs in [Fake_Hotel_Review_Detection.ipynb](Fake_Hotel_Review_Detection.ipynb) record the following results. Independent GitHub code review and sign-off are pending.

| Check | Observed Phase 1 result | Group review |
| --- | --- | --- |
| Schema | 1,600 rows × 5 columns. `deceptive`, `hotel`, `polarity`, `source`, and `text` loaded as strings. | Reproduce |
| Labels and sentiment | 800 truthful and 800 deceptive. 800 positive and 800 negative. 400 in each label–sentiment combination. | Reproduce |
| Missing or empty fields | Zero missing values across all columns and zero whitespace-only reviews. | Reproduce |
| Duplicate and label audit | Both exact and normalized checks found four duplicate pairs. Eight rows are involved, with four redundant occurrences. Every pair is truthful-negative and occurs within one hotel. Zero conflicting deception labels. | Reproduce and review cleaning proposal |
| Hotel distribution and raw split | 20 hotels with 80 reviews each, including 20 from each label–sentiment category. Any 15/5 hotel split on the raw file would yield 1,200/400 reviews and 300/100 per category. | Reproduce |
| Collection bias | All 800 deceptive reviews are from Mechanical Turk. Truthful reviews are split between TripAdvisor (400 positive) and other web collection (400 negative in the CSV's `Web` category). | Review the implications for generalization |

### Duplicate proposal and pending split decision

- Preserve the raw CSV byte for byte. The proposal is to retain one occurrence of each duplicate pair in the derived working data, removing four redundant occurrences. The resulting 1,596 reviews would contain 796 truthful and 800 deceptive reviews. This cleaning step is pending.
- The target on the proposed cleaned dataset is 1,197 training and 399 testing documents. Before freezing the split, verify whether 15 training hotels and 5 test hotels can meet those exact totals and retain all four label–sentiment categories in each partition. Record the distribution and agree on the methodology if the exact constraints cannot be met.
- Select the holdout using hotel groups, document counts, and label–sentiment coverage. Keep the same frozen row IDs and labels for all three models. Use only training data for model settings and validation. Withhold test scores from split selection and all parameter decisions.

## Technical decisions and reproducibility

- Use relative paths and `random_state=42` where the operation supports and needs a seed. Keep the raw CSV local. For duplicate auditing, Phase 1 uses Unicode NFKC, case folding, and collapsed whitespace.
- Use review text as the sole feature input. Use deception labels as targets and hotel, sentiment, source, or fold metadata only for the audit or partition design. Preserve negations. Review any stop-word policy before applying it.
- Fit TF-IDF vocabulary and IDF, standardization, SVD, PCA, and classifiers on training data only. Use training-only validation for any selection, respecting hotel groups. Freeze preprocessing and classifier settings before running the final held-out comparison.
- Start with a proposed maximum of about 5,000 TF-IDF features and 100 components for both SVD and PCA, subject to verified training dimensions. Keep TF-IDF sparse for Naive Bayes and SVD. Densify for standardized PCA where needed. Share one Logistic Regression configuration across both reduced pipelines.
- Record vocabulary size, feature matrix shapes, actual component counts, and the environment used. Compare classifier fit times under the same execution conditions. Record feature extraction, scaling, and reduction times separately.
- Interpret collection bias and scope in the final notebook. Differences between crowdsourced and web reviews may drive performance. Evaluation on these Chicago hotels leaves performance on other markets, platforms, time periods, and naturally occurring fake reviews unverified.

### Shared names and evaluation conventions

| Item | Convention |
| --- | --- |
| Dataset and partitions | `reviews` for the raw loaded table, `reviews_clean` for the proposed working table, and `train_indices` and `test_indices` for stable row IDs from the original CSV |
| Text and targets | `X_train_text`, `X_test_text`, `y_train`, and `y_test`, aligned in the same row order for all three models |
| Feature matrices | `X_train_tfidf` and `X_test_tfidf`. Use the same pattern with `_svd` and `_pca` for the reduced representations. |
| Predictions and results | `y_pred_nb`, `y_pred_svd`, and `y_pred_pca`. Store accuracy, precision, recall, F1, confusion matrix counts, and fit time for each model. |
| Class order and plots | Truthful (0) first, deceptive (1) second. Treat deceptive as the positive class. Use `confusion_matrix(y_test, y_pred, labels=[0, 1])` with **True Label** on rows and **Predicted Label** on columns. The cells are TN/FP on the first row and FN/TP on the second. Use a common scale for the comparison plot. |
| Error and timing interpretation | Report metrics and counts from the same predictions. Use class-specific recall and the corresponding error counts to explain the harder class. Report classifier fit and preprocessing/feature transformation separately in seconds. |

## Dataset and environment setup

Follow the [README setup commands](README.md#run-the-phase-1-notebook) from the repository root. The verified environment uses Python 3.13.7 on Windows, a local `.venv`, and the pinned [requirements](requirements.txt). Install the dependencies, run `pip check`, and execute the notebook with the virtual environment's Python.

Select **Download** on Kaggle and extract `deceptive-opinion.csv` to `data/deceptive-opinion.csv`. Anonymous download checks returned HTTP 404 during review preparation. If the signed-in download is unavailable, use the group's approved copy. The audited CSV's SHA-256 is `e98f9f9497fb9e056b7f5870b2fd551e706dcca8de3fd8269f9f1f0de71e3a77`. Keep the raw CSV, virtual environment, credentials, and local generated files out of Git. Upstream licensing and Kaggle metadata status are documented with the official requirements. [Kaggle download page](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

## Handover log

Before handing over work, each contributor adds or updates their entry with the actual date, work completed, tasks remaining, branch, verification results, and known issues. Fill in the commit SHA and PR link once available. Record who performed independent verification and its outcome after review.

| Date | Contributor | Completed tasks | Remaining tasks | Branch | Commit SHA | PR link | Verification results | Known issues |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-07 | Codex (assisted review preparation) | Prepared the review branch, team plan, and dataset download and checksum instructions. | Independent GitHub code review, duplicate-policy decision, and cleaned split feasibility check. | `ubaid/data-tfidf` | See the Git commit containing this entry | Pending | Verified all five live branch names, including `sukhchain/naive-bayes`. All six notebook cells reproduced their saved outputs in a fresh kernel. `pip check` passed. | Anonymous Kaggle download returned HTTP 404. Kaggle-specific license metadata remains unverified. |

### Optional ChatGPT references

Add a sanitized conversation link only when a group member supplies it and confirms it is suitable for the public repository. Record the topic and relevant requirement IDs alongside the link.

## Final quality assurance and presentation

- [ ] Recreate the environment from the pinned requirements and execute the complete notebook from a fresh kernel. Save all outputs and verify the final 75/25 split, group disjointness if approved, duplicate handling, relative paths, and training-only preparation (D1).
- [ ] Confirm the same held-out row IDs and class order across the three models. Verify each individual annotated confusion matrix and the side-by-side figure against predictions (D2–D3).
- [ ] Verify accuracy, precision, recall, F1, fit times, and the model comparison chart. Check written explanations against the actual class errors, TF-IDF, explained variance, timing, and generalization evidence (D4–D5).
- [ ] Review the submission README, setup instructions, participant names, citations, and repository access. Check the tracked files and notebook outputs for credentials, private student information, unauthorized review text, and unnecessary generated files (D6–D7).
- [ ] Agree on the speaking order and rehearse the dataset and leakage controls, the baseline, SVD, PCA, and the final comparison. Each member explains and verifies their own contribution.
