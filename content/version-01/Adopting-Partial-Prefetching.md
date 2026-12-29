---
date: 2026-12-24T09:00:00+07:00
title: Adopting Partial Prefetching
group: Next.js
sorts: 8
terms: framework
owner: Nabila Aulia
description: Dokumentasi penerapan Partial Prefetching, pengelolaan App Shell, konfigurasi Cache Components, dan pengujian navigasi pada Next.js
---

## General

Partial Prefetching mengubah cara Next.js mengambil data ketika pengguna membuka tautan menuju suatu halaman. Dengan fitur ini, Next.js mengambil App Shell yang berisi konten statis dan konten yang dapat digunakan kembali. App Shell tersebut dapat dimanfaatkan oleh semua tautan yang mengarah ke rute yang sama.

Konten yang bergantung pada URL, seperti `params` dan `searchParams`, dapat diambil secara terpisah melalui prefetching per tautan menggunakan `<Link prefetch={true}>`. Sementara itu, konten yang bergantung pada sesi pengguna dapat menggunakan nilai dari `cookies()` atau `headers()`.

Penerapan Partial Prefetching membutuhkan opsi `cacheComponents` dan `partialPrefetching` yang diaktifkan. Fitur ini dapat diterapkan menggunakan Skill `next-partial-prefetching-adoption` melalui agen pengkodean atau dilakukan secara manual melalui konfigurasi Next.js.

Dalam proses migrasi, pengembang perlu memeriksa konten yang sebelumnya diambil melalui full prefetch. Konten statis dan konten yang tersimpan dalam cache dapat menggunakan App Shell. Konten yang bergantung pada URL dapat tetap menggunakan prefetching per tautan, sedangkan konten yang belum tersimpan dalam cache dapat dimuat secara bertahap melalui batas `<Suspense>`.

Penerapan juga dapat dilakukan secara bertahap menggunakan `export const prefetch = 'partial'` pada halaman atau tata letak tertentu sebelum mengaktifkan konfigurasi secara global. Selama pengembangan, Next.js menyediakan insight untuk membantu menemukan penggunaan data URL dan data dinamis yang perlu disesuaikan.

## Attribute

| Komponen/Properti | Fungsi |
|---|---|
| `cacheComponents` | Opsi konfigurasi untuk mengaktifkan penggunaan Cache Components. |
| `partialPrefetching` | Opsi konfigurasi untuk mengaktifkan Partial Prefetching secara global. |
| `prefetch` | Properti pada `<Link>` untuk mengatur proses prefetching. |
| `prefetch={true}` | Mengaktifkan prefetching per tautan untuk mengambil konten tambahan yang dapat diprafetch berdasarkan URL tujuan. |
| `prefetch={false}` | Menonaktifkan proses prefetching pada tautan. |
| `prefetch="auto"` | Menggunakan perilaku prefetch default, yaitu mengambil App Shell pada Partial Prefetching. |
| `export const prefetch = 'partial'` | Konfigurasi pada halaman atau tata letak untuk menerapkan Partial Prefetching secara bertahap. |
| App Shell | Bagian rute yang berisi konten yang dapat digunakan kembali oleh tautan menuju rute yang sama. |
| `use cache` | Direktif untuk menyimpan hasil pemrosesan data dalam cache. |
| `Suspense` | Batas untuk menampilkan fallback ketika konten yang belum tersedia sedang dimuat. |
| `params` | Properti yang menyediakan parameter dinamis dari URL. |
| `searchParams` | Properti yang menyediakan parameter pencarian dari URL. |
| `cookies()` | API untuk membaca informasi cookie dari sesi pengguna. |
| `headers()` | API untuk membaca header permintaan. |
| `instant()` | Fungsi dari `@next/playwright` untuk menguji UI yang seharusnya tersedia sebelum navigasi. |
| `next-partial-prefetching-adoption` | Skill untuk membantu proses adopsi Partial Prefetching menggunakan agen pengkodean. |
| `remove-partial-prefetch` | Codemod untuk menghapus ekspor `prefetch = 'partial'` setelah konfigurasi global diaktifkan. |

