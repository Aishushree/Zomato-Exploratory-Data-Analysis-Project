# Zomato Data Analysis – Exploratory Data Analysis (EDA) Project

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a Zomato restaurant dataset using Python. The analysis explores restaurant categories, customer votes, ratings, online ordering, table booking availability, and approximate dining costs.

The objective is to identify meaningful patterns and insights through data analysis and visualization.

## Objectives

- Understand the dataset structure and summary statistics.
- Clean and prepare data for analysis.
- Identify missing values and duplicate records.
- Analyze restaurant categories based on votes, ratings, and restaurant counts.
- Explore the relationship between ratings and customer votes.
- Evaluate online ordering and table booking availability.
- Compare approximate restaurant costs across categories.

## Tools & Technologies

- **Programming Language:** Python
- **Environment:** Jupyter Notebook
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn

## Dataset Overview

The project uses a Zomato restaurant dataset containing **148 records and 7 columns**.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering availability |
| Book_Table | Table booking availability |
| Rate | Restaurant rating |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two people |
| Listed_In(Type) | Restaurant category |

## Data Cleaning & Preparation

The following data preparation steps were performed:

1. Converted restaurant ratings from text format (e.g., `4.1/5`) into numeric values.
2. Standardized column names to lowercase.
3. Renamed the approximate cost column to `approx_cost`.
4. Checked for missing values across all columns.
5. Identified duplicate records.

**Data Quality Results:**
- Total records: 148
- Total columns: 7
- Missing values: 0
- Duplicate records: 0

## Exploratory Data Analysis

The analysis addresses the following 10 business questions:

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings

1. **Most Common Restaurant Category:** Dining accounts for 110 records (74.3%) of the dataset.
2. **Highest Customer Votes:** Dining restaurants received the highest total votes, with 20,363.
3. **Table Booking:** Only 8 restaurants (5.4%) offer table booking, while 140 (94.6%) do not.
4. **Most Voted Restaurant:** Empire Restaurant leads with 4,884 votes, followed by Meghana Foods with 4,401 votes.
5. **Rating & Votes Relationship:** Restaurant ratings and customer votes have a moderate positive correlation of approximately 0.49.
6. **Highest Average Rating:** The Other category has the highest average rating of approximately 3.91/5.
7. **Rating Distribution:** The overall average rating is 3.63, while the most frequently occurring rating is 3.8.
8. **Highest Average Cost:** Buffet restaurants have the highest average approximate cost for two people at 671.43.
9. **Online Ordering & Ratings:** Restaurants offering online ordering have a higher average rating (3.86) compared to those without online ordering (3.49).
10. **Online Ordering Gap:** Dining restaurants have the highest number of records without online ordering, with 77 records.

## Conclusion

The analysis highlights important patterns in restaurant categories, customer engagement, ratings, and service availability.

Dining is the dominant restaurant category and receives the highest total customer votes, while Buffet restaurants have the highest average cost for two. The Other category records the highest average rating. Table booking is relatively uncommon in the dataset, and online ordering availability is associated with higher average restaurant ratings.

These findings provide a useful overview of the 148 restaurant records analyzed and demonstrate how Python-based EDA can help identify patterns and derive insights from structured data.

---
# Author
Shreeraam Sivaraman
