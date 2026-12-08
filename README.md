# module_end_assigment_
# 📊 Social Media Engagement Analysis Using Python

## 📌 Project Overview

This project focuses on analyzing social media engagement and user behaviour using Python. The analysis explores how different post types, content categories, countries, user demographics, devices, and sentiment influence social media engagement.

The project uses data cleaning, data preprocessing, statistical analysis, and data visualization techniques to identify engagement patterns and discover meaningful insights.

## 🎯 Project Objectives

- Analyze social media engagement metrics.
- Clean and preprocess raw datasets.
- Identify the best-performing post types and categories.
- Understand user demographics and behaviour.
- Compare engagement rates across countries.
- Analyze the relationship between likes, comments, shares, and impressions.
- Visualize trends and patterns using Python libraries.

## 📂 Dataset Information

**Dataset:** Social Media Engagement

- Total Records: 5,000
- Original Columns: 19
- Final Columns: 20
- Data Period: January 2022 – December 2023

### Key Features

| Category | Columns |
|---|---|
| User Information | user_id, age, gender, country |
| Post Information | post_id, post_type, post_category |
| Engagement Metrics | likes, comments, shares, engagement_rate |
| Performance Metrics | watch_time_sec, impression_count, follower_count |
| Additional Information | posted_at, is_verified, device_type, sentiment, hashtags |

## 🛠️ Technologies & Libraries Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical calculations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations
- **Regular Expressions (re)** – Hashtag extraction and processing

## 🧹 Data Cleaning & Preprocessing

The following data cleaning operations were performed:

1. Loaded and explored the dataset.
2. Checked missing values and duplicate records.
3. Removed duplicate records.
4. Converted columns into appropriate data types.
5. Handled invalid age values.
6. Identified and handled negative values in numerical columns.
7. Validated engagement rates.
8. Filled missing numerical values using median imputation.
9. Standardized categorical values.
10. Handled missing categorical values using forward fill, backward fill, and mode imputation.
11. Converted posting dates into datetime format.
12. Standardized sentiment labels.
13. Cleaned hashtag data.
14. Created a new feature called `hashtag_count`.
15. Created an `engagement_score` using likes, comments, and shares.

## 📈 Exploratory Data Analysis (EDA)

The project includes the following analysis:

- Gender distribution
- Age distribution
- Post type distribution
- Post category distribution
- Country-wise analysis
- Device usage analysis
- Sentiment analysis
- Average likes by post type
- Average impressions by country
- Engagement by post category
- Engagement by sentiment
- Engagement by age group
- Verified vs non-verified account performance
- Top 10 posts by engagement score
- Correlation analysis

## 📊 Data Visualization

Different visualization techniques were used:

- Scatter Plot – Likes vs Impressions
- Line Chart – Daily Engagement Trends
- Bar Chart – Posts by Category
- Pie Chart – Gender Distribution
- Histogram – Age Distribution
- Box Plot – Engagement Rate
- Count Plot – Post Type Distribution
- Violin Plot – Followers vs Sentiment
- Pair Plot – Numerical Relationships
- Heatmap – Correlation Matrix
- Swarm Plot – Engagement vs Device
- Interactive Charts using Plotly

## 🔍 Key Insights

Based on the analysis:

- **Total Posts:** 5,000
- **Total Likes:** 50,534,987
- **Total Comments:** 7,510,199
- **Total Shares:** 5,014,553
- **Total Impressions:** 250,068,664
- **Average Engagement Rate:** 27.79%

### Important Findings

| Analysis | Result |
|---|---|
| Best Performing Post Type | Image |
| Best Performing Category | Education |
| Highest Engagement Country | Germany |
| Best Performing Sentiment | Positive |
| Average Watch Time – Mobile | 4,087.83 seconds |
| Age & Engagement Correlation | -0.0308 |

The analysis also found that age has a very weak negative correlation with engagement rate.

## 💾 Project Output

The cleaned dataset is exported as:

`cleaned_social_media_engagement.csv`

The output contains the cleaned records and additional derived features.

## 🚀 How to Run This Project

**1. Clone the repository**

```bash
git clone https://github.com/your-username/social-media-engagement-analysis.git
```

**2. Navigate to the project folder**

```bash
cd social-media-engagement-analysis
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn plotly
```

**4. Open Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and run the notebook**

Run `Untitled-checkpoint.ipynb` and update the dataset file path to your local CSV location.

## ⚠️ Limitations

- The dataset contains posting dates but does not provide exact posting times.
- Therefore, the best time of day for posting cannot be determined.
- The findings represent patterns in the available dataset and do not establish causation.

## 📚 Skills Demonstrated

- Python Programming
- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Statistical Analysis
- Feature Engineering
- Data Visualization
- Data Interpretation

## 👨‍💻 Author

** T.S Muhammed Nabeel **

Aspiring Data Analyst | Python | SQL | Excel | Power BI

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!
