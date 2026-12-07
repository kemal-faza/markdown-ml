# markdown-ml

Catatan kuliah Machine Learning (materi UAS) dalam Markdown, dikonversi dari lima deck PDF.
Teks diambil dari text layer PDF, sedangkan gambar, tabel bergambar, dan rumus LaTeX diambil
dari OCR `lightonai/LightOnOCR-3-4B` (mode grounding).

## Isi

| Berkas | Halaman | Gambar | Tabel dari OCR | Blok rumus |
|---|---:|---:|---:|---:|
| [ML-P1.md](ML-P1.md) | 27 | 6 | 2 | 6 |
| [ML-P2.md](ML-P2.md) | 28 | 2 | 0 | 0 |
| [ML-P3. EM and DBSCAN algorithm.md](ML-P3.%20EM%20and%20DBSCAN%20algorithm.md) | 34 | 5 | 0 | 26 |
| [ML-P4. Evaluasi Clustering.md](ML-P4.%20Evaluasi%20Clustering.md) | 23 | 1 | 0 | 34 |
| [ML-Reinforcement_Learning.md](ML-Reinforcement_Learning.md) | 11 | 2 | 2 | 0 |
| **Total** | **123** | **16** | **4** | **41** |

Gambar ada di `assets/<slug>/page-NNNN-figN.png`.

## Cara membaca penandanya

Tiap halaman diawali `<!-- page N -->` sesuai nomor halaman PDF, jadi mudah dicocokkan dengan
sumber aslinya.

- `<!-- ocr-supplemented -->` — halaman ini memakai teks dari OCR, bukan hanya text layer.
  Terjadi pada halaman yang isinya berupa gambar (misalnya rumus atau tabel yang dicetak
  sebagai grafis).
- `<!-- tabel dari OCR -->` — tabel di bawah penanda ini dibaca model dari gambar, bukan dari
  text layer. Angkanya perlu dicek ke gambar sumber sebelum dipakai untuk hitungan.
- `$$ ... $$` — rumus dalam LaTeX hasil OCR. Rumus ini tidak ada di text layer karena di slide
  aslinya berupa gambar.

## Konversi

1. Struktur halaman direkonstruksi dari geometri `pdftotext -bbox-layout`: baris tabel, kolom
   berdampingan, heading, dan penanda butir disusun ulang secara deterministik.
2. LightOnOCR-3-4B grounding dijalankan pada seluruh 123 halaman (T4, 300 DPI, `do_sample=False`)
   untuk mendapatkan bounding box, deskripsi gambar, dan LaTeX.
3. Kedua sumber digabung menurut posisi vertikalnya, lalu diverifikasi: jumlah halaman cocok
   `pdfinfo`, tautan gambar valid, tidak ada placeholder OCR yang tersisa.

## Keterbatasan

- **ML-P1 halaman 20**: gambar scatter plot disertakan, tetapi deskripsi tabel nilainya dibuang.
  Model mengarang ratusan titik data dari plot dan kehabisan token, jadi tabelnya tidak layak
  dipercaya. Deskripsi pada gambar ditulis manual setelah memeriksa crop.
- **ML-P2 halaman 14–15**: contoh soal dua kolom ditulis sebagai teks berurutan. Isinya lengkap,
  tetapi urutan bacanya tidak mengikuti tata letak slide.
- Crop dendrogram ML-P2 halaman 12 sedikit memotong label sumbu "Anggota"; bounding box dari
  model terlalu ketat di sisi bawah.
- Tabel dan rumus hasil OCR adalah bacaan model. Untuk halaman hitungan, cocokkan dengan
  gambar sumber sebelum memakai angkanya.

## Sumber

Lima deck PDF materi UAS mata kuliah Machine Learning (Dr. Sutikno, Universitas Diponegoro).
Hak atas materi aslinya tetap milik penyusunnya; repositori ini hanya berisi hasil konversi
untuk keperluan belajar.
