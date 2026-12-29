---
date: 2026-12-28 12:00:00 +0700
title: Static Exports
group: Guides
sorts: 7
terms: next.js
owner: Muhammad Hapiz
description: Panduan mengekspor aplikasi Next.js App Router menjadi berkas HTML, CSS, dan JavaScript statis menggunakan output: 'export' untuk hosting statis.
---

## General

Dokumentasi ini membahas cara menghasilkan keluaran statis (*static export*) dari aplikasi Next.js App Router agar dapat di-*deploy* ke server web apa pun yang melayani aset HTML, CSS, dan JavaScript tanpa server Node.js saat *runtime*. Materi ini ditujukan bagi pengembang yang ingin memulai situs statis, menghemat biaya infrastruktur, atau mempublikasikan proyek ke layanan seperti GitHub Pages maupun *object storage*.

Topik yang diulas mencakup konfigurasi `output: 'export'` di `next.config.js`, perilaku *Server Components* saat *build*, pengambilan data di klien menggunakan SWR, optimasi gambar lewat *custom loader*, *Route Handlers* statis khusus `GET`, pengamanan akses Web API peramban, daftar fitur yang tidak didukung, serta contoh konfigurasi *rewrite* pada Nginx.

Tiga gagasan utama mendasari materi ini. Pertama, pemecahan rute menjadi berkas statis di folder `out` (atau direktori lain via `distDir`), sehingga pengunjung mendapat HTML per rute lebih cepat dibanding satu berkas SPA kosong. Kedua, evaluasi *Server Components* terjadi saat `next build`, sedangkan data dinamis setelah rilis diambil dari klien. Ketiga, ketiadaan server *runtime* berarti fitur berbasis permintaan langsung—seperti ISR, *Server Actions*, *Proxy*, *headers/redirects* di konfigurasi, atau *loader* gambar bawaan—tidak tersedia.

Cara paling praktis mempelajarinya adalah mengaktifkan `output: 'export'` pada proyek uji kecil, memeriksa isi folder `out` setelah `next build`, lalu memastikan rute dinamis memiliki `generateStaticParams()` serta komponen ber-API peramban membungkus aksesnya di dalam `useEffect`.

## Attribute

- **Kategori Panduan:** Ekspor Statis dan *Deployment* Tanpa Server pada Next.js App Router.
- **Konfigurasi Utama:** `output: 'export'`, `trailingSlash`, `skipTrailingSlashRedirect`, `distDir`, dan `images.loader: 'custom'`.
- **Folder Keluaran Standar:** `out/` (berisi HTML per rute, `404.html`, dan aset statis).
- **Perintah Pengganti Lama:** `next export` dihapus di v14.0.0 (sebelumnya *deprecated* di v13.3.0).
- **Pembaruan Terakhir Sumber:** 2 Desember 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Mengaktifkan Static Export di `next.config.js`

```js
// next.config.js
/**
 * @type {import('next').NextConfig}
 */
const nextConfig = {
  output: 'export',

  // Optional: Change links `/me` -> `/me/` and emit `/me.html` -> `/me/index.html`
  // trailingSlash: true,

  // Optional: Prevent automatic `/me` -> `/me/`, instead preserve `href`
  // skipTrailingSlashRedirect: true,

  // Optional: Change the output directory `out` -> `dist`
  // distDir: 'dist',
}

module.exports = nextConfig
```

### code snipet 2: Fetching Data di Klien dengan SWR

