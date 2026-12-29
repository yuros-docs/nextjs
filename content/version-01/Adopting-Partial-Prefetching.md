
---
date: 2026-12-24T09:00:00+07:00
title: Adopting Partial Prefetching
group: Next.js
sorts: 8
terms: "programing"
owner: Nabila Aulia
description: Partial Prefetching merupakan mekanisme Next.js untuk mengambil bagian App Shell dari suatu rute dan menggunakan kembali konten statis atau yang tersimpan dalam cache.
---

## General

Partial Prefetching mengubah cara Next.js mengambil data ketika pengguna membuka tautan menuju suatu halaman. Dengan fitur ini, Next.js cukup mengambil App Shell yang berisi konten statis dan konten yang sudah tersimpan dalam cache. App Shell tersebut dapat digunakan kembali oleh semua tautan yang mengarah ke rute yang sama.

Konten yang bergantung pada URL, seperti params dan searchParams, dapat diambil secara terpisah melalui prefetching per tautan menggunakan <Link prefetch={true}>. Sementara itu, konten yang bergantung pada sesi pengguna dapat menggunakan nilai dari cookies() atau headers().

Penerapan Partial Prefetching membutuhkan opsi cacheComponents yang diaktifkan. Fitur ini dapat diterapkan menggunakan keterampilan next-partial-prefetching-adoption melalui agen pengkodean atau dilakukan secara manual dengan mengaktifkan konfigurasi partialPrefetching.

Dalam proses migrasi, pengembang perlu memeriksa konten yang sebelumnya diambil melalui full prefetch. Konten statis dan konten yang dapat disimpan dalam cache tidak lagi membutuhkan prefetch={true}. Konten yang bergantung pada URL dapat tetap menggunakan prefetching per tautan, sedangkan konten real-time sebaiknya dimuat setelah navigasi melalui batas <Suspense>.

Penerapan juga dapat dilakukan secara bertahap menggunakan prefetch = 'partial' pada halaman atau tata letak tertentu sebelum mengaktifkan konfigurasi secara global. Selama pengembangan, Next.js menyediakan insight untuk membantu menemukan penggunaan data URL dan data dinamis yang perlu disesuaikan.

## Attribute

| Komponen/Properti                   | Fungsi                                                                                                                                 |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `cacheComponents`                   | Opsi konfigurasi untuk mengaktifkan penggunaan Cache Components.                                                                       |
| `partialPrefetching`                | Flag untuk mengaktifkan Partial Prefetching secara global.                                                                             |
| `prefetch`                          | Properti pada `<Link>` untuk mengatur proses prefetching.                                                                              |
| `prefetch={true}`                   | Mengaktifkan prefetching per tautan untuk mengambil konten URL yang tersimpan dalam cache.                                             |
| `prefetch={false}`                  | Menonaktifkan proses prefetching pada tautan.                                                                                          |
| `prefetch="auto"`                   | Pengaturan bawaan yang mengambil bagian App Shell dari halaman tujuan.                                                                 |
| `prefetch = 'partial'`              | Ekspor pada halaman atau tata letak untuk menerapkan Partial Prefetching secara bertahap.                                              |
| App Shell                           | Bagian rute yang berisi konten statis dan konten yang tersimpan dalam cache serta digunakan bersama oleh tautan menuju rute yang sama. |
| `use cache`                         | Direktif untuk menyimpan hasil pemrosesan data dalam cache.                                                                            |
| `Suspense`                          | Batas untuk memisahkan konten yang bergantung pada URL agar dapat dimuat secara bertahap.                                              |
| `params`                            | Properti yang menyediakan parameter dinamis dari URL.                                                                                  |
| `searchParams`                      | Properti yang menyediakan parameter pencarian dari URL.                                                                                |
| `cookies()`                         | API untuk membaca informasi cookie dari sesi pengguna.                                                                                 |
| `headers()`                         | API untuk membaca header permintaan.                                                                                                   |
| `instant()`                         | Fungsi dari `@next/playwright` untuk menguji UI yang seharusnya tersedia melalui prefetching.                                          |
| `Route` / `PageProps`               | Tipe yang digunakan dalam contoh untuk menentukan parameter rute dan properti halaman.                                                 |
| `next-partial-prefetching-adoption` | Keterampilan untuk membantu proses adopsi Partial Prefetching menggunakan agen pengkodean.                                             |
| `remove-partial-prefetch`           | Codemod untuk menghapus ekspor `prefetch = 'partial'` dari file halaman dan tata letak.                                                |

## Example

###  code snipet 1 (Menguji hasil prefetching)

import { expect, test } from '@playwright/test'
import { instant } from '@next/playwright'

