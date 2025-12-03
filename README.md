Kindle Bestseller Prediction – Logistic Regression
This project uses logistic regression to predict whether a Kindle book is a bestseller using the Amazon Kindle Books Dataset (2023).

1. Goal
Build an interpretable binary classifier that estimates the probability a book is a bestseller based on features such as ratings, number of reviews, price, and other metadata.

2. Dataset
Source: Amazon Kindle Books Dataset (2023), Kaggle
(130k+ books with title, author, rating, reviews, price, etc.)
Source:
Amazon Kindle Books Dataset (2023), Kaggle
https://www.kaggle.com/datasets/asaniczka/amazon-kindle-books-dataset-2023-130k-books 
A binary target is defined to represent bestseller status (e.g., based on review count, ratings, or a provided flag).

3. Methods
The notebook:

part2_logistic_regression.ipynb

covers:

Data loading and cleaning.
Feature selection and encoding (numeric and categorical).
Train–test split and model training (scikit-learn LogisticRegression).
Model evaluation (accuracy and other metrics).
Interpretation of coefficients (which features push a book toward/away from bestseller status).
Brief discussion of assumptions and limitations.

 4.  How to Run the Notebook
Install Python 3 and create a virtual environment (optional but recommended).
Install required packages (typical stack):
pip install pandas numpy scikit-learn matplotlib seaborn
Place the dataset file (CSV) in the same folder or update the path in the data loading cell.

Open the notebook:
jupyter notebook part2_logistic_regression.ipynb
Run cells sequentially from top to bottom

5.Download the dataset from Kaggle and update the file path in the notebook if needed.
Open and run part2_logistic_regression.ipynb top to bottom.

6. Limitations
“Bestseller” is derived and may not match Amazon’s exact definition.
Logistic regression is linear; complex nonlinear patterns may not be fully captured.
Results depend on data quality and feature choices.
