# Steps vs. Screens

### A Personal Data Science Study of Digital Habits and Physical Activity

**Author:** Nehir Altiner\
**Course:** DSA210 – Introduction to Data Science\
**Status:** Project proposal — data preprocessing and analysis pending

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

The project will use my own personal records only. I aim to collect approximately two months of overlapping daily observations, subject to availability.

| Variable | Source | Unit |
| - | - | - |
| Daily step count | Apple Health | Steps |
| Total screen time | Apple Screen Time | Minutes |
| Social media screen time&#x20; | Apple Screen Time | Minutes |
| Productivity screen time&#x20; | Apple Screen Time | Minutes |
| Entertainment screen time&#x20; | Apple Screen Time | Minutes |
| Weekday/weekend | Derived from observation date | Category |

The final observation period, device coverage, sample size and missing values will be documented after collection. Only dates with valid overlapping measurements will be used for the primary analysis.

## Methodology

1. Collect and consolidate personal daily records.

2. Standardize dates and units, check duplicates and missing values, and merge datasets by date.

3. Conduct exploratory data analysis using descriptive statistics, histograms, boxplots, scatterplots and time-series plots.

4. Examine associations using Pearson and/or Spearman correlation, depending on the data characteristics.

5. Compare weekday and weekend patterns using appropriate statistical methods, considering assumptions and temporal dependence.

6. If sufficient category-level data are available, explore regression models and compare their performance using chronological validation.

7. Interpret findings, uncertainty and limitations without making causal claims.

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, SciPy, Jupyter Notebook, and optionally scikit-learn.

## Limitations and Privacy

This is a single-person observational study. Academic workload, daily routines, device usage and other unmeasured factors may influence the results. Consecutive daily observations may not be independent. Phone-based step counts may underestimate activity when the phone is not carried, and screen time may not capture all device usage. Findings cannot establish causation or be generalized to other individuals without further evidence.

## Project Roadmap

- [ ] Data collection

- [ ] Data cleaning and preprocessing

- [ ] Exploratory data analysis and visualization

- [ ] Correlation and statistical analysis

- [ ] Optional predictive modelling

- [ ] Results, discussion and final presentation

## Results

Pending data collection and analysis. This section will be updated as the project progresses.
