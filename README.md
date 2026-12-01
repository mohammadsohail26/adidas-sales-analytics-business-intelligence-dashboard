# Adidas Sales Analytics and Business Intelligence Dashboard

An Exploratory Data Analysis (EDA) project focused on analyzing Adidas sales data to identify sales trends, product performance, regional performance, and business insights using Python.

## Project Overview

This project analyzes Adidas sales data from 2020 to 2021 to understand business performance across different regions, product categories, retailers, and sales methods.

The objective is to explore the dataset, identify meaningful patterns, and present insights through data analysis and visualizations.

## Business Objectives

- Analyze overall sales and operating profit.
- Identify monthly sales and profit trends.
- Understand the performance of different product categories.
- Compare sales performance across regions and states.
- Evaluate retailer performance.
- Analyze different sales methods.

## Dataset Description

The dataset contains 9,648 records and 13 columns covering Adidas sales transactions from 2020 to 2021.

Key columns include:

- Retailer
- InvoiceDate
- Region
- State
- City
- Product
- PriceperUnit
- UnitsSold
- TotalSales
- OperatingProfit
- OperatingMargin
- SalesMethod

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Exploratory Data Analysis

The following analyses were performed:

- Data loading and inspection
- Data cleaning and duplicate checking
- Monthly and yearly sales analysis
- Monthly and yearly operating profit analysis
- Product category performance
- Regional and state-wise sales analysis
- Retailer performance analysis
- Sales method analysis
- Price distribution and relationship analysis
- Data visualization

## Visualizations

### Monthly Total Sales Over Years

![Monthly Total Sales](Images/Monthly_Total_Sales_Over_Years.png)

### Top Selling Product Category

![Top Selling Product Category](Images/Top_Selling_Product_Category.png)

### Total Sales by Region

![Total Sales by Region](Images/Total_Sales_by_Region.png)

### Sales by Region and State

![Sales by Region and State](Images/Treemap_Sales_by_Region_and_State.png)

## Key Business Insights

- Sales increased significantly from 2020 to 2021.
- Men's Street Footwear recorded the highest number of units sold.
- The West region generated the highest total sales.
- West Gear recorded the highest operating profit among retailers.
- Sales performance varied across months, regions, and product categories.

## Project Structure

```text
Adidas Sales Analytics and Business Intelligence Dashboard/
│
├── Data/
│   └── Adidas.xlsx
│
├── Images/
│   ├── Adidas_Logo.png
│   ├── Monthly_Total_Sales_Over_Years.png
│   ├── Top_Selling_Product_Category.png
│   ├── Total_Sales_by_Region.png
│   └── Treemap_Sales_by_Region_and_State.png
│
├── Notebooks/
│   └── Adidas Sales EDA.ipynb
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook inside the `Notebooks` folder.
4. Run the notebook cells to explore the analysis and visualizations.

## Conclusion

This project demonstrates the use of Python-based Exploratory Data Analysis to understand sales performance, identify business patterns, and communicate findings through visualizations.