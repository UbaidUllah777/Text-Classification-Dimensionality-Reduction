# Group 2 team plan

**Conestoga College · Text Classification with Dimensionality Reduction**

**Project** — Fake Hotel Review Detection Using TF-IDF, SVD and PCA

The project uses review text to classify hotel reviews as truthful (0) or deceptive (1). The evaluated TF-IDF Multinomial Naive Bayes baseline will be compared with Logistic Regression on Truncated SVD features and standardized PCA features. The professor approved the Deceptive Opinion Spam Corpus, which contains 1,600 reviews of 20 Chicago hotels. Sentiment is used for dataset analysis. [Approved Kaggle dataset](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

The [official requirements and deliverables](docs/PROJECT_REQUIREMENTS.md) define R1–R8, E1–E2, and D1–D7. The project is worth 30% of the course grade.

| Official grading criterion | Points |
| --- | ---: |
| Code quality | 12 |
| Explanations, depth, and graphs | 12 |
| Presentation clarity, organization, and delivery during the in-class presentation | 6 |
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
| 1 | **Phase 1 review.** ChatGPT inspected the published code and saved outputs. | The later independent teammate execution and approval are recorded in PR #1. |
| 2 | **Ubaid — data preparation and TF-IDF.** Cleaning, EDA, the frozen hotel-disjoint split, and shared TF-IDF are complete. | Sukhchain reported successful independent reproduction. PR #1 was approved and merged into `main`. |
| 3 | **Sukhchain — baseline and evaluation.** Completed the baseline, reusable evaluation and plotting, grouped validation, and held-out analysis. | Ubaid reproduced and approved the work. PR #2 merged on December 9, 2026. |
| 4 | **Ved — Truncated SVD and Logistic Regression.** Completed the variance and signed-term analyses, held-out comparison, and grouped validation. | Teammate reproduction, approval, and merge are pending. |
| 5 | **Koushik — standardized PCA and comparison.** Complete the PCA pipeline and assemble the variance, metrics, timing, and confusion matrix comparisons. | Starts from `main` after Ved's handover. Reuse the shared split, evaluation interface, and approved Logistic Regression configuration. |
| 6 | **All members — final verification and presentation.** Run the complete notebook from a fresh kernel, verify the final results and access, and rehearse. | Each contributor verifies their own interpretation. A teammate checks the complete run and accessible submission. |

## Branch and pull request workflow

1. Use `main` for reviewed and approved integrated work. Work in the sequence above. Each contributor uses their own GitHub account and Git author identity for their own work. Record actual authorship and review activity.
2. After the preceding work merges, fetch the remote and update local `main` from the latest approved `origin/main`. Create the assigned branch from that commit, or bring the latest approved `main` into the existing assigned branch. Check for existing remote work before creating or synchronizing a branch and preserve existing history.
3. Before requesting a pull request review, rerun the affected cells, inspect the proposed files and saved outputs, and update the task checklist and handover log. Open the PR against `main` under the contributor's own account. Include the requirement IDs, test results, and any decisions still pending.
4. A teammate other than the author reproduces the relevant checks and records the results in the PR. Resolve review feedback before approval. Record the actual commit SHA and PR link in the handover log when they become available. Merge only after approval, then hand over the approved `main` to the next contributor.

The five live GitHub branches are `main` and the four contributor branches listed above, including `sukhchain/naive-bayes`. Ubaid’s work is integrated into `main`.

## Individual task checklists

### Ubaid Ullah

- [x] Prepared the Phase 1 environment, ignored raw dataset, audit notebook, and setup documentation. See the handover log for preparation and verification details (R1, D6).
- [x] Verify the approved CSV's SHA-256, schema, label and sentiment values, and data integrity. Remove four normalized repetitions and preserve the first occurrence, its original text, and its row ID (R1).
- [x] Compare corpus counts across labels, sentiments, hotels, and sources. Describe training review lengths, collection bias, and how preprocessing preserves negations (R1).
- [x] Freeze the exact 75/25 hotel-disjoint split and verify its counts, category coverage, zero overlap, and aligned row IDs and targets (R1).
- [x] Fit TF-IDF on training text and transform both partitions. Report sparsity, vocabulary, feature weights, and timings. Explain TF-IDF and visualize the sparse structure, the sample heatmap, and mean weights (R2).
- [x] Address the Phase 2 static review finding on curly apostrophes and verify the refreshed outputs locally (R2).
- [x] Record independent teammate reproduction, approval, and integration into `main` (R1–R2). [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

### Sukhchain Singh

- [x] Fit the Multinomial Naive Bayes baseline on the shared nonnegative TF-IDF matrices and record the settings and classifier fit time (R3, R5).
- [x] Build reusable evaluation for accuracy, precision, recall, F1, and TN/FP/FN/TP using `sklearn.metrics.confusion_matrix`. Build the individual annotated heatmap and provide an interface for all three models (E1–E2, D2).
- [x] Run five-fold training-only grouped validation and final held-out baseline evaluation. Interpret correct predictions, both error types, class recall, and limitations (R3, E2, D4).
- [ ] Record independent teammate reproduction, PR approval, and merge of the baseline contribution.

### Ved Vishal Patel

- [x] Fit Truncated SVD on training TF-IDF, transform both partitions, and report the input size and component count. Plot explained variance and use representative terms to explain latent relationships (R4).
- [x] Fit and evaluate Logistic Regression with the shared evaluation interface. Record classifier fit and transformation times separately. Compare accuracy and speed against the baseline (R5, E1–E2).
- [x] Document the SVD component count, Logistic Regression settings, and variance outputs for Koushik's handover (R4–R6).

### Koushik Balne

- [ ] Standardize TF-IDF with training-fitted scaling and fit PCA on standardized training features. Use the same component count as SVD. Compare the variance curves and explain how standardization affects the comparison (R6).
- [ ] Fit Logistic Regression with the same settings as Ved and use the shared evaluation interface. Explain the PCA model's errors using the final observed counts (R7, E1–E2).
- [ ] Produce the three-model chart for accuracy, precision, recall, and F1. Report classifier fit times separately from feature generation, scaling, and reduction times. Assemble the side-by-side confusion matrix figure (R5, R7–R8, D2–D5).

## Phase 1 progress and audit

Phase 1 environment setup, dataset placement, documentation, and the initial audit are complete. ChatGPT independently inspected all six GitHub files and the saved notebook outputs at `866a5eb2229782fa5cef1880e2b462add9ed280f`. The published static inspection covered code and saved outputs. Sukhchain later reported a separate independent execution against the approved CSV in the approving review. The [notebook](Fake_Hotel_Review_Detection.ipynb) retains the initial audit. [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

| Check | Observed Phase 1 result | Group review |
| --- | --- | --- |
| Schema | 1,600 rows × 5 columns. `deceptive`, `hotel`, `polarity`, `source`, and `text` loaded as strings. | Covered by teammate reproduction in PR #1 |
| Labels and sentiment | 800 truthful and 800 deceptive. 800 positive and 800 negative. 400 in each label–sentiment combination. | Covered by teammate reproduction in PR #1 |
| Missing or empty fields | Zero missing values across all columns and zero whitespace-only reviews. | Covered by teammate reproduction in PR #1 |
| Duplicate and label audit | Both exact and normalized checks found four duplicate pairs. Eight rows are involved, with four redundant occurrences. Every pair is truthful-negative and occurs within one hotel. Zero conflicting deception labels. | Covered by teammate reproduction in PR #1 |
| Hotel distribution and raw split | 20 hotels with 80 reviews each, including 20 from each label–sentiment category. Any 15/5 hotel split on the raw file would yield 1,200/400 reviews and 300/100 per category. | Covered by teammate reproduction in PR #1 |
| Collection bias | All 800 deceptive reviews are from Mechanical Turk. Truthful reviews are split between TripAdvisor (400 positive) and other web collection (400 negative in the CSV's `Web` category). | Review the implications for generalization |

## Phase 2 results and shared partition

ChatGPT's independent static review of `15190ed42046ede1a70772adc1d90d3388eb361e` checked all 21 code cells, six saved figures, documentation, and the frozen partition. The cleaning, EDA, split, training-only TF-IDF methodology, and figures passed. The review found that the token pattern accepted a question mark in place of a curly apostrophe. The correction in `fb4f2b8` uses `\u2019` and tests both apostrophe forms and question-mark separation. Sukhchain’s approving review reports a successful independent run. PR #1 merged into `main` at `7b4311c777dd311df3dc52b4e2f265676eaf3f2c`. [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

Cleaning retained the first original CSV occurrence per Unicode NFKC, case-folded, whitespace-collapsed text key. It removed one occurrence from Affinia, one from Monaco, and two from Omni. The raw CSV stays intact. The cleaned dataset contains 1,596 reviews, with 796 truthful and 800 deceptive, and 800 positive and 796 negative. All remaining texts and normalized keys are unique and nonblank, with zero missing fields or conflicting labels.

The notebook sorted hotel identifiers and enumerated the 4,760 five-hotel combinations with an exact 399-document holdout and all four categories present in both partitions. NumPy's seeded generator selected one from that stable list using seed 42. It used only category counts and hotel membership. The frozen row assignment digest is `9e0f942a07fde71ec024733ea5a4942e8d80fccc4a21c9f02ccf90df2f9f5147`.

| Partition | Hotels | Reviews | Truthful (0) | Deceptive (1) |
| --- | --- | ---: | ---: | ---: |
| Train (75%) | Amalfi, Ambassador, Conrad, Fairmont, Hardrock, Homewood, Hyatt, Intercontinental, Knickerbocker, Monaco, Omni, Palmer, Sheraton, Sofitel, Swissotel | 1,197 | 597 | 600 |
| Test (25%) | Affinia, Allegro, Hilton, James, Talbott | 399 | 199 | 200 |

The notebook verifies zero hotel, row ID, exact text, or normalized text overlap. Both partitions preserve the original CSV order, and every cleaned row appears once. The training medians are 126 words for both classes and 698 characters for truthful reviews versus 688.5 for deceptive reviews. The observed length distributions overlap.

TF-IDF uses lowercase unigrams with apostrophes retained within contractions, no stop-word filter, `min_df=2`, `max_features=5000`, smoothed IDF, and L2 normalization. The observed training vocabulary has 4,454 terms. Both matrices are sparse, finite, and nonnegative.

| Matrix | Shape | Nonzero values | Sparsity | All-zero rows |
| --- | --- | ---: | ---: | ---: |
| `X_train_tfidf` | 1,197 × 4,454 | 108,086 | 97.973% | 0 |
| `X_test_tfidf` | 399 × 4,454 | 35,752 | 97.988% | 0 |

## Technical decisions and reproducibility

- Use relative paths and `random_state=42` where the operation supports and needs a seed. Keep the raw CSV local. For duplicate auditing, Phase 1 uses Unicode NFKC, case folding, and collapsed whitespace.
- Use review text as the sole feature input. Use deception labels as targets and hotel, sentiment, source, or fold metadata only for the audit or partition design. Preserve negations. Review any stop-word policy before applying it.
- Fit TF-IDF vocabulary and IDF, standardization, SVD, PCA, and classifiers on training data only. If cross-validation is used, group by hotel and fit each learned transformation within the corresponding training fold. Use the confirmed settings below for final held-out evaluation.
- Keep full TF-IDF matrices sparse for Naive Bayes and SVD. Convert only the small heatmap slice or the standardized PCA inputs where needed. Use the component count and shared Logistic Regression settings in the confirmed agreement below.
- Record vocabulary size, feature matrix shapes, actual component counts, and the environment used. Compare classifier fit times under the same execution conditions. Record feature extraction, scaling, and reduction times separately.
- Interpret collection bias and scope in the final notebook. Differences between crowdsourced and web reviews may drive performance. Evaluation on these Chicago hotels leaves performance on other markets, platforms, time periods, and naturally occurring fake reviews unverified.

### Final model configuration agreement

**December 7, 2026.** Sukhchain Singh reported that the group confirmed the configurations below before final held-out evaluation.

| Pipeline | Agreed settings |
| --- | --- |
| Multinomial Naive Bayes | `alpha=1.0`, `fit_prior=True` |
| Truncated SVD | `n_components=100`, `random_state=42` |
| Standardized PCA | `StandardScaler` before PCA, with PCA set to `n_components=100` and `random_state=42` |
| Logistic Regression for both reduced representations | `solver="lbfgs"`, `C=1.0`, `max_iter=1000` |

Remaining estimator parameters retain the defaults of the pinned dependency versions unless the project plan already specifies them. Fit all learned preprocessing, dimensionality reduction, and classifiers exclusively on training data. Koushik will use an appropriate dense representation and handle memory use when standardizing inputs for PCA. All classifiers will use the same frozen 75/25 partition with deceptive (`1`) as the positive class. Model settings must be selected independently of held-out results. Document and justify any later necessary technical deviation independently of test performance.

### Shared names and evaluation conventions

| Item | Convention |
| --- | --- |
| Dataset and partitions | `reviews` for the raw loaded table, `reviews_clean` for the cleaned table, `split_assignments` for the row-to-partition mapping, and `train_indices` and `test_indices` for the original row IDs in CSV order |
| Text and targets | `X_train_text`, `X_test_text`, `y_train`, and `y_test`, aligned in the same row order for all three models |
| Feature matrices | `tfidf_vectorizer`, `feature_names`, `X_train_tfidf`, and `X_test_tfidf`. Use the same matrix naming pattern with `_svd` and `_pca` for the reduced representations. |
| Predictions and results | `y_pred_nb`, `y_pred_svd`, and `y_pred_pca`. Store numeric metrics, confusion matrix counts, and measured fit and prediction times using `evaluate_model()`. |
| Class order and plots | Truthful (0) first, deceptive (1) second. Treat deceptive as the positive class. Use `confusion_matrix(y_test, y_pred, labels=[0, 1])` with **True Label** on rows and **Predicted Label** on columns. The cells are TN/FP on the first row and FN/TP on the second. Use a common scale for the comparison plot. |
| Error and timing interpretation | Report metrics and counts from the same predictions. Use class-specific recall and the corresponding error counts to explain the harder class. Report classifier fit, prediction, preprocessing, and feature transformation separately in seconds. |

### Handover to Sukhchain

Ubaid's contribution entered `main` via PR #1. Sukhchain reported independent reproduction against the approved CSV in the approving review. Sukhchain then verified the frozen split and TF-IDF handover and completed the baseline, shared evaluation, grouped validation, and held-out analysis on `sukhchain/naive-bayes`. Ubaid Ullah independently reproduced and approved Sukhchain Singh's Naive Bayes contribution on December 9, 2026, at reviewed commit `abce49d80203b11ca98af7bdc924688091648dd8`. It merged into `main` the same day at `39ab2a1944d436a2db1c7e2ae2ac066ca6cddc5b`. [PR #2](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/2) [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1)

### Technical handover to Ved Vishal Patel

Ved started from the approved PR #2 merge on `main` and reused the shared notebook state.

| Variables | Meaning and expected dimensions |
| --- | --- |
| `reviews_clean` | 1,596 cleaned reviews indexed by original CSV row ID |
| `train_indices`, `test_indices` | 1,197 and 399 original row IDs in the frozen order |
| `X_train_text`, `X_test_text` | Ordered text Series of lengths 1,197 and 399 |
| `y_train`, `y_test` | Aligned target Series of lengths 1,197 and 399, with truthful 0 and deceptive 1 |
| `tfidf_vectorizer`, `feature_names` | Training-fitted vectorizer and 4,454 term names in matrix column order |
| `X_train_tfidf`, `X_test_tfidf` | Sparse matrices of shape (1,197, 4,454) and (399, 4,454) |
| `nb_model`, `y_pred_nb` | Fitted Multinomial Naive Bayes baseline and 399 predictions in frozen test order |
| `nb_fit_seconds`, `nb_predict_seconds` | Baseline classifier fit and prediction timings in seconds |
| `nb_results`, `nb_cv_oof_results` | Final held-out baseline results and pooled training-only grouped validation results |

- `evaluate_model(y_true, y_pred, model_name, fit_seconds=None, predict_seconds=None)` takes nonempty one-dimensional binary labels of equal length. For final testing, pass the 399 predictions in the exact order of `test_indices` and `y_test`. Return keys are `model_name`, `n_documents`, `accuracy`, `precision`, `recall`, `f1`, `confusion_matrix`, `tn`, `fp`, `fn`, `tp`, `correct`, `incorrect`, `per_class`, `fit_seconds`, and `predict_seconds`. Each `per_class` entry, keyed by 0 or 1, contains `precision`, `recall`, `f1`, and `support`. Binary metrics use deceptive (1) as positive. A zero denominator yields a metric value of 0. Supply measured times in seconds or leave them as `None`.
- `plot_confusion_matrix(results, ax=None, vmax=None)` returns a Matplotlib axis using the result's 2 × 2 matrix. Class order is `[0, 1]`, with true labels on rows and predicted labels on columns. Pass a subplot axis and a shared `vmax` for the eventual three-model comparison.
- Use the confirmed `TruncatedSVD(n_components=100, random_state=42)` and `LogisticRegression(solver="lbfgs", C=1.0, max_iter=1000)` settings. Fit SVD exclusively on `X_train_tfidf`. Transform both partitions with the training-fitted reducer to shapes (1,197, 100) and (399, 100). Fit Logistic Regression exclusively on the reduced training matrix and `y_train`. Evaluate on the same frozen 399 test rows.
- Record SVD fitting and training and test transformation times separately from classifier fit and prediction. Measure all classifiers under comparable execution conditions. Keep held-out performance out of model selection. Document and justify any necessary technical deviation independently of test performance.
- For semantic analysis, inspect the component loadings in `components_` alongside `feature_names`. Use representative terms and their signed weights to support each interpretation, acknowledging ambiguity when a component mixes themes.

### Technical handover to Koushik Balne

Use the approved CSV and frozen hotel-disjoint split. The 1,197 training rows across 15 hotels and 399 test rows across five hotels follow `train_indices` and `test_indices`. Reuse `X_train_text`, `X_test_text`, `y_train`, and `y_test` in those orders. The row-assignment digest is `9e0f942a07fde71ec024733ea5a4942e8d80fccc4a21c9f02ccf90df2f9f5147`.

| Item | Reuse in the PCA and final comparison sections |
| --- | --- |
| Shared TF-IDF | `tfidf_vectorizer` and `feature_names` define the column order for sparse `X_train_tfidf` (1,197 × 4,454) and `X_test_tfidf` (399 × 4,454). |
| SVD | `svd_model` uses `TruncatedSVD(n_components=100, random_state=42)`. `X_train_svd` and `X_test_svd` contain the 100 component scores. `svd_explained_variance_ratio` holds individual ratios and `svd_cumulative_variance` holds their running sum. |
| Classifiers and results | Reuse `nb_model`, `y_pred_nb`, and `nb_results` for Naive Bayes, and `lr_svd_model`, `y_pred_svd`, and `svd_results` for SVD Logistic Regression. The pooled training-only grouped results are in `nb_cv_oof_results` and `svd_cv_pooled_results`. |
| Shared evaluation | Use `evaluate_model()` and `plot_confusion_matrix()`. Class order is truthful (0), then deceptive (1), with deceptive as positive. Matrices use true labels on rows and predicted labels on columns, in TN/FP and FN/TP order. |
| Timing | Reuse `tfidf_fit_seconds`, `tfidf_train_transform_seconds`, and `tfidf_test_transform_seconds`. Count each once per pipeline. Report classifier fit and predict separately. Include reducer fit and training transform in preparation and its test transform in held-out inference. Count standardization in the corresponding PCA stages. The SVD fit timing includes projection work performed internally by scikit-learn. |

Fit `StandardScaler` exclusively on training TF-IDF, then apply the same scaler to both partitions. Use a suitable dense representation for centered standardization. Fit `PCA(n_components=100, random_state=42)` on standardized training data only and transform both partitions with it. Use `LogisticRegression(solver="lbfgs", C=1.0, max_iter=1000)` on the reduced training rows and evaluate on the same 399 held-out rows. The SVD variance curve describes sparse uncentered TF-IDF. The PCA curve will describe centered, standardized TF-IDF, so their percentages summarize differently preprocessed inputs.

Remaining work includes the PCA evaluation and individual confusion matrix, the shared-scale three-model confusion matrix figure, the three-model metrics and timing comparison, the SVD/PCA variance comparison, and the final synthesis and submission documentation. All deceptive reviews came from Mechanical Turk and all truthful reviews came from web sources. The models may learn collection-source differences, which limits conclusions about naturally occurring deceptive reviews and other hotels, markets, platforms, and time periods.

## Dataset and environment setup

Follow the [README setup commands](README.md#run-the-notebook) from the repository root. The published baseline was verified in the `hotel_reviews` Conda environment on Windows with Python 3.13.7 and the pinned [requirements](requirements.txt). The README also documents a local `.venv` option. Install the pins, run `pip check`, and execute with the selected environment’s Python.

Select **Download** on Kaggle and extract `deceptive-opinion.csv` to `data/deceptive-opinion.csv`. Anonymous download checks returned HTTP 404 during review preparation. If the signed-in download is unavailable, use the group's approved copy. The audited CSV's SHA-256 is `e98f9f9497fb9e056b7f5870b2fd551e706dcca8de3fd8269f9f1f0de71e3a77`. Keep the raw CSV, virtual environment, credentials, and local generated files out of Git. Upstream licensing and Kaggle metadata status are documented with the official requirements. [Kaggle download page](https://www.kaggle.com/datasets/rtatman/deceptive-opinion-spam-corpus)

## Handover log

Before handing over work, each contributor adds or updates their entry with the actual date, work completed, tasks remaining, branch, verification results, and known issues. Fill in the commit SHA and PR link once available. Record who performed independent verification and its outcome after review.

| Date | Contributor | Completed tasks | Remaining tasks | Branch | Commit SHA | PR link | Verification results | Known issues |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-12-07 | Codex (assisted Phase 1 preparation) | Prepared the review branch, team plan, and dataset download and checksum instructions. | None for this preparation entry. | `ubaid/data-tfidf` | `866a5eb2229782fa5cef1880e2b462add9ed280f` | [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1) | Local notebook reproduction and `pip check` passed. ChatGPT's independent static review of the published files passed. | Anonymous Kaggle download returned HTTP 404. Kaggle-specific license metadata remains unverified. |
| 2026-12-07 | Ubaid Ullah's assignment (Codex-assisted implementation) | Verified CSV, cleaned the dataset, froze and audited the split, performed EDA, and produced sparse TF-IDF and its handover. | Handover to Sukhchain completed. | `ubaid/data-tfidf` | Implementation `d226978048eedcef0abb2081ff1b31b877660fae`, tokenizer fix `fb4f2b8`, merge `7b4311c777dd311df3dc52b4e2f265676eaf3f2c` | [PR #1](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/1) | ChatGPT’s static review identified the tokenizer issue. Sukhchain reported independent execution against the approved CSV in the approving review. | Collection source and deception label are associated. Timings are machine-dependent. |
| 2026-12-07 | Sukhchain Singh (Git author Sukhchain Aulakh) | Completed R3 and the Naive Bayes portions of E1–E2, D2 and D4. Prepared baseline metrics and timing inputs for R5 and D5, reusable evaluation and plotting, and Ved's handover. | Baseline handover complete. | `sukhchain/naive-bayes` | `bc764dec0d1332a890e029c1151f4949cd459f24`, `096da50c480ddc84472d9657c264bb8c12c9bd0e`, `91fd82210d93baf3602530b8e541d35ba4485d1f`, `29cbd20d90d5abd540e13fd40d5c3084b915bc08` | [PR #2](https://github.com/UbaidUllah777/Text-Classification-Dimensionality-Reduction/pull/2) | Phase 5 fresh-kernel run passed all 30 code cells. ChatGPT separately inspected published code and saved outputs. Held-out accuracy was 83.96% with 335 correct of 399. | Collection-source confounding limits generalization. |
| 2026-12-09 | Ved Vishal Patel (Git author `ved3185`) | Completed R4, R5, the SVD portions of E1–E2 and D2, D4–D6, and the Koushik handover. | Teammate reproduction and approval, PCA, and final three-model comparisons. | `ved/svd-logistic-regression` | Base `39ab2a1944d436a2db1c7e2ae2ac066ca6cddc5b` | Pending | Fresh Python 3.13.7 run passed 38 code cells and saved 10 figures. Both checksums and baseline results matched. SVD held-out accuracy was 82.46%. All five grouped folds converged. | Collection-source confounding remains. |

### Optional ChatGPT references

Add a sanitized conversation link only when a group member supplies it and confirms it is suitable for the public repository. Record the topic and relevant requirement IDs alongside the link.

## Final quality assurance and presentation

- [ ] Recreate the environment from the pinned requirements and execute the complete notebook from a fresh kernel. Save all outputs and verify the final 75/25 split, group disjointness if approved, duplicate handling, relative paths, and training-only preparation (D1).
- [ ] Confirm the same held-out row IDs and class order across the three models. Verify each individual annotated confusion matrix and the side-by-side figure against predictions (D2–D3).
- [ ] Verify accuracy, precision, recall, F1, fit times, and the model comparison chart. Check written explanations against the actual class errors, TF-IDF, explained variance, timing, and generalization evidence (D4–D5).
- [ ] Review the submission README, setup instructions, participant names, citations, and repository access. Check the tracked files and notebook outputs for credentials, private student information, unauthorized review text, and unnecessary generated files (D6–D7).
- [ ] Agree on the speaking order and rehearse the dataset and leakage controls, the baseline, SVD, PCA, and the final comparison. Each member explains and verifies their own contribution.
