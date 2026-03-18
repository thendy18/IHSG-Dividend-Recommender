# 💹 IHSG-Dividend-Recommender: Data Science for Smarter Investing

Hi! Saya **Thendy**, mahasiswa Teknik Informatika semester 4 yang sedang mengeksplorasi dunia **Data Science**. Proyek ini adalah langkah awal saya menggabungkan dua minat besar saya: **Technology** dan **Stock Market**.

Proyek ini lahir dari rasa penasaran saya: *"Bisa nggak sih AI bantu saya cari saham yang profil bagi hasil (dividen)-nya mirip dengan saham favorit saya?"*

---

## 🧩 The Problem & Solution
Banyak investor pemula terjebak hanya melihat *Dividend Yield* yang tinggi tanpa melihat kesehatan keuangan lainnya. Di sini, saya membangun sistem rekomendasi **Content-Based** menggunakan algoritma **K-Nearest Neighbors (KNN)** untuk memetakan saham berdasarkan kemiripan pola dividennya secara matematis.



---

## 🛠️ My Tech Journey (How I Built This)
Dalam membangun proyek ini, saya belajar banyak hal baru dalam *Data Science pipeline*:

### 1. Data Gathering (Real-time)
Alih-alih memakai dataset statis, saya menggunakan **yfinance** untuk menarik data langsung dari Bursa Efek Indonesia (BEI). Saya belajar bahwa data dari internet seringkali "kotor", sehingga saya harus membuat logika pembersih manual (misal: membedakan satuan Rupiah dan Persentase pada Yield).

### 2. Feature Engineering & Scaling
Saya baru paham kenapa **Standardization** itu wajib! Karena rentang angka *Dividend Yield* (1-15%) dan *Payout Ratio* (10-120%) beda jauh, saya menggunakan `StandardScaler` agar mesin bisa menghitung jarak secara adil tanpa ada fitur yang mendominasi.



### 3. The Algorithm: KNN (K-Nearest Neighbors)
Saya menggunakan rumus **Euclidean Distance** untuk mencari "tetangga terdekat" dari sebuah saham di koordinat 2D:

$$d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$

Sistem ini akan mencari saham yang letak titiknya paling dekat dengan saham yang sedang kamu pantau.

---

## 📈 Tech Stack
* **Python**: Bahasa utama untuk analisis data.
* **Pandas**: Untuk manipulasi tabel data saham.
* **Scikit-Learn**: Otak di balik *Scaling* dan *KNN Model*.
* **Yfinance**: Pintu masuk data pasar modal.

---

## 🚀 Future Roadmap
Proyek ini bukan sekadar skrip Python. Rencana saya ke depan:
* **Dashboard Integration**: Menghubungkan mesin rekomendasi ini ke **Financial Dashboard** yang sedang saya bangun menggunakan **Next.js** dan **TypeScript**.
* **Advanced Features**: Menambahkan fitur *Bandarmology* (Broker Accumulation) dan deteksi *Breakout* otomatis menggunakan algoritma deteksi anomali.
* **3D Visualization**: Menampilkan peta saham menggunakan **Spline** atau **Three.js**.

---

## 💡 What I Learned
> "Data Science bukan cuma soal rumus, tapi soal bagaimana kita memberi makan 'otak mesin' dengan data yang berkualitas agar keputusannya tidak ngaco."

---

### Cara Pakai
1. Install library yang dibutuhkan: `pip install yfinance pandas scikit-learn`
2. Masukkan kode saham favoritmu (contoh: `BBCA.JK`).
3. Dapatkan 3 rekomendasi saham dengan profil dividen paling mirip secara instan!

---

### 📊 Visualisasi Kemiripan Saham
Berikut adalah "peta" saham berdasarkan profil dividennya. Semakin dekat jarak antar titik, semakin mirip karakter dividennya.

![Peta Dividen Saham](./visualisasi_dividen.png)