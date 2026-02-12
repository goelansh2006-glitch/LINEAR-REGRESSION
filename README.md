# LINEAR-REGRESSION
This project applies simple linear regression to predict employee salary based on years of experience. Using a clean dataset, the model is trained and evaluated with standard regression metrics and visualized to show the linear relationship between experience and salary.

This repository demonstrates the implementation of Simple Linear Regression to predict employee salaries based on their years of professional experience. The project uses a structured dataset containing two primary variables: Years of Experience (independent variable) and Salary (dependent variable). The objective is to understand the linear relationship between experience and salary and build a predictive model that can estimate salaries for unseen data.

The workflow begins with data loading and exploration, where the dataset is inspected for structure, missing values, and overall consistency. Since the dataset is clean and minimal, no extensive preprocessing is required. Exploratory analysis helps confirm that a positive linear relationship exists between experience and salary, making linear regression an appropriate choice.

The dataset is then split into training and testing sets to evaluate the model’s performance on unseen data. A Linear Regression model is trained using the training data, where the algorithm learns the optimal regression line by minimizing the error between actual and predicted salary values using the least squares method.

Once trained, the model is used to make predictions on the test set. Model performance is evaluated using regression metrics such as Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² score, which collectively measure prediction accuracy and goodness of fit. A high R² value indicates that years of experience explains a significant portion of the variance in salary.

Finally, the results are visualized using plots that compare actual data points with the regression line, providing an intuitive understanding of how well the model fits the data. This project highlights the simplicity, interpretability, and effectiveness of linear regression for solving real-world prediction problems.

Overall, this repository serves as a beginner-friendly introduction to linear regression, covering the complete machine learning pipeline—from data handling and model training to evaluation and visualization—using Python and standard data science libraries.
