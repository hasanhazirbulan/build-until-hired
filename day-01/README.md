# Day 01 — AI Dataset Inspector

A Python notebook that audits synthetic support tickets before classifier training. It checks missing text, invalid labels, duplicate rows, conflicting labels, and class distribution.

## Run locally

Open [main.ipynb](main.ipynb) in Jupyter or a Python notebook editor. Keep [tickets.csv](tickets.csv) in the notebook directory and run all cells in order with a Python 3 kernel. The audit uses only the Python standard library.

## Example result

| Metric | Count |
|---|---:|
| Input rows | 6 |
| Valid rows | 4 |
| Missing text | 1 |
| Invalid labels | 1 |
| Duplicate rows | 1 |
| Texts with conflicting labels | 1 |
| Billing / other | 2 / 2 (50% each) |

Class proportions use valid rows and include duplicates. These counts describe the synthetic example dataset.

## What I learned

- How CSV headers and quoted fields affect parsing with `csv.DictReader`.
- How to use `strip()`, Boolean checks, and membership tests to validate text and labels.
- How independent validation checks let one row contribute to multiple issue counts.
- How a set of `(text, label)` pairs tracks duplicates, while a dictionary of label sets exposes conflicting annotations.
- How the denominator changes class proportions and how to handle zero valid rows.
- How to test file and schema errors with temporary fixtures and separate parsing, auditing, and reporting.

## Why it matters for AI engineering

Class distribution helps select a baseline and interpret later model metrics. Missing fields and conflicting labels expose records that need review before training. Duplicate counts surface rows that could inflate evaluation scores if related records later cross a train/test boundary. The next project uses this foundation to compare a majority-class baseline with alternatives.

## Verification and scope

Six checks cover the example report, trimming and overlapping validation issues, header-only input, a missing column, an incomplete row, and a missing file. Duplicate and conflict detection use exact normalized text. Similar wording and resolution of conflicting annotations are outside this notebook's scope.
