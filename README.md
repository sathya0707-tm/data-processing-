California Housing Dataset – Data Preprocessing
📌 Project Overview

This project focuses on data preprocessing using the California Housing Dataset. The main objective is to clean and prepare raw housing data for machine learning by handling missing values, encoding categorical variables, scaling numerical features, and splitting the dataset into training and testing sets.

🎯 Objectives
Handle missing values in the dataset.
Convert categorical text columns into numerical values using One-Hot Encoding.
Scale numerical features using StandardScaler.
Split the dataset into 80% training data and 20% testing data.
Identify five important features that may influence house prices.
📂 Dataset Information
Dataset: California Housing Prices
Source: Kaggle
Total Records: 20,640
Total Columns: 10
Target Variable: median_house_value

Dataset link: https://www.kaggle.com/datasets/camnugent/california-housing-prices

🛠️ Technologies Used
Python
Google Colab
Pandas
NumPy
Scikit-learn
Matplotlib (optional for visualization)
⚙️ Data Preprocessing Steps
1. Handling Missing Values

Checked missing values using isnull().sum() and replaced missing numerical values using median imputation.

2. Categorical Encoding

Applied One-Hot Encoding to the ocean_proximity column to convert text categories into numerical columns.

3. Feature Scaling

Used StandardScaler to standardize numerical features so that they have approximately zero mean and unit variance.

4. Train-Test Split

Divided the dataset into:

80% Training Data – 16,512 records
20% Testing Data – 4,128 records

A random state of 42 was used to ensure reproducibility.



Project Type: Internship Assignment
Domain: Data Science and Machine Learning
Task: Data Cleaning and Preprocessing
