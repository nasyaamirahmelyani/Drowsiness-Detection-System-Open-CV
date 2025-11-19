Drowsiness Detection System

Proyek ini merupakan sistem pendeteksi kantuk berbasis OpenCV, Keras, dan Pygame yang bekerja dengan mendeteksi kondisi mata (terbuka atau tertutup) menggunakan webcam. Ketika mata tertutup selama beberapa waktu, sistem akan membunyikan alarm sebagai peringatan.

🚀 Fitur Utama

* Deteksi wajah dan mata menggunakan Haar Cascade Classifier.
* Prediksi kondisi mata ("Buka" atau "Tutup") menggunakan model CNN.
* Sistem skor untuk memonitor tingkat kantuk.
* Alarm otomatis jika skor melewati ambang batas.
* Real-time video streaming melalui webcam.

📂 Struktur File
project-folder/
│── haar cascade files/
│     ├── haarcascade_frontalface_alt.xml
│     ├── haarcascade_lefteye_2splits.xml
│     └── haarcascade_righteye_2splits.xml
│── models/
│     └── cnncat2.h5
│── alarm.wav
│── main.py
│── README.md
```
🛠️ Instalasi & Persiapan

1. Clone / Download Repository
Pastikan seluruh file XML, model, dan audio tersedia.

2. Install Dependency
Jalankan perintah berikut:
```bash
pip install opencv-python numpy keras pygame
```

3. Pastikan Webcam Berfungsi
Program secara otomatis menggunakan webcam default (ID 0).

▶️ Cara Menjalankan Program

Jalankan perintah berikut:
```bash
python drowsinessdetection.py
```
Setelah berjalan, aplikasi akan menampilkan frame video dengan status mata dan skor kantuk.
Untuk keluar dari program, tekan Q pada keyboard.

🔍 Cara Kerja Sistem
1. Webcam menangkap frame secara real-time.
2. Haar Cascade mendeteksi area wajah dan mata.
3. Model CNN memprediksi apakah mata terbuka atau tertutup.
4. Jika kedua mata tertutup secara berturut-turut:

   * Skor akan meningkat.
   * Jika skor > 15 → alarm berbunyi.

📌 Catatan Penting
* Pastikan pencahayaan cukup agar deteksi wajah lebih akurat.
* Jangan ubah ukuran input model (24x24) tanpa retraining model.
* File `alarm.wav` harus berada di direktori yang sama.

📄 Lisensi
Proyek ini dapat dikembangkan dan dimodifikasi sesuai kebutuhan.

## ✨ Kontribusi
Silakan buka issue atau pull request jika ingin berkontribusi dalam pengembangan proyek.
