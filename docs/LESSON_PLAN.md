# 📖 Lesson Plan — Drift-Monitoring

> **Chain P — MLOps & Applied ML** | Models decay: detect data drift, concept drift, and quiet performance decline before anyone else notices.

## What This Project Is

Detect a silently decaying model: monitor input distributions, prediction distributions, and delayed-label performance, then decide what to do about it.

## Learning Objectives

By the end I can:

1. Distinguish **data drift** from **concept drift**.
2. Measure distribution shift with PSI and KL divergence.
3. Monitor prediction distributions when labels are unavailable.
4. Evaluate performance when ground truth arrives late.
5. Set alert thresholds that signal rather than cry wolf.
6. Decide between retrain, roll back, and investigate upstream.

## Software You Will Use

- Python, pandas, scipy.
- Evidently AI (optional).
- Prometheus/Grafana for time-series alerts.

## Build Order

1. Establish a training-data baseline profile.
2. Simulate data drift and detect it with PSI.
3. Simulate concept drift; show input monitoring alone misses it.
4. Monitor prediction distribution as an early proxy.
5. Implement delayed-label performance tracking.
6. Set thresholds and write the response runbook.

## Common Mistakes to Avoid

- Monitoring only accuracy and waiting months for labels.
- Alert thresholds so tight that everyone mutes the channel.
- Detecting drift with no defined response.
- Confusing an upstream data bug with genuine drift.
- Retraining automatically on drifted data without inspecting it first.

## Check Your Understanding

The quiz covers data vs concept drift, PSI interpretation, monitoring without labels, and choosing a response.

## Why This Matters (Industry Application)

Monitoring is the difference between an ML system that's maintained and one that silently rots. It's a
core MLOps responsibility, and increasingly a compliance requirement in regulated domains where you must
demonstrate a model still performs as approved.

## Reflection Questions

- Would you retrain automatically on drift detection? What could go badly wrong if you did?
- How would you distinguish real-world change from a broken upstream pipeline?
