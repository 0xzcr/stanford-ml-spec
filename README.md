# Machine Learning Specialization — Stanford Online

My worked solutions to the labs of **Course 1: Supervised Machine Learning: Regression and Classification** (Andrew Ng, Stanford Online / DeepLearning.AI), organised by week.

| Week | Lab | Topic |
|---|---|---|
| 1 | [02 Model Representation](course1/week1/02%20Model%20Representation.ipynb) | the linear model f(x) = wx + b |
| 1 | [03 Cost Function](course1/week1/03%20Cost%20Function%20(linear%20regression).ipynb) | squared-error cost for linear regression |
| 1 | [04 Gradient Descent](course1/week1/04%20Gradient%20Descent%20(linear%20regression).ipynb) | fitting w and b by gradient descent |
| 2 | [01 NumPy Vectorization](course1/week2/01%20NumPy%20Vectorization.ipynb) | vectors, matrices, and why vectorised code is faster |
| 2 | [02 Multiple Variable Regression](course1/week2/02%20Multiple%20Variable%20Regression.ipynb) | linear regression with many features |
| 2 | [03 Feature Scaling and Learning Rate](course1/week2/03%20Feature%20Scaling%20and%20Learning%20Rate.ipynb) | z-score normalisation, choosing α |
| 2 | [04 Feature Engineering](course1/week2/04%20Feature%20Engineering%20and%20Polynomial%20Regression.ipynb) | polynomial features |
| 2 | [05 Linear Regression with Scikit-learn](course1/week2/05%20Linear%20Regression%20with%20Scikit-learn.ipynb) | `SGDRegressor` with `StandardScaler` |
| 2 | [Assignment: Linear Regression](course1/week2/Assignment%20-%20Linear%20Regression.ipynb) | graded: restaurant profit by city population |
| 3 | [01 Classification](course1/week3/01%20Classification.ipynb) | why linear regression fails for classes |
| 3 | [02 Sigmoid Function](course1/week3/02%20Sigmoid%20Function.ipynb) | the logistic function |
| 3 | [03 Decision Boundary](course1/week3/03%20Decision%20Boundary.ipynb) | where the model switches class |
| 3 | [04 Logistic Loss](course1/week3/04%20Logistic%20Loss.ipynb) | why squared error doesn't suit logistic regression |
| 3 | [05 Cost Function](course1/week3/05%20Cost%20Function%20(logistic%20regression).ipynb) | logistic cost |
| 3 | [06 Gradient Descent](course1/week3/06%20Gradient%20Descent%20(logistic%20regression).ipynb) | gradient descent for logistic regression |
| 3 | [07 Logistic Regression with Scikit-learn](course1/week3/07%20Logistic%20Regression%20with%20Scikit-learn.ipynb) | `LogisticRegression` |
| 3 | [08 Overfitting](course1/week3/08%20Overfitting.ipynb) | bias vs variance |
| 3 | [09 Regularization](course1/week3/09%20Regularization.ipynb) | L2-regularised cost and gradients |

[practice/](practice/) has NumPy and Python warm-ups.

## Running the labs

The notebooks keep their saved outputs, so they read fine on GitHub. To re-run one, put the course's helper files next to it. These are `lab_utils_common.py`, `lab_utils_uni.py`, `lab_utils_multi.py`, the `plt_*.py` plotting helpers, and, for the assignment, `utils.py` and `public_tests.py`. They are course material and aren't redistributed here. The NumPy and model-representation labs need only `numpy` and `matplotlib`.
