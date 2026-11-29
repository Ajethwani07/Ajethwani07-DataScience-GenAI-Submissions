# Exploration Log

A chronological record of practical work undertaken for
IB2AD0 – Data Science & Generative AI.

This document will support preparation of the January report.

Completed course notebooks are in `completed/week_XX/`.
Each week's independent experiment is in `experiments/week_XX/`.

---

## Week 1 – Python Fundamentals

**Topics covered:**

- Variables and data types
- Data structures
- Conditional statements
- Loops
- Functions
- Object-oriented programming

**Exploration undertaken:**

- Ran all 11 notebooks and added practice cells: set algebra, a degree-classification `elif` chain, loop vs comprehension timing, and a small `Asset → Bond / Equity` class hierarchy using `super()` and polymorphism.
- Experiment (`week_01_python_fundamentals_experiment.ipynb`) on four behaviours that cause silent bugs in data work: floating-point precision, aliasing and copying, list vs set/dict lookup speed, and mutable default arguments.

**Key observations:**

- `0.1 + 0.2 != 0.3`. A running `+=` total of 0.10 over a million steps drifts by about 1.3 × 10⁻⁶. Python 3.12+'s `sum()` uses compensated summation and returns exactly 100,000.0; `Decimal` is exact by design.
- `b = a` copies nothing. A shallow copy still shares nested lists; only `deepcopy` is independent.
- Set/dict membership was about 10,000× faster than a list scan on 100k items (hashing vs linear search).
- A mutable default argument (`book=[]`) is shared between calls.

**Potential relevance to report:**

- The foundations of later pandas behaviour: `.copy()` and `SettingWithCopyWarning`, hashed indexes and joins.
- Why financial systems avoid binary floats for money.

---

## Week 2 – Data Manipulation with Pandas

**Topics covered:**

- DataFrames
- Joining datasets
- Calculated fields
- Indexing and subsetting
- Transformations and concatenation
- Exploratory data analysis

**Exploration undertaken:**

- Completed all exercises:
  - 2_01: DataFrames from lists/dicts, and the effect of a missing item;
  - left/inner/right/outer joins, with `indicator=True` to audit what each keeps;
  - markup (and margin) calculated fields, and a < £20 subset;
  - median vs mean aggregation of the sales data.
- Experiment (`week_02_pandas_in_practice_experiment.ipynb`): auditing the 2_05 bar chart, score gaps in `students.csv`, vectorisation vs `apply` vs `iterrows`, join validation, and missing-value strategies.

**Key observations:**

- A short column breaks a dict-of-lists DataFrame (`ValueError`), but a short row in a list-of-lists is just padded. Missing values silently upcast integer columns to float.
- Left = inner and right = outer on the course data, only because every order matched a product. An unmatched order makes all four joins differ.
- **The 2_05 bar chart is misleading.** `plt.bar` on raw rows draws overlapping bars, so it shows each group's *maximum* score (95–100 everywhere). Group means actually rise from 62.1 to 69.7 with parental education.
- Test-prep completion (+7.6 points, ~0.54 SD) and lunch type (+8.6, ~0.61 SD) are associated with large score gaps. These are associations, not causal effects.
- Vectorised arithmetic was ~1,000× faster than `iterrows`. `category` dtype halved memory.
- `fillna(0)` gave the lowest mean of four imputation strategies. On the median, US sales fell ~20% from January to February, against ~7% on the mean.

**Potential relevance to report:**

- Default plots can invert the conclusion. Aggregation and uncertainty must be explicit.
- Imputation is a modelling assumption, not tidying.

---

## Week 3 – Statistical Exploratory Data Analysis

**Exploration undertaken:**

- Ran the statistical EDA notebook (synthetic customer data with injected missing values and outliers).
- Experiment (`week_03_statistical_eda_experiment.ipynb`): mode on continuous data, outlier sensitivity vs robust statistics, correlation significance, ANOVA / Kruskal–Wallis / χ² tests, bootstrap confidence intervals, and a multiple-comparisons simulation.

