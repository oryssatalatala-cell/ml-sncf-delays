# PROMPT_LOG (4 to 6 high-stakes prompts, at least 1 per student)

Only log prompts that really happened. A high-stakes prompt is one where you constrained the model with a schema, assumptions or leakage guardrails, and the output went into the project.
Be transparent about the tool used and about which parts of the code were AI-drafted and then verified by you.

## Entry template (copy for each prompt)

### Prompt N: (short title)
- **Student:**
- **Date and tool/model:**
- **Goal:** what you needed (e.g. "build lag features without leaking the future")
- **Prompt (verbatim):**
  ```
  paste it here
  ```
- **Constraints given to the model:**
  - Schema (columns, types):
  - Assumptions stated:
  - Leakage guardrails (e.g. "fit scalers on train only", "split by time"):
- **Output summary:** what the model returned
- **What you kept, changed or rejected:**
- **How you verified it:** (unit check, manual recomputation, comparison with raw data)
- **Link to AI_AUDIT.md entry, if a flaw was found:**

## Disclosure
AI assistance (Claude) was used to explore project topics and approaches, to draft the Week 2 notebook code, to draft section 12 of the notebook (Week 3) and the final report (Week 4), and to structure the report templates. The group reviewed, ran and verified the code on the real data and is responsible for all methodological choices.

## Entries

### Prompt 1: Week 2 pipeline (cleaning, split, baseline)
- **Student:** Oryssa Stella TALATALA, on behalf of the group
- **Date and tool/model:** 2026-11-25, Claude (Sonnet 5.5)
- **Goal:** get a Week 2 notebook (data preparation and baseline) for the TGV delay project, following the Lab 5 brief.
- **Prompt (verbatim, originally in French):**
  ```
  maintenant on doit faire la suite. Week2
  ```
  The Lab 5 PDF (LAB5-FullProject.pdf) was attached with this prompt.
- **Constraints given to the model:**
  - Schema (columns, types): none given in the prompt. The assistant could not read the real file and matched columns by keyword.
  - Assumptions stated: only those of the Lab 5 brief (clean data, analyse missing values and target, define splits, implement a baseline, evaluate).
  - Leakage guardrails: none given in the prompt. The temporal split, past-only lag features and train-only fitting were chosen by the assistant. The group must check them (see AI_AUDIT.md).
- **Output summary:** a notebook with cleaning log, EDA, leakage audit table, temporal split, five regression baselines (global mean, route mean, persistence, seasonal naive, Ridge) and a classification view.
- **What you kept, changed or rejected:** kept the structure; asked for a download step (see Prompt 2).
- **How you verified it:** the group ran the notebook on the real dataset (12,907 raw rows, 26 columns) without errors. The column mapping selected the expected columns, the built-in assertions on the temporal split and on the lag merge passed, and we reviewed the cleaning log (73 rows with no scheduled trains removed) and the results tables.
- **Link to AI_AUDIT.md entry:** entries 1 and 2.

### Prompt 2: data source and automatic download
- **Student:** Oryssa Stella TALATALA, on behalf of the group
- **Date and tool/model:** 2026-11-25, Claude (Sonnet 5.5)
- **Goal:** make the notebook fetch the dataset itself instead of assuming a local file.
- **Prompt (verbatim, originally in French):**
  ```
  Dans le notebook tu n'as pas mis l'url vers les données. Tu as mis un chemein à modifier en considérant que j'avais les fichiers en local dans mon pc. Or c'est toi tu m'as conseillé cette data base et du coup c'est toi tu dois trouver l'url et scrapper les données
  ```
- **Constraints given to the model:** the dataset had to be the one recommended earlier (SNCF TGV regularity); the URL had to be found by the assistant, not by the user.
- **Output summary:** a download cell using the official data.gouv.fr CSV link, with a check that the answer is a CSV, a stored `download_info.txt`, and a clear error message with manual instructions if the download fails.
- **What you kept, changed or rejected:** kept as is.
- **How you verified it:** the group ran the download on a normal connection. The file was downloaded automatically (2.9 MB) and loaded correctly with 12,907 rows and 26 columns.
- **Link to AI_AUDIT.md entry:** entry 1.

