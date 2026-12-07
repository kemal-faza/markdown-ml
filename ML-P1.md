<!-- converted from ML-P1.pdf; teks dari text layer PDF (geometri pdftotext -bbox-layout), figur dan rumus dari LightOnOCR-3-4B grounding di Google Colab (T4); 27 halaman; halaman bertanda <!-- ocr-supplemented --> memakai badan teks dari OCR (halaman 4, 5, 15, 17, 18, 22, 23, 27) -->

<!-- page 1 -->

# Unsupervised Machine Learning

Dr. Sutikno

<!-- page 2 -->

# Jenis-Jenis Machine Learning

![Machine Learning taxonomy diagram showing Supervised, Unsupervised, and Reinforcement Learning branches with subtypes and algorithms.](assets/ml-p1/page-0002-fig1.png)

<!-- page 3 -->

# Supervised Learning

- Salah satu paradigma dalam machine learning di mana algoritma belajar dari data yang telah "diberi label".

![Diagram showing supervised learning: Input Data (apples, bananas, oranges) and Partial Labels feed into a Machine Learning Model (gears), producing Prediction 'It's an Apple'.](assets/ml-p1/page-0003-fig1.png)

<!-- page 4 -->

<!-- ocr-supplemented -->

# supervised learning -Klasifikasi

- Klasifikasi adalah tugas di mana output yang diprediksi adalah kelas atau label yang diskrit.

<p>SPAM classification</p>

<p>Covid-19 classification</p>

<p>Face recognition</p>

<p>Speech/ speaker recognition</p>

<!-- page 5 -->

<!-- ocr-supplemented -->

# Contoh Regression

- Regresi adalah tugas di mana output yang diprediksi adalah nilai kontinu.

Stock market prediction

Age prediction

![Age prediction illustration with face scan and '32 y.o' label](assets/ml-p1/page-0005-fig1.png)

Gold price forecasting

Temperature forecasting

<!-- page 6 -->

# Unsupervised Learning

- Paradigma dalam machine learning di mana algoritma harus mengidentifikasi pola atau struktur yang tersembunyi dalam data yang tidak memiliki label atau anotasi yang jelas.

![Diagram showing Input Raw Data (shapes) → Algorithm (computer) → Output (grouped shapes).](assets/ml-p1/page-0006-fig1.png)

<!-- page 7 -->

# Klasifikasi vs Klasterisasi

- Klasifikasi: Mengelompokan data berdasarkan kesamaan label

- Klasterisasi: teknik analisis data untuk mengelompokkan objek ke dalam beberapa grup (cluster).

![Diagram comparing Classification (separate groups) and Clustering (mixed groups) using animal icons.](assets/ml-p1/page-0007-fig1.png)

<!-- page 8 -->

# Clustering

- Cluster analysis (clustering) adalah teknik analisis data untuk mengelompokkan objek ke dalam beberapa grup (cluster).

- Objek dalam satu cluster memiliki kemiripan tinggi, sedangkan antar-cluster berbeda satu sama lain.

- Merupakan bagian penting dari exploratory data analysis dan digunakan di berbagai bidang seperti:

  - Pattern recognition

  - Image analysis

  - Information retrieval

  - Bioinformatics

  - Machine learning

<!-- page 9 -->

# Karakteristik dan Prinsip

- Konsep umum cluster:

  - Objek dengan jarak kecil antar-anggota,

  - Area padat dalam ruang data,

  - Distribusi statistik tertentu.

- Hasil clustering bergantung pada:

  - Jenis algoritma,

  - Parameter (fungsi jarak, jumlah cluster, ambang kepadatan),

  - Karakteristik data.

<!-- page 10 -->

# Proses Clustering

- Bersifat iteratif dan eksploratif, tidak otomatis.

- Melibatkan penyesuaian parameter dan pra- pemrosesan data hingga hasil sesuai harapan.

- Dapat dianggap sebagai multi-objective optimization problem.

<!-- page 11 -->

# Model-Model Cluster Umum

- Connectivity Models

  - Berdasarkan jarak antar data.

  - Contoh: Hierarchical Clustering.

- Centroid Models

  - Mewakili setiap cluster dengan satu mean vector.

  - Contoh: K-Means.

- Distribution Models

  - Menggunakan distribusi statistik (mis. multivariate normal).

  - Contoh: Expectation-Maximization (EM).

- Density Models

  - Cluster = area padat yang saling terhubung.

  - Contoh: DBSCAN, OPTICS.

- Subspace Models

  - Pertimbangkan anggota dan atribut relevan secara bersamaan.

  - Contoh: Biclustering atau Co-clustering.

- Group Models

  - Hanya memberikan hasil pengelompokan tanpa model matematis lanjutan.

- Graph-based Models

  - Cluster = clique atau quasi-clique dalam grafik.

  - Contoh: HCS Algorithm.

- Signed Graph Models

  - Berdasarkan teori keseimbangan (balance theory), menghasilkan beberapa subgraf positif.

- Neural Models

  - Berdasarkan jaringan saraf tak terawasi, seperti Self-Organizing Map (SOM).

<!-- page 12 -->

# K-Means Clustering

- Metode clustering yang membagi n data menjadi k cluster, dimana setiap data masuk ke cluster dengan rata-rata (centroid) terdekat.

- Prinsip Kerja:

  - Menghitung jarak (Euclidean) antara data dan centroid.

  - Meminimalkan variasi dalam cluster

  - Membentuk batas wilayah di ruang data

<!-- page 13 -->

# K-Means Clustering

- Termasuk metode heuristik, bersifat iteratif dan cepat konvergen ke optimum lokal.

- Menghasilkan cluster dengan ukuran serupa.

- K-Means ≠ K-Nearest Neighbor (KNN)

  - K-Means: metode unsupervised (tanpa label) untuk pengelompokan.

  - KNN: metode supervised (berlabel) untuk klasifikasi.

<!-- page 14 -->

# Algoritma K-means Clustering

## (Jain dkk, 1999)

1. Inisialisasi titik pusat cluster (centroid)

- Pilih k titik awal secara acak dari data atau tentukan titik secara manual.

- Titik ini menjadi pusat awal cluster.

2. Hitung jarak setiap data ke setiap centroid

- Umumnya menggunakan jarak Euclidean.

- Setiap data akan ditugaskan ke cluster dengan jarak terdekat.

3. Perbarui centroid

- Setelah semua data diberi label cluster, hitung kembali posisi centroid baru sebagai rata-rata dari semua titik dalam cluster tersebut.

4. Ulangi proses

- Ulangi langkah 2–3 sampai terjadi konvergensi, yaitu:

  - Tidak ada lagi perpindahan anggota cluster, atau

  - Perubahan posisi centroid sangat kecil (di bawah ambang batas tertentu).

<!-- page 15 -->

<!-- ocr-supplemented -->

# Menentukan Kemiripan

- Mengukur jarak

  - Dengan Eucliden Distance

$$
d = \sqrt{\sum_{N} (x_i - y_i)^2}
$$

<!-- tabel dari OCR -->
| Kapasitas Penumpang | Kapasitas Mesin | Panjang Mobil |
|---|---|---|
| 7 | 1.5 | 4.6 |
| 5 | 1.2 | 3.7 |
| 7 | 2.0 | 4.9 |

$$
d_1 = \sqrt{(7 - 7)^2 + (2.4 - 1.5)^2 + (4.8 - 4.6)^2}
$$

$$
d_1 = 0.922
$$

$$
d_2 = 2.579
$$

$$
d_3 = 0.412
$$

<!-- tabel dari OCR -->
| Kapasitas Penumpang | Kapasitas Mesin | Panjang Mobil |
|---|---|---|
| 7 | 2.4 | 4.8 |

<!-- page 16 -->

# Contoh Penerapan Algoritma K-means Clustering

## Tedapat 4 titik data dua dimensi (x, y).

## Tujuan: membuat 2 cluster (k = 2).

| Titik | x | y |
|---|---|---|
| A | 1 | 2 |
| B | 1 | 4 |
| C | 5 | 2 |
| D | 5 | 4 |

<!-- page 17 -->

<!-- ocr-supplemented -->

# Contoh Penerapan Algoritma K-means Clustering

Langkah 1: Inisialisasi Centroid

- Pilih dua titik awal secara acak sebagai pusat cluster (centroid):

  - C₁ (Cluster 1) = (1, 2)

  - C₂ (Cluster 2) = (5, 4)

Langkah 2 — Hitung jarak setiap titik ke masing-masing centroid, Gunakan jarak Euclidean:

$$
d = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}
$$

