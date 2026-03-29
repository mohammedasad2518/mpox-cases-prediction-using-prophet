# 🦠 Mpox Cases Prediction using Prophet

## 📌 Overview

This project focuses on analyzing and forecasting Mpox (Monkeypox) cases using time series techniques. By leveraging historical data, the model predicts future trends to provide insights into the spread of the disease.

The project includes data preprocessing, exploratory data analysis (EDA), visualization, and forecasting using the Prophet model.

---

## 🎯 Objectives

- Analyze global Mpox case trends
- Visualize the geographical distribution of cases
- Understand relationships between cases and deaths
- Forecast future cases for the next 30 days using time series modeling

---

## 🛠️ Technologies Used

- Python
- Pandas & NumPy
- Matplotlib & Plotly
- Prophet (Facebook Prophet)
- Scikit-learn

---

## 📊 Data Source

The dataset used in this project is sourced from publicly available Mpox data, containing information such as:

- Date
- Country/Location
- Total Cases
- Total Deaths

---

## 📈 Exploratory Data Analysis

The following analyses were performed:

- Top 10 countries with highest Mpox cases
- Global distribution using choropleth maps
- Daily cases and deaths trends
- Growth rate analysis
- Cases vs deaths relationship

These visualizations help in understanding patterns and trends in the dataset.

## 🤖 Model Building

The Prophet model is used for time series forecasting due to its effectiveness in handling trend and seasonality in data.

- Data is transformed into Prophet format ("ds", "y")
- Model is trained on historical Mpox case data
- Future predictions are generated for the next 30 days

---

## 🔮 Results & Insights

- The model successfully captures the overall trend of Mpox cases
- Forecasts provide an estimate of future case growth
- Visualization of confidence intervals helps in understanding prediction uncertainty

---

## 🚀 How to Run the Project

1. Clone the repository:

git clone https://github.com/mohammedasad2518/mpox-cases-prediction-using-prophet.git

2. Navigate to the project directory:

cd mpox-cases-prediction-using-prophet

3. Install required libraries:

pip install pandas numpy matplotlib plotly prophet scikit-learn

4. Run the Jupyter Notebook:

jupyter notebook

---

## 📌 Future Improvements

- Use advanced models like LSTM for comparison
- Build an interactive dashboard using Streamlit
- Automate data updates for real-time predictions
