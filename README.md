# Netflix-Data-Analysis-with-Python
Explored Netflix’s dataset with Python to uncover content trends across countries, genres, and years. From cleaning messy data to creating insightful visualizations, this project highlights Netflix’s explosive growth after 2015.

Dataset

* Source: Kaggle (in .zip format).
* Shape: 8807 rows × 11 columns.
* Data type: Movies & TV Shows.

Data Cleaning

* Handled null values across all columns.
* Fixed inconsistent date formats (date_added).
* Adjusted duration column for Movies (minutes) vs TV Shows (seasons).

Visualizations

* Histogram → Release trends over the years.
* Pie Chart → Top 5 countries by content.
* Bar Chart → Movies vs TV Shows count.
* Line Chart → Content growth over time.
* Scatter Plot → Comparison of Movies vs TV Shows in top countries.

Key Insights

Movies dominate Netflix with ~6000 titles vs <3000 TV shows.

2019 saw the highest releases (both movies & shows) between 2010–2022.

Country contribution: US (51%), India (18.4%), Unknown (15.7%), UK (7.9%), Japan (4.6%).

Growth Trend: Netflix content rose rapidly after 2015; ~2000 titles were added in 2019 alone.

Country Preferences:

US → Mostly Movies (80%)

India → Mostly Movies, few TV shows

UK → Balanced (50–50)

South Korea → More TV shows than Movies

Tech Stack

*Python
* Pandas
* Matplotlib
* Jupyter Notebook
* CSV Files

How to Run

1.Download the dataset (netflix_titles.csv).
2.Open the Jupyter Notebook.
3.Run all cells visualizations will generate automatically.

Future Work

* Recreate the analysis using Power BI or other BI tools for interactive dashboards.
* Extend dataset with additional streaming platforms for comparison.
