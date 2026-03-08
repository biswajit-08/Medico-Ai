# Medico-Ai
# 🩺 Medico AI – X-Ray Disease Detection

## 📌 Overview

**Medico AI** is a medical artificial intelligence project designed to assist in **disease detection using medical images**.
This repository contains the **X-ray disease detection module**, which uses deep learning to classify chest X-ray images into medical categories such as **Normal** and **Pneumonia**.

The system leverages **transfer learning and convolutional neural networks** to analyze radiology images and provide automated predictions.

This project is part of the **Medico AI ecosystem**, where multiple AI models will be developed for different medical imaging tasks.

---

## 🎯 Project Goals

* Build AI models capable of analyzing medical images
* Demonstrate the use of deep learning in healthcare
* Create a modular platform where multiple medical AI models can be integrated
* Provide a foundation for future medical AI applications

---

## 🚀 Features

* Chest X-ray image classification
* Transfer learning with pretrained deep learning models
* Image preprocessing pipeline
* GPU training support using Google Colab
* Modular project structure for scalability
* Model inference for new X-ray images

---

## 🧠 Model Architecture

The project uses **transfer learning** with a pretrained convolutional neural network.

Model used:

* ResNet18

Transfer learning is used because:

* It significantly reduces training time
* Works well with smaller datasets
* Uses knowledge from large-scale image datasets

---

## 📂 Project Structure

```
Medico-AI/
│
├── dataset/
│   ├── train/
│   ├── val/
│   └── test/
│
├── notebooks/
│   └── training_colab.ipynb
│
├── src/
│   ├── data_loader.py
│   ├── model.py
│   ├── train.py
│   └── predict.py
│
├── models/
│   └── xray_model.pth
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## 📊 Dataset

The dataset used for training is obtained from Kaggle.

It contains **chest X-ray images** categorized into:

* Normal
* Pneumonia

Dataset layout:

```
dataset/
   train/
      normal/
      pneumonia/
   val/
      normal/
      pneumonia/
   test/
      normal/
      pneumonia/
```

---

## ⚙️ Installation

Clone the repository:

```
git clone https://github.com/biswajit-08/Medico-Ai.git
```

Navigate to the project directory:

```
cd Medico-Ai
```

Install dependencies:

```
pip install -r requirements.txt
```

---

## 🏋️ Training the Model

Run the training script:

```
python src/train.py
```

Training pipeline:

1. Load and preprocess X-ray images
2. Apply data transformations
3. Load pretrained CNN model
4. Train using backpropagation
5. Save trained model weights

---

## 🔍 Making Predictions

To run inference on a new X-ray image:

```
python src/predict.py --image path_to_xray_image
```

Example output:

```
Prediction: Pneumonia
Confidence: 0.92
```

---

## 📈 Results

| Metric    | Value    |
| --------- | -------- |
| Accuracy  | ~90%     |
| Model     | ResNet18 |
| Framework | PyTorch  |

---

## 🛠 Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Matplotlib
* Google Colab

---

## 🔮 Future Improvements

Future versions of **Medico AI** will include additional medical AI models such as:

* Brain tumor detection (MRI)
* Skin disease classification
* Diabetic retinopathy detection
* Lung disease detection
* Multi-model medical AI API

The long-term goal is to build
