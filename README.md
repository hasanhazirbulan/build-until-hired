# Build Until Hired — AI Engineer Edition

A project-based AI engineering portfolio by Hasan Hazirbulan. Each project answers a concrete engineering question and includes a runnable example, the assumptions behind it, and checks that a reader can reproduce.

The opening projects follow a support-ticket classification workflow. Day 01 inspects the quality and distribution of labeled inputs. Day 02 uses that distribution to build a majority-class baseline and shows how evaluation metrics can favor different decisions. Day 03 builds a repeatable ingestion and export pipeline. Day 04 keeps related records together when preparing evaluation splits. Day 05 compares two ways of retrieving related tickets.

## Project index

| Day | Project | What you can reproduce |
|---|---|---|
| 01 | [AI Dataset Inspector](day-01/README.md) | Audit a six-row CSV for missing text, invalid labels, duplicates, and conflicting annotations. |
| 02 | [Imbalanced Classifier Scorecard](day-02/README.md) | Compare two prediction sets with equal accuracy and different billing recall and macro-F1. |
| 03 | [Ticket Dataset Builder](day-03/README.md) | Import overlapping CSV batches without duplicating IDs and export three verified tickets to JSONL. |
| 04 | [Leakage-Safe Dataset Splitter](day-04/README.md) | Keep conversations isolated across train, dev, and test and reproduce a saved split manifest. |
| 05 | [Lexical Ticket Search](day-05/README.md) | Rank tickets with word overlap and TF-IDF, then compare Recall@1 and Recall@2. |

## Run the notebooks

Use a Python 3 kernel in Jupyter or another notebook editor. Open a project's notebook and run its cells from top to bottom. The first five projects use only the Python standard library. For Day 01, start the notebook with its project folder as the working directory so it can find the included CSV.

## Read the results

The notebooks use synthetic fixtures small enough to verify by hand. The numbers illustrate data-quality and evaluation behavior on those fixtures. Each project's README explains its input, how metrics are counted, and what the checks cover.
