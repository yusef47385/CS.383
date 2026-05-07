# License Plate Detection using CNN \& Image Processing

## 

## Abstract

This project implements an automated **License Plate Detection** system. By combining traditional **Digital Image Processing (DIP)**—specifically **Canny Edge Detection**—with a **Convolutional Neural Network (CNN)**, the system achieves high precision in locating vehicle plates. The preprocessing pipeline simplifies the visual data, allowing the model to focus on structural edges.

## 

## Introduction

Automatic Number Plate Recognition (ANPR) is essential for modern traffic management. This project explores how preprocessing images with **Gaussian Blurring** and **Canny Edge Detection** can significantly boost the performance of a deep learning regression model, especially when working with limited datasets.

## 

## Problem Definition

Object detection faces challenges like varying lighting and complex backgrounds. With a dataset of **433 images**, training a raw CNN poses an overfitting risk. The goal is to accurately predict the coordinates $(xmin, ymin, xmax, ymax)$ for the plate's bounding box.

## 

## Solution \& Methodology

1. **Preprocessing (DIP):**

   * **Grayscale \& Gaussian Blur:** To reduce noise.
   * **Canny Edge Detection:** To highlight rectangular plate boundaries.
2. **Model Architecture:**

   * A **CNN** with layers of 64 and 32 filters.
   * **Dropout (0.1)** and **Flatten** layers.
   * **Dense Output (4 units)** with **Sigmoid** activation for regression.
3. **Data Handling:**

   * Images resized to $224 \\times 224$.
   * Min-Max Normalization applied to pixels and coordinates.

## 

## Outputs

* **Training History:** Low Mean Squared Error (MSE) achieved over 50 epochs.
* **Visual Results:** Predicted (Green) vs. Ground Truth (Red) boxes show high accuracy on the test set.

## 

## Conclusion

Integrating DIP with Deep Learning proved highly effective. Canny Edge Detection acted as a powerful feature extractor that guided the CNN to focus on the most relevant structural information, resulting in a robust detection system.

