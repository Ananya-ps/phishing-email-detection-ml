# Phishing Email Detection Using NLP and Machine Learning

## Project Overview

This project aims to classify email messages as **Phishing** or **Legitimate** using Natural Language Processing (NLP) and Machine Learning algorithms.

The project applies text preprocessing techniques, converts email text into numerical features using TF-IDF, and trains multiple classification models to compare their performance.

## Objectives

- Detect phishing emails using machine learning.
- Apply NLP techniques for text preprocessing.
- Convert textual data into numerical representations using TF-IDF.
- Train and compare five classification algorithms.
- Predict the category of new email messages.

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- NLTK
- Scikit-learn
- Matplotlib

## Dataset

**Dataset:** Phishing Email Detection Dataset

- Text column: `Email Text`
- Target column: `Email Type`

The dataset contains email messages with their corresponding classification labels.

The dataset is not included in this repository. Refer to the original dataset source for access and usage terms.

## Project Workflow

1. Data loading and exploration
2. Handling missing values
3. Text preprocessing:
   - Lowercasing
   - URL replacement
   - Special character removal
   - Tokenization
   - Stopword removal
4. Train-test splitting
5. TF-IDF feature extraction
6. Model training
7. Model evaluation and comparison
8. Prediction on new email messages

## Machine Learning Algorithms

Five classification algorithms are used:

1. Naive Bayes
2. Logistic Regression
3. Decision Tree
4. Random Forest
5. Support Vector Machine (SVM)

## Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Making Predictions

The trained model can classify a new email message as phishing or legitimate using the same text preprocessing and TF-IDF transformation pipeline.

## How to Run

1. Download or clone this repository.
2. Obtain the dataset from its original source.
3. Open the notebook in Google Colab.
4. Upload the dataset to your Colab environment.
5. Run the notebook cells in order.

## Project Status

Machine learning model development and evaluation are implemented in the notebook. Further improvements may include a Streamlit web application and deployment.

## Author

**Ananya P. S.**

GitHub: https://github.com/Ananya-ps
