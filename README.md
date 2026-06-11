# ✋ Hand Gesture Recognition using Support Vector Machine (SVM)

## 📌 Overview

This project implements a Hand Gesture Recognition System using Machine Learning and Computer Vision techniques. The model is trained on hand gesture images and can classify different hand gestures such as Palm, Fist, Thumb, OK, Index, and more.

The project demonstrates image preprocessing, feature extraction, gesture classification, and real-time prediction concepts using Python and OpenCV.

Developed as part of my Machine Learning Internship at Prodigy InfoTech.

---

## 🚀 Features

- Hand Gesture Classification
- Image Preprocessing with OpenCV
- Support Vector Machine (SVM) Model
- Gesture Prediction from Images
- Dataset Visualization
- Model Evaluation using Accuracy Score
- Classification Report Generation

---

## 📂 Dataset

**Dataset Used:** LeapGestRecog Dataset

**Dataset Source:**  
https://www.kaggle.com/gti-upm/leapgestrecog

The dataset contains thousands of hand gesture images from multiple users.

### Gesture Classes

| Class | Gesture |
|---------|----------|
| 01 | Palm ✋ |
| 02 | L 👉 |
| 03 | Fist ✊ |
| 04 | Fist Moved 👊 |
| 05 | Thumb 👍 |
| 06 | Index ☝️ |
| 07 | OK 👌 |
| 08 | Palm Moved ✋ |
| 09 | C 🤏 |
| 10 | Down 👇 |

---

## 🛠️ Technologies Used

- Python
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

---

## 🧠 Machine Learning Algorithm

### Support Vector Machine (SVM)

Support Vector Machine (SVM) is a supervised machine learning algorithm used for classification tasks.

The model learns patterns from gesture images and predicts the correct gesture class for unseen images.

---



## 🔄 Project Workflow

### Step 1: Load Dataset

- Read gesture images from dataset folders
- Assign labels to each gesture

### Step 2: Image Preprocessing

- Convert images to grayscale
- Resize images to 64×64
- Flatten images into feature vectors

### Step 3: Data Preparation

- Create feature matrix
- Create target labels

### Step 4: Train-Test Split

- 80% Training Data
- 20% Testing Data

### Step 5: Train SVM Model

```python
model = SVC(kernel='linear')
```

### Step 6: Model Evaluation

Evaluate using:

- Accuracy Score
- Precision
- Recall
- F1-Score

### Step 7: Gesture Prediction

Predict hand gestures from unseen images.

---

## 📊 Sample Output

```text
Total Images Loaded: 2000

Training Model...

Accuracy: 95.30%
```

### Classification Report

```text
precision    recall    f1-score
```

Generated automatically after training.

---

## 🖼️ Dataset Visualization

The project displays one sample image from each gesture category before training the model.

Gesture examples include:

- Palm
- L
- Fist
- Fist Moved
- Thumb
- Index
- OK
- Palm Moved
- C
- Down

---

## 📈 Results

The trained SVM model successfully classifies hand gestures with high accuracy and demonstrates the effectiveness of machine learning for gesture recognition tasks.

---

## 💡 Future Improvements

- Real-Time Webcam Gesture Recognition
- Deep Learning using CNN
- MediaPipe Hand Landmark Detection
- Gesture-Based Computer Control
- Sign Language Recognition
- Web Application Deployment

---

## 📚 Learning Outcomes

Through this project, I learned:

- Computer Vision Fundamentals
- Image Preprocessing Techniques
- Support Vector Machines (SVM)
- Gesture Recognition Systems
- Machine Learning Model Evaluation
- Feature Extraction from Images

---

## 🙌 Acknowledgements

- LeapGestRecog Dataset
- OpenCV Documentation
- Scikit-learn Documentation
- Prodigy InfoTech Internship Program

---

---

⭐ If you found this project useful, consider giving it a Star on GitHub!
