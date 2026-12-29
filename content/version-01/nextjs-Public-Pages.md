---
date: 2026-12-29T09:00:00+07:00
title: "Public Pages"
group: "nextjs"
sorts: 7
terms: "framework"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai cara membangun halaman publik pada Next.js dengan konten statis, caching, dan streaming."
---


## General

Halaman publik menampilkan konten yang sama kepada setiap pengguna, misalnya landing page, halaman pemasaran, dan halaman produk. Karena datanya dibagikan, halaman ini dapat dipersiapkan lebih dahulu dan digunakan kembali sehingga pemuatan lebih cepat dan biaya server lebih rendah.

Halaman publik juga dapat memuat bagian dinamis, seperti banner promosi khusus pengguna, tanpa mengubah seluruh halaman menjadi rendering dinamis.

## Attribute

Karakteristik dan mekanisme utama halaman publik pada Next.js meliputi:

1. **Komponen Statis:** Tidak bergantung pada input yang berubah antar permintaan, sehingga dapat di-prerender saat build.
2. **Komponen Dinamis:** Bergantung pada data yang dapat berubah, misalnya data dari database.
3. **Komponen Cache:** Ditandai dengan direktif `'use cache'` sehingga hasilnya disimpan dan digunakan kembali.
4. **Streaming:** Bagian yang lambat dikirim menyusul agar tidak memblokir bagian halaman lain.
5. **Suspense Boundary:** Menentukan bagian yang dialirkan dan tampilan cadangan selama konten dimuat.
6. **Partial Prerendering:** Menggabungkan konten yang sudah di-prerender dengan konten dinamis yang dialirkan dari server.

## Example

### Code Snippet 1 – Judul Halaman Toko Buku Daring

Halaman depan toko buku hanya menampilkan judul yang sama untuk semua pengunjung, sehingga dapat di-prerender saat build.

```tsx
// Static component
function Header() {
  return <h1>Shop</h1>
}

export default async function Page() {
  return (
    <>
      <Header />
    </>
  )
}
```

### Code Snippet 2 – Daftar Stok Toko Oleh-Oleh

Toko mengambil daftar produk dari database. Tanpa cache atau Suspense, halaman harus menunggu data selesai diambil dan Next.js menampilkan peringatan.

```tsx
import db from '@/db'
import { List } from '@/app/products/ui'

function Header() {}

// Dynamic component
async function ProductList() {
  const products = await db.product.findMany()
  return <List items={products} />
}

export default async function Page() {
  return (
    <>
      <Header />
      <ProductList />
    </>
  )
}
```

### Code Snippet 3 – Katalog Merchandise Kampus

Katalog merchandise sama bagi semua mahasiswa dan jarang berubah, sehingga cocok disimpan dalam cache.

```tsx
import db from '@/db'
import { List } from '@/app/products/ui'

function Header() {}

// Cache component
async function ProductList() {
  'use cache'
  const products = await db.product.findMany()
  return <List items={products} />
}

export default async function Page() {
  return (
    <>
      <Header />
      <ProductList />
    </>
  )
}
```

### Code Snippet 4 – Promo Toko Sepatu Berdasarkan Lokasi

Toko sepatu ingin menampilkan promosi yang berbeda menurut lokasi pengunjung. Pada tahap ini promosi belum dibungkus Suspense, sehingga masih memblokir halaman.

```tsx
import db from '@/db'
import { List, Promotion } from '@/app/products/ui'
import { getPromotion } from '@/app/products/data'

function Header() {}

async function ProductList() {}

// Dynamic component
async function PromotionContent() {
  const promotion = await getPromotion()
  return <Promotion data={promotion} />
}

export default async function Page() {
  return (
    <>
      <PromotionContent />
      <Header />
      <ProductList />
    </>
  )
}
```

### Code Snippet 5 – Diskon Anggota Supermarket Daring

Judul dan daftar produk tampil lebih dahulu, sedangkan diskon untuk pengguna dialirkan menyusul. Selama menunggu, pengguna melihat kerangka tampilan promosi.

```tsx
import { Suspense } from 'react'
import db from '@/db'
import { List, Promotion, PromotionSkeleton } from '@/app/products/ui'
import { getPromotion } from '@/app/products/data'

function Header() {}

async function ProductList() {}

// Dynamic component (streamed)
async function PromotionContent() {
  const promotion = await getPromotion()
  return <Promotion data={promotion} />
}

export default async function Page() {
  return (
    <>
      <Suspense fallback={<PromotionSkeleton />}>
        <PromotionContent />
      </Suspense>
      <Header />
      <ProductList />
    </>
  )
}
```

## Security and Privacy

Bagian ini merupakan catatan tambahan di luar materi.

1. **Data Publik:** Simpan dalam cache bersama hanya data yang boleh dilihat semua pengguna.
2. **Data Khusus Pengguna:** Jangan memasukkan data pribadi ke komponen cache bersama.
3. **Data Lokasi:** Gunakan seperlunya untuk menentukan promosi.
4. **Kredensial Database:** Simpan di variabel lingkungan dan akses hanya dari server.

## Technical Summary

1. Buat header statis.
2. Tambahkan daftar produk dari sumber data eksternal.
3. Simpan daftar produk dengan `'use cache'` karena datanya dibagikan.
4. Tambahkan banner promosi yang bergantung pada permintaan.
5. Bungkus banner dengan `<Suspense>` agar dialirkan tanpa memblokir halaman.
6. Periksa status rute dengan `next build`.

## Spesifications

| Komponen    | Spesifikasi atau fungsi    |
|---|---|
| Framework           | Next.js dengan Cache Components  |
| Konfigurasi         | `cacheComponents: true` di `next.config.ts` |
| Direktif cache      | `'use cache'`  |
| Streaming           | `<Suspense>` dari `react`   |
| Tampilan cadangan   | `PromotionSkeleton`     |
| Sumber data produk  | `db.product.findMany()`   |
| Sumber data promosi | `getPromotion()`          |
| Pemeriksaan rute    | `next build`              |
| Simbol hasil build  | ○ statis, ◐ Partial Prerender    |

## Compability

| Jenis komponen   | Waktu diproses    | Pengaruh pada halaman     |
|---|---|---|
| Statis    | Saat build      | Tampil instan     |
| Dinamis tanpa Suspense  | Saat permintaan    | Memblokir respons    |
| Cache   | Dapat saat build jika input tersedia | Tampil instan                     |
| Dinamis dengan Suspense | Saat permintaan   | Dialirkan setelah cadangan tampil |

## Reference

Vercel. (2026 30 Maret). *Building public pages*. Next.js Documentation. [https://nextjs.org/docs/app/guides/public-static-pages](https://nextjs.org/docs/app/guides/public-static-pages)
