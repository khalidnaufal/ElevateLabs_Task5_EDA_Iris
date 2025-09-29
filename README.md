# Elevate Labs Task 5: Exploratory Data Analysis (EDA) on the Iris Dataset

## Objective
Performed a comprehensive Exploratory Data Analysis (EDA) on the Iris dataset to extract statistical and visual insights, patterns, and trends, fulfilling the requirements for the Data Analyst Internship Task 5.

## Key Tools Used
* Python (Pandas, NumPy)
* Visualization Libraries (Matplotlib, Seaborn)
* Jupyter Notebook

## Summary of Findings

1.  **Data Quality:** The dataset is perfectly clean with no missing values, simplifying the initial data preparation phase.
2.  **Multicollinearity:** Analysis via the correlation heatmap revealed an extremely high positive correlation (r ≈ 0.96) between **Petal Length and Petal Width**. This is a critical finding for model building, as it suggests high multicollinearity.
3.  **Species Separability:** Multivariate analysis (Pairplots and Scatterplots) confirmed that **Iris Setosa** is distinctly and linearly separable from the other two species (Versicolor and Virginica) based on its Petal measurements.
