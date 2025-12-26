# Retail Product Price Comparison Analysis

## Project Overview

This project focuses on comparing product prices across different retail stores using Python and Pandas.
The basic idea is simple: the same product can have different prices in different stores. By analyzing the
 data, we can see how much the prices vary and which store offers the cheaper option.
This work is part of my Minor-1 (Pandas) assignment.

## Objectives

Load and understand the dataset
Compare product prices across multiple stores
Identify which store is the cheapest for each product
Use bar charts to visualize the price differences
Calculate summary statistics for better insights

## Dataset Description

The dataset contains information about different products and their prices in multiple stores.
Column        Description
Product_ID    Unique identification number of each product
Product_Name  Name of the product
Category      Type of product (for example: electronics, appliances, etc.)
Store Prices  Price of the product in different stores

Example (simplified):

Laptop | Electronics | Store A – 50000 | Store B – 48000 | Store C – 51000

## Tools Used

Python
Pandas
Matplotlib
Jupyter Notebook / VS Code


Work Done by using following codes in python
1. Import libraries
import pandas as pd
import matplotlib.pyplot as plt

2. Load dataset
df = pd.read_csv("price_comparison.csv")

3. View dataset quickly
df.head()
df.info()

4. Summary statistics
df.describe()

5. Identify cheapest store
price_cols = ['Store_A_Price','Store_B_Price','Store_C_Price','Store_D_Price']
df['Cheapest_Store'] = df[price_cols].idxmin(axis=1)

6. Bar chart for comparison
df[price_cols].plot(kind='bar')
plt.title("Retail Product Price Comparison")
plt.xlabel("Products")
plt.ylabel("Price")
plt.show()


## Observations
Prices for the same product are not the same across all stores
Some stores consistently sell certain products at lower prices
Visual charts make the comparison easier to understand


## What I Learned
How to read and work with CSV files in Python
Basic data analysis using Pandas
Creating visual charts using Matplotlib
Understanding statistics like mean, minimum, maximum, etc.
Organizing and presenting results clearly

## Conclusion

This project shows that price comparison is useful before buying anything.
By analyzing data, it becomes easier to identify cheaper options and make better purchase decisions.
Overall, this project helped me understand how simple data analysis can be applied to real-life situations.