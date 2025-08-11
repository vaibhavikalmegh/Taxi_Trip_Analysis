# 🚖 Taxi Trip Dataset — Exploratory Data Analysis (EDA)

## 📌 Overview
This project analyzes taxi trip records to uncover insights into trip volumes, fare patterns, passenger behavior, and spatial demand hotspots.  
The analysis uses **data cleaning, feature engineering, and visualization** to produce actionable operational insights.

## 📊 Dataset Source
The dataset is publicly available on **Kaggle**: [NYC Yellow Taxi Trip Data 2017](https://www.kaggle.com/datasets/elemento/nyc-yellow-taxi-trip-data)  
Published by the **NYC Taxi & Limousine Commission**.

## 🎯 Objectives
- Understand trip demand patterns by time of day, day of week, and month.
- Analyze fare and distance relationships.
- Identify payment preferences.
- Detect anomalies (e.g., zero/negative fares).
- Map geographic hotspots for pickups and drop-offs.
- Build a simple predictive model for tip amounts.

## 📊 Key Analyses & Visualizations
- **Temporal Trends** — Hourly, daily, and monthly trip counts.
- **Vendor Performance** — Average distance, fare, and passenger count.
- **Payment & Ratecode Analysis** — Usage distribution.
- **Special Cases** — Zero/negative fare trips.
- **Correlation Heatmap** — Relationships between numeric variables.
- **Geospatial Heatmaps** — Pickup/drop-off demand areas.
- **Tip Prediction Model** — Random Forest regression.

## 🛠️ Tools & Libraries
- Python (pandas, numpy)
- Matplotlib, Seaborn
- Plotly Express
- scikit-learn (RandomForestRegressor)
- calendar

## 📌 Results Snapshot
- Peak demand in morning and evening rush hours.
- Majority of trips are under 20 minutes.
- Credit card is the most common payment method.
- Strong correlation between trip distance and fare.
- Dense pickup/drop-off clusters around airports and business hubs.