test('menampilkan informasi buku setelah navigasi', async ({ page }) => {
  await page.goto('/koleksi')

  await instant(page, async () => {
    const bookLink = page.getByRole('link', {
      name: 'Laskar Pelangi',
    })

    await expect(bookLink).toBeVisible()
    await bookLink.click()

    await page.waitForURL(
      (url) => url.pathname === '/koleksi/laskar-pelangi'
    )

    await expect(
      page.getByRole('heading', { name: 'Laskar Pelangi' })
    ).toBeVisible()
  })
})

###  code snipet 2 (Menggunakan Suspense untuk data URL)

import { Suspense } from 'react'

async function BookDetails({ params }) {
  const { code } = await params
  const book = await getBook(code)

  return <Details book={book} />
}

export default function Page({ params }) {
  return (
    <main>
      <h1>Informasi Buku</h1>

      <Suspense fallback={<p>Memuat informasi buku...</p>}>
        <BookDetails params={params} />
      </Suspense>
    </main>
  )
}

###  code snipet 3 (Menyimpan data koleksi menggunakan use cache)

async function getBooks() {
  'use cache'

  const response = await fetch(
    'https://api.example.com/library/books'
  )

  return response.json()
}

export default async function Page() {
  const books = await getBooks()

  return <BookList books={books} />
}

###  code snipet 4 (Menggunakan prefetch pada tautan)

import Link from 'next/link'

export default function LibraryPage() {
  return (
    <main>
      <h1>Katalog Perpustakaan</h1>

      <Link href="/koleksi">Lihat Koleksi</Link>

      <Link href="/koleksi/novel" prefetch={true}>
        Koleksi Novel
      </Link>

      <Link href="/tentang" prefetch={false}>
        Tentang Perpustakaan
      </Link>
    </main>
  )
}

###  code snipet 5 (Mengatur konfigurasi Partial Prefetching)

// next.config.ts
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
}

export default nextConfig

## Security and Privacy
 -
## Technical Summary

Partial Prefetching merupakan mekanisme pengambilan data yang menggunakan App Shell sebagai bagian utama dari proses prefetch. Konten statis dan konten yang tersimpan dalam cache dapat digunakan kembali oleh semua tautan menuju rute yang sama. Sementara itu, konten yang bergantung pada URL dapat diambil melalui prefetching per tautan atau dimuat secara bertahap menggunakan Suspense.

Penerapannya membutuhkan cacheComponents dan dapat dilakukan secara global maupun bertahap pada setiap rute. Next.js juga menyediakan insight pengembangan dan pengujian instant() untuk membantu memeriksa hasil migrasi.


## Spesifications

| Aspek                            | Spesifikasi                                          |
| -------------------------------- | ---------------------------------------------------- |
| Fitur                            | Partial Prefetching                                  |
| Persyaratan                      | `cacheComponents` harus diaktifkan.                  |
| Konfigurasi global               | `partialPrefetching: true`                           |
| Konfigurasi bertahap             | `prefetch = 'partial'`                               |
| Perilaku prefetch default        | Mengambil App Shell melalui `prefetch="auto"`.       |
| Prefetch per tautan              | Menggunakan `prefetch={true}`                        |
| Penonaktifan prefetch            | Menggunakan `prefetch={false}`                       |
| Konten App Shell                 | Konten statis dan konten yang tersimpan dalam cache. |
| Data URL                         | `params` dan `searchParams`                          |
| Data sesi                        | `cookies()` dan `headers()`                          |
| Pemisahan konten                 | Menggunakan `Suspense`                               |
| Penyimpanan data                 | Menggunakan direktif `use cache`                     |
| Pengujian                        | `instant()` dari `@next/playwright`                  |
| Penghapusan konfigurasi bertahap | Codemod `remove-partial-prefetch`                    |

## Compability

Partial Prefetching hanya dapat digunakan ketika Cache Components diaktifkan. Fitur ini dapat diterapkan pada proyek yang sudah ada melalui proses migrasi maupun langsung diaktifkan pada proyek baru.

Untuk proyek yang sudah menggunakan full prefetch, pengembang perlu memeriksa kembali konten yang sebelumnya diambil melalui <Link prefetch={true}>. Konten statis dan konten yang sudah tersimpan dalam cache dapat menggunakan App Shell, sedangkan konten yang bergantung pada URL dapat tetap menggunakan prefetching per tautan.

Konten yang membaca params atau searchParams perlu ditempatkan di dalam batas Suspense agar tidak membuat App Shell bergantung pada URL tertentu. Pengujian prefetch dilakukan menggunakan build produksi karena prefetch otomatis tidak berjalan pada lingkungan next dev.

## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
