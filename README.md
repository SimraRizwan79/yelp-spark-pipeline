# Yelp Restaurant Analytics: a Big Data Pipeline with Apache Spark

An end-to-end ETL pipeline built with **Apache Spark (PySpark and Spark SQL)** on **Databricks**. It turns about 8.2 million semi-structured Yelp JSON records into cleaned, validated tables that answer five business questions about restaurants.

## Project links

| | |
| --- | --- |
| Video demonstration (3 to 5 min) | [Watch the video](https://youtu.be/il_0a6lhG2I) |

## What it answers

1. Which cities have the best-rated and most engaged restaurants?
2. Which categories rate highest and lowest?
3. Does price range relate to rating?
4. Do WiFi, delivery and parking relate to rating and engagement?
5. When are restaurants busiest?

## Pipeline

```
Yelp JSON (Kaggle) -> raw volume -> bronze (Parquet) -> silver (cleaned) -> gold (answers) -> charts
```

| Notebook | Stage | What it does |
| --- | --- | --- |
| `01_setup_and_ingest` | Raw | Creates the Unity Catalog schema and volume, downloads the dataset with `kagglehub` |
| `02_bronze_ingest` | Bronze | Reads 4 JSON Lines files (explicit schema for the 5 GB review file), validates counts, writes Parquet |
| `03_silver_clean` | Silver | Flattens nested JSON, fixes types and null values, standardises city names, explodes lists, converts check-ins from UTC to local time |
| `04_integrate` | Silver / Gold | Unions reviews and tips with schema alignment (partitioned by source), left-joins engagement onto restaurants |
| `05_analytics` | Gold | Spark SQL aggregations for each question, one saved answer table and one chart per question |

## Repository structure

```
yelp-spark-pipeline/
├── notebooks/                 Databricks notebooks, run in order 01 to 05
│   ├── 01_setup_and_ingest.ipynb
│   ├── 02_bronze_ingest.ipynb
│   ├── 03_silver_clean.ipynb
│   ├── 04_integrate.ipynb
│   └── 05_analytics.ipynb
├── images/                    Exported charts, one per question (two for Q4)
└── README.md
```

## Key findings

- **Category matters about 10 times more than city.** Ratings differ by 1.68 stars between categories but only 0.17 stars between cities.
- **Specialised, mostly independent formats rate highest** (Coffee Roasteries 4.31, Poke 4.29, Vegan and Food Trucks 4.22). Fast food rates lowest (2.63).
- **Higher prices go with higher ratings, but the effect levels off** after price level 3. Engagement rises 3.5 times from the cheapest to the most expensive level.
- **Restaurants that offer delivery are rated lower** (3.41 vs 3.61). Parking and WiFi barely change ratings but go with much higher engagement.
- **Lunch (12 noon) and dinner (6 to 7 pm) peaks every day.** Saturday has about twice Monday's check-ins, and Friday and Saturday evenings are the busiest slots.

## Charts

**Q1: Rating vs engagement by city**
![Q1 cities](images/q1_cities.png)

**Q2: Highest and lowest rated categories**
![Q2 categories](images/q2_categories.png)

**Q3: Average rating by price level**
![Q3 price](images/q3_price.png)

**Q4: Rating and engagement with vs without each feature**
![Q4 rating](images/q4_rating.png)
![Q4 engagement](images/q4_engagement.png)

**Q5: Check-ins by day and hour (local time)**
![Q5 busy times](images/q5_busy_times.png)

## Data quality problems found and fixed

- WiFi had 8 spellings for 3 meanings (Python leftovers such as `u'free'` and the text `None`)
- Parking was a Python dictionary stored as text, with 158 distinct values
- 73 cities had inconsistent spellings ("St. Louis" vs "St Louis"), including Philadelphia
- Check-in times were stored in UTC, which made midnight look like the busiest hour; converted to each restaurant's local time zone using its state

Every step was validated by predicting row and null counts from profiling and matching them exactly.

## Tech stack

Apache Spark (PySpark, Spark SQL) · Databricks Free Edition (serverless) · Unity Catalog volumes · Parquet · Databricks visualizations

## Data

The data is **not included** in this repository. It is the [Yelp Open Dataset](https://www.yelp.com/dataset), available for non-commercial use under Yelp's terms. The first notebook downloads it from Kaggle (`yelp-dataset/yelp-dataset`).

## How to run

1. Create a free account on Databricks Free Edition.
2. Import the notebooks from the `notebooks` folder (Workspace > Import).
3. Run the notebooks in order, 01 to 05, each with **Run all**.

## Author

[simra rizwan ] · Student ID: [GH1029993]
