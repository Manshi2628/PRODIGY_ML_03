# PRODIGY_ML_03
Implement a support vector machine (SVM) to classify images of cats and dogs from the Kaggle dataset.

Project Overview

This project classifies images of cats and dogs using Support Vector Machines (SVM) with Histogram of Oriented Gradients (HOG) features.
It can predict single images or multiple images at once and provides model performance metrics.

Features

Extracts HOG features from images for better representation.

Uses SVM for robust binary classification.

Predicts single images .

Shows accuracy, confusion matrix, and classification report.


Requirements

Python 3.8+

Libraries: numpy, opencv-python, scikit-image, scikit-learn, matplotlib, seaborn, pandas

How to Use

Train the SVM model on HOG features extracted from cat and dog images.

Evaluate the model using test data to check accuracy and classification report.

Predict single images,

Folder Structure
project/
│
├─ train/
│   ├─ cats/
    └─ dogs/


Results

Shows model accuracy, confusion matrix, and classification report.

Predictions for multiple images can be saved in CSV for analysis.

Notes

Images should be in proper formats (jpg, png).

HOG features are extracted from grayscale images internally.

The SVM model works only with HOG feature vectors.

