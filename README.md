# Zomato_Restaurant_Insights
This Zomato data analysis project uses Python, Pandas, Matplotlib, and Seaborn to explore restaurant ratings, cuisines, and country-wise trends. It provides visual insights into customer preferences, missing data, and overall restaurant performance.

# 🍽️ Zomato Data Analysis Project

## 📌 Overview
This project performs a detailed **data analysis on the Zomato Restaurant Dataset** to extract insights about restaurants, ratings, cuisines, and geographical distributions.  
It focuses on **data cleaning, exploration, and visualization** using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn.

---

## 🎯 Objectives
- Explore restaurant data across multiple countries  
- Identify trends in **ratings**, **cuisines**, and **locations**  
- Handle missing data efficiently  
- Merge multiple datasets (Zomato + Country Codes)  
- Visualize data to uncover meaningful business insights  

---

## ⚙️ Technologies Used
- **Python 3**
- **Pandas** → Data manipulation and preprocessing  
- **NumPy** → Numerical operations  
- **Matplotlib** → Plotting and visualizations  
- **Seaborn** → Advanced visualizations and statistical graphics  
- **Jupyter Notebook / Google Colab**

---

## 📂 Dataset Description
1. **Zomato.csv**  
   Contains restaurant details like name, location, cuisines, average cost, currency, and rating information.

2. **Country-Code.xlsx**  
   Contains country codes mapped to country names.  
   This file is merged with the main dataset for global insights.

---

## 📊 Key Analysis Steps
1. **Data Loading and Inspection**  
   - Read CSV and Excel files  
   - Check data types, missing values, and duplicates  

2. **Data Cleaning**  
   - Handled null values  
   - Merged datasets on `Country Code`

3. **Exploratory Data Analysis (EDA)**  
   - Country-wise restaurant counts  
   - Distribution of aggregate ratings  
   - Visualization of missing data using heatmaps  
   - Pie and bar charts for rating colors and counts  

---

## 📈 Key Insights
- **India** and **USA** have the highest number of restaurant listings on Zomato  
- Most ratings fall between **2.5 and 4.0**, indicating moderate customer satisfaction  
- The dataset contains noticeable missing values in some fields  
- **Rating colors** help visually categorize restaurant performance  

---

## 🧩 Project Structure
├── 01_Data_Cleaning_and_Preprocessing.ipynb
├── 02_Data_Analysis_and_Visualization.ipynb
├── Zomato.csv
├── Country-Code.xlsx
└── README.md


---
