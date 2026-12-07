<!-- converted from ML-P2.pdf; teks dari text layer PDF (geometri pdftotext -bbox-layout), figur dan rumus dari LightOnOCR-3-4B grounding di Google Colab (T4); 28 halaman; halaman bertanda <!-- ocr-supplemented --> memakai badan teks dari OCR (halaman 28) -->

<!-- page 1 -->

# Hierarchical Clustering

Dr. Sutikno

<!-- page 2 -->

# Metode Hierarchical Clustering

- Metode pengelompokan data secara bertingkat (hierarki) dengan membentuk struktur pohon (dendrogram) untuk menunjukkan hubungan antar data atau klaster.

- Setiap data awalnya dianggap sebagai satu klaster terpisah.

- Klaster yang paling mirip akan digabung secara bertahap.

- Hasilnya dapat divisualisasikan dalam bentuk dendrogram, yang menunjukkan urutan penggabungan klaster.

<!-- page 3 -->

# Pendekatan

- Agglomerative (Bottom-Up):

  - Mulai dari individu → gabung → membentuk klaster besar.

- Divisive (Top-Down):

  - Mulai dari satu klaster besar → dipecah menjadi klaster kecil.

![Diagram comparing Agglomerative (Bottom-Up) and Divisive (Top-Down) clustering processes with node merging/splitting and START/END labels.](assets/ml-p2/page-0003-fig1.png)

<!-- page 4 -->

# Ukuran Kemiripan

- Single linkage: jarak terdekat antar anggota klister.

- Complete linkage: jarak terjauh antar anggota klister

- Average linkage: rata-rata jarak antar anggota

- Centroid method: meminimalkan variansi dalam klaster

<!-- page 5 -->

# Kelebihan Hierarchical Clustering

- Tidak perlu menentukan jumlah klaster di awal

  - Berbeda dengan K-Means, jumlah klaster akan terlihat dari dendrogram sehingga bisa disesuaikan setelah analisis.

- Menyediakan visualisasi hubungan antar data (dendrogram)

  - Dapat melihat struktur hierarki, kedekatan antar data, serta bagaimana klaster terbentuk secara bertahap.

- Dapat digunakan untuk berbagai ukuran data kecil–menengah

  - Cocok untuk analisis eksploratif dengan jumlah data tidak terlalu besar.

- Fleksibel terhadap berbagai jenis ukuran jarak (distance metric)

  - Misalnya Euclidean, Manhattan, atau Cosine Distance, tergantung jenis data.

- Hasil pengelompokan bersifat deterministic

  - Tidak bergantung pada inisialisasi awal seperti pada K-Means, sehingga hasilnya konsisten.

<!-- page 6 -->

# Kekurangan

- Tidak efisien untuk dataset besar

  - Kompleksitas waktu tinggi (sekitar O(n²)), sehingga sulit diterapkan untuk ribuan data.

- Tidak dapat memperbaiki hasil penggabungan sebelumnya

  - Sekali dua klaster digabung atau dipisah, keputusan tersebut tidak bisa dibatalkan.

- Sensitif terhadap noise dan outlier

  - Data ekstrem dapat memengaruhi struktur dendrogram secara signifikan.

- Sulit menentukan titik pemotongan dendrogram

  - Pemilihan level untuk menentukan jumlah klaster bersifat subjektif.

- Skalabilitas rendah

  - Membutuhkan memori besar untuk menyimpan matriks jarak antar semua pasangan data.

<!-- page 7 -->

# Penerapan

- Segmentasi Pelanggan (Customer Segmentation)

  - Tujuan: Mengelompokkan pelanggan berdasarkan kesamaan perilaku atau karakteristik.

  - Implementasi:

    - Fitur: umur, pendapatan, frekuensi pembelian, dan total belanja.

    - Hasil: pelanggan terbagi menjadi beberapa segmen seperti “pelanggan loyal”, “pembeli baru”, dan “pembeli sensitif harga”.

- Klasifikasi Wilayah (Geospatial Clustering)

  - Tujuan: Mengelompokkan daerah berdasarkan kesamaan karakteristik sosial-ekonomi.

  - Implementasi:

    - Fitur: tingkat pengangguran, pendapatan rata-rata, pendidikan, dan akses kesehatan.

    - Hasil: wilayah dikelompokkan menjadi area “maju”, “berkembang”, atau “tertinggal”.

