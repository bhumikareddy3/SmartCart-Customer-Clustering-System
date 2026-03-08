# SmartCart Customer Clustering System

## Project Overview

SmartCart is a growing e-commerce platform serving customers across multiple countries. The company has collected extensive customer data including demographics, purchasing behavior, website activity, and customer responses.

Currently, SmartCart uses generic marketing strategies for all customers without understanding different customer behavior patterns. This leads to inefficient marketing, missed opportunities to retain high-value customers, and delayed identification of churn-prone users.

This project builds an **Intelligent Customer Segmentation System** using **Unsupervised Machine Learning** to identify hidden patterns in customer behavior. By clustering customers based on their purchasing habits, engagement levels, and loyalty indicators, SmartCart can design personalized marketing strategies and improve customer retention.

## Objective

The main objective of this project is to:

* Analyze customer behavior using historical data
* Segment customers into meaningful groups
* Identify high-value and low-engagement customers
* Support data-driven decision making for marketing strategies
* Improve customer retention through targeted campaigns

## Dataset Description

The dataset contains **2240 customer records** and **22 attributes** describing customer demographics, purchase behavior, and engagement on the SmartCart platform.

Each row represents a single customer.

### 1. Customer Demographics

| Feature        | Description                                    |
| -------------- | ---------------------------------------------- |
| ID             | Unique customer identifier                     |
| Year_Birth     | Year of birth of the customer                  |
| Education      | Highest education level achieved               |
| Marital_Status | Marital status of the customer                 |
| Income         | Yearly household income                        |
| Kidhome        | Number of small children in household          |
| Teenhome       | Number of teenagers in household               |
| Dt_Customer    | Date when the customer enrolled with SmartCart |

### 2. Purchase Behaviour (Amount Spent)

| Feature          | Description                    |
| ---------------- | ------------------------------ |
| MntWines         | Amount spent on wine products  |
| MntFruits        | Amount spent on fruits         |
| MntMeatProducts  | Amount spent on meat products  |
| MntFishProducts  | Amount spent on fish products  |
| MntSweetProducts | Amount spent on sweet products |
| MntGoldProds     | Amount spent on gold products  |

### 3. Purchase Behaviour (Frequency)

| Feature             | Description                        |
| ------------------- | ---------------------------------- |
| NumDealsPurchases   | Purchases made using discounts     |
| NumWebPurchases     | Purchases made through website     |
| NumCatalogPurchases | Purchases made through catalog     |
| NumStorePurchases   | Purchases made in physical stores  |
| NumWebVisitsMonth   | Number of website visits per month |

### 4. Customer Feedback

| Feature  | Description                                           |
| -------- | ----------------------------------------------------- |
| Recency  | Number of days since last purchase                    |
| Complain | Customer complained in last 2 years (1 = Yes, 0 = No) |

## Methodology

The system uses **clustering algorithms** to group customers with similar behaviors.

Steps involved:

1. Data Collection and Cleaning
2. Handling missing values
3. Feature engineering
4. Data normalization
5. Applying clustering algorithms
6. Cluster analysis and interpretation

## Machine Learning Techniques

Unsupervised machine learning techniques used:

* K-Means Clustering
* Hierarchical Clustering
* DBSCAN (optional)

## Tools and Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn
* Jupyter Notebook

## Expected Outcomes

The clustering model will help identify:

* High-value customers
* Frequent buyers
* Discount-dependent customers
* Low-engagement or churn-risk customers

These insights allow SmartCart to implement **personalized marketing campaigns** and **improve customer retention**.

## Future Improvements

* Real-time customer segmentation
* Integration with marketing automation systems
* Visualization dashboards using Power BI or Tableau
* Deployment as an API for business applications

## Author

Bhumika Reddy
AI / Machine Learning Project
