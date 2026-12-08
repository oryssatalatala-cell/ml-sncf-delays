# AI_AUDIT (at least 4 concrete flaws caught in AI outputs, at least 1 per student)

Rule from the lab: claiming that the AI made zero errors scores 0/5. Log only flaws you really found, with the evidence.

| # | Student | Where (file / notebook cell) | What the AI output said or did | Why it is wrong or risky | How you detected it | Fix applied |
|---|---------|------------------------------|--------------------------------|--------------------------|---------------------|-------------|
| 1 | Oryssa Stella TALATALA | Notebook section 2 (cleaning), stations | In the first AI-drafted version, rows whose departure or arrival station was the placeholder `0` were relabelled `UNKNOWN` and kept, then rows with the same key were aggregated. | Several different real routes ended up in one pseudo-route "X > UNKNOWN". Its series would mix unrelated routes, corrupt its lag features and add a route that does not exist. | The student questioned this behaviour of the AI-drafted code and asked another AI whether it was normal (PROMPT_LOG, Prompt 5). | Rows with a placeholder station are dropped from the modelling table and their number is written to the cleaning log. The real file has 0 such rows, so the fix protects against a case that does not occur in the current data. |
| 2 | Oryssa Stella TALATALA | Notebook section 1.1 (column mapping) | The AI-drafted code selects the raw columns by matching normalised keywords, because the names contain accents and apostrophes. | A keyword match can silently select the wrong column, for example a different delay column, and every later result would be wrong without any error message. | The student asked how to verify the mapping (PROMPT_LOG, Prompt 6) and compared the mapping printed by the notebook with the raw header. | The notebook prints the mapping and stops with an error if a keyword does not match. The check found the expected columns. This is a risk that was checked, not an observed error. |
| 3 | Yehor NALYVAIKO | Notebook section 2 (cleaning), route identifier | The AI-drafted cleaning builds the route key as `service \| departure > arrival`. | SNCF relabels Paris Lyon ↔ Barcelona from INTERNATIONAL to NATIONAL in October 2025 (and 14 routes have both labels in July–September 2025). The same route becomes two series: the "2 test routes never seen in training" of section 5 are exactly these, so they lose all their lags and get the global mean. | Listed the unseen test routes and compared their stations with the training routes. | Section 12.3 (a): key `departure > arrival`, rows of the same month summed, lags recomputed: 0 unseen test routes instead of 2. But the boosting test MAE does not improve (4.734 against 4.632 pp; 5.12 against 4.69 pp on the 24 Barcelona rows), so the original key is kept for the model comparison and the problem is reported as a limitation. |
| 4 | Yehor NALYVAIKO | Notebook sections 2 and 6 (target rows) | Every route-month with at least one train is kept as a target. | 426 route-months have fewer than 30 trains that ran; their late-rate standard deviation is 0.167 against 0.079 with 50 trains or more, and 6 rows are at exactly 100 %. These noisy rows weigh a lot in the MAE. | Computed the standard deviation of the target by number of trains. | Section 12.3 (b): the 28 test route-months with < 30 trains have an MAE of 10.18 pp; without them every model gains about 0.1 pp and the ranking does not change. Reported in the final report. |
| 5 | Yehor NALYVAIKO | Notebook section 12.2 (MLP grid) | The grid proposed by the assistant for the MLP was alpha in {1e-4, 1e-2, 1}; the best value was 1, the largest one. | When the best value is on the border of the grid, the real optimum may be outside, so the tuning is not finished. | The border check required in Prompt 3 printed True. | Grid extended to alpha in {1, 10, 100} on the same folds: 10 and 100 are worse (3.81 and 4.31 pp), so alpha = 1 is inside the combined grid and is kept. |
| 6 | Hugo HOUPPE (audit with OpenAI Codex) | `notebooks/02_week2_data_prep_baseline.ipynb`, section 7, `clf_scores`, `persistence` branch | The Week 2 AI-drafted baseline filled missing `lag1` with `d["lag1"].median()` for ROC-AUC and average precision. F1 used a separate zero fallback. | `d` is the full validation or test split. Its median uses observations from later months to score earlier rows. The ranking and thresholded predictions also used different fallback scores. | Reran the notebook on the bundled data and found 14 validation rows and 2 test rows with missing `lag1`. The split medians differed from the training median and changed both ranking metrics. | Section 7 now uses one training median for all three C1 metrics. The before/after comparison below was rerun on the same splits. |
| 7 | Pierre-Olivier WAFO Bakam | Notebook section 10 (HistGradientBoosting grid) | The grid search, drafted with AI assistance, tried max_depth in {3, 6, None}; the best value was 3, the smallest one. | When the best value is on the border of the grid, the real optimum may lie outside it, so the tuning is not finished. The report said shallower settings were not explored. | The border check of section 10 printed `['max_depth']`. | Re-ran the 5 forward-chaining folds with max_depth in {1, 2, 3}, other parameters fixed (Prompt 7): 3.802 / 3.769 / 3.756 pp. Depth 3 is now inside the combined grid and is kept; gaps are smaller than the std over folds (about 0.28 pp). Cell 10.1 added, report sentence updated. |
| 8 | Pierre-Olivier WAFO Bakam | Notebook section 6 (Ridge alpha) | The Week 2 code, drafted with Claude (see Disclosure), selects alpha on the validation year and reports the validation MAE of the selected model on that same year. | Selection bias: the reported validation MAE is optimistic, and the choice depends on a single year. | Compared the selection on the validation year with the 5 forward-chaining folds (Prompt 7). | The choice flips: the validation year picks alpha = 10 (3.880 against 3.924 pp), the CV picks alpha = 100 (3.730 against 3.733 pp, gap far below the std of 0.33 pp). Impact is small. Section 10 already selects alpha by forward-chaining CV and is the reference; a note was added in section 6 that its validation MAE is optimistic. |

