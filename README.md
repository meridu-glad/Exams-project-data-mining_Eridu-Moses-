# Exams-project-data-mining_Eridu-Moses-
This is end of sem project on DATA MINING, MODELLING AND ANALYTICS

1. Project overview
Olist, the largest department store in Brazil, wants to understand its marketplace, identify purchasing patterns, prioritise unusual orders for review and improve delivery reliability. This project analyses the Olist Brazilian E-commerce public dataset to support those goals. The work is done in a single Google Colab notebook (Exams.ipynb) written in Python.
Dataset source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
2. Tasks
No.	Task
1	Explore and comment on the data and carry out necessary data preparation, with justification.
2	Discover product categories frequently purchased together. How can this information help increase sales?
3	Segment sellers by sales and service characteristics. How can Olist position itself to better serve, and thus retain, these segments?
4	Identify unusual orders that merit operational review, with justification.
5	Develop a model or models to predict whether an order will arrive late, and the number of days that order will take from purchase to delivery.
3. Data
The dataset has nine related CSV files. Tables are explored and cleaned one by one before being merged into an order-level analytical dataset.
File	Contents
olist_customers_dataset.csv	Customer identifiers and location
olist_orders_dataset.csv	Order status and purchase/approval/delivery timestamps
olist_order_items_dataset.csv	Items per order, price, freight, seller
olist_order_payments_dataset.csv	Payment type and value
olist_order_reviews_dataset.csv	Review scores and comments
olist_products_dataset.csv	Product category and physical attributes
olist_sellers_dataset.csv	Seller identifiers and location
olist_geolocation_dataset.csv	Zip-code coordinates
product_category_name_translation.csv	Portuguese to English category names

Key relationships: customer_id links customers to orders; order_id links orders to items, payments and reviews; product_id and seller_id link items to products and sellers.
4. Approach by task
Task 1: Data exploration and preparation
•	Checked variable names and data types; date columns were stored as text and were converted to datetime.
•	Assessed and investigated missing values by order status instead of deleting or imputing blindly.
•	Checked duplicates (exact duplicates removed from the geolocation table), primary-key uniqueness and referential integrity, including the composite review identifier.
•	Checked date consistency and delivery performance; IQR-based outlier assessment, including zero product weights.
•	Engineered delivery, order-level, seller-level and customer purchasing features, then ran exploratory analysis (order status, trends, geography, categories, reviews, delivery, sellers, customers).
Task 2: Market basket analysis
•	Built order-level category baskets, counted category pairs, and mined rules with Apriori (mlxtend) using a minimum support of 10 orders.
•	Evaluated rules by support, confidence and lift, and translated them into cross-selling and recommendation ideas.
Task 3: Seller segmentation
•	K-means clustering on standardised seller indicators: sales volume, product revenue, late delivery rate and average review score.
•	Number of clusters chosen with silhouette scores across candidate values (2 to 6); four segments were profiled and given retention strategies.
Task 4: Unusual orders
•	Built an order-level dataset and flagged extreme item quantities, order values, freight costs and delivery durations with the IQR method, then examined flagged orders.
Task 5: Predictive modelling
•	Targets: late delivery (classification) and delivery duration in days (regression).
•	Chronological 80/20 train-test split to avoid data leakage; categorical variables one-hot encoded and numeric variables standardised.
•	Classification: Logistic Regression and Random Forest with balanced class weights, evaluated with precision, recall, F1 and ROC-AUC, plus precision-recall threshold optimisation.
•	Regression: Linear Regression and Random Forest Regressor, evaluated with MAE, RMSE and R-squared.
•	Random seed 42 is used throughout for reproducibility.
5. Main findings
•	Data quality: 261,831 exact duplicate rows were found and removed in the geolocation table; missing delivery dates were mostly linked to non-delivered order statuses.
•	Seller segments: K-means with four clusters (silhouette 0.3779) on 2,967 sellers.
•	Unusual orders: very high quantities, values and freight, and delivery times of roughly 188 to 210 days were flagged for review.
•	Late-delivery model: Logistic Regression performed best (F1 0.1792, recall 60.33%, precision 10.52% after threshold optimisation).
•	Delivery-time model: Linear Regression was best (MAE 4.25 days, RMSE 5.92 days) but R-squared was slightly negative (-0.0055).
•	Both models are preliminary and have limited predictive power; carrier performance, distance and dispatch practices could improve them.
Note: the notebook calls seaborn (sns) for several charts, so seaborn is included even though the import is not visible in the code cells. If you see a NameError for sns, add import seaborn as sns near the other imports.
8. Limitations
•	Model performance is weak (low precision for late deliveries and negative R-squared for delivery duration); results should not be used as an operational forecasting system.
•	The market basket associations are weak and infrequent, so cross-selling ideas should be tested before wide rollout.
•	The analysis is observational and based on historical data from the public Olist dataset.
