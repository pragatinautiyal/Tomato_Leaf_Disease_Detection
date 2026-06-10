# Tomato Leaf Disease Prediction Using EfficientNet and SVM

## Overview

This project focuses on tomato leaf disease classification using a hybrid deep learning and machine learning approach. The system combines **EfficientNet B0** for feature extraction and a **Support Vector Machine (SVM)** classifier for disease prediction.

The model is trained on the **PlantVillage Tomato Disease Dataset**, containing multiple categories of tomato plant diseases and healthy leaf samples. The objective of this project is to support early disease identification in crops, enabling timely intervention and reducing agricultural losses.

---

## Objectives

* Classify tomato leaf diseases automatically using image-based analysis.
* Improve prediction performance using a hybrid **EfficientNet B0 + SVM** architecture.
* Perform data preprocessing and cleaning to enhance model accuracy.
* Develop a scalable and efficient disease classification pipeline.

---

## Disease Categories

The model classifies tomato leaves into the following **10 categories**:

1. Tomato Healthy
2. Tomato Late Blight
3. Tomato Early Blight
4. Tomato Septoria Leaf Spot
5. Tomato Bacterial Spot
6. Tomato Yellow Leaf Curl Virus
7. Tomato Mosaic Virus
8. Tomato Leaf Mold
9. Tomato Spider Mites (Two-Spotted Spider Mite)
10. Tomato Target Spot

---

## Technologies Used

* Python
* TensorFlow / Keras
* EfficientNet B0
* Scikit-Learn
* Support Vector Machine (SVM)
* NumPy
* Matplotlib
* OpenCV
* Jupyter Notebook

---

## Methodology

### 1. Dataset Collection

Tomato leaf images were collected from the **PlantVillage Dataset**.

### 2. Data Cleaning and Preprocessing

* Data cleaning and organization
* Handling class imbalance
* Image resizing and normalization

### 3. Feature Extraction Using EfficientNet B0

EfficientNet B0 was used as a pretrained deep learning model to extract meaningful image features.

### 4. Classification Using SVM

The extracted deep features were provided to an **SVM classifier** for final disease classification.

### 5. Model Evaluation

The performance of the model was evaluated using classification metrics and accuracy measures.

---

## Dataset

**Dataset Used:** PlantVillage Tomato Disease Dataset

**Dataset Link:**
https://www.kaggle.com/datasets/emmarex/plantdisease

---

## Project Structure

```text
Tomato-Leaf-Disease-Prediction/
│── 10category_dataclean.ipynb
│── model_train_10_category.ipynb
│── svm_tomato_disease_classifier_10class.pkl
│── README.md
```

---

## Installation and Usage

### Clone the Repository

```bash
git clone <your-github-repository-link>
cd Tomato-Leaf-Disease-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

1. Execute `10category_dataclean.ipynb` for data preprocessing and cleaning.
2. Execute `model_train_10_category.ipynb` for model training and evaluation.

---

## Model Information

This project follows a hybrid architecture:

* **EfficientNet B0** — Feature Extraction
* **Support Vector Machine (SVM)** — Disease Classification

### Note on Model Files

The trained **EfficientNet B0 model file was not uploaded to GitHub due to file size limitations**.

However, the trained **SVM classifier model (`svm_tomato_disease_classifier_10class.pkl`) has been included in this repository** for inference and classification purposes.

---

## Results

The model demonstrated strong performance in identifying tomato leaf diseases using deep feature extraction combined with machine learning classification.

(Add performance metrics, confusion matrix, and accuracy here.)

---

## Future Scope

* Web-based deployment for disease prediction
* Real-time leaf disease detection using mobile camera input
* Integration with agricultural advisory systems
* Extension to additional crop diseases

---
