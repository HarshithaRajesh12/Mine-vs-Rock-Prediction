# Mine vs Rock Prediction using Machine Learning

## Overview
This project focuses on building a Machine Learning model to classify underwater objects as either **Rock (R)** or **Mine (M)** using SONAR signal data.

SONAR (Sound Navigation and Ranging) technology is widely used in naval operations and underwater exploration. The goal of this project is to develop a predictive model that can automatically distinguish between rocks and mines based on acoustic signal features.

## Dataset
The project uses the SONAR dataset, where:
- Each sample contains 60 numerical features representing sonar signal strengths.
- The target variable indicates whether the object is a Rock (R) or Mine (M).

## Model Used
- Logistic Regression (Binary Classification)
- Train-Test Split with stratification
- Accuracy evaluation on both training and testing data

## Workflow
1. Import required libraries (NumPy, Pandas, Scikit-learn)
2. Load SONAR dataset
3. Perform data exploration and preprocessing
4. Split data into training and testing sets
5. Train Logistic Regression model
6. Evaluate model accuracy
7. Predict on new input data

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Result
The trained Logistic Regression model successfully classifies SONAR signals into Rock or Mine categories with good accuracy.

## Note
This project is designed to run in Google Colab environment.
