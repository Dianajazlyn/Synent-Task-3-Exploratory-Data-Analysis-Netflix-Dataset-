# Synent Task 3: Netflix Exploratory Data Analysis (EDA)

## Problem Statement
Explore the Netflix titles dataset to identify trends and patterns in the content library: what type of content, from where, for whom, and how it has changed over time.

## Dataset Details
- Source: Netflix Movies and TV Shows dataset (Kaggle, by Shivam Bansal; copy from the TidyTuesday repository)
- 7,787 rows x 12 columns: `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` (genres), `description`
- Missing values: director (2,389), cast (718), country (507), date_added (10), rating (7)
- Data covers titles added up to January 2021

## Approach
1. Light cleaning: parsed dates, filled missing text fields with "Unknown", split duration into numbers (minutes / seasons), created genre and country counts
2. **Summary statistics** for numeric columns, movie duration and TV seasons
3. **Trend identification:** titles added per year, per month, release year and gap before being added
4. **Breakdowns:** movies vs TV shows, top countries, top genres, maturity ratings
5. **Correlation analysis:** heatmap of numeric movie features

## Key Insights
- 69% of titles are movies, 31% are TV shows
- Additions grew rapidly from 2015 to 2019; in 2020 movie additions dipped while TV show additions kept rising
- About 70% of titles were released in 2015 or later, and the median title was added 1 year after release
- Top producers: United States, India, United Kingdom. Top genres: International Movies, Dramas, Comedies
- TV-MA and TV-14 dominate, so content mostly targets teens and adults
- Movies are getting shorter: about 115 minutes (pre-1990 releases) vs about 94 minutes (2016 onwards)
- About two-thirds of TV shows have only 1 season
- Release year and movie duration are negatively correlated (-0.20); duration and number of genres are positively correlated (0.44)

## Files
- `task3_netflix_eda.ipynb`: full notebook with charts
- `netflix_titles.csv`: dataset

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn
