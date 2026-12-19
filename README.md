# ecommerce-pyspark-customer-segmentation
Large-scale e-commerce transaction analysis (541K+ records) and RFM customer segmentation using PySpark, Spark SQL, and MLlib.

An end-to-end big data analytics and machine learning pipeline built with PySpark to process 541,900+ retail transactions ($10.64M gross revenue) and segment customers using RFM clustering.

**Key Business Insights**

• Pareto Principle (80/20 Rule): 21.5% of products (816 items) generate 80% of total product revenue.
• Customer Retention: Repeat customers make up 65.6% of identified buyers and generate 93.1% of tracked revenue.
• VIP Segment: K-Means clustering identified a high-value cohort (19.6% of customers) responsible for 70.5% of identified revenue.

**Tech Stack**

• Big Data & ML: Apache Spark (PySpark), Spark SQL, Spark MLlib (VectorAssembler, StandardScaler, KMeans)
• Data Manipulation & Visualization: Pandas, NumPy, Matplotlib, Seaborn

**Project Pipeline**

1. Data Cleaning & ETL: Automated CSV header mapping, deduplication (removed 5,268 exact duplicates), canonical product naming via Spark Window functions, and transaction categorization (Sales vs. Cancellations).
2. Exploratory Data Analysis & Spark SQL: Revenue trends, cancellation impact, geographic distribution, and Pareto product ranking.
3. RFM Customer Segmentation: Engineered Recency, Frequency, and Monetary features, applied log transformation (log1p) and Z-score scaling, evaluated optimal K (K=2..6) via Silhouette score, and profiled 3 distinct customer clusters.

