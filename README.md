# MNIST Digit Classification using RNN

## 📌 Overview
This project uses a Recurrent Neural Network (RNN) to classify handwritten digits from the MNIST dataset. While CNNs are the standard for image tasks, this project demonstrates how RNNs can process sequential pixel data for digit recognition.

## 📂 Dataset
- **Name**: MNIST  
- **Size**: 70,000 grayscale images (28×28 pixels)  
- **Classes**: 10 digits (0–9)  
- **Split**: 60,000 training + 10,000 test images  

## ⚙️ Tech Stack
- **Language**: Python  
- **Libraries**: NumPy, TensorFlow/Keras, Matplotlib, Seaborn  

## 🚀 Project Workflow
1. Load and preprocess MNIST dataset  
2. Reshape images into sequences for RNN input  
3. Build RNN model (LSTM/GRU layers)  
4. Train and validate the model  
5. Evaluate accuracy on test data  

## 📊 Results
- Training and validation accuracy/loss curves  
- Final test accuracy reported  
- Insights on RNN performance compared to CNN  

## 🛠️ Installation & Usage
```bash
git clone <repo-url>
cd <repo-name>
pip install -r requirements.txt
python main.py
