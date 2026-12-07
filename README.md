# ☕ Coffee Shop Sales Analysis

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
