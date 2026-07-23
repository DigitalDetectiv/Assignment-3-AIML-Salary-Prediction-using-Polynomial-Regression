# Salary Prediction using Polynomial Regression

## Student Details

* **Name:** Sneha Shaji
* **Registration Number:** 23BCY10024
* **Application Number (Enrollment Number):** IN26011507
* **Batch:** 2B
* **University:** VIT Bhopal University
* **Program:** B.Tech Computer Science and Engineering

---

## Objective

The objective of this assignment is to develop a **Polynomial Regression** model to predict employee salaries based on their position level. Since the relationship between position level and salary is non-linear, Polynomial Regression is used to achieve better prediction accuracy than a simple Linear Regression model.

---

## Dataset

**Position Salaries Dataset**

**Kaggle Dataset:**
https://www.kaggle.com/datasets/akram24/position-salaries

> **Note:** The dataset is not included in this repository. Please download it from the Kaggle link above.

---

## Libraries Used

* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---

## Methodology

1. Loaded the dataset using Pandas.
2. Explored the dataset by displaying the first five records.
3. Identified the input feature and target variable.
4. Checked dataset information and summary statistics.
5. Checked for missing values.
6. Selected the input feature (**Level**) and target variable (**Salary**).
7. Split the dataset into **80% training** and **20% testing** data.
8. Applied **Polynomial Features (Degree = 3)**.
9. Trained a Polynomial Regression model using Linear Regression.
10. Predicted salaries for the test dataset.
11. Evaluated the model using:

    * Mean Absolute Error (MAE)
    * Mean Squared Error (MSE)
    * R² Score
12. Visualized the results using a scatter plot and the Polynomial Regression curve.

---

## Results

The Polynomial Regression model successfully captured the non-linear relationship between employee position level and salary. The evaluation metrics showed low prediction error and a high **R² score**, indicating strong predictive performance. The regression curve closely followed the original data points, demonstrating a significantly better fit than a simple Linear Regression model.

---

## Conclusion

Polynomial Regression proved to be an effective technique for predicting employee salaries based on position level. Unlike Linear Regression, which assumes a straight-line relationship between variables, Polynomial Regression models curved relationships by introducing higher-degree features. This makes it well-suited for datasets where the target variable changes non-linearly. For the Position Salaries dataset, the model accurately captured the rapid increase in salary at higher position levels, resulting in improved prediction accuracy and a better overall fit.

---

## Repository Structure

```text
Assignment-3/
├── Assignment-3.ipynb
└── README.md
```
