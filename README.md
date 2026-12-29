
# Steps vs. Screens

### A Personal Data Science Study of Digital Habits and Physical Activity

**Author:** Nehir Altiner  
**Course:** DSA210 – Introduction to Data Science  
**Status:** Data collection, preprocessing, exploratory data analysis and correlation analysis completed. Statistical analysis in progress.

## Motivation

As a university student, I use digital devices for both academic work and leisure. A high daily screen time does not necessarily mean that I spend the day being inactive: studying and scrolling may be associated with different daily routines. This project explores whether the amount and type of screen time are associated with my daily physical activity.

## Research Questions

1. Is daily total screen time associated with daily step count?
2. Are social media and productivity screen time associated with step count differently, if category-level data are available?
3. Do screen time and step count patterns differ between weekdays and weekends?
4. Does screen time category information improve the explanation of daily step count beyond total screen time alone, if sufficient data are available?

## Hypotheses

- H1: Total daily screen time is negatively associated with daily step count.
- H2: Social media screen time has a more negative association with daily step count than productivity screen time.
- H3: Daily step counts differ between weekdays and weekends.

These are proposed hypotheses, not established findings. Corresponding null hypotheses assume no association or no difference, as appropriate.

## Data Sources

The project uses my own personal records collected from Apple Health and Apple Screen Time.

- Observation period: November 30 – December 26, 2026
- Sample size: 27 daily observations
- Frequency: Daily
- Screen time device coverage: All Devices

| Variable | Source | Unit |
| --- | --- | --- |
| Daily step count | Apple Health | Steps |
| Total screen time | Apple Screen Time | Minutes |
| Social screen time | Apple Screen Time | Minutes |
| Productivity & Finance screen time | Apple Screen Time | Minutes |
| Entertainment screen time | Apple Screen Time | Minutes |
| Other screen time categories | Apple Screen Time | Minutes |
| Weekday/weekend | Derived from observation date | Category |

The dataset contains complete daily step count and total screen time measurements for all 27 days. Some category-level screen time measurements are missing because not all categories were visible during data collection.

Missing category values are kept as missing rather than replaced with zero.

## Methodology

1. Collect and consolidate personal daily records.
2. Standardize dates and units, check duplicates and missing values, and merge datasets by date.
3. Create additional variables, including weekday/weekend indicators and screen time category ratios.
4. Conduct exploratory data analysis using descriptive statistics, histograms, boxplots, scatterplots and time-series plots.
5. Examine associations using Pearson and Spearman correlation.
6. Compare weekday and weekend patterns using appropriate statistical methods, considering assumptions and temporal dependence.
7. If sufficient data are available, explore simple regression models.
8. Interpret findings, uncertainty and limitations without making causal claims.

## Repository Structure

| File | Description |
| --- | --- |
| `README.md` | Project overview and progress |
| `daily_data.csv` | Original collected dataset |
| `cleaned_data.csv` | Preprocessed dataset with additional variables |
| `01_data_cleaning.ipynb` | Data cleaning and feature engineering |
| `02_exploratory_data_analysis.ipynb` | Descriptive statistics and visualizations |
| `03_correlation_analysis.ipynb` | Pearson and Spearman correlation analysis |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, Jupyter Notebook, and optionally scikit-learn.

## Limitations and Privacy

This is a single-person observational study with a relatively small sample size. Academic workload, daily routines, device usage and other unmeasured factors may influence the results.

Consecutive daily observations may not be independent. Some screen time category measurements are missing, which may affect category-level comparisons.

Step counts may underestimate activity when the recording device is not carried, and screen time may not capture all device usage.

Findings cannot establish causation or be generalized to other individuals without further evidence. Only daily summary data are included in the repository.

## Project Roadmap

- [x] Data collection
- [x] Data cleaning and preprocessing
- [x] Exploratory data analysis and visualization
- [x] Correlation analysis
- [ ] Statistical hypothesis testing
- [ ] Optional predictive modelling
- [ ] Results and discussion
- [ ] Final documentation and review

## Preliminary Results

The correlation analysis suggests a negative association between total daily screen time and daily step count.

| Screen Time Variable | Pearson Correlation | Spearman Correlation |
| --- | ---: | ---: |
| Total screen time | -0.345 | -0.240 |
| Social screen time | -0.358 | -0.414 |
| Productivity & Finance screen time | -0.019 | 0.093 |

Social screen time shows a more negative association with daily step count than productivity screen time in the available observations.

These results are preliminary. Statistical significance has not yet been evaluated, and the observed associations do not imply causation.

This section will be updated after hypothesis testing and further analysis.