### Prompt 3: feature selection (Week 3)
- **Student:** Yehor NALYVAIKO
- **Date and tool/model:** 2026-12-03, Claude (Opus 5.5) in Claude Code
- **Who wrote the prompt:** the constrained prompt was prepared with the assistant, following the prompt-decomposition advice of the guidelines (p. 21), then reviewed and sent by Yehor.
- **Goal:** compare the feature selection methods of Lab 4 without leaking the validation months.
- **Prompt (verbatim):**
  ```
Context: notebook notebooks/02_week2_data_prep_baseline.ipynb, target late_rate = late_arr / running (share in [0,1]), one row per (liaison, month). Features: NUM_COLS = lag1, lag2, lag3, lag12, lag_mean3, planned, duration, month_sin, month_cos; CAT_COLS = service, dep, arr (one-hot).
Task: compare feature selection methods from Lab 4 with the tuned Ridge (alpha=100): all features, a manual subset (lags + calendar only), SelectKBest(mutual_info_regression) with k=20 and k=40, SelectFromModel(Lasso) with alpha=1e-4 and 1e-3.
Leakage guardrails: the selector must be a step inside the Pipeline, after the preprocessing, so it is fitted on the training months of each fold only. Use only the existing 5 forward-chaining folds FOLDS on train+validation. Do not use the test months.
Metric: MAE of predictions clipped to [0,1], mean and std over the folds, plus the number of columns kept.
Checks: print which columns L1 keeps; say if a difference is smaller than the std over folds (then we cannot separate the methods).
Code simple, comments in English.
  ```
- **Constraints given to the model:**
  - Schema (columns, types): target and feature columns listed in the prompt.
  - Assumptions stated: tuned Ridge (alpha = 100) as the model; one row per route and month.
  - Leakage guardrails: selector inside the Pipeline, fitted on the training months of each fold; existing forward-chaining folds only; no test months.
- **Output summary:** notebook section 12.1. All features 3.730 pp; L1 (alpha = 1e-3) keeps 12 of 134 columns for 3.782 pp; filters 3.763–3.771 pp; lags + calendar only 3.793 pp. All gaps are smaller than the std over folds (about 0.33 pp), so the methods cannot be separated; we keep all features.
- **What you kept, changed or rejected:** kept the comparison and the decision to keep all features; added a column "gap larger than std?" so that the conclusion is read from the table and not guessed.
- **How you verified it:** the notebook was re-run from the raw CSV (69 cells, no error); in the code the selector is a step of each Pipeline, after the preprocessing; the list of columns kept by L1 was printed and read.
- **Link to AI_AUDIT.md entry, if a flaw was found:** none

### Prompt 4: model outside the course (Week 3)
- **Student:** Yehor NALYVAIKO
- **Date and tool/model:** 2026-12-03, Claude (Opus 5.5) in Claude Code
- **Who wrote the prompt:** the constrained prompt was prepared with the assistant, following the prompt-decomposition advice of the guidelines (p. 21), then reviewed and sent by Yehor.
- **Goal:** add a model outside the course (neural network) with a verifiable reference, evaluated with the same protocol.
- **Prompt (verbatim):**
  ```
Task: add one model outside the course scope, an MLPRegressor (feed-forward neural network), justified by a real published paper on train delay prediction with neural networks. Give the full reference (authors, year, journal, volume, pages) and only cite papers you can verify; if you are not sure, say so.
Pipeline: same preprocessing make_pre_dense() inside the Pipeline, early_stopping=True, random_state=42. Tune hidden_layer_sizes in {(32,), (64,32)} and alpha in {1e-4, 1e-2, 1} with GridSearchCV on the existing FOLDS only (no shuffled K-fold).
Assumptions to check: compare train MAE and validation MAE of the best setting (overfitting?); check the best value is not on the border of the grid.
Evaluation: out-of-fold MAE on the 5 folds like the other models; then refit on train+validation and evaluate ONCE on the test months, with the month-block bootstrap interval of the difference with the tuned Ridge. The model choice must be based on cross-validation, never on the test result.
Fallback: if the MLP does not converge or is worse than Ridge, report it honestly and do not tune it on the test set.
  ```
