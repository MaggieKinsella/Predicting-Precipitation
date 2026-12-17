# Predicting Precipitation by Analyzing Atmospheric Variables

**Authors:** Maggie Kinsella and Ricky Ramos

## Project Overview

This project explores whether daily precipitation at the Disney Wilderness Preserve (NEON site code: **DSNY**) in Florida can be predicted using atmospheric measurements. Using environmental observations from the National Ecological Observatory Network (NEON), the analysis combines wind, relative humidity, radiation, air pressure, and precipitation data into a daily time-series dataset.

A **Linear Regression** model is trained to predict the log-transformed daily precipitation target. The project also uses exploratory visualizations and correlation analysis to examine relationships between atmospheric conditions and rainfall.

## Objectives

- Collect and combine atmospheric measurements from multiple NEON data products.
- Aggregate sub-daily observations into daily measurements.
- Explore precipitation patterns and relationships with atmospheric variables.
- Prepare the data for machine learning, including missing-value handling and feature scaling.
- Train and evaluate a Linear Regression model.
- Interpret model performance and discuss limitations of predicting an intermittent, event-driven environmental variable.

## Data

The data comes from the [National Ecological Observatory Network (NEON)](https://www.neonscience.org/) and is accessed through the [NEON Data Portal](https://data.neonscience.org/data-products).

The notebook uses observations for the **DSNY** site and combines these data categories:

- Wind
- Relative humidity
- Shortwave and longwave radiation (net radiometer)
- Air pressure
- Tipping-bucket precipitation

The notebook's resulting merged dataset contains **2,008 daily observations**, covering **January 1, 2020 through June 30, 2025**, and 17 columns before feature selection. The source observations are read from 30-minute CSV files and aggregated by date.

### Main variables

| Variable | Description |
|---|---|
| `windSpeedMean` | Daily mean wind speed |
| `windSpeedMaximum` | Daily maximum wind speed |
| `windDirMean` | Daily mean wind direction |
| `RelativeHumidityMean` | Daily mean relative humidity |
| `RelativeHumidityMinimum` | Daily minimum relative humidity |
| `RelativeHumidityMaximum` | Daily maximum relative humidity |
| `inSWRadiationMean` / `outSWRadiationMean` | Incoming and outgoing shortwave radiation |
| `inLWRadiationMean` / `outLWRadiationMean` | Incoming and outgoing longwave radiation |
| `NetSWRadiation` / `NetLWRadiation` | Calculated net shortwave and longwave radiation |
| `NetRadiation` | Combined net radiation |
| `StaticPressureMean` | Daily mean static air pressure |
| `PrecipitationBulkMean` | Daily precipitation measure used to construct the target |
| `log_precipitation` | Log-transformed target: `log1p(PrecipitationBulkMean)` |

The notebook combines the source tables using dates that appear in all five datasets (an inner join). It applies linear interpolation to missing values after merging.

**Data access note:** The notebook currently reads files from Google Drive folders such as `NEON_wind-2d/`, `NEON_rel-humidity/`, `NEON_rad-net/`, `NEON_pressure-air/`, and `NEON_precip-tipping/`. The raw NEON files are not included in this repository. You will need to obtain the corresponding data from NEON and update the folder paths in the notebook for your own environment. Follow NEON's data-use and citation guidance when redistributing or describing downloaded data.

## Methods

1. **Data collection and integration:** Read the 30-minute NEON CSV files for the DSNY site and combine the atmospheric datasets by date.
2. **Daily aggregation:** Calculate daily summaries for the atmospheric variables and daily precipitation totals.
3. **Target transformation:** Apply `numpy.log1p()` to daily precipitation to reduce the influence of its strongly right-skewed distribution.
4. **Exploratory data analysis:** Create distribution plots, yearly time-series plots, scatterplots, and a correlation heatmap.
5. **Train/test split:** Use an 80/20 split with `random_state=42`.
6. **Feature preparation:** Remove date and selected redundant or highly related variables from the model inputs, then standardize the remaining numeric features with `StandardScaler`. The scaler is fitted on the training data and applied to the test data.
7. **Modeling:** Fit a scikit-learn Linear Regression model.
8. **Evaluation:** Calculate MSE, RMSE, MAE, MAPE, and R-squared, and compare actual versus predicted target values visually.

## Model Results

The notebook's saved output reports the following test-set metrics:

| Metric | Reported value |
|---|---:|
| Mean Squared Error (MSE) | 4.5244 |
| Root Mean Squared Error (RMSE) | 2.1271 |
| Mean Absolute Error (MAE) | 1.7365 |
| Mean Absolute Percentage Error (MAPE) | 4,773,475,142,617,113 |
| R-squared | 0.3741 |

The model's R-squared indicates that it explains approximately **37.41% of the variation in the log-transformed precipitation target** in this test split.

**Metric interpretation:** Because the model is trained to predict `log_precipitation`, MSE, RMSE, and MAE are calculated on that transformed scale. They should not be described as errors in millimeters unless predictions are first converted back to the original precipitation scale and evaluated against original-scale values.

MAPE is not useful for this dataset in its current form because the target includes zero values (and very small values). Percentage errors become undefined or extremely large when actual values are zero or close to zero. The extremely large reported MAPE should therefore not be interpreted as a meaningful percentage prediction error.

### Visualizations

**Raw vs. Log-Transformed Precipitation Distribution**
![Comparison of raw and log1p-transformed daily precipitation distributions](figures/raw%20vs%20transformed%20prec.png)

**Correlation Heatmap**
![Correlation heatmap of atmospheric variables and log-transformed precipitation](figures/corr%20heatmap%20prec.png)

**Actual vs. Predicted Precipitation (`log1p` scale)**
![Actual vs predicted log-transformed daily precipitation](figures/true%20vs%20predicted%20values.png)

## Key Findings and Interpretation

- Relative humidity has the strongest correlation with the transformed precipitation target among the variables shown in the notebook's correlation heatmap.
- Humidity appears to be associated with rainfall, but high humidity alone does not guarantee precipitation.
- Wind speed and air pressure show substantial variation and do not independently explain rainfall amounts.
- The actual-versus-predicted plot suggests that the linear model has difficulty capturing the largest precipitation events and tends to produce less extreme predictions.
- The model captures some relationships in the atmospheric data, but a substantial amount of precipitation variability remains unexplained.

These are associations and predictive findings from this analysis; they should not be interpreted as proof that an individual variable causes rainfall.

## Limitations

- **Limited predictors:** Rainfall is affected by additional factors not represented in this model, including temperature, cloud cover, topography, broader weather systems, and moisture transport.
- **Daily aggregation:** Aggregating 30-minute measurements to daily values can hide short-term atmospheric changes and storm dynamics.
- **Zero-inflated and skewed target:** Many days have little or no rain, while a smaller number of days have heavy rainfall. This makes precipitation difficult to predict with ordinary linear regression.
- **Model assumptions:** Linear Regression may not capture nonlinear relationships, thresholds, or interactions among atmospheric variables.
- **Time-series validation:** The notebook uses a randomized train/test split. Since observations are chronological, a time-ordered split would provide a stronger test of how well the model predicts future dates.
- **Missing-value handling:** Linear interpolation is applied to the merged dataset before the train/test split. A more rigorous time-series workflow should review how missing values are handled and ensure that information from later dates does not influence earlier observations.
- **Metric limitations:** MAPE is unsuitable when actual precipitation can be zero. The reported error metrics are calculated on the log-transformed target.

## Future Improvements

- Compare Linear Regression with nonlinear models such as Random Forest and Gradient Boosting.
- Use a chronological train/test split or time-series cross-validation.
- Evaluate predictions after converting them back to the original precipitation scale.
- Replace MAPE with metrics better suited to zero-heavy rainfall data, and consider evaluating rain occurrence separately from rainfall amount.
- Add other useful predictors, such as temperature, cloud cover, and seasonal or lagged weather variables.
- Explore hourly or sub-daily modeling to preserve more storm-related information.
- Investigate outliers, sensor quality flags, and missing-data patterns before interpolation.

## Repository Contents

```text
Predicting-Precipitation/
├── figures/
│   ├── raw vs transformed prec.png
│   ├── corr heatmap prec.png
│   └── true vs predicted values.png
├── .gitignore
├── Predicting_Precipitation.ipynb
├── README.md
└── requirements.txt
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/MaggieKinsella/Predicting-Precipitation.git
cd Predicting-Precipitation
```

### 2. Install dependencies

It is recommended to create and activate a virtual environment, then run:

```bash
pip install -r requirements.txt
```

### 3. Obtain the NEON data

Download the relevant DSNY site data products from the [NEON Data Portal](https://data.neonscience.org/data-products). Organize the extracted files into the folder structure expected by the notebook, or update the folder paths in the data-import cells to match your local setup.

### 4. Run the notebook

Open `Predicting_Precipitation.ipynb` in Jupyter Notebook, JupyterLab, or Google Colab. If using Google Colab, update the Google Drive folder paths and mount your Drive as shown in the notebook.

Run the cells in order from top to bottom.

## Tools and Libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Google Colab / Google Drive (for the notebook's current data-loading setup)

## Acknowledgments

This project uses environmental data made available by the National Ecological Observatory Network (NEON). Please consult NEON's data citation and acknowledgment guidance when citing the downloaded data in reports or other publications.

---

*This repository contains an academic data analysis project. The findings are specific to the selected site, variables, time period, preprocessing decisions, and model used.*
