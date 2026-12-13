# Diamond Price Analysis | Exploratory Data Analysis

## Project Overview

This project explores the Kaggle Diamonds dataset using Python to understand diamond characteristics and investigate their relationships with price.

## Objectives

- Examine the structure and quality of the dataset.
- Investigate numerical and categorical distributions.
- Explore relationships between diamond characteristics and price.
- Identify correlations between numerical variables.
- Communicate key findings through data visualisations.

## Methodology

The project follows a structured exploratory data analysis workflow:

1. Data inspection: Examined dataset dimensions, data types and completeness.
2. Data cleaning: Investigated duplicate records, zero dimensions and unusual measurements.
3. Univariate analysis: Used count plots and histograms to understand variable distributions.
4. Bivariate analysis: Explored relationships between diamond characteristics and price using scatter plots and box plots.
5. Correlation analysis: Examined linear relationships between numerical variables using a correlation heatmap.
6. Multivariate analysis: Visualised carat and price relationships across different cut categories.

## Dataset

The dataset contains 53,940 diamond records and 10 features, including carat, cut, colour, clarity, dimensions and price.

Source: [Kaggle Diamonds Dataset](https://www.kaggle.com/datasets/shivam2503/diamonds)

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Key Findings

- Carat has a strong positive correlation with price (0.92).
  <img width="615" height="423" alt="Screenshot 2026-12-13 152010" src="https://github.com/user-attachments/assets/9c2a9753-239b-4b20-bd0a-95b9bdab1ea7" />

- The relationship between carat and price is positive and non-linear.
  <img width="638" height="224" alt="Screenshot 2026-12-13 152406" src="https://github.com/user-attachments/assets/b02504e3-573d-4c39-944d-d5be17c41a2d" />

- Physical diamond dimensions are also strongly correlated with price.
  <img width="608" height="416" alt="Screenshot 2026-12-13 152100" src="https://github.com/user-attachments/assets/6046bd01-109c-4115-8cf1-d2ce1de1f802" />

- Depth and table have weak linear correlations with price.
- Price varies across cut, colour and clarity categories.

## Data Cleaning

The analysis identified 23 records with zero or unusually large dimension measurements. These were excluded from a separate cleaned DataFrame.

The original dataset contained 146 duplicate rows, which were retained rather than automatically removed.

## Project Structure

- `Diamonds.ipynb` – Jupyter Notebook containing the EDA, code and visualisations.
- `README.md` – Project overview and key findings.

## Conclusion

The analysis highlights the strong relationship between carat weight and diamond price, while demonstrating that multiple diamond characteristics contribute to price variation.