| Titik | ke C₁ (1,2) | ke C₂ (5,4) | Cluster |
|---|---|---|---|
| A(1,2) | 0 | 4.47 | C₁ |
| B(1,4) | 2 | 4 | C₁ |
| C(5,2) | 4 | 2 | C₂ |
| D(5,4) | 4.47 | 0 | C₂ |

<!-- page 18 -->

<!-- ocr-supplemented -->

# Contoh Penerapan Algoritma K-means Clustering

| Titik | ke C₁ (1,2) | ke C₂ (5,4) | Cluster |
|---|---|---|---|
| A(1,2) | 0 | 4.47 | C₁ |
| B(1,4) | 2 | 4 | C₁ |
| C(5,2) | 4 | 2 | C₂ |
| D(5,4) | 4.47 | 0 | C₂ |

Langkah 3 — Perbarui posisi centroid Centroid baru C₁ = rata-rata titik dalam cluster C₁ (A dan B):

$$
C_1 = \left( \frac{1 + 1}{2}, \frac{2 + 4}{2} \right) = (1, 3)
$$

Centroid baru C₂ = rata-rata titik dalam cluster C₂ (C dan D):

$$
C_2 = \left( \frac{5 + 5}{2}, \frac{2 + 4}{2} \right) = (5, 3)
$$

