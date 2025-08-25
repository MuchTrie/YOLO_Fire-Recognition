# Deteksi Objek Api Menggunakan YOLOv8

Proyek ini adalah sebuah aplikasi desktop untuk mendeteksi kebakaran secara real-time menggunakan model deteksi objek YOLOv8. Aplikasi ini dapat mendeteksi api melalui kamera laptop/PC atau dari file gambar.

![Screenshot Program](SSProgram1.png)
![Screenshot Program](SSProgram2.png)

## Fitur

-   Deteksi api secara real-time dari kamera.
-   Deteksi api dari file gambar (format .png, .jpg, .jpeg).
-   Antarmuka pengguna (GUI) yang sederhana dan mudah digunakan dibangun dengan PyQt5.

## Teknologi yang Digunakan

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/PyQt5-417448?style=for-the-badge&logo=qt&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics_YOLOv8-00467F?style=for-the-badge&logo=yolo&logoColor=white)

-   **Python**: Bahasa pemrograman utama.
-   **PyQt5**: Library untuk membuat antarmuka pengguna (GUI).
-   **Ultralytics YOLOv8**: Model untuk deteksi objek.
-   **OpenCV**: Library untuk pemrosesan gambar dan video.
-   **Roboflow**: Platform untuk manajemen dataset dan augmentasi.

## Struktur Proyek

```
Deteksi-Objek-Api/
│
├── best.pt                 # File bobot model YOLOv8 terbaik
├── data.yaml               # File konfigurasi dataset YOLO
├── DeteksiKebakaranYOLOv8s.ipynb # Notebook untuk melatih model YOLOv8
├── index.py                # File utama aplikasi PyQt5
├── README.md               # File dokumentasi ini
├── SSProgram1.png          # Screenshot aplikasi
├── SSProgram2.png          # Screenshot aplikasi
│
├── GambarUntukTestModel/   # Folder berisi gambar untuk pengujian
│
├── test/                   # Dataset untuk pengujian
├── train/                  # Dataset untuk pelatihan
└── valid/                  # Dataset untuk validasi
```

## Persiapan dan Instalasi

1.  **Clone repository ini:**
    ```bash
    git clone https://github.com/MuchTrie/YOLO_Fire-Recognition.git
    cd Deteksi-Objek-Api
    ```

2.  **Buat dan aktifkan virtual environment (disarankan):**
    ```bash
    python -m venv venv
    venv\Scripts\activate  # Untuk Windows
    # source venv/bin/activate  # Untuk macOS/Linux
    ```

3.  **Install semua library yang dibutuhkan:**
    *Disarankan untuk membuat file `requirements.txt` dengan isi berikut:*
    ```
    pyqt5
    opencv-python
    ultralytics
    ```
    *Kemudian install dengan:*
    ```bash
    pip install -r requirements.txt
    ```
    *Atau, install library secara manual:*
    ```bash
    pip install pyqt5 opencv-python ultralytics
    ```

## Cara Menjalankan Aplikasi

Setelah semua persiapan selesai, jalankan aplikasi dengan perintah berikut:

```bash
python index.py
```

Aplikasi akan terbuka, dan Anda dapat memilih untuk menggunakan kamera atau membuka file gambar untuk memulai deteksi api.

## Proses Pelatihan Model

Model deteksi objek dilatih menggunakan notebook `DeteksiKebakaranYOLOv8s.ipynb`. Prosesnya meliputi:
1.  Mengunduh dataset dari Roboflow.
2.  Melatih model YOLOv8s dengan dataset tersebut selama 10 epoch.
3.  Melakukan validasi model untuk mengukur performa.
4.  Menyimpan bobot model terbaik (`best.pt`) yang kemudian digunakan di aplikasi `index.py`.

Dataset yang digunakan adalah "continuous_fire" dari Roboflow, yang berisi gambar-gambar kebakaran untuk melatih model agar dapat mengenali objek api.
