# Transformasi Data Event Budaya Bali

Proyek transformasi data tiket event budaya di Bali (Maret–Agustus 2026): pembersihan kategori, penyeragaman tanggal, normalisasi teks komentar, pembuatan fitur turunan, reshape *wide/long*, dan scaling. Seluruh langkah dijalankan dalam satu notebook yang dapat diulang.

- **Nama:** _isi nama Anda_
- **NIM:** _isi NIM Anda_
- **Mata kuliah / Tugas:** _isi_

---

## Struktur Folder

```
Transformasi/
├── data/
│   ├── interim/                      # data masukan (sudah dibersihkan awal)
│   │   └── event_budaya_bersih.csv
│   └── processed/                    # hasil transformasi
│       ├── event_transformed.csv
│       ├── event_transformed.parquet
│       ├── kunjungan_event_long.csv
│       └── kunjungan_event_wide.csv
├── docs/                             # dokumentasi & parameter agar proses bisa diulang
│   ├── catatan_transformasi.json
│   ├── mapping_kategori.json
│   └── scaler_params.json
├── notebooks/
│   └── Transformasi_Event_Budaya.ipynb
├── reports/
│   └── figures/
│       └── tren_tiket_ma7.png
└── README.md
```

## Ringkasan Data

| Item | Nilai |
|---|---|
| Sumber | `data/interim/event_budaya_bersih.csv` |
| Jumlah baris | 150 transaksi tiket |
| Kolom awal → akhir | 10 → 31 |
| Rentang tanggal | 1 Maret 2026 – 26 Agustus 2026 |
| Event | Festival Layang-Layang, Ubud Writers Festival, Pesta Kesenian Bali, Festival Seni Badung, Sanur Village Festival |
| Wilayah | Denpasar, Badung, Gianyar |
| Total tiket terjual | 643 |

### Kolom asli

| Kolom | Keterangan |
|---|---|
| `id_tiket` | ID transaksi |
| `tanggal_event` | Tanggal event (semula 2 format berbeda) |
| `nama_event` | Nama event |
| `kabupaten` | Lokasi event |
| `jenis_tiket` | Jenis tiket (semula 8 variasi penulisan) |
| `asal_pengunjung` | Asal pengunjung (semula 6 variasi penulisan) |
| `jumlah_tiket` | Jumlah tiket per transaksi (1–8) |
| `harga_satuan` | Harga per tiket (Rp50.000 – Rp250.000) |
| `durasi_menit` | Lama pertunjukan (50–237 menit) |
| `komentar` | Komentar pengunjung |

## Langkah Transformasi

| # | Langkah | Hasil |
|---|---|---|
| 1 | Muat data | 150 baris, tanpa nilai kosong dan tanpa duplikat |
| 2 | Normalisasi kategori | `asal_pengunjung` → **Domestik** (67), **Mancanegara** (83); `jenis_tiket` → **Reguler** (60), **Pelajar** (50), **VIP** (40). Nilai mentah disimpan di `*_raw` |
| 3 | Parsing tanggal | Format `YYYY-MM-DD` (101 baris) dan `DD/MM/YYYY` (49 baris) disatukan, 0 gagal parse. Ditambah `tahun`, `bulan`, `kuartal`, `hari`, `minggu_ke`, `akhir_pekan`, `high_season`, `hari_libur` |
| 4 | Normalisasi teks | `komentar` → `komentar_bersih` (huruf kecil, tanpa tanda baca) → `komentar_token` (tanpa stopword) + `jumlah_kata` |
| 5 | Fitur turunan | `pendapatan`, `harga_per_menit`, `segmen_pembelian`, `segmen_durasi`, `tiket_ma7`, `delta_tiket` |
| 6 | Reshape | Tabel *wide* (satu baris per event) dan *long* (satu baris per event × asal pengunjung); total tiket konsisten (643) |
| 7 | Scaling | `tiket_minmax` dan `tiket_z`; parameter disimpan di `docs/scaler_params.json` |
| 8 | Pemeriksaan privasi | k-anonymity |
| 9 | Ekspor | CSV, Parquet, dan dokumentasi JSON |

