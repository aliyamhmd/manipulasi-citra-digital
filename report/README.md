# Manipulasi Citra Digital Menggunakan OpenCV

* **Nama Mahasiswa:** Aliya Rathina Muhammad
* **NIM:** 452024618074
* **Mata Kuliah:** Pengolahan Sinyal Digital

## Deskripsi Singkat
Project eksperimen ini mengimplementasikan manipulasi dasar citra digital (BGR ke RGB, Resize, Blending, Citra Negatif, Log Transform, dan Gamma Transform) menggunakan Python dan library OpenCV untuk menganalisis dampaknya terhadap karakteristik nilai piksel dan kualitas visual citra.

## Citra & Library yang Digunakan
* Citra Asli: `image1.jpg` dan `image2.jpg` (Ukuran Target: 600x400)
* Library: `opencv-python`, `numpy`, `matplotlib`

## Cara Menjalankan Notebook

1. Pastikan Anda telah menginstal pustaka yang diperlukan dengan menjalankan perintah berikut diterminal       setelah mendata kebutuhan library yg akan digunakan di dalam requirements.txt:
  "pip install -r report/requirements.txt"
2. Pastikan ekstensi Jupyter (oleh Microsoft) telah terinstal di VS Code Anda.
3. Buka file notebook yang terletak di direktori notebook/manipulasi-citra-digital.ipynb.
4. Pilih kernel Python yang sesuai di pojok kanan atas VS Code.
5. Klik tombol "Run All" pada menu atas notebook, atau jalankan setiap cell secara berurutan dari atas ke bawah menggunakan tombol Shift + Enter.

## Ringkasan Hasil Eksperimen & Kesimpulan
* Konversi BGR ke RGB wajib dilakukan agar representasi warna di Matplotlib akurat.
* Transformasi Logaritmik dan Gamma (< 1) efektif mengompensasi citra underexposed (gelap), sedangkan Gamma (> 1) optimal untuk mereduksi overexposure.

## Struktur Folder Project
Project ini disusun secara terstruktur dengan direktori sebagai berikut:
```text
manipulasi-citra-digital/
├── notebook/
│   └── image_manipulation.ipynb
├── images/
│   ├── image1.jpg
│   └── image2.jpg
└── report/
    ├── laporan.pdf
    ├── README.md
    └── requirements.txt
```