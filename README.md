# Prioritas Bantuan Kemiskinan Sulawesi Tenggara

Klasifikasi kedalaman kemiskinan (Logistic Regression vs KNN) yang dilanjutkan dengan Forward Chaining dan Certainty Factor untuk menentukan prioritas bantuan 17 kabupaten/kota di Sulawesi Tenggara.

**Judul paper:** Klasifikasi Kedalaman Kemiskinan Sulawesi Tenggara Menggunakan Logistic Regression dan K-Nearest Neighbors serta Prioritas Bantuan Berbasis Forward Chaining dan Certainty Factor

| | |
|---|---|
| Nama | Putri Aisyiah Wahyuni |
| NIM | E1E125097 |
| Program studi | Teknik Informatika, Fakultas Teknik, Universitas Halu Oleo |
| Mata kuliah | Kecerdasan Buatan (EEA63032) |
| Dosen | Rizal Adi Saputra, S.T., M.Kom. |

## Latar belakang

Anggaran penanggulangan kemiskinan terbatas, sedangkan kondisi tiap kabupaten/kota berbeda. Persentase penduduk miskin (P0) saja belum menunjukkan seberapa jauh pengeluaran penduduk miskin dari garis kemiskinan. Hal itu diukur oleh Indeks Kedalaman Kemiskinan (P1). Proyek ini membuat alat bantu untuk perencana di Bappeda dan Dinas Sosial agar bisa menyusun prioritas bantuan yang alasannya bisa ditelusuri. Sistem ini hanya alat bantu, keputusan akhir tetap di tangan manusia.

## Cara kerja sistem

```
Data kab/kota (CSV)
      |
Pra-pemrosesan (fitur tanpa P1/P2 tahun berjalan, StandardScaler)
      |
Model ML terpilih (LR atau KNN) --> probabilitas kelas = CF fakta
      |                                        |
Indikator wilayah (P0, tren P1, garis kemiskinan)
      +---------------> Forward Chaining + Certainty Factor
                                  |
                 Prioritas P1/P2/P3 + penjelasan (aplikasi Gradio)
```

| Komponen | Isi |
|---|---|
| Machine learning | Logistic Regression dan KNN, dibandingkan dengan baseline "kelas sama dengan tahun lalu" |
| Evaluasi | Pembagian berdasarkan waktu (latih 2019-2023, uji 2024-2025), validasi silang leave-one-year-out, confusion matrix |
| AI klasik | 13 aturan IF-THEN (3 aturan fakta turunan, 10 aturan prioritas) dengan Certainty Factor |
| Aplikasi | Gradio: masukan baru, CF aturan dan ambang premis bisa diubah, aturan aktif ditampilkan |
| Etika | Analisis bias, privasi data, tabel risiko dan mitigasi, kaitan dengan SDG 1 dan SDG 10 |

## Isi repositori

```
.
├── README.md
├── PERNYATAAN_AI.md
├── requirements.txt
├── data/
│   └── dataset_kemiskinan_sultra.csv
├── notebook/
│   └── Putri_E1E125097_v2_tanpa_upload.ipynb
├── paper/
│   └── E1E125097_Paper_Kemiskinan_Sultra_IJAIDM_revisi2.docx
└── gambar/
    └── tampilan_gradio.png
```

## Cara menjalankan

1. Buka notebook di Google Colab (File > Upload notebook, atau buka langsung dari GitHub).
2. Pilih **Runtime > Run all**. Data sudah ada di dalam notebook (variabel `DATA_CSV`), jadi tidak perlu mengunggah file.
3. Pada sel bagian 8, library Gradio dipasang dan aplikasi dijalankan. Tautan `gradio.live` muncul di keluaran sel. **Tautan ini sementara**, jadi sel perlu dijalankan ulang setiap kali demo.

Untuk menjalankan di komputer sendiri:

```bash
pip install -r requirements.txt
```

lalu jalankan sel-sel notebook secara berurutan.

## Data

- Cakupan: 17 kabupaten/kota (15 kabupaten dan 2 kota) di Sulawesi Tenggara, tahun 2019-2025, total 119 observasi.
- Variabel: `is_kota`, `p0`, `garis_kemiskinan`, `garis_kemiskinan_growth_pct`, `p1_tahun_lalu`, `kelas_tahun_lalu` (fitur) dan `label` (target).
- Label dibuat dari P1 tahun berjalan: Rendah (P1 ≤ 0,9), Sedang (0,9 < P1 ≤ 2,0), Tinggi (P1 > 2,0). P1 dan P2 tahun berjalan **tidak dipakai sebagai fitur** untuk mencegah kebocoran data.
- Data berupa agregat tingkat kabupaten/kota, tanpa nama, NIK, atau data rumah tangga.

