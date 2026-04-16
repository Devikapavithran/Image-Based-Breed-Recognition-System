# 🐄 Deep Learning for Automated Bovine & Bubaline Breed Recognition

An AI-powered mobile-ready system that identifies cattle and buffalo breeds from images using deep learning and computer vision.

---

## 📌 Overview

This project solves the problem of manual livestock breed identification by building an automated, accurate, and scalable deep learning pipeline. It uses object detection and classification models to identify breeds from real-world farm images.

The system is designed to work efficiently in practical environments such as farms, livestock markets, and rural areas.

---

## 🎯 Key Features

- 📸 Image-based breed identification
- 🧠 Deep Learning powered classification (CNN & Vision Transformer)
- 🎯 Object detection using YOLOv8
- ⚡ Real-time predictions (~780 ms latency)
- 📱 Mobile deployment using TensorFlow Lite
- 🌐 Works in low-resource / offline environments
- 📊 Confidence score output for predictions

---

## 🏗️ System Architecture

---

## 🛠️ Tech Stack

- **Languages:** Python, Dart (Flutter)
- **Frameworks:** PyTorch, TensorFlow Lite
- **Libraries:** OpenCV, NumPy, Scikit-learn
- **Models:** YOLOv8, EfficientNet-B3, Vision Transformer (ViT)
- **Deployment:** ONNX, TFLite
- **Tools:** Docker, TensorBoard

---

## 📂 Dataset

- 12,000+ images
- 23 breeds:
  - 15 Bovine (Gir, Sahiwal, Ongole, etc.)
  - 8 Bubaline (Murrah, Nili Ravi, etc.)
- Sources:
  - NBAGR dataset
  - Open repositories
  - Field data collection

---

## 🔍 Methodology

### 1. Data Preprocessing
- Resizing, normalization
- Data augmentation (flip, rotation, brightness)
- Noise removal

### 2. Object Detection
- YOLOv8 (fine-tuned)
- mAP@0.5: **93.4%**

### 3. Classification
- EfficientNet-B3 & Vision Transformer
- Final model: **ViT (Best Performance)**

---

## 📊 Results

| Model              | Accuracy |
|-------------------|----------|
| EfficientNet-B3   | 91.3%    |
| Vision Transformer| **95%**  |

- Top-5 Accuracy: 99.2%
- Real-world agreement with experts: **92%**

---

## 📱 Mobile Deployment

- Built using Flutter
- Integrated with TFLite models
- Works offline
- Average inference time: **~780 ms**

---

## 🧪 Testing

- Unit Testing: 84 test cases
- Cross-device performance validated
- Tested on real livestock environments

---

## ⚠️ Limitations

- Struggles with:
  - Poor image quality
  - Heavy occlusion
  - Visually similar breeds
- Limited support for crossbred animals

---

## 🔮 Future Scope

- 🎥 Real-time video detection
- 🐄 Multi-animal tracking
- 🏥 Disease detection integration
- ☁️ Cloud-based livestock analytics
- 🌍 Regional language & voice support

---

## 💡 Use Cases

- Farmers (breed identification)
- Veterinarians (field diagnosis support)
- Dairy industry (record management)
- Government (livestock census & subsidies)

---

## 📸 Sample Output

- Breed Name
- Confidence Score
- Image Preview


## 📬 Contact

**Devika S**  
📧 devikapavithran3002@gmail.com


## ⭐ Acknowledgements

- NBAGR (India)
- PyTorch & TensorFlow communities
- Ultralytics YOLO
