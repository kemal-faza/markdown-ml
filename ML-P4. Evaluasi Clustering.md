<!-- converted from ML-P4. Evaluasi Clustering.pdf; teks dari text layer PDF (geometri pdftotext -bbox-layout), figur dan rumus dari LightOnOCR-3-4B grounding di Google Colab (T4); 23 halaman; halaman bertanda <!-- ocr-supplemented --> memakai badan teks dari OCR (halaman 4, 7, 8, 9, 10, 12, 13, 15, 16, 17, 21, 22, 23) -->

<!-- page 1 -->

# Evaluasi Clustering

Dr. Sutikno

<!-- page 2 -->

# Evaluasi Clustering

- Menilai kualitas hasil pengelompokan.

- Membandingkan beberapa metode atau parameter clustering.

- Menentukan jumlah cluster terbaik (nilai k optimal).

<!-- page 3 -->

# Evaluasi Internal

- Menilai hasil clustering berdasarkan data dan hasil cluster itu sendiri, tanpa memerlukan label kelas.

- Tujuannya: mengukur kepadatan (compactness) dan pemisahan (separation) antar cluster.

- Metrik:

  - Silhouette Coefficient (SC)

  - Sum of Squared Errors (SSE) / Within-Cluster Sum of Squares (WCSS)→

  - Davies–Bouldin Index (DBI)

  - Dunn Index

<!-- page 4 -->

<!-- ocr-supplemented -->

# Silhouette Coefficient (SC)

- Kombinasi antara jarak intra-cluster dan inter-cluster.

- 𝑎(𝑖): rata-rata jarak data i ke data lain dalam cluster yang sama

- 𝑏(𝑖): jarak rata-rata ke cluster terdekat lain

- Nilai SC:

  - +1 → data sangat sesuai dengan clusternya

  - 0 → data di perbatasan antar cluster

  - −1 → data salah cluster

$$
s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}
$$

<!-- page 5 -->

# Contoh Soal

## Silhouette Coefficient (SC)

Diberikan hasil clustering dari 6 titik data. Hitung nilai Silhouette Coefficient (SC) untuk setiap titik dan rata-rata keseluruhan. Gunakan jarak Euclidean:

| Titik | Koordinat (x, y) | Cluster |
|---|---|---|
| A | (1, 2) | C₁ |
| B | (2, 1) | C₁ |
| C | (2, 2) | C₁ |
| D | (6, 5) | C₂ |
| E | (7, 5) | C₂ |
| F | (6, 6) | C₂ |

<!-- page 6 -->

# Langkah-Langkah penyelesaian

## Langkah 1: Hitung jarak antar titik

| Titik | Koordinat (x, y) | Cluster |
|---|---|---|
| A | (1, 2) | C₁ |
| B | (2, 1) | C₁ |
| C | (2, 2) | C₁ |
| D | (6, 5) | C₂ |
| E | (7, 5) | C₂ |
| F | (6, 6) | C₂ |

| Pasangan | Jarak (d) |
|---|---|
| A–B | √((1−2)²+(2−1)²)=√2=1.414 |
| A–C | √((1−2)²+(2−2)²)=√1=1.000 |
| A–D | √((1−6)²+(2−5)²)=√34=5.831 |
| A–E | √((1−7)²+(2−5)²)=√45=6.708 |
| A–F | √((1−6)²+(2−6)²)=√41=6.403 |
| B–C | √((2−2)²+(1−2)²)=1.000 |
| B–D | √((2−6)²+(1−5)²)=√32=5.657 |
| B–E | √((2−7)²+(1−5)²)=√41=6.403 |
| B–F | √((2−6)²+(1−6)²)=√41=6.403 |
| C–D | √((2−6)²+(2−5)²)=√25=5.000 |
| C–E | √((2−7)²+(2−5)²)=√34=5.831 |
| C–F | √((2−6)²+(2−6)²)=√32=5.657 |
| D–E | √((6−7)²+(5−5)²)=1.000 |
| D–F | √((6−6)²+(5−6)²)=1.000 |
| E–F | √((7−6)²+(5−6)²)=√2=1.414 |

<!-- page 7 -->

<!-- ocr-supplemented -->

# Langkah-Langkah penyelesaian

