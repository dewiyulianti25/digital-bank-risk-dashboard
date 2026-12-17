# Daftar measure DAX

Seluruh 59 measure ada di tabel `measure`, dikelompokkan menurut fungsinya.

> Batas risiko (10% KYC belum verified, 5% pinjaman bermasalah, 30% pemakaian kartu kredit, 1% transaksi gagal) dan ambang transaksi besar (Rp 30 juta) adalah **patokan umum untuk analisis**, bukan standar regulator.

> Pembanding tahun lalu hanya dipakai untuk ukuran yang punya tanggal (transaksi, nasabah terdaftar, rekening dibuka, pencairan pinjaman). Saldo, pinjaman berjalan, dan kartu adalah snapshot tanpa riwayat, jadi dibandingkan dengan batas, bukan dengan tahun lalu.

## Dasar (ukuran utama)

### Total Saldo
Jumlah saldo seluruh rekening (snapshot, tanpa riwayat).

```dax
SUM(accounts[balance_idr])
```

### Jumlah Nasabah
Jumlah nasabah yang sudah terdaftar sampai akhir periode terpilih (kumulatif).

```dax
CALCULATE(
    DISTINCTCOUNT(customers[customer_id]),
    FILTER(customers, customers[registration_date] <= MAX(Kalender[Date]))
)
```

### Total Pinjaman Berjalan
Sisa pinjaman berstatus aktif atau overdue (snapshot).

```dax
CALCULATE(SUM(loans[outstanding_idr]), loans[status] IN {"active", "overdue"})
```

### Nilai Transaksi
Total nilai transaksi berstatus success.

```dax
CALCULATE(SUM(transactions[amount_idr]), transactions[status] = "success")
```

### % Akun Aktif
Porsi rekening berstatus active.

```dax
DIVIDE(CALCULATE(COUNTROWS(accounts), accounts[status] = "active"), COUNTROWS(accounts))
```

### Jumlah Transaksi
Jumlah baris transaksi (semua status).

```dax
COUNTROWS(transactions)
```

### Transaksi Sukses
Jumlah transaksi berstatus success.

```dax
CALCULATE(COUNTROWS(transactions), transactions[status] = "success")
```

### % Kontribusi Nasabah
Porsi nasabah (per kota) terhadap seluruh nasabah.

```dax
DIVIDE([Jumlah Nasabah], CALCULATE([Jumlah Nasabah], ALL(customers[city])))
```

### Rata-rata Saldo per Rekening
Total saldo dibagi jumlah rekening.

```dax
DIVIDE([Total Saldo], COUNTROWS(accounts))
```

### Rekening Dibuka
Jumlah rekening yang dibuka dalam periode terpilih.

```dax
CALCULATE(
    COUNTROWS(accounts),
    FILTER(
        accounts,
        accounts[created_date] >= MIN(Kalender[Date]) &&
        accounts[created_date] <= MAX(Kalender[Date])
    )
)
```

### Pencairan Pinjaman
Total pokok pinjaman yang dicairkan dalam periode terpilih.

```dax
CALCULATE(
    SUM(loans[principal_idr]),
    FILTER(
        loans,
        loans[disbursement_date] >= MIN(Kalender[Date]) &&
        loans[disbursement_date] <= MAX(Kalender[Date])
    )
)
```

## Pembanding tahun lalu dan selisih

### Jumlah Nasabah LY

```dax
CALCULATE([Jumlah Nasabah], SAMEPERIODLASTYEAR(Kalender[Date]))
```

### Nilai Transaksi LY

```dax
CALCULATE([Nilai Transaksi], SAMEPERIODLASTYEAR(Kalender[Date]))
```

### Nilai Transaksi YoY %

```dax
DIVIDE([Nilai Transaksi] - [Nilai Transaksi LY], [Nilai Transaksi LY])
```

### Pertumbuhan Nasabah %

```dax
DIVIDE([Jumlah Nasabah] - [Jumlah Nasabah LY], [Jumlah Nasabah LY])
```

### Growth YoY Nasabah

```dax
IF(HASONEVALUE(kalender[Tahun]),
   DIVIDE([Jumlah Nasabah] - [Jumlah Nasabah LY], [Jumlah Nasabah LY]))
```

### Growth YoY Transaksi

```dax
IF(HASONEVALUE(kalender[Tahun]),
   DIVIDE([Nilai Transaksi] - [Nilai Transaksi LY], [Nilai Transaksi LY]))
```

