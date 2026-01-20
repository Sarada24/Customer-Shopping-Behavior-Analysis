# 🛍️ Customer-Shopping-Behavior-Analysis

## 📌 Project Overview
- This project analyzes customer shopping behavior using transactional data from 3,900 purchases across multiple product categories.
- The objective is to uncover actionable insights related to customer demographics, spending patterns, product performance, discounts, and subscription behavior to support data-driven business decisions.

## 🛠️ Tools & Technologies
- Python (Pandas, NumPy) – Data cleaning & preprocessing
- MySQL – Business analysis using SQL queries
- Power BI – Interactive data visualization
- GitHub – Version control and project sharing

## 🧹 Data Cleaning & Preparation (Python)
The dataset was cleaned and prepared using Python (Pandas) with the following steps:
- Imported and explored data using df.info() and df.describe()
- Handled missing values by imputing median review ratings per product category
- Standardized column names using snake_case
- Removed redundant columns (promo_code_used) after validation
- Created new features:
          - age_group (binned customer ages)
          - purchase_frequency_days
          - Verified data consistency and quality
  
📌 The cleaned dataset was then loaded into MySQL for structured SQL analysis.

## 🗄️ Data Analysis Using SQL (MySQL)
- Revenue comparison by Gender
- Identification of high-spending customers using discounts
- Top 5 products based on average review rating
- Purchase amount comparison by Shipping Type
- Spending behavior of Subscribers vs Non-Subscribers
- Products with the highest dependency on discounts
- Customer Segmentation: New, Returning, Loyal
- Top 3 products per category
- Relationship between repeat purchases and subscriptions
- Revenue contribution by Age Group

## 📊 Power BI Dashboard
An interactive Power BI dashboard was created to visualize insights such as:
- Revenue distribution by demographics
- Product performance and ratings
- Subscription vs non-subscription trends
- Discount and shipping behavior
The dashboard enables easy stakeholder interpretation and decision-making.

## 📷 Dashboard Preview

![Customer Shopping Behavior Analysis](DashBoard.png)

## 💡 Key Business Insights
- Subscribers show higher average spending and loyalty
- Discount usage does not always reduce revenue
- Express shipping users tend to spend more
- Certain age groups contribute significantly to total revenue
- High-rated products drive consistent sales

## 📈 Business Recommendations
- Strengthen subscription programs with exclusive benefits
- Introduce loyalty rewards for repeat customers
- Optimize discount strategies to protect margins
- Highlight top-rated and best-selling products
- Focus marketing on high-value age groups and express shipping users

## 👩‍💻 Author
🌸 Sarada Behera
Aspiring Data Analyst | Python | SQL | Power BI | Excel | Tableau

💼 LinkedIn: [Sarada Behera](https://www.linkedin.com/in/sarada-behera13)

📫 Email:beherasarada13@gmail.com

