# Commodity Price Forecasting using Coal Market Data

## Project Overview

Commodity price fluctuations play a crucial role in industries such as energy production, manufacturing, and global trade. Accurate forecasting of commodity prices can help businesses make better procurement decisions, optimize supply chains, and manage financial risks.

This project focuses on analyzing historical coal market data and building forecasting models to predict future coal price trends. By using data analysis and time series forecasting techniques, the project aims to understand price fluctuations and generate meaningful insights for decision-making.

The project includes data preprocessing, exploratory data analysis (EDA), visualization of price trends, and the development of predictive models for forecasting coal commodity prices.

---

## Objectives of the Project

The main objectives of this project are:

* To analyze historical coal commodity price data.
* To identify patterns and trends in coal market prices.
* To perform exploratory data analysis using Python.
* To visualize coal price movements over time.
* To develop a time series forecasting model for predicting future coal prices.
* To support data-driven decision-making in commodity markets.

---

## Dataset Description

The dataset used in this project contains historical coal price data from different coal market indexes. The data includes multiple price indicators representing different coal grades and market benchmarks.

### Dataset Columns

* **Date** – Represents the date of the recorded coal price.
* **Coal_RB_4800_FOB_London_Close_USD** – Coal price for RB 4800 index.
* **Coal_RB_5500_FOB_London_Close_USD** – Coal price for RB 5500 index.
* **Coal_RB_5700_FOB_London_Close_USD** – Coal price for RB 5700 index.
* **Coal_RB_6000_FOB_CurrentWeek_Avg_USD** – Average coal price for RB 6000 index.
* **Coal_India_5500_CFR_London_Close_USD** – Coal price index for Indian coal market.

This dataset contains historical commodity price records that help analyze market fluctuations and price volatility.

---

## Technologies and Tools Used

The following technologies and tools were used to implement the project:

* **Python** – Primary programming language used for data analysis.
* **Pandas** – Used for data manipulation and preprocessing.
* **NumPy** – Used for numerical operations.
* **Matplotlib** – Used for visualizing price trends.
* **Seaborn** – Used for advanced statistical visualizations.
* **Time Series Forecasting Models** – Used to predict future commodity prices.
* **SQL** – Used for database operations and data querying.
* **Streamlit** – Used to build an interactive web application for the forecasting model.

---

## Project Workflow

The project follows a structured data science workflow:

### 1. Data Collection

Historical coal market price data was collected and stored in CSV format for analysis.

### 2. Data Preprocessing

The dataset was cleaned and prepared for analysis. This step included:

* Handling missing values
* Converting date columns into datetime format
* Structuring the dataset for time series analysis

### 3. Exploratory Data Analysis (EDA)

Exploratory data analysis was performed to understand patterns in the dataset. Key analyses included:

* Coal price trend analysis
* Distribution of coal prices
* Correlation analysis between different coal indexes
* Detection of price volatility

### 4. Data Visualization

Several visualizations were created to better understand coal market trends, including:

* Line plots showing coal price movement over time
* Distribution plots showing price spread
* Heatmaps for correlation analysis
* Boxplots for price variation

### 5. Time Series Forecasting

A time series forecasting model was developed to predict future coal prices based on historical data. The model helps analyze market fluctuations and provides insights into potential price trends.

### 6. Model Deployment

The forecasting model was deployed using **Streamlit**, allowing users to interact with the model and visualize predictions through a simple web interface.

---

## Key Insights from the Analysis

The analysis of coal commodity data revealed several insights:

* Coal prices show significant fluctuations based on market demand and supply conditions.
* Different coal indexes demonstrate correlated price movements.
* Time series forecasting models can capture historical patterns and generate future price predictions.
* Visualization of price trends helps identify long-term market behavior.

---

## Project Structure

The repository is organized as follows:

```
Commodity-Price-Forecasting-using-Coal-Market-Data
│
├── Project_185(coal_forecasting).csv
├── coal_EDA.ipynb
├── streamlitApp.py
├── model_pickle_file.pkl
├── SQL_query.sql
├── presentation.pptx
└── README.md
```

---

## Future Improvements

Some potential improvements for this project include:

* Incorporating additional commodity datasets such as iron ore or crude oil prices.
* Applying advanced forecasting models such as LSTM neural networks.
* Enhancing the Streamlit application with interactive dashboards.
* Integrating real-time commodity market data.

---

## Conclusion

This project demonstrates how data science techniques can be applied to analyze and forecast commodity market prices. By leveraging historical coal price data, the project provides insights into market behavior and helps predict future price movements using time series forecasting models.

Such predictive analytics can assist businesses and analysts in making more informed decisions in commodity trading and procurement planning.

---