Langkah 2: Hitung a(i): rata-rata jarak titik i ke semua titik lain dalam cluster yang sama. Cluster C₁ = {A, B, C} Cluster C₂ = {D, E, F} Untuk Cluster C₁: a(A) = (d(A,B) + d(A,C)) / 2 = (1.414 + 1.000) / 2 = 1.207 a(B) = (d(B,A) + d(B,C)) / 2 = (1.414 + 1.000) / 2 = 1.207 a(C) = (d(C,A) + d(C,B)) / 2 = (1.000 + 1.000) / 2 = 1.000 Untuk Cluster C₂: a(D) = (d(D,E) + d(D,F)) / 2 = (1.000 + 1.000) / 2 = 1.000 a(E) = (d(E,D) + d(E,F)) / 2 = (1.000 + 1.414) / 2 = 1.207 a(F) = (d(F,D) + d(F,E)) / 2 = (1.000 + 1.414) / 2 = 1.207

$a(A) = (d(A,B) + d(A,C)) / 2 = (1.414 + 1.000) / 2 = \boxed{1.207}$

$a(B) = (d(B,A) + d(B,C)) / 2 = (1.414 + 1.000) / 2 = \boxed{1.207}$

$a(C) = (d(C,A) + d(C,B)) / 2 = (1.000 + 1.000) / 2 = \boxed{1.000}$

$a(D) = (d(D,E) + d(D,F)) / 2 = (1.000 + 1.000) / 2 = \boxed{1.000}$

$a(E) = (d(E,D) + d(E,F)) / 2 = (1.000 + 1.414) / 2 = \boxed{1.207}$

$a(F) = (d(F,D) + d(F,E)) / 2 = (1.000 + 1.414) / 2 = \boxed{1.207}$

<!-- page 8 -->

<!-- ocr-supplemented -->

# Langkah-Langkah penyelesaian

Langkah 3: Hitung b(i), rata-rata jarak titik i ke semua titik di cluster terdekat lainnya. Untuk Cluster C₁ (bandingkan dengan C₂): b(A) = (d(A,D) + d(A,E) + d(A,F)) / 3 = (5.831 + 6.708 + 6.403) / 3 = 6.314 b(B) = (d(B,D) + d(B,E) + d(B,F)) / 3 = (5.657 + 6.403 + 6.403) / 3 = 6.154 b(C) = (d(C,D) + d(C,E) + d(C,F)) / 3 = (5.000 + 5.831 + 5.657) / 3 = 5.496 Untuk Cluster C₂ (bandingkan dengan C₁): b(D) = (d(D,A) + d(D,B) + d(D,C)) / 3 = (5.831 + 5.657 + 5.000) / 3 = 5.496 b(E) = (d(E,A) + d(E,B) + d(E,C)) / 3 = (6.708 + 6.403 + 5.831) / 3 = 6.314 b(F) = (d(F,A) + d(F,B) + d(F,C)) / 3 = (6.403 + 6.403 + 5.657) / 3 = 6.154

$b(A) = (d(A,D) + d(A,E) + d(A,F)) / 3 = (5.831 + 6.708 + 6.403) / 3 = 6.314$

$b(B) = (d(B,D) + d(B,E) + d(B,F)) / 3 = (5.657 + 6.403 + 6.403) / 3 = 6.154$

$b(C) = (d(C,D) + d(C,E) + d(C,F)) / 3 = (5.000 + 5.831 + 5.657) / 3 = 5.496$

$b(D) = (d(D,A) + d(D,B) + d(D,C)) / 3 = (5.831 + 5.657 + 5.000) / 3 = 5.496$

$b(E) = (d(E,A) + d(E,B) + d(E,C)) / 3 = (6.708 + 6.403 + 5.831) / 3 = 6.314$

$b(F) = (d(F,A) + d(F,B) + d(F,C)) / 3 = (6.403 + 6.403 + 5.657) / 3 = 6.154$

<!-- page 9 -->

<!-- ocr-supplemented -->

# Langkah-Langkah penyelesaian

$$
s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}
$$

Langkah 4: Hitung s(i)

