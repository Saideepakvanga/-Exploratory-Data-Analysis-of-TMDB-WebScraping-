🎬 TMDB Movie Analysis – Web Scraping, Data Cleaning & Exploratory Data Analysis
📌 Project Overview

This project analyzes 2000+ top-rated movies from The Movie Database (TMDB) to uncover trends in movie ratings, genres, popularity, languages, and release years. The data is collected using the TMDB API, cleaned, structured, and analyzed using Python.

📂 Key Features
✅ 1. Data Collection (TMDB API)

Extracted paginated JSON data using the TMDB API.

Transformed nested JSON fields (genres, metadata, dates) into a structured dataframe.

Built a clean dataset with 11 reliable features after preprocessing.

✅ 2. Data Cleaning & Preprocessing

Fixed datatypes for dates, numeric columns, and categorical fields.

Parsed genre lists and standardized language and text fields.

Removed duplicates and ensured clean, consistent metadata across all records.

Final dataset contained 2000+ high-quality movie entries ready for analysis.

✅ 3. Exploratory Data Analysis (EDA)

Performed in-depth EDA on:

Ratings (vote_average)

Genres

Original languages

Popularity scores

Vote counts

Release years

📊 Key insights discovered:

Drama dominates high-quality movies (highest median ratings).

Action / Sci-Fi lead in popularity and audience engagement.

Popularity and ratings show weak correlation, proving audience reach ≠ movie quality.

Recent decades show an increase in high-rated and popular films.

✅ 4. Data Visualization

Developed multiple visual dashboards using Matplotlib & Seaborn, including:

Genre distributions

Popularity vs. Ratings plots

Correlation heatmap

Ratings over years

Genre-wise popularity & rating trends

These visuals highlight both audience behavior and content performance patterns.

✅ 5. Business Insights for OTT Platforms

Use Drama for premium/high-quality curated lists.

Feature Action/Sci-Fi for visibility and engagement growth.

Encourage promotion of high-quality underrated genres like Animation & Mystery.

Maintain different models for quality-based and popularity-based recommendations.

🛠️ Tech Stack

Python

TMDB API

Pandas, NumPy

Matplotlib, Seaborn

Jupyter Notebook

🚀 Conclusion

This project demonstrates end-to-end data acquisition, cleaning, analysis, and visualization using real-world API data. It highlights meaningful insights for movie content strategy and audience behavior—valuable for OTT, analytics, and entertainment platforms.