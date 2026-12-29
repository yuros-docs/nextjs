---
date: 2026-12-24T09:00:00+07:00
title: Proxy
group: Next.js
sorts: 5
terms: framework
owner: Nabila Aulia
description: Proxy merupakan fitur Next.js yang memungkinkan kode dijalankan sebelum permintaan selesai diproses. Fitur ini dapat digunakan untuk mengatur respons, seperti melakukan rewrite, redirect, mengubah header, atau memberikan respons secara langsung.
---

## General

Proxy merupakan fitur Next.js yang menjalankan kode sebelum permintaan (*request*) selesai diproses. Mulai Next.js 16, Middleware berganti nama menjadi Proxy untuk memperjelas fungsi dan tujuan penggunaannya.

Proxy memungkinkan pengaturan respons berdasarkan permintaan yang masuk melalui beberapa tindakan, yaitu menulis ulang URL (*rewrite*), mengalihkan pengguna (*redirect*), mengubah header permintaan maupun respons, serta memberikan respons secara langsung.

Penggunaan Proxy meliputi:

- Mengubah header pada seluruh halaman atau halaman tertentu.
- Mengarahkan permintaan berdasarkan hasil pengujian A/B atau eksperimen.
- Melakukan pengalihan berdasarkan informasi dari permintaan yang masuk.

Untuk pengalihan sederhana, Next.js menyarankan penggunaan konfigurasi `redirects` pada `next.config.ts`. Proxy lebih sesuai untuk pengalihan yang membutuhkan akses ke data permintaan atau logika yang lebih kompleks.

Proxy tidak dirancang untuk pengambilan data yang membutuhkan waktu lama, pengelolaan sesi secara menyeluruh, maupun proses otorisasi. Direktif `use cache` dan `use server` juga tidak dapat digunakan di dalam Proxy. Sementara itu, opsi `cache`, `next.revalidate`, dan `next.tags` pada `fetch` tidak membuat respons tersimpan dalam cache.

File Proxy menggunakan nama `proxy.ts` atau `proxy.js` dan ditempatkan di direktori utama proyek atau direktori `src`, sejajar dengan direktori `app` atau `pages`. Dalam satu file, hanya boleh terdapat satu fungsi Proxy. Logikanya tetap dapat dipisahkan ke beberapa modul dan diimpor ke file utama.

Fungsi Proxy dapat diekspor menggunakan *named export* atau *default export*. Objek konfigurasi `config` bersifat opsional dan dapat menggunakan properti `matcher` untuk menentukan rute yang akan diproses oleh Proxy.

## Attribute

| Komponen/Properti       | Fungsi |
| ----------------------- | ------ |
| `proxy.ts` / `proxy.js` | File untuk mendefinisikan fungsi Proxy pada proyek Next.js. |
| `proxy`                 | Fungsi yang dijalankan sebelum permintaan selesai diproses. |
| `NextRequest`           | API Next.js yang merepresentasikan permintaan yang masuk. |
| `NextResponse`          | API Next.js untuk mengatur respons, seperti melakukan rewrite, redirect, dan mengubah header. |
| `NextResponse.redirect()` | Metode untuk mengalihkan permintaan ke URL lain. |
| `config`                | Objek konfigurasi opsional untuk mengatur perilaku Proxy. |
| `matcher`               | Properti untuk menentukan jalur permintaan yang akan diproses oleh Proxy. |
| `request`               | Parameter yang berisi informasi permintaan yang masuk. |

## Example

### Code Snippet 1 (Menggunakan named export)

Contoh berikut menunjukkan penggunaan *named export* untuk mengarahkan pengunjung halaman profil perpustakaan ke halaman dashboard.

```ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/dashboard', request.url))
}

export const config = {
  matcher: '/profile/:path*',
}
```

### Code Snippet 2 (Menggunakan default export)

Contoh berikut menunjukkan penggunaan *default export* untuk mengarahkan pengunjung halaman akun ke halaman login.

```ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export default function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/login', request.url))
}

export const config = {
  matcher: '/account/:path*',
}
```

### Code Snippet 3 (Pengalihan ke halaman katalog)

Contoh berikut mengarahkan permintaan yang masuk melalui halaman katalog buku ke halaman daftar koleksi.

```ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/collections', request.url))
}

export const config = {
  matcher: '/catalog/:path*',
}
```

### Code Snippet 4 (Pengalihan ke halaman berita)

Contoh berikut mengarahkan pengunjung yang membuka halaman artikel ke halaman berita perpustakaan.

```ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/news', request.url))
}

export const config = {
  matcher: '/articles/:path*',
}
```

### Code Snippet 5 (Pengalihan ke halaman bantuan)

Contoh berikut mengarahkan permintaan dari halaman dukungan ke halaman pusat bantuan perpustakaan.

```ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/help', request.url))
}

export const config = {
  matcher: '/support/:path*',
}
```

## Security and Privacy

Proxy dapat digunakan untuk melakukan pemeriksaan awal (*optimistic checks*), seperti pengalihan berdasarkan hak akses pengguna. Namun, fitur ini tidak disarankan untuk mengelola sesi secara menyeluruh maupun menangani proses otorisasi. Untuk kebutuhan tersebut, pemeriksaan keamanan tetap perlu dilakukan pada bagian aplikasi yang sesuai, seperti Server Component, Route Handler, atau Server Function.

## Technical Summary

Proxy merupakan fitur Next.js yang menjalankan kode sebelum permintaan selesai diproses. Fitur ini dapat mengatur pengalihan, penulisan ulang URL, perubahan header, dan memberikan respons secara langsung. Proxy menggunakan satu fungsi utama dalam file `proxy.ts` atau `proxy.js`, dengan konfigurasi `matcher` untuk menentukan rute yang akan diproses.

## Spesifications

| Aspek                        | Spesifikasi |
| ---------------------------- | ----------- |
| Fitur                        | Proxy |
| Mulai digunakan              | Next.js 16 sebagai pengganti nama Middleware |
| Nama file                    | `proxy.ts` atau `proxy.js` |
| Lokasi file                  | Direktori utama proyek atau direktori `src` |
| Jumlah fungsi utama          | Satu fungsi Proxy dalam satu file |
| Fungsi utama                 | Menjalankan kode sebelum permintaan selesai diproses |
| Pengaturan respons           | Rewrite, redirect, perubahan header, dan respons langsung |
| API yang digunakan           | `NextRequest` dan `NextResponse` |
| Konfigurasi rute             | `matcher` |
| Konfigurasi fungsi           | Named export atau default export |
| Direktif yang tidak didukung | `use cache` dan `use server` |
| Pengaturan cache pada fetch  | `cache`, `next.revalidate`, dan `next.tags` tidak menyimpan respons dalam cache |

## Compability

| Aspek | Keterangan |
|---|---|
| **Ketersediaan Versi** | **Proxy** tersedia pada **Next.js 16** sebagai pengganti **Middleware**. |
| **Lokasi File** | Dapat ditempatkan di **direktori utama proyek** atau **direktori `src`**, sejajar dengan direktori `app` atau `pages`. |
| **Jenis Ekspor & Rute** | Mendukung ***named export*** maupun ***default export***, serta pengaturan jalur melalui **`matcher`**. |
| **Runtime Default** | Menggunakan **Node.js Runtime** secara default; pengaturan `runtime` **tidak tersedia** dan akan **menghasilkan error** jika ditambahkan. |
| **Batasan Penggunaan** | **Tidak dirancang** untuk pengambilan data yang membutuhkan waktu lama, pengelolaan sesi secara menyeluruh, maupun penanganan otorisasi. |
| **Batasan Direktif** | Direktif `use cache` dan `use server` **tidak dapat digunakan** di dalam Proxy. |

## Reference

Vercel. (2026). *proxy.js*. Next.js. https://nextjs.org/docs/app/api-reference/file-conventions/proxy
