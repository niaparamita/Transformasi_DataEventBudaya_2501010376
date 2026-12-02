# Transformasi Data Event Budaya Bali

Proyek praktikum **Modul 09: Transformasi Data** pada mata kuliah Akuisisi dan Manajemen Data.
Notebook ini mengubah data tiket event budaya Bali yang sudah dibersihkan menjadi data yang siap dianalisis, dengan menormalisasi kategori, mem-parsing tanggal berformat campuran, merapikan teks komentar, membuat fitur turunan, mengubah bentuk data (wide dan long), serta melakukan scaling.

**Penulis:** NI MADE NIA PARAMITA

NIM:2501010376


**Notebook utama:** `Transformasi_DataEventBudaya_2501010376_nia(1).ipynb`


---

## Tujuan

1. Menormalisasi kategori dengan *mapping* eksplisit dan mendokumentasikannya dalam JSON.
2. Mem-parsing tanggal yang memiliki lebih dari satu format.
3. Merapikan teks komentar bebas (case folding, tanda baca, stopword).
4. Membuat minimal 6 fitur turunan beserta alasannya.
5. Menyajikan data dalam format wide dan long, lengkap dengan skenario penggunaannya.
6. Membandingkan scaling min-max dan z-score.
7. Menyimpan hasil dan catatan transformasi agar dapat diulang.

## Dataset

**File:** `data/interim/event_budaya_bersih.csv`
**Isi:** 150 transaksi tiket event budaya Bali (Maret–Agustus 2026). Data ini **fiktif** dan tidak memuat data pribadi.

| Kolom | Keterangan |
|---|---|
| `id_tiket` | kode transaksi (TK1000, TK1001, ...) |
| `tanggal_event` | tanggal event, **dua format tercampur** (`YYYY-MM-DD` dan `DD/MM/YYYY`) |
| `nama_event` | 5 event: Festival Layang-Layang, Pesta Kesenian Bali, Ubud Writers Festival, Sanur Village Festival, Festival Seni Badung |
| `kabupaten` | lokasi event |
| `jenis_tiket` | ejaan beragam (Reguler, VIP, Student, Pelajar, dan variasinya) |
| `asal_pengunjung` | ejaan beragam (Domestik, lokal, Mancanegara, WNA, Turis Asing) |
| `jumlah_tiket`, `harga_satuan`, `durasi_menit` | data numerik |
| `komentar` | komentar bebas pengunjung |

## Struktur Folder

```
Transformasi_Data_Event_2501010376/
├── data/
│   ├── raw/          # data mentah (tidak diubah)
│   ├── interim/      # data hasil cleaning (masukan notebook)
│   └── processed/    # data hasil transformasi (keluaran notebook)
├── docs/             # mapping_kategori.json, scaler_params.json, catatan_transformasi.json
├── reports/
│   └── figures/      # grafik hasil analisis
├── Transformasi_DataEventBudaya_2501010376_nia.ipynb
└── README.md
```

## Cara Menjalankan

**Google Colab (sesuai pengaturan notebook):**
1. Buat folder `Transformasi_Data_Event_2501010376` di Google Drive Anda.
2. Unggah `event_budaya_bersih.csv` ke `Transformasi_Data_Event_2501010376/data/interim/`.
3. Buka notebook di Colab, lalu pilih **Runtime → Restart session and run all**.
4. Izinkan akses Google Drive saat diminta. Folder keluaran dibuat otomatis.

**Lokal (Jupyter):** ganti pengaturan `ROOT` di sel pertama dengan jalur folder proyek, lalu hapus bagian `google.colab` (impor dan `drive.mount(...)`). Sel di akhir notebook yang membuat arsip zip dan mengunduhnya juga khusus Colab, jadi lewati bila dijalankan lokal.

**Kebutuhan:** Python 3, `pandas`, `numpy`, `matplotlib`. Pustaka `pyarrow` bersifat opsional (untuk menyimpan parquet; bila tidak ada, bagian itu dilewati otomatis).

## Langkah Transformasi

