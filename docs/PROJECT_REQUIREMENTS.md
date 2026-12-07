# Text Classification with Dimensionality Reduction

**Selected topic** — Fake Hotel Review Detection Using TF-IDF, SVD and PCA

**Conestoga College, Group 2** — Ubaid Ullah, Sukhchain Singh, Ved Vishal Patel, and Koushik Balne

**Course weight** — 30% of the total grade

The professor approved the Deceptive Opinion Spam Corpus with 1,600 documents in place of the approximate 2,000-document target. The expected sample has 20 Chicago hotels and 400 reviews in each combination of deception label and sentiment. The binary target encodes truthful as 0 and deceptive as 1. Sentiment is used to describe the sample. [Kaggle dataset](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

## Official project requirements

| ID | Requirement | Evidence needed for completion |
| --- | --- | --- |
| R1 | Load, preprocess, and explore the dataset. Use a 75% training and 25% test split. | Notebook audit, preprocessing explanation, and frozen partition sizes and distributions. Phase 1 covers the audit and split feasibility. |
| R2 | Extract TF-IDF features and explain term importance. Examine vocabulary size and sample features. Visualize the TF-IDF matrix structure. | Observed vocabulary size, representative features, and a labeled matrix visualization with interpretation. |
| R3 | Train a Multinomial Naive Bayes baseline on TF-IDF. | Fitted baseline and its held-out results. |
| R4 | Use Truncated SVD to reduce approximately 500–5,000 TF-IDF features to 50–100 components. Visualize explained variance and explain latent semantic relationships. | Observed input and output dimensions, explained variance visualization, and interpretation of example latent relationships. |
| R5 | Train Logistic Regression on SVD-reduced features and compare accuracy and speed against the baseline. | Held-out accuracy comparison and separate timings for model fit and preprocessing and transformation. |
| R6 | Standardize TF-IDF before applying PCA. Use the same number of PCA and SVD components and compare explained variance curves. | Train-fitted standardization, equal component counts, and labeled curves. Explain that standardization changes the variance being measured. |
| R7 | Train Logistic Regression on PCA-reduced features and compare all three models. | Held-out metrics, training times, and written comparison across all three models. |
| R8 | Visualize all three confusion matrices side by side. | Three annotated panels with labeled axes. |
| E1 | Use `sklearn.metrics.confusion_matrix` for each model. Produce an individual annotated heatmap labeled **True Label** and **Predicted Label**. Include TN, FP, FN, and TP. | Three individual heatmaps and their counts. |
| E2 | Calculate accuracy, precision, recall, and F1-score for each model. Explain correct classifications, both error types, and which class is harder to predict. | Three sets of metrics and written interpretation tied to observed counts. |

## Grading rubric

| Criterion | Points | Evidence |
| --- | ---: | --- |
| Code quality | 12 | Readable, maintainable, reproducible Python and consistent evaluation across the three pipelines. |
| Explanations, depth, and graphs | 12 | Markdown answers grounded in computed results and labeled, interpreted figures. |
| Presentation | 6 | Clear notebook structure, saved outputs, readable comparisons, participant names, setup instructions, and repository access. |
| **Total** | **30** | |

## Technical standards from the project brief

- Write readable Python, use relative paths, and use `random_state=42` wherever an operation accepts and needs a random seed.
- Use review text as the sole predictive input. Use label values as the target and hotel, source, fold (if available), and sentiment only for audit or split design.
- Check for missing or blank text, exact and normalized review duplicates, and conflicting targets before partitioning. Preserve negations and other meaningful language. Review any stop-word policy before using it.
- Investigate hotel-disjoint 75/25 feasibility with 15 training hotels and 5 test hotels before choosing a split. Use identical training and test documents for all models. Fit the vocabulary, IDF, scaling, SVD, PCA, and classifiers on training data only. Use training-only validation for any parameter decisions and evaluate on the frozen test set after these decisions.
- Use dense conversion only in the standardized PCA pipeline where needed. Keep both Logistic Regression configurations identical and use the same component count for SVD and PCA.
- Report classifier training time separately from preprocessing and feature transformations. Use measured results in the final markdown analysis and cite the dataset and original papers. Record group contributions only when verified.
- Explain collection bias and generalization limits. Verify dataset licensing before any raw data commit. Keep student IDs out of public repository files unless explicitly authorized. Keep the deliverable focused on the notebook and specified artifacts.

## Proposed implementation choices

- Use a 15-hotel training set and a 5-hotel test set, subject to group review. The raw CSV contains 80 reviews per hotel, with 20 in each category. A 15/5 split would yield 1,200/400 documents and 300/100 in each category. All four duplicate pairs are within a single hotel, so exact or normalized duplicate text need not cross the partitions. Review duplicate handling and recheck document counts before freezing the split.
- Set the TF-IDF feature cap to about 5,000. Start with 100 components for both SVD and PCA if the training matrix dimensions and the effective vocabulary support it. Use the observed feature count in the report.
- Use Unicode NFKC normalization, case folding, and whitespace collapsing for the duplicate audit. Review feature preprocessing and the final duplicate policy before training.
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

### Final deliverables

- [ ] D1 (R1–R8, E1–E2). Fully executed Jupyter notebook with saved outputs and a verified 75/25 split.
- [ ] D2 (E1). Three individual annotated confusion matrix visualizations, each with labeled axes and TP, TN, FP, and FN.
- [ ] D3 (R8). Side-by-side confusion matrix comparison.
- [ ] D4 (R1–R8, E1–E2). Written Markdown analysis answering the required questions using computed results.
- [ ] D5 (R5, R7, E2). Model comparison chart covering accuracy, precision, recall, and F1-score. Report classifier fit times separately from transform times.
- [ ] D6. Submission README with the final execution instructions and participant names.
- [ ] D7. Accessible GitHub repository containing the reviewed submission.

## Dataset license evidence

The publisher's v1.4 archive includes a `LICENSE` file specifying Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported. The Kaggle CSV is a separate distribution. The authors' archive verifies the upstream license, while Kaggle-specific license metadata remains unverified. Keep the raw CSV local and review applicable license terms before redistribution. [Original corpus archive](https://myleott.com/op_spam_v1.4.zip) · [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)
