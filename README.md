# Post-COVID U.S. Housing Market Analysis (Project #1)

## Business & Data Understanding

### Business Problem

The U.S. housing market experienced significant shifts following the COVID-19 pandemic, but those changes were not consistent across metropolitan areas. Housing prices, listing activity, and buyer demand varied depending on market size, geographic location, and available inventory.

Real estate professionals, buyers, sellers, and policymakers need a better understanding of how these market conditions influence housing trends. This project analyzes post-pandemic housing activity to identify differences across metropolitan areas and uncover relationships between listing prices, housing demand, and seasonal inventory patterns.

### Primary Stakeholders

- **Real Estate Professionals:** Understand local market conditions and identify pricing trends.
- **Homebuyers & Sellers:** Evaluate market competitiveness and changes in listing prices.
- **Housing Market Analysts:** Identify differences in housing activity across metropolitan areas.
- **Policymakers:** Better understand regional housing market conditions.
- **Real Estate Investors:** Evaluate geographic differences in pricing and inventory trends.

### Objective

Analyze post-COVID U.S. housing market trends to:

- Determine whether median listing-price growth differs across metropolitan sizes.
- Examine whether changes in pending ratios are associated with listing-price changes.
- Investigate differences in price reductions and price increases across metropolitan areas and states.
- Identify seasonal patterns in total housing listings throughout the year.

---

## Data Understanding

### Data Sources

- **Realtor.com:** Inventory Core Metrics Metro History.
- Monthly MLS-based housing inventory and listing data.
- Metropolitan Statistical Area (MSA) and household-rank classifications.

### Data Preparation Highlights

- Analyzed monthly housing data from June 2023 through August 2026.
- Filtered records using `quality_flag == 0`.
- Removed records flagged for potential data-quality issues.
- Created additional geographic, monthly, and yearly variables.
- Grouped metropolitan areas into four size tiers using household rank.
- Calculated listing-price percentage changes and log changes.
- Examined pending ratios and price increase/reduction shares.
- Created a binary indicator identifying whether a metro experienced price increases.

### Key Variables

- `median_listing_price`: Median asking price of listed homes.
- `pending_ratio`: Ratio of pending listings to active listings.
- `price_increased_share`: Share of listings experiencing price increases.
- `price_reduced_share`: Share of listings experiencing price reductions.
- `total_listing_count`: Total number of listings within a metro area.
- `HouseholdRank`: Metropolitan household-size ranking.

### Tools & Technologies

`R`, `dplyr`, `ggplot2`, `ezids`, `ANOVA`, `Chi-Square Tests`, `Tukey HSD`

---

## Analytical Pipeline

### Question 1: Housing Prices Across Metropolitan Sizes

**Research Question:** Did average median listing-price changes differ across the four metropolitan-size tiers between June 2023 and August 2026?

- Classified metros into four groups based on household rank.
- Compared median listing prices at the beginning and end of the analysis period.
- Calculated percentage and log changes in listing prices.
- Used boxplots, histograms, and Q-Q plots to examine distributions.
- Applied one-way ANOVA and Welch's ANOVA.
- Used Tukey HSD to identify which metropolitan-size tiers differed.

### Question 2: Pending Ratios & Listing-Price Changes

**Research Question:** Were increases in pending ratios associated with changes in median listing prices?

- Compared pending ratios between June 2023 and August 2026.
- Classified metros based on whether their pending ratios increased or decreased.
- Compared average listing-price changes between the two groups.
- Applied ANOVA and Welch's ANOVA.
- Used Chi-Square testing to examine the relationship between pending-ratio direction and listing-price direction.

### Question 3: Price Increases & Reductions Across Markets

**Research Question:** Did price increases and reductions vary across metropolitan areas and states?

- Examined price increase and reduction shares across metropolitan markets.
- Used ANOVA to compare price-reduction shares across household ranks and states.
- Applied Tukey HSD for additional pairwise comparisons.
- Created contingency tables to examine price-increase activity.
- Used Chi-Square tests to evaluate associations between price increases, household rank, and state.

### Question 4: Seasonal Housing Inventory Patterns

**Research Question:** Did total housing listings fluctuate throughout the year, particularly during summer and back-to-school periods?

- Examined total monthly listing counts.
- Applied logarithmic transformations to address skewness.
- Compared listing activity across all 12 calendar months.
- Used one-way ANOVA and Tukey HSD to identify significant monthly differences.

---

## Evaluation & Key Findings

