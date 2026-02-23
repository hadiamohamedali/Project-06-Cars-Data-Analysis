# Cars Dataset Analysis 🚗📊

A project analyzing a cars dataset with multiple features, including engine, performance, speed, and prices.  
This project demonstrates **data cleaning**, **exploration**, **visualization**, and extracting **insights** from car-related data.

**⚠️ Note:** Some results may not be fully accurate due to missing values or inconsistent data in the dataset.

## Dataset Overview 📂
- Source: `Cars_Datasets_2025.csv`
- Columns include:
  - `Company Names` 🏢
  - `Cars Names` 🚘
  - `Engines` ⚙️
  - `CC/Battery Capacity` 🔋
  - `HorsePower` 🐎
  - `Total Speed` 🏎️
  - `Performance(0 - 100 )KM/H` ⏱️
  - `Cars Prices` 💵
  - `Fuel Types` ⛽
  - `Seats` 💺
  - `Torque` 🌀

## Key Features ✨
- **Data Cleaning** 🧹: Removed duplicates, converted numeric columns, handled missing values (filled with 0 or cleaned text).
- **Exploratory Data Analysis (EDA)** 🔍:
  - Distribution of numeric columns 📊
  - Comparison of Cars Prices per Company 💰🏢
  - Scatter plots to visualize relationships 🔗:
    - HorsePower vs Performance (0-100 km/h) 🐎⏱️
    - CC/Battery Capacity vs Total Speed 🔋🏎️
  - Correlation matrix to detect strong relationships 🔗💡
- **Insights** 💡:
  - Top expensive cars and top powerful cars
  - Strong correlations between numeric features

## Technologies Used 💻
- Python 🐍
- Pandas 🗃️
- Matplotlib 📈
- Seaborn 🎨

## Usage 🛠️
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset
data = pd.read_csv("Cars_Datasets_2025.csv", encoding='latin1')

# Perform data cleaning, EDA, and visualization
