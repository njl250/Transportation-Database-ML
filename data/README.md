# Data Instructions

This project uses 2024 NYC Yellow Taxi and Citi Bike trip data.

## Data Sources

- **Yellow Taxi:** NYC Taxi & Limousine Commission (TLC) trip record data — https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
- **Citi Bike:** Citi Bike System Data — https://citibikenyc.com/system-data

## Data Preparation

The project uses a sample of 10,000 trips per month for each transportation mode.

- Yellow Taxi: 120,000 trips
- Citi Bike: 120,000 trips

You do not need to download the data by hand. The notebook downloads the 2024 monthly files automatically and saves them to a local `nyc_transportation_data/` folder next to the notebook. Sampling uses a fixed random seed (`random_state=42`), so rerunning the notebook produces the same sample.

Raw datasets are not included in this repository because of their size. The notebook handles loading and preparing the data for the database pipeline.
