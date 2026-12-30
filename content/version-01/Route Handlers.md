---
date: 2026-12-29T09:00:00+07:00
title: Route Handlers
group: Next.js
sorts: 4
terms: framework
owner: Nabila Aulia
description: Dokumentasi mengenai penggunaan Route Handlers untuk menangani permintaan HTTP pada rute tertentu dalam aplikasi Next.js, termasuk pengaturan metode HTTP, caching, dan konteks rute.
---

## General

**Route Handlers**

Route Handlers merupakan fitur Next.js untuk membuat fungsi khusus dalam menangani permintaan HTTP pada rute tertentu. Fitur ini menggunakan API `Request` dan `Response` dari Web API serta hanya dapat digunakan di dalam direktori `app`.

Route Handlers memiliki fungsi yang setara dengan API Routes pada direktori `pages`, sehingga keduanya tidak perlu digunakan secara bersamaan.

**Konvensi dan Metode HTTP**

Route Handlers dibuat menggunakan file `route.js` atau `route.ts` di dalam direktori `app`. File tersebut dapat ditempatkan pada berbagai lokasi, tetapi tidak boleh berada pada segmen rute yang sama dengan `page.js`.

Next.js mendukung tujuh metode HTTP, yaitu `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, dan `OPTIONS`. Jika menggunakan metode yang tidak didukung, Next.js akan memberikan respons `405 Method Not Allowed`.

Selain API `Request` dan `Response`, Next.js juga menyediakan `NextRequest` dan `NextResponse` yang memiliki fitur tambahan untuk menangani kebutuhan lebih kompleks.

**Caching**

Secara default, Route Handlers tidak menyimpan respons ke dalam cache. Namun, caching dapat diaktifkan khusus untuk metode `GET` melalui konfigurasi `dynamic = 'force-static'`. Metode HTTP lainnya tidak mendukung caching.

Ketika Cache Components diaktifkan, Route Handlers dengan metode `GET` dapat menjalani proses prerendering selama tidak mengakses data yang belum di-cache atau data runtime. Penggunaan `use cache` pada fungsi terpisah memungkinkan data tertentu disimpan dalam cache agar dapat dimasukkan ke dalam respons statis. Fungsi `cacheLife()` dapat digunakan untuk mengatur masa berlaku cache.

Konfigurasi `dynamic` tidak dapat digunakan ketika Cache Components diaktifkan. Dalam kondisi tersebut, mekanisme caching menggunakan `use cache` dan `cacheLife()`.

**Penangan Rute Khusus**

Route Handlers khusus, seperti `sitemap.ts`, `opengraph-image.tsx`, dan `icon.tsx`, serta file metadata lainnya, secara default bersifat statis. Sifat tersebut dapat berubah jika menggunakan API yang bergantung pada waktu permintaan atau konfigurasi dinamis.

**Resolusi Rute**

Route Handlers tidak terhubung dengan sistem layout maupun navigasi sisi klien seperti `page`. Untuk menghubungkannya, gunakan elemen HTML biasa seperti `<a>`, bukan komponen `<Link>`.

File `route.js` dan `page.js` tidak boleh berada pada segmen rute yang sama karena salah satunya akan mengambil alih penanganan rute tersebut. Route Handlers dapat digunakan pada rute berbeda, termasuk di dalam segmen dinamis.

**Route Context Helper**

Dalam TypeScript, helper `RouteContext` dapat digunakan untuk menentukan tipe parameter `context` pada Route Handler. Helper ini membantu memberikan tipe data yang sesuai ketika mengakses parameter rute.

Tipe parameter dapat diakses melalui `ctx.params` yang berbentuk Promise. Tipe tersebut dibuat secara otomatis ketika menjalankan `next dev`, `next build`, atau `next typegen`.

## Attribute

| Komponen/Properti       | Fungsi |
| ----------------------- | ------ |
| `route.js` / `route.ts` | File khusus untuk membuat Route Handlers di dalam direktori `app`. |
| `GET`                   | Metode HTTP untuk menangani permintaan GET dan dapat menggunakan caching. |
| `POST`                  | Metode HTTP untuk menangani permintaan POST. |
| `PUT`                   | Metode HTTP untuk menangani permintaan PUT. |
| `PATCH`                 | Metode HTTP untuk menangani permintaan PATCH. |
| `DELETE`                | Metode HTTP untuk menangani permintaan DELETE. |
| `HEAD`                  | Metode HTTP untuk menangani permintaan HEAD. |
| `OPTIONS`               | Metode HTTP untuk menangani permintaan OPTIONS. |
| `Request`               | API Web untuk mengakses informasi permintaan yang diterima. |
| `Response`              | API Web untuk mengatur dan mengirimkan respons. |
| `NextRequest`           | Pengembangan API Request dari Next.js dengan fitur tambahan. |
| `NextResponse`          | Pengembangan API Response dari Next.js dengan fitur tambahan. |
| `dynamic`               | Konfigurasi rute yang dapat diatur menjadi `force-static` untuk mengaktifkan caching pada metode GET jika Cache Components tidak digunakan. |
| `use cache`             | Direktif untuk menyimpan hasil fungsi atau data dalam cache ketika menggunakan Cache Components. |
| `cacheLife()`            | Fungsi dari `next/cache` untuk mengatur masa berlaku cache. |
| `headers()`              | API runtime untuk mengakses informasi header permintaan. |
| `RouteContext`           | Helper TypeScript untuk menentukan tipe parameter konteks rute. |
| `params`                 | Properti yang berisi parameter rute, seperti `id` atau `slug`. |

## Example

### Code Snippet 1 (Membuat Route Handler dengan Metode GET)

Route Handler dibuat melalui file `route.js` atau `route.ts` dengan mengekspor fungsi sesuai metode HTTP yang digunakan. Contoh berikut membuat rute untuk menampilkan data koleksi buku.

```ts
export async function GET(request: Request) {
  return Response.json({
    message: 'Daftar koleksi buku',
  })
}
```

### Code Snippet 2 (Menggunakan Route Context Helper)

Helper `RouteContext` digunakan untuk menentukan tipe parameter konteks rute. Contoh berikut mengambil nilai `id` dari parameter rute buku.

```ts
import type { NextRequest } from 'next/server'

