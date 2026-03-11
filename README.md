# Support Vector Machine (SVM)

## Overview

Support Vector Machine (SVM) is a supervised machine learning algorithm used for both classification and regression tasks. The primary objective of SVM is to find the optimal hyperplane that maximizes the margin between different classes, leading to better generalization on unseen data.

This project demonstrates the implementation of:

* Support Vector Classifier (SVC)
* Support Vector Regressor (SVR)

using Python and Scikit-learn.

---

## Key Concepts

### Hyperplane

A decision boundary that separates different classes in the feature space.

### Support Vectors

Data points closest to the decision boundary that influence the position of the hyperplane.

### Margin

The distance between the hyperplane and the nearest data points from each class. SVM aims to maximize this margin.

### Kernel Trick

A technique used to transform non-linearly separable data into higher-dimensional space to make it linearly separable.

Common kernels:

* Linear Kernel
* Polynomial Kernel
* Radial Basis Function (RBF)

### Regularization Parameter (C)

Controls the trade-off between maximizing the margin and minimizing classification error.

### Gamma

Defines the influence of individual training samples in non-linear kernels such as RBF.

---

## Loss Function

### Hinge Loss (SVC)

Used for classification tasks.

L = max(0, 1 − y(wx + b))

It penalizes points that are misclassified or lie within the margin.

### Epsilon-Insensitive Loss (SVR)

Used for regression tasks.

L = max(0, |y − f(x)| − ε)

Errors within the epsilon margin are ignored, while deviations outside the margin are penalized.

---

## Implementation Steps

1. Import required libraries
2. Load or create dataset
3. Train the SVM model using Scikit-learn
4. Tune hyperparameters such as C, kernel, and gamma
5. Evaluate model performance
6. Visualize decision boundaries or regression results

---

## Libraries Used

* Python
* NumPy
* Matplotlib
* Scikit-learn

---

## Applications of SVM

* Text classification
* Image recognition
* Spam detection
* Medical diagnosis
* Fraud detection
* Stock price prediction

---

## Conclusion

Support Vector Machines are powerful algorithms capable of handling both linear and non-linear data using kernel functions. Their ability to maximize margin makes them effective for high-dimensional datasets and complex classification problems.