### Nilai Transaksi LY Tampilan Milyar

```dax
VAR LY = [Nilai Transaksi LY]
RETURN
    IF (
        ISBLANK ( LY ),
        BLANK (),
        "Rp" & FORMAT ( DIVIDE ( LY, 1000000000 ), "0.00" ) & " bn"
    )
```

### Nilai Transaksi Delta

```dax
IF(ISBLANK([Nilai Transaksi LY]), BLANK(), [Nilai Transaksi] - [Nilai Transaksi LY])
```

### Jumlah Nasabah Delta

```dax
IF(ISBLANK([Jumlah Nasabah LY]), BLANK(), [Jumlah Nasabah] - [Jumlah Nasabah LY])
```

### Rata-rata Saldo Tampilan

```dax
"Rp" & FORMAT ( DIVIDE ( [Rata-rata Saldo per Rekening], 1000000 ), "#,0.0" ) & " jt"
```

### Rekening Dibuka LY

```dax
CALCULATE([Rekening Dibuka], DATEADD(Kalender[Date], -1, YEAR))
```

### Pencairan Pinjaman LY

```dax
CALCULATE([Pencairan Pinjaman], DATEADD(Kalender[Date], -1, YEAR))
```

### Rekening Dibuka Delta

```dax
IF(HASONEVALUE(Kalender[Tahun]) && [Rekening Dibuka LY] > 0, [Rekening Dibuka] - [Rekening Dibuka LY])
```

### Growth YoY Rekening

```dax
DIVIDE([Rekening Dibuka Delta], [Rekening Dibuka LY])
```

### Pencairan Pinjaman Delta

```dax
IF(HASONEVALUE(Kalender[Tahun]) && [Pencairan Pinjaman LY] > 0, [Pencairan Pinjaman] - [Pencairan Pinjaman LY])
```

### Growth YoY Pencairan

```dax
DIVIDE([Pencairan Pinjaman Delta], [Pencairan Pinjaman LY])
```

### KYC Delta

```dax
[% Belum Terverifikasi KYC] - [Batas KYC]
```

### KYC Delta Tampilan

```dax
IF (
    ISBLANK ( [KYC Delta] ),
    BLANK (),
    FORMAT ( [KYC Delta] * 100, "+0.0;-0.0;0.0" ) & " poin"
)
```

### Pinjaman Bermasalah Delta

```dax
[% Pinjaman Bermasalah] - [Batas Pinjaman Bermasalah]
```

### Pinjaman Bermasalah Delta Tampilan

```dax
IF (
    ISBLANK ( [Pinjaman Bermasalah Delta] ),
    BLANK (),
    FORMAT ( [Pinjaman Bermasalah Delta] * 100, "+0.0;-0.0;0.0" ) & " poin"
)
```

### Kartu Kredit Delta

```dax
[Pemakaian Kartu Kredit] - [Batas Kartu Kredit]
```

### Kartu Kredit Delta Tampilan

```dax
IF (
    ISBLANK ( [Kartu Kredit Delta] ),
    BLANK (),
    FORMAT ( [Kartu Kredit Delta] * 100, "+0.0;-0.0;0.0" ) & " poin"
)
```

### % Transaksi Belum Verified LY

```dax
CALCULATE ( [% Transaksi Nasabah Belum Verified], DATEADD ( Kalender[Date], -1, YEAR ) )
```

### % Transaksi Belum Verified Delta

```dax
IF (
    HASONEVALUE ( Kalender[Tahun] ) && NOT ISBLANK ( [% Transaksi Belum Verified LY] ),
    [% Transaksi Nasabah Belum Verified] - [% Transaksi Belum Verified LY]
)
```

### Belum Verified Delta Tampilan

```dax
IF (
    ISBLANK ( [% Transaksi Belum Verified Delta] ),
    BLANK (),
    FORMAT ( [% Transaksi Belum Verified Delta] * 100, "+0.0;-0.0;0.0" ) & " poin"
)
```

### Transaksi Gagal Delta

```dax
[% Transaksi Gagal] - [Batas Transaksi Gagal]
```

### Transaksi Gagal Delta Tampilan

```dax
IF (
    ISBLANK ( [Transaksi Gagal Delta] ),
    BLANK (),
    FORMAT ( [Transaksi Gagal Delta] * 100, "+0.0;-0.0;0.0" ) & " poin"
)
```

