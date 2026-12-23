<div align="center">

# 🎬 Netflix Content Analysis

### An interactive Power BI dashboard exploring Netflix's movies, TV shows, ratings, genres, directors and global content distribution.

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Data Analysis](https://img.shields.io/badge/Focus-Data%20Analytics-E50914)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

</div>

---

## 📌 Project Overview

This project analyses a Netflix titles dataset and presents the results through a **three-page interactive Power BI report**. The dashboard is designed to answer practical questions about the platform's catalogue: what content is available, how movies and TV shows are distributed, which ratings and genres are common, how the catalogue varies by country, and how content has changed over time.

The report uses a dark visual theme inspired by Netflix's branding, with red highlights, KPI cards, charts, slicers and cross-filtering.

## 🧭 Dashboard Pages

### 1. Netflix Overview
A high-level summary of the catalogue, including:
- Total titles, countries, movies and TV shows.
- Average release year and genre count.
- Movie-versus-TV-show distribution.
- Genre combinations, ratings, country distribution and release-year trends.

![Netflix Overview](screenshots/01-netflix-overview.png)

### 2. Content Analysis
A deeper look at content and director-related patterns:
- Total directors and average TV seasons.
- Director coverage and average movie duration KPIs.
- Content-rating and content-type slicers.
- Known-versus-unknown director distribution.
- Top directors by content count.
- Global content distribution and country-wise movie/TV-show comparison.

![Content Analysis](screenshots/02-content-analysis.png)

### 3. Rating & Genre Analytics
A focused view of maturity ratings and genre combinations:
- Total ratings, movies and TV shows.
- Mature-content count and percentage.
- Rating distribution split by content type.
- Top genre combinations by content.
- Release-year, genre and country slicers.
- Genre-wise content-rating distribution.

![Rating and Genre Analytics](screenshots/03-rating-genre-analytics.png)

## 🧰 Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI Desktop | Data modelling, DAX, visuals and dashboard development |
| Power Query | Data profiling, cleaning and transformation |
| DAX | Measures and KPI calculations |
| CSV dataset | Source data |
| GitHub | Version control and project presentation |

## 🧹 Data Cleaning & Preparation

The source dataset contains fields such as `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in` and `description`.

The preparation workflow in Power Query included:

1. **Imported the source CSV** into Power BI and checked the available columns and data types.
2. **Reviewed missing values** in fields such as director, cast and country.
3. **Standardised missing text values** by replacing blank/null director, cast and country entries with `Unknown`, so missing information could be analysed explicitly.
4. **Checked `date_added`** and corrected invalid date values to null rather than treating them as valid dates.
5. **Verified data types**, especially dates and numeric release years, before building visuals.
6. **Retained the original descriptive fields** required for filtering and analysis.
7. **Created calculated measures and helper fields** for KPIs and director-related analysis.
8. **Loaded the prepared data model** and validated that visuals responded to slicers and filters.

> **Data interpretation note:** `country` and `listed_in` contain comma-separated values in the source. In the current report, visuals using these columns may count a combined country or genre string as one category. For exact individual-country or individual-genre counts, split these columns into rows in separate normalized analysis tables and relate them to the title table. Do not split them directly in the main title table unless you intend to duplicate title-level records.

## 📊 Analysis & Key Insights

The dashboard is structured to help explore these areas:

- **Catalogue composition:** compare the number of movies and TV shows.
- **Maturity ratings:** identify the ratings that appear most frequently and compare rating patterns by content type.
- **Genre combinations:** examine common combinations of categories in the catalogue.
- **Geographic distribution:** explore which country entries have the largest title counts.
- **Release trends:** identify periods in which more titles were released.
- **Director metadata:** assess how much of the catalogue has a known director and identify directors with the highest title counts.

### Important interpretation cautions

- A high count for a comma-separated genre or country combination does not necessarily mean that each individual genre or country has that same count.
- `release_year` is the year a title was originally released; it is not the same as the year it was added to Netflix (`date_added`).
- The dashboard is descriptive. It shows patterns in the supplied dataset and does not establish why Netflix made a particular acquisition or production decision.
- KPI values shown in screenshots are dataset- and filter-dependent. Interacting with slicers changes the displayed values.

## 💡 Recommendations

1. **Normalize multi-value fields**: create separate bridge tables for individual countries and genres to support accurate country- and genre-level analysis.
2. **Add a content-addition trend**: analyse `date_added` separately from `release_year` to understand catalogue additions over time.
3. **Improve metadata completeness**: monitor missing director, cast, country and rating information as a data-quality KPI.
4. **Compare formats over time**: use release-year and addition-year trends to understand how movie and TV-show representation changes.
5. **Enable drill-through**: provide a title-level detail page so viewers can inspect the records behind aggregated results.
6. **Document KPI definitions**: display clear definitions for measures such as mature-content percentage, director coverage and average movie duration.

## 🧮 Measures & KPI Definitions

The report includes measures for catalogue totals, movies, TV shows, ratings, genres, countries, director coverage, average duration, average TV seasons and mature content.

Examples of common base calculations (adjust table/column names if yours differ):

```DAX
Total Titles =
COUNT(netflix_titles[show_id])

Total Movies =
CALCULATE(
    [Total Titles],
    netflix_titles[type] = "Movie"
)

Total TV Shows =
CALCULATE(
    [Total Titles],
    netflix_titles[type] = "TV Show"
)

Total Ratings =
DISTINCTCOUNT(netflix_titles[rating])

Average Release Year =
AVERAGE(netflix_titles[release_year])
```

**Metric caveats:** `DISTINCTCOUNT(netflix_titles[country])` counts distinct country strings, not individual countries when multiple countries are stored in one cell. Likewise, `DISTINCTCOUNT(netflix_titles[listed_in])` counts distinct genre combinations, not distinct individual genres.

## 📁 Repository Structure

```text
Netflix_Content_Analysis_GitHub/
├── Netflix_Content_Analysis.pbix
├── README.md
├── Project_Report.docx
└── screenshots/
    ├── 01-netflix-overview.png
    ├── 02-content-analysis.png
    └── 03-rating-genre-analytics.png
```

## 🚀 How to Use

1. Download or clone this repository.
2. Install **Microsoft Power BI Desktop**.
3. Open `Netflix_Content_Analysis.pbix`.
4. If Power BI requests the source file, point it to the original Netflix titles CSV used for this project.
5. Select **Refresh** if you have connected the source dataset.
6. Explore all three report pages and use the slicers to filter the visuals.

## 📚 Dataset

The report was developed using a Netflix titles dataset commonly distributed as `netflix_titles.csv` (including title type, title, director, cast, country, date added, release year, rating, duration, genre/category and description fields).

If you obtained the data from Kaggle, add the exact dataset URL and dataset author here before publishing. Check the dataset's current licence and attribution requirements before redistributing the raw CSV. The raw dataset is intentionally not included in this repository.

## ⚠️ Limitations

- The analysis depends on the completeness and accuracy of the source dataset.
- Multi-value fields require normalization for exact individual category counts.
- The report is a static snapshot until its data source is refreshed.
- The dashboard does not represent Netflix's live catalogue or current availability by region.

## 👤 Author

**Gourab Saha**  
Power BI | Data Analytics | Data Visualization

> Replace this placeholder with your preferred GitHub profile name and add your repository link after publishing.

---

<div align="center">

**If you find this project useful, consider giving the repository a ⭐**

</div>