### Key Results

| Research Area | Key Finding |
|----------------|-------------|
| Metro Size & Prices | Smaller metros experienced approximately 8.4% average listing-price growth, while the largest metros experienced approximately 3.5% average declines. Differences across tiers were statistically significant (p < 0.001). |
| Pending Ratios | 67.9% of metros with increasing pending ratios experienced price increases, compared with 55.5% of metros where pending ratios decreased. The association was statistically significant (χ² = 4.52, p = 0.033). |
| Price Reductions | Price-reduction shares differed significantly across household ranks and states. |
| Price Increases | Price-increase activity was associated with both metropolitan household rank and state (p < 2e-16). |
| Seasonal Inventory | Monthly listing counts varied significantly. Most significant pairwise differences involved January or February rather than the anticipated summer and back-to-school periods. |

### Evaluation Visuals

- **Boxplots:** Compared listing-price changes across metropolitan-size tiers.
- **Q-Q Plots:** Evaluated distribution characteristics before hypothesis testing.
- **Stacked Bar Charts:** Compared price increases and decreases across pending-ratio groups.
- **Tukey HSD Tables:** Identified differences between individual metropolitan tiers and states.
- **Monthly Boxplots:** Evaluated seasonal differences in total listing activity.

---

## Key Recommendations

| Stakeholder | Recommendation |
|-------------|----------------|
| Real Estate Professionals | Consider metropolitan size and pending ratios when evaluating local listing-price trends. |
| Buyers & Sellers | Monitor changes in pending ratios to better understand shifts in market competitiveness. |
| Housing Analysts | Account for geographic differences when comparing price increases and reductions. |
| Policymakers | Examine regional differences rather than relying exclusively on national housing averages. |
| Investors | Evaluate local inventory patterns and market conditions before comparing metropolitan markets. |

---

## Limitations

- Realtor.com data primarily represent MLS-listed homes rather than completed housing transactions.
- Metropolitan household ranks do not necessarily capture household income or purchasing power.
- Excluding records flagged for quality issues may also remove potentially valid observations.
- Differences in the number of metropolitan areas across states can affect comparisons.
- The analysis identifies statistical associations, not causal relationships.

---

## Next Steps

| Phase | Action |
|-------|--------|
| **Now** | Finalize documentation and organize analytical outputs. |
| **Near-Term** | Incorporate household income, employment, and affordability indicators. |
| **Long-Term** | Develop predictive models for metropolitan housing-price and inventory trends. |

Additional Future Ideas:

- Incorporate mortgage rates and housing affordability measures.
- Compare housing inventory against household income and population growth.
- Develop a dashboard for exploring metropolitan-level housing trends.
- Expand the analysis to investigate housing supply and demand over longer periods.

---

## Project Assets

- `RDC_Inventory_Core_Metrics_Metro_History.csv`: Original Realtor.com housing dataset.
- R Markdown analysis: Data cleaning, exploratory analysis, and hypothesis testing.
- **EDA Visualizations:** Histograms, Q-Q plots, boxplots, and stacked bar charts.
- **Statistical Outputs:** ANOVA, Welch's ANOVA, Chi-Square, and Tukey HSD results.
- **Summary Tables:** Metropolitan price changes, pending-ratio comparisons, and seasonal inventory patterns.

---

## Conclusion

This project examines how the U.S. housing market evolved following the COVID-19 pandemic, revealing meaningful differences in listing-price changes, buyer demand, and inventory activity across metropolitan areas.

The findings highlight how metropolitan size and pending ratios are associated with housing-price movements, while geographic and seasonal differences provide additional insight into local market behavior.

By combining exploratory data analysis with statistical hypothesis testing, this project provides a framework for understanding regional housing trends beyond national averages.


---

# Post-COVID U.S. Housing Market Analysis (Project #2)

## Business & Data Understanding

### Business Problem

Housing prices are influenced by more than the physical characteristics of a property. Changes in housing size, household income, and local market conditions can provide important insights into why listing prices grow differently across metropolitan areas.

However, understanding these relationships requires combining housing-market information with economic and demographic data.

This project integrates Realtor.com housing inventory data with U.S. Census household-income estimates to investigate the relationship between housing characteristics, income growth, and listing-price changes across metropolitan areas.

### Primary Stakeholders

