# House Pricing Project

## Overview
This project focuses on predicting house prices using machine learning techniques. The goal is to build a model that can accurately estimate property values based on various features. The project uses the Housing Prices Dataset from Kaggle, which contains 545 samples with 13 features including area, bedrooms, bathrooms, and various categorical features.

## Project Structure
- `house price prediction.ipynb` - Main Jupyter notebook containing data analysis, preprocessing, and model development

## Getting Started

### Prerequisites
- Python 3.x
- Jupyter Notebook
- Required libraries (install via pip):
  ```
  pandas
  numpy
  matplotlib
  seaborn
  torch
  scikit-learn
  kagglehub
  ```

### Installation
1. Clone or download this repository
2. Install required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn torch scikit-learn kagglehub
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open `house price prediction.ipynb` to begin analysis

## Dataset
The project uses the **Housing Prices Dataset** from Kaggle (yasserh/housing-prices-dataset), which includes:
- **545 samples** with **13 features**
- **Numerical features**: price, area, bedrooms, bathrooms, stories, parking
- **Categorical features**: mainroad, guestroom, basement, hotwaterheating, airconditioning, prefarea, furnishingstatus
- **Target variable**: price (house price in currency units)

## Project Workflow
1. **Data Loading** - Import and explore the dataset
2. **Exploratory Data Analysis (EDA)** - Understand data distributions and relationships
3. **Data Preprocessing** - Handle missing values, encode categorical variables, scale features
4. **Outlier Detection & Removal** - Identify and remove outliers to improve model performance
5. **Feature Engineering** - Create and select relevant features
6. **Dimensionality Reduction** - Apply PCA (Principal Component Analysis) for feature optimization
7. **Model Training** - Train neural network using PyTorch
8. **Model Evaluation** - Assess model performance using appropriate metrics
9. **Prediction** - Use the trained model for price predictions

## Key Features
- **Data Ingestion**: Automated dataset download using KaggleHub API
- **Exploratory Data Analysis**: Comprehensive data analysis with correlation analysis and feature importance ranking
- **Categorical Encoding**: LabelEncoder for transforming categorical variables (7 categorical features)
- **Outlier Detection & Removal**: IQR-based outlier detection and removal for price variable
- **Feature Scaling**: StandardScaler for normalizing both input features and target variable
- **Dimensionality Reduction**: PCA with 90% variance retention (reduces features from 12 to 10 principal components)
- **Neural Network**: PyTorch-based linear regression model with SGD optimizer
- **Model Training**: Training with 5000 epochs, train/validation split (90%/10%)
- **Loss Function**: Mean Squared Error (MSE) for model optimization
- **Performance Monitoring**: Real-time training and validation loss tracking

## License
This project is open source and available for educational purposes.

## Author
Created for house price prediction analysis and machine learning practice.
