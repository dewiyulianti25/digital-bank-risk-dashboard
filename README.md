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

### 1. Pertumbuhan Nasabah, Rekening, Transaksi, dan Pinjaman

- Jumlah nasabah meningkat dari 636 menjadi 965 (+51,73%), sedangkan jumlah rekening yang dibuka naik 137,82%.
- Pertumbuhan nasabah dan rekening belum diikuti peningkatan aktivitas transaksi. Nilai transaksi justru turun 3,96% menjadi Rp 25,40 miliar.
- Pencairan pinjaman turun 59,45%, dari Rp 6,44 miliar menjadi Rp 2,61 miliar.

**Jawaban pertanyaan bisnis:** Basis nasabah dan pembukaan rekening tumbuh, tetapi nilai transaksi dan pencairan pinjaman menurun. Hal ini menunjukkan perlunya mendorong aktivasi nasabah agar pertumbuhan jumlah nasabah turut meningkatkan aktivitas dan nilai transaksi.

### 2. Konsentrasi Risiko Kredit dan Kepatuhan KYC

- Pinjaman bermasalah berada di sekitar 12%, lebih dari dua kali batas patokan 5%. Tingkat tertinggi terdapat pada kredit barang (21%).
- Jawa Barat, DI Yogyakarta, dan DKI Jakarta menyumbang sekitar 70% dari nilai pinjaman bermasalah.
- Sekitar 30% nasabah belum menyelesaikan verifikasi KYC. Kelompok ini melakukan sekitar 25% transaksi, naik 2,5 poin dibanding tahun sebelumnya.
- Pemakaian kartu kredit mencapai 47% dari limit, melampaui batas patokan 30%.

**Jawaban pertanyaan bisnis:** Risiko kredit terkonsentrasi pada produk kredit barang dan tiga provinsi tersebut. Dari sisi kepatuhan, masih terdapat proporsi nasabah yang belum terverifikasi KYC, sementara pemakaian kartu kredit juga berada di atas batas patokan yang digunakan dalam analisis.

### 3. Pola Transaksi dan Prioritas Tindakan

- Transfer mendominasi nilai transaksi sukses dengan kontribusi sebesar 83%.
- Tingkat transaksi gagal mencapai 2,1%, lebih tinggi dari batas patokan 1%.
- Sebanyak 25,2% transaksi terjadi pada dini hari.
- Terdapat 146 transaksi besar (≥ Rp 30 juta) pada dini hari; seluruhnya merupakan transfer masuk.

**Jawaban pertanyaan bisnis:** Aktivitas transaksi didominasi transfer, tetapi tingkat transaksi gagal dan aktivitas transaksi besar pada dini hari perlu mendapat perhatian. Temuan ini dapat menjadi dasar peninjauan lebih lanjut terhadap pola transaksi dan keandalan kanal transaksi.

## Rekomendasi

- **Kepatuhan KYC:** Selesaikan verifikasi nasabah dengan status pending dan unverified, serta tinjau transaksi nasabah yang KYC-nya ditolak.
- **Risiko kredit:** Perketat evaluasi penyaluran kredit barang dan tindak lanjuti 10 pinjaman bermasalah terbesar yang mencakup sekitar 67% nilai pinjaman bermasalah.
- **Pemantauan transaksi:** Tinjau transaksi besar pada dini hari, khususnya 146 transaksi ≥ Rp 30 juta yang seluruhnya berupa transfer masuk.
- **Keandalan transaksi:** Identifikasi penyebab transaksi gagal dan upayakan penurunan tingkat kegagalan hingga batas patokan 1%, dimulai dari kanal mobile app.
- **Aktivasi nasabah:** Dorong penggunaan rekening oleh nasabah baru agar pertumbuhan nasabah dapat diikuti peningkatan aktivitas transaksi.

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

Unduh file `digital-bank-risk-dashboard.pbix` lalu buka dengan Power BI Desktop. Versi PDF: `digital-bank-risk-dashboard.pdf`.
