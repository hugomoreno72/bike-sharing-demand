# 🚲 Bike Sharing Demand Prediction

This project addresses the **Bike Sharing Demand** Kaggle competition. The goal is to predict the total count of bikes rented in a bike-sharing program based on historical, weather, and time data.

## 📋 Project Description

This dataset presents a time-series regression problem. Since rental behavior varies drastically based on time of day, weather conditions, and working days, advanced feature engineering and predictive modeling techniques have been implemented to minimize the Root Mean Squared Logarithmic Error (RMSLE).

## 🛠️ Technologies Used

* **Language:** Python 3.x
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn, XGBoost
* **Deep Learning:** TensorFlow / Keras

## 🧠 Methodology and Approach

### 1. Temporal Cross-Validation (Custom Split)
Since the Kaggle Test set covers days 20 to the end of each month, a custom validation strategy was designed to prevent **data leakage** and simulate real-world forecasting conditions:
* **Train Set:** Days 1 to 15 of each month.
* **Validation Set:** Days 16 to 17 (used for hyperparameter tuning and Early Stopping).
* **Internal Test Set:** Days 18 to 19 (used for final metric evaluation).

### 2. Feature Engineering
* **Cyclical Encoding:** `hour` and `month` variables were transformed using Sine and Cosine functions to preserve temporal continuity (e.g., the model understands that 23:00 is close to
