<!-- converted from ML-P3. EM and DBSCAN algorithm.pdf; teks dari text layer PDF (geometri pdftotext -bbox-layout), figur dan rumus dari LightOnOCR-3-4B grounding di Google Colab (T4); 34 halaman; halaman bertanda <!-- ocr-supplemented --> memakai badan teks dari OCR (halaman 7, 8, 9, 10, 11, 23, 32, 34) -->

<!-- page 1 -->

# EM (Expectation–Maximization)

algorithm

Dr. Sutikno

<!-- page 2 -->

# EM (Expectation–Maximization)

## algorithm

- Expectation–Maximization (EM) adalah algoritma iteratif yang digunakan untuk mengestimasi parameter model statistik ketika data yang tersedia tidak lengkap, mengandung variabel tersembunyi (laten).

- EM bekerja dengan dua langkah utama yang dilakukan berulang-ulang sampai konvergen:

  - E-step (Expectation step)

    - Menghitung nilai harapan (ekspektasi) dari variabel tersembunyi berdasarkan parameter saat ini.

    - Artinya, pada tahap ini algoritma “menebak” data yang hilang atau variabel laten.

  - M-step (Maximization step)

    - Menghitung ulang atau memperbarui parameter model untuk memaksimalkan likelihood (peluang) berdasarkan hasil dari E-step.

<!-- page 3 -->

# EM (Expectation–Maximization)

## algorithm

- Siklus Iteratif

  - Langkah E dan M dilakukan berulang:

  - E → M → E → M

    - hingga nilai parameter stabil (konvergen), yaitu ketika perubahan likelihood sangat kecil.

- Tujuan Akhir

  - Menemukan estimasi parameter terbaik (maximum likelihood estimate) meskipun sebagian informasi dalam data tidak diketahui secara langsung.

<!-- page 4 -->

# EM (Expectation–Maximization)

## algorithm

![Flowchart of EM algorithm steps: Mulai → Pendefinisian variabel laten → Tebakan awal → Hentikan iterasi? → E-Step → M-Step → loop or Tampilkan hasil → Selesai](assets/ml-p3-em-and-dbscan-algorithm/page-0004-fig1.png)

<!-- page 5 -->

# EM Algorithm

1. Mulai dengan tebakan awal

- Tentukan nilai awal untuk parameter model (misalnya rata-rata, varians, atau peluang tiap kelompok).

2. Langkah E (Expectation)

- Gunakan parameter saat ini untuk memperkirakan data yang hilang atau tersembunyi.

- Artinya, menghitung kemungkinan setiap data termasuk ke kelompok tertentu.

3. Langkah M (Maximization)

- Setelah data yang hilang “diperkirakan”, perbarui parameter model agar lebih sesuai dengan data yang sudah dilengkapi.

<!-- page 6 -->

# EM Algorithm

4. Ulangi langkah E dan M

- Lakukan langkah E dan M berulang-ulang sampai nilai parameter tidak banyak berubah lagi (artinya sudah konvergen).

5. Hasil akhir

- Diperoleh nilai parameter terbaik yang menggambarkan data, meskipun sebagian informasinya tidak lengkap.

<!-- page 7 -->

<!-- ocr-supplemented -->

# Contoh: Mengisi Data Hilang

## (Estimasi Rata-rata dan Varians)

Terdapat data tinggi badan (dalam cm): 𝑋=[160,165,?,170,?,175] Tanda “?” artinya nilai hilang (missing). Akan memperkirakan μ dan σ² menggunakan EM.

$X = [160, 165, ?, 170, ?, 175]$

Akan memperkirakan $\mu$ dan $\sigma^2$ menggunakan EM.

<!-- page 8 -->

<!-- ocr-supplemented -->

# Langkah-langkah EM

Langkah 1. Inisialisasi Tebak awal:

$$
\mu^{(0)} = 165, \quad \sigma^{2(0)} = 25
$$

(berarti simpangan baku awal 5 cm) Langkah 2. E-step (Estimasi Nilai Hilang)

- Isi nilai hilang dengan nilai harapan berdasarkan parameter saat ini, yaitu rata-rata (μ).

- Data lengkap sementara:

  - 𝑋=[160,165,?,170,?,175]

  - 𝑋 = 160 165 165 170 165 175

<!-- page 9 -->

<!-- ocr-supplemented -->

# Langkah-langkah EM

Langkah 3. M-step (Update Parameter Baru) Hitung mean dan varians baru dari data hasil E-step.

$$
\mu^{(1)} = \frac{160 + 165 + 165 + 170 + 165 + 175}{6} = \frac{1000}{6} = 166.67
$$

$$
\sigma^{2(1)} = \frac{1}{6} \sum (x_i - \mu^{(1)})^2
$$

