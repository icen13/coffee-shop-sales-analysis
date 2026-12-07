Coffee Shop Sales Analysis

About Me

I am a student learning how Python can be used to explore and understand real-world sales data. This project is part of my practice in data analysis and visualization.


My Question

How do product categories, transaction times, and store locations relate to coffee shop sales patterns?


My Dataset

This project uses the Coffee Shop Sales Dataset.



Source: Kaggle

Number of records: 149,116 transactions

Number of columns: 11

File format: Excel (.xlsx)


The dataset contains transaction information such as dates, times, store locations, product categories, product details, and sales quantities.


Python Tools


Python

pandas

matplotlib

Google Colab

GitHub


Results

Figure 1. Total Quantity Sold by Product Category

Total quantity sold by product category


The chart shows that Coffee has the highest total quantity sold, followed by Tea. The other product categories have lower sales quantities. This suggests that coffee and tea are the main contributors to product sales volume in this dataset.


Figure 2. Number of Transactions by Hour

Number of transactions by hour


The hourly transaction chart shows that transaction activity changes throughout the day. The number of transactions is higher during some earlier hours and then drops noticeably, remaining lower during later hours.


Code I Can Explain

1. Import pandas

import pandas as pd

This imports the pandas library and gives it the shorter name pd. Pandas helps read, organize, and analyze tabular data.


2. Read the Excel dataset

df = pd.read_excel("coffee_shop_sales.xlsx")

This reads the Excel file and stores the dataset in a pandas DataFrame named df.


3. Check the dataset size

print(df.shape)

This displays the number of rows and columns in the dataset. In this project, the dataset contains 149,116 rows and 11 columns.


4. Preview the first five rows

df.head()

This displays the first five rows so I can check the data and column names.


How I Used GenAI

I used ChatGPT as a learning assistant to help me understand Python code, troubleshoot errors, organize the project, and improve my explanations of the charts. I reviewed the code and outputs in Google Colab as part of my learning process.


What I Learned

Through this project, I practiced how to:



Read an Excel dataset using pandas.

Check the size and preview the contents of a dataset.

Explore sales patterns by product category and transaction hour.

Create and interpret data visualizations.

Organize a Python project using GitHub.

Explain the purpose of Python code and the results of an analysis.


Notebook

Open the Jupyter Notebook on GitHub


Open the notebook in Google Colab


Project Demonstration Video

A project demonstration video will be added here.


The video should show the GitHub repository, open and run the notebook, explain both figures, and describe at least one section of Python code.


Suggested filename: video/project_demo.mp4

