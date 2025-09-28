# Pneumonia Detection with Grad-CAM 🩺

A deep learning project that detects **Pneumonia from Chest X-ray images** using a Convolutional Neural Network (CNN) built in Keras/TensorFlow.
Includes **Grad-CAM visualizations** to highlight regions of the X-ray influencing the model's predictions.

---

## 🚀 Live Demo

* Interactive demo using **Streamlit**: Upload a chest X-ray → see prediction + Grad-CAM heatmap.
* [Hugging Face Spaces link](#) *(replace with your deployed app link)*

---

## 📂 Project Structure

```
pneumonia-detection-gradcam/
│── app.py             # Streamlit demo app
│── model/             # Saved trained model (.h5)
│── notebooks/         # Training & experimentation notebooks
│── static/            # Example Grad-CAM outputs / images
│── requirements.txt   # Python dependencies
│── README.md          # Project description
│── .gitignore         # Ignore cache & large files
```

---

## ⚡ Features

* Classifies chest X-rays as **Normal** or **Pneumonia**
* Provides **Grad-CAM heatmap overlays** for explainability
* Interactive web app using **Streamlit**
* Clean folder structure for easy navigation and deployment

---

## 🛠 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/YOUR_USERNAME/pneumonia-detection-gradcam.git
cd pneumonia-detection-gradcam
pip install -r requirements.txt
```

---

## ▶️ Run Locally

```bash
streamlit run app.py
```

---

## 📊 Example Output

* **Prediction:** Pneumonia / Normal
* **Grad-CAM Heatmap:** Highlights areas of the lungs that influenced the prediction

Example Grad-CAM visualization:
![Grad-CAM Example](static/gradcam_example.png)

---

## 📜 License

MIT License © 2025 Vedant Sawaleshwarkar

---
* Built an **interactive Streamlit demo** for real-time predictions
* Deployed a professional project portfolio for recruiters to test live
