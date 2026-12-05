# Video Game Sales Analysis

## Project Overview

This project explores the global video game market through sales data across different platforms, genres, publishers, and geographical regions.

The analysis focuses on data cleaning, exploratory data analysis (EDA), statistical relationships, and data visualization to identify patterns in video game sales.

## Dataset

The project uses the **Video Game Sales** dataset from Kaggle, containing video games with sales exceeding 100,000 copies.

Dataset source: [Video Game Sales — Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales)

The dataset includes:
- Rank
- Name
- Platform
- Year
- Genre
- Publisher
- NA_Sales
- EU_Sales
- JP_Sales
- Other_Sales
- Global_Sales

Sales values are measured in millions of units.

## Objectives

- Clean and prepare the dataset for analysis.
- Explore numerical and categorical variables.
- Analyze missing values, distributions, skewness, and outliers.
- Investigate relationships between regional and global sales.
- Identify top-selling games, platforms, publishers, and genres.
- Visualize trends and patterns in the video game industry.

## Data Cleaning

- Identified missing values in `Year` and `Publisher`.
- Filled missing `Year` values using the median.
- Filled missing `Publisher` values using the mode.
- Checked for duplicate records.
- Examined numerical and categorical variables separately.

## Exploratory Data Analysis

The analysis includes:
- Statistical summaries and distribution analysis.
- Skewness and outlier detection using boxplots and the IQR method.
- Spearman correlation analysis.
- Regional sales comparisons using scatterplots.
- Global sales trends over time.
- Sales comparisons across platforms, publishers, and genres.

## Key Findings

- Most sales variables are highly right-skewed: a relatively small number of games account for a large share of total sales.
- Regional sales have strong positive relationships with global sales.
- North America has a stronger relationship with global sales rankings than Japan.
- Global video game sales reached their observed peak around 2007 and declined afterward.
- Action games generate the highest total global sales, partly because this genre contains many releases.
- Platforming games have the highest average global sales per title in the analyzed dataset.
- Aggregating sales across platforms changes the ranking of individual game titles.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

- `video-games-project-2.ipynb` — data cleaning, EDA, analysis, and visualizations.
- `requirements.txt` — Python dependencies.
- `.gitignore` — files excluded from Git tracking.

## Limitations

The dataset contains historical sales information and does not necessarily represent current gaming market trends. Extreme sales values can influence averages, and aggregated sales by genre may reflect the number of games released rather than average commercial performance.

## Conclusion

The project demonstrates how exploratory data analysis can reveal market patterns, regional differences, and sales concentration in the video game industry.
