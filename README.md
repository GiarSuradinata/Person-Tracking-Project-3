# Person-Tracking-Project-3
Pembelajaran deteksi objek dengan menggunakan YOLO

## 📌 Latar Belakang

Human tracking memiliki peran penting dalam berbagai aplikasi, seperti:

- 🛡️ Sistem surveillance dan **crowd monitoring**
- 🤖 **Smart environment** dan robotika
- 🧠 Analisis perilaku dan aktivitas manusia

Metode tradisional sering mengalami kendala, antara lain:
- Background yang kompleks
- Occlusion (objek saling menutupi)
- Keterbatasan performa real-time

Dengan menggunakan **Deep Learning**, khususnya **YOLO dan Faster R-CNN**, sistem dapat melakukan deteksi manusia secara lebih akurat dan efisien sehingga cocok untuk kebutuhan tracking.

---

## 🎯 Tujuan Project

Tujuan utama dari project ini adalah:

- 👤 Mendeteksi objek **manusia (person)** pada gambar dan video
- 🔄 Melakukan **tracking pergerakan manusia antar frame**
- 📊 Membandingkan performa beberapa model deteksi, yaitu:
  - YOLOv8n
  - YOLOv8m

---

## 🧠 Metode yang Digunakan

Pipeline utama dalam project ini meliputi:

1. **Object Detection**
   - Menggunakan model YOLO untuk mendeteksi manusia
2. **Tracking Antar Frame**
   - Menghubungkan hasil deteksi antar frame video
3. **Evaluasi Model**
   - Membandingkan akurasi dan performa beberapa varian YOLO

---

## 🗂 Dataset

Dataset yang digunakan berupa:
- Gambar dan video berisi aktivitas manusia
- Label objek **person** dalam format bounding box (YOLO format)

Dataset telah melalui proses:
- ✅ Verifikasi label
- 🔄 Augmentasi data
- 📐 Penyesuaian resolusi input

---

## ⚙️ Model & Training

Model yang digunakan dalam eksperimen:

- 🔹 YOLOv8n (ringan & cepat)
- 🔹 YOLOv8m (lebih akurat dengan trade-off performa)

Parameter umum:
- Image size: 640 × 640
- Framework: **Ultralytics YOLO**
- Backend: PyTorch
- Training dilakukan secara offline

---

## 📊 Evaluasi

Evaluasi performa model dilakukan menggunakan metrik:

- 📈 Precision
- 📉 Recall
- 📦 mAP@50
- 📦 mAP@50–95

Hasil evaluasi digunakan untuk:
- Menilai kualitas deteksi manusia
- Membandingkan kelebihan dan kekurangan masing-masing model

---

## 🖼️ Hasil

Sistem mampu:
- Mendeteksi manusia secara konsisten
- Menjaga identitas objek antar frame
- Berfungsi pada berbagai kondisi scene dan pencahayaan

Hasil divisualisasikan dalam bentuk:
- Bounding box pada video
- Tracking ID untuk setiap individu

---

## ✅ Kesimpulan

- YOLO efektif digunakan untuk **human detection dan tracking**
- Model ringan seperti YOLOv8n cocok untuk kebutuhan cepat
- Model yang lebih besar (YOLOv8m) memberikan akurasi lebih baik
- Deep learning memberikan peningkatan signifikan dibanding metode tradisional

---

## 🚀 Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan:
- 🔄 Integrasi algoritma tracking khusus (SORT / DeepSORT)
- 🎥 Optimasi untuk real-time inference
- 🧠 Penggunaan re-identification (ReID)
- 📡 Implementasi multi-camera tracking

---

## 📌 Catatan

Project ini dibuat sebagai bagian dari **tugas Computer Vision / Bootcamp**,  
dengan fokus pada pemahaman **object detection dan tracking berbasis deep learning**.

---

## 🧰 Tools & Library

- Python
- Ultralytics YOLO
- OpenCV
- PyTorch