$$
= \frac{(160 - 166.67)^2 + (165 - 166.67)^2 + (165 - 166.67)^2 + (170 - 166.67)^2 + (165 - 166.67)^2 + (175 - 166.67)^2}{6}
$$

$$
= \frac{(44.44 + 2.78 + 2.78 + 11.11 + 2.78 + 69.44)}{6} = 22.56
$$

Jadi:

$$
\mu^{(1)} = 166.67, \quad \sigma^{2(1)} = 22.56
$$

<!-- page 10 -->

<!-- ocr-supplemented -->

# Langkah-langkah EM

Iterasi 2 E-step: isi nilai hilang dengan mean baru

$$
X = [160, 165, 166.67, 170, 166.67, 175]
$$

M-step: hitung ulang mean:

$$
\mu^{(2)} = \frac{160 + 165 + 166.67 + 170 + 166.67 + 175}{6} = 167.22
$$

Hitung varians baru ( $\sigma^2$ ):

$$
\sigma^{2(2)} = \frac{(160 - 167.22)^2 + (165 - 167.22)^2 + (166.67 - 167.22)^2 + (170 - 167.22)^2 + (166.67 - 167.22)^2 + (175 - 167.22)^2}{6}
$$

$$
= \frac{52.13 + 4.93 + 0.30 + 7.73 + 0.30 + 60.47}{6} = 20.31
$$

$$
\Rightarrow \mu^{(2)} = 167.22, \quad \sigma^{2(2)} = 20.31
$$

<!-- page 11 -->

<!-- ocr-supplemented -->

# Langkah-langkah EM

Iterasi 3 Isi nilai hilang dengan 167.22 → perbarui μ dan σ² sedikit lagi → hasil akhirnya mendekati:

$$
\mu^* \approx 167.5, \quad \sigma^{2*} \approx 19.8
$$

<!-- page 12 -->

# Proses Iterasi

E-step: isi nilai hilang dengan tebakan terbaik (berdasarkan rata- rata saat ini).

M-step: hitung kembali parameter (rata-rata dan varians) dari data lengkap hasil E-step.

Ulangi sampai parameter tidak berubah banyak → konvergen.

| Iterasi | μ (mean) | σ² (varians) |
|---|---|---|
| 0 | 165.00 | 25.00 |
| 1 | 166.67 | 22.56 |
| 2 | 167.22 | 20.31 |
| 3 | 167.47 | 19.80 |
| Akhir | 167.5 | ≈19.8 |

<!-- page 13 -->

DBSCAN Clustering

<!-- page 14 -->

# Apa itu DBSCAN?

- DBSCAN: Density-based Spasial Clustering of Applications with Noise.

- DBSCAN adalah algoritma clustering berbasis kepadatan (density).

- Mengelompokkan titik-titik yang berdekatan secara padat, dan mengabaikan titik yang tersebar jauh (noise).

- Cocok untuk data dengan bentuk klaster tidak teratur.

<!-- page 15 -->

# K-Means vs DBSCAN

- Terdapat point yang

- Tidak memesahkan seharusnya tidak point-point yang terpilih berada pada kelompok kedalam kateori outlier. manapun.

![K-Means clustering diagram with red, blue, and orange clusters and gray outliers.](assets/ml-p3-em-and-dbscan-algorithm/page-0015-fig1.png)

![DBSCAN clustering diagram with red, blue, and orange clusters and gray outliers, plus a globe logo.](assets/ml-p3-em-and-dbscan-algorithm/page-0015-fig2.png)

<!-- page 16 -->

# Konsep Kepadatan dalam DBSCAN

- DBSCAN menggunakan dua parameter penting:

  - ε (Epsilon): radius maksimum untuk mencari tetangga suatu titik.

  - MinPts: jumlah minimal titik dalam radius ε agar disebut padat (dense region).

- Jika suatu titik memiliki ≥ MinPts tetangga dalam radius ε → disebut core point.

![Diagram (b) showing overlapping ε-radius circles around points x, y, z with MinPts=6.](assets/ml-p3-em-and-dbscan-algorithm/page-0016-fig1.png)

<!-- page 17 -->

# Tiga Jenis Titik dalam DBSCAN

- Core Point: memiliki ≥ MinPts titik dalam radius ε, merupakan titik inti area padat.

- Border Point: memiliki < MinPts tapi berada dekat dengan core point (pinggir klaster).

- Noise (Outlier): tidak memenuhi dua kondisi di atas, bukan bagian dari klaster manapun.

![Gambar halaman 17](assets/ml-p3-em-and-dbscan-algorithm/page-0017-fig1.png)

*(Tabel nilai chart tidak disertakan: ekstraksi OCR-nya aproksimatif, gambar di atas adalah sumbernya.)*

<!-- page 18 -->

