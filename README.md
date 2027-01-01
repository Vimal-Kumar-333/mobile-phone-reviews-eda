## Exploratory Data Analysis of Mobile Phone Customer Reviews & Sentiments


### 📌 Project Overview

This project performs a comprehensive Exploratory Data Analysis (EDA) on 50,000 mobile phone customer reviews spanning 7 global brands, 22 phone models, 8 countries, and 5 e-commerce platforms (2022–2025). Using Python, the analysis uncovers how hardware quality, device pricing, purchase verification, and regional markets influence customer ratings and sentiment.

### 🛠️ Tools & Techniques Used

• Programming & Libraries: Python, Pandas, NumPy, Matplotlib, Seaborn
• Data Cleaning & Regex: Extracted numeric values from multi-currency local price strings (INR, BRL, AED, AUD, GBP, CAD, EUR, USD) using regular expressions and standardized datetime formats.
• Feature Engineering (12 New Columns): Created price_local_clean, review_year, review_month, review_quarter, review_day, price_segment, hardware_avg_score, age_group, value_for_money_score, votes_per_word, is_consistent, and high_impact_review.
• Analytical Methods: Univariate, Bivariate, Multivariate Correlation Analysis, Outlier Detection (Boxplots), Logical Filtering, and Time-Series Trend Analysis.

### 📊 Key Findings & Business Insights

• Overall Satisfaction & Sentiment: 55.1% (27,540) of reviews are Positive, 25.1% (12,549) are Neutral, and 19.8% (9,911) are Negative, with 4-star ratings being the most frequent (28.1% / 14,029 reviews) and an overall mean rating of 3.12 / 5.0.
• Hardware Quality vs. Price (r = 0.76 vs. r = 0.001): Overall customer ratings show a strong positive correlation with individual hardware component scores—Battery, Camera, Performance, Display, and Design (r = 0.76)—whereas device price in USD shows virtually zero correlation (r = 0.001) with satisfaction.
• Value-for-Money Segmentation: Conditional filtering revealed 5,318 "Budget Gems" (<$450 with rating >= 4) compared to 2,759 "Flagship Disappointments" (>$1,000 with rating <= 2), proving that premium pricing does not guarantee buyer satisfaction.
• High Data Reliability & Global Reach: 80.1% (40,070) of reviews come from verified purchases. While English leads in volume (31,295 reviews), 327 non-English reviews (Hindi, Portuguese, and German) earned 10+ helpful votes, highlighting strong regional engagement.
• Brand & Model Performance: Review volume is evenly distributed across all 7 brands (Xiaomi, Google, Apple, OnePlus, Realme, Motorola, Samsung), with Realme Narzo 70 (3,597) and Realme 12 Pro (3,535) being the most reviewed models.

### 📁 Repository Contents

• Mobile_Phone_Reviews_EDA.ipynb — Complete Jupyter Notebook containing data cleaning, 12-feature engineering, statistical analysis, and 15+ Matplotlib/Seaborn visualizations.
• Exploratory Data Analysis of Mobile Phone Customer Reviews & Sentiments.pdf — Full project report with code outputs and visual charts.