## Example

### Code Snippet 1 (Menguji Hasil Prefetching)

Gunakan `instant()` dari `@next/playwright` untuk menguji apakah informasi buku pada website perpustakaan sudah tersedia sebelum pengguna membuka halaman detail.

```tsx
import { expect, test } from '@playwright/test'
import { instant } from '@next/playwright'

test('menampilkan informasi buku setelah navigasi', async ({ page }) => {
  await page.goto('/koleksi')

  await instant(page, async () => {
    const selectedBook = page.getByRole('link', {
      name: 'Laskar Pelangi',
    })

    await expect(selectedBook).toBeVisible()
    await selectedBook.click()

    await page.waitForURL(
      (destination) =>
        destination.pathname === '/koleksi/laskar-pelangi'
    )

    await expect(
      page.getByRole('heading', { name: 'Laskar Pelangi' })
    ).toBeVisible()
  })
})
```

### Code Snippet 2 (Memuat Informasi Buku Menggunakan Suspense)

Pisahkan pengambilan informasi buku berdasarkan parameter URL menggunakan komponen `Suspense`. Dengan cara ini, bagian yang membutuhkan data dapat dimuat tanpa menahan tampilan bagian halaman lainnya.

```tsx
import { Suspense } from 'react'

async function BookInformation({ params }) {
  const { code } = await params
  const bookData = await getBook(code)

  return <Details book={bookData} />
}

export default function Page({ params }) {
  return (
    <main>
      <h1>Katalog Buku Perpustakaan</h1>

      <Suspense fallback={<p>Memuat informasi buku...</p>}>
        <BookInformation params={params} />
      </Suspense>
    </main>
  )
}
```

`getBook()` dan `Details` merupakan fungsi serta komponen ilustrasi yang perlu disesuaikan dengan implementasi aplikasi.

### Code Snippet 3 (Menyimpan Data Koleksi Menggunakan use cache)

Gunakan direktif `use cache` pada fungsi pengambilan data agar hasil koleksi buku dapat disimpan dalam cache dan digunakan kembali.

```tsx
async function getLibraryBooks() {
  'use cache'

  const response = await fetch(
    'https://api.example.com/library/books'
  )

  return response.json()
}

export default async function Page() {
  const collectionData = await getLibraryBooks()

  return <BookList books={collectionData} />
}
```

`BookList` merupakan komponen ilustrasi untuk menampilkan data koleksi buku yang diperoleh.

### Code Snippet 4 (Mengatur Prefetch pada Tautan)

Atur perilaku prefetch pada tautan website perpustakaan. Tautan koleksi novel menggunakan prefetch per tautan, sedangkan tautan informasi perpustakaan tidak melakukan prefetch.

```tsx
import Link from 'next/link'

export default function LibraryPage() {
  return (
    <main>
      <h1>Katalog Perpustakaan</h1>

      <Link href="/koleksi">
        Lihat Semua Koleksi
      </Link>

      <Link href="/koleksi/novel" prefetch={true}>
        Koleksi Novel
      </Link>

      <Link href="/tentang" prefetch={false}>
        Tentang Perpustakaan
      </Link>
    </main>
  )
}
```

### Code Snippet 5 (Mengaktifkan Partial Prefetching secara Global)

Atur konfigurasi pada `next.config.ts` untuk mengaktifkan Cache Components dan Partial Prefetching pada seluruh aplikasi perpustakaan.

```tsx
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
}

export default nextConfig
```

### Code Snippet 6 (Menerapkan Partial Prefetching secara Bertahap)

Terapkan Partial Prefetching pada halaman koleksi buku tertentu sebelum mengaktifkannya secara global melalui konfigurasi Next.js.