**Key observations:**

- The reported income "mode" (£16,556) is just the minimum value, because all 970 values are unique. Binning gives £60–65k.
- Five outliers (0.5% of rows) took the income standard deviation from £14.5k to £24.2k, skewness from 0.10 to 7.32, and kurtosis from −0.27 to 87.3. The median and MAD were unaffected.
- No correlation or regional difference was significant (all p > 0.1), which is correct, since every column was generated independently. One extreme point turned noise into Pearson r = 0.72 (Spearman stayed at −0.02).
- With 20 noise features, 63% of batches contained at least one "significant" result at 5% (theory: 64%). Bonferroni reduced this to 4%.

**Potential relevance to report:**

- Heavy tails and data-snooping are central issues in finance (the "factor zoo").
- An argument for robust statistics and correction for multiple testing.

---

## Week 4 – Machine Learning

**Topics covered:**

- Decision trees
- Linear regression
- Logistic regression

**Exploration undertaken:**

- Completed the decision-tree task: re-tuned for macro recall, then went further with a malignant-class recall scorer and threshold moving.
- Experiment (`week_04_regression_and_classification_experiment.ipynb`): checking the statistics-vs-ML R² comparison, CV vs in-sample R², Ridge/Lasso with scaling, VIF and bootstrapped coefficients, repeated-CV model ranking, and calibration.

**Key observations:**

- **The "96% R²" in 4_01 Linear Regression is uncentered R²**, because the OLS model has no intercept. With an intercept, R² is 0.741, so the ML model's 0.76 is not worse, contrary to the notebook's framing.
- In-sample R² 0.741 vs 10-fold CV 0.714 ± 0.06. A single split could give anything from 0.62 to 0.86.
- The course Lasso dropped NOX only because the features were unscaled. Standardised, NOX is the fifth most important predictor.
- Recall tuning: the macro-recall tree missed 4 malignant cases vs 6 for the F1-tuned tree. A 0.9 "benign" confidence threshold cut misses to 2 at unchanged accuracy.
- Over 50 CV folds, logistic regression (0.976) beat a tree (0.932) in 96% of folds, but single-split tree accuracy ranged from 0.868 to 0.982 by seed alone. LR probabilities were far better calibrated (Brier 0.025 vs 0.060).

**Potential relevance to report:**

- Metric definitions and validation design can change conclusions more than the algorithm does.
- The choice of evaluation metric should reflect the cost of each error type (here, missed cancers).

---

## Week 5 – Ensemble Learning

**Topics covered:**

- Random Forest
- Gradient Boosting Decision Trees
- Modelling Hackathon

**Exploration undertaken:**

- Completed the hackathon (student pass/fail): a baseline, five model families compared with 50-fold repeated CV on macro F1, a tuned random forest, a single test evaluation, and permutation importance.
- Experiment (`week_05_ensembles_credit_experiment.ipynb`) on the credit data: overfitting, bagging vs boosting learning curves, a cost-sensitive threshold, a fairness audit by gender, and feature-importance agreement.

**Key observations:**

- Hackathon: 74% of students pass, so accuracy is misleading (the baseline gets 73% but macro F1 0.42). The best CV macro F1 was ~0.61–0.65. Scholarship and age were the strongest predictors; weekly study hours carried almost no signal. The 28-row test set can't separate models.
- Credit: RF and XGBoost reach train macro F1 = 1.0 but test 0.61 / 0.70.
- RF test AUC plateaus at ~0.79 as trees are added. GBDT peaks at 0.801 after 176 rounds, then declines, so it needs early stopping.
- With a 5:1 cost for missed bad loans, the cost-optimal threshold (0.12, chosen out-of-fold) cut test cost by 44% (188 → 106), even though macro F1 fell.
- **Fairness:** the model flags gender group 1 at 28% vs 15%, with a doubled false-flag rate. **Dropping the gender column changed almost nothing**, because the other features predict gender (AUC 0.69).
- RF and GBDT importances broadly agree (ρ = 0.70); XGBoost's ranking barely matches RF's (ρ = 0.03).

**Potential relevance to report:**

- A strong finance case study: business-cost metrics, threshold choice, and why "fairness through unawareness" fails (Equality Act / FCA Consumer Duty context).

---

## Week 6 – Deep Learning

**Topics covered:**

- Logistic regression in PyTorch
- Dense neural networks
- Machine learning in practice
- Fundamental mathematics for deep learning

**Exploration undertaken:**

- Completed both 6_02 exercises: 1,000 epochs, and an architecture/learning-rate search on a validation split with 3 seeds each.
- Experiment (`week_06_neural_networks_experiment.ipynb`): hand-derived vs autograd gradients, PyTorch vs scikit-learn logistic regression across optimisers, metrics and fixes for imbalance, and sensitivity to initialisation.

**Key observations:**

- 1,000 epochs cut test MSE from ~23,800 to ~2,990, but only matched linear regression (2,900). The best searched architecture reached 2,721. Architectures from 91 to 4,929 parameters all plateau at about the same validation MSE.
- Autograd matched the analytic BCE gradient to 10⁻¹⁷.
- The breast-cancer training data is linearly separable, so unregularised coefficients are not identified (|coef| up to 428) and depend on the optimiser. With L2 regularisation, PyTorch and scikit-learn agree (r = 0.97).
- At 1.5% prevalence, ROC AUC (0.70–0.77) looks far better than PR AUC (0.07–0.18). Class weights and SMOTE lowered PR AUC; threshold tuning was the most effective fix.
- One of 10 seeds produced a dead network (all layer-2 ReLUs inactive, constant output, MSE 22,372). Even the "good" seeds had several dead units.

**Potential relevance to report:**

- Neural networks offer little over linear or tree models on small tabular data.
- Rare-event evaluation (fraud, default).
- Reproducibility: treat a single training run as a sample, not a result.

---

## Week 7 – CNNs and Self-Attention

**Topics covered:**

- Convolutional neural networks (chest X-ray pneumonia detection)
- Illustrated self-attention

**Exploration undertaken:**

- Ran 7_X fully. Ran 7_01 locally (Intel Mac CPU), after fixing its evaluation: test recall had been computed on the last batch only, and early stopping didn't restore the best weights. Added full-test-set sensitivity/specificity/AUC.
- Experiment (`week_07_cnn_and_attention_experiment.ipynb`): MLP vs CNN on 8×8 digits, including shifted test images; self-attention from scratch vs PyTorch; permutation equivariance; positional encoding; √dₖ scaling.

**Key observations:**

- **Corrected 7_01, run locally (CPU, ~55 min, early stopping after 13 epochs; best weights from epoch 8):**
  - Training loss fell smoothly (0.20 → 0.02), but validation loss swung between 0.13 and 0.85, because it is computed on only 16 images.
  - The original evaluation cell's figure (recall 0.979, last batch only) happened to land close to the full-test-set recall of **0.972**. But recall hides the real weakness: **specificity was only 0.607**, so about 92 of 234 healthy patients were flagged as pneumonia, against roughly 11 of 390 pneumonia cases missed.
  - Accuracy was 0.835 and ROC AUC 0.943. The model ranks cases well, but the 0.5 threshold, together with training data that is 74% pneumonia, pushes it towards predicting pneumonia.
- On clean digits, MLP and CNN tie (98.0% vs 97.8%). Shifted by 1 pixel: MLP 43.7% vs CNN 72.7%. By 2 pixels: 9.6% vs 35.1%.
- My attention matched `scaled_dot_product_attention` to 2 × 10⁻⁷. Attention is permutation-equivariant, so pooled outputs are identical for any word order until positional encodings are added.
- Without √dₖ scaling, the average maximum attention weight reaches 0.97 at dₖ = 1,024 (softmax saturates). With scaling, it stays at ~0.32.

