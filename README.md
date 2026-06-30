# Short-Term-Power-Load-Forecasting-Using-Prophet-XGBoost

A hybrid **Prophet-XGBoost** framework for **short-term power load forecasting** using Indian grid data, validated through **Real-Time Digital Simulator (RTDS)** and **RSCAD Hardware-in-the-Loop (HIL)** simulation.

---

# Overview

Accurate short-term load forecasting is essential for reliable and efficient operation of modern power systems. This project combines **Facebook Prophet** and **XGBoost** to predict power demand at **15-minute intervals**. The forecasted load profiles are then validated using **RTDS/RSCAD**, where voltage deviations between actual and predicted load scenarios are analyzed.

Unlike conventional forecasting projects that rely only on statistical metrics, this work validates predictions on a real-time power system simulation platform.

---

# Features

- Hybrid Prophet-XGBoost forecasting model
- 15-minute interval short-term load forecasting
- Temporal and cyclical feature engineering
- Weather and holiday-based regressors
- Hyperparameter optimization using Optuna
- Time-series cross-validation
- Hardware-in-the-Loop validation using RTDS and RSCAD
- Voltage deviation analysis for forecast validation

---

# Dataset

## Training Dataset

The model is trained using a **15-minute interval Indian power load dataset** containing:

- DateTime
- Power Load (MW)

The notebook expects the dataset in CSV format.

Example:

```
Gujarat_newlyedited.csv
```

Dataset columns:

```
DateTime
Power_MW
```

---

## Weather Data

Weather information is obtained using the **Meteostat API**, including:

- Temperature
- Relative Humidity

If weather data is unavailable, default values are automatically used.

---

# Feature Engineering

The following features are generated before training:

### Temporal Features

- Hour
- Minute
- Day of Week
- Month

### Cyclical Features

- Sine Encoding
- Cosine Encoding

### Calendar Features

- Indian Holidays
- Weekend Indicator

### Weather Features

- Temperature
- Humidity

### Lag Features

- Previous Load Values
- Up to **672 lag features** (one week)

---

# Machine Learning Models

## Prophet

Captures:

- Trend
- Daily Seasonality
- Weekly Seasonality
- Holiday Effects

---

## XGBoost

Learns the residual errors left by Prophet using engineered features.

---

## Hyperparameter Optimization

Performed using:

- Optuna
- TimeSeriesSplit Cross Validation

---

# Evaluation Metrics

The forecasting model is evaluated using:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)
- R² Score
- Precision
- Recall
- F1 Score

---

# RTDS Validation

The forecasted load profiles are exported and injected into an **RTDS-RSCAD** power system model.

Validation is performed by comparing:

- Actual load voltage profiles
- Forecasted load voltage profiles

Forecast accuracy is assessed through **voltage deviation analysis** across interconnected multi-bus power systems.

---

# Requirements

- Python 3.10+
- Jupyter Notebook or Google Colab

Required Python libraries:

- prophet
- xgboost
- optuna
- pandas
- numpy
- matplotlib
- scikit-learn
- meteostat
- holidays

Install all dependencies:

```bash
pip install prophet xgboost optuna pandas numpy matplotlib scikit-learn meteostat holidays
```

---

# How to Run

### Step 1

Clone or download this repository.

### Step 2

Open the notebook

```
New Prophet + XGBoost.ipynb
```

using:

- Jupyter Notebook
- Google Colab

### Step 3

Place the dataset

```
Gujarat_newlyedited.csv
```

in the same directory as the notebook.

### Step 4

Run all notebook cells sequentially.

---

# Output

The notebook generates:

- Forecasted power load values
- Actual vs Predicted load plots
- MSE, MAE, MAPE, and R² metrics
- Precision, Recall, and F1-score
- Excel file containing predicted load values
- Forecast data ready for RTDS/RSCAD validation

---

# Technologies Used

- Python
- Prophet
- XGBoost
- Optuna
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Meteostat API
- RTDS
- RSCAD

---

# Future Improvements

- Real-time deployment on NVIDIA Jetson Orin Nano
- CAN bus communication with Typhoon HIL
- Renewable energy forecasting
- Transformer-based forecasting models
- Larger multi-region datasets

---

# References

1. Liu, Y., Wang, H., & Chen, J. *A Novel Hybrid Forecasting Model Based on Prophet and XGBoost for Smart Grid Applications*. International Journal of Electrical Power & Energy Systems, 2023.

2. RTDS Technologies Inc. *RSCAD User Manual*, 2023.

3. Kuffel, R. et al. *RTDS—A Fully Digital Power System Simulator Operating in Real Time*, IEEE, 1995.

---

# Author

**Banoth Anand**

Department of Mathematics and Statistics

Indian Institute of Technology Kanpur
