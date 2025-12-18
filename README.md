# 👶 Baby Cry Detection System (Desktop & ESP32)

A machine learning–based audio classification system that detects baby cry sounds using MFCC features.  
The project includes **two deployment paths**:  
- a **high-accuracy desktop/mobile model**, and  
- an **optimized INT8 model for ESP32 (edge deployment)**.

This project was trained and evaluated in **Google Colab** and deployed using **TensorFlow Lite**.

---

## 🚀 Features

- 🎧 Audio-based baby cry detection
- 📊 MFCC feature extraction from raw audio
- 🧠 CNN + BiLSTM model for desktop/mobile evaluation
- ⚡ CNN-based INT8 model optimized for ESP32
- 🔁 Data augmentation (SpecAugment + noise)
- 🎯 Precision-guarded, recall-boosted threshold tuning
- 📉 Detailed evaluation with confusion matrix & metrics

---

## 🏗️ Project Structure

baby_cry_detector/
├── models/
│ ├── best_desktop.keras
│ ├── cry_desktop.keras
│ ├── cry_desktop.tflite
│ └── cry_esp32_mfcc_int8.tflite
├── model_params_desktop.json
├── model_params_esp32.json
├── desktop_eval.csv
└── single_file_segments.csv


---

## 🧠 Model Architecture

### 🔹 Desktop / Mobile Model
- CNN feature extractor
- Bidirectional LSTM for temporal modeling
- Focal loss for class imbalance
- Optimized decision threshold for high precision with recall guard

> ⚠️ **Note:**  
> The BiLSTM model uses GPU-specific ops and is **not compatible with TFLite Micro / ESP32**.  
> It is intended for **desktop or mobile inference only**.

---

### 🔹 ESP32 Model (Edge Deployment)
- CNN-only temporal architecture
- Fully **TFLite Micro compatible**
- INT8 quantized
- Designed for low memory and low latency
- Suitable for real-time inference on ESP32 + I2S microphone

---

## 📈 Performance (Desktop Test Set)



Accuracy: ~96%
Precision (cry): ~0.99
Recall (cry): ~0.94


Confusion matrix and detailed metrics are available in `desktop_eval.csv`.

---

## 🔧 Audio & Feature Parameters

- Sample rate: 16 kHz  
- Audio duration: 3 seconds  
- Features: MFCC / Mel-spectrogram  
- Number of Mel bands: 64  

All parameters used during training and inference are stored in:
- `model_params_desktop.json`
- `model_params_esp32.json`

---




---

## 📌 Notes

- Raw datasets and audio files are intentionally excluded from this repository.
- This project demonstrates both **ML research workflow** and **embedded deployment constraints**.

---

⭐ If you find this project interesting, feel free to star the repository!

peace out
