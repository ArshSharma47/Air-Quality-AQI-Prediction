# Air Quality AQI Prediction

This project analyzes global air pollution data and builds a simple machine learning model to predict AQI values.

It was created as a first-semester data science project and includes data cleaning, exploratory data analysis, PCA visualization, and linear regression.

## Project Structure

```text
Air-Quality-AQI-Prediction/
  README.md
  requirements.txt
  .gitignore
  code/
    air_quality_aqi_prediction.ipynb
  dataset/
    global_air_pollution_dataset.csv
```

## What This Project Does

- Loads and cleans a global air pollution dataset
- Explores AQI values and pollutant patterns
- Visualizes pollutant distributions and relationships
- Uses PCA to reduce feature dimensions
- Trains a regression model to predict AQI value
- Evaluates the model using common regression metrics

## Dataset

The dataset is stored in:

```text
dataset/global_air_pollution_dataset.csv
```

It includes country, city, AQI value, AQI category, and pollutant-level AQI values for CO, Ozone, NO2, and PM2.5.

## Setup

Install the required Python packages:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook code/air_quality_aqi_prediction.ipynb
```

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Model

The notebook uses Linear Regression to predict AQI values based on pollutant AQI features.
