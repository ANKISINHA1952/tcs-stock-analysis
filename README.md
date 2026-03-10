# TCS Stock Market Analysis and Prediction

## Project Overview

This project performs a comprehensive analysis of **Tata Consultancy Services (TCS) stock data** using **Python, SQL, and Machine Learning**. The objective is to explore historical stock trends, analyze market behavior, and build predictive models to estimate the stock's closing price.

The project demonstrates the application of **data preprocessing, exploratory data analysis (EDA), feature engineering, machine learning models, and SQL-based data analysis** within a complete data science workflow.

---

## Dataset

The dataset contains historical stock information for **TCS**, including:

- Date
- Open Price
- High Price
- Low Price
- Close Price
- Volume
- Dividends
- Stock Splits

These variables provide insights into stock market activity over time.

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- SQLite  
- Pickle  

---

## Project Structure

tcs-stock-analysis/

├── data/  
│   ├── raw/  
│   │   └── TCS_stock_history.csv  
│   └── processed/  

├── notebooks/  
│   └── tcs_analysis.ipynb  

├── sql/  
│   └── analysis.sql  

├── tcs_stock.db  
├── TCS_Stock_Predictor.pkl  
├── requirements.txt  
└── README.md  

---

## Project Workflow

### 1. Data Preprocessing

- Loaded historical stock dataset  
- Converted date columns to datetime format  
- Handled missing values  
- Created new time-based features  

Example features created:

- Year  
- Month  
- Day of Week  
- Previous Closing Price  
- Moving Average  

---

### 2. Exploratory Data Analysis (EDA)

The following analyses were performed:

- Stock closing price trend over time  
- Volume, dividends, and stock splits analysis  
- Relationship between stock price and trading volume  
- Moving average trend analysis  

Visualizations were created using **Matplotlib and Seaborn**.

---

### 3. Moving Average Analysis

Moving averages were used to smooth stock price fluctuations and identify trends.

- 30-Day Moving Average  
- Short-term vs Long-term trend comparison  

---

### 4. Daily Price Change Analysis

Daily percentage change was calculated to analyze **stock volatility**.

This helps understand how much the stock price changes from one trading day to the next.

---

### 5. Feature Engineering

New features were created to improve model performance:

- Previous Close Price  
- Moving Average Close  
- Day of Week  
- Month  

These features help the machine learning model capture additional patterns in the data.

---

### 6. Machine Learning Model

A **Linear Regression model** was trained to predict the stock's closing price.

Features used for prediction include:

- Open Price  
- High Price  
- Low Price  
- Volume  
- Previous Closing Price  
- Day of Week  
- Month  

The dataset was split into **training and testing sets (80/20)** to evaluate model performance.

---

### 7. Model Evaluation

Model performance was evaluated using:

- Mean Squared Error (MSE)  
- R² Score  

The model achieved a **high R² score**, indicating strong predictive performance.

A visualization comparing **actual vs predicted stock prices** was also created.

---

### 8. SQL Data Analysis

SQLite was used to store and analyze the dataset.

Key SQL analyses performed:

- Retrieve sample records from the database  
- Yearly average stock price  
- Monthly average stock price  
- Highest trading volume days  

This demonstrates how **database querying can be integrated with data science workflows**.

---

### 9. Model Saving

The trained machine learning model was saved using **Pickle** for future use.

TCS_Stock_Predictor.pkl

This allows the model to be loaded later without retraining.

---

## Key Insights

- TCS stock shows strong long-term growth trends.  
- Moving averages help identify long-term market patterns.  
- Trading volume spikes often correspond with market events.  
- Machine learning models can effectively estimate stock closing prices using historical data.

---

## Future Improvements

Several improvements can enhance this project:

- Implement advanced models such as **Random Forest or XGBoost**  
- Apply **hyperparameter tuning** for better model optimization  
- Explore **time-series forecasting models (ARIMA, LSTM)**  
- Incorporate additional financial indicators or market sentiment data  

These improvements could further enhance predictive accuracy and provide deeper insights into stock market behavior.

---

## Conclusion

This project demonstrates how **data science techniques can be applied to financial market analysis**. By combining **data analysis, machine learning, visualization, and SQL queries**, we gain valuable insights into stock price trends and predictive modeling.

The workflow presented in this project reflects a typical **end-to-end data science pipeline**, from raw data processing to predictive modeling and database analysis.

---

## Author

Ankit 
Data Science Project