<!-- page 8 -->

# Penerapan

- Deteksi Pola dalam Citra (Image Analysis)

  - Tujuan: Mengelompokkan bagian citra berdasarkan kemiripan warna atau tekstur.

  - Implementasi:

    - Fitur: warna piksel, intensitas, tekstur (HOG, GLCM).

    - Hasil: citra terbagi menjadi beberapa area dengan karakteristik visual serupa.

<!-- page 9 -->

# Algoritma Aglomeratif

## (Agglomerative Hierarchical Clustering)

- Metode agglomerative adalah pendekatan bottom-up dalam hierarchical clustering.

- Setiap data awalnya dianggap sebagai satu klaster tersendiri.

- Kemudian klaster yang paling mirip digabung secara bertahap sampai tersisa satu klaster besar.

<!-- page 10 -->

# Langkah-Langkah Algoritma

## Agglomerative

1. Setiap data dianggap sebagai satu klaster.

- Jika ada n data, maka awalnya terdapat n klaster.

2. Hitung jarak antar klaster (misalnya Euclidean).

- Gunakan distance metric (misalnya Euclidean, Manhattan).

3. Gabungkan dua klaster yang paling mirip.

- Klaster baru menggantikan dua klaster lama.

4. Perbarui jarak antar klaster.

- Hitung ulang jarak klaster baru dengan klaster lain berdasarkan metode linkage:

  - Single linkage: jarak minimum antar anggota klister

  - Complete linkage: jarak maksimum antar anggota klister

  - Average linkage: rata-rata jarak antar anggota klister

5. Ulangi Langkah 3-4 hingga tersisa satu klaster.

<!-- page 11 -->

# Ilustrasi Singkat

- Misal terdapat 4 data: A, B, C, D 1. Awalnya: {A}, {B}, {C}, {D} 2. Gabungkan dua yang paling dekat → {A,B}, {C}, {D} 3. Gabungkan berikutnya → {A,B,C}, {D} 4. Terakhir → {A,B,C,D}

<!-- page 12 -->

# Menggambar Dendogram

## Jarak

<!-- tabel dari OCR -->
| Tahapan | Jumlah cluster | Anggota | Jarak terdekat |
|---|---|---|---|
| 1 | 4 | BE | 1.118 |
| 2 | 3 | AD | 1.414 |
| 3 | 2 | CBE | 2.026 |
| 4 | 1 | ADCBE | 8.500 |

Anggota

![Dendrogram pohon hierarki: sumbu tegak Jarak 0.5 sampai 8.5, sumbu datar Anggota A, D, C, B, E; A-D bergabung pada jarak sekitar 1.4, B-E sekitar 1.1, C dengan B-E pada 2.0, lalu seluruhnya pada 8.4.](assets/ml-p2/page-0012-fig1.png)

<!-- page 13 -->

# Contoh Soal:

## Agglomerative Hierarchical Clustering

- Diberikan 4 titik data berikut. Gunakan algoritma Agglomerative Hierarchical Clustering dengan metode Single Linkage untuk membentuk klaster.

| Titik | x | y |
|---|---|---|
| A | 1 | 1 |
| B | 2 | 1 |
| C | 5 | 4 |
| D | 6 | 5 |

<!-- page 14 -->

# Langkah-langkah Penyelesaian

Langkah 1 – Inisialisasi

Setiap titik dianggap sebagai satu klaster awal:{A}, {B}, {C}, {D} Langkah 2 – Hitung Jarak Antar Titik (Euclidean Distance)

4 titik Jarak antar titik

Titik x y A B C D

| A | 1 | 1 | A | 0 | 1.0 | 5.0 | 6.4 |
|---|---|---|---|---|---|---|---|
| B | 2 | 1 | B | 1.0 | 0 | 4.2 | 5.7 |
| C | 5 | 4 | C | 5.0 | 4.2 | 0 | 1.4 |
| D | 6 | 5 | D | 6.4 | 5.7 | 1.4 | 0 |

<!-- page 15 -->

# Langkah-langkah Penyelesaian

## Langkah 4 – Hitung Ulang Jarak antar Klaster (Single Linkage)

## Langkah 3 – Gabungkan Dua Klaster Terdekat

