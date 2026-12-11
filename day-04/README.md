# Day 04 — Leakage-Safe Dataset Splitter

Related messages can make evaluation look better than it is when parts of the same conversation appear in training and testing. This notebook assigns whole conversations to train, dev, or test and saves the ticket assignments in a JSON manifest.

## Run locally

Open [main.ipynb](main.ipynb) with a Python 3 kernel and run all cells. The notebook uses six synthetic tickets and the Python standard library. It writes [split_manifest.json](split_manifest.json) to the working directory.

## How it works

Sort the unique conversation IDs and shuffle them with a fixed seed. Assign one conversation to dev, one to test, and the rest to train. Every ticket inherits its conversation's split. Sort the manifest rows by ticket ID, then read the file back and check ticket coverage and conversation isolation.

| Split with seed 7 | Conversations | Tickets |
|---|---:|---:|
| Train | 2 | 2 |
| Dev | 1 | 2 |
| Test | 1 | 2 |

The saved manifest has six tickets. Reversing input order preserves the group assignment, and two runs with the same seed produce identical output. The fixture illustrates group isolation. The algorithm assigns a fixed number of groups to dev and test and does not stratify labels or target ticket-level ratios.

## What I learned

- I learned to split by conversation ID to keep related tickets in the same evaluation partition.
- I used pairwise set checks to detect overlap and saw why counting tickets alone misses this form of leakage.
- I used a fixed seed and sorted inputs to reproduce assignments. Comparing seeds showed that group counts can stay fixed while ticket counts change.
- I saved a manifest and checked its coverage and group isolation after reading it back.

See [Day 03](../day-03/README.md) for the preceding ingestion and export exercise.
