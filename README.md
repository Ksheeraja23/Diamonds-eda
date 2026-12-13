# Diamond Price Analysis | Exploratory Data Analysis

## Project Overview

This project explores the Kaggle Diamonds dataset using Python to understand diamond characteristics and investigate their relationships with price.

## Objectives

- Examine the structure and quality of the dataset.
- Investigate numerical and categorical distributions.
- Explore relationships between diamond characteristics and price.
- Identify correlations between numerical variables.
- Communicate key findings through data visualisations.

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
- The relationship between carat and price is positive and non-linear.
- Physical diamond dimensions are also strongly correlated with price.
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
