# Evaluation Results

This folder holds the evaluation results reported in the final report (Section 7). The SQL that produces the index benchmarks is in `src/Transportation_Database.sql` (Sections 30–34 and 41). The feature-retrieval benchmark and the machine learning evaluation are in `src/CSDS 341 Project Notebook.ipynb`.

## Index Performance

Query plans were captured with `EXPLAIN (ANALYZE, BUFFERS)` before and after creating each index on `trip`.

| Query | Index | Before index (ms) | After index (ms) | Index used? |
|---|---|---|---|---|
| 1 | `trip(mode)` | 50.625 | 47.308 | No |
| 2 | `trip(mode, start_time_id)` | 128.242 | 123.504 | No |
| 5 | `trip(mode, distance)` | 47.477 | 83.705 | Yes |
| 5 (selective, distance > 25 mi) | `trip(mode, distance)` | 48.213 | 1.390 | Yes (bitmap index scan) |

The selective version of Query 5 matches 338 of 120,000 taxi trips (0.28%).

The full query plans are saved as CSV files exported from pgAdmin:

| Query | Before index | After index |
|---|---|---|
| 1 | `Query1BeforeIndex.csv` | `Query1AfterIndex.csv` (sequential scan; index not used) |
| 2 | `Query2BeforeIndex.csv` | `Query2AfterIndex.csv` (sequential scan; index not used) |
| 5 | `Query5BeforeIndex.csv` | `Query5AfterIndex.csv` (bitmap index scan on `idx_trip_mode_distance`) |
| 5 (selective) | `Query5SelectiveBeforeIndex.csv` | `Query5SelectiveAfterIndex.csv` (bitmap index scan on `idx_trip_mode_distance`) |

## Feature Retrieval Performance

| Feature store | Rows stored | Retrieval time (s) |
|---|---|---|
| Normalized (`trip_feature`) | 1,200,000 | 5.82 |
| Wide (`trip_feature_wide`) | 240,000 | 2.90 |

## Machine Learning Models

Evaluated on a 48,000-trip test set (80/20 split of 240,000 trips).

| Model | Accuracy | ROC-AUC | Average precision |
|---|---|---|---|
| Naive Bayes | 54.80% | 0.5809 | 0.5645 |
| Logistic Regression | 55.97% | 0.5872 | 0.5652 |

- `roc_curve.png` — ROC curves for both models
- `pr_curve.png` — precision-recall curves for both models
