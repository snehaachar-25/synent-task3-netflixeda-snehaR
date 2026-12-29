# synent-task3-netflixeda-snehaR
Exploratory data analysis of Netflix titles: trends, correlations and insights. Synent Data Science Internship, Task 3.
# Netflix Exploratory Data Analysis

Synent Technologies Data Science Internship - Task 3

## Problem Statement
Explore the Netflix Movies and TV Shows dataset to identify trends and patterns
in content type, release years, genres, countries, ratings and duration, and
to check how the numeric features relate to each other.

## Dataset
Netflix Movies and TV Shows dataset (8,807 titles, 12 columns), from Kaggle.

- Kaggle: https://www.kaggle.com/datasets/shivamb/netflix-shows
- Cleaned file: `netflix_cleaned.csv` (included in this repo)

## Approach
1. Checked shape, duplicates (none) and missing values.
2. **Cleaned** the data:
   - Filled missing `director` (2,634), `cast` (825) and `country` (831)
     with "Unknown".
   - Dropped 17 rows missing `rating`, `duration` or `date_added`
     (8,807 to 8,790 rows).
   - Converted `date_added` to datetime.
3. **Created features:** `year_added`, `month_added`, `duration_num`
   (minutes for movies, seasons for TV shows) and `years_to_add`
   (years between release and arrival on Netflix).
4. Computed **summary statistics**.
5. Ran a **correlation analysis** on the numeric features (movies only).
6. Plotted **trends** over time, plus genres, countries, ratings and duration.

## Visualizations
![Movies vs TV shows](images/type_count.png)
![Titles added per year](images/trend_added_per_year.png)
![Release year](images/release_year.png)
![Movie vs TV share over time](images/type_share_over_time.png)
![Top countries](images/top_countries.png)
![Top genres](images/top_genres.png)
![Ratings](images/ratings.png)
![Movie duration](images/movie_duration.png)
![Correlation](images/correlation.png)

## Key Insights
- **Movies dominate:** 6,126 movies (69.7%) against 2,664 TV shows (30.3%).
- **Peak year:** the most titles were added in 2019.
- **Catalogue age:** titles added range from 2008 to 2021, and the median
  title reached Netflix just 1 year after release.
- **Top country:** the United States leads with 3,681 titles.
- **Top genre:** International Movies is the largest category, with 2,752 titles.
- **Ratings:** TV-MA is the most common rating, so the catalogue skews
  towards mature audiences.
- **Duration:** the median movie runs 98 minutes, and 67.2% of TV shows have
  only one season.
- **Seasonality:** July is the busiest month for new additions.
- **Correlation:** `release_year` and `years_to_add` have a correlation of
  -0.99. The newer the release, the shorter the delay before it arrives
  on Netflix.

## Note on Correlation
Netflix data is mostly text, so it has few numeric columns. The correlation
analysis uses `release_year` and the engineered columns `year_added`,
`years_to_add` and `duration_num`. The -0.99 result is largely expected,
because `years_to_add` is calculated from `release_year`.

## Files
- `task3_netflix_eda.ipynb` - notebook with explanations
- `netflix_cleaned.csv` - cleaned dataset
- `images/` - saved charts

## Tech Stack
Python, pandas, Matplotlib, Seaborn, Google Colab

## Author
[Sneha R] - [www.linkedin.com/in/sneha-achar25]
video link : https://lnkd.in/p/gtHvRMAJ