**Seminar notebooks (myWBS):**

- **7_01 salary EDA (`EDA-DP.csv`, 16,534 rows):**
  - no missing values, but **38.8% of rows are exact duplicates**. These aren't necessarily errors, since there's no record ID;
  - `salary_in_usd` is right-skewed (median $141k, mean $150k, max $800k, skew 1.49), and the raw `salary` column mixes currencies (up to 30.4M) so it isn't comparable;
  - average pay rises with experience (EN ~$92k → EX ~$195k);
  - year and remote ratio barely relate to salary (|ρ| ≤ 0.05).
- **7_02 loan modelling (`loan_data.csv`, 50,000 rows, 55% approved):**

  | Model | Test macro F1 | Test AUC | Note |
  |---|---|---|---|
  | GBDT | 0.885 | 0.961 | best, train 0.891 |
  | Random forest | 0.884 | 0.956 | train 1.000, overfits |
  | Logistic regression | 0.835 | 0.920 | underfits |

  Credit score (42%) and debt-to-income (28%) dominate GBDT importance. Before real use, the model would need fairness, cost-threshold, calibration and out-of-time checks, and confirmation that the label is repayment rather than past approval decisions.

**Potential relevance to report:**

- Architectures encode assumptions (locality, order-agnosticism).
- The 7_01 evaluation bug shows why evaluation code needs testing.

---

## Week 8 – Transformers: Backbone and Fine-tuning

**Topics covered:**

- Pre-trained BERT as a frozen feature extractor vs full fine-tuning (IMDB sentiment)

**Exploration undertaken:**

- Corrected 8_01 and ran it on a Google Colab T4 GPU.
- Found and fixed four bugs: the loss reset inside the batch loop, BERT never unfrozen for "fine-tuning", `argmax` over a single logit (always 0), and a reversed label mapping. Added test-set evaluation.
- Experiment (`week_08_transformers_experiment.ipynb`): a transformer trained from scratch on synthetic reviews where negation depends on word order, compared with bag-of-words models, plus the prediction bug and a parameter-scale comparison.

**Key observations:**

- Unigram logistic regression: 0.467 (chance); with bigrams: 1.000. Transformer without positions: 0.474 (chance); with positions: 1.000.
- On the same perfect model, the 8_01 `argmax` rule predicted one class for every review (accuracy 0.497).
- BERT-base has 109.5M parameters; the 8_01 head is 0.045% of the model; rank-8 LoRA would be 0.27%.
- **Corrected 8_01, run on a Colab T4 GPU (1,000 training / 1,000 held-out IMDB test reviews):**
  - frozen BERT + trained head: **64.3%** test accuracy;
  - fully fine-tuned BERT (3 epochs): **85.9%**, a 21.6-point gain from adapting the backbone.
  - Fine-tuning loss fell 0.58 → 0.28 → 0.17 over its 3 epochs; the frozen head's loss barely moved (0.693 → ~0.68).
  - The fine-tuned model classified all four test sentences correctly, including "I expected to hate it, but it was wonderful." (P = 0.976) and "Not good at all." (P = 0.031). The frozen-head model called "This is a great movie!" negative (P = 0.388).

**Potential relevance to report:**

- How transfer learning trades data, compute and accuracy.
- The course notebook's "both approaches are similar" conclusion was an artefact of bugs, which is a concrete example of critically evaluating AI/ML outputs.

---

## Cross-cutting themes (for the report)

1. **Evaluation design matters more than algorithm choice.** Single splits, uncentered R², last-batch recall and `argmax` over one logit each produced misleading conclusions.
2. **Metrics must reflect costs.** Missed cancers, missed bad loans and rare events all call for recall/PR-based metrics and threshold choice, not accuracy.
3. **Robustness and uncertainty.** Outliers, multiple testing, seed variance and small test sets.
4. **Responsible use.** Fairness through unawareness fails in credit scoring.
