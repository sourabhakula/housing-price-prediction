# Housing Price Prediction

Machine learning feasibility study using the Ames, Iowa residential dataset.

## Project Summary

Built a Linear Regression model to predict residential house sale prices from five physical property features. Trained on 1,460 transactions from the Kaggle Housing Prices competition.

**Final results:**

| Metric | Result | Target | Status |
|--------|--------|--------|--------|
| R2 Score | 0.79 | Above 0.75 | Passed |
| RMSE | $40,051 | Below $45,000 | Passed |
| RMSE as % of Median | 24.6% | Below 28% | Passed |

## Key Finding

Model performance splits sharply at the median price ($163,000):

- **High-price segment (above $163K):** R2 = 0.66. Suitable for deployment.
- **Low-price segment (at or below $163K):** R2 = -0.08. Worse than predicting the average.

This is not a modeling failure. Affordable homes in this dataset are priced primarily on location factors (school districts, neighborhood, walkability) that are absent from the dataset. High-value homes are more predictable because luxury buyers pay premiums directly tied to the physical features the model measures.

## Model Features

| Feature | What It Measures | Correlation |
|---------|-----------------|-------------|
| OverallQual | Material and finish quality rating (1 to 10) | 0.79 |
| GrLivArea | Above-ground living area in sq ft | 0.71 |
| GarageCars | Garage car capacity | 0.64 |
| TotalBsmtSF | Total basement square footage | 0.61 |
| FullBath | Full bathrooms above grade | 0.56 |

## Files

**ExecutiveBrief_Housing_Price_Prediction.pdf**
5-page summary with stat boxes, performance tables, AB segmentation results, and business recommendations. For non-technical stakeholders and hiring managers.

**Housing_Price_Prediction_Full_Report.pdf**
Complete 23-section technical documentation covering: business context, stakeholder analysis, data cleaning methodology, EDA findings, experimental design, algorithm selection rationale, model coefficients, AB testing analysis, business recommendations, code documentation, reproducibility instructions, limitations, ethical considerations, version roadmap, and full correlation appendix.

## Deployment Recommendation

Deploy for properties above $163K only. For affordable properties, the model estimate should not be used in isolation. Flag for manual review using neighborhood comparables and local market knowledge.

## Data Source

Kaggle Housing Prices Competition: kaggle.com/competitions/house-prices-advanced-regression-techniques

De Cock, Dean. Ames, Iowa: Alternative to the Boston Housing Data. Journal of Statistics Education, 2011.

## Tech Stack

Python, pandas, matplotlib, seaborn, scikit-learn, Jupyter Notebook
