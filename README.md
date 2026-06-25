# 🏠 California House Price Prediction using XGBoost

## 📖 Project Overview

Accurately estimating house prices is a crucial task in the real estate industry. Property values depend on multiple factors such as income levels, housing age, population density, and geographical location.

This project demonstrates how Machine Learning can be used to predict housing prices by training an **XGBoost Regressor** on the California Housing Dataset provided by Scikit-Learn.

The objective is to build a regression model capable of learning relationships between housing characteristics and property values, then generating accurate price predictions for unseen data.

---

## 🎯 Objectives

* Perform exploratory data analysis (EDA) on housing data.
* Understand relationships between features through correlation analysis.
* Prepare data for machine learning.
* Train an XGBoost Regression model.
* Evaluate model performance using regression metrics.
* Visualize actual vs predicted house prices.

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* Jupyter Notebook

---

## 📂 Dataset

The project uses the California Housing Dataset available directly from Scikit-Learn.

### Features

| Feature    | Description                  |
| ---------- | ---------------------------- |
| MedInc     | Median income in block group |
| HouseAge   | Median house age             |
| AveRooms   | Average number of rooms      |
| AveBedrms  | Average number of bedrooms   |
| Population | Population of block group    |
| AveOccup   | Average occupancy            |
| Latitude   | Latitude coordinate          |
| Longitude  | Longitude coordinate         |

### Target Variable

**Price** → Median house value in California districts.

---

## 🔍 Exploratory Data Analysis

The project includes several data exploration steps:

### Data Inspection

* Dataset loading
* DataFrame creation
* Shape verification
* Missing value detection
* Statistical summary generation

### Correlation Analysis

A correlation heatmap is generated using Seaborn to identify relationships between features and the target variable.

This helps understand which variables have the strongest influence on housing prices.

---

## 🤖 Machine Learning Model

### Algorithm Used

**XGBoost Regressor**

XGBoost is a powerful gradient boosting algorithm known for:

* High prediction accuracy
* Fast training
* Handling complex relationships
* Robust performance on tabular datasets

---

## 📊 Data Preparation

The dataset is divided into:

* **80% Training Data**
* **20% Testing Data**

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)
```

---

## 🚀 Model Training

The XGBoost model is trained using the training dataset:

```python
from xgboost import XGBRegressor

model = XGBRegressor()
model.fit(X_train, y_train)
```

After training, predictions are generated on the test dataset.

```python
y_pred = model.predict(X_test)
```

---

## 📈 Model Evaluation

Two regression metrics are used:

### R² Score (Coefficient of Determination)

Measures how well the model explains the variance in house prices.

```python
from sklearn import metrics

metrics.r2_score(y_test, y_pred)
```

### Mean Absolute Error (MAE)

Measures the average prediction error.

```python
metrics.mean_absolute_error(y_test, y_pred)
```

---

## 📉 Visualization

The project includes a scatter plot comparing:

* Actual House Prices
* Predicted House Prices

A strong alignment between points indicates good model performance.

```python
plt.scatter(y_test, y_pred)
```

---

## 📁 Project Structure

```text
House-Price-Prediction/
│
├── MainFile.ipynb
├── README.md
└── .gitignore
```

---

## ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/house-price-prediction.git

cd house-price-prediction
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost jupyter
```

---

## ▶️ Run the Project

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
MainFile.ipynb
```

Run all cells sequentially.

---

## 📚 Machine Learning Workflow

1. Load California Housing Dataset
2. Create DataFrame
3. Explore and analyze data
4. Generate correlation heatmap
5. Split data into train and test sets
6. Train XGBoost Regressor
7. Predict house prices
8. Evaluate model performance
9. Visualize results

---

## 🔮 Future Improvements

* Hyperparameter tuning using GridSearchCV
* Feature engineering
* Model comparison with:

  * Linear Regression
  * Random Forest
  * Gradient Boosting
  * CatBoost
* Deployment using Flask or Streamlit
* Interactive prediction dashboard
* Real-world housing datasets integration

---

## 👨‍💻 Author

**Adem Fathalli**

Passionate about:

* Machine Learning
* Data Science
* Artificial Intelligence
* Full-Stack Development

---

## ⭐ Project Highlights

✅ End-to-End Machine Learning Pipeline
✅ Data Exploration & Visualization
✅ XGBoost Regression Model
✅ Regression Metrics Evaluation
✅ Actual vs Predicted Price Visualization
✅ Beginner-Friendly Machine Learning Project