```tsx
export const prefetch = 'partial'

export default function Page() {
  return (
    <main>
      <h1>Koleksi Buku Digital</h1>
      <p>Temukan berbagai koleksi buku perpustakaan.</p>
    </main>
  )
}
```

Pengaturan tersebut memungkinkan halaman menerapkan Partial Prefetching secara bertahap melalui ekspor konfigurasi pada file halaman atau tata letak.

## Security and Privacy

keamanan dan privasi pengguna dijaga dengan mengisolasi pembacaan data sesi (cookies() dan headers()) agar hanya diproses per sesi pengguna dan tidak bocor ke App Shell yang digunakan bersama.Data URL (params dan searchParams) serta konten sensitif yang bersifat real-time dipisahkan dari App Shell bersama dan ditangguhkan di dalam batas <Suspense> sehingga baru dimuat setelah pengguna benar-benar melakukan navigasi.

## Technical Summary

Partial Prefetching merupakan mekanisme pengambilan data yang menggunakan App Shell sebagai bagian utama dari proses prefetch. Konten yang dapat digunakan kembali disiapkan sebelum navigasi, sedangkan konten yang bergantung pada URL dapat diambil melalui prefetching per tautan.

Penerapannya membutuhkan `cacheComponents` dan `partialPrefetching` yang diaktifkan. Pengembang dapat mengatur perilaku prefetch melalui properti `<Link>`, menyimpan data menggunakan `use cache`, serta memisahkan konten yang belum tersedia menggunakan `Suspense`.

Proses migrasi dapat dilakukan secara bertahap maupun langsung melalui konfigurasi global. Next.js juga menyediakan `instant()` untuk menguji hasil navigasi dan membantu memastikan konten yang dibutuhkan sudah tersedia sebelum pengguna membuka halaman.

## Spesifications

| Aspek | Spesifikasi |
|---|---|
| Fitur | Partial Prefetching |
| Persyaratan | `cacheComponents` harus diaktifkan. |
| Konfigurasi Partial Prefetching | `partialPrefetching: true` |
| Konfigurasi bertahap | `export const prefetch = 'partial'` |
| Perilaku prefetch default | Mengambil App Shell melalui `prefetch="auto"`. |
| Prefetch per tautan | Menggunakan `prefetch={true}` |
| Penonaktifan prefetch | Menggunakan `prefetch={false}` |
| Konten App Shell | Konten yang dapat digunakan kembali pada rute yang sama. |
| Data URL | `params` dan `searchParams` |
| Data sesi | `cookies()` dan `headers()` |
| Pemisahan konten | Menggunakan `Suspense` |
| Penyimpanan data | Menggunakan direktif `use cache` |
| Pengujian | Menggunakan `instant()` dari `@next/playwright` |
| Penghapusan konfigurasi bertahap | Codemod `remove-partial-prefetch` |

## Compability

| Aspek | Keterangan |
|---|---|
| Persyaratan Cache Components | Partial Prefetching hanya dapat digunakan ketika Cache Components diaktifkan. |
| Konfigurasi Next.js | Membutuhkan `cacheComponents: true` dan `partialPrefetching: true`. |
| Penerapan pada proyek baru | Dapat diaktifkan melalui konfigurasi Next.js. |
| Migrasi proyek lama | Dapat dilakukan secara bertahap menggunakan konfigurasi per halaman atau tata letak. |
| Pengujian prefetch otomatis | Dilakukan menggunakan build produksi karena prefetch otomatis tidak berjalan pada `next dev`. |
| Pengujian navigasi | Menggunakan `instant()` dari paket `@next/playwright`. |
| Penggunaan data dinamis | Data yang bergantung pada URL dapat menggunakan prefetching per tautan atau dimuat melalui `Suspense`. |

## Reference

Vercel. (2026). *Adopting Partial Prefetching*. Next.js. https://nextjs.org/docs/app/guides/partial-prefetching
