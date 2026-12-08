# CONTRIBUTIONS

## Team members (Group 3)
- Oryssa Stella TALATALA
- Pierre-Olivier WAFO Bakam
- Hugo HOUPPE
- Yehor Nalyvaiko

## Pipeline modules and proposed owners

The module owners below are proposed for the final walkthrough. The team should confirm the assignments before submission.

| Module | Notebook sections | Proposed owner |
|--------|-------------------|----------------|
| 1. Data ingestion and cleaning | 1 and 2 | Oryssa Stella TALATALA |
| 2. EDA and feature engineering | 3, 4 and 12.1 | Yehor NALYVAIKO |
| 3. Temporal split and regression models | 5, 6, 10 and 12.2 | Pierre-Olivier WAFO Bakam |
| 4. Evaluation, error analysis and report | 6.1, 7, 8 and `report/` | Hugo HOUPPE |

## Hugo HOUPPE · C1 evaluation audit · 2026-12-08

Hugo requested a technical review of the Week 2 C1 classification baseline. OpenAI Codex reproduced the evaluation-split imputation flaw on the bundled data, applied a training-only fallback to section 7 of the notebook from `main`, and reran the relevant cells. The before/after scores and verification steps are in [AI_AUDIT](AI_AUDIT.md#c1-persistence-audit). The interaction and its constraints are documented in [PROMPT_LOG](PROMPT_LOG.md#prompt-4-audit-and-correction-of-c1-persistence).
