
# 😷 Face Mask Detection using CNN

## 📌 Project Overview

This project is a **Deep Learning-based Face Mask Detection system** that classifies images into two categories:

* **With Mask (1)**
* **Without Mask (0)**

A **Convolutional Neural Network (CNN)** is built using TensorFlow/Keras to automatically learn features from images and perform classification.

---

## 🎯 Objectives

* Detect whether a person is wearing a face mask or not
* Build and train a CNN model for image classification
* Evaluate model performance
* Create a simple predictive system for real-time image input

---

## 🛠️ Technologies Used

* Python
* NumPy
* Matplotlib
* OpenCV (cv2)
* PIL (Python Imaging Library)
* Scikit-learn
* TensorFlow / Keras

---

## 📂 Dataset Structure

The dataset is organized into two folders:

```
data/
│
├── with_mask/
│   ├── with_mask_1.jpg
│   ├── ...
│
├── without_mask/
    ├── without_mask_1.jpg
    ├── ...
```

---

## ⚙️ Workflow

### 1. Data Loading

* Load image file names using `os.listdir()`
* Count number of images in each class

### 2. Label Creation

* Assign labels:

  * `1` → With Mask
  * `0` → Without Mask

---

### 3. Image Preprocessing

* Resize images to **128 × 128**
* Convert images to NumPy arrays
* Normalize pixel values (divide by 255)

---

### 4. Train-Test Split

* Split dataset into:

  * Training set (80%)
  * Testing set (20%)

---

### 5. Model Building (CNN)

The model includes:

* Convolutional layers
* MaxPooling layers
* Fully connected layers

Loss Function:

```
sparse_categorical_crossentropy
```

Optimizer:

```
Adam
```

---

### 6. Model Training

* Train for **10 epochs**
* Use validation split to monitor performance

---

### 7. Evaluation

* Evaluate model on test data
* Output:

```
Test Accuracy
```

---

### 8. Visualization

* Plot:

  * Training vs Validation Accuracy
  * Training vs Validation Loss

---

### 9. Predictive System

User can input an image path:

```python
input_img_path = input("Enter the image path: ")
```

Steps:

* Read image using OpenCV
* Resize to (128,128)
* Normalize
* Predict using trained model



## 📊 Results

* Model achieves good accuracy on validation and test data
* Capable of distinguishing masked vs unmasked faces



