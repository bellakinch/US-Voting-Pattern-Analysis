# Socioeconomic and Demographic Predictors of the 2020 U.S. Election


The overall objective of this project is to analyze socioeconomic and demographic characteristics across U.S. counties and examine how these factors relate to historical voting patterns. Using county level election data, we plan to explore relationships between factors such as income, education, population density, racial composition, and occupational distribution and historical election results. With various machine learning models, this project's objective is to identify similarities and differences between counties and identify patterns.

Objective 1 - Discover county groups
            Cluster similar counties by their profile, then compare how each group voted (K-Means).

Objective 2 - Predict the winner
            Predict whether a county voted Republican or Democratic (Logistic Regression & ANN)

Objective 3 - Find the key factors
           Identify which characteristics matter most and compare what each model shows.
           
**Dataset source:**
The dataset consists of county level voting numerical information from the 2020 U.S. presidential election with various socioeconomic and demographic statistics. These features include racial composition, median and mean income, income inequality, population, and occupational distribution.
Dataset source: https://www.kaggle.com/datasets/essarabi/ultimate-us-election-dataset

## Key Findings and Results

This project analyzed 3,142 U.S. counties across 26 socioeconomic
and demographic features to understand and predict county-level
voting patterns in the 2020 U.S. presidential election.

### Model Performance Comparison

| Evaluation Metric | Logistic Regression | ANN |
|---|---:|---:|
| Accuracy | 88.39% | **91.89%** |
| Macro F1-Score | 82.45% | **86.91%** |
| Balanced Accuracy | 87.29% | **89.41%** |
| Democratic Precision | 62.50% | **73.08%** |
| Democratic Recall | 85.59% | 85.59% |
| Correct Predictions | 556 | **578** |
| Incorrect Predictions | 73 | **51** |

### Overall Findings

- The ANN achieved the strongest predictive performance.
- Logistic Regression provided greater interpretability
  through its feature coefficients.
- K-Means revealed socioeconomic and demographic differences
  between groups of counties.
- Racial demographics and educational attainment emerged as
  relevant characteristics across all three models.
- Combining supervised and unsupervised learning provided
  a broader understanding of county-level voting patterns.
