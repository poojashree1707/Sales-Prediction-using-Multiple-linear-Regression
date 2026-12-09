## Multiple Linear Regression – Superstore Sales Prediction

### Project Overview

This project implements a **Multiple Linear Regression Machine Learning model** using the Superstore dataset to predict sales values.

The project focuses on data exploration, understanding dataset characteristics, splitting data into training and testing sets, building a regression model, and comparing actual sales with predicted sales.

### Objectives

- Understand and explore the Superstore dataset.
- Perform basic data analysis.
- Apply Multiple Linear Regression.
- Train the model using training data.
- Predict sales using testing data.
- Compare actual and predicted sales values.
- Visualize prediction results using a scatter plot.

### Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- VS Code
- Jupyter Notebook (if applicable)

### Dataset Information
* Dataset: Superstore Dataset Final
* Source: Kaggle
* Dataset Link: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
  
The dataset contains sales-related information used for building and testing the regression model.

### Project Workflow

### 1. Data Exploration

Performed basic dataset exploration using Pandas:

- `head()` – Displays the first five rows.
- `describe()` – Provides statistical information about numerical columns.
- `shape` – Displays the number of rows and columns.

### 2. Train-Test Split

Split the dataset into training and testing data using Scikit-learn.

- Training data: 80%
- Testing data: 20%
- Random state: 42

### 3. Model Creation

Created a Multiple Linear Regression model using:

`LinearRegression()`

### 4. Model Training and Prediction

The model is trained using the training dataset and used to predict sales values from the testing dataset.

### 5. Actual vs Predicted Comparison

Created a Pandas DataFrame to compare the actual sales values with the predicted sales values.

### 6. Data Visualization

Used Matplotlib to create a scatter plot comparing actual sales and predicted sales.

**Graph:** Actual vs Predicted Sales

- X-axis: Actual Sales
- Y-axis: Predicted Sales
- Blue dots: Predicted values

### Key Learnings

- Understanding dataset structure and statistical information.
- Working with Pandas DataFrames.
- Splitting datasets into training and testing sets.
- Implementing Multiple Linear Regression.
- Generating predictions using a trained model.
- Comparing actual and predicted values.
- Visualizing regression results.

### Conclusion

This project helped me understand the implementation of Multiple Linear Regression using Python and Scikit-learn. It provided practical experience in data exploration, model building, sales prediction, and visualization using the Superstore dataset.
