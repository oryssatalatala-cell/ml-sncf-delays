# PROMPT_LOG (4 to 6 high-stakes prompts, at least 1 per student)

Only log prompts that really happened. A high-stakes prompt is one where you constrained the model with a schema, assumptions or leakage guardrails, and the output went into the project.
Be transparent about the tool used and about which parts of the code were AI-drafted and then verified by you.

## Disclosure
AI assistance (Claude) was used to explore project topics and approaches, to draft the Week 2 notebook code, to draft section 12 of the notebook (Week 3) and the final report (Week 4), and to structure the report templates. The group reviewed, ran and verified the code on the real data and is responsible for all methodological choices.

Claude (Opus 5.5) was used by Pierre-Olivier WAFO Bakam on 2026-12-08 to audit two tuning choices of module 3 and to draft his governance entries. Prompt 7 documents that work.

OpenAI Codex (GPT-6) was used on 2026-12-08 to review and correct the section 7 C1 baseline, rerun the relevant notebook cells, and draft the corresponding governance entries. Prompt 4 documents that work.

## Entries

### Prompt 2: feature selection (Week 3)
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

### Prompt 3: model outside the course (Week 3)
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

### Prompt 4 Audit and correction of C1 persistence
- **Student** Hugo HOUPPE
- **Date and tool/model** 2026-12-08, OpenAI Codex (GPT-6)
- **Goal** Verify one issue on the project data, document a real error and check the correction before including it in the final submission.
- **Prompt (verbatim, with the private chat URL omitted)**
  ```text
  Continuing from [Projet ML Contributions IA Audits]([private chat URL omitted]): Compléter les contributions individuelles de Hugo dans les fichiers CONTRIBUTIONS, PROMPT_LOG et AI_AUDIT du ZIP fourni, en inspectant le contenu et en réalisant une vraie vérification technique documentée avec un prompt et une erreur réellement constatée si possible. Fournir les modifications et expliquer les limites, sans inventer des contributions passées.
  ```
