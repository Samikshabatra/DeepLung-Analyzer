# 🫁 DeepLung

### Explainable Pneumonia Detection using CNN, Autoencoder & Grad-CAM

---

## 🚀 Overview

**DeepLung** is an end-to-end deep learning system designed to detect pneumonia from chest X-ray images.
The system integrates multiple AI components to provide **accurate, interpretable, and clinically meaningful predictions**.

It combines:

* **YOLOv8** for lung region detection
* **Convolutional Autoencoder** for feature learning and anomaly scoring
* **CNN Classifier** for pneumonia detection
* **Grad-CAM** for explainable AI visualization

---

## 🧠 Key Features

* 🔍 Automated **lung region localization** using YOLO
* 🧬 **Feature extraction & anomaly detection** using Autoencoder
* 🧠 **Accurate classification** using CNN
* 🔥 **Explainable predictions** with Grad-CAM heatmaps
* 🖥️ Interactive **Gradio-based UI dashboard**
* 📊 Visual pipeline showing complete model workflow

---

## 🏗️ System Architecture

```
Input Chest X-ray
        ↓
YOLOv8 → Lung Detection
        ↓
Lung ROI
        ↓
Convolutional Autoencoder
        ↓
Latent Representation
        ↓
CNN Classifier → Prediction (Normal / Pneumonia)
        ↓
Grad-CAM → Heatmap Visualization

Parallel:
Autoencoder → Reconstruction → Error Map → Anomaly Score
```

---

## 📂 Project Structure

```
DeepLung/
│
├── notebook.ipynb           # Main implementation
├── model_weights/           # Saved trained models
├── sample_images/           # Example X-ray images
├── outputs/                 # Generated results
├── requirements.txt         # Dependencies
└── README.md                # Project documentation
```

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/DeepLung.git
cd DeepLung
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Open the notebook:

```bash
jupyter notebook notebook.ipynb
```

or run in **Google Colab**.

Run all cells to:

1. Load models
2. Perform inference
3. Launch the Gradio UI

---

## 🖥️ User Interface

The Gradio dashboard allows users to:

* Upload a chest X-ray image
* View YOLO lung detection with bounding box
* See cropped lung ROI
* Visualize autoencoder reconstruction
* View Grad-CAM heatmap
* Check anomaly score and prediction

---

## 📊 Output Example

* **Prediction:** Normal / Pneumonia
* **Confidence Score**
* **Anomaly Score (Reconstruction Error)**
* **Grad-CAM Heatmap**
* **YOLO Detection Visualization**

---

## 📈 Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

## 💡 Technologies Used

* Python
* PyTorch / TensorFlow
* YOLOv8
* OpenCV
* Gradio

---

## 🎯 Use Cases

* Medical image analysis
* Computer-aided diagnosis
* Healthcare AI systems
* Educational deep learning projects

---

## ⚠️ Note

This project is developed for **academic and research purposes only** and should not be used as a replacement for professional medical diagnosis.

---

## 🏆 Hackathon Submission

Developed as part of a Deep Learning Hackathon project demonstrating:

* CNN
* Autoencoder
* Explainable AI
* End-to-end deployment

---

## 👩‍💻 Author

**Samiksha Batra**
MSc AI & ML

---

## 🌟 Acknowledgements

* Kaggle Chest X-ray Dataset
* YOLOv8 by Ultralytics
* Grad-CAM research

---
