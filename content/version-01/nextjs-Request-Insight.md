---
date: 2026-12-29T09:00:00+07:00
title: "Request Insight"
group: "nextjs"
sorts: 10
terms: "framework"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai cara mendiagnosis permintaan yang lambat pada masa pengembangan Next.js dengan Request Insights."
---

## General

Request Insights merupakan fitur Next.js yang digunakan untuk mengetahui bagian mana yang paling banyak menghabiskan waktu ketika aplikasi memproses permintaan selama pengembangan. Fitur ini mencatat proses setiap permintaan App Router yang selesai, mulai dari kompilasi, pemuatan modul, pengambilan data, hingga rendering halaman.

Saat ini, Request Insights masih bersifat eksperimental sehingga fitur dan penggunaannya masih bisa berubah. Oleh karena itu, fitur ini belum disarankan untuk digunakan pada aplikasi produksi. Pengembang dapat mencoba fitur ini dan memberikan masukan melalui GitHub.

## Attribute

1. **Panel Overlay:** Menampilkan daftar permintaan yang masuk, lengkap dengan informasi rute, durasi, jenis permintaan, dan statusnya.
2. **Garis Waktu:** Memperlihatkan urutan proses yang terjadi beserta waktu yang dibutuhkan pada setiap proses.
3. **Catatan Pengambilan Data:** Memberikan informasi tentang URL yang diakses, status cache, serta durasi pengambilan data.
4. **CLI:** Memungkinkan pengembang melihat dan memeriksa informasi permintaan melalui terminal atau proses otomatisasi.
5. **Penyimpanan Sementara:** Menyimpan maksimal 500 permintaan yang sudah selesai di memori. Data tersebut akan hilang ketika server dimulai ulang.

## Example

### Code Snippet 1 – Mengaktifkan Request Insights pada Aplikasi Kasir Minimarket

Ketika halaman laporan penjualan membutuhkan waktu lama untuk dibuka, pengembang dapat mengaktifkan Request Insights melalui konfigurasi Next.js. Setelah itu, server pengembangan perlu dijalankan ulang agar pengaturan tersebut diterapkan.

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  experimental: {
    requestInsights: true,
  },
}

export default nextConfig
```

### Code Snippet 2 – Mencari Permintaan Rapor pada Sistem Sekolah

Pada akhir semester, halaman rapor mengalami perlambatan karena banyaknya data yang diproses. Pengembang dapat menggunakan perintah berikut untuk menampilkan permintaan yang hanya berasal dari rute laporan.

```bash
next experimental-request-insights list --route /reports
```

### Code Snippet 3 – Memeriksa Urutan Permintaan Laporan Kas Masjid

Saat membuka laporan kas masjid, aplikasi perlu mengambil beberapa data sekaligus. Pengembang dapat mengurutkan permintaan berdasarkan waktu mulai untuk mengetahui proses mana yang berjalan bersamaan dan proses mana yang harus menunggu.

```bash
next experimental-request-insights list --sort start
```

### Code Snippet 4 – Menelusuri Permintaan pada Aplikasi Ekspedisi

Jika salah satu halaman laporan pengiriman membutuhkan waktu lebih lama dibandingkan halaman lainnya, pengembang dapat memeriksa detail permintaan tersebut menggunakan ID yang tersedia. ID `4f83d912` pada contoh ini dapat diganti dengan ID permintaan yang diperoleh dari hasil daftar.

```bash
next experimental-request-insights get 4f83d912
```

### Code Snippet 5 – Memeriksa Laporan Absensi Kantor yang Lambat

Ketika karyawan mengalami kesulitan saat membuka halaman absensi, pengembang dapat mengakses alamat berikut melalui browser untuk mengulangi proses yang mengalami perlambatan. Setelah itu, permintaan yang muncul dapat diperiksa melalui panel Request Insights.

```text
http://localhost:3000/reports
```

## Security and Privacy

Materi Request Insights tidak menjelaskan secara khusus mengenai aspek keamanan dan privasi. Pembahasan dalam dokumentasi lebih berfokus pada pemantauan proses permintaan selama pengembangan aplikasi.

## Technical Summary

1. Aktifkan fitur `requestInsights` melalui konfigurasi Next.js, kemudian mulai ulang server pengembangan.
2. Ulangi proses pada halaman yang mengalami perlambatan.
3. Cari permintaan yang ingin diperiksa melalui panel Request Insights.
4. Amati garis waktu untuk mengetahui proses yang membutuhkan waktu paling lama.
5. Gunakan CLI jika ingin melihat informasi permintaan secara lebih rinci.

Sebagai contoh, materi menunjukkan bahwa proses `generateMetadata` membutuhkan waktu 3,53 detik untuk mengambil data dari `/metadata`, sedangkan keseluruhan permintaan berlangsung selama 3,65 detik. Artinya, proses pengambilan data tersebut menjadi bagian utama yang perlu diperiksa karena menghabiskan sebagian besar waktu pemrosesan.

## Specifications

| Komponen    | Spesifikasi                                  |
|-------------|----------------------------------------------|
| Konfigurasi | `experimental.requestInsights: true`         |
| CLI         | `next experimental-request-insights`         |
| Perintah    | `list` dan `get`                             |
| Opsi        | `--route`, `--sort start`, `--json`, `--url` |
| Kapasitas   | Maksimal 500 permintaan selesai               |

## Compatibility

| Konteks             | Keterangan                       |
|---------------------|----------------------------------|
| Server pengembangan | Didukung                         |
| Produksi            | Belum disarankan                 |
| App Router          | Mendukung pencatatan permintaan  |

## Reference

Vercel. (2026, 30 Maret). *Request Insights*. Next.js Documentation. https://nextjs.org/docs/app/guides/request-insights