- Jarak terkecil = 1.0 (antara A dan B)

## → Gabungkan menjadi satu klaster:

## {A,B}, {C}, {D}

- Ambil jarak minimum antar anggota klaster.

## {A,B} C D

| {A,B} | 0 | 4.2 | 5.7 |
|---|---|---|---|
| C | 4.2 | 0 | 1.4 |
| D | 5.7 | 1.4 | 0 |

Jarak antar titik

A B C D

| A | 0 | 1.0 | 5.0 | 6.4 |
|---|---|---|---|---|
| B | 1.0 | 0 | 4.2 | 5.7 |
| C | 5.0 | 4.2 | 0 | 1.4 |
| D | 6.4 | 5.7 | 1.4 | 0 |

<!-- page 16 -->

# Langkah-langkah Penyelesaian

## Langkah 5 – Gabungkan Dua Klaster Terdekat {A,B}

- Jarak terkecil berikutnya = 1.4 (antara C dan D) {A,B} 0 → Gabungkan menjadi: C 4.2

- {A,B}, {C,D} D 5.7

## Langkah 6 – Hitung Jarak antar Klaster

- Jarak({A,B}, {C,D}) = min(4.2, 5.0, 5.7, 6.4) = 4.2

| C | D |
|---|---|
| 4.2 | 5.7 |
| 0 | 1.4 |
| 1.4 | 0 |

## Langkah 7 – Gabungkan Semua

- Gabungkan {A,B} dan {C,D}, jaraknya 4.2

## → Klaster akhir: {A,B,C,D}

<!-- page 17 -->

# Hasil Pengelompokan

1. Awal: {A}, {B}, {C}, {D} 2. Gabung → {A,B}, {C}, {D} 3. Gabung → {A,B}, {C,D} 4. Gabung → {A,B,C,D}

<!-- page 18 -->

# Divisive Hierarchical Clustering

## (DHC)

- Metode Divisive Hierarchical Clustering (DHC) adalah kebalikan dari metode Agglomerative.

- Jika agglomerative: mulai dari tiap data sebagai klaster tunggal lalu digabungkan.

  - bottom-up.

- Maka divisive: mulai dari satu klaster besar yang berisi semua data lalu dipecah menjadi klaster lebih kecil.

  - top-down.

<!-- page 19 -->

# Langkah-Langkah

## Algoritma Divisive

- Kelebihan:

  - Dapat langsung menemukan struktur besar data lebih cepat.

  - Cocok untuk dataset besar dengan klaster yang jelas terpisah.

- Kekurangan:

  - Kompleksitas tinggi (karena setiap tahap butuh evaluasi pemisahan terbaik).

  - Hasilnya sensitif terhadap kesalahan pemisahan awal.

<!-- page 20 -->

# Langkah-Langkah Algoritma

## Divisive

1. Inisialisasi

- Semua data dimasukkan ke dalam satu klaster besar (misalnya, seluruh titik data menjadi satu kelompok).

- Misal: terdapat 6 data → awalnya hanya ada 1 klaster: {A, B, C, D, E, F}.

2. Hitung jarak antar data

- Hitung jarak (dissimilarity) antar setiap pasangan data dalam klaster tersebut (bisa menggunakan Euclidean, Manhattan, atau cosine distance).

- Tujuannya untuk mengetahui seberapa jauh perbedaan antar data di dalam klaster.

3. Tentukan klaster yang akan dipecah

- Pilih klaster dengan variasi atau jarak internal paling besar, karena klaster itu paling tidak homogen.

- Variasi dapat diukur dari rata-rata jarak antar anggotanya.

<!-- page 21 -->

# Langkah-Langkah Algoritma

## Divisive

4. Pisahkan klaster menjadi dua sub-klaster

  - Gunakan teknik pemisahan, misalnya:

  - K-Means (k=2) → memisahkan klaster menjadi dua bagian berdasarkan pusat jarak (centroid).

  - Principal Component Analysis (PCA) → memisahkan berdasarkan arah variasi data terbesar.

  - Atau threshold jarak tertentu → data yang terlalu jauh dipisah.

  - Hasilnya: satu klaster besar terbelah menjadi dua klaster yang lebih homogen.

  - Contoh: {A, B, C, D, E, F} → {A, B, C} dan {D, E, F}