| Titik | a(i) | b(i) | s(i) |
|---|---|---|---|
| A | 1.207 | 6.314 | (6.314−1.207)/6.314 = 0.808 |
| B | 1.207 | 6.154 | (6.154−1.207)/6.154 = 0.804 |
| C | 1.000 | 5.496 | (5.496−1.000)/5.496 = 0.818 |
| D | 1.000 | 5.496 | (5.496−1.000)/5.496 = 0.818 |
| E | 1.207 | 6.314 | (6.314−1.207)/6.314 = 0.808 |
| F | 1.207 | 6.154 | (6.154−1.207)/6.154 = 0.804 |

Rata-rata Silhouette Coefficient (SC) SC = (0.808 + 0.804 + 0.818 + 0.818 + 0.808 + 0.804) / 6 SC = 4.860 / 6 = 0.810 Kesimpulan: Nilai rata-rata Silhouette Coefficient (SC) = 0.81, Karena nilainya mendekati 1, maka hasil clustering tergolong baik

<!-- page 10 -->

<!-- ocr-supplemented -->

# Sum of Squared Errors (SSE) / Within-

## Cluster Sum of Squares (WCSS)

- Mengukur seberapa dekat data dengan pusat clusternya.

- Nilai SSE kecil → cluster lebih padat.

  - xi​: titik data ke-i •𝜇𝑗 :pusat (centroid) cluster ke-j •∣∣ 𝑥𝑖 − 𝜇𝑗 ∣∣2 :jarak kuadrat antara titik data dan pusat cluster-nya

$$
SSE = \sum_{i=1}^{k} \sum_{x \in C_i} \|x - \mu_i\|^2
$$

<!-- page 11 -->

# Contoh SSE/WCSS

Diketahui hasil clustering K-Means menghasilkan 2 cluster berikut:

- Cluster 1: (1, 2), (2, 1), (1, 1)

- Cluster 2: (5, 6), (6, 5), (5, 5)

Langkah 1: Hitung centroid tiap cluster

- Cluster 1: C₁ = ((1+2+1)/3 , (2+1+1)/3) C₁ = (1.33 , 1.33)

- Cluster 2: C₂ = ((5+6+5)/3 , (6+5+5)/3) C₂ = (5.33 , 5.33)

<!-- page 12 -->

<!-- ocr-supplemented -->

# Contoh SSE/WCSS

Langkah 2: Hitung SSE per cluster

$$
SSE_1 = \Sigma \text{ (jarak tiap titik ke } C_1)^2
$$

$$
= (\sqrt{((1-1.33)^2 + (2-1.33)^2)})^2 + (\sqrt{((2-1.33)^2 + (1-1.33)^2)})^2 + (\sqrt{((1-1.33)^2 + (1-1.33)^2)})^2
$$

$$
= (0.745)^2 + (0.745)^2 + (0.471)^2
$$

$$
= 0.555 + 0.555 + 0.222
$$

$$
= 1.332
$$

$$
SSE_2 = \Sigma \text{ (jarak tiap titik ke } C_2)^2
$$

$$
= (\sqrt{((5-5.33)^2 + (6-5.33)^2)})^2 + (\sqrt{((6-5.33)^2 + (5-5.33)^2)})^2 + (\sqrt{((5-5.33)^2 + (5-5.33)^2)})^2
$$

$$
= (0.745)^2 + (0.745)^2 + (0.471)^2
$$

$$
= 0.555 + 0.555 + 0.222
$$

$$
= 1.332
$$

Langkah 3: Hitung total SSE SSE total = SSE₁ + SSE₂ SSE total = 1.332 + 1.332 = 2.664

$$
SSE \text{ total} = SSE_1 + SSE_2
$$

<!-- page 13 -->

<!-- ocr-supplemented -->

# Davies–Bouldin Index (DBI)

- Mengukur seberapa mirip antar cluster.

- Nilai DBI kecil → cluster lebih baik (jauh dan padat).

$$
DBI = \frac{1}{k} \sum_{i=1}^{k} \max_{j \ne i} \left( \frac{S_i + S_j}{M_{ij}} \right)
$$