- **Explicit constraints from Hugo's request** Use the supplied archive, verify an actual technical issue and report observed evidence. Attribute only verifiable work from this session.
- **Schema and evaluation rules from the notebook** The audit uses `liaison` (route ID), `date` (month), `split` (`train`, `val` or `test`), `late_rate` (target fraction) and nullable `lag1` (the same route's previous-month target fraction). Sections 4, 5 and 7 specify chronological evaluation. The high-delay threshold and the fallback are both estimated on training data. The comparison uses the same rows and metrics before and after the patch.
- **Output and what went into the project** Codex found that C1 used the full evaluation split to impute missing `lag1` for the ranking metrics. In section 7, it replaced that fallback and the separate zero fallback for F1 with a single training median and refreshed the classification table. The other class scores in that table matched the original results.
- **Verification by Codex** Reran the relevant cells of the notebook from `main` at `61d1219` with the archived raw CSV. All 12,834 processed audit rows matched the previous snapshot on the five audited columns. Before/after comparisons identified 14 affected validation rows and 2 affected test rows. The three metrics agreed when restricted to rows with observed `lag1`.
- **Audit evidence** [Entry 6](AI_AUDIT.md#c1-persistence-audit).

### Prompt 5: station `0` rows (Data ingestion and cleaning)
- **Student:** Oryssa Stella TALATALA
- **Date and tool/model:** ChatGPT (model and date not recorded).
- **Goal:** check whether a behaviour of the cleaning code was expected: rows with the placeholder station `0` were relabelled `UNKNOWN` and then aggregated with other rows.
- **Prompt (verbatim, originally in French):**
  ```
  une ligne avec la station `0` est transformée en « UNKNOWN » puis agrégée avec d'autres lignes pour former de fausses routes. est-ce que c'est normal?
  ```
- **Constraints given to the model:** none. The prompt is one question, with no schema, assumptions or leakage guardrails.
- **Output summary:** not recorded. The reply is no longer available.
- **What you kept, changed or rejected:** the reply is not recorded, so what was taken from it is not known. In the current notebook (section 2), rows with the placeholder station are dropped and their number is written to the cleaning log.
- **How you verified it:** not recorded for the reply. The cleaning log of the current notebook reports 0 such rows in the real file.
- **Link to AI_AUDIT.md entry, if a flaw was found:** entry 1.

### Prompt 6: column names and mapping check (Data ingestion and cleaning)
- **Student:** Oryssa Stella TALATALA
- **Date and tool/model:** ChatGPT (model and date not recorded).
- **Goal:** find out how to verify the mapping between the raw column names (which contain accents and apostrophes) and the short names used in the notebook.
- **Prompt (verbatim, originally in French):**
  ```
  Les colonnes contiennent dans leurs noms des accents et des apostrophes. Comment procéder à la vérification des mappings?
  ```
- **Constraints given to the model:** none. The prompt is one question, with no schema, assumptions or leakage guardrails.
- **Output summary:** not recorded. The reply is no longer available.
- **What you kept, changed or rejected:** the reply is not recorded, so what was taken from it is not known. In the current notebook (section 1.1), columns are matched on normalised names (accents and apostrophes removed) and the resulting mapping is printed so that it can be compared with the raw header.
- **How you verified it:** not recorded for the reply.
- **Link to AI_AUDIT.md entry, if a flaw was found:** entry 2 (a risk that was checked, no wrong column found).

### Prompt 7: audit of module 3 tuning choices (sections 6 and 10)
- **Student:** Pierre-Olivier WAFO Bakam
- **Date and tool/model:** 2026-12-08, Claude (Opus 5.5)
- **Goal:** check two tuning decisions of my module: a boosting hyperparameter on the border of its grid, and a Ridge alpha selected and scored on the same validation year.
- **Prompt (verbatim):**
  ```
  I'm auditing my module (sections 6 and 10 of the notebook). Use only the 5 forward-chaining folds on train+validation, keep the preprocessing inside the Pipeline and don't touch the test months.
  First, the best HistGradientBoosting max_depth is 3, the smallest value in the grid. Rerun the CV with max_depth 1, 2 and 3 and keep the other best parameters.
  Second, in section 6 Ridge alpha was picked on the validation year and scored on that same year. Compare alpha 10 and 100 in CV.
  Give me the MAE of predictions clipped to [0,1], mean and std over folds, and tell me if each gap is bigger than the std.
  ```
- **Constraints given to the model:**
  - Schema (columns, types): notebook features and target of section 4 (late_rate in [0, 1]); predictions clipped to [0, 1].
  - Assumptions stated: other boosting parameters fixed at their CV-selected values; a gap only counts if it is larger than the std over folds.
  - Leakage guardrails: preprocessing inside the Pipeline; existing forward-chaining folds on train + validation only; no test months.
- **Output summary:** boosting max_depth 1 / 2 / 3: CV MAE 3.802 / 3.769 / 3.756 pp (std about 0.28). Ridge alpha 10 / 100: CV MAE 3.733 / 3.730 pp (std 0.33 / 0.36), while the validation year alone gives 3.880 / 3.924 pp. No gap is larger than the std over folds.
- **What you kept, changed or rejected:** kept max_depth = 3 (now inside the grid); kept alpha = 100 from section 10 as the reference Ridge; the section 6 validation MAE is now described as optimistic.
- **How you verified it:** checked that the development set ends before the first test month and that each fold trains strictly before its validation block; per-fold MAE printed and compared with the std over folds; added cell 10.1 to the notebook so the check can be rerun.
- **Note:** the text of this entry and of AI_AUDIT entries 7 and 8 was drafted with Claude in the same session, then checked and edited by Pierre-Olivier.
- **Link to AI_AUDIT.md entry:** entries 7 and 8.

## Additional disclosed AI interactions

The numbered entries above record the selected critical prompts. The full wording and verification notes for the additional interactions remain in the [original prompt log at commit 61d1219](https://github.com/oryssatalatala-cell/ml-sncf-delays/blob/61d12193178e800bad7544efc26a6e43558fa773/ai_governance/PROMPT_LOG.md).

### Data checks and report draft

Yehor NALYVAIKO used Claude (Opus 5.5) on 2026-12-03 to investigate recurring routes whose service label changed, measure errors for low-volume routes and draft the Week 4 report from observed notebook outputs. The two data checks were kept as descriptive results. The group matched the report's figures against the notebook. See original Prompt 5 and AI_AUDIT entries 3 and 4.

### Week 3 helper functions (section 10)

Pierre-Olivier WAFO Bakam used Claude (Anthropic, on another account) on 2026-11-27 to help write the four most complex helper functions of module 3: `forward_folds`, `oof_predict` (with `persistence_oof`), the forward-chained stacking loop (with `predict_stack`) and `block_boot`. The section 10 code was committed to the repository the same day (commit 9861453). That conversation is no longer accessible, so the exact prompts cannot be reproduced. The design choices (time-ordered folds instead of K-fold, test months used once, model choice on cross-validation only) were set by the group. The functions were checked by rerunning the notebook: the fold table and the assert "training strictly before validation" pass, and the stacking is first scored on fold 2 as expected. The audit of this module on 2026-12-08 is documented in Prompt 7 and AI_AUDIT entries 7 and 8.