<!-- page 19 -->

# Langkah 4 — Ulangi perhitungan dengan centroid baru

| Titik | ke C₁ (1,3) | ke C₂ (5,3) | Cluster |
|---|---|---|---|
| A(1,2) | 1 | 4.12 | C₁ |
| B(1,4) | 1 | 4.12 | C₁ |
| C(5,2) | 4.12 | 1 | C₂ |
| D(5,4) | 4.12 | 1 | C₂ |

Tidak ada perubahan cluster → konvergen.

Hasil Akhir •Cluster 1 (C₁): A(1,2), B(1,4) •Cluster 2 (C₂): C(5,2), D(5,4) •Centroid akhir: • C₁ = (1,3) • C₂ = (5,3)

<!-- page 20 -->

# Contoh 2

![Scatter plot dua kelompok titik (merah '+', kuning 'x') dengan dua garis batas keputusan; sumbu 0 sampai 1, anotasi "Iteration #0" di kiri bawah, beberapa titik ditandai lingkaran biru.](assets/ml-p1/page-0020-fig1.png)

<!-- page 21 -->

# Contoh 2: 6 data, 3 fitur, K=2

## Segementasi pelanggan

Fitur: (Umur, Pengeluaran per bulan (juta), Kunjungan/bulan)

- Data (6 pelanggan):

  - P1 = (25, 4, 8)

  - P2 = (30, 5, 6)

  - P3 = (22, 3, 9)

  - P4 = (45, 12, 2)

  - P5 = (50, 11, 3)

  - P6 = (43, 10, 4)

<!-- page 22 -->

<!-- ocr-supplemented -->

# Contoh 2: 6 data, 3 fitur, K=2

## Segementasi pelanggan

- Inisialisasi centroid (dipilih dari data)

  - 𝐶1 = 𝑃1 = 25 4 8

  - 𝐶2 = 𝑃5 = 50 11 3

Iterasi 1 — hitung jarak Euclidean ke masing-masing centroid

$$
d(a, b) = \sqrt{(a_1 - b_1)^2 + (a_2 - b_2)^2 + (a_3 - b_3)^2}
$$

Pelanggan ke (C_1) ke (C_2) Pilih cluster

P1 (25,4,8) 0.0000 26.4386 C1 Hasil sementara: •Cluster 1: P1, P2, P3 •Cluster 2: P4, P5, P6

| P2 (30,5,6) | 5.4772 | 21.0950 | C1 |
|---|---|---|---|
| P3 (22,3,9) | 3.3166 | 29.7321 | C1 |
| P4 (45,12,2) | 22.3607 | 5.1962 | C2 |
| P5 (50,11,3) | 26.4386 | 0.0000 | C2 |
| P6 (43,10,4) | 19.3907 | 7.1414 | C2 |

