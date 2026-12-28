---
date : 2026-12-24T09:00:00+07:00
title: Route Handlers
group: Next.Js
sorts: 4
terms: programing
owner: Nabila Aulia
description: Dokumentasi mengenai penggunaan Route Handlers untuk menangani permintaan HTTP pada rute tertentu dalam aplikasi Next.js, termasuk pengaturan metode HTTP, caching, dan konteks rute.
---

## General

### ** Route Handlers **

Route Handlers merupakan fitur Next.js untuk membuat fungsi khusus dalam menangani permintaan HTTP pada rute tertentu. Fitur ini menggunakan API Request dan Response dari Web API serta hanya dapat digunakan di dalam direktori app.
Route Handlers memiliki fungsi yang setara dengan API Routes pada direktori pages, sehingga keduanya tidak perlu digunakan secara bersamaan.

### ** Konvensi dan Metode HTTP **

Route Handlers dibuat menggunakan file route.js atau route.ts di dalam direktori app. File tersebut dapat ditempatkan pada berbagai lokasi, tetapi tidak boleh berada pada segmen rute yang sama dengan page.js.
Next.js mendukung metode HTTP GET, POST, PUT, PATCH, DELETE, HEAD, dan OPTIONS. Jika menggunakan metode yang tidak didukung, Next.js akan memberikan respons 405 Method Not Allowed.
Selain API Request dan Response, Next.js juga menyediakan NextRequest dan NextResponse yang memiliki fitur tambahan untuk menangani kebutuhan lebih kompleks.

### ** Caching **

Secara default, Route Handlers tidak menyimpan respons ke dalam cache. Namun, caching dapat diaktifkan khusus untuk metode GET melalui konfigurasi dynamic = 'force-static'. Metode HTTP lainnya tidak mendukung caching.
Ketika fitur Cache Components diaktifkan, Route Handlers dapat menjalani proses prerendering selama tidak mengakses data yang belum di-cache atau data runtime. Penggunaan use cache memungkinkan data tertentu disimpan dalam cache agar dapat dimasukkan ke dalam respons statis.

### ** Penangan Rute Khusus **

Route Handlers khusus, seperti sitemap.ts, opengraph-image.tsx, dan icon.tsx, serta file metadata lainnya, secara default bersifat statis. Sifat tersebut dapat berubah jika menggunakan API yang bergantung pada waktu permintaan atau konfigurasi dinamis.

### ** Resolusi Rute **

Route Handlers tidak terhubung dengan sistem layout maupun navigasi sisi klien seperti page. Untuk menghubungkannya, gunakan elemen HTML biasa seperti <a>, bukan komponen <Link>.
File route.js dan page.js tidak boleh berada pada segmen rute yang sama karena salah satunya akan mengambil alih penanganan rute tersebut. Route Handlers dapat digunakan pada rute berbeda, termasuk di dalam segmen dinamis.

### ** Route Context Helper **

Dalam TypeScript, helper RouteContext dapat digunakan untuk menentukan tipe parameter context pada Route Handler. Helper ini membantu memberikan tipe data yang sesuai ketika mengakses parameter rute.

## Attributes

| Komponen/Properti       | Fungsi                                                                                                |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `route.js` / `route.ts` | File khusus untuk membuat Route Handlers di dalam direktori `app`.                                    |
| `GET`                   | Metode HTTP untuk menangani permintaan GET dan dapat menggunakan caching.                             |
| `POST`                  | Metode HTTP untuk menangani permintaan POST.                                                          |
| `PUT`                   | Metode HTTP untuk menangani permintaan PUT.                                                           |
| `PATCH`                 | Metode HTTP untuk menangani permintaan PATCH.                                                         |
| `DELETE`                | Metode HTTP untuk menangani permintaan DELETE.                                                        |
| `HEAD`                  | Metode HTTP untuk menangani permintaan HEAD.                                                          |
| `OPTIONS`               | Metode HTTP untuk menangani permintaan OPTIONS.                                                       |
| `Request`               | API Web untuk mengakses informasi permintaan yang diterima.                                           |
| `Response`              | API Web untuk mengatur dan mengirimkan respons.                                                       |
| `NextRequest`           | Pengembangan API Request dari Next.js dengan fitur tambahan.                                          |
| `NextResponse`          | Pengembangan API Response dari Next.js dengan fitur tambahan.                                         |
| `dynamic`               | Konfigurasi rute yang dapat diatur menjadi `force-static` untuk mengaktifkan caching pada metode GET. |
| `use cache`             | Direktif untuk menyimpan data dalam cache ketika menggunakan Cache Components.                        |
| `cacheLife()`           | Fungsi dari `next/cache` untuk mengatur masa berlaku cache.                                           |
| `headers()`             | API runtime untuk mengakses informasi header permintaan.                                              |
| `RouteContext`          | Helper TypeScript untuk menentukan tipe parameter konteks rute.                                       |
| `params`                | Properti yang berisi parameter rute, seperti `id` atau `slug`.                                        |

