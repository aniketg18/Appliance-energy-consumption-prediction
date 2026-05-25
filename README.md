# Appliance Energy Consumption Prediction

## Project Overview

This project focuses on predicting household appliance energy consumption using machine learning models and analyzing energy usage patterns through an interactive Power BI dashboard.

The goal of the project is to help energy management companies understand household energy behavior and improve energy optimization strategies using environmental and time-based factors.

---

## Business Objective

The project aims to:

* Predict appliance energy consumption accurately
* Identify important factors affecting energy usage
* Analyze consumption trends and household behavior
* Support energy optimization and cost reduction

---

## Dataset Information

The dataset contains:

* Appliance energy consumption
* Temperature and humidity readings
* Weather-related features
* Time-based information such as hour, day, and weekday

---

## Technologies Used

### Python Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

### Business Intelligence

* Power BI
* Power Query
* DAX

---

## Machine Learning Workflow

### Data Preprocessing

* Data cleaning
* Feature engineering
* Scaling using StandardScaler
* Time feature extraction

### Regression Models Used

* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor

### Model Evaluation Metrics

* MAE
* MSE
* RMSE
* R² Score
* Cross Validation

### Hyperparameter Tuning

* RandomizedSearchCV applied on Random Forest Regressor

---

## Best Model Performance

### Random Forest Regressor

* Test R² Score: 0.54
* Cross Validation R² Score: 0.49
* Lowest prediction error among all models

---

## Power BI Dashboard

The interactive dashboard includes:

* KPI cards for energy overview
* Energy usage by hour
* Energy consumption trends over time
* Weekday energy analysis
* Temperature vs energy consumption analysis
* Interactive slicers and filters

---

## Dashboard Preview

![Dashboard Preview](dashboard_overview.png)

---

## Key Insights

* Energy consumption increases during peak household activity hours.
* Environmental conditions such as temperature influence appliance energy usage.
* Random Forest performed best among all regression models.
* Energy usage patterns vary across different hours and weekdays.

---

## Project Outcome

This project demonstrates how machine learning and business intelligence can be combined to analyze and predict household energy consumption for smarter energy management and energy-saving recommendations.

---
