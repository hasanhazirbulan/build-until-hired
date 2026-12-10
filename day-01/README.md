# Day 01 — AI Dataset Inspector

Training data can contain missing messages, unsupported labels, and inconsistent annotations. This notebook audits those issues in a small synthetic support-ticket dataset before the data is used for model development.

## Run locally

Open [main.ipynb](main.ipynb) with a Python 3 kernel and run all cells in order from this folder. Keep [tickets.csv](tickets.csv) beside the notebook. The audit itself uses only the Python standard library.

## How the audit works

1. Read the CSV with `csv.DictReader` and require the `text` and `label` columns.
2. Trim leading and trailing whitespace. A row is valid when its text is present and its label is `billing` or `other`.
3. Track normalized text and label pairs for duplicates and collect distinct labels per text to detect conflicts.
4. Report issue counts and class proportions. Proportions use all valid rows, including duplicates. If there are zero valid rows, display `n/a`.

A row can count as both missing text and invalid label. A conflict is counted once per text. If a CSV row is short and a required field is structurally absent, the reader raises an error with the CSV line number.

## Expected result

| Metric | Result |
|---|---:|
| Input rows | 6 |
| Valid rows | 4 |
| Missing text | 1 |
| Invalid labels | 1 |
| Duplicate rows | 1 |
| Texts with conflicting labels | 1 |
| Billing / other | 2 / 2 (50% each) |

## Checks and lessons

Six checks cover the example report, trimming and overlapping validation issues, header-only input, a missing column, an incomplete row, and a missing file. The implementation separates parsing, auditing, and presentation so that each step can be reasoned about independently.

This exercise shows how choosing the denominator changes a class distribution and how exact duplicates and conflicting labels require different data structures. Exact normalized matching surfaces obvious data-quality issues. Similar wording and resolution of conflicting annotations are outside the audit's scope.

## What I learned

I learned to separate CSV parsing from validation, track duplicates with a set of text–label pairs, and detect conflicts by grouping labels by text. I also learned why class proportions need an explicit denominator.

Continue with [Day 02](../day-02/README.md) to see how class imbalance affects model evaluation.