**Sumber dan lisensi data**

- P0, P1, dan garis kemiskinan berasal dari Susenas yang diterbitkan Badan Pusat Statistik (BPS).
- Data 2018-2022: Pusat Data dan Sistem Informasi Pertanian. (2023). *Buku statistik Pusdatin Kementerian Pertanian 2023*. Kementerian Pertanian Republik Indonesia. https://satudata.pertanian.go.id
- Data 2023-2025: dikumpulkan dari publikasi BPS Provinsi Sulawesi Tenggara. *Persentase penduduk miskin, indeks kedalaman kemiskinan (P1), dan garis kemiskinan menurut kabupaten/kota, Provinsi Sulawesi Tenggara*. https://sultra.bps.go.id
- Tanggal akses: `[isi tanggal akses]`
- Ketentuan penggunaan: data publik dan dipakai dengan mencantumkan sumber sesuai ketentuan penggunaan data BPS. `[isi tautan ketentuan penggunaan/lisensi dari situs BPS]`

**Koreksi dan catatan data**

- Tiga nilai dikoreksi mengikuti dokumen sumber: garis kemiskinan Konawe Utara 2020 (305.100, bukan 505.100), garis kemiskinan Kolaka Timur 2020 (405.341, bukan 405.431), dan P0 Konawe 2022 (12,75, bukan 12,57; masih perlu dikonfirmasi ke BPS).
- Satu nilai janggal dipertahankan seperti tercetak di sumber: garis kemiskinan Konawe Selatan 2019 (438.848, dibanding 219.979 pada 2018 dan 261.382 pada 2020). Nilai ini membuat pertumbuhan garis kemiskinan menjadi +99,5% dan -40,44%.

## Hasil utama

Data uji 2024-2025 (n = 34):

| Model | Akurasi | Macro-F1 |
|---|---|---|
| Baseline (kelas = tahun lalu) | 0,706 | 0,732 |
| Logistic Regression | 0,765 | 0,788 |
| KNN (k = 5) | 0,706 | 0,732 |

Validasi silang leave-one-year-out (n = 119), macro-F1: baseline 0,751; Logistic Regression 0,680; KNN 0,751.

- KNN dipakai sebagai model sistem karena macro-F1 validasi silang pada data latih paling tinggi (0,764 dibanding 0,705).
- Pada data uji Logistic Regression unggul tipis, tetapi selisihnya hanya dua observasi. Pada validasi silang tidak ada model yang melampaui baseline. Nilai tambah sistem ada pada penjelasan aturan yang bisa ditelusuri, bukan pada akurasi.
- Prioritas bantuan 2025: 9 daerah Prioritas 1, 7 daerah Prioritas 2, dan 1 daerah Prioritas 3.
- Tiga daerah dengan keyakinan tertinggi (Buton Utara, Konawe Kepulauan, Muna Barat) ternyata berkelas Sedang pada 2025, jadi keyakinan CF yang tinggi tidak sama dengan ketepatan.

## Keterbatasan

- Data uji hanya 34 observasi dan kelas Rendah hanya 9 observasi, sehingga metrik tidak stabil.
- Nilai CF pakar adalah asumsi penulis dan belum divalidasi pakar.
- Evaluasi prioritas bersifat retrospektif karena tidak ada kebenaran dasar untuk prioritas.
- Data agregat kabupaten/kota bisa menyembunyikan kantong kemiskinan di dalam wilayah.

## Pernyataan penggunaan AI

Ringkasan ada di bawah, rincian lengkap ada di [PERNYATAAN_AI.md](PERNYATAAN_AI.md).

| Alat | Bagian yang dibantu | Cara memeriksa hasil |
|---|---|---|
| Claude (Anthropic) | Kode notebook (metrik, uji sensitivitas, forward chaining, aplikasi Gradio), penjelasan di notebook, penyusunan dan penyederhanaan bahasa paper, README | Lihat PERNYATAAN_AI.md |

## Lisensi

Kode dan dokumen dibuat untuk keperluan tugas mata kuliah. Data tetap mengikuti ketentuan penggunaan sumber aslinya (BPS dan Pusdatin).
