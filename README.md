# 📊 NYC Airbnb Price Prediction Using Big Data Analytics

This project applies big data analytics and machine learning techniques to predict Airbnb listing prices in New York City. Using PySpark for scalable data processing and regression models for prediction, the study explores how factors such as neighbourhood, room type, host activity, and availability influence listing prices across New York City.

## 🛠️ Tech Stack
- Python
- PySpark
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Tableau
- Google Colab

## 📌 Project Objectives
- Analyse NYC Airbnb dataset using PySpark for large-scale data processing
- Build machine learning regression models to predict listing prices
- Compare model performance using standard evaluation metrics
- Visualise pricing trends and insights using Tableau dashboards

## 📂 Dataset Description
Source: Kaggle – NYC Airbnb Open Data
https://www.kaggle.com/datasets/yousefmohamed20/ab-nyc-2019

Dataset Details:
- Rows: 48,895
- Columns: 16
- Type: Regression dataset
- Target Variable: Price
  - Key features include: Neighbourhood group and neighbourhood, Room type, Minimum nights, Number of reviews, Availability, Host-related attributes
 
## 🤖 Machine Learning Models Used

### 1️⃣ Linear Regression  
- Baseline regression model  
- Captures linear relationships between features and listing price  
- Used as a benchmark for model comparison  

### 2️⃣ Decision Tree Regression  
- Non-linear model that captures complex feature interactions  
- Splits data based on feature thresholds  
- Provides better performance than linear models but may overfit  

### 3️⃣ Random Forest Regression  
- Ensemble model combining multiple decision trees  
- Reduces overfitting and improves generalisation  
- Best-performing model in this project with lowest error (RMSE, MAE) and highest R² score

## 🧪 Model Evaluation
- RMSE (Root Mean Squared Error), MAE (Mean Absolute Error), R² Score

## 📈 Visualizations & Insights
The project includes:
- Model performance comparison across Linear Regression, Decision Tree, and Random Forest
- Evaluation metrics: RMSE, MAE, and R² Score for each model
- Random Forest identified as the best performing model based on evaluation metrics
- Tableau dashboards created to visualise geographic distribution, neighbourhood pricing patterns, room-type comparisons, and review-based insights across NYC

## ▶️ How to Run the Notebook
- Run on Google Colab (Recommended)
- Open the notebook: https://colab.research.google.com/github/farhanaazj/nyc-airbnb-bigdata/blob/main/Nyc_Airbnb_BigDataAnalysis.ipynb
- Click Runtime → Run All to execute all cells

## 🔮 Future Work
- Incorporate seasonal and time-based trends for better prediction  
- Apply advanced feature engineering techniques  
- Tune model parameters to improve prediction accuracy  
- Explore more advanced machine learning models  
- Integrate real-time Airbnb listing data for dynamic pricing analysis

## 👩‍💻 Author
Farhanaaz J

Big Data Analytics and Data Visualisation - Academic Project
