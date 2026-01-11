This project is an end-to-end Instagram analytics pipeline that processes raw post-level data, computes normalized engagement KPIs, establishes performance baselines, and feeds the results into Tableau dashboards for interactive analysis.

The pipeline is designed to be future-proof, allowing easy replacement of CSV-based ingestion with live Instagram API data without modifying downstream logic or visualizations.

Objectives: 

Build robust engagement KPIs using median-based metrics (not averages)

Normalize performance by:

Follower count at time of posting

Content format (Reel, Carousel, Photo)

Time (monthly baselines)

Enable automated dashboard refresh when new data arrives

Maintain clean separation between:

Data ingestion

KPI computation

Visualization

instagram_pipeline/
│
├── data/
│   └── instagram_kpis_final.csv
|
├── rawdata/
│   ├── instagram-analytics-dataset.csv
|
├── notebooks/
│   ├── data_prep.ipynb
│  
├── output/
│   └── instagram_kpis_final.csv
│
├── requirements.txt
└── README.md

Pipeline Stages
1️⃣ Data Preparation

Cleans raw Instagram post data

Standardizes datetime fields

Handles missing and infinite values
KPI Engineering

Creates engagement and efficiency metrics including:

Likes / Comments / Shares / Saves per Reach

Engagement rate normalized by follower count

Views to Followers ratio
Baseline Normalization

Computes median baselines by:

Media type

Posting month

Calculates performance deviation vs baseline

Visualization

The final dataset is consumed by Tableau dashboards, which automatically update when the output CSV is refreshed.

Dashboards include:

Traffic source performance

Media type efficiency

Engagement vs baseline analysis

Time-based trends

Future Enhancements

Replace CSV ingestion with Instagram Graph API

Add automated scheduling

Introduce content tagging (hook style, visual tone, campaign)

Expand KPI coverage for client-specific use cases

Key Learnings

Median-based KPIs reduce outlier bias in social media data

Normalizing by follower count and content type enables fair comparison

Separating pipeline logic from visualization improves scalability

Tech Stack

Python (pandas, numpy)

Jupyter Notebooks

Tableau