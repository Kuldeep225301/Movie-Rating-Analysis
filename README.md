#  Movie Ratings Analysis using NumPy, Pandas & Matplotlib

**Dataset:** `movies.csv` (532 raw rows → 495 clean rows, 10 columns)  
**Tools:** Python, Pandas, NumPy, Matplotlib

> **Note:** This analysis uses a **synthetic (generated) dataset** created for practice and data analysis demonstrations. It is not real IMDb data, and director names are fictional—findings describe this dataset rather than real-world movie industry facts.

---

## Problem Statement

A movie studio wants to understand what drives movie ratings. Specifically, it aims to answer whether higher budgets lead to better ratings, which genres and directors achieve the highest ratings, and whether ratings have shifted over time. Because the raw dataset contains missing values and duplicate rows, data cleaning is required prior to analysis.

---

## Purpose of the Project

1. Clean raw movie data by removing duplicates and handling missing values.
2. Compute summary statistics for ratings, budget, and revenue using NumPy.
3. Compare average ratings across genres, directors, and years using Pandas `groupby`.
4. Visualize patterns and relationships using Matplotlib charts.
5. Evaluate how budget and revenue relate to ratings.
6. Provide actionable recommendations based on the findings.

---

## Tech Stack & Workflow

* **Data Cleaning (Pandas):** Renamed columns (`Movie ID` → `ID`, `Runtime (min)` → `Runtime`, `Budget (M$)` → `Budget`, `Revenue (M$)` → `Revenue`), removed **12 duplicate rows**, dropped **25 rows** missing `Rating` or `Director`, and imputed missing `Budget` and `Revenue` values using the median.
* **Statistical Analysis (NumPy):** Calculated `mean`, `median`, and standard deviation (`std`) along with correlation coefficients (`np.corrcoef`) between budget/revenue and rating.
* **Grouped Analysis (Pandas):** Grouped data by `Genre`, `Director`, and `Year` to inspect ratings and financial averages.
* **Visualization (Matplotlib):** Built bar plots (genre and top 10 directors), a line plot (yearly rating trend), scatter plots (budget vs. rating and revenue vs. rating), and a horizontal bar chart (top 10 highest-rated movies).

---

## Key Findings & Results

### Summary Statistics & Correlations
* **Ratings:** Mean **6.51**, median **6.6**, standard deviation **0.96** (most movies fall roughly between 5.5 and 7.5).
* **Budget & Revenue:** Means (**$48.4M** budget, **$100.7M** revenue) are notably higher than medians (**$30.6M** budget, **$56.5M** revenue) due to high-earning outliers pulling up the average.
* **Budget vs. Rating:** Correlation is **0.09** (negligible relationship; higher budget does not guarantee higher ratings).
* **Revenue vs. Rating:** Correlation is **0.23** (weak positive relationship).

### Genre, Director, Year & Top Movies
| Category | Highlights |
| :--- | :--- |
| **Top Genres (Rating)** | Documentary (**7.22**), Animation (**7.03**), Sci-Fi (**7.01**), Drama (**6.93**) |
| **Lowest Genres (Rating)** | Horror (**5.67**), Comedy (**6.03**) |
| **Genre Revenue & Rating** | Sci-Fi (~$240M avg revenue) and Animation (~$221M avg revenue) combine high revenue with strong ratings; Documentary and Drama score high with lower revenue |
| **Directors** | Priya Nair and Nina Petrova lead at ~**7.09** average rating; Lucas Bennett is lowest at **5.44** (across ~20–30 movies per director) |
| **Yearly Trend** | Annual average ratings fluctuate roughly between **6.1** and **6.9** with no strong upward or downward trend |
| **Top-Rated Movies** | *"The Fading Garden"* (**9.4**, Animation) and *"The Lost Whisper"* (**9.2**, Documentary) top the list |

---

## Limitations

* The dataset is **synthetic**, so insights reflect this simulated dataset rather than real-world cinema performance.
* External factors not present in the dataset—such as cast, screenplay quality, marketing spend, release timing, and audience size—also influence ratings.
* Correlation measures co-movement, not causation.

---

## Recommendations

1. **Prioritize story and quality over budget alone**, given the near-zero correlation (0.09) between budget and rating.
2. **Focus on Sci-Fi and Animation** when targeting both strong ratings and high revenue.
3. **Consider Documentary and Drama** for cost-effective projects with strong rating potential.
4. **Keep Horror budgets disciplined** or emphasize quality improvements, as it has the lowest average rating (5.67).
5. **Evaluate directors using both average rating and movie count** to avoid small-sample bias.
6. **Future work:** Apply this workflow to real-world datasets (e.g., IMDb or Kaggle), add features like marketing spend or cast, and test regression models to predict ratings.


├── Movie recommender System.ipynb   # Main analysis notebook (Note: check filename before pushing)
├── movies.csv                       # Dataset (532 rows, 10 columns)
└── README.md                        # Project documentation
