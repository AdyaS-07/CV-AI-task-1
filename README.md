# CV-AI-task-1

OBJECT RECOGNITION USING CNN:
A deep learning-based image classification project using Convolutional Neural Networks (CNNs) to classify:
* Pen
* Book
* Bottle
  
The model was developed using TensorFlow/Keras and trained in Google Colab.

PROJECT OVERVIEW:
A CNN model was trained to recognize and classify images into three categories:
* Pen
* Book
* Bottle
  
The model predicts the class of unseen images along with a confidence score.

TECHNOLOGIES USED:
* Python
* TensorFlow
* Keras
* Google Colab
* NumPy
* Matplotlib

(All images in the datasets were resized to 128 × 128 pixels before training.)

CNN Architecture
The model consists of:
* Input Layer (128 × 128 × 3)
* Conv2D Layers (16, 32, 64 filters)
* MaxPooling Layers
* Flatten Layer
* Dense Layer (128 neurons)
* Dropout Layer
* Softmax Output Layer

The CNN extracts visual features such as edges, shapes, and textures to classify images.

DATA PREPROCESSING
The following preprocessing techniques were applied:
* Image Resizing → 128 × 128
* Normalization → pixel values scaled from 0–255 to 0–1
* Data Augmentation (Horizontal Flip, Rotation, Zoom)
These methods improve model performance and reduce overfitting.

MODEL TRAINING:
The model was trained using:
* Optimizer: Adam
* Loss Function: Sparse Categorical Crossentropy
* Epochs: 10

RESULTS:
Training accuracy: 88.57%
Validation accuracy: 88.81%
Prediction: Book
Confidence: 99.01%


CONCLUSION:
This project demonstrates a multi-class image classification system using CNNs. The model was trained to classify Pen, Book, and Bottle images and achieved approximately 88% accuracy using TensorFlow and Keras.

AUTHOR:
Adyasha Sahani

