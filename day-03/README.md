# Day 03 — Ticket Dataset Builder

A small data pipeline for support tickets. It validates CSV batches, imports tickets into an in-memory SQLite database, and exports one JSON object per line for downstream processing.

## Run locally

Open [main.ipynb](main.ipynb) in a Python 3 notebook environment and run all cells. The CSV fixtures are embedded and the code uses the Python standard library. The notebook writes [tickets.jsonl](tickets.jsonl) to the working directory.

## Expected results

| Operation | Tickets in SQLite |
|---|---:|
| First import | 2 |
| Second import with one new ID | 3 |
| Repeat the second import | 3 |

An existing ticket keeps its original text when the same ID arrives again. The notebook also checks quoted commas, invalid labels, transaction rollback after a constraint violation, and the three-record JSONL round trip. The export is sorted by ticket ID.

## What I learned

- Use a primary key to track ticket identity even when two tickets contain the same message.
- Make batch ingestion idempotent with a conflict rule and verify that existing values survive a retry.
- Validate headers and labels before writing. Report bad records with their CSV line number.
- Export stable JSONL and read it back to verify record IDs and message content.

## Scope

The notebook uses synthetic data and an in-memory database. It rebuilds the dataset on each run. The checked-in JSONL is the resulting sample export.