# Cara Kerja DBSCAN

1. Pemilihan Parameter

- Pilih ε (epsilon): Jarak maksimum antara dua titik agar keduanya dianggap sebagai tetangga.

- Pilih MinPts: Jumlah minimum titik yang dibutuhkan untuk membentuk suatu wilayah padat (dense region).

2. Pilih Titik Awal

- Algoritma memulai dari satu titik acak yang belum dikunjungi di dalam dataset.

3. Periksa Lingkungan Sekitar (Neighborhood)

- Algoritma mencari semua titik yang berada dalam jarak ε dari titik awal tersebut.

- Jika jumlah titik tetangga kurang dari MinPts, maka titik tersebut untuk sementara diberi label noise (bukan bagian dari klaster).

- Jika terdapat setidaknya MinPts titik dalam jarak ε, maka titik tersebut diberi label sebagai core point, dan klaster baru mulai dibentuk.

<!-- page 19 -->

# Cara Kerja DBSCAN

4. Perluas Klaster (Cluster Expansion)

- Semua titik tetangga dari core point ditambahkan ke dalam klaster.

- Untuk setiap titik tetangga:

  - Jika titik tersebut juga merupakan core point, maka semua tetangganya juga ditambahkan ke klaster secara rekursif.

  - Jika titik tersebut bukan core point, maka diberi label sebagai border point, dan perluasan berhenti di situ.

5. Ulangi Proses

- Algoritma berpindah ke titik lain yang belum dikunjungi dalam dataset. Langkah (3) dan (4) diulangi hingga semua titik telah diperiksa.

<!-- page 20 -->

# Cara Kerja DBSCAN

6. Finalisasi Klaster

- Setelah semua titik diproses, algoritma mengidentifikasi seluruh klaster yang terbentuk.

- Titik-titik yang sebelumnya dilabeli noise mungkin berubah menjadi border point jika ternyata berada dalam jarak ε dari suatu core point.

7. Penentuan Noise

- Titik-titik yang tidak termasuk dalam klaster mana pun tetap diklasifikasikan sebagai noise.

<!-- page 21 -->

# Kelebihan dan Kelemahan DBSCAN

- Kelebihan:

  - Tidak perlu menentukan jumlah klaster di awal.

  - Mendeteksi bentuk klaster yang kompleks.

  - Mampu mengenali noise (outlier).

- Kelemahan:

  - Sulit menentukan nilai ε dan MinPts yang tepat.

  - Tidak cocok untuk data dengan kepadatan klaster yang sangat bervariasi.

<!-- page 22 -->

# 2. Contoh Data Sederhan

Misalkan kita punya 6 titik di garis 1 dimensi. Set parameter ε = 2 dan MinPts = 2

| Titik | Posisi (x) |
|---|---|
| A | 1 |
| B | 2 |
| C | 3 |
| D | 8 |
| E | 9 |
| F | 25 |

<!-- page 23 -->

<!-- ocr-supplemented -->

# Langkah-langkah Perhitungan

1) Titik & posisi A: 1 B: 2 C: 3 D: 8 E: 9 F: 25 Parameter: ε = 2, MinPts = 2

A: 1 B: 2 C: 3 D: 8 E: 9 F: 25

Parameter: $\varepsilon = 2$ , MinPts = 2

<!-- page 24 -->

# Langkah-langkah Perhitungan

## Manual

2) Cari tetangga tiap titik (jarak ≤ ε) Karena ini 1-D, jarak = selisih nilai posisi.

- A (1): tetangga dalam ε = {A(1), B(2), C(3)} → |Nε(A)| = 3

- B (2): tetangga = {B(2), A(1), C(3)} → |Nε(B)| = 3

- C (3): tetangga = {C(3), B(2), A(1)} → |Nε(C)| = 3

- D (8): tetangga = {D(8), E(9)} → |Nε(D)| = 2

- E (9): tetangga = {E(9), D(8)} → |Nε(E)| = 2

- F (25): tetangga = {F(25)} → |Nε(F)| = 1

<!-- page 25 -->

# Langkah-langkah Perhitungan

## Manual

3) Klasifikasi core / border / noise Kriteria core: |Nε| ≥ MinPts (≥2)

- A: 3 ≥ 2 → Core

- B: 3 ≥ 2 → Core

- C: 3 ≥ 2 → Core

- D: 2 ≥ 2 → Core

- E: 2 ≥ 2 → Core

- F: 1 < 2 → Noise

<!-- page 26 -->

# Langkah-langkah Perhitungan

## Manual

5) Hasil akhir

- Cluster 1: {A, B, C} (posisi 1,2,3)

- Cluster 2: {D, E} (posisi 8,9)

- Noise: {F} (posisi 25)

<!-- page 27 -->