### Jumlah Transaksi LY

```dax
CALCULATE([Jumlah Transaksi], SAMEPERIODLASTYEAR(Kalender[Date]))
```

## Risiko dan kepatuhan

### % Pinjaman Bermasalah
Sisa pinjaman overdue dibagi sisa pinjaman aktif + overdue.

```dax
DIVIDE([Outstanding Overdue], [Total Pinjaman Berjalan])
```

### % Belum Terverifikasi KYC
Porsi nasabah dengan status KYC selain verified.

```dax
DIVIDE(CALCULATE([Jumlah Nasabah], customers[kyc_status] <> "verified"), [Jumlah Nasabah])
```

### Outstanding Overdue
Sisa pinjaman berstatus overdue.

```dax
CALCULATE(SUM(loans[outstanding_idr]), loans[status] = "overdue")
```

### Pemakaian Kartu Kredit
Total tagihan kartu kredit dibagi total limit kartu kredit.

```dax
DIVIDE(
    CALCULATE(SUM(cards[outstanding_idr]), cards[card_type] = "credit"),
    CALCULATE(SUM(cards[credit_limit_idr]), cards[card_type] = "credit")
)
```

### Transaksi Nasabah Belum Verified
Jumlah transaksi oleh nasabah dengan status KYC selain verified.

```dax
CALCULATE([Jumlah Transaksi], customers[kyc_status] <> "verified")
```

### % Transaksi Nasabah Belum Verified
Porsi transaksi yang dilakukan nasabah belum verified.

```dax
DIVIDE([Transaksi Nasabah Belum Verified], [Jumlah Transaksi])
```

### Jumlah Kartu
Jumlah kartu.

```dax
COUNTROWS(cards)
```

### Transaksi Sebelum Rekening Dibuat
Indikator kualitas data: transaksi bertanggal sebelum rekening dibuat.

```dax
COUNTROWS(
    FILTER(transactions, transactions[trx_date] < RELATED(accounts[created_date]))
)
```

### % Transaksi Sebelum Rekening Dibuat
Porsi transaksi yang bertanggal sebelum rekening dibuat.

```dax
DIVIDE([Transaksi Sebelum Rekening Dibuat], [Jumlah Transaksi])
```

### Kartu Aktif Kedaluwarsa
Kartu berstatus active yang tanggal kedaluwarsanya sudah lewat dari tanggal terakhir data.

```dax
VAR Batas = CALCULATE(MAX(Kalender[Date]), ALL(Kalender))
RETURN
COUNTROWS(FILTER(cards, cards[status] = "active" && cards[expiry_date] < Batas))
```

### Pinjaman Bermasalah Juta
Sisa pinjaman overdue dalam Rp juta (untuk grafik provinsi).

```dax
DIVIDE ( [Outstanding Overdue], 1000000 )
```

### % Transaksi per Status KYC
Porsi transaksi tiap status KYC terhadap seluruh transaksi.

```dax
DIVIDE ( [Jumlah Transaksi], CALCULATE ( [Jumlah Transaksi], ALL ( customers[kyc_status] ) ) )
```

### % Nasabah per Status KYC
Porsi nasabah tiap status KYC terhadap seluruh nasabah.

```dax
DIVIDE ( [Jumlah Nasabah], CALCULATE ( [Jumlah Nasabah], ALL ( customers[kyc_status] ) ) )
```

## Perilaku transaksi

### % Transaksi Gagal
Porsi transaksi berstatus failed.

```dax
DIVIDE ( CALCULATE ( [Jumlah Transaksi], transactions[status] = "failed" ), [Jumlah Transaksi] )
```

### % Transaksi Dini Hari
Porsi transaksi pada jam 00:00 sampai 05:59.

```dax
DIVIDE ( CALCULATE ( [Jumlah Transaksi], transactions[jam] <= 5 ), [Jumlah Transaksi] )
```

### Transaksi Besar Dini Hari
Jumlah transaksi dini hari bernilai Rp 30 juta atau lebih.

```dax
CALCULATE ( [Jumlah Transaksi], transactions[jam] <= 5, transactions[amount_idr] >= 30000000 )
```

## Batas risiko (patokan)

### Batas KYC

```dax
0.10
```

### Batas Pinjaman Bermasalah

```dax
0.05
```

### Batas Kartu Kredit

```dax
0.30
```

### Batas Transaksi Gagal

```dax
0.01
```