### Fitur turunan

| Fitur | Teknik | Alasan |
|---|---|---|
| `pendapatan` | perkalian | `jumlah_tiket × harga_satuan` |
| `harga_per_menit` | rasio | harga tiket relatif terhadap lama pertunjukan |
| `segmen_pembelian` | binning | Kecil (1–2), Sedang (3–4), Besar (5–6), Rombongan (7–8) |
| `segmen_durasi` | binning | Singkat (≤90), Sedang (≤150), Panjang (≤210), Sangat Panjang (>210) menit |
| `tiket_ma7` | rolling mean | rata-rata jumlah tiket 7 hari kalender terakhir |
| `delta_tiket` | selisih | perubahan jumlah tiket antar transaksi berurutan |
| `akhir_pekan` | komponen tanggal | Sabtu/Minggu (33,3% transaksi) |
| `high_season` | musim | Juli, Agustus, Desember |
| `hari_libur` | kalender | 17 tanggal libur nasional 2026 menurut SKB 3 Menteri No. 1497/2025, 2/2025, 5/2025; cuti bersama tidak dihitung (8 transaksi jatuh pada hari libur) |

### Ringkasan per event (jumlah tiket)

| Event | Domestik | Mancanegara |
|---|---:|---:|
| Festival Layang-Layang | 60 | 85 |
| Festival Seni Badung | 46 | 78 |
| Pesta Kesenian Bali | 69 | 65 |
| Sanur Village Festival | 41 | 71 |
| Ubud Writers Festival | 69 | 59 |

![Tren tiket](reports/figures/tren_tiket_ma7.png)

## Cara Menjalankan

**Google Colab**

1. Unggah folder `Transformasi` ke `MyDrive`.
2. Buka `notebooks/Transformasi_Event_Budaya.ipynb` dan jalankan semua sel (*Run all*).
3. Notebook memuat Drive otomatis dan membaca `/content/drive/MyDrive/Transformasi`.

**Lokal**

```bash
pip install pandas numpy matplotlib pyarrow jupyter
cd notebooks
jupyter notebook Transformasi_Event_Budaya.ipynb
```

Jalankan dari dalam folder `notebooks/`; folder induknya dikenali otomatis sebagai root proyek.

## Catatan dan Keterbatasan

- **k-anonymity = 1** pada kombinasi `tanggal_event + nama_event + asal_pengunjung`, dan tetap 1 setelah tanggal digeneralisasi ke minggu. Ada transaksi yang unik secara kombinasi, jadi perlu dipertimbangkan sebelum data dipublikasikan.
- **Harga tidak berkaitan dengan jenis tiket.** Tiket VIP dan Pelajar memiliki sebaran harga yang sama (Rp50.000–Rp250.000), kemungkinan karena data simulasi. Perlu dikonfirmasi ke sumber data.
- `tiket_ma7` dan `delta_tiket` dihitung pada level transaksi (satu hari bisa memiliki lebih dari satu transaksi), bukan total harian.
- Komentar hanya memiliki 5 kalimat unik, sehingga `komentar_token` lebih cocok untuk pengelompokan topik daripada analisis teks lanjutan.
- Denpasar tercatat di kolom `kabupaten` sesuai data asli, padahal secara administratif berstatus kota.

## Berkas Dokumentasi

| Berkas | Fungsi |
|---|---|
| `docs/mapping_kategori.json` | Aturan pemetaan nilai `asal_pengunjung` dan `jenis_tiket` |
| `docs/scaler_params.json` | Min, max, mean, std untuk scaling (dipakai ulang pada data periode berikutnya) |
| `docs/catatan_transformasi.json` | Log proses: waktu dibuat, jumlah baris/kolom, daftar kolom baru, langkah |