<!-- tabel dari OCR -->
| $k$ | Jumlah cluster |
|---|---|
| $S_i$ | Rata-rata jarak dalam cluster (intra-cluster distance) antara titik-titik dalam cluster $i$ dan centroid-nya $c_i$ . Ini mengukur kompaksi cluster. |
| $M_{ij}$ | Jarak antar centroid dari cluster $i$ dan cluster $j$ . Ini mengukur separasi antar cluster. |
| $\frac{S_i + S_j}{M_{ij}}$ | Rasio antara total dispersi dua cluster dan jarak antar pusatnya (mengukur seberapa “berdekatan” dua cluster). |
| $\max_{j \ne i}$ | Untuk setiap cluster $i$ , diambil rasio terburuk (nilai terbesar) dibanding cluster lain $j$ . |

<!-- page 14 -->

# Contoh Soal

## Davies–Bouldin Index (DBI)

Diketahui 6 titik data dua dimensi dan hasil clustering sebagai berikut (perhatikan: setiap cluster berisi titik yang tidak berurutan indeksnya):

- P₁ (1, 2) → C₁

- P₂ (2, 1) → C₂

- P₃ (3, 4) → C₃

- P₄ (8, 7) → C₂

- P₅ (5, 5) → C₁

- P₆ (9, 6) → C₃

Hitung nilai Davies–Bouldin Index (DBI) untuk clustering tersebut. Gunakan jarak Euclidean.

<!-- page 15 -->

<!-- ocr-supplemented -->

# Contoh Soal

## Davies–Bouldin Index (DBI)

Langkah 1 — Tentukan anggota tiap cluster dan centroidnya

- Cluster C₁ = {P₁(1,2), P₅(5,5)} 1+5 2+5 𝜇1 = ( 2 , ) = 3.0 3.5 2 • Cluster C₂ = {P₂(2,1), P₄(8,7)} 2+8 1+7 𝜇2 = ( 2 , ) = 5.0 4.0 2 • Cluster C₃ = {P₃(3,4), P₆(9,6)} 3+9 4+6 𝜇3 = ( 2 , 2 ) = 6.0 5.0

$\mu_1 = \left(\frac{1 + 5}{2}, \frac{2 + 5}{2}\right) = (3.0, 3.5)$

$\mu_2 = \left(\frac{2 + 8}{2}, \frac{1 + 7}{2}\right) = (5.0, 4.0)$

$\mu_3 = \left(\frac{3 + 9}{2}, \frac{4 + 6}{2}\right) = (6.0, 5.0)$

<!-- page 16 -->

<!-- ocr-supplemented -->

# Contoh Soal

## Davies–Bouldin Index (DBI)

Langkah 2 — Hitung 𝑆𝑖 (rata-rata jarak tiap titik ke centroid cluster) Untuk C₁: • d(P₁, μ₁) = √((1−3.0)² + (2−3.5)²) = √(4 + 2.25) = √6.25 = 2.500 • d(P₅, μ₁) = √((5−3.0)² + (5−3.5)²) = √(4 + 2.25) = 2.500 • 𝑆1 = 2.500 + 2.500 /2 = 2.500 Dengan cara yang sama untuk C₂ dan C₃ hasilnya adalah

$S_2 = 4.243$ , $S_3 = 3.162$

𝑆2 = 4.243, 𝑆3 = 3.162

## Langkah 3 — Hitung jarak antar centroid 𝑀𝑖𝑗

- 𝑀12 = 𝑑 𝜇1 𝜇2 = ൬3.0 − 5.0)2 + ቀ3.5 − 4.0)2 = 4 + 0.25 = 4.25 = 2.062

- dengan cara yang sama maka nilai 𝑀13 = 3.354, 𝑀23 = 1.414.

<!-- page 17 -->

<!-- ocr-supplemented -->

# Contoh Soal

## Davies–Bouldin Index (DBI)

𝑆𝑖+𝑆𝑗

## Langkah 4 — Hitung rasio 𝑅𝑖𝑗 = 𝑀 𝑖𝑗

𝑆 +𝑆 2.500+4.243 6.743

- 1 2 = = = 3.271 𝑅12 = 𝑀 2.062 2.062 12 𝑆 +𝑆 2.500+3.162 5.662

- 1 3 = = = 1.688 𝑅13 = 𝑀 3.354 3.354 13 𝑆 +𝑆 4.243+3.162 7.405

- 2 3 = = = 5.236 𝑅23 = 𝑀 1.414 1.414 23 Langkah 5 — Untuk tiap cluster i, ambil

- Langkah 6 — Hitung DBI

