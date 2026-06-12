# Linear Regression from Scratch

## Summary
This project is the implementation of Linear Regression from scratch without using any of the frameworks. Only library used in matplotlib for visualization of data and best fit line.

## Features
- Linear Regression from scratch.
- Pandas based operations
- Gradient Descent
- Gradient Function to perfrorm gradient descent
- Best fit line plotting

## Dataset
This project uses a dataset with the following columsns:
- Years of Experience
- Salary

Where, the 'Years of Experience' is the independent variable (X) and 'Salary' is the dependent variable (y)

## Assumptions
The following are the assumptions made about the dataset before applying linear regression:

1. Linearity
2. Homoscedasticity (Equal Variance)
3. Normality of Residuals
4. No Multicollinearity

## Training Process
1. Load and preprocess the dataset.
2. Define the cost function
3. Define the gradient function
4. Define the gradient Descent
5. Find the final w (slope) and b (y-intercept) from the said gradient descent.
6. Plot the final/ best fit line

## Technologies used
- pandas
- matplotlib

## Learning Outcomes
Through this project, I gained practical experience as well as fundamental understanding in:
- Simple Linear Regression Fundamentals
- Gradient Descent and working of gradient descent
- Data exploration
- Best Fit Line
- Mathematical foundation of simple linear regression

## Future Improvements
- Create a reusable Linear Regression class with methods for training, prediction, and evaluation.
- Vectorize the cost and gradient calculations using NumPy to improve computational efficiency and reduce training time.
- Add support for multiple linear regression with multiple input features.
- Add regularization techniques (L1/Lasso and L2/Ridge) to reduce overfitting.