# Real-Time Facial Expression Recognition (FER)

A **Facial Expression Recognition System** built using a custom **Convolutional Neural Network (CNN)**

The application detects faces from a **Webcam** or **Uploaded Image** and automatically predicts human emotions

This project demonstrates how **Computer Vision** and **Deep Learning** can analyze facial expressions and classify emotions in real time

![Python](https://img.shields.io/badge/ProgrammingLanguage-Python-blue)
![TensorFlow](https://img.shields.io/badge/MachineLearning-TensorFlow%20%7C%20Keras-orange)
![NumPy](https://img.shields.io/badge/DataProcessing-NumPy%20%7C%20Pandas-purple)
![OpenCV](https://img.shields.io/badge/ComputerVision-OpenCV-pink)
![HaarCascade](https://img.shields.io/badge/FaceDetection-HaarCascade-success)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-yellow)
![Tkinter](https://img.shields.io/badge/InteractiveGUI-Tkinter%20%7C%20Pillow-red)

---

## Dataset

The model is trained on the **FER2013 dataset**, a widely used dataset for FER

**Dataset characteristics**

- Total images: **35,887**
- Image size: **48 × 48**
- Image type: **Grayscale**
- Number of classes: **7**

| Label | Emotion | Images |
|------|-------|-------|
| 0 | Angry 👿 | 4,953 |
| 1 | Disgust 🤢 | 547 |
| 2 | Fear 😱 | 5,121 |
| 3 | Happy 😊 | 8,989 |
| 4 | Sad 😔 | 6,077 |
| 5 | Surprise 😲 | 4,002 |
| 6 | Neutral 😐 | 6,198 |

⚠️ **Note:** The dataset is **imbalanced**  
For example, *Happy* contains significantly more samples than *Disgust*, which impacts model performance

---

## Model Architecture

<p align="center">
  <img src="assets/custom_cnn_model_141224_Architecture.png" width="600">
</p>

---

## Performance Evaluation

**Best performance**

- Happy
- Surprise
- Neutral

**Lower performance**

- Fear
- Disgust
- Angry

**Possible reasons**

- Visual similarity between emotions  
- Dataset imbalance

---

## Installation

### 1️⃣ Download this repository

Clone the repository or download the ZIP file from GitHub

### 2️⃣ Create virtual environment

```
python -m venv env
```

or

```
py -3.10 -m venv env
```

### 3️⃣ Activate virtual environment

Windows

```
env\Scripts\activate
```

MacOS / Linux

```
source env/bin/activate
```

### 4️⃣ Install dependencies

```
pip install -r requirements.txt
```

### 5️⃣ Run aplication

```
python src/deployment.py
```

**Controls:** Press **Q** to stop the webcam

---

## Demo

### Webcam

<p align="center">
  <img src="assets/webcam.gif" width="600">
</p>

Real-time facial expression detection using **webcam input**

### Upload Image

<p align="center">
  <img src="assets/uploadImage.gif" width="600">
</p>

Expression detection from **uploaded image**

## Future Improvements

- Handle dataset imbalance
- Apply data augmentation
- Use transfer learning models (ResNet, EfficientNet)
- Increase training data
- Improve performance on difficult emotion classes

## References

[1] Sharmila, A., Bhavya, B., Kavitha, K. V. N., & Mahalakshmi, P. (n.d.). Real-Time Detection of Facial Expressions Using k-NN, SVM, Ensemble classifier and Convolution Neural Networks (pp. 331-351). In Handbook of Artificial Intelligence in Biomedical Engineering (1st ed.). Apple Academic Press Inc.

[2] Géron, A. (2017). Hands-on machine learning with scikit-learn and tensorflow: Concepts, tools, and techniques for Building Intelligent Systems. O’Reilly.

## Author

**Yen Vu**

📧 Email: yen.vu.official@gmail.com

***⚠️ Note:*** *This project is for study purposes only*
