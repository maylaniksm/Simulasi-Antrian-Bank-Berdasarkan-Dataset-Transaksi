# 🏦 Simulasi Antrian Bank Berdasarkan Dataset Transaksi

📊 **Pemodelan dan Simulasi Sistem Antrian Menggunakan Data Transaksi Riil**  
⏱️ Analisis Waktu Tunggu & Utilisasi Teller  
🧠 Menggunakan Python, SimPy, dan Dataset Kaggle  

---

## 📖 Deskripsi Proyek

Proyek ini membahas **simulasi sistem antrian pada layanan bank** dengan memanfaatkan **dataset transaksi pelanggan** yang diperoleh dari Kaggle.  
Simulasi dilakukan untuk memahami perilaku antrian, mengukur performa sistem layanan, serta mengevaluasi **pengaruh jumlah teller terhadap waktu tunggu pelanggan dan efisiensi operasional bank**.

Pendekatan yang digunakan bersifat **data-driven**, sehingga hasil simulasi dapat dijadikan dasar pengambilan keputusan nyata dalam manajemen layanan perbankan.

---

## 👤 Informasi Penulis

- **Nama**  : Maylani Kusuma Wardhani  
- **NIM**   : 202210370311123  
- **Kelas** : Pemodelan dan Simulasi Data C  

---

## 🔗 Link Pendukung

- 📓 **Google Colab**  
  https://colab.research.google.com/drive/1PdAIMfSihbtKM-lb9v2Xow4sa7yFf9N0?usp=sharing  

- 📂 **Dataset Kaggle**  
  https://www.kaggle.com/datasets/shivamb/bank-customer-segmentation  

---

## 🧠 Latar Belakang

Antrian merupakan bagian penting dari sistem pelayanan bank.  
Jika tidak dikelola dengan baik, sistem antrian dapat menyebabkan:

- Waktu tunggu pelanggan yang lama  
- Penurunan kepuasan nasabah  
- Pemanfaatan teller yang tidak optimal  

Dengan menggunakan **simulasi antrian berbasis data transaksi nyata**, bank dapat mengevaluasi dan mengoptimalkan sistem layanannya sebelum menerapkan kebijakan di dunia nyata.

---

## 📂 Dataset yang Digunakan

Dataset **Bank Customer Transactions** berisi informasi transaksi pelanggan, antara lain:

- Waktu transaksi  
- Jumlah uang yang diproses  
- Informasi temporal (jam dan hari transaksi)  

Data ini dimanfaatkan untuk:
- Menentukan **waktu kedatangan pelanggan**
- Mengestimasi **durasi layanan teller**

---

## 🧹 Eksplorasi dan Pembersihan Data

Tahapan preprocessing data meliputi:

✔ Menghapus data dengan nilai kosong (missing values)  
✔ Mengonversi kolom `TransactionTime` ke format waktu  
✔ Menambahkan kolom baru:


Kolom ini merepresentasikan selisih waktu setiap transaksi terhadap transaksi pertama, sehingga simulasi dapat dijalankan berdasarkan urutan waktu kedatangan pelanggan.

---

## ⚙️ Implementasi Simulasi Antrian

Simulasi sistem antrian dilakukan menggunakan **library SimPy** dengan parameter berikut:

| Parameter | Keterangan |
|--------|-----------|
| Jumlah Teller | 3 |
| Model Antrian | FIFO (First In First Out) |
| Laju Pelayanan | 1 detik untuk setiap 500 INR |
| Kedatangan | Berdasarkan waktu transaksi |

Jika seluruh teller sedang sibuk, pelanggan akan **menunggu dalam antrian** hingga teller tersedia.

---

## 📊 Analisis Kinerja Sistem

### ⏳ Waktu Tunggu Pelanggan
Mengukur durasi sejak pelanggan masuk antrian hingga selesai dilayani.  
Metode ini digunakan untuk mengevaluasi tingkat kenyamanan layanan bank.

### 👩‍💼 Utilisasi Teller
Mengukur persentase waktu teller aktif melayani dibandingkan dengan total waktu operasional.  
Nilai ini menunjukkan tingkat efisiensi penggunaan sumber daya manusia.

---

## 📈 Visualisasi Data

Visualisasi digunakan untuk membantu interpretasi hasil analisis, antara lain:

- 📊 **Histogram Waktu Tunggu Pelanggan**  
  Menunjukkan distribusi waktu tunggu

- ⏰ **Grafik Jumlah Transaksi per Jam**  
  Mengidentifikasi jam sibuk dan jam sepi

- 📦 **Boxplot Transaksi (Pagi, Siang, Sore)**  
  Membandingkan intensitas transaksi berdasarkan waktu

- 🎻 **Violin Plot (Hari Kerja vs Akhir Pekan)**  
  Menunjukkan perbedaan pola transaksi

---

## 🔄 Modifikasi Parameter dan Optimasi

Simulasi diuji dengan variasi jumlah teller untuk mencari konfigurasi optimal:

| Percobaan | Jumlah Teller |
|---------|--------------|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 4 |
| 5 | 5 |

Tujuan eksperimen:
- Meminimalkan waktu tunggu pelanggan  
- Menjaga efisiensi pemanfaatan teller  

---

## ✅ Kesimpulan

Berdasarkan hasil simulasi dan eksperimen, diperoleh kesimpulan berikut:

✔ Waktu tunggu pelanggan meningkat pada jam sibuk  
✔ Penambahan teller dapat mengurangi waktu tunggu  
✔ Terlalu banyak teller menurunkan efisiensi  
✔ Simulasi antrian efektif untuk pengambilan keputusan operasional  

Pendekatan simulasi berbasis data ini dapat digunakan oleh pihak bank untuk **menentukan jumlah teller yang optimal sesuai dengan pola transaksi pelanggan**.

---

## 🛠️ Teknologi yang Digunakan

- 🐍 Python  
- 📊 Pandas & NumPy  
- ⏱ SimPy  
- 📉 Matplotlib & Seaborn  
- 📓 Google Colab  

---

## ⭐ Penutup

Repository ini dibuat sebagai bagian dari tugas mata kuliah **Pemodelan dan Simulasi Data**.  
Diharapkan proyek ini dapat menjadi referensi pembelajaran dalam penerapan simulasi sistem antrian berbasis data riil.

⭐ Jangan lupa beri **Star** jika repository ini bermanfaat  
🍴 **Fork** untuk pengembangan lebih lanjut  
💬 Feedback dan saran sangat dihargai  

Terima kasih 🙌