5. Evaluasi hasil pemisahan

- Hitung ulang dissimilarity dalam masing-masing klaster baru.

- Pastikan setiap klaster memiliki jarak internal kecil (homogen) dan jarak antar-klaster besar (heterogen).

<!-- page 22 -->

# Langkah-Langkah Algoritma

## Divisive

6. Ulangi proses pemisahan

  - Dari semua klaster yang sudah ada, pilih lagi satu klaster yang paling tidak homogen, lalu pecah kembali menjadi dua.

  - Ulangi sampai:

  - Dicapai jumlah klaster yang diinginkan, atau

  - Semua klaster dianggap cukup homogen (tidak perlu dipisah lagi).

7. Bangun dendrogram (top-down)

- Gambar dendrogram dari satu klaster besar di atas, kemudian percabangan ke bawah menunjukkan hasil pemisahan bertahap.

- Semakin ke bawah → semakin kecil klasternya.

<!-- page 23 -->

# Ilustrasi

Tahap 1: {A, B, C, D, E, F} Tahap 2: {A, B, C} | {D, E, F} Tahap 3: {A, B} | {C} | {D, E, F} Tahap 4: {A} | {B} | {C} | {D, E, F}

Hasil akhir berupa beberapa klaster kecil yang homogen.

<!-- page 24 -->

# Soal 1

Seorang peneliti ingin mengelompokkan 4 titik hasil pengamatan posisi hewan di taman berdasarkan kedekatan posisi mereka. Titik-titiknya adalah:

| Hewan | Koordinat (x, y) |
|---|---|
| A | (1, 1) |
| B | (2, 1) |
| C | (5, 4) |
| D | (6, 4) |

Pertanyaan:

- Hitung jarak Euclidean antar semua titik.

- Lakukan penggabungan klaster dengan metode agglomerative single linkage hingga tersisa satu klaster.

- Gambar dendrogram berdasarkan hasil perhitungan.

<!-- page 25 -->

# Soal 2

Sebuah toko ingin mengelompokkan pelanggan berdasarkan dua variabel:

- X₁: Frekuensi kunjungan per bulan

- X₂: Jumlah rata-rata pembelian (ratusan ribu rupiah) Data 5 pelanggan berikut dikumpulkan:

| Pelanggan | Frekuensi (X₁) | Pembelian (X₂) |
|---|---|---|
| P1 | 2 | 3 |
| P2 | 3 | 4 |
| P3 | 8 | 7 |
| P4 | 9 | 6 |
| P5 | 10 | 8 |

- Pertanyaan:

- Hitung jarak Euclidean antar pelanggan.

- Terapkan metode average linkage untuk membentuk klaster secara bertahap.

- Gambarkan dendrogram dan jelaskan kelompok pelanggan yang terbentuk (misalnya: pelanggan jarang vs pelanggan rutin).

- Interpretasikan hasilnya secara bisnis.

<!-- page 26 -->

# Soal 3

Diberikan empat titik data berikut: A(1,2), B(2,3), C(7,8), dan D(8,9).

- Gunakan algoritma Divisive Hierarchical Clustering untuk membentuk kelompok data yang serupa.

- Tunjukkan langkah-langkah proses pemisahan klaster dari satu klaster besar hingga terbentuk klaster akhir yang homogen.

<!-- page 27 -->

# Soal 4

Diberikan enam titik data dua dimensi berikut: A(2,3), B(3,4), C(4,5), D(9,7), E(10,8), dan F(11,3).

- Gunakan algoritma Divisive Hierarchical Clustering untuk membentuk kelompok data yang serupa. Lakukan langkah-langkah berikut secara sistematis:

- Hitung jarak antar semua pasangan titik.

- Tentukan pemisahan klaster pertama dari klaster besar {A, B, C, D, E, F}.

- Tunjukkan hasil pemisahan menjadi dua klaster utama berdasarkan jarak antar kelompok.

- Jika masih terdapat klaster yang belum homogen, lanjutkan pemisahan hingga setiap klaster cukup mirip di dalamnya.

- Tulis hasil akhir pembentukan klaster dan interpretasinya (misalnya, kelompok titik yang saling berdekatan).

<!-- page 28 -->

<!-- ocr-supplemented -->

TERIMAKASIH

TERIMAKASIH
