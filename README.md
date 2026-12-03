
# 🥑🍈 Real-Time Fruit Freshness Detection (Avocado & Papaya)

Aplikasi web berbasis browser untuk mendeteksi dan mengklasifikasikan tingkat kesegaran buah **Alpukat** dan **Pepaya** secara *real-time* menggunakan kamera perangkat. Seluruh proses inferensi berjalan 100% di sisi klien (*client-side*) menggunakan **ONNX Runtime Web** tanpa memerlukan server backend.

## ✨ Fitur Utama

- **Deteksi Real-Time di Browser:** Mengakses kamera perangkat secara langsung melalui WebRTC (`getUserMedia`) dengan *overlay* bounding box dan skor *confidence*.
- **Client-Side Inference:** Menggunakan model `best.onnx` (hasil *fine-tuning* dari `YOLO26n`) yang dijalankan secara lokal via WebAssembly (`onnxruntime-web`), sehingga rendah latensi dan menjaga privasi data kamera.
- **4 Kelas Deteksi:**
  - `fresh_alpukat` (Alpukat Segar)
  - `fresh_papaya` (Pepaya Segar)
  - `rotten_alpukat` (Alpukat Busuk)
  - `rotten_papaya` (Pepaya Busuk)

## 🛠️ Teknologi & Arsitektur

- **Model Object Detection:** Ultralytics YOLO (`yolo26n.pt` yang di-export ke format `ONNX` dengan ukuran input `640x640`).
- **Auto-Annotation Pipeline:** YOLO-World (`yolov8s-worldv2.pt`) untuk pelabelan otomatis dan penyaringan dataset.
- **Frontend & Inference Engine:** HTML5 Canvas, Vanilla JavaScript, dan `onnxruntime-web`.

## 📂 Struktur Proyek

```text
├── best.onnx       # Bobot model YOLO hasil fine-tuning (format ONNX)
├── index.html      # Antarmuka web, akses webcam, pre/post-processing & NMS
├── .gitignore      # Konfigurasi file yang diabaikan Git
└── README.md       # Dokumentasi proyek
```
