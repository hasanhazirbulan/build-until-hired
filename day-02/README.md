# Day 02 — Imbalanced Classifier Scorecard

A majority-class baseline can achieve high accuracy while missing every case a team cares about. This notebook compares that baseline against example predictions for a binary support-ticket routing task.

## Run locally

Open [main.ipynb](main.ipynb) with a Python 3 kernel and run all cells from top to bottom. The notebook includes the synthetic labels and predictions. No external dataset or package is required.

## Evaluation setup

The fixture contains 10 tickets, two labeled `billing` and eight labeled `other`. The baseline predicts `other` for all tickets. The second set of predictions is fixed for demonstration. Both systems are evaluated against the same ground truth, with `billing` treated as the positive class.

| Metric | What it tells you |
|---|---|
| Accuracy | Fraction of all tickets assigned the correct label. |
| Billing precision | Fraction of predicted billing tickets that actually are billing. Displayed as `n/a` if there are no positive predictions. |
| Billing recall | Fraction of actual billing tickets that are correctly identified. |
| Macro-F1 | Mean of the two per-label F1 scores, giving each label equal weight. The notebook uses zero for an undefined per-label F1. |

## Results

| Prediction set | TP | FP | FN | TN | Accuracy | Billing precision | Billing recall | Macro-F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Majority baseline | 0 | 0 | 2 | 8 | 80% | n/a | 0% | 44.4% |
| Example predictions | 1 | 1 | 1 | 7 | 80% | 50% | 50% | 68.8% |

The example predictions recover one of the two billing tickets and introduce one false billing alert. Accuracy stays at 80% because the total number of mistakes stays the same. Billing recall exposes the recovered ticket, while macro-F1 reflects the change in performance across both labels.

## Checks and lessons

The notebook asserts the confusion counts and macro-F1 for each prediction set and checks that mismatched input lengths raise a `ValueError`. The length check prevents `zip()` from silently discarding unmatched records.

This exercise demonstrates how to build a transparent baseline, compute metrics directly from confusion counts, and pick metrics around the cost of errors. The comparison uses a small synthetic fixture and fixed predictions. A real routing decision would require representative evaluation data and an explicit trade-off between missed tickets and false alerts.

## What I learned

I learned to derive accuracy, precision, recall, and macro-F1 from confusion counts. Comparing the same tickets against a majority baseline showed how equal accuracy can conceal missed billing cases.

See [Day 01](../day-01/README.md) for the preceding dataset audit.
