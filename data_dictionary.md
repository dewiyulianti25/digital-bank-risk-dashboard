# Kamus data

Semua data **sintetis**. Tidak ada data nasabah atau bank sungguhan. Sumbernya lima file CSV, dimuat lewat Power Query dengan parameter `FolderData` (folder tempat CSV disimpan, diakhiri tanda `\`).

| Tabel | Baris | Isi |
|---|---|---|
| `customers` | 1.000 | Nasabah (pendaftaran 2022 sampai Jan 2025) |
| `accounts` | 1.200 | Rekening |
| `cards` | 800 | Kartu debit, kredit, dan prepaid |
| `loans` | 300 | Pinjaman |
| `transactions` | 10.000 | Transaksi (1 Jan 2022 sampai 28 Feb 2025) |
| `kalender` | | Tabel tanggal (dibuat dengan DAX) |
| `measure` | | Tabel kosong untuk menampung measure DAX |

## Perlindungan data pribadi

Power Query membuang kolom sensitif sebelum data masuk model: `name`, `nik_masked`, `email`, `phone` (customers), `account_number` (accounts), dan `card_number_masked` (cards). File PBIX tidak memuat kolom itu.

## Relasi

Semua relasi banyak-ke-satu dengan arah filter tunggal. Gambar modelnya ada di `04-model-data.png`.

| Dari (banyak) | Ke (satu) | Status |
|---|---|---|
| `accounts[customer_id]` | `customers[customer_id]` | aktif |
| `loans[customer_id]` | `customers[customer_id]` | aktif |
| `transactions[account_id]` | `accounts[account_id]` | aktif |
| `cards[account_id]` | `accounts[account_id]` | aktif |
| `cards[customer_id]` | `customers[customer_id]` | **nonaktif** (garis putus-putus) |
| `transactions[trx_date]` | `kalender[Date]` | aktif |

Relasi `cards`–`customers` dinonaktifkan supaya tidak ada dua jalur filter dari nasabah ke kartu (lewat rekening dan langsung).

## kalender

Tabel tanggal yang dibuat dengan DAX, dari 1 Jan 2022 sampai tanggal transaksi terakhir.

| Kolom | Arti |
|---|---|
| `Date` | Tanggal |
| `Tahun` | Tahun (dipakai slicer Tahun) |
| `Bulan No`, `Nama Bulan` | Nomor bulan dan singkatan nama bulan |

## customers

| Kolom | Arti |
|---|---|
| `customer_id` | ID nasabah |
| `city`, `province` | Kota dan provinsi |
| `dob`, `gender` | Tanggal lahir dan jenis kelamin |
| `kyc_status` | `verified`, `pending`, `unverified`, `rejected` |
| `registration_date` | Tanggal pendaftaran |
| `referral_code` | Kode referal (kosong bila tidak ada) |
| `via_referral` | Kolom turunan: `Ya` bila ada kode referal, selain itu `Tidak` |

## accounts

| Kolom | Arti |
|---|---|
| `account_id`, `customer_id` | ID rekening dan pemiliknya |
| `account_type` | `tabungan`, `deposito`, `bisnis` |
| `tier` | `basic`, `silver`, `gold`, `platinum` |
| `balance_idr` | Saldo (Rp), snapshot |
| `created_date` | Tanggal rekening dibuka |
| `status` | `active`, `dormant`, `closed` |

## cards

| Kolom | Arti |
|---|---|
| `card_id`, `customer_id`, `account_id` | ID kartu, nasabah, dan rekening |
| `card_type` | `debit`, `credit`, `prepaid` |
| `status` | `active`, `blocked`, `expired` |
| `credit_limit_idr` | Limit kartu (Rp) |
| `outstanding_idr` | Tagihan berjalan (Rp) |
| `expiry_date` | Tanggal kedaluwarsa (akhir bulan, diturunkan dari teks MM/YYYY) |

## loans

| Kolom | Arti |
|---|---|
| `loan_id`, `customer_id` | ID pinjaman dan peminjam |
| `loan_type` | `personal`, `kredit_barang`, `modal_usaha` |
| `principal_idr` | Pokok pinjaman (Rp) |
| `interest_rate_annual` | Bunga per tahun |
| `tenure_months` | Tenor (bulan) |
| `disbursement_date` | Tanggal pencairan |
| `monthly_installment_idr` | Cicilan bulanan (Rp) |
| `outstanding_idr` | Sisa pinjaman (Rp), snapshot |
| `status` | `active`, `overdue`, `paid_off`, `written_off` |
| `due_date`, `last_payment_date` | Tanggal jatuh tempo dan pembayaran terakhir |

## transactions

| Kolom | Arti |
|---|---|
| `trx_id`, `account_id` | ID transaksi dan rekening |
| `trx_type` | `transfer_in`, `transfer_out`, `credit`, `debit`, `top_up` |
| `amount_idr` | Nilai transaksi (Rp) |
| `merchant_name`, `merchant_category` | Pedagang dan kategorinya |
| `trx_date`, `trx_time` | Tanggal dan waktu transaksi |
| `jam` | Kolom turunan: jam (0 sampai 23) dari `trx_time` |
| `balance_after_idr` | Saldo setelah transaksi (Rp) |
| `status` | `success` atau `failed` |
| `channel` | `mobile_app`, `atm`, `web`, `merchant` |

## Catatan kualitas data

- Saldo, sisa pinjaman, dan kartu adalah **snapshot tanpa riwayat**, jadi tidak ada perbandingan tahun lalu untuk ukuran ini.
- Sekitar 74% transaksi bertanggal **sebelum** rekening dibuat (measure `% Transaksi Sebelum Rekening Dibuat`). Data dibangkitkan acak, jadi urutan tanggal antar tabel tidak konsisten.
- Dari 30 pinjaman overdue, 16 punya tanggal jatuh tempo setelah 28 Feb 2025 (akhir data).
- Jumlah transaksi per jam tersebar rata sepanjang 24 jam, tidak seperti pola bank sungguhan.
- Tahun 2025 hanya memuat Januari dan Februari.
