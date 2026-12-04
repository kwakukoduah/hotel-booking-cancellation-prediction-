
# Hotel Booking Cancellation Prediction

## Project Overview

This project was developed for the CMP6202 Artificial Intelligence and Machine Learning module at Birmingham City University.

The investigation compares supervised machine learning algorithms to predict whether a hotel reservation is likely to be cancelled.

## Dataset

Hotel Booking Demand Dataset

Source:
https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

The dataset contains 119,390 booking records and 32 original attributes. Following feature selection, 21 predictors were retained.

## Machine Learning Algorithms

- Majority-class baseline
- Logistic Regression
- Decision Tree
- Random Forest

## Techniques Implemented

- Exploratory data analysis
- Missing-value imputation
- One-hot encoding and standardisation
- Group-aware dataset splitting
- Hyperparameter tuning
- Stratified group cross-validation
- Classification threshold optimisation
- Permutation feature importance
- Interactive cancellation prediction system

## Software Requirements

- Python 3
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Ipywidgets

## How to Run the Project

1. Download the Jupyter notebook from this repository.
2. Open the notebook in Google Colab.
3. Download the Hotel Booking Demand dataset from the Kaggle link above.
4. Extract the hotel_bookings.csv file.
5. Run the first notebook cell and upload hotel_bookings.csv when prompted.
6. Run all remaining cells in order.
7. Review the evaluation results and use the interactive prediction system.

The notebook does not require access to a personal Google Drive account. Model files and experimental results are generated locally within the Colab environment.

## Final Model Performance

The optimised Decision Tree achieved the following results on the independent test dataset:

| Metric | Result |
|---|---|
| Accuracy | 81.73% |
| Precision | 74.38% |
| Recall | 78.16% |
| F1-score | 76.22% |
| ROC-AUC | 0.9034 |
| Classification threshold | 0.40 |

## Limitations

The dataset represents two Portuguese hotels between 2015 and 2017. Further investigation into potential information leakage, chronological validation and probability calibration is required before commercial deployment.

## Dataset Reference

Antonio, N., de Almeida, A. and Nunes, L. (2019).
Hotel booking demand datasets. Data in Brief, 22,
pp. 41–49.

https://doi.org/10.1016/j.dib.2018.11.126

## Generative AI Acknowledgement
ChatGPT was used as a supporting tool to assist with Python code development, debugging, understanding unfamiliar machine learning concepts and refining project documentation. AI-assisted code and written content were reviewed during project development.
