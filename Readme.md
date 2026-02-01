# 🏠 House Price Prediction using Linear Regression

## 📌 Project Overview
This project implements a **Linear Regression model** to predict house prices using a real-world housing dataset.
The task is part of an **AI & ML Internship – Task 6**, focusing on regression modeling, evaluation, and interpretation.

---

## 🛠 Tools & Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

---

## 📂 Dataset
- **File name:** `Housing.csv`
- The dataset contains numerical features related to house characteristics such as:
  - bedrooms, bathrooms
  - square footage
  - location-based features
  - construction year, renovation year, etc.
- **Target variable:** `price`

---

## ⚙️ Project Workflow (Step-by-Step)

### 1. Import Libraries
Loaded required Python libraries for data handling, modeling, and visualization.

### 2. Load Dataset
Read `Housing.csv` using Pandas and inspected the initial rows.

### 3. Data Inspection
- Used `.info()` to check data types and null values
- Used `.describe()` to understand statistical distribution

### 4. Data Cleaning
- Removed non-informative columns:
  - `id`
  - `date`
- Final dataset contains only meaningful numerical features.

### 5. Feature & Target Separation
- **X:** All independent features
- **y:** House price (continuous variable)

### 6. Train-Test Split
- Split data into:
  - 80% training data
  - 20% testing data
- Used `random_state=42` for reproducibility.

### 7. Model Training
- Trained a **Linear Regression** model using training data.

### 8. Prediction
- Predicted house prices on the test dataset.
- Created a comparison table of **Actual vs Predicted prices**.

### 9. Model Evaluation
Evaluated the model using:
- **MAE (Mean Absolute Error)**
- **RMSE (Root Mean Squared Error)**

### 10. Visualization
- Plotted **Actual vs Predicted Prices** using a scatter plot to visually assess performance.

### 11. Coefficient Interpretation
- Analyzed model coefficients to understand which features impact house prices the most.

---

## 📊 Results
- Successfully built a regression model for house price prediction.
- Model performance evaluated using MAE and RMSE.
- Visualization confirms reasonable prediction accuracy.
- Feature coefficients provide insights into price-driving factors.

---

## 📁 Deliverables
- Jupyter Notebook (`.ipynb`)
- MAE & RMSE evaluation output
- Actual vs Predicted scatter plot
- Model coefficient analysis
- This `README.md`

---

## 🎯 Learning Outcomes
- Understanding Linear Regression for continuous prediction
- Practical experience with real-world datasets
- Model evaluation using error metrics
- Interpreting regression coefficients

---

