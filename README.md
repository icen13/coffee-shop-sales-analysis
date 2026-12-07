# ☕ Coffee Shop Sales Analysis

- **Name:** 唐玉珍
- **Student ID:** 0153B046

## About Me
I am a student learning how Python can be used to explore and understand real-world sales data through analysis and visualization.

## My Question
How do product categories, transaction times, and store locations relate to coffee shop sales patterns?

## My Dataset
This project uses the Coffee Shop Sales Dataset.

- **Source:** Kaggle
- **Number of records:** 149,116 transactions
- **Number of columns:** 11
- **File format:** Excel (.xlsx)
- **Period:** January–June 2023

## Python Tools
- Python
- Pandas
- Matplotlib
- Google Colab

## Results

### Figure 1. Total Quantity Sold by Product Category

![Figure 1](images/figure1.png)

The chart shows that Coffee has the highest total quantity sold, followed by Tea. This suggests that coffee and tea are the main contributors to product sales.

### Figure 2. Number of Transactions by Hour

![Figure 2](images/figure2.png)

The hourly transaction chart shows that transaction activity is relatively high during the morning hours.


## Code I Can Explain

### 1. Importing Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
```

These libraries are used to analyze the dataset and create visualizations. Pandas helps organize and process data, while Matplotlib is used to create charts.

### 2. Calculating Total Sales by Product Category

```python
category_sales = df.groupby("product_category")["transaction_qty"].sum()
```

This code groups transactions by product category and calculates the total quantity sold for each category. It helps identify the most popular product categories.

### 3. Analyzing Transactions by Hour

```python
df["transaction_time"] = pd.to_datetime(df["transaction_time"].astype(str))
df["hour"] = df["transaction_time"].dt.hour

hourly_transactions = df.groupby("hour")["transaction_id"].count()
```

This code extracts the hour from each transaction time and counts the number of transactions for each hour. It helps identify the busiest hours of the coffee shop.


## How I Used GenAI

I used ChatGPT to help me understand Python code, organize the analysis, create visualizations, and improve the explanations in this project. I also checked the code and results to make sure I understood how they worked.

## What I Learned

Through this project, I learned how to:
- Read and analyze an Excel dataset using Python.
- Organize and process data using Pandas.
- Calculate total sales for different product categories.
- Analyze transaction patterns by hour.
- Create charts using Matplotlib.
- Present data analysis results using GitHub.

This project helped me understand how Python can be used to analyze real-world business data.

## Dataset File

The original dataset used in this project is available in the data folder.

[Download Coffee Shop Sales Dataset](data/Coffee%20Shop%20Sales.xlsx)

## Notebook

The complete Python analysis is available in the Jupyter Notebook below.

[Open Jupyter Notebook](notebook/0153B046.ipynb)

## My Colab Notebook

The notebook can also be accessed through Google Colab by opening the Jupyter Notebook file above.

## Project Demonstration Video

This project includes a demonstration video showing the GitHub repository, Python notebook, code explanation, and data visualizations.

**Video file:** `video/project_demo.mp4`