# Contoh 2

## Parameter:

- ε (jarak maksimum) = 2

- MinPts = 2

| Titik | x | y |
|---|---|---|
| A | 1 | 1 |
| B | 2 | 1 |
| C | 2 | 2 |
| D | 8 | 8 |
| E | 8 | 9 |
| F | 25 | 25 |

<!-- page 28 -->

# Penyelesaian

## Langkah 1. Hitung jarak antar titik (Euclidean

## distance)

| Dari/Ke | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| A | 0 | 1 | 1.41 | 9.90 | 10.63 | 33.94 |
| B | 1 | 0 | 1 | 9.22 | 9.90 | 33.23 |
| C | 1.41 | 1 | 0 | 8.48 | 9.22 | 32.53 |
| D | 9.90 | 9.22 | 8.48 | 0 | 1 | 24.04 |
| E | 10.63 | 9.90 | 9.22 | 1 | 0 | 23.34 |
| F | 33.94 | 33.23 | 32.53 | 24.04 | 23.34 | 0 |

<!-- page 29 -->

- 2) Tetangga dalam radius ε = 2 (sertakan titik itu sendiri)

# Penyelesaian

Langkah 2. Tentukan tetangga dalam radius ε = 2

- Nε(A) = {A, B, C} → |Nε(A)| = 3 Dari/K A B

- Nε(B) = {B, A, C} → |Nε(B)| = 3 e

- Nε(C) = {C, A, B} → |Nε(C)| = 3 A 0 1

- Nε(D) = {D, E} → |Nε(D)| = 2 B 1 0

- Nε(E) = {E, D} → |Nε(E)| = 2 C 1.41 1

- Nε(F) = {F} → |Nε(F)| = 1 D 9.90 9.22 E 10.63 9.90 F 33.94 33.23

| C | D |
|---|---|
| 1.41 | 9.90 |
| 1 | 9.22 |
| 0 | 8.48 |
| 8.48 | 0 |
| 9.22 | 1 |
| 32.53 | 24.04 |

| E | F |
|---|---|
| 10.63 | 33.94 |
| 9.90 | 33.23 |
| 9.22 | 32.53 |
| 1 | 24.04 |
| 0 | 23.34 |
| 23.34 | 0 |

<!-- page 30 -->

# Penyelesaian

Langkah 3. Tentukan jenis titik

- Titik core: jumlah tetangga (termasuk dirinya) ≥ MinPts = 2

- Titik border: bukan core tapi tetangga dari core

- Titik noise: bukan core dan bukan tetangga core

Kriteria core: |Nε| ≥ MinPts (≥2)

- A: 3 ≥ 2 → Core

- B: 3 ≥ 2 → Core

- C: 3 ≥ 2 → Core

- D: 2 ≥ 2 → Core

- E: 2 ≥ 2 → Core

- F: 1 < 2 → Noise

<!-- page 31 -->

# Penyelesaian

Langkah 4. Bentuk cluster

- Mulai dari A (core) → tambahkan B, C → karena B & C juga core dan hanya berhubungan satu sama lain, Cluster 1 = {A, B, C}.

- Lanjut D (core) → tambahkan E → Cluster 2 = {D, E}.

- F tidak terhubung ke siapa pun → Noise = {F}.

Hasil Akhir:

- Cluster 1: {A, B, C} (sekitar (1,1)-(2,2))

- Cluster 2: {D, E} (sekitar (8,8)-(8,9))

- Noise: {F} (25,25)

<!-- page 32 -->

<!-- ocr-supplemented -->

# Soal 1

Terdapat data berat badan (dalam kg) sebagai berikut: 𝑋=[55,60,z,65,70,z,75,80] Variabel z menunjukkan data yang hilang (missing value). Asumsikan bahwa data mengikuti distribusi normal.. Tunjukkan langkah iterasi pertama (E-step dan M-step) dengan asumsi awal:

$$
\mu^{(0)} = 65 \text{ dan } (\sigma^2)^{(0)} = 25.
$$

<!-- page 33 -->

# Soal 2

Misalkan terdapat 7 titik pada bidang 2 dimensi berikut.Gunakan parameter ε = 3 dan MinPts = 3 untuk melakukan klasterisasi dengan algoritma DBSCAN. 1. Tentukan titik mana saja yang termasuk core point, border point, dan

noise point.

2. Sebutkan hasil akhir cluster yang terbentuk.

| Titik | x | y |
|---|---|---|
| A | 1 | 1 |
| B | 2 | 2 |
| C | 3 | 2 |
| D | 10 | 10 |
| E | 11 | 10 |
| F | 11 | 11 |
| G | 25 | 25 |

<!-- page 34 -->

<!-- ocr-supplemented -->

TERIMAKASIH

TERIMAKASIH
