
# Human Fall Detection System

## Deskripsi Proyek
Human Fall Detection System merupakan sistem pendeteksi jatuh manusia secara real-time berbasis Computer Vision. Sistem ini dirancang untuk mendeteksi dan mengidentifikasi kejadian jatuh melalui input webcam atau video dengan memanfaatkan teknologi YOLOv8n dan MediaPipe Pose.

Sistem menganalisis posisi serta pergerakan tubuh manusia untuk menentukan kondisi jatuh (Fall) atau tidak jatuh (Non-Fall). Selain itu, sistem dilengkapi dengan notifikasi otomatis melalui Telegram Bot API dan alarm melalui browser sebagai bentuk peringatan dini ketika terdeteksi kejadian jatuh.

## Fitur Utama
- **Deteksi Jatuh Real-Time:** Mendeteksi kejadian jatuh manusia melalui webcam atau input video.
- **YOLOv8n:** Digunakan untuk mendeteksi dan mengklasifikasikan kondisi Fall dan Non-Fall.
- **MediaPipe Pose:** Mengidentifikasi titik-titik tubuh manusia (Body Landmarks) untuk menganalisis posisi tubuh.
- **Analisis Sudut Tubuh:** Menggunakan pengukuran sudut tubuh untuk membantu mengidentifikasi posisi jatuh.
- **Angular Velocity:** Menganalisis perubahan sudut tubuh untuk mendukung proses deteksi jatuh.
- **Notifikasi Telegram:** Mengirimkan notifikasi otomatis melalui Telegram Bot ketika terdeteksi kejadian jatuh.
- **Alarm Browser:** Memberikan peringatan melalui browser ketika sistem mendeteksi kondisi jatuh.

## Teknologi yang Digunakan
- Python
- YOLOv8n
- MediaPipe Pose
- Computer Vision
- Telegram Bot API
- Webcam / Video Input

## Alur Kerja Sistem
1. Sistem menerima input berupa rekaman video atau kamera secara langsung.
2. YOLOv8n mendeteksi manusia dan mengklasifikasikan kondisi Fall atau Non-Fall.
3. MediaPipe Pose melakukan estimasi pose dengan mengidentifikasi titik-titik tubuh manusia.
4. Sistem menganalisis sudut tubuh (Body Angle) dan kecepatan perubahan sudut (Angular Velocity).
5. Ketika terdeteksi kondisi jatuh, sistem mengaktifkan alarm melalui browser dan mengirimkan notifikasi otomatis melalui Telegram Bot.

## Tujuan Proyek
- Mengembangkan sistem pendeteksi jatuh manusia secara real-time.
- Menerapkan teknologi Computer Vision dan Pose Estimation dalam pemantauan aktivitas manusia.
- Menghadirkan sistem peringatan otomatis untuk mendukung respons dini terhadap kejadian jatuh.
- Mengimplementasikan teknologi kecerdasan buatan dalam sistem pemantauan keselamatan manusia.

## Tentang Repository
Repository ini berisi dokumentasi dan implementasi pengembangan Human Fall Detection System, mulai dari proses deteksi, analisis pose tubuh, hingga integrasi sistem notifikasi.