- $R_2 = \max(R_{21}, R_{23}) = \max(3.271, 5.236) = 5.236$

- $R_3 = \max(R_{31}, R_{32}) = \max(1.688, 5.236) = 5.236$

Jumlah cluster 𝑘 = 3. 1 1 13.743

𝐷𝐵𝐼 = 3 𝑅1 + 𝑅2 + 𝑅3 = 3.271 + 5.236 + 5.236 = = 4.581

3 3

<!-- page 18 -->

# Contoh Soal

## Davies–Bouldin Index (DBI)

- Hasil akhir dan interpretasi singkat

- 𝑆1 = 2.500

- 𝑆2 = 4.243

- 𝑆3 = 3.162

- 𝑀12 = 2.062, 𝑀13 = 3.354, 𝑀23 = 1.414

- DBI = 4.581

- Interpretasi: Nilai DBI relatif besar → kualitas clustering kurang baik. Penyebab utama: beberapa centroid sangat dekat satu sama lain dibandingkan dengan dispersi cluster (mis. 𝑀23kecil sementara 𝑆2dan 𝑆3cukup besar), sehingga menghasilkan rasio 𝑅23besar yang meningkatkan DBI. Untuk memperbaiki DBI, pertimbangkan penataan ulang cluster (mis. ubah inisialisasi K-Means, jumlah cluster, atau fitur/normalisasi).

<!-- page 19 -->

# Menentukan Jumlah Cluster

## Optimal

- Elbow Method (Metode Siku)

  - Plot nilai SSE terhadap jumlah cluster k.

  - Titik “siku” (di mana penurunan SSE mulai melambat) → jumlah cluster optimal.

- Silhouette Method

  - Hitung average silhouette score untuk setiap k.

  - Nilai maksimum → jumlah cluster terbaik.

- Gap Statistic

  - Bandingkan hasil clustering dengan distribusi acak data.

  - Pilih k dengan nilai gap tertinggi.

<!-- page 20 -->

# Contoh

Diberikan 8 titik dua dimensi berikut. Kita ingin menentukan jumlah cluster (k) yang paling optimal.

| Titik | X | Y |
|---|---|---|
| P₁ | 1 | 2 |
| P₂ | 1.5 | 1.8 |
| P₃ | 3 | 3 |
| P₄ | 5 | 8 |
| P₅ | 6 | 8 |
| P₆ | 6 | 9 |
| P₇ | 7 | 8 |
| P₈ | 8 | 9 |

<!-- page 21 -->

<!-- ocr-supplemented -->

# Elbow Method

## Hitung SSE untuk setiap K=1, 2, 3, 4, 5

300

260

| K | SSE | 250 |
|---|---|---|
| 1 | 260.0 | 200 |
| 2 | 90.0 | SSE 150 |

Tentukan “titik siku” (Elbow Point) •Penurunan terbesar terjadi dari k = 1 ke k = 3. •Setelah k = 3, penurunan SSE menjadi kecil (melambat). •Titik tersebut disebut Elbow Point, di mana penambahan jumlah cluster tidak lagi meningkatkan hasil signifikan. Jumlah cluster optimal: K=3

| 3 | 32.0 |
|---|---|
| 4 | 30.0 |
| 5 | 29.2 |

100 90

50 32 30 29,2

0

1 2 3 4 5

K

![Gambar halaman 21](assets/ml-p4-evaluasi-clustering/page-0021-fig1.png)

*(Tabel nilai chart tidak disertakan: ekstraksi OCR-nya aproksimatif, gambar di atas adalah sumbernya.)*

$$
SSE = \sum_{i=1}^{k} \sum_{x \in C_i} \|x - \mu_i\|^2
$$

<!-- page 22 -->

<!-- ocr-supplemented -->

# SILHOUETTE METHOD

$$
s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))}
$$

## Silhouette

| K | Rata-rata Silhouette Score |
|---|---|
| 2 | 0.51 |
| 3 | 0.68 |
| 4 | 0.59 |
| 5 | 0.48 |

- Nilai Silhouette tertinggi menunjukkan cluster paling kompak dan terpisah. •Nilai tertinggi diperoleh saat k = 3 (0.68).

<!-- page 23 -->

<!-- ocr-supplemented -->

TERIMAKASIH

TERIMAKASIH
