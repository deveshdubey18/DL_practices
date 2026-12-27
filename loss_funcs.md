# Loss & Cost Functions (Beginner Notes)

## 1. Loss Function, Cost Function, and Difference

* **Loss Function:** Measures how wrong the model's prediction is for **one single** data point.
* **Cost Function:** Measures the average error of the model across the **entire dataset**.
* **Difference:** Loss is for **one** example; Cost is the **average** of all losses across the whole dataset.

---

## 2. Loss Functions for Regression

*(Used when predicting continuous numbers, like house prices or temperature.)*

* **MSE (Mean Squared Error):** Averages the squared difference between actual and predicted values, heavily punishing big mistakes.

* **MAE (Mean Absolute Error):** Averages the absolute (positive) difference between actual and predicted values, treating all mistakes equally.

* **Huber Loss:** Acts like MSE for small errors and like MAE for big errors to handle outliers smoothly.


---

## 3. Loss Functions for Classification

*(Used when predicting categories, like spam/not spam or cat/dog/bird.)*

* **Binary Cross-Entropy:** Measures the prediction error when there are only **two** possible classes (0 or 1).

* **Categorical Cross-Entropy:** Measures the prediction error when there are **more than two** possible classes.

---
