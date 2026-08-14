# Project Report: Household Energy Usage Forecast

## 1. Introduction and Approach
The objective of this project was to develop a machine learning model capable of predicting household energy consumption based on historical data. Accurate energy forecasting is critical for energy management, allowing consumers to reduce bills and energy providers to optimize load management and pricing strategies.

**Approach**:
1. **Data Sourcing**: The dataset (Individual Household Electric Power Consumption) was fetched programmatically via the `ucimlrepo` library to ensure reproducibility and seamless data integration.
2. **Data Preprocessing**: We cleaned the data by dropping corrupted rows and merged the `Date` and `Time` features into a robust `Datetime` index.
3. **Exploratory Data Analysis (EDA)**: We visualized the distribution and temporal trends of energy usage.
4. **Feature Engineering**: We resampled the minute-by-minute data to an hourly frequency to reduce noise. We then generated time-based features (Hour, Day of Week, Month, Weekend Indicator) and lag features (usage 1 hour and 24 hours prior) to provide context for the forecasting models.
5. **Modeling**: We split the data chronologically (80% train, 20% test) and trained two models: a Baseline Linear Regression model and an advanced Random Forest Regressor.

## 2. Data Analysis
Our Exploratory Data Analysis revealed several key characteristics of household energy usage:
- **Distribution**: The distribution of `Global_active_power` is heavily right-skewed. Most of the time, the household operates at a low baseline energy consumption (standby power), with occasional large spikes corresponding to active appliance usage.
- **Temporal Trends**: When resampling the data to daily and monthly averages, clear seasonal trends emerge. For instance, energy consumption tends to be higher during winter months (due to heating requirements) and shows distinct daily peaks corresponding to morning and evening household activities.

## 3. Model Selection and Evaluation
We approached this forecasting problem as a regression task. Because time-series data relies heavily on past context, our features included lag variables and time-of-day indicators. 

We trained two models:
1. **Linear Regression (Baseline)**: Selected for its simplicity, speed, and interpretability. It assumes a linear relationship between past usage and future usage.
2. **Random Forest Regressor (Advanced)**: Selected for its ability to capture complex, non-linear patterns (e.g., the interaction between the time of day and the day of the week).

**Evaluation Metrics**:
The models were evaluated on a chronologically separated test set (the final 20% of the timeline) using the following metrics:
- **RMSE (Root Mean Squared Error)**: Penalizes large forecasting errors.
- **MAE (Mean Absolute Error)**: Provides the average magnitude of errors in kilowatts.
- **R-Squared ($R^2$)**: Indicates the proportion of variance in the target variable explained by the model. 

*The exact performance metrics are dynamically generated within the Jupyter Notebook, but the Random Forest consistently outperforms the Linear Regression baseline by capturing non-linear appliance usage spikes.*

## 4. Insights and Recommendations
Through our Feature Importance analysis (derived from the Random Forest model), we identified the most influential factors in predicting energy consumption:
1. **Lagged Consumption (Past 1 Hour)**: The most recent energy usage is the strongest predictor of current usage. If a heater or appliance was on an hour ago, it is highly likely to still be on.
2. **Hour of the Day**: Energy consumption is highly dependent on the time of day, aligning with typical human schedules (waking up, returning from work, etc.).
3. **Lagged Consumption (Past 24 Hours)**: Energy usage exhibits strong daily seasonality. The usage exactly 24 hours ago is a powerful indicator of current usage.

**Recommendations for Stakeholders**:
- **For Households**: Consumers should focus on shifting heavy appliance usage away from peak hours (typically early evening) to off-peak hours to reduce strain on the grid and potentially lower their electricity bills.
- **For Energy Providers**: Providers can use this model to anticipate demand surges accurately. This enables dynamic pricing models and ensures grid stability during predicted peak consumption periods.
