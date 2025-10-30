# California Housing Price Prediction

A machine learning regression model to predict median house prices in California using the sklearn California Housing dataset. This project implements and compares multiple regression algorithms to identify the best model for accurate price predictions.

## 📊 Project Overview

This project analyzes California housing data to build predictive models for house prices based on various features such as location, housing characteristics, and demographic information. The goal is to help real estate professionals, buyers, and investors make data-driven decisions.

## 🎯 Objectives

- Perform exploratory data analysis on California housing data
- Engineer relevant features for price prediction
- Build and compare multiple regression models
- Identify the best-performing model
- Provide accurate house price predictions
- Deliver actionable insights for real estate stakeholders

## 📁 Dataset

**Source**: Sklearn California Housing Dataset

The dataset contains information about California housing prices from the 1990 census, including:

- **20,640 samples** (housing districts)
- **8 numerical features**
- **Target variable**: Median house value (in hundreds of thousands of dollars)

### Features

| Feature | Description |
|---------|-------------|
| **MedInc** | Median income in block group |
| **HouseAge** | Median house age in block group |
| **AveRooms** | Average number of rooms per household |
| **AveBedrms** | Average number of bedrooms per household |
| **Population** | Block group population |
| **AveOccup** | Average number of household members |
| **Latitude** | Block group latitude |
| **Longitude** | Block group longitude |

**Target**: Median house value for California districts (in $100,000s)

## 🛠️ Technologies Used

- **Python 3.x**
- **Libraries**:
  - `pandas` - Data manipulation and analysis
  - `numpy` - Numerical computing
  - `matplotlib` - Data visualization
  - `seaborn` - Statistical visualizations
  - `scikit-learn` - Machine learning models and tools

## 🔍 Analysis Pipeline

### 1. Data Loading & Exploration
- Load the California Housing dataset
- Examine data structure and statistics
- Check for missing values and data quality
- Understand feature distributions

### 2. Exploratory Data Analysis (EDA)
- Statistical summaries of all features
- Distribution analysis of house prices
- Correlation analysis between features
- Visualization of geographic patterns
- Identification of outliers and anomalies

### 3. Feature Engineering
- Create derived features if needed
- Handle outliers appropriately
- Scale features for model performance
- Split data into training and testing sets

### 4. Model Building & Evaluation

Multiple regression models are trained and compared:

- **Linear Regression**: Baseline model
- **Ridge Regression**: Linear regression with L2 regularization
- **Lasso Regression**: Linear regression with L1 regularization
- **Random Forest Regressor**: Ensemble learning method
- **Gradient Boosting Regressor**: Advanced boosting algorithm

### 5. Model Comparison & Selection
- Evaluate models using multiple metrics:
  - R² Score (Coefficient of Determination)
  - Mean Absolute Error (MAE)
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
- Select the best-performing model
- Analyze feature importance

## 📈 Key Results

### Model Performance

The models are evaluated and compared based on:
- **R² Score**: How well the model explains variance in house prices
- **RMSE**: Average prediction error in dollars
- **MAE**: Average absolute deviation from actual prices

### Feature Importance

Key factors influencing California house prices:
1. **Median Income**: Strongest predictor of house prices
2. **Location (Latitude/Longitude)**: Geographic position matters significantly
3. **House Age**: Age of the property impacts value
4. **Average Rooms**: Number of rooms correlates with price

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Making Predictions

```python
# Example: Predict house price for a new property
import numpy as np
from sklearn.datasets import fetch_california_housing

# Load the model (after training)
# model = best_model

# Example input: [MedInc, HouseAge, AveRooms, AveBedrms, 
#                 Population, AveOccup, Latitude, Longitude]
sample = np.array([[8.3252, 41., 6.98, 1.02, 322., 2.56, 37.88, -122.23]])

# Make prediction
prediction = model.predict(sample)
print(f"Predicted House Price: ${prediction[0] * 100000:,.2f}")
```

## 📊 Visualizations

The notebook includes various visualizations:

- Distribution plots of house prices
- Correlation heatmaps
- Geographic scatter plots (latitude vs longitude colored by price)
- Feature importance charts
- Residual plots for model diagnostics
- Actual vs Predicted price comparisons

## 💡 Business Applications

This model can be used for:

1. **Real Estate Valuation**: Estimate property values based on characteristics
2. **Investment Analysis**: Identify undervalued or overvalued properties
3. **Market Research**: Understand price drivers in California housing market
4. **Price Forecasting**: Predict future property values
5. **Location Strategy**: Help buyers find optimal locations within budget

## 🔍 Key Insights

- **Income is King**: Median income is the strongest predictor of house prices
- **Location Matters**: Geographic coordinates (especially proximity to coast) significantly impact prices
- **Coastal Premium**: Properties near the coast command higher prices
- **Age Effect**: Newer properties don't always mean higher prices in California
- **Room Size**: Average rooms per household positively correlates with price

## 📝 Project Structure

```
california-housing-prediction/
│
├── Californiahousing.ipynb     # Main analysis notebook
├── README.md                    # Project documentation
├── requirements.txt             # Python dependencies
└── models/                      # Saved models (optional)
    └── best_model.pkl
```

## 🔮 Future Enhancements

- [ ] Add time-series analysis for price trends
- [ ] Incorporate external data (schools, crime rates, amenities)
- [ ] Implement deep learning models (Neural Networks)
- [ ] Create an interactive web application for predictions
- [ ] Add hyperparameter tuning with GridSearchCV/RandomizedSearchCV
- [ ] Deploy model as a REST API
- [ ] Build a dashboard with real-time predictions

## 📊 Model Limitations

- Based on 1990 census data - may not reflect current market conditions
- Limited to California - not generalizable to other states
- Doesn't account for housing market cycles or economic factors
- Missing important features like property condition, school quality, crime rates
- Requires retraining for current market predictions

