# MLB Game Outcome Prediction | Kalshi Market Analysis

### Evaluating Statistical Models Against Market-Implied Win Probabilities

**Author:** Ezra Moore

## View Full Research Report

**[Click Here to View the MLB Market Efficiency Analysis](https://ezramooree.github.io/MLB-Market-Efficiency/)**

## Project Overview

This independent baseball analytics project explores the relationship between traditional baseball performance statistics, machine learning, and prediction market efficiency.

Using historical MLB team and starting pitcher data, multiple predictive models were developed to estimate single-game win probabilities. These predictions were subsequently benchmarked against Kalshi's market-implied probabilities to determine whether traditional baseball statistics provide additional predictive value beyond market expectations.

## Research Objectives

- Develop predictive models to estimate MLB game outcomes.
- Identify the team and pitching variables that contribute to winning probability.
- Compare statistical and machine learning models against prediction market probabilities.
- Evaluate predictive accuracy and probability calibration.
- Investigate whether combining statistical models with market data improves forecasting performance.
- Assess the efficiency of prediction markets within professional baseball.

## Dataset

The analysis incorporates 21,865 historical MLB regular-season games from 2015–2025, excluding the 2020 and 2024 seasons.

The models were evaluated against Kalshi using 542 games from August 15, 2026, through the end of the regular season.

Predictive variables include:

- Team winning percentage
- Run differential
- Recent team performance
- Home-field advantage
- Starting pitcher performance
- Historical pitching statistics
- Kalshi market-implied probabilities

## Methodology

The following statistical and machine learning techniques were implemented in R:

- Logistic Regression
- Bayesian Information Criterion (BIC) Stepwise Model Selection
- Classification Trees
- Random Forest
- Gradient Boosting
- Cross-Validation
- Bootstrap Resampling
- Expected-Cost Analysis

Historical data was divided into a 70% training set and a 30% validation set. A separate 2026 dataset was used for out-of-sample comparison against Kalshi.

## Model Evaluation

Models were evaluated using the following performance metrics:

- Classification Accuracy
- Misclassification Rate
- Sensitivity and Specificity
- ROC Curves
- Area Under the Curve (AUC)
- Root Mean Squared Error (RMSE)
- Probability Calibration

## Key Findings

| Model | Accuracy | AUC |
|---|---:|---:|
| Kalshi Market | 60.7% | 0.643 |
| Logistic Regression (BIC) | 61.1% | 0.624 |
| Classification Tree | 56.8% | 0.571 |
| Random Forest | 53.9% | 0.593 |
| Gradient Boosting | 60.3% | 0.624 |
| Home-Team Baseline | 53.9% | 0.500 |

Logistic regression achieved the highest classification accuracy among the evaluated models. However, Kalshi demonstrated stronger overall probability forecasting performance, achieving a higher AUC and lower probability RMSE.

When incorporating Kalshi's market-implied probabilities into logistic regression, BIC model selection retained the market probability rather than the independent statistical model's prediction.

These findings suggest that the traditional baseball performance metrics examined in this study provide limited additional predictive information beyond what is already reflected in market prices.

## Research Materials

- Full MLB Game Outcome Prediction Research Report
- [R Markdown Source Code](mlb_vs_kalshi.Rmd)

## Tools & Technologies

- R
- RStudio
- R Markdown
- ggplot2
- randomForest
- gbm
- Statistical Modeling
- Machine Learning
- API Data Collection

## Data Sources

- [Retrosheet](https://www.retrosheet.org/)
- [Lahman Baseball Database](https://sabr.org/lahman-database/)
- [MLB Stats API](https://statsapi.mlb.com/)
- [Kalshi API Documentation](https://docs.kalshi.com/)

## Limitations

The analysis relies on historical team performance and prior-season starting pitcher statistics. Additional information, including injuries, lineup changes, bullpen availability, and advanced player-level metrics, may improve predictive performance.

The market comparison is also limited to a portion of the 2026 MLB regular season.

## Future Research

Potential areas for further development include:

- Integration of Statcast and advanced player-level metrics
- Starting lineup and bullpen availability analysis
- Rolling-window and chronological model validation
- Real-time MLB game probability forecasting
- Market efficiency across multiple MLB seasons
- Team-level season win projections
- Postseason probability modeling

## About the Author

Ezra Moore is a Business Analytics student at Miami University with professional experience in baseball scouting, data analytics, business development, and applied artificial intelligence.

His research interests include baseball operations, predictive modeling, player evaluation, market efficiency, and data-driven strategic decision-making.
