# Drift-Monitoring

### Models decay: detect data drift, concept drift, and quiet performance decline before anyone else notices.

![Chain P](https://img.shields.io/badge/Chain%20P-0284C7?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/overview.png -->

> ⬜ **Scaffold pending.** Directory created to portfolio standard; full content (README, lesson plan, tour + quiz, skeleton code) still to be built. Part of **Chain P — MLOps & Applied ML**.

## Why This Was Built

A deployed model is a claim that the future resembles the past, and that claim expires. The world shifts,
user behavior changes, an upstream field starts arriving in a new format — and the model keeps returning
confident predictions the whole time. Nothing errors. That's what makes drift dangerous.

I want to build the detection properly: monitor the distribution of inputs, monitor the distribution of
predictions, and — where labels eventually arrive — monitor actual accuracy over time. Then set thresholds
that trigger review rather than panic.

## Why This Matters (Industry Application)

Monitoring is the difference between an ML system that's maintained and one that silently rots. It's a
core MLOps responsibility, and increasingly a compliance requirement in regulated domains where you must
demonstrate a model still performs as approved.

## Topics Covered

| Area | What this project covers |
|------|--------------------------|
| Data drift | Input distributions shifting away from training data |
| Concept drift | The relationship between inputs and target changing |
| Detection | PSI, KL divergence, and distribution tests |
| Delayed labels | Measuring performance when truth arrives late |
| Alerting | Thresholds that signal rather than cry wolf |
| Response | Retrain, roll back, or investigate upstream |

## How This Connects

Chain P (MLOps). Watches what **Serving-And-Rollback** deploys; triggers retraining through **Model-Registry-And-CICD**.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
