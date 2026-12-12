# Linear Regression
# Overview
Linear Regression is a supervised learning method used to model the relationship between input features and a continuous numerical target.

It estimates coefficients that define a linear relationship between the inputs and the predicted output.
Simple Linear Regression
For one input feature:
\[
\hat{y} = mx + c
\]
where:
- \(x\) is the input.
- \(\hat{y}\) is the predicted output.
- \(m\) is the slope.
- \(c\) is the intercept.
The slope describes how the predicted output changes when the input increases by one unit.
Multiple Linear Regression
For multiple input features:
\[
\hat{y} = \beta_0 + \beta_1x_1 + \beta_2x_2 + \cdots + \beta_px_p
\]
Here, \(\beta_0\) is the intercept and the remaining coefficients describe the contribution of the input features in the linear model.
Matrix Representation
For a dataset containing multiple observations, the model can be written as:
\[
Y = X\beta + \epsilon
\]
where:
- \(Y\) is the vector of observed target values.
- \(X\) is the design matrix.
- \(\beta\) is the coefficient vector.
- \(\epsilon\) is the error vector.
The design matrix usually includes a column of ones to represent the intercept.
Least Squares
The least-squares method chooses coefficients that minimize the sum of squared residuals:
\[
J(\beta) = \sum_{i=1}^{m}(y_i-\hat{y}_i)^2
\]
In matrix form:
\[
J(\beta) = \|Y-X\beta\|_2^2
\]
When \(X^TX\) is invertible, the ordinary least-squares solution is:
\[
\beta = (X^TX)^{-1}X^TY
\]
In practice, numerical solvers such as QR decomposition or SVD are generally preferred to explicitly calculating a matrix inverse.
Python Exploration
This example studies the relationship between study hours and marks using a small illustrative dataset.
1. Import libraries and create data
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from sklearn.linear_model import LinearRegression

data = pd.DataFrame({
    "Hours": [1, 2, 3, 4, 5, 6, 7, 8],
    "Marks": [35, 40, 50, 55, 65, 70, 80, 85]
})

print(data)
2. Visualize the observations
plt.scatter(data["Hours"], data["Marks"])
plt.xlabel("Study Hours")
plt.ylabel("Marks")
plt.title("Study Hours vs Marks")
plt.grid(True)
plt.show()
3. Train a linear regression model
X = data[["Hours"]]
y = data["Marks"]

model = LinearRegression()
model.fit(X, y)

print("Slope:", model.coef_[0])
print("Intercept:", model.intercept_)
4. Make predictions
predictions = model.predict(X)

print("Predicted values:")
print(predictions)
5. Plot the fitted line
plt.scatter(X["Hours"], y, label="Observed data")
plt.plot(X["Hours"], predictions, color="red", label="Fitted line")

plt.xlabel("Study Hours")
plt.ylabel("Marks")
plt.title("Linear Regression")
plt.legend()
plt.grid(True)
plt.show()
6. Predict for a new input
new_data = pd.DataFrame({"Hours": [9]})
predicted_marks = model.predict(new_data)

print("Predicted marks for 9 study hours:", predicted_marks[0])
Evaluating a Regression Model
Common regression evaluation metrics include:
Mean Absolute Error (MAE)
\[
MAE = \frac{1}{m}\sum_{i=1}^{m}|y_i-\hat{y}_i|
\]
Mean Squared Error (MSE)
\[
MSE = \frac{1}{m}\sum_{i=1}^{m}(y_i-\hat{y}_i)^2
\]
Coefficient of Determination
\[
R^2 = 1 - \frac{\sum_i(y_i-\hat{y}_i)^2}{\sum_i(y_i-\bar{y})^2}
\]
These metrics describe different aspects of prediction error and model fit.
Key Takeaways
- Linear Regression models a linear relationship between features and a continuous target.
- The model can be represented using vectors and matrices.
- Least squares estimates coefficients by minimizing squared residuals.
- Matrix methods provide the mathematical foundation for fitting linear models.
- Model performance should be evaluated on data not used for training.
