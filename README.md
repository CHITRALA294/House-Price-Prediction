# House Price Prediction Using Machine Learning

## Project Overview
This project focuses on predicting house prices using machine learning techniques. The objective is to analyze property features and build predictive models that can estimate house prices accurately.

## Dataset
Dataset: Housing Prices Dataset

The dataset contains 545 records and 13 features, including:
- Price
- Area
- Bedrooms
- Bathrooms
- Stories
- Parking
- Air Conditioning
- Furnishing Status
- Other property-related features

## Project Tasks

### 1. Data Exploration
- Loaded the dataset using Pandas
- Examined dataset structure
- Checked missing values and duplicates
- Identified target and feature variables

### 2. Data Preprocessing
- Removed duplicate records
- Encoded categorical variables
- Prepared data for machine learning models

### 3. Model Building
Implemented:
- Linear Regression
- Random Forest Regressor

### 4. Model Evaluation
Metrics Used:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

### Results

#### Linear Regression
- MAE: 970,043
- RMSE: 1,324,507
- R² Score: 0.653

#### Random Forest Regressor
- MAE: 1,021,546
- RMSE: 1,400,566
- R² Score: 0.612

Linear Regression performed better on this dataset.

## Visualizations
The project includes:
1. House Price Distribution Histogram
2. Correlation Heatmap
3. Price vs Area Scatter Plot

## Key Findings
- House area is the most important factor affecting price.
- Bathrooms significantly influence house value.
- Air conditioning and parking availability increase property prices.
- Larger houses generally have higher market value.

## Tools & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Structure

House-Price-Prediction/
│
├── analysis.ipynb
├── Housing.csv
├── summary.docx
└── charts/
    ├── correlation_heatmap.png
    ├── house_price_distribution.png
    └── price_vs_area.png

## Author
Akshitha Chitrala
