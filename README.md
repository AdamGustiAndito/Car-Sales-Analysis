# 📊 Analisis Faktor yang Memengaruhi Harga Kendaraan
**Proyek Sprint 3 Data Analyst TripleTen**

## 📌 Deskripsi
Proyek ini bertujuan untuk menyelidiki dan menentukan faktor-faktor utama yang memengaruhi harga jual sebuah kendaraan di situs web **Crankshaft List**, platform tempat ratusan iklan kendaraan gratis ditayangkan setiap harinya. Dengan menganalisis data historis kendaraan yang dikumpulkan selama beberapa tahun terakhir—mulai dari usia kendaraan, jarak tempuh, kondisi fisik, spesifikasi mesin, hingga jenis dan warna kendaraan—analisis ini memberikan wawasan mengenai variabel apa saja yang paling menentukan nilai jual suatu kendaraan.

## 🎯 Tujuan
- Mengidentifikasi dan menangani masalah kualitas data (nilai yang hilang, tipe data yang tidak sesuai, serta *outlier*) pada dataset iklan kendaraan.
- Menganalisis distribusi parameter inti kendaraan (harga, usia, jarak tempuh, jumlah silinder, dan kondisi) serta durasi penayangan iklan (`days_listed`).
- Menentukan jenis kendaraan dengan volume iklan tertinggi dan menganalisis faktor-faktor yang paling berkorelasi terhadap harganya.

## 🔄 Tahapan Analisis
1. **Eksplorasi Data Awal** 🛠️  
   Memuat dataset `vehicles_us.csv` (51.525 baris dan 13 kolom) serta memeriksa informasi umum, distribusi nilai yang hilang, dan ketidaksesuaian tipe data.
2. **Pra-pemrosesan & Peningkatan Kualitas Data** 🔍  
   - Mengisi nilai yang hilang secara terukur (menggunakan median berdasarkan model untuk `model_year` dan `cylinders`, median berdasarkan kombinasi `transmission` dan `condition` untuk `odometer`, nilai `0`/`False` untuk `is_4wd`, serta `'unknown'` untuk `paint_color`).
   - Memperbaiki tipe data (`datetime` untuk `date_posted`, `int` untuk `model_year` dan `cylinders`, serta `bool` untuk `is_4wd`).
   - Menambahkan fitur baru: hari, bulan, dan tahun iklan ditayangkan, usia kendaraan (`car_age`), rata-rata jarak tempuh per tahun (`odo_per_year`), serta melakukan *encoding* skala numerik (0–5) pada kolom `condition`.
3. **Analisis Data Eksploratif (EDA) & Penanganan Outlier** 📊  
   Membuat histogram dan *boxplot* untuk membandingkan sebaran data sebelum dan sesudah pemfilteran *outlier* pada parameter harga, usia kendaraan, jarak tempuh, jumlah silinder, dan kondisi.
4. **Analisis Durasi Iklan & Faktor Penentu Harga** 📈  
   - Menganalisis rata-rata dan median `days_listed` untuk mengetahui pola penayangan iklan yang cepat laku maupun yang bertahan sangat lama.
   - Mengidentifikasi dua jenis kendaraan paling populer berdasarkan jumlah iklan dan menguji pengaruh usia, jarak tempuh, kondisi, transmisi, dan warna terhadap harga menggunakan *scatter plot*, *box plot*, dan matriks korelasi.
5. **Kesimpulan & Rekomendasi** ✅  
   Merangkum temuan utama mengenai faktor paling dominan yang memengaruhi harga kendaraan pada masing-masing segmen populer.

## 📂 File Repository
- 📁 [Dataset](https://github.com/AdamGustiAndito/Car-Sales-Analysis/blob/main/Car%20Sales%20Analysis.ipynb) → Dataset yang digunakan (`vehicles_us.csv`)
- 📁 [Notebook](https://github.com/AdamGustiAndito/Car-Sales-Analysis/blob/main/Car%20Sales%20Analysis.ipynb) → Jupyter Notebook berisi kode pembersihan data, visualisasi, dan analisis lengkap

## 📌 Teknologi yang Digunakan
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **Jupyter Notebook**

---
💡 **Dibuat oleh:** Adam Gusti Andito  
📧 **Hubungi saya:** [LinkedIn](https://www.linkedin.com/in/adam-gusti-andito-1b04721b0/)