- **Constraints given to the model:**
  - Schema (columns, types): same features as section 10.
  - Assumptions stated: check overfitting (train vs validation MAE) and the border of the grid; only verifiable papers.
  - Leakage guardrails: forward-chaining folds only, no shuffled K-fold; test months used once; model choice on cross-validation only; fallback if the MLP is worse.
- **Output summary:** notebook section 12.2. Best MLP: one hidden layer of 32 neurons, alpha = 1, CV MAE 3.774 pp (Ridge 3.730), so it is not selected (fallback). Test MAE 4.960 pp, difference with Ridge −0.125 pp, 95 % interval [−0.35, +0.08]. References: Yaghini et al. 2013 (J. Adv. Transp. 47(3) 355–368) and Oneto et al. 2018 (Big Data Research 11, 54–64).
- **What you kept, changed or rejected:** kept the MLP as an extra model but not as the final choice (fallback rule: worse than Ridge in cross-validation); changed the grid after the border check (AI_AUDIT entry 5); rejected using its better test MAE to select it.
- **How you verified it:** the train and validation MAE of the best setting were printed (4.42 against 3.77 pp), there was no convergence warning, the two references were checked in the publishers' indexes, and the whole notebook was re-run without error.
- **Link to AI_AUDIT.md entry, if a flaw was found:** entry 5 (grid border)

### Prompt 5: data checks and report draft (Weeks 3–4)
- **Student:** Yehor NALYVAIKO
- **Date and tool/model:** 2026-12-03, Claude (Opus 5.5) in Claude Code
- **Who wrote the prompt:** the constrained prompt was prepared with the assistant, following the prompt-decomposition advice of the guidelines (p. 21), then reviewed and sent by Yehor.
- **Goal:** check the two data problems of AI_AUDIT entries 3–4 and draft the final report from the notebook outputs only.
- **Prompt (verbatim):**
  ```
Task 1 (data checks from AI_AUDIT 3 and 4), in a new notebook section 12.3, same protocol as section 10:
(a) The route key is "service | dep > arr". SNCF relabels Paris Lyon <-> Barcelona from INTERNATIONAL to NATIONAL in 2025-10, and 14 routes have both labels in 2025-07..09. Rebuild the key as "dep > arr", sum the counts of the same route and month, recompute the lags with the existing add_lag() (past months only), refit the tuned HistGradientBoosting on train+validation and compare the test MAE overall and on the Barcelona rows. Do not tune anything on the test months.
(b) Report the test MAE by number of trains that ran (<30, 30-100, 100-300, >300) and the MAE of the main models with and without the route-months with < 30 trains. Only describe, do not change the model choice.
Task 2 (Week 4 report draft): write Report_Group_3 in English following the report template of the guidelines (business scope, data and exploration, missing values, outliers, split, methods and hyperparameters, results with uncertainty, comparison with the baseline, limitations, conclusion, references). Use only numbers printed in the notebook, cite only verified references, simple student English, no invented results. Mention the use of AI in one short paragraph.
  ```
- **Constraints given to the model:** no tuning on the test months; only describe, do not change the model choice; only numbers printed in the notebook; only verified references; simple English; one paragraph on AI use.
- **Output summary:** notebook sections 12.3–12.4 and `report/Report_Group_3.pdf` (5 pages).
- **What you kept, changed or rejected:** kept both checks as descriptive results; the new route key was not adopted for the model comparison because it did not improve the test MAE and the test months must not drive the choice; kept the report draft, with one heading moved to a new page.
- **How you verified it:** after the final run, every number of the report was compared with the printed output of the notebook; the references were checked in the publishers' indexes.
- **Link to AI_AUDIT.md entry, if a flaw was found:** entries 3 and 4

### Other members
All four members used the assistant in the same way for the Week 2 notebook, so entries 1 and 2 cover the group's usage for that part. Entries 3 to 5 cover the Week 3 additions (section 12 of the notebook) and the final report.

## Checklist for this milestone
- [ ] Each entry shows explicit constraints (schema, assumptions, leakage)
- [ ] Verification described for each entry