```tsx
// app/other/page.tsx
'use client'

import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then((r) => r.json())

export default function Page() {
  const { data, error } = useSWR(
    `[https://jsonplaceholder.typicode.com/posts/1](https://jsonplaceholder.typicode.com/posts/1)`,
    fetcher
  )

  if (error) return 'Failed to load'
  if (!data) return 'Loading...'

  return data.title
}
```

### code snipet 3: Custom Image Loader untuk `next/image`

```ts
// my-loader.ts
export default function cloudinaryLoader({
  src,
  width,
  quality,
}: {
  src: string
  width: number
  quality?: number
}) {
  const params = ['f_auto', 'c_limit', `w_${width}`, `q_${quality || 'auto'}`]
  return `[https://res.cloudinary.com/demo/image/upload/$](https://res.cloudinary.com/demo/image/upload/$){params.join(
    ','
  )}${src}`
}
```

### code snipet 4: Route Handler Statis dengan `force-static`

```ts
// app/data.json/route.ts
export const dynamic = 'force-static'

export async function GET() {
  return Response.json({ name: 'Lee' })
}
```

### code snipet 5: Mengakses Web API Peramban dengan Aman di `useEffect`

```tsx
'use client'

import { useEffect } from 'react'

export default function ClientComponent() {
  useEffect(() => {
    // You now have access to `window`
    console.log(window.innerHeight)
  }, [])

  return null
}
```

## Security and Privacy

Karena *static export* hanya menyajikan berkas statis tanpa eksekusi kode server saat permintaan datang, kredensial rahasia, kuki *request*, dan pemeriksaan otorisasi *runtime* tidak dapat dijalankan di lapisan Next.js. Hindari menyematkan kunci rahasia di dalam *fetch* saat *build* maupun di *bundle* klien, serta pastikan *Route Handler* statis hanya mengekspos data publik yang aman di-cache. Pada *host* statis seperti Nginx, atur `try_files` dan halaman `404.html` internal agar rute yang tidak ada tidak membocorkan struktur direktori.

## Technical Summary

Menjalankan `next build` dengan `output: 'export'` mengeksekusi *Server Components* saat waktu *build* untuk menghasilkan HTML awal dan *payload* navigasi statis, lalu menulis hasilnya ke folder `out`. *Route Handlers* hanya mendukung metode `GET` dan perlu menandai `export const dynamic = 'force-static'` agar ter-prerender. *Client Components* ikut di-*prerender* ke HTML saat *build*, sehingga akses ke `window`, `localStorage`, atau `navigator` harus dibatasi ke fase peramban. Fitur *Cache Components* dan *Partial Prefetching* belum didukung pada mode ini dan harus dinonaktifkan.

## Specifications

| Fitur / Opsi | Dukungan di Static Export | Catatan Implementasi |
| :--- | :--- | :--- |
| `output: 'export'` | Didukung | Menghasilkan aset statis ke `out/` (atau `distDir` kustom). |
| Server Components | Didukung (saat *build*) | Tidak boleh memanggil fungsi server dinamis saat *request*. |
| `next/image` | Butuh *custom loader* | *Default loader* tidak didukung; gunakan `loader: 'custom'` & `loaderFile`. |
| Route Handlers | Terbatas (`GET` saja) | Gunakan `export const dynamic = 'force-static'`. |
| Dynamic Routes | Butuh `generateStaticParams()` | `dynamicParams: true` tanpa `generateStaticParams()` tidak didukung. |
| Cache Components / Partial Prefetching | Belum didukung | Nonaktifkan `cacheComponents` dan `partialPrefetching`. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 2 Desember 2026). |
| Riwayat Versi | `output: 'export'` menggantikan `next export` (dihentikan di v14.0.0; App Router stabil sejak v13.4.0). |
| Fitur Tidak Didukung | ISR, *Server Actions*, *Proxy*, *Rewrites*, *Redirects*, *Headers*, *Draft Mode*, *Intercepting Routes*. |
| Target Hosting | Server statis umum (seperti Nginx dengan `try_files`), GitHub Pages, atau CDN aset statis. |
| Bahasa Pemrograman | Didukung pada TypeScript (`.ts`/`.tsx`) dan JavaScript (`.js`/`.jsx`). |

## Reference

Vercel. (2026, December 2). *Guides: Static Exports*. Next.js Documentation. https://nextjs.org/docs/app/guides/static-exports
