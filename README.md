# Marvel Movies Box Office Analysis

**Question:** Which factors drive Marvel movie box office performance?

**Dataset:** Kaggle Marvel movies — 36 movies, 18 columns.

**Cleaning:** No missing values were found. However, 8 percentage columns (e.g., "398%") were stored as text and were converted to numeric floats for analysis.

**Findings:**
1. **Budget vs Gross:** There is a positive correlation between budget and worldwide gross, with most films clustering between $150M–$200M budget and $500M–$1000M gross. However, budget doesn't guarantee success: outliers like *Deadpool* ($58M budget) generated massive returns, while high-budget films like *Eternals* ($200M budget) underperformed.
2. **Franchise Dominance:** When grouping by franchise, **Avengers** and **Spider-Man** dominate total worldwide gross, far outpacing the other categories.

**Next Steps:**
- Analyze ROI (Return on Investment) by franchise.
- Compare critics' scores vs. audience scores to see which franchises have the biggest deviance.
