# AI-Driven-Weather-Recognition-System
## 🎯 Objective
The primary objective of this project is to perform image classification to predict category of weather condition as well as leveraging pre-trained models such as VGG19, ResNet50, and Mobilenet. These models are trained to categorize images into classes, offering a versatile solution for various image processing tasks.

## 🖼️ Dataset
The dataset used for this project comprises images scattered across different conditions.

(https://www.kaggle.com/datasets/vijaygiitk/multiclass-weather-dataset/data)

## 🧾 Description
This project utilizes a VGG19, ResNet50, Custom CNN and Mobilenet for image classification. The chosen model are tailored to capture specific features of the dataset and models leverage transfer learning, enhancing the model's ability to generalize across diverse images.

## 🧮 What I Had Done
**---> Data Preprocessing:***

Resizing images to match the input size of the models (e.g.,180*180 pixels).
Normalization of pixel values to the range [0, 1].
Refering to dataset to find different paramters

##Model Architectures:

VGG19: Leveraging the pre-trained VGG19 architecture.
ResNet50: Utilizing the pre-trained ResNet50 architecture.
MobileNetV2: Leveraging the powerful mobilenet model.
Model Training:

Training the models over the image dataset across 5 different classes
Evaluating the models on the validation set to monitor performance.
Save Models: Saving the trained models for future use and predictions.

## 📚 Libraries Needed
TensorFlow
Matplotlib
Numpy
Scikit-learn

Model Performance based on Accuracy Scores
Model	          Accuracy
MobilenetV2      74%
ResNet50         90%
Custom CNN	     76%
VGG19	           87.25%

The project successfully applies multiple deep learning models for classifying weather images into five categories, achieving reliable performance on training and validation data. ResNet50 outperformed other models with 90% accuracy, whereas MobileNetV2 achieved 74% accuracy. This work demonstrates the applicability of deep learning for weather recognition, contributing to safer decision-making in challenging environmental conditions.