## C1 persistence audit

**Verification date** 2026-12-08. The relevant cells in the notebook from `main` at `61d1219` were rerun on the bundled raw CSV (12,907 rows). The resulting `liaison`, `date`, `split`, `lag1` and `late_rate` matched the packaged processed CSV across all 12,834 rows, allowing for CSV floating-point precision. Section 7 defines a positive example as `late_rate > thr`, with `thr = 0.180190` from the 75th percentile of training `late_rate`.

**Concrete example** `NATIONAL / BARCELONA / PARIS LYON` has no `lag1` in October 2025, the first test month. The old ranking score used the full test median of `0.172561`, compared with `0.148410` from the October rows alone. The verified fallback is `0.128392` from the training split ending in September 2024. The truncation illustrates the original score's dependence on later test rows. The corrected fallback is fitted on training once.

| Split | Missing `lag1` | Old ranking fallback | Tested fallback | F1 before → after | ROC-AUC before → after | Average precision before → after |
|-------|----------------|----------------------|-----------------|-------------------|------------------------|----------------------------------|
| Validation | 14 / 1,494 | 0.131196 | 0.128392 | 0.580559 → 0.580559 | 0.797099 → 0.796691 | 0.628696 → 0.628453 |
| Test | 2 / 1,452 | 0.172561 | 0.128392 | 0.689088 → 0.689088 | 0.768193 → 0.768605 | 0.736701 → 0.736928 |

Section 7 labels average precision `PR-AUC`. F1 is identical on these splits because both the old zero fallback and the training median are below `thr`. Scores on rows with observed `lag1` are identical. The checked impact is limited to the Week 2 C1 classification baseline.

**Applied notebook correction** Section 7 now defines `lag1_train_median = train["lag1"].median()` just after calculating `thr`. The corresponding `persistence` branch is shown below. The patched notebook and its regenerated section 7 table are included in this archive.

```python
    if kind == "persistence":
        score = d["lag1"].fillna(lag1_train_median)
        return {
            "F1": f1_score(y, (score > thr).astype(int), zero_division=0),
            "ROC-AUC": roc_auc_score(y, score),
            "PR-AUC": average_precision_score(y, score),
        }
```

**Reproduce the comparison** Run this from the extracted project root with pandas and scikit-learn installed.

```python
import pandas as pd
from sklearn.metrics import average_precision_score, f1_score, roc_auc_score

frame = pd.read_csv("data/processed/tgv_liaisons_clean.csv")
train = frame.loc[frame["split"].eq("train")]
threshold = train["late_rate"].quantile(0.75)
train_median = train["lag1"].median()
print(f"Training threshold={threshold:.6f}, lag1 median={train_median:.6f}")

for split in ("val", "test"):
    data = frame.loc[frame["split"].eq(split)]
    lag = data["lag1"]
    labels = data["late_rate"].gt(threshold)
    old_scores = lag.fillna(lag.median())
    fixed_scores = lag.fillna(train_median)
    print(f"{split}: {lag.isna().sum()} / {len(lag)} missing")
    for version, scores, decisions in (
        ("original", old_scores, lag.fillna(0).gt(threshold)),
        ("corrected", fixed_scores, fixed_scores.gt(threshold)),
    ):
        f1 = f1_score(labels, decisions, zero_division=0)
        auc = roc_auc_score(labels, scores)
        ap = average_precision_score(labels, scores)
        print(f"{version}: F1={f1:.6f}, ROC-AUC={auc:.6f}, AP={ap:.6f}")
```
