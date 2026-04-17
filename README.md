# Eda-project
Web Scraping and Exploratory Data Analysis (EDA) of the Indian Online Fertilizer Market (Flipkart) to determine consumer preferences and market trends.


# 🌿 Fertilizers Market Analysis: Web Scraping and EDA

## Project Overview

This project focuses on **Exploratory Data Analysis (EDA)** of the highly competitive Indian online fertilizer market, specifically utilizing data scraped from **Flipkart**. The analysis was commissioned by **Agrivika company** to gain actionable insights into consumer preferences, market trends, and competitive positioning.

### 🎯 Business Problem

Agrivika needs to understand key market dynamics, customer behavior (ratings, price sensitivity), and competitive landscapes to inform their product strategy, marketing efforts, and inventory management for fertilizers sold online.

### 📝 Objectives

1.  **Analyze Top Brands:** Identify the top 10 fertilizer brands on Flipkart based on customer ratings and rate counts.
2.  **Compare Organic vs. Inorganic:** Determine customer preference and rating trends between organic and inorganic fertilizers.
3.  **Study Price Influence:** Investigate the relationship between pricing, customer ratings, and product quantity.
4.  **Provide Actionable Insights:** Offer strategies for product positioning and optimization based on consumer data.

---

## 🚀 Methodology and Analysis

The project follows a standard data science pipeline:

### 1. Web Scraping
* **Source:** Data was extracted from the **Flipkart** e-commerce platform.
* **Tools:** Python libraries **`requests`** and **`BeautifulSoup`** were used to send HTTP requests and parse the HTML structure, effectively extracting raw product data.

### 2. Data Cleaning
* Raw data was cleaned to handle inconsistencies, including:
    * Removing unwanted characters (brackets, quotes) from text columns.
    * Splitting and reformatting product and company names.
    * Standardizing data formats and addressing missing values.

### 3. Exploratory Data Analysis (EDA) & Visualization
The analysis focused on transforming the raw data into business insights, including:

* **Market Share by Formulation:** Visualizing the dominance of **Powder** formulation (over 44% share) compared to liquid and granules.
* **Price Dynamics:** Analyzing the price range differences between organic and non-organic fertilizers.
* **Correlation Analysis:** Investigating the relationships between key numeric variables, notably finding the strongest positive correlation between **Price** and **Quantity\_per\_kg** ($0.44$).
* **Rating vs. Price:** Visualizing how ratings are affected by price and whether organic or non-organic products show different trends.

---

## 📁 Repository Structure

The repository contains the following files:

| File Name | Type | Description |
| :--- | :--- | :--- |
| `EDA_Project_on_fertilizers.ipynb` | Jupyter Notebook | Contains the complete Python code for **web scraping**, data cleaning, and initial **Exploratory Data Analysis (EDA)**. |
| `Fertilizers_visualization.ipynb` | Jupyter Notebook | Contains the final visualization code using Matplotlib and Seaborn, generating charts for key insights. |
| `Fertlizers project.pptx` | Presentation | The complete project deck, including the business problem, methodology summary, and presentation of the final insights and conclusions. |

---

## 🛠 Technologies Used

* **Python**
* **Pandas** (Data Manipulation)
* **NumPy** (Numerical Operations)
* **BeautifulSoup** & **Requests** (Web Scraping)
* **Matplotlib** (Data Visualization)
* **Seaborn** (Statistical Data Visualization)

---

## ✅ Key Insights

* **Formulation Preference:** **Powder** formulation is the dominant product type in the online market.
* **Organic Trend:** Organic products show a moderate positive correlation with both **Price** ($0.17$) and **Rating** ($0.11$), indicating a growing consumer willingness to pay a slight premium for organic options.
* **Pricing Strategy:** There is a clear relationship between the price and the quantity offered, which is a key factor for consumers.
