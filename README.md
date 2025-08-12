# 🧠 KNN Regressor Model

This project demonstrates the use of the **K-Nearest Neighbors (KNN) Regressor** to predict a target variable based on both numerical and categorical features.  
It covers **data preprocessing, feature scaling, categorical encoding, model training, and performance evaluation**.

---

## 📌 Project Overview
The **KNN Algorithm** is a distance-based supervised learning technique used for both classification and regression problems.  
In this project, we:
- Load and preprocess a dataset
- Apply scaling and encoding
- Train a `KNeighborsRegressor` model
- Evaluate performance using common regression metrics

---

## 📂 Dataset
- **File type:** `.xls`
- **Source:** Local file (`DATA (1).xls`)
- Columns dropped during preprocessing:
  - `NAME`
  - `BEE_STARS`
  - `ORG_PRICE`
  - `DISCOUNT`
- Target variable: *(Specify your target column name here)*

---

## ⚙️ Preprocessing
1. **Handle Numerical Features**  
   - Standardized using `StandardScaler`.
2. **Handle Categorical Features**  
   - Encoded using `LabelEncoder`.
3. **Train-Test Split**  
   - Split into training and testing sets for model evaluation.

---

## 🤖 Model Training
```python
from sklearn.neighbors import KNeighborsRegressor

regressor = KNeighborsRegressor(n_neighbors=5)
regressor.fit(x_train, y_train)

📊 Evaluation Metrics
Mean Squared Error: 4470514.856382979
Mean Absolute Error 1215.349290780142
Root Mean Squared Error: 2114.3592070372006
R² Score: 0.9575049113572627

🚀 How to Run
1.Clone this repository or download the files.

2.Install required packages:
pip install pandas numpy matplotlib seaborn scikit-learn

3.Open the notebook:
jupyter notebook "KNN Regressor Model.ipynb"

4.Run all cells sequentially.

📌 Requirements
    Python 3.x

    Libraries:

    pandas

    numpy

    matplotlib

    seaborn

    scikit-learn

    jupyter
