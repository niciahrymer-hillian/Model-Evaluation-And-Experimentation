# Model-Evaluation-And-Experimentation

### Judge a model honestly: the right metric for the problem, cross-validation, imbalanced data, and resisting the number you want.

![Chain R](https://img.shields.io/badge/Chain%20R-4F46E5?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain R — Data Science & Statistics**.

## Why This Was Built

Choosing the wrong metric is how a useless model gets shipped. Accuracy on an imbalanced dataset is the
classic example — predict the majority class every time and score 99%, having learned nothing.

I want to build the habit of choosing the metric from the *problem*: what does a false positive cost here
versus a false negative? For tenant screening, wrongly rejecting a qualified applicant is a serious harm
that raw accuracy completely hides. Evaluation is an ethical question as much as a technical one.

## Why This Matters (Industry Application)

Evaluation is where data-science interviews concentrate, because it reveals whether someone understands
the problem or just the library. In practice it's the discipline that stops a team from deploying something
harmful while congratulating themselves on a high score.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Metric selection | Matching the metric to what the decision costs |
| Imbalance | Precision, recall, F1, and PR curves |
| Cross-validation | K-fold, stratification, and time-series splits |
| Baselines | Comparing against something naive before celebrating |
| Overfitting | Detecting it in validation, and honest test discipline |
| Error analysis | Looking at what the model gets wrong, and on whom |

## How This Connects

Chain R (Data Science). Judges **ML-Modeling-Classic**; the rigor carries into **Drift-Monitoring** and **AB-Testing-And-Business-Metrics**.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
