Data Pipeline Development – Cafe Sales Dataset

📌 Project Overview

This project focuses on building an automated data preprocessing and transformation pipeline using Pandas and Scikit-learn. The goal is to convert raw, dirty cafe sales data into a clean, structured, and machine-learning-ready format.

The project demonstrates how real-world data is handled through an ETL (Extract, Transform, Load) workflow using a reusable and automated pipeline.

🎯 Project Aim

To create a pipeline for data preprocessing, transformation, and loading using tools like Pandas and Scikit-learn, and automate the ETL process using a Python script or Jupyter Notebook.

📂 Dataset

Cafe Sales – Dirty Data for Cleaning Training (Kaggle)

The dataset contains common real-world data issues such as:

Missing values

Categorical and numerical features

Duplicate records

This makes it ideal for practicing data preprocessing and pipeline development.

🛠️ Tools & Technologies Used

Python

Pandas

NumPy

Scikit-learn

Jupyter Notebook

🔄 Project Workflow

Load raw dataset using Pandas (Extract)

Perform Exploratory Data Analysis (EDA)

Handle missing values and remove duplicates

Create a new feature Total_Sales using price and quantity

Remove identifier columns not useful for prediction

Separate features (X) and target variable (y)

Identify numerical and categorical features

Apply scaling to numerical features and encoding to categorical features

Combine transformations using ColumnTransformer

Build an automated preprocessing pipeline

Execute the pipeline and save the processed dataset (Load)

⚙️ Key Concepts Implemented

Data Cleaning

Feature Engineering

Encoding and Scaling

ColumnTransformer

Scikit-learn Pipeline

ETL Automation
