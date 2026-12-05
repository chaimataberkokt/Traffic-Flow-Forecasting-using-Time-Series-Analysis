# Time Series Analysis of Traffic Flow

This project analyzes hourly traffic flow at Junction 1 using data from November 2015. It extracts a univariate time series and applies time-series techniques for visualization, stationarity testing, model fitting, and forecasting.

## Project Files

- `notebooks/TSA_Individual_Project_Notebook.ipynb` - R notebook containing the main time-series analysis.
- `notebooks/conv_notebook.ipynb` - Python notebook used to extract the Junction 1 November 2015 time series.
- `Data/TSA_Dataset.csv` - Source traffic dataset.
- `Data/time_series.csv` - Extracted hourly `Vehicles` time series.

## Requirements

The main analysis is written in R. Install the packages used by the notebook:

```r
install.packages(c(
  "quantmod",
  "TSA",
  "tseries",
  "forecast",
  "ggplot2",
  "lubridate",
  "readr"
))
```

The extraction notebook uses Python 3 and pandas:

```bash
pip install -r requirements.txt
```

## Running the Project

Open `notebooks/TSA_Individual_Project_Notebook.ipynb` in Google Colab or Jupyter with an R kernel. Run the cells from top to bottom; the notebook reads `../Data/time_series.csv`.

To regenerate `Data/time_series.csv`, open `notebooks/conv_notebook.ipynb` and run it in an environment where the notebook working directory is the `notebooks` folder.

## Dataset

The original Kaggle dataset is available at:

https://www.kaggle.com/datasets/vetrirah/ml-iot?resource=download&select=train_ML_IOT.csv
