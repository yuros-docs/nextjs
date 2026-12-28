---
date : 2026-12-24T09:00:00+07:00
title: Proxy
group: Next.Js
sorts: 5
terms: programing
owner: Nabila Aulia
description: Proxy merupakan fitur Next.js yang memungkinkan kode dijalankan sebelum permintaan selesai diproses. Fitur ini dapat digunakan untuk mengatur respons, seperti melakukan rewrite, redirect, mengubah header, atau memberikan respons secara langsung.
---

## ** General **

Proxy merupakan fitur Next.js yang menjalankan kode sebelum permintaan (*request*) selesai diproses. Mulai Next.js 16, Middleware berganti nama menjadi Proxy tanpa mengubah fungsi dan cara kerjanya.

Proxy memungkinkan pengaturan respons permintaan melalui beberapa tindakan, yaitu menulis ulang URL (*rewrite*), mengalihkan pengguna (*redirect*), mengubah header permintaan maupun respons, serta memberikan respons secara langsung.

Penggunaan Proxy meliputi:

- Mengubah header pada seluruh halaman atau halaman tertentu.
- Mengarahkan permintaan berdasarkan hasil pengujian A/B atau eksperimen.
- Melakukan pengalihan berdasarkan informasi dari permintaan yang masuk.

Untuk pengalihan sederhana, Next.js menyarankan penggunaan konfigurasi `redirects` pada `next.config.ts`. Proxy lebih sesuai untuk pengalihan yang membutuhkan akses ke data permintaan atau logika yang lebih kompleks.

Proxy tidak dirancang untuk pengambilan data yang membutuhkan waktu lama, pengelolaan sesi secara menyeluruh, maupun proses otorisasi. Direktif `use cache` dan `use server` juga tidak berfungsi di dalam Proxy. Sementara itu, opsi `cache`, `next.revalidate`, dan `next.tags` pada `fetch` tidak membuat respons tersimpan dalam cache.

File Proxy menggunakan nama `proxy.ts` atau `proxy.js` dan hanya boleh ada satu file utama dalam satu proyek. File tersebut dapat ditempatkan di direktori utama atau `src`. Logika Proxy tetap dapat dipisahkan ke beberapa modul dan diimpor ke file utama.

Fungsi Proxy dapat diekspor menggunakan *named export* atau *default export*. Properti `matcher` digunakan untuk menentukan rute yang akan diproses oleh Proxy.

## Attributes

| Komponen/Properti       | Fungsi                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| `proxy.ts` / `proxy.js` | File untuk mendefinisikan fungsi Proxy pada proyek Next.js.                     |
| `proxy`                 | Fungsi yang dijalankan sebelum permintaan selesai diproses.                     |
| `NextRequest`           | API Next.js yang digunakan sebagai tipe parameter permintaan pada fungsi Proxy. |
| `NextResponse`          | API Next.js untuk mengatur respons, seperti melakukan pengalihan.               |
| `redirect()`            | Metode untuk mengalihkan permintaan ke URL lain.                                |
| `config`                | Objek konfigurasi yang digunakan untuk mengatur perilaku Proxy.                 |
| `matcher`               | Properti untuk menentukan jalur yang akan dijalankan oleh Proxy.                |
| `request`               | Parameter yang berisi informasi permintaan yang masuk.                          |

## Example

###  code snipet 1 (Menggunakan named export)

import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/dashboard', request.url))
}

export const config = {
  matcher: '/profile/:path*',
}

###  code snipet 2 (Menggunakan default export)

import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export default function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/login', request.url))
}

export const config = {
  matcher: '/account/:path*',
}

###  code snipet 3 (Pengalihan ke halaman produk)

import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/products', request.url))
}

export const config = {
  matcher: '/shop/:path*',
}

###  code snipet 4 (Pengalihan ke halaman berita)

import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/news', request.url))
}

export const config = {
  matcher: '/articles/:path*',
}

###  code snipet 5 (Pengalihan ke halaman bantuan)

import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function proxy(request: NextRequest) {
  return NextResponse.redirect(new URL('/help', request.url))
}

export const config = {
  matcher: '/support/:path*',
}

## Security and Privacy

Proxy dapat digunakan untuk melakukan pemeriksaan awal (optimistic checks), seperti pengalihan berdasarkan hak akses pengguna. Namun, fitur ini tidak disarankan untuk mengelola sesi secara menyeluruh maupun menangani proses otorisasi. Untuk kebutuhan tersebut, proses pengolahan data sebaiknya ditempatkan pada bagian aplikasi yang mendukungnya, seperti Server Component atau Route Handler.

## Technical Summary

Proxy merupakan fitur Next.js yang menjalankan kode sebelum permintaan selesai diproses. Fitur ini dapat mengatur pengalihan, penulisan ulang URL, perubahan header, dan respons secara langsung. Proxy menggunakan satu file utama proxy.ts atau proxy.js, dengan konfigurasi matcher untuk menentukan rute yang akan diproses.

## Spesifications

| Aspek                        | Spesifikasi                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------- |
| Fitur                        | Proxy                                                                           |
| Mulai digunakan              | Next.js 16 sebagai pengganti nama Middleware                                    |
| Nama file                    | `proxy.ts` atau `proxy.js`                                                      |
| Lokasi file                  | Direktori utama proyek atau direktori `src`                                     |
| Jumlah file utama            | Satu file Proxy dalam satu proyek                                               |
| Fungsi utama                 | Menjalankan kode sebelum permintaan selesai diproses                            |
| Pengaturan respons           | Rewrite, redirect, perubahan header, dan respons langsung                       |
| API yang digunakan           | `NextRequest` dan `NextResponse`                                                |
| Konfigurasi rute             | `matcher`                                                                       |
| Konfigurasi file             | Named export atau default export                                                |
| Direktif yang tidak didukung | `use cache` dan `use server`                                                    |
| Pengaturan cache pada fetch  | `cache`, `next.revalidate`, dan `next.tags` tidak menyimpan respons dalam cache |

## Compatibility

Proxy tersedia pada Next.js 16 sebagai pengganti Middleware. File Proxy dapat ditempatkan di direktori utama proyek atau direktori src, sejajar dengan direktori app atau pages. Fungsi Proxy mendukung penggunaan named export maupun default export, serta pengaturan jalur melalui matcher.

Dalam penggunaannya, Proxy memiliki beberapa batasan. Fitur ini tidak dirancang untuk pengambilan data yang membutuhkan waktu lama, pengelolaan sesi secara menyeluruh, maupun penanganan otorisasi. Direktif use cache dan use server juga tidak dapat digunakan di dalam Proxy.

## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
