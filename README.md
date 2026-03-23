# Nuts vs Bolts Classification using CNN

## Overview

This project develops a Convolutional Neural Network (CNN) to classify grayscale images of nuts and bolts. The model is designed for integration into an Arduino based automated sorting system, where objects are classified and sorted in real time.

## Problem Statement

Manual sorting of mechanical components is inefficient and prone to errors. This project demonstrates how deep learning and computer vision can automate object classification in a practical engineering application.

## Dataset

* Grayscale images of nuts and bolts
* Images resized to 300 x 300 pixels
* Dataset split into training, validation, and test sets
* Data augmentation applied to improve generalization

## Methodology

* Image preprocessing (resizing, normalization)
* Data augmentation (horizontal flips, rotations, shifts, zoom)
* CNN architecture using TensorFlow and Keras
* Binary classification using sigmoid activation

## Model Architecture

* 3 convolutional layers with 32, 64, and 128 filters
* ReLU activation functions
* Max pooling layers
* Fully connected dense layers
* Sigmoid output layer for binary classification

## Results

* Accuracy: 90 percent
* Precision: 86 percent
* Recall: 98 percent
* F1 Score: 91 percent
* AUC: 97 percent

The model demonstrates strong generalization performance and effectively distinguishes between nuts and bolts.

## Tech Stack

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib

## Files

* `nuts_vs_bolts_cnn.ipynb` → model training and evaluation
* `nuts_vs_bolts_report.pdf` → detailed methodology and results

## Future Improvements

* Implement transfer learning (ResNet, MobileNet) for improved accuracy
* Optimize model for deployment on embedded systems
* Integrate real time inference with hardware (Arduino system)
