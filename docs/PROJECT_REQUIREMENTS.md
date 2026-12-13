# Text Classification with Dimensionality Reduction

**Selected topic** — Fake Hotel Review Detection Using TF-IDF, SVD and PCA

**Conestoga College, Group 2** — Ubaid Ullah, Sukhchain Singh, Ved Vishal Patel, and Koushik Balne

**Course weight** — 30% of the total grade

The professor approved the Deceptive Opinion Spam Corpus with 1,600 documents in place of the approximate 2,000-document target. The raw sample has 20 Chicago hotels and 400 reviews in each combination of deception label and sentiment. The binary target encodes truthful as 0 and deceptive as 1. Sentiment is used to describe the sample. [Kaggle dataset](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

## Official project requirements

| ID | Requirement | Evidence needed for completion | Status |
| --- | --- | --- | --- |
| R1 | Load, preprocess, and explore the dataset. Use a 75% training and 25% test split. | Notebook sections on CSV integrity, cleaning, corpus counts, training lengths, and the frozen partition. | Implemented and verified |
| R2 | Extract TF-IDF features and explain term importance. Examine vocabulary size and sample features. Visualize the TF-IDF matrix structure. | Observed vocabulary size, representative features, and a labeled matrix visualization with interpretation. | Implemented and verified |
| R3 | Train a Multinomial Naive Bayes baseline on TF-IDF. | Fitted baseline and its held-out results. | Implemented and verified |
| R4 | Use Truncated SVD to reduce approximately 500–5,000 TF-IDF features to 50–100 components. Visualize explained variance and explain latent semantic relationships. | Observed input and output dimensions, explained variance visualization, and interpretation of example latent relationships. | Implemented and verified |
| R5 | Train Logistic Regression on SVD-reduced features and compare accuracy and speed against the baseline. | Held-out accuracy comparison and separate timings for model fit and preprocessing and transformation. | Implemented and verified |
| R6 | Standardize TF-IDF before applying PCA. Use the same number of PCA and SVD components and compare explained variance curves. | Train-fitted standardization, equal component counts, and labeled curves. Explain that standardization changes the variance being measured. | Implemented and verified |
| R7 | Train Logistic Regression on PCA-reduced features and compare all three models. | Held-out metrics, training times, and written comparison across all three models. | Implemented and verified |
| R8 | Visualize all three confusion matrices side by side. | Three annotated panels with labeled axes. | Implemented and verified |
| E1 | Use `sklearn.metrics.confusion_matrix` for each model. Produce an individual annotated heatmap labeled **True Label** and **Predicted Label**. Include TN, FP, FN, and TP. | Three individual heatmaps and their counts. | Implemented and verified |
| E2 | Calculate accuracy, precision, recall, and F1-score for each model. Explain correct classifications, both error types, and which class is harder to predict. | Three sets of metrics and written interpretation tied to observed counts. | Implemented and verified |

## Current completion status

The notebook implementation for R1–R8 and E1–E2 is complete and independently verified. PRs #1 through #4 were approved and merged. The five live remote branches were verified at integrated commit `d388e55cdbcc2d5a35b8fd4c3db70bf27764a1e4`.

| Status | Items |
| --- | --- |
| Implemented and verified | R1-R8, E1-E2, and notebook deliverables D1-D5. |
| Implemented and independently reviewed | Phase 5B documentation updates, including D6 (README). |
| Integrated and accessible | The reviewed technical implementation is on GitHub in `main` (D7). |
| Still pending | Confirm the course submission format and required access, deliver the in-class presentation, and submit the project. |


## Grading rubric

| Criterion | Points | Evidence |
| --- | ---: | --- |
| Code quality | 12 | Readable, maintainable, reproducible Python and consistent evaluation across the three pipelines. |
| Explanations, depth, and graphs | 12 | Markdown answers grounded in computed results and labeled, interpreted figures. |
| Presentation | 6 | Clarity, organization, and delivery during the in-class presentation. The notebook, figures, and repository support the presentation. |
| **Total** | **30** | |

## Additional Group 2 technical standards

The official task list and grading criteria are above. These team standards guide how Group 2 verifies and implements that work.

- Write readable Python, use relative paths, and use `random_state=42` wherever an operation accepts and needs a random seed.
- Use review text as the sole predictive input. Use label values as the target and hotel, source, fold (if available), and sentiment only for audit or split design.
- Check for missing or blank text, exact and normalized review duplicates, and conflicting targets before partitioning. Preserve negations and other meaningful language. Review any stop-word policy before using it.
- Use the frozen hotel-disjoint partition with 15 training hotels and 5 test hotels across all models. Fit the vocabulary, IDF, scaling, SVD, PCA, and classifiers on training data only. If cross-validation is used, group by hotel and fit learned preprocessing inside each training fold. Evaluate on the frozen test set after all settings are agreed.
- Keep complete TF-IDF matrices sparse except for standardized PCA where needed. A small labeled slice can be made dense for the TF-IDF heatmap. Keep both Logistic Regression configurations identical and use the same component count for SVD and PCA.
- Report classifier training time separately from preprocessing and feature transformations. Use measured results in the final markdown analysis and cite the dataset and original papers. Record group contributions only when verified.
- Explain collection bias and generalization limits. Verify dataset licensing before any raw data commit. Keep student IDs out of public repository files unless explicitly authorized. Keep the deliverable focused on the notebook and specified artifacts.

## Group 2 implementation decisions

- Verify the approved CSV by SHA-256 and validate its schema and value domains. Use Unicode NFKC, case folding, and collapsed whitespace for duplicate matching. Keep the first occurrence in CSV order and preserve its original row ID and text. Cleaning removed four repetitions, leaving 1,596 reviews.
- The notebook selected 15 training hotels with 1,197 reviews and five test hotels with 399 reviews by enumerating eligible hotel combinations and using seed 42. Both partitions cover all four categories. Hotel, row ID, and exact and normalized text overlap are zero.
- Phase 2 uses training-fitted L2-normalized TF-IDF over lowercase unigrams, with straight and curly apostrophes retained inside contractions, no stop list, minimum document frequency of two, and a feature cap of 5,000. The corrected tokenizer yields 4,454 terms and sparse matrices of 1,197 × 4,454 for training and 399 × 4,454 for testing.
- Sukhchain reported the group’s confirmed settings on December 7, 2026. Use Multinomial Naive Bayes with `alpha=1.0` and `fit_prior=True`, Truncated SVD and PCA with `n_components=100` and `random_state=42`, and `StandardScaler` before PCA. Both reduced pipelines use Logistic Regression with `solver="lbfgs"`, `C=1.0`, and `max_iter=1000`. Follow the [configuration agreement](../TEAM_PLAN.md#final-model-configuration-agreement) for remaining defaults, training-only fitting, and documenting technical deviations independently of held-out scores.
- Use a consistent truthful/deceptive class order, a shared color scale for the comparison panels, and deceptive (1) as the positive class. Use each class's recall to explain which is harder to predict.
- Use the papers and the observed source-by-label counts to discuss collection bias. The deceptive class comes from Mechanical Turk and the truthful class from review websites in this corpus. An evaluation within Chicago does not establish performance on other markets, sources, or naturally occurring fake reviews. [Ott et al. (2011)](https://aclanthology.org/P11-1032/) · [Ott et al. (2013)](https://aclanthology.org/N13-1053/)

## Completion checklist

### Phase 1

- [x] P1. Inspected the branch, status, tracked files, and remote configuration.
- [x] P2. Created the local virtual environment, verified Python and dependency imports, and passed `pip check`. Recorded the direct dependency versions in `requirements.txt`.
- [x] P3. Confirmed that the relocated CSV matches its original SHA-256. Checked the ignore rules for the raw dataset, environment, caches, checkpoints, secrets, and generated exports.
- [x] P4. Verified the upstream corpus license and recorded the source and Kaggle metadata status below.
- [x] P5. Documented the project scope, rubric, participant names, dataset sources, and setup commands.
- [x] P6. Executed and saved all six code cells with the schema, data-quality checks, category and hotel counts, and split feasibility.
- [x] ChatGPT independently inspected the six published Phase 1 files and saved outputs at `866a5eb2229782fa5cef1880e2b462add9ed280f`. The static code review passed.
- [x] Sukhchain reported successful independent execution against the approved CSV and approved Ubaid’s work. [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

### Phase 2 — Ubaid Ullah

- [x] R1. Verify CSV integrity, clean normalized duplicates, and validate target values and retained original row IDs.
- [x] R1. Compare raw and cleaned counts, audit collection bias, and describe training review lengths with tables and labeled plots.
- [x] R1. Freeze the exact 75/25 hotel-disjoint split and verify all partition and overlap assertions.
- [x] R2. Fit TF-IDF on training text, transform both partitions, and report vocabulary, matrix structure, sparse statistics, feature examples, and timings.
- [x] Address the Phase 2 static review finding by correcting curly-apostrophe tokenization and rerunning the assertions.
- [x] Teammate reproduction, approval, and integration before the baseline handover. PR #1 merged into `main` at `7b4311c777dd311df3dc52b4e2f265676eaf3f2c`. [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

### Sukhchain Singh — baseline and evaluation

Ubaid Ullah independently reproduced and approved Sukhchain Singh's Naive Bayes contribution on December 9, 2026, at reviewed commit `abce49d80203b11ca98af7bdc924688091648dd8`. It merged into `main` the same day at `39ab2a1944d436a2db1c7e2ae2ac066ca6cddc5b`. [PR #2](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/2)

Sukhchain completed R3 and the baseline portions of E1, E2, D2, D4, and D5. The independent review reproduced all 30 baseline code cells, seven figures, both checksums, and the published Naive Bayes predictions and metrics.

### Ved Vishal Patel — SVD and Logistic Regression

| Requirement or deliverable | Evidence in the SVD contribution | Current project status |
| --- | --- | --- |
| R4 | Training-only Truncated SVD projects 4,454 sparse TF-IDF features onto 100 components; the notebook includes variance curves (32.34% cumulative at 100) and signed-term analysis. | Implemented and verified. |
| R5 | Logistic Regression on SVD achieved 82.46% held-out accuracy. Classifier, preparation, and inference timings are reported separately. | Implemented and verified in the three-model comparison. |
| E1, D2 | SVD has an annotated individual confusion matrix `[[168, 31], [39, 161]]`. | All three individual matrices are present and verified. |
| E2, D4 | SVD metrics, errors, class recall, timing, scope, and five-fold pooled validation are reported. | Three-model analysis and final conclusions are complete. |
| D5 | The SVD contribution includes a two-model comparison and timing analysis. | Extended to all three models and verified. |
| D6 | Earlier README covered setup and baseline/SVD results. | Updated for PCA, all final results, and limitations; Phase 5B documentation is approved. |

At the SVD handover, the then-current notebook version ran in a fresh Python 3.13.7 kernel with pinned dependencies and contained 38 executed code cells and 10 figures. Ubaid subsequently independently reviewed and approved Ved's contribution in [PR #3](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/3), reviewing commit `5af85e5ce1c224aa6ea8bf9f6f12458a9f0c5dd6`. The recorded review reproduced the 38 code cells and 10 figures, both checksums and the prior Naive Bayes/SVD predictions and metrics, SVD variance and signed loadings, and all five grouped-validation folds, with no execution errors or convergence warnings. PR #3 merged into `main` at `3f435e8b5f171cfe61a2a798d5bcb0fa67ec94c0`.

### Koushik Balne - PCA and final comparison

- [x] StandardScaler is fitted on training TF-IDF only; PCA uses 100 components and `random_state=42`; Logistic Regression uses the agreed configuration. Held-out evaluation uses the frozen 399 reviews.
- [x] Complete five-fold hotel-grouped PCA validation with fold-specific vectorizer, scaler, PCA, and classifier fits on training folds only. Pooled results use one out-of-fold prediction for each of the 1,197 training reviews.
- [x] Complete the PCA/SVD variance comparison, three-model held-out and grouped comparison tables, model metrics chart, individual confusion matrices, and combined confusion-matrix figure.
- [x] Complete the notebook's final analytical conclusion and collection-source/generalization limitations (Phases 4A/4B and 5A).

### Phase 5B documentation status

The README, team plan, and this requirements checklist were updated from the reviewed notebook in Phase 5B. The independent runtime review, approval, and integration of the final contribution are recorded below.


### Final deliverables

| ID | Deliverable | Status |
| --- | --- | --- |
| D1 | Fully executed Jupyter notebook with saved outputs and verified 75/25 split. | Implemented and verified; fresh Python 3.13.7 execution passed. |
| D2 | Three individual annotated confusion matrices with labeled axes and TN, FP, FN, and TP. | Implemented and verified. |
| D3 | Side-by-side three-model confusion-matrix comparison. | Implemented and verified. |
| D4 | Written Markdown analysis answering requirements using computed results. | Implemented and verified in the notebook. |
| D5 | Model comparison chart for accuracy, precision, recall, and F1; classifier fit time separate from transformation time. | Implemented and verified. |
| D6 | Submission README with execution instructions and participant names. | Implemented, verified, and approved in Phase 5B. |
| D7 | Accessible GitHub repository containing the reviewed submission. | Reviewed implementation merged and accessible on `main`. Confirm course-specific access and submission format before submitting. |

Koushik's implementation commit `bb0ba606d60bf6d6546247ae27cc1a23a40bd626` and correction commit `2bf10fcebac9c2b80d616863a37d5d33e96bdaa9` are part of PR #4. `UbaidUllah777` independently reproduced commit `94adc972b51f0c4c1d904631696e2e4111b8db30` and approved the PR. The merge commit is `d388e55cdbcc2d5a35b8fd4c3db70bf27764a1e4`. [PR #4](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/4)

The independent runtime review matched Python 3.13.7 and all nine dependency pins. All 47 code cells and assertions in the 87-cell notebook passed, with zero execution errors and convergence warnings. All 15 figures reproduced byte for byte. Both checksums, all six confusion matrices, all three held-out prediction sets, and all three grouped-validation pipelines matched. [PR #4](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/4)


## Dataset license evidence

The publisher's v1.4 archive includes a `LICENSE` file specifying Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported. Kaggle's dataset metadata lists version 2 under Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International. Kaggle's downloadable CSV matched the approved local CSV byte for byte. The original corpus comparison matched all 1,600 rows and their metadata after accounting for Kaggle's substitution of single quotes for double quotes in review text. The upstream license's Section 4(b)(ii) permits distributing adaptations under a later version with the same license elements. [Original corpus archive](https://myleott.com/op_spam_v1.4.zip) · [Kaggle dataset metadata](https://www.kaggle.com/api/v1/datasets/view/rtatman/deceptive-opinion-spam-corpus) · [Upstream legal code](https://creativecommons.org/licenses/by-nc-sa/3.0/legalcode.en)

The raw CSV was originally kept local pending verification of Kaggle-specific terms. The local reproducibility proposal includes the exact approved CSV and its dataset notice. It uses a path-specific Git attribute to preserve the verified bytes. Independent review and integration of the reproducibility change are pending. [Dataset license and attribution](../data/LICENSE.md)
