# World Energy Balance Analytics

## Project Overview

This project was developed as part of my MSc in Data Analytics at CCT College Dublin in 2025. It combines data preparation, statistical analysis, machine learning, Python programming and interactive data visualisation to investigate global energy production, consumption and supply patterns.

The primary focus is on Ireland's energy balance, with a comparative analysis of four additional countries: Australia, Canada, Chile and South Africa.

The project explores historical energy trends, import and export dependencies, renewable energy development and differences in energy consumption across five countries.

## Project Objectives

- Analyse historical energy production, consumption, imports and exports.
- Compare energy balances across five countries.
- Investigate renewable energy development and energy transition patterns.
- Perform exploratory and inferential statistical analysis.
- Develop and evaluate regression and classification models.
- Create interactive dashboards and meaningful data visualisations.
- Implement efficient and structured Python programming workflows.

## Dataset

The dataset was obtained from the International Energy Agency (IEA), a global source of energy statistics.

| Attribute | Description |
|---|---|
| Dataset | World Energy Balances Highlights 2025 |
| File | WorldEnergyBalancesHighlights2025.xlsx |
| Dataset Size | 6,832 rows × 57 columns |
| Time Period | 1971–2024 |
| Frequency | Annual |
| Unit of Measurement | Petajoules (PJ) |
| Data Source | International Energy Agency (IEA) |

**Data Source:** [IEA – World Energy Statistics and Balances](https://www.iea.org/data-and-statistics/data-product/world-energy-statistics-and-balances)

### Selected Countries

| Country | Country Code | Region |
|---|---|---|
| Ireland | IRL | Europe |
| Australia | AUS | Oceania |
| Canada | CAN | North America |
| Chile | CHL | South America |
| South Africa | ZAF | Africa |

### Energy Categories

- Coal, peat and oil shale
- Crude oil, NGL and feedstocks
- Oil products
- Natural gas
- Nuclear energy
- Renewables and waste
- Electricity
- Heat
- Total energy

## Project Methodology

### 1. Data Preparation and Cleaning

- Missing value identification and handling
- Duplicate record detection
- Data type conversion
- Categorical variable encoding
- Data filtering and transformation
- Measurement unit standardisation
- Feature scaling and preparation

Data cleaning was performed to improve data consistency and ensure reliable comparisons across countries and energy categories.

### 2. Exploratory Data Analysis (EDA)

Exploratory data analysis was conducted to understand historical energy patterns and relationships between different variables.

The analysis included:

- Energy production and consumption trends
- Import and export comparisons
- Cross-country energy balance analysis
- Renewable energy development
- Energy supply distribution
- Correlation heatmaps
- Histograms, box plots and scatter plots
- Historical energy flow comparisons

### 3. Statistical Analysis

Descriptive and inferential statistical techniques were applied to investigate data distributions and relationships between energy variables.

The statistical methods included:

- Descriptive statistics
- Correlation analysis
- Skewness and kurtosis
- Interquartile Range (IQR)
- Five-number summary
- Normality assessment
- Q-Q plots
- Log transformation
- Binomial distribution
- Poisson distribution
- Hypothesis testing
- Two-sample t-test
- Linear regression

The reported hypothesis test compared total energy supply data from 2023 and provisional 2024 data.

| Statistical Metric | Result |
|---|---:|
| t-statistic | -4.33 |
| p-value | 0.00041 |
| Significance Level | 0.05 |

The reported result suggests a statistically significant difference between the two groups under the assumptions of the selected test.

### 4. Machine Learning

Regression and classification models were developed using Scikit-learn to explore predictive relationships within the energy balance dataset.

The implemented models included:

- Linear Regression
- Random Forest Regression
- Support Vector Regression (SVR)
- Random Forest Classification
- Support Vector Machine (SVM)

Different test data proportions were explored to evaluate model performance.

## Model Performance

### Regression Results

Root Mean Squared Error (RMSE) was used to evaluate regression performance.

| Test Split | Random Forest RMSE | SVM RMSE |
|---|---:|---:|
| 5% | 5.5406 | 6.2648 |
| 10% | 5.5786 | 6.5502 |
| 20% | 7.3468 | 7.0441 |

Random Forest achieved lower RMSE values for the 5% and 10% test splits, while Support Vector Regression performed better for the 20% test split.

### Classification Results

| Test Split | Random Forest Accuracy | SVM Accuracy |
|---|---:|---:|
| 5% | 100.00% | 85.71% |
| 10% | 100.00% | 85.71% |
| 20% | 89.29% | 89.29% |

Random Forest achieved higher classification accuracy on smaller test splits. However, further validation is required to assess model generalisation and potential overfitting.

### Linear Regression Results

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 0.0503 |
| R² Score | 0.6006 |

The linear regression model explained approximately 60% of the variation in the target variable within the reported evaluation.

## Interactive Dashboard

An interactive energy analytics dashboard was developed using Streamlit to present analytical results and support cross-country data exploration.

The project also explored interactive visualisation and application development using Plotly Dash and Tkinter.

**[View Energy Analytics Dashboard](https://energycountry-4rhoqzg9movfs32wsa56za.streamlit.app/)**

## Python Programming and Optimisation

The project was implemented using structured Python programming techniques within Jupyter Notebook.

Programming and optimisation techniques included:

- Modular programming
- Reusable Python functions
- Vectorised operations
- Data aggregation and transformation
- Memory management
- CPU and execution time optimisation
- Code documentation
- Structured analytical workflows

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Data Visualisation | Matplotlib, Seaborn, Plotly |
| Dashboard Development | Streamlit, Dash |
| GUI Development | Tkinter |
| Missing Data Analysis | Missingno |
| Development Environment | Jupyter Notebook |
| Version Control | Git, GitHub |

## Key Findings

- Energy production and consumption patterns vary across the five selected countries.
- Fossil fuels remain important components of the energy mix.
- Renewable energy contributions have gradually increased, although development patterns differ between countries.
- Historical energy data can support the identification of energy dependencies and long-term trends.
- Machine learning models demonstrated potential for energy data prediction and classification.
- Interactive visualisations improved the accessibility and interpretation of complex energy datasets.

## Skills Demonstrated

- Data Analytics
- Data Cleaning and Preparation
- Exploratory Data Analysis
- Statistical Analysis
- Hypothesis Testing
- Machine Learning
- Predictive Analytics
- Comparative Data Analysis
- Data Visualisation
- Interactive Dashboard Development
- Python Programming
- Analytical Problem Solving

## Academic Context

**Programme:** MSc in Data Analytics

**Institution:** CCT College Dublin, Ireland

**Semester:** Semester 1

**Year:** 2025

**Modules:**

- Programming for Data Analytics
- Statistics for Data Analytics
- Machine Learning for Data Analysis
- Data Preparation and Visualisation

## Author

**Chantsalmaa Jamiyangarav**

MSc in Data Analytics | Graphic Design | Data Visualisation

## Disclaimer

This project was developed for academic and research purposes. The analysis and model results are based on historical energy data and the selected experimental methodology.
