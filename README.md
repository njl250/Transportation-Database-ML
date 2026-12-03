# Transportation Database and Machine Learning Project

**CSDS 341 Final Project, Fall 2026** · Kane Chen and Noah Leibowitz

## Overview

This project develops a PostgreSQL database and machine learning pipeline to examine transportation choices between NYC Yellow Taxis and Citi Bike.

Using 2024 trip data, the project builds a relational database, implements normalized and wide feature-store designs, evaluates SQL queries and indexing strategies, and applies machine learning classification models to predict transportation mode.

## Dataset

The project uses 2024 NYC Yellow Taxi and Citi Bike trip data.

- 120,000 sampled Yellow Taxi trips
- 120,000 sampled Citi Bike trips
- 240,000 total trips

The dataset is balanced between transportation modes for classification purposes and does not represent actual transportation mode shares. See [`data/README.md`](data/README.md) for sources and sampling details.

## Project Structure

- `src/` — SQL database script, Jupyter notebook, and Python dependencies
- `data/` — Data sources and sampling details
- `evaluation/` — Database performance and machine learning evaluation results
- `report/` — Final project report
- `presentation/` — Final presentation

## Technologies

- PostgreSQL
- Python
- Jupyter Notebook
- SQLAlchemy
- Pandas and NumPy
- Scikit-learn
- Matplotlib

## Getting Started

1. Install PostgreSQL and create a database for the project (the default name is `Transportation_Database`).
2. Install the Python dependencies:
   ```bash
   pip install -r src/requirements.txt
   ```
3. Copy `.env.example` to `.env` and fill in your own PostgreSQL credentials (`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`, `DB_NAME`). Do not commit this file; it is excluded by `.gitignore`.
4. Open `src/CSDS 341 Project Notebook.ipynb` and run it **through Section 5**. This downloads the 2024 data, samples 10,000 trips per month for each mode, and loads the samples into the staging tables `taxi_staging` and `bike_staging`.
5. Run `src/Transportation_Database.sql` against the database. This builds the normalized schema from the staging tables, populates both feature stores, creates the `trip_analytics` view, and runs the analytical queries and index benchmarks (`EXPLAIN (ANALYZE, BUFFERS)`).
6. Return to the notebook and run the remaining sections to benchmark feature retrieval, train and evaluate the Naive Bayes and Logistic Regression models, and store predictions.

> **Note:** Running the SQL script drops and recreates all permanent tables, including stored predictions. To store predictions again after rebuilding, set `RUN_PREDICTION_INSERT = True` in notebook Section 9.2 for one run.

## Project Components

- Relational database design and implementation
- SQL analytical queries and database indexing experiments
- Normalized and wide feature-store implementations
- Feature retrieval performance comparisons
- Machine learning classification using Naive Bayes and Logistic Regression
- Prediction storage and database auditing

## Notes

This repository contains project code and documentation. Raw datasets and database credentials are not included.
