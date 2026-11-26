# FMCG Supply Chain Optimization

### Machine Learning-Based Warehouse Product Weight Prediction

## 📌 Project Overview

This project focuses on analyzing FMCG supply chain data and predicting product shipment weight for warehouses using Machine Learning techniques.

The objective is to identify relationships between warehouse characteristics, operational conditions, storage issues, transportation factors, and product shipment weight to support better supply chain planning and warehouse optimization.

## 🎯 Objectives

- Analyze warehouse and supply chain operational data.
- Perform Exploratory Data Analysis (EDA) to identify patterns and relationships.
- Clean and preprocess data for Machine Learning.
- Apply and compare multiple regression algorithms.
- Evaluate model performance using appropriate metrics.
- Identify the best-performing model for product weight prediction.
- Generate insights that can support supply chain decision-making.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## 📊 Dataset

The project uses separate training and testing datasets containing warehouse and supply chain-related information.

Features include:

- Warehouse ID
- Warehouse manager ID
- Location type
- Warehouse capacity
- Zone
- Regional zone
- Refill requirements
- Transportation issues
- Competitor information
- Retail shop information
- Warehouse ownership
- Distance from hub
- Number of workers
- Warehouse establishment year
- Storage issues
- Temperature-related factors
- Government approval
- Warehouse breakdowns
- Government checks

**Target Variable:** `product_wg_ton`

## 🔍 Project Workflow

1. Data Loading
2. Data Inspection
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Correlation Analysis
6. Data Preprocessing
7. Feature Encoding
8. Feature Scaling
9. Train-Test Split
10. Model Training
11. Model Evaluation
12. Model Comparison
13. Business Insights

## 🤖 Machine Learning Models

The following regression algorithms were implemented and evaluated:

- Linear Regression
- Random Forest Regressor
- K-Nearest Neighbors (KNN) Regressor
- Support Vector Regression (SVR)
- Decision Tree Regressor
- XGBoost Regressor

## 📈 Model Evaluation

Models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

These metrics were used to compare prediction accuracy and identify the most suitable model.

## 🏆 Best Model

XGBoost Regressor achieved the best performance among the evaluated models in this project, based on the model evaluation results obtained during experimentation.

## 💡 Key Insights

- Storage-related issues showed a strong relationship with product weight.
- Warehouse establishment year showed a notable relationship with product weight.
- Warehouse breakdowns and transportation issues were analyzed for their influence on product weight.
- Warehouse capacity and location type showed differences in product weight patterns.
- Regional and zone-based variations were observed.
- Warehouse operational characteristics provided useful insights into product weight prediction.

## 📂 Repository Structure

```text
FMCG-Supply-Chain-Optimization/
│
├── FMCG_Supply_Chain_Analysis.ipynb
├── supply_train.csv
├── supply_test.csv
└── README.md
```

## ▶️ How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/Shahin1060/FMCG-Supply-Chain-Optimization.git
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
   ```

3. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `FMCG_Supply_Chain_Analysis.ipynb`.

5. Run the notebook cells to explore the analysis and model implementation.

## 👨‍💻 Author

**Mohammed Shahin P**

Aspiring Data Analyst | Machine Learning Enthusiast

GitHub: [Shahin1060](https://github.com/Shahin1060)

LinkedIn: [Mohammed Shahin P](https://www.linkedin.com/in/mohammad-shahin-p-a93b37254/)