- **Real Estate Professionals:** Understand which housing characteristics are associated with listing-price growth.
- **Housing Market Analysts:** Identify economic and structural factors associated with changing home prices.
- **Homebuyers & Sellers:** Better understand how housing characteristics differ across income markets.
- **Policymakers:** Examine relationships between housing characteristics and regional economic conditions.
- **Economic Researchers:** Explore relationships between household income, housing supply, and property characteristics.

### Objective

Develop a statistical analysis and predictive modeling framework to:

- Identify which factors are most strongly associated with metropolitan listing-price growth.
- Examine the relationship between square-footage growth and real household-income growth.
- Evaluate whether changes in Pending Ratios are associated with listing-price growth.
- Determine whether metropolitan square footage can help identify household-income tiers.

---

## Data Understanding

### Data Sources

- **Realtor.com:** Inventory Core Metrics Metro History.
- **U.S. Census Bureau:** American Community Survey (ACS), 1-Year Estimates, Subject Table S1903.
- **Bureau of Labor Statistics (BLS):** Consumer Price Index (CPI) for inflation adjustments.

### Data Preparation Highlights

- Analyzed monthly Realtor.com housing data from January 2022 through June 2025.
- Filtered housing records using `quality_flag == 0`.
- Integrated annual ACS household-income estimates from 2022–2025.
- Standardized metropolitan names to improve geographic matching.
- Matched Census income estimates with Realtor.com metropolitan records.
- Removed duplicate metropolitan-month observations.
- Identified unmatched metropolitan records and reviewed income coverage.
- Adjusted 2022 household income into 2025 dollars using CPI.
- Created annualized growth measures to compare changes across metropolitan areas.

### Key Variables

- `average_listing_price`: Average listing price within a metro area.
- `median_square_feet`: Median square footage of listed homes.
- `median_household_income`: Annual median household income from ACS.
- `pending_ratio`: Ratio of pending listings to active listings.
- `income_growth_real`: Inflation-adjusted annual household-income growth.
- `sqft_growth`: Annualized growth in median square footage.
- `price_growth`: Annualized growth in average listing prices.

### Tools & Technologies

`R`, `dplyr`, `tidyr`, `ggplot2`, `readxl`, `knitr`, `Regression Analysis`, `Classification Trees`, `Chi-Square Tests`, `Cramér's V`

---

## Analytical Pipeline

### Question 1: Factors Associated with Listing-Price Growth

**Research Question:** From June 2022 to June 2025, were square-footage growth, real household-income growth, and changes in Pending Ratios associated with annualized listing-price growth?

#### Data Preparation

- Matched metropolitan observations between the same month in 2022 and 2025.
- Calculated compound annual growth rates (CAGR) for listing prices and square footage.
- Adjusted 2022 household income for inflation using CPI.
- Calculated real household-income growth.
- Measured annual changes in Pending Ratios.

#### Statistical Modeling

Developed a multiple linear regression model:

- **Target Variable:** Annualized listing-price growth.
- **Predictors:**
  - Square-footage growth.
  - Real household-income growth.
  - Pending Ratio changes.

Used regression coefficients, p-values, confidence intervals, and residual diagnostics to evaluate predictor relationships.

#### Predictive Modeling

Developed a regression tree to evaluate predictive performance:

- Split data into 70% training and 30% testing.
- Used cross-validation to select tree complexity.
- Pruned the regression tree to reduce unnecessary complexity.
- Evaluated performance using Root Mean Squared Error (RMSE).
- Compared the model against a training-mean baseline.

### Question 2: Square Footage & Household-Income Tiers

**Research Question:** Are metropolitan areas with larger median square footage more likely to fall into higher household-income tiers?

#### Data Preparation

- Selected June 2025 metropolitan observations.
- Filtered for available household-income and square-footage estimates.
- Divided metropolitan areas into four income tiers using quartiles.
- Divided metropolitan areas into four square-footage tiers.

#### Statistical Analysis

- Used boxplots and heatmaps to examine relationships between housing size and income tiers.
- Applied Chi-Square testing to evaluate whether square-footage and income tiers were associated.
- Calculated Cramér's V to measure the strength of the relationship.

#### Classification Models

Developed and compared three classification approaches:

1. **Baseline Model:** Predicted the most common household-income tier.
2. **Multinomial Logistic Regression:** Predicted income tiers using median square footage.
3. **Classification Tree:** Identified square-footage thresholds associated with different income tiers.

Used a 70% training and 30% testing split to evaluate model performance.

---

## Evaluation & Key Findings

### Key Results

