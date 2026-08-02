# House Price Prediction using Linear Regression

## Objective

The objective of this project is to build a **Linear Regression** model to predict house prices based on various housing features. The project demonstrates the complete machine learning workflow, including data preprocessing, model training, evaluation, and interpretation of results.

## Dataset

* **Dataset Name:** House Price Prediction Dataset (Housing.csv)
* **Number of Records:** 545
* **Number of Features:** 13

### Features

* Area
* Bedrooms
* Bathrooms
* Stories
* Main Road
* Guest Room
* Basement
* Hot Water Heating
* Air Conditioning
* Parking
* Preferred Area
* Furnishing Status

### Target Variable

* Price

## Tools and Libraries

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

## Project Workflow

1. Imported the required Python libraries.
2. Loaded the housing dataset.
3. Checked dataset information and missing values.
4. Converted categorical variables into numerical values using one-hot encoding.
5. Split the dataset into training and testing sets.
6. Trained a Linear Regression model using `sklearn.linear_model.LinearRegression`.
7. Predicted house prices for the test dataset.
8. Evaluated model performance using:

   * Mean Absolute Error (MAE)
   * Mean Squared Error (MSE)
   * Root Mean Squared Error (RMSE)
   * R² Score
9. Visualized actual versus predicted house prices.
10. Interpreted the regression coefficients to understand feature importance.

## Model Evaluation Metrics

* **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted prices.
* **Mean Squared Error (MSE):** Measures the average squared prediction error.
* **Root Mean Squared Error (RMSE):** Represents the prediction error in the same unit as the target variable.
* **R² Score:** Indicates how well the model explains the variation in house prices. A value closer to 1 indicates better performance.

## Results

The Linear Regression model was successfully trained and tested on the House Price Prediction dataset. The evaluation metrics demonstrated that the model can effectively estimate house prices based on the available features. The Actual vs. Predicted Price plot showed that most predictions closely follow the ideal regression line, indicating reasonable predictive performance.

## Conclusion

This project successfully implemented a Linear Regression model for house price prediction using the Scikit-learn library. The model learned the relationship between housing characteristics and selling price, and its performance was assessed using standard regression metrics. This project provides a solid foundation for understanding regression analysis and predictive modeling in machine learning.

## Outcome

* Successfully preprocessed the dataset.
* Trained a Linear Regression model.
* Predicted house prices for unseen data.
* Evaluated model performance using MAE, MSE, RMSE, and R² Score.
* Visualized prediction results and interpreted regression coefficients.