<!-- page 23 -->

<!-- ocr-supplemented -->

# Contoh 2: 6 data, 3 fitur, K=2

## Segementasi pelanggan

- Hitung centroid baru (rata-rata fitur tiap cluster)

  - Cluster 1 (P1,P2,P3):

$$
C_1' = \left( \frac{25 + 30 + 22}{3}, \frac{4 + 5 + 3}{3}, \frac{8 + 6 + 9}{3} \right) = (25.6667, 4.0000, 7.6667)
$$

Cluster 2 (P4,P5,P6):

$$
C_2' = \left( \frac{45 + 50 + 43}{3}, \frac{12 + 11 + 10}{3}, \frac{2 + 3 + 4}{3} \right) = (46.0000, 11.0000, 3.0000)
$$

<!-- page 24 -->

# Contoh 2: 6 data, 3 fitur, K=2

## Segementasi pelanggan

## Iterasi 2 — cek jarak ke centroid baru

| Pelanggan | ke (C_1') | ke (C_2') Pilih cluster | Hasil cluster tetap sama ⇒ konvergen. |
|---|---|---|---|
| P1 | 0.7454 | 22.6936 | C1 |
| P2 | 4.7493 | 17.3494 | C1 |
| P3 | 4.0277 | 26.0000 | C1 |
| P4 | 21.6769 | 1.7321 | C2 |
| P5 | 25.7466 | 4.0000 | C2 |
| P6 | 18.7053 | 3.3166 | C2 |

Hasil akhir & interpretasi Cluster 1 (C1') = P1, P2, P3 Karakteristik: lebih muda, kunjungan tinggi, pengeluaran relatif kecil → pelanggan a berpengeluaran moderat/ rendah. Cluster 2 (C2') = P4, P5, P6 Karakteristik: lebih tua, pengeluaran tinggi, kunjungan rendah → pelanggan bernila

<!-- page 25 -->

# Soal 1

Gunakan algoritma K-Means Clustering dengan K = 2 untuk mengelompokkan siswa. Tentukan hasil cluster setelah iterasi pertama. 1. Gunakan inisialisasi centroid awal 𝐶1 = 𝐴 80 85 dan 𝐶2 = 𝐶 60 55 . 2. Hitung jarak Euclidean setiap data ke kedua centroid. 3. Tentukan anggota tiap cluster dan hitung centroid baru. 4. Lakukan satu kali iterasi.

| Siswa | Nilai Matematika | Nilai Bahasa Inggris |
|---|---|---|
| A | 80 | 85 |
| B | 78 | 82 |
| C | 60 | 55 |
| D | 58 | 52 |

<!-- page 26 -->

# Soal 2

Sebuah perusahaan otomotif ingin mengelompokkan jenis kendaraan berdasarkan karakteristik performa dan harga untuk menentukan strategi pemasaran.

| Kendaraan | Konsumsi BBM (km/l) | Kecepatan Maks (km/jam) | Harga (juta rupiah) |
|---|---|---|---|
| V1 | 20 | 160 | 250 |
| V2 | 18 | 155 | 240 |
| V3 | 10 | 200 | 600 |
| V4 | 12 | 210 | 580 |
| V5 | 25 | 150 | 230 |
| V6 | 9 | 220 | 650 |

Gunakan algoritma K-Means Clustering dengan K = 2 untuk mengelompokkan kendaraan. Langkah-langkah: 1.Gunakan inisialisasi centroid awal: • 𝐶1 = (20,160,250)

- 𝐶2 = (10, 200, 600) 2.Hitung jarak Euclidean setiap data ke kedua centroid. 3.Tentukan anggota masing-masing cluster berdasarkan jarak terdekat. 4.Hitung centroid baru untuk tiap cluster setelah satu iterasi. 5.Interpretasikan hasil pengelompokan: • Cluster 1 mewakili kendaraan hemat dan murah • Cluster 2 mewakili kendaraan berperforma tinggi dan mahal

<!-- page 27 -->

<!-- ocr-supplemented -->

TERIMAKASIH

TERIMAKASIH
