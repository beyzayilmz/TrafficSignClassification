# 🚦 Traffic Sign Classification with CNN & XGBoost

This project focuses on **multi-class traffic sign image classification** using deep learning and classical machine learning approaches. Two different models are implemented and compared in terms of performance.

---

## 📌 Project Overview

The objective of this project is to classify traffic sign images into multiple predefined categories using:

1. **Transfer Learning–based CNN (MobileNetV2)**
2. **Hybrid Model: MobileNetV2 Feature Extraction + XGBoost Classifier**

Both approaches are trained and evaluated on the same dataset, and their results are compared using standard classification metrics.

---

## 🧠 Problem Definition

Traffic sign recognition is a crucial component of intelligent transportation systems and autonomous driving.  
Accurate classification of traffic signs helps improve road safety and enables automated decision-making.

This task is formulated as a **multi-class image classification problem**.

---

## 📂 Dataset

- Traffic sign images collected from various online sources
- Multiple traffic sign classes
- Dataset split:
  - **Training set**
  - **Validation set**
  - **Test set**
- Images resized to **224×224**
- Normalization and basic preprocessing applied

---

## ⚙️ Technologies & Libraries

- Python
- Google Colab
- TensorFlow / Keras
- XGBoost
- Scikit-learn
- NumPy
- Matplotlib

---

## 🧪 Methodology

### 1️⃣ CNN Model – MobileNetV2

- Pre-trained **MobileNetV2** used as backbone
- Transfer learning applied
- Custom classification head added
- Softmax activation for multi-class output

**Advantages**
- Learns spatial features end-to-end
- Efficient and lightweight architecture
- Suitable for image-based tasks

---

### 2️⃣ Feature Extraction + XGBoost

- MobileNetV2 used only as a **feature extractor**
- Global Average Pooling layer outputs feature vectors
- Extracted features classified using **XGBoost**
- Multi-class objective function applied

**Advantages**
- Strong performance on structured features
- Reduced training time
- Robust to overfitting

---

## 📊 Evaluation Metrics

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

These metrics provide both overall and class-based performance analysis.

---

## 📈 Results & Comparison

- CNN model provides end-to-end learning capability
- XGBoost benefits from powerful tree-based classification
- Performance comparison highlights:
  - Generalization ability
  - Overfitting behavior
  - Class-wise prediction differences

Detailed results, confusion matrices, and classification reports are available in the notebook.

---

## ▶️ How to Run

1. Open the notebook in **Google Colab**
2. Mount Google Drive (if dataset is stored there)
3. Install required libraries
4. Run notebook cells sequentially
5. Observe training and evaluation outputs

---

## 📌 Conclusion

This project shows that:

- Transfer learning-based CNNs are highly effective for image classification
- Hybrid approaches combining deep features with classical ML models are competitive
- Model comparison helps understand performance trade-offs

The study provides a practical comparison for traffic sign recognition systems.

---

## 👩‍💻 Author

**Beyza**  
Computer Engineering Student  
Machine Learning & Computer Vision
