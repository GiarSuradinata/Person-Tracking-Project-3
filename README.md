# Person-Tracking-Project-3
Pembelajaran deteksi objek dengan menggunakan YOLO
Latar Belakang

Human tracking memiliki peran penting dalam berbagai aplikasi, seperti:

Sistem surveillance dan crowd monitoring

Smart environment dan robotika

Analisis perilaku dan aktivitas manusia

Metode tradisional sering mengalami kendala pada:

Background yang kompleks

Occlusion (objek saling menutupi)

Keterbatasan performa real-time

Dengan menggunakan deep learning, khususnya YOLO dan Faster R-CNN, sistem dapat melakukan deteksi manusia secara cepat dan akurat, sehingga cocok untuk kebutuhan tracking.

Tujuan

Mendeteksi objek manusia (person) pada gambar dan video

Melakukan tracking pergerakan manusia antar frame

Membandingkan performa beberapa model:

YOLOv8n

YOLOv8m

YOLOv9

Mengevaluasi hasil menggunakan metrik evaluasi standar object detection

Dataset

Project ini menggunakan dua jenis dataset:

Dataset 1 (Public Dataset)

Sumber: Roboflow – People Detection

Jumlah data:

Train: 15.210 images

Validation: 1.431 images

Test: 760 images

Augmentasi data:

Horizontal flip

Crop & zoom

Grayscale

Hue, saturation, brightness, exposure

Blur & noise

Mosaic augmentation

Dataset 2 (Custom Dataset)

Dataset khusus untuk person tracking

Augmentasi serupa dengan dataset publik

Label telah diverifikasi dalam format YOLO

Data Preprocessing

Tahapan preprocessing yang dilakukan:

Verifikasi label untuk memastikan tidak ada duplikasi

Normalisasi path agar kompatibel lintas OS

Augmentasi data menggunakan Roboflow

Caching dataset untuk mempercepat proses training

Model dan Training

Model yang digunakan dalam project ini:

YOLOv8n

YOLOv8m

YOLOv9

Parameter training utama:

Image size: 640 × 640

Batch size: 32

Epochs: 50

Optimizer: AdamW

Framework: Ultralytics YOLO

Evaluasi Model

Evaluasi dilakukan menggunakan metrik:

Precision

Recall

mAP@50

mAP@50–95

Hasil menunjukkan bahwa:

YOLOv8n memiliki kecepatan inference paling cepat

YOLOv8m memberikan keseimbangan antara akurasi dan performa

YOLOv9 menunjukkan performa deteksi yang lebih stabil pada kondisi kompleks

Hasil

Sistem mampu:

Mendeteksi manusia secara akurat

Menjaga identitas objek antar frame (tracking)

Bekerja pada berbagai kondisi pencahayaan dan kepadatan objek

Visualisasi hasil ditampilkan dalam bentuk bounding box pada video dan gambar.

Kesimpulan

Model YOLO efektif digunakan untuk human detection dan tracking

Deep learning memberikan peningkatan signifikan dibanding metode tradisional

Sistem ini cocok untuk aplikasi surveillance dan monitoring

Future Work

Beberapa pengembangan yang dapat dilakukan ke depannya:

Menggunakan dataset yang lebih beragam

Integrasi algoritma tracking khusus (SORT / DeepSORT)

Optimasi untuk real-time inference

Implementasi multi-camera tracking

Tools & Library

Python

Ultralytics YOLO

OpenCV

Roboflow

PyTorch
