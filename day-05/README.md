# Day 05 — Lexical Ticket Search

A support agent searches past tickets for similar issues. This notebook ranks four synthetic tickets using word overlap and binary TF-IDF with cosine similarity, then compares both methods against manually labeled queries.

## Run locally

Open [main.ipynb](main.ipynb) with a Python 3 kernel and run all cells in order. The notebook embeds its fixtures and uses the standard library.

## How it works

- **Word overlap** counts shared unique tokens after lowercasing and splitting on whitespace.
- **Binary TF-IDF** assigns each present token its corpus IDF weight. With N tickets and document frequency DF, the weight is `log((1 + N) / (1 + DF)) + 1`. Cosine similarity normalizes the dot product by both vector norms.
- **Recall@k** measures how many of a query's relevant tickets appear in the first k results. Both rankers use the same relevance labels.

## Results

| Ranker | Mean Recall@1 | Mean Recall@2 |
|---|---:|---:|
| Word overlap | 0.83 | 1.00 |
| TF-IDF + cosine | 0.83 | 1.00 |

For `reset password`, word overlap ties T001 and T002. Cosine ranks T002 first because the two tickets share the same query tokens and T002 has the smaller vector norm. Both tickets are relevant, so swapping their order leaves Recall@1 and Recall@2 unchanged.

The `refund` query produces all-zero scores. This is a separate no-match case because the fixture has no relevant ticket for that query. The notebook prints the raw ranking. A search interface could show “No matches” when every score is zero.

## What I learned

- I counted document frequency and used smoothed IDF to weight less frequent terms.
- I implemented cosine similarity with a zero-vector check and explained how normalization broke a word-overlap tie.
- I compared two rankers with Recall@k and learned why a ranking change can leave that metric unchanged.
- I identified the limits of exact token matching. For example, `passcode` and `password` do not match.

The three labeled queries demonstrate the mechanics. A larger, representative query set would be needed to compare retrieval quality for real support traffic.
