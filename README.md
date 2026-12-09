# Marvel Movies Box Office Analysis

## Project Overview
This project is an exploratory data analysis (EDA) of Marvel movies to determine which factors drive box office performance, how different franchises compare, and whether critics and audiences agree on the films.

## Dataset
- **Source:** Kaggle Marvel Movies Dataset
- **Size:** 36 movies, 18 columns
- **Features:** Budget, Worldwide Gross, Domestic/International Gross, Critics Score, Audience Score, Opening Weekend, ROI, etc.

## Data Cleaning
- **Missing Values:** None found.
- **Data Types:** 8 columns representing percentages (e.g., "398%") were stored as text and were converted to numeric floats to allow for mathematical analysis.

## Key Findings

**1. Budget vs. Worldwide Gross**
There is a positive correlation between budget and worldwide gross, with most films clustering between $150M–$200M budget and $500M–$1000M gross. However, a high budget does not guarantee success: outliers like *Deadpool* ($58M budget) generated massive returns, while high-budget films like *Eternals* ($200M budget) significantly underperformed.

**2. Franchise Dominance**
When grouping total worldwide gross by franchise category, **Avengers** and **Spider-Man** dominate, far outpacing the other Marvel categories.

**3. Critics vs. Audience Scores**
Critics and audiences generally agree on Marvel movies, with most scores clustering tightly along the diagonal line (where Critics Score = Audience Score). However, there are notable outliers:
- *Audience Favorites:* Some films were rated much higher by audiences than critics (e.g., *Eternals*, *Ant-Man 3*).
- *Critic Favorites:* Other films (like *Captain Marvel*) scored significantly higher with critics than audiences.

## Tools Used
- **Python** (Pandas, Matplotlib)
- **Google Colab** (Jupyter Notebook)

## Next Steps
- Analyze ROI (Return on Investment) by franchise.
- Investigate the relationship between opening weekend gross and total gross.
```
