# TableFlow Dashboard

Dashboard prototype untuk **TableFlow — Smart Table Occupancy & Cleaning Monitoring System**.

TableFlow dirancang untuk membantu pengelola usaha F&B memantau status meja berdasarkan zona dan mengatur tindak lanjut pemeriksaan serta pembersihan.

## Fitur prototype
- Denah area makan interaktif per lantai/zona.
- Status meja: Ready, Occupied, Needs Inspection, dan Cleaning.
- Ringkasan jumlah meja berdasarkan status.
- Panel detail meja dan simulasi perubahan status.
- Indikator koneksi kamera per zona.
- Tampilan responsif untuk desktop dan perangkat mobile.

## Menjalankan
Tidak memerlukan framework atau proses build. Buka `index.html` di browser modern atau jalankan melalui ekstensi Live Server.

## Struktur
- `index.html` — struktur halaman dashboard.
- `styles.css` — styling dan layout responsif.
- `app.js` — data simulasi dan interaksi dashboard.

## Batasan
Ini adalah **prototype frontend**, bukan sistem operasional. Data, jumlah meja, denah, dan status kamera masih simulasi. Perubahan status hanya tersimpan sementara di browser. Belum ada backend, database, integrasi ESP32-S3, inferensi computer vision, maupun live camera stream.

Status `Needs Inspection` berarti meja perlu diperiksa staf setelah terdeteksi tidak lagi digunakan; sistem tidak menyimpulkan meja kotor hanya dari status kosong.

## Privasi dan pengembangan
Implementasi nyata perlu memperhatikan persetujuan lokasi, pemberitahuan penggunaan kamera, pembatasan area tangkapan, keamanan akses, dan minimisasi penyimpanan video. Integrasi berikutnya dapat mencakup API backend, penyimpanan status, autentikasi, serta pipeline computer vision.

## Referensi awal
- Güler & Musa (2025), *Real-Time Table Occupancy Detection in Restaurants Using Object Detection and Computer Vision Techniques*. https://dergipark.org.tr/en/pub/jaida/article/1613993
- Risaldi et al. (2026), *Real-Time Table Availability Detection in Dynamic Dining Environments Using YOLOv8 and Geometric Overlap Analysis*. https://doi.org/10.46604/peti.2026.15704
- Kurniawan & Dijaya (2026), *Penerapan Metode YOLOv8 untuk Deteksi Kondisi Meja dan Aktivitas Pengunjung pada Rumah Makan* (preprint). https://doi.org/10.21070/ups.12347
- Akashchalla, *DineAssist* (open-source reference). https://github.com/Akashchalla/DineAssist

Angka benchmark dari referensi eksternal bukan hasil pengujian TableFlow.