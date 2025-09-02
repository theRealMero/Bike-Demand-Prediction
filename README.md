# Seoul Bike Rental Demand Prediction

This project analyzes Seoul Bike rental data to predict the number of rented bikes using machine learning regression models. It involves extensive exploratory data analysis (EDA), data cleaning (including outlier removal), feature engineering, and hyperparameter tuning of models like Random Forest and Support Vector Regression (SVR).

## Dataset

The dataset contains hourly bike rental counts in Seoul, along with weather conditions, seasonal information, and holiday flags.

**Features include:**

- Hour, Temperature, Humidity, Wind Speed, Visibility, Dew Point Temperature
- Solar Radiation, Rainfall, Snowfall
- Seasons (One-hot encoded)
- Holiday, Functional Day flags

## Key Steps

1. **Data Loading & Cleaning:**
   - Removed the `Date` column.
   - Encoded categorical variables.
   - Checked for missing values and handled outliers using IQR method.

2. **Exploratory Data Analysis (EDA):**
   - Summary statistics for numeric and categorical features.
   - Correlation analysis with heatmaps to identify important predictors.
   - Distribution visualizations: boxplots, scatterplots, KDE plots for features.

3. **Feature Engineering:**
   - One-hot encoding for seasonal categories.
   - Conversion of boolean flags to integers.

4. **Modeling & Hyperparameter Tuning:**
   - Splitting dataset into training and testing sets (80/20 split).
   - Scaling features where appropriate.
   - Randomized Search CV for tuning:
     - Support Vector Regression (SVR) with RBF kernel.
     - Random Forest Regressor with various parameters.
   - Separate tuning on cleaned data (after outlier removal).

5. **Evaluation:**
   - Model performance measured by Mean Squared Error (MSE) and R² score.
   - Comparative analysis of models before and after outlier removal.