# Dashboard Risiko dan Analitik Nasabah Bank Digital | Power BI

Dashboard Power BI untuk memantau bank digital: nasabah, rekening, transaksi, pinjaman, risiko kredit, dan kepatuhan KYC.

## Pertanyaan bisnis

- Apa yang terjadi pada nasabah, rekening, transaksi, dan pinjaman dibanding tahun lalu?
- Di mana risiko kredit dan kepatuhan KYC terkonsentrasi?
- Seperti apa pola transaksi, dan apa prioritas tindakannya?

## Tampilan dashboard

[![Ringkasan](01-ringkasan.jpeg)](01-ringkasan.jpeg)
[![Risiko dan Kepatuhan](02-risiko-kepatuhan.jpeg)](02-risiko-kepatuhan.jpeg)
[![Perilaku Transaksi](03-perilaku-transaksi.jpeg)](03-perilaku-transaksi.jpeg)

## Temuan utama

Angka tahun 2024 dibanding 2023, kecuali disebut lain.

- Nasabah naik dari 636 ke 965 (+51,73%) dan rekening dibuka naik 137,82%, tetapi nilai transaksi turun 3,96% menjadi Rp 25,40 miliar.
- Pencairan pinjaman turun 59,45% (Rp 2,61 miliar dari Rp 6,44 miliar).
- Pinjaman bermasalah sekitar 12%, dua kali lipat batas patokan 5%, dan paling tinggi di kredit barang (21%).
- Jawa Barat, DI Yogyakarta, dan DKI Jakarta menyumbang sekitar 70% nilai pinjaman bermasalah.
- Sekitar 30% nasabah belum verified KYC, dan mereka melakukan sekitar 25% transaksi (naik 2,5 poin dari tahun lalu).
- Pemakaian kartu kredit 47% dari limit, di atas batas patokan 30%.
- Transfer membentuk 83% nilai transaksi sukses. Transaksi gagal 2,1% (batas patokan 1%), dan 25,2% transaksi terjadi dini hari.

## Rekomendasi

- Selesaikan verifikasi KYC nasabah pending dan unverified, dan tinjau transaksi nasabah yang KYC-nya ditolak.
- Perketat penyaluran kredit barang dan tindak lanjuti 10 pinjaman bermasalah terbesar (sekitar 67% nilai pinjaman bermasalah).
- Tinjau transaksi besar di dini hari (146 transaksi ≥ Rp 30 juta, seluruhnya transfer masuk) dan turunkan transaksi gagal ke batas 1%, mulai dari mobile app.
- Dorong aktivasi nasabah baru supaya pertumbuhan nasabah ikut menaikkan nilai transaksi.

## Model data

Lima tabel data (`customers`, `accounts`, `cards`, `loans`, `transactions`), satu tabel tanggal (`kalender`), dan satu tabel `measure`. Semua relasi banyak-ke-satu dengan arah filter tunggal. Relasi `cards` ke `customers` dinonaktifkan (garis putus-putus) supaya tidak ada dua jalur filter dari nasabah ke kartu.

[![Model data](04-model-data.png)](04-model-data.png)

Measure utama: Jumlah Nasabah, Nilai Transaksi, Rekening Dibuka, Pencairan Pinjaman, % Pinjaman Bermasalah, % Belum Terverifikasi KYC, Pemakaian Kartu Kredit, % Transaksi Gagal, % Transaksi Dini Hari, dan pembandingnya (tahun lalu dan batas risiko).

Dokumentasi lengkap: [daftar measure DAX](docs/dax_measures.md) dan [kamus data](docs/data_dictionary.md).

## Tools

Power BI Desktop, DAX, Power Query, data modeling

## Catatan data

Data sintetis untuk keperluan portofolio, bukan data bank sungguhan.

- Kolom pribadi (nama, NIK, email, telepon, nomor rekening, nomor kartu) dibuang di Power Query sebelum masuk model.
- Saldo, sisa pinjaman, dan kartu adalah snapshot tanpa riwayat, jadi dibandingkan dengan batas risiko, bukan dengan tahun lalu.
- Batas risiko (10% KYC, 5% pinjaman bermasalah, 30% pemakaian kartu kredit, 1% transaksi gagal, Rp 30 juta transaksi besar) adalah patokan umum untuk analisis, bukan standar regulator.
- Data dibangkitkan acak, sehingga sekitar 74% transaksi bertanggal sebelum rekening dibuat dan sebaran transaksi per jam tidak mengikuti pola bank sungguhan.
- Tahun 2025 hanya memuat Januari dan Februari.

## Cara membuka

Unduh file `digital-bank-risk-dashboard.pbix` lalu buka dengan Power BI Desktop. Data sudah tersimpan di dalam file. Untuk me-refresh dari CSV sumber, isi parameter `FolderData` (Home → Transform data → Edit parameters) dengan folder CSV, diakhiri tanda `\`. Versi PDF: `digital-bank-risk-dashboard.pdf`.