export async function GET(
  _req: NextRequest,
  ctx: RouteContext<'/books/[id]'>
) {
  const { id } = await ctx.params
  return Response.json({ id })
}
```

### Code Snippet 3 (Mengakses Data Runtime dengan Headers)

Fungsi `headers()` digunakan untuk mengambil informasi header yang berkaitan dengan permintaan tertentu. Contoh berikut mengambil informasi browser pengunjung perpustakaan.

```ts
import { headers } from 'next/headers'

export async function GET() {
  const headersList = await headers()
  const userAgent = headersList.get('user-agent')

  return Response.json({ userAgent })
}
```

### Code Snippet 4 (Route Handler Dinamis)

Contoh berikut menggunakan `Math.random()` untuk menghasilkan angka secara acak. Karena nilainya berubah-ubah, respons dibuat ketika permintaan diterima, bukan saat proses build.

```ts
export async function GET() {
  return Response.json({
    randomNumber: Math.random(),
  })
}
```

### Code Snippet 5 (Route Handler Statis)

Contoh berikut mengembalikan data JSON tanpa mengakses data runtime atau data yang belum di-cache sehingga dapat melalui proses prerendering.

```ts
export async function GET() {
  return Response.json({
    projectName: 'Digital Library',
  })
}
```

## Security and Privacy

Route Handlers dapat mengakses informasi permintaan, seperti header, cookie, dan isi permintaan. Informasi tersebut termasuk data runtime yang hanya tersedia ketika permintaan berlangsung.

Proses prerendering akan berhenti ketika Route Handler menggunakan informasi yang bergantung pada permintaan, seperti properti objek request, API runtime, permintaan jaringan, kueri database, operasi sistem file asinkron, nilai acak, dan timestamp. Dengan demikian, data yang bergantung pada permintaan tertentu tidak diproses sebagai respons statis.

## Technical Summary

Route Handlers digunakan untuk menangani permintaan HTTP melalui file `route.js` atau `route.ts` di dalam direktori `app`. Fitur ini mendukung tujuh metode HTTP dan menyediakan API tambahan seperti `NextRequest` dan `NextResponse`.

Secara default, respons tidak disimpan dalam cache. Namun, metode `GET` dapat menggunakan konfigurasi caching. Ketika Cache Components diaktifkan, proses prerendering dan penggunaan `use cache` pada fungsi terpisah dapat membantu menghasilkan respons statis.

## Spesifications

| Aspek                         | Spesifikasi |
| ----------------------------- | ----------- |
| Fitur                         | Route Handlers |
| Lokasi penggunaan             | Direktori `app` |
| Nama file                     | `route.js` atau `route.ts` |
| API dasar                     | `Request` dan `Response` |
| API tambahan                  | `NextRequest` dan `NextResponse` |
| Metode HTTP                   | GET, POST, PUT, PATCH, DELETE, HEAD, dan OPTIONS |
| Respons metode tidak didukung | `405 Method Not Allowed` |
| Pengaturan caching default    | Tidak menyimpan respons ke dalam cache. |
| Metode yang mendukung caching | GET |
| Konfigurasi caching            | `dynamic = 'force-static'` jika Cache Components tidak digunakan. |
| Cache Components              | Mendukung penggunaan `use cache` dan `cacheLife()`. |
| Route Context Helper           | `RouteContext` untuk menentukan tipe parameter konteks rute. |
| Proses prerendering             | Berhenti ketika mengakses data runtime atau data yang belum di-cache. |

## Compability

| Aspek | Keterangan |
|---|---|
| **Directeri App** | Route Handlers hanya dapat digunakan di dalam direktori **`App`**. |
| **Direktori Pages** | Route Handlers memiliki fungsi yang setara dengan**Api Routes**, tetapi keduanya **tidak perlu digunakan** secara bersamaan. |
| **File Page dan Route** | `page.js` dan `route.js` **tidak dapat ditempatkan** pada segmen ruteyang sama. |
| **Navigasi** | Route Handlers **tidak terhubung** dengan navigasi sisi klien menggunakan `<Link>`. Gunakan elemen HTML **`<a>`** untukmenghubungan rute. |
| **Metode HHTP** | Mendukung **GET**, **POST**, **PUT**, **PATCH**, **DELETE**, **HEAD**, dan **OPTIONS**. |
| **Caching** | Secara default **tidak aktif** dan hanya dapat diterapkan pada metode **GET**. |
| **Cache Components** | Route Handlers dapat menjalani proses prerenderin selam **tidak mengakses data** yang belum di-cache ataudata runtime. Pengguna `use cache` harus ditempatkan pada **fungsi terpisah**, bukan langsung didalam fungsi Route Handlers. |
| **Route Context Helper** | Tersedia untuk **TypeScript** dan tipe parameternya dibuat melalui `next dev`, `next build`, atau `next typegen`. |

## Reference

Vercel. (2026). *Route Handlers*. Next.js. https://nextjs.org/docs/app/getting-started/route-handlers