| Research Area | Key Finding |
|----------------|-------------|
| Listing-Price Growth | Square-footage growth emerged as the strongest positive predictor of annualized listing-price growth. |
| Household Income | Larger-home metropolitan areas were more likely to have higher household incomes, although the overall relationship was relatively weak. |
| Economic Indicators | Real household-income growth and Pending Ratio changes provided additional context for examining metropolitan listing-price movements. |
| Income Classification | Square footage provided a potential indicator of household-income tiers, but its limited overall relationship meant it should not be treated as a standalone predictor. |

### Evaluation Metrics

| Analysis | Evaluation Method |
|----------|-------------------|
| Multiple Linear Regression | Regression coefficients, p-values, confidence intervals, adjusted R-squared, and overall F-test. |
| Regression Tree | Training/test RMSE and comparison against a mean-prediction baseline. |
| Chi-Square Analysis | Chi-Square statistic, p-value, and expected cell counts. |
| Income Classification | Accuracy, Macro F1, and confusion matrices. |
| Multiclass Prediction | ROC curves and AUC for each household-income tier. |
| Association Strength | Cramér's V. |

### Evaluation Visuals

- **Growth Comparison Charts:** Compared listing prices, square footage, income, and Pending Ratios.
- **Scatterplots:** Examined relationships between listing-price growth and individual predictors.
- **Regression Coefficient Plot:** Displayed estimated effects with 95% confidence intervals.
- **Regression Tree:** Visualized predictive splits based on housing and economic indicators.
- **Heatmaps:** Compared square-footage and household-income tiers.
- **Confusion Matrices:** Evaluated classification performance across income tiers.
- **ROC Curves:** Compared classification performance across household-income categories.

---

## Key Recommendations

| Stakeholder | Recommendation |
|-------------|----------------|
| Real Estate Professionals | Consider changes in square footage when evaluating metropolitan listing-price trends. |
| Housing Analysts | Combine housing characteristics with economic indicators rather than relying on individual variables. |
| Buyers & Sellers | Consider regional income and housing characteristics when comparing metropolitan markets. |
| Policymakers | Evaluate housing affordability alongside changes in household income and housing supply. |
| Economic Researchers | Investigate additional demographic and economic variables to explain differences in housing markets. |

---

## Limitations

- Census household-income estimates are aggregated at the metropolitan level.
- ACS estimates contain margins of error that should be considered when interpreting results.
- Metropolitan matching depends on standardized geographic names.
- Square footage alone provides limited information about household-income differences.
- Housing listing prices do not necessarily represent completed transaction prices.
- The analysis identifies statistical relationships and predictive patterns, not causal effects.

---

## Next Steps

| Phase | Action |
|-------|--------|
| **Now** | Finalize model comparisons, statistical outputs, and documentation. |
| **Near-Term** | Incorporate additional housing affordability and economic indicators. |
| **Long-Term** | Develop more comprehensive predictive models for metropolitan housing-market trends. |

Additional Future Ideas:

- Incorporate mortgage rates, employment trends, and population growth.
- Investigate the impact of housing supply on listing-price growth.
- Examine differences between owner-occupied and renter-occupied markets.
- Explore additional classification models and feature-selection techniques.
- Develop an interactive dashboard for comparing metropolitan housing markets.

---

## Project Assets

- `RDC_Inventory_Core_Metrics_Metro_History.csv`: Original Realtor.com housing dataset.
- ACS S1903 income files (2022–2025): Metropolitan household-income estimates.
- `quality_housing_main_clean_2022_2025_acs_income.csv`: Merged housing and Census dataset.
- `quality_housing_main_clean_2022_2025_acs_income.rds`: Saved R dataset.
- R Markdown analysis: Data preparation, statistical modeling, and classification.
- **Q1 Outputs:** Growth comparisons, regression coefficients, model diagnostics, and regression-tree evaluation.
- **Q2 Outputs:** Income-tier visualizations, classification comparisons, confusion matrices, and ROC curves.

---

## Conclusion

This project explores how metropolitan housing characteristics and household economic conditions relate to listing-price growth and income differences across the United States.

The findings identify square-footage growth as an important positive predictor of listing-price growth while demonstrating that the relationship between housing size and household income is comparatively weak.

By integrating Realtor.com housing data with Census income estimates and applying regression and classification techniques, this project provides a broader perspective on the relationship between housing markets and regional economic conditions.

The analysis also demonstrates the importance of combining multiple indicators rather than relying on a single property characteristic when studying housing-market behavior.