| Langkah | Isi |
|---|---|
| 1 | Persiapan pustaka dan folder, memuat data |
| 2 | Normalisasi `jenis_tiket` (8 ejaan menjadi 3 kategori) dan `asal_pengunjung` (6 ejaan menjadi 2 kategori) dengan mapping eksplisit; nilai tak dikenal menjadi `Tidak Diketahui`, diuji dengan nilai fiktif dan fungsi audit |
| 3 | Parsing tanggal dua format (101 + 49 baris, 0 gagal), komponen waktu, `high_season`, `hari_libur` |
| 4 | Normalisasi teks komentar |
| 5 | 12 fitur turunan beserta alasan, pertanyaan analisis, dan uji relevansi |
| 6 | Reshape wide ↔ long, dibuktikan dengan `assert`, lengkap dengan skenario penggunaan |
| 7 | Scaling min-max dan z-score pada `total_pendapatan`, dengan perbandingan angka dan histogram |
| 8 | Pengecekan k-anonymity |
| 9 | Menyimpan hasil dan catatan transformasi |

### Fitur turunan

`total_pendapatan`, `harga_per_menit`, `ukuran_pembelian`, `segmen_durasi`, `kategori_harga`, `tiket_harian`, `tiket_ma7`, `delta_tiket`, `hari_ke`, `akhir_pekan`, `high_season`, `ada_keluhan`.

Fitur deret waktu (`tiket_harian`, `tiket_ma7`, `delta_tiket`) dihitung dari **jumlah tiket**, mengikuti konsep contoh dosen. Karena data berisi transaksi (bukan satu baris per hari), tiket dijumlahkan per tanggal dulu pada kalender harian lengkap, baru dihitung rata-rata bergerak 7 hari (`rolling(window=7, min_periods=1)`) dan selisih harian. Hasilnya tidak mengandung `NaN`.

## Keluaran

| Berkas | Isi |
|---|---|
| `data/processed/event_budaya_transformed.csv` | data lengkap hasil transformasi |
| `data/processed/tiket_event_wide.csv` | bentuk wide (event × jenis tiket) |
| `data/processed/tiket_event_long.csv` | bentuk long |
| `data/processed/tiket_harian.csv` | jumlah tiket harian, rata-rata 7 hari, dan selisih harian |
| `data/processed/event_budaya_transformed.parquet` | versi parquet (bila `pyarrow` tersedia) |
| `docs/mapping_kategori.json` | dokumentasi mapping kategori |
| `docs/scaler_params.json` | parameter min-max dan z-score |
| `docs/catatan_transformasi.json` | jejak audit transformasi |
| `reports/figures/` | grafik tren dan perbandingan scaling |

## Ringkasan Temuan

- Festival Layang-Layang memiliki pendapatan tertinggi (Rp21,98 juta); Festival Seni Badung terendah (Rp12,10 juta).
- Pendapatan bulanan tertinggi terjadi pada Mei, bukan pada high season (Juli–Agustus).
- Sekitar 61% komentar mengandung keluhan, terutama soal tempat duduk penuh dan panas, sound system, serta antrean.
- `total_pendapatan` miring ke kanan, sehingga hasil min-max menumpuk di dekat 0, sedangkan z-score tetap memperlihatkan nilai ekstrem.

## Catatan dan Keterbatasan

- Data bersifat fiktif dan hanya 150 baris, sehingga selisih yang kecil tidak dianggap sebagai temuan pasti.
- Daftar `hari_libur` hanya contoh dan perlu diverifikasi dengan kalender resmi.
- `ada_keluhan` berbasis kata kunci sederhana, sehingga komentar campuran ikut terhitung sebagai keluhan.
- Kategori `lokal` pada `asal_pengunjung` dipetakan ke `Domestik`; ubah di `MAPPING_ASAL_EVENT` bila perlu.
- Hari tanpa transaksi dianggap 0 tiket pada fitur harian, sehingga angka harian mengasumsikan data memuat semua transaksi.
- Pada `tiket_ma7`, enam hari pertama dihitung dari data yang tersedia (`min_periods=1`), dan `delta_tiket` hari pertama diisi 0 karena tidak ada hari pembanding.
- Hasil k-anonymity masih 1 pada kombinasi tanggal atau bulan, sehingga data perlu diagregasi lebih kasar sebelum dibagikan.
- Tidak ada API key di dalam notebook dan folder `data/raw` tidak diubah.
