 Online Retail Sales Analysis

Project Description

This project analyzes the UCI Online Retail dataset using Python. The dataset contains customer transactions, product details, quantities, prices, and purchase dates. The objective is to clean and preprocess the data, perform exploratory data analysis (EDA), create new features, visualize sales patterns, and generate meaningful business insights using NumPy, Pandas, Matplotlib, and Seaborn.

---

 Objectives

- Clean and preprocess the dataset
- Perform Exploratory Data Analysis (EDA)
- Create new features for analysis
- Perform statistical analysis
- Visualize data using Matplotlib and Seaborn
- Generate business insights

---

 Project Structure

```
Online_Retail_Analysis/
│
├── data/
│   ├── Online Retail.xlsx
│   └── Online_Retail_Cleaned.csv
│
├── notebooks/
│   └── online_retail_dataset.ipynb
│
├── plots/
│   ├── line_chart.png
│   ├── bar_chart.png
│   ├── histogram.png
│   ├── boxplot.png
│   ├── countplot.png
│   ├── violinplot.png
│   ├── heatmap.png
│   └── pairplot.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

Steps Performed

1. Imported the Online Retail dataset.
2. Explored the dataset structure using head(), tail(), shape, columns, and info().
3. Converted the InvoiceDate column to datetime format.
4. Removed missing CustomerID values.
5. Removed duplicate records.
6. Removed invalid Quantity and UnitPrice values.
7. Created new features:
   - TotalPrice
   - Year
   - Month
   - Day
   - Hour
   - Customer Segment
   - Order Size
   - Day Type
8. Performed Exploratory Data Analysis (EDA).
9. Aggregated data using groupby().
10. Performed statistical analysis.
11. Created 8 visualizations using Matplotlib and Seaborn.
12. Generated business insights.

---

 Tools Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code
- Git
- GitHub

---

 Visualizations

- Line Chart
- Bar Chart
- Histogram
- Box Plot
- Count Plot
- Violin Plot
- Heatmap
- Pair Plot

---

 Key Insights

- Identified the top-performing country based on total sales.
- Determined the best sales month.
- Identified the peak sales hour.
- Analyzed customer purchasing behavior.
- Identified high-value customers.
- Identified the top-selling products.
- Performed statistical analysis of Quantity, UnitPrice, and TotalPrice.

---

 Dataset

UCI Machine Learning Repository – Online Retail Dataset

---
Author

Elaiyarasi E
