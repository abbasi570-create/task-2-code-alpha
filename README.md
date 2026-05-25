# Task 2: Emotion Recognition from Speech

This repository contains a Deep Learning project developed for the CodeAlpha Internship that identifies human emotional states from voice and speech data.

## 🎯 Objective
To process audio signals, extract key acoustic frequencies, and accurately classify human emotions (e.g., Happy, Sad, Angry, Neutral) using a neural network.

## ⚙️ Features & Tech Stack
* **Language:** Python
* **Frameworks:** TensorFlow, Keras, Librosa (Audio Processing)
* **Feature Extraction:** Extracts **Mel-Frequency Cepstral Coefficients (MFCCs)** to capture the unique timbral elements of speech.
* **Model Architecture:** 2D Convolutional Neural Network (CNN) integrated with MaxPooling and Dropout layers to minimize overfitting.

## 🚀 How to Run on Google Colab
1. Open [Google Colab](https://google.com).
2. Install the necessary audio processing packages in the first cell:
   ```bash
   !pip install librosa tensorflow
   ```
3. Paste the code and run the notebook to build the pipeline, shape the features, and train the CNN model.
4.
