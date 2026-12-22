# U.S. Housing Market After COVID

Two R projects on how home prices, price cuts and buyer demand changed across U.S. metro areas after the pandemic. They combine monthly Realtor.com listing data with U.S. Census data on household income and household size.

**By Mak Trnka and Mia Alecia Goins** | DATS 6101, The George Washington University

**Read the papers:** [Project 1](https://makster04.github.io/DATS6101_Project1/Project_1_Summary_Paper.html) | [Project 2](https://makster04.github.io/DATS6101_Project1/Project_2_Summary_Paper.html)

**Skills:** R, data cleaning and joining, ANOVA, chi-square tests, linear and logistic regression, decision trees, ggplot2, R Markdown

## Project 2: What is linked to listing prices and price changes?

| Question | What we found |
|---|---|
| Is growth in home size, income or demand linked to price growth? (June 2022 to June 2025) | Home size had the strongest link. Each extra point of yearly square-footage growth went with about 0.87 points more price growth. Real income growth was not significant. |
| Do metros with larger homes have higher incomes? | Yes, but the link is weak (Cramér's V = 0.19). Home size alone predicted a metro's income tier 38% of the time, compared with 29% for a simple baseline. |
| What is linked to price cuts? (2024 to 2025) | The number of active listings had the strongest link. Higher-income metros had slightly fewer price cuts. The model explains only about 5% of the variation, so other factors matter more. |
| Can we predict whether a metro will have price increases? (2024 to 2025) | Partly. A decision tree was right 86% of the time on test data, compared with 81% for always guessing "increase". It caught 95% of the increases but often missed the cases without one. |

![Scatterplot of square-footage growth and listing-price growth by metro, with an upward trend line](images/sqft_vs_price_growth.png)

The next chart splits metros into four equal groups, from Tier 1 (lowest) to Tier 4 (highest). Of the metros with the largest homes, 44% are also in the top income tier.

![Heatmap showing the share of metros in each income tier for each home-size tier](images/income_by_home_size.png)

## Project 1: How did the market change from June 2023 to August 2026?

| Question | What we found |
|---|---|
| Did prices change differently in large and small metros? | Yes. Listing prices rose 8.4% on average in the smallest metros and fell 3.5% in the largest (p < 0.001). |
| Is rising demand linked to rising prices? | Somewhat. Prices rose in 68% of metros where the pending ratio (a measure of demand) went up, compared with 56% where it went down (p = 0.03). |
| Do price cuts and increases vary by place? | Yes, they differ across both metros and states. |
| Do listings peak in summer or at back-to-school time? | No. The significant differences between months all involved January or February. |

These results show associations, not causes.

## Run it yourself

1. Clone or download this repository.
2. Install the packages in R:

   ```r
   install.packages(c("tidyverse", "readxl", "corrplot", "bestglm", "caret", "rpart",
                      "rpart.plot", "rattle", "pscl", "pROC", "leaps", "remotes"))
   remotes::install_github("physicsland/ezids")
   ```

3. Open `Project_1_RMarkdown.Rmd` or `Project_2_RMarkdown.Rmd` in RStudio and click **Knit**. The data is already in the `data` folder.

## Files

| File | What it is |
|---|---|
| `Project_1_RMarkdown.Rmd`, `Project_2_RMarkdown.Rmd` | Code and write-up for each project |
| `Project_1_Summary_Paper.html`, `Project_2_Summary_Paper.html` | Finished papers (use the links at the top to view them) |
| `data/` | Data files the code reads |
| `housing_data_raw.zip`, `raw_data_project_2.zip` | Original data downloads |

## Data sources

- [Realtor.com Economic Research](https://www.realtor.com/research/data/): monthly housing inventory by metro area
- [U.S. Census Bureau](https://data.census.gov/): American Community Survey 1-year tables S1903 (median household income) and B25010 (average household size)
- [Bureau of Labor Statistics](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexannualandsemiannual_table.htm): Consumer Price Index, used to adjust income for inflation
