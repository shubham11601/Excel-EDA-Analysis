# Excel-EDA-Analysis
## Project Description: Data Analysis and Feature Engineering Workflow
This project involves a detailed data preprocessing and exploratory data analysis (EDA) pipeline applied to a dataset containing yearly data across multiple columns, likely representing financial or statistical metrics for various items or years from 2017-18 to 2023-24. The workflow is implemented using Python libraries such as pandas, numpy, matplotlib, and seaborn in a Jupyter Notebook environment.
Key Steps and Objectives:

## 1. Data Loading and Initial Inspection:

The dataset is loaded from an Excel file into a pandas DataFrame.
Initial checks include data types (df.info()), null value percentages, and duplicate counts to understand the structure and quality of the data.


## 2.Data Cleaning and Wrangling:
An unnecessary index column (Unnamed: 0) is dropped.
The 2023-24 column, initially in object format, is converted to numeric, with missing values handled using pd.to_numeric with error coercion.
Missing values are addressed by dropping fully empty rows and imputing numeric columns with their mean and categorical columns with their mode.
The cleaned dataset is verified to have no null entries.


## 3.Feature Engineering:
Two new features are created: Total_2017_2024 (sum of values from 2017-18 to 2023-24) and Avg_2017_2024 (average of the same range), providing summary statistics for trend analysis.


## 4.Exploratory Data Analysis (EDA):
Univariate Analysis: Histograms visualize the distribution of numeric columns, while countplots and boxplots assess categorical distributions and detect outliers.
Bivariate Analysis: Scatterplots, category-numeric boxplots, and a correlation heatmap explore relationships between variables, identifying key predictors for modeling.
Multivariate Analysis: Pairplots and an enhanced correlation heatmap reveal patterns, clusters, and interdependencies among numeric features.


## 5.Visualization and Insights:
Visual tools like heatmaps, boxplots, and pairplots are used to identify missing values, correlations, outliers, and trends.
Recommendations are provided at various stages, such as investigating low-count categories, rechecking distributions post-imputation, and exploring linear trends in multivariate plots.



## Outcome:
The project transforms a raw dataset into a clean, feature-enriched form suitable for advanced modeling or further analysis. It provides a solid foundation for identifying trends, relationships, and potential predictors, with visualizations aiding in data-driven decision-making.

## Tools and Libraries:
Pandas: For data manipulation and cleaning.
NumPy: For numerical operations.
Matplotlib & Seaborn: For data visualization and exploratory insights.

## Next Steps (Suggested):
Perform advanced modeling using the identified predictors.
Investigate specific outliers or low-count categories for deeper insights.
Validate the engineered features with domain-specific analysis.


This description summarizes your project's purpose, process, and potential applications based on the code and steps provided. Let me know if you'd like to expand on any section!
