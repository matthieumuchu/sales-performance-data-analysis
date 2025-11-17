📊 <h2>Sales Performance Data Analysis</h2>
Overview
This repository contains an exploratory data analysis (EDA) of superstore sales performance using Python. The analysis examines sales trends, regional patterns, product categories, and customer segments to uncover actionable insights about the business.


📈 <h1>Key Findings</h1>


Regional Analysis

South and East regions show higher average purchase values compared to other regions
Regional distribution varies across product categories and sub-categories

Seasonal Trends

Peak sales months: March, September, November, and December
Low sales months: January, February, and October
Consumer segment is most affected by seasonality
Home Office & Corporate segments maintain relatively consistent sales throughout the year

Customer Segments

Consumer: Highest total sales but lower average transaction value (frequent buyers)
Home Office: Higher average sales per transaction (fewer but larger purchases)
Corporate: Stable, consistent purchasing patterns

Product Categories

Distribution analysis of Furniture, Office Supplies, and Technology
Sub-category performance varies significantly by region and segment
City-wise Analysis
Sales performance varies substantially across different states and cities
Treemap visualization shows concentration of sales in major metropolitan areas

Technologies Used
Python 3.x
Pandas: Data manipulation and analysis
Matplotlib: Static visualizations
Seaborn: Statistical data visualization
Plotly: Interactive visualizations (Sunburst, Treemap, Bar charts)
Squarify: Treemap plotting
Jupyter Notebook: Interactive analysis environment

Dependencies:

pip install pandas matplotlib seaborn plotly squarify xlrd openpyxl nbformat ipykernel
Run the Jupyter notebook:

jupyter notebook "EDA analysis of sales performance.ipynb"

Dataset Information

Source: superstore_final_dataset.csv
Records: 4,000+ sales transactions
Key Columns:
Order ID, Order Date, Ship Date
Customer details (Segment, Region)
Location (State, City, Postal Code)
Product information (Category, Sub-Category, Product Name)
Sales and Shipping metrics

<h1>Analysis Highlights</h1>
1. Category Distribution
Pie chart showing the proportion of sales across Furniture, Office Supplies, and Technology categories.

2. Sunburst Chart
Interactive visualization displaying category → sub-category hierarchy with sales values and product names.

3. Regional Performance
Count plots showing sub-category distribution by region
Average sales comparison across regions

4. Segment Analysis
Total vs. average sales by customer segment
Segment-wise seasonal trends

5. Temporal Trends
Monthly average sales patterns
Year-over-year monthly sales comparison
Segment-specific seasonality analysis

6. Geographic Insights
Treemap visualization showing sales distribution across states and cities.

<h1>Key Insights & Recommendations</h1>
Capitalize on Peak Seasons: Increase inventory and marketing during March, September, November, and December
Consumer Segment Focus: Develop loyalty programs and frequent-buyer incentives for the consumer segment
Corporate Partnerships: Explore opportunities to increase volume from the corporate segment given their larger transaction values
Regional Strategy: Develop region-specific marketing campaigns, especially for South and East regions
Inventory Planning: Prepare for predictable seasonal fluctuations to optimize stock levels

Notes
All dates in the dataset are formatted as DD/MM/YYYY
Analysis focuses on sales value rather than quantity
Missing values have been handled appropriately during analysis

Author : Matthew Mucunguzi


This project demonstrates skills in data analysis, visualization, and building interactive dashboards for business intelligence.