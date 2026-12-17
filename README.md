# 🏠 House Price Prediction Using Linear Regression

## 📌 Project Overview
This project aims to develop a Machine Learning application that predicts house prices based on property features using Python and Linear Regression.

The model estimates house prices in lakhs by considering factors such as area, number of bedrooms, bathrooms, house age, and distance from the city.

## 🎯 Objectives
- Understand and analyze the house price dataset.
- Perform data preprocessing and cleaning.
- Conduct Exploratory Data Analysis (EDA).
- Select important features for prediction.
- Build a Multiple Linear Regression model.
- Evaluate model performance.
- Predict house prices based on user input.

## 🛠️ Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning

## 📂 Dataset Description

The dataset contains the following columns:

| Feature | Description |
|---|---|
| Area_sqft | House area in square feet |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Age_years | Age of the house |
| Distance_to_city_km | Distance from the city |
| Price_lakhs | House price in lakhs |

## ⚙️ Project Implementation

### Part 1: Dataset Understanding
- Loaded the CSV dataset using Pandas.
- Displayed the first five records.
- Checked dataset shape and data types.

### Part 2: Data Preprocessing
- Checked missing values.
- Identified duplicate records.
- Checked potential outliers.
- Performed data cleaning.
- Saved the cleaned dataset.

### Part 3: Exploratory Data Analysis
- Calculated mean, median, and standard deviation.
- Analyzed house price distribution.
- Created histogram and scatter plots.
- Generated a correlation heatmap.

### Part 4: Feature Selection
- Selected independent variables (X).
- Selected dependent variable (Y).
- Analyzed relationships between features and house prices.

### Part 5: Model Building
- Split the dataset into 80% training and 20% testing.
- Imported Linear Regression from Scikit-learn.
- Trained the machine learning model.
- Predicted house prices.

### Part 6: Model Evaluation
Evaluated the model using:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

### Part 7: User-Based Prediction
- Accepted property details from the user.
- Predicted the estimated house price.
- Displayed the result in lakhs.

## 📊 Key Findings

Based on the dataset correlation analysis:

1. Area has a strong positive relationship with house price.
2. Number of bedrooms has a positive relationship with house price.
3. Number of bathrooms also has a positive relationship with house price.
4. House age has a negative relationship with house price.
5. Distance from the city has a negative relationship with house price.

## 📁 Project Deliverables

- House_Price_Prediction_Linear_Regression.ipynb
- cleaned_houses.csv
- house_price_dashboard.png
- project_report.txt

## 🚀 How to Run the Project

1. Download or clone this GitHub repository.
2. Open Google Colab.
3. Upload the Jupyter Notebook.
4. Upload the required CSV dataset.
5. Run all cells from top to bottom.
6. Enter house details to obtain a predicted price.

## 📈 Conclusion

This project demonstrates how Machine Learning can be used to predict house prices using Multiple Linear Regression.

Through data preprocessing, exploratory data analysis, feature selection, model training, and evaluation, the project provides an understanding of the complete Machine Learning workflow.

## 👩‍💻 Developed By

**M. Logaramya**

BE Computer Science and Engineering 

Project Status: Completed model development and initial data analysis.
