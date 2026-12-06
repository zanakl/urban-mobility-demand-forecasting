# Urban Mobility – Demand Forecasting & Anomaly Detection

## Project Overview

This project analyzes NYC Yellow Taxi trip data to explore taxi demand patterns, forecast hourly demand, and detect unusual changes in demand.

The main goal is to understand how taxi demand changes over time and to build a simple forecasting model that can identify hours when actual demand differs significantly from expected demand.

The project includes data cleaning, exploratory data analysis, time series analysis, machine learning forecasting, and anomaly detection.

## Dataset

The project uses the NYC Yellow Taxi trip dataset for January 2025.

The dataset contains information about taxi trips, including pickup and drop-off timestamps, trip distances, passenger counts, and fare information.

The original dataset contains 3 475 226 records.

After data cleaning, 3 475 060 records remained.

Dataset source: [NYC Taxi & Limousine Commission – Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)

## Project Workflow

The project follows these main steps:

1. **Data Loading and Exploration**  
   Loading the dataset and examining its structure, columns, and data quality.

2. **Data Cleaning**  
   Filtering trips to January 2025 and removing records with invalid trip durations.

3. **Demand Analysis**  
   Aggregating taxi trips by hour and day to explore demand patterns.

4. **Data Processing with Pandas, Polars, and DuckDB**  
   Performing equivalent data processing operations and comparing the results.

5. **Time Series Analysis**  
   Exploring hourly demand patterns and autocorrelation to understand temporal dependencies.

6. **Demand Forecasting**  
   Building a seasonal naive baseline and a Random Forest regression model to forecast hourly taxi demand.

7. **Anomaly Detection**  
   Using prediction residuals, Z-score, and Isolation Forest to identify unusual changes in demand.

8. **Pipeline**  
   Combining data loading, cleaning, hourly aggregation, forecasting, and anomaly detection into a single pipeline.

## Technologies Used

- Python
- Pandas
- Polars
- DuckDB
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Lab
- uv

## Forecasting Results

The forecasting models were evaluated using Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).

The seasonal naive model was used as a baseline for comparison with the Random Forest model.

| Model | MAE | RMSE |
|---|---:|---:|
| Seasonal Naive | 628.07 | 995.80 |
| Random Forest | 444.56 | 643.13 |

The Random Forest model achieved lower MAE and RMSE than the baseline, indicating that it provided more accurate hourly demand predictions during the test period.

## Anomaly Detection Results

Anomaly detection was performed on the forecasting residuals, which represent the difference between actual and predicted taxi demand.

Two methods were used:

- **Z-score** – identified 3 potential anomalies with large deviations from the average residual.
- **Isolation Forest** – identified 30 unusual observations.

Both methods detected the same three largest negative deviations, while Isolation Forest identified additional observations with unusual prediction errors.

These results demonstrate how forecasting errors can be used to identify periods of unusual taxi demand.

## Project Structure

```text
urban-mobility-demand-forecasting/
├── data/
│   └── raw/                     # Dataset excluded from GitHub
├── notebooks/
│   └── 01_data_exploration.ipynb
├── src/
│   └── urban_mobility_forecasting_demand/
│       └── __init__.py
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

The raw dataset is stored locally in `data/raw/` and is excluded from version control because of its file size. It can be downloaded from the [NYC TLC website](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).

## Conclusion

This project applied data analysis, time series forecasting, and anomaly detection techniques to a large real-world taxi trip dataset.

The analysis showed that hourly taxi demand contains recurring temporal patterns. The Random Forest model improved forecasting accuracy compared to the seasonal naive baseline.

The project also demonstrated how different data processing libraries can be used to obtain consistent results and how forecasting errors can help identify unusual changes in demand.