## Example

###  code snipet 1 (Membuat Route Handler dengan Metode GET)

Route Handler dibuat melalui file route.js atau route.ts dengan mengekspor fungsi sesuai metode HTTP yang digunakan.

export async function GET(request: Request) {}

###  code snipet 2 (Menggunakan Route Context Helper)

Helper RouteContext digunakan untuk menentukan tipe parameter konteks rute. Contoh berikut mengambil nilai id dari parameter rute.

import type { NextRequest } from 'next/server'

export async function GET(_req: NextRequest, ctx: RouteContext<'/books/[id]'>) {
  const { id } = await ctx.params
  return Response.json({ id })
}

###  code snipet 3 (Mengakses Data Runtime dengan Headers)

Fungsi headers() digunakan untuk mengambil informasi header yang berkaitan dengan permintaan tertentu.

import { headers } from 'next/headers'

export async function GET() {
  const headersList = await headers()
  const userAgent = headersList.get('user-agent')

  return Response.json({ userAgent })

}

###  code snipet 4 (Route Handler Dinamis)

Contoh berikut menggunakan Math.random() untuk menghasilkan angka secara acak. Karena nilainya berubah-ubah, respons dibuat ketika permintaan diterima, bukan saat proses build.

export async function GET() {
  return Response.json({
    randomNumber: Math.random(),
  })
}

###  code snipet 5 (Route Handler Statis)

Contoh berikut mengembalikan data JSON tanpa mengakses data runtime atau data yang belum di-cache sehingga dapat melalui proses prerendering.
export async function GET() {
  return Response.json({
    projectName: 'Library',
  })
}

## Security and Privacy

Route Handlers memiliki ketentuan dalam menangani permintaan dan mengakses data. Proses prerendering akan berhenti ketika Route Handler menggunakan informasi yang hanya tersedia saat permintaan berlangsung, seperti header, cookie, dan isi permintaan. Selain itu, penggunaan API runtime, permintaan jaringan, kueri database, operasi sistem file, serta nilai acak dan timestamp juga dapat membuat respons diproses secara dinamis. Dengan demikian, data yang bergantung pada permintaan tertentu tidak diproses sebagai respons statis.

## Technical Summary

Route Handlers digunakan untuk menangani permintaan HTTP melalui file route.js atau route.ts di dalam direktori app. Fitur ini mendukung tujuh metode HTTP dan menyediakan API tambahan seperti NextRequest dan NextResponse.

Secara default, respons tidak disimpan dalam cache. Namun, metode GET dapat menggunakan konfigurasi caching. Ketika Cache Components diaktifkan, proses prerendering dan penggunaan use cache dapat membantu menghasilkan respons statis.

## Spesifications


| Aspek                         | Spesifikasi                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| Fitur                         | Route Handlers                                               |
| Lokasi penggunaan             | Direktori `app`                                              |
| Nama file                     | `route.js` atau `route.ts`                                   |
| API dasar                     | `Request` dan `Response`                                     |
| API tambahan                  | `NextRequest` dan `NextResponse`                             |
| Metode HTTP                   | GET, POST, PUT, PATCH, DELETE, HEAD, dan OPTIONS             |
| Respons metode tidak didukung | `405 Method Not Allowed`                                     |
| Pengaturan caching default    | Tidak menyimpan respons ke dalam cache.                      |
| Metode yang mendukung caching | GET                                                          |
| Konfigurasi caching           | `dynamic = 'force-static'`                                   |
| Cache Components              | Mendukung penggunaan `use cache` dan `cacheLife()`.          |
| Route Context Helper          | `RouteContext` untuk menentukan tipe parameter konteks rute. |

## Compability

- ** Direktori App: ** Route Handlers hanya dapat digunakan di dalam direktori app.
- ** Direktori Pages: ** Route Handlers memiliki fungsi yang setara dengan API Routes, tetapi keduanya tidak perlu digunakan secara bersamaan.
- ** File Page dan Route: ** page.js dan route.js tidak dapat ditempatkan pada segmen rute yang sama.
- ** Navigasi: ** Route Handlers tidak terhubung dengan navigasi sisi klien menggunakan <Link>. Gunakan elemen HTML <a> untuk menghubungkan rute.
- ** Metode HTTP: ** Mendukung GET, POST, PUT, PATCH, DELETE, HEAD, dan OPTIONS.
- ** Caching: ** Secara default tidak aktif dan hanya dapat diterapkan pada metode GET.
- ** Cache Components: ** Route Handlers dapat menjalani proses prerendering selama tidak mengakses data yang belum di-cache atau data runtime.


## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
