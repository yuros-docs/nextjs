---
date : 2026-12-24T09:00:00+07:00
title: Deploying
group: Next.Js
sorts: 6
terms: programing
owner: Nabila Aulia
description: Deployment merupakan proses menerapkan aplikasi Next.js agar dapat dijalankan pada berbagai lingkungan, seperti server Node.js, kontainer Docker, hosting statis, maupun platform yang menggunakan adaptor.
---

## ** General **

### Server Node.js

Aplikasi Next.js dapat dijalankan pada penyedia layanan yang mendukung Node.js. Metode ini memerlukan skrip build dan start di dalam package.json. Penerapan melalui server Node.js mendukung seluruh fitur Next.js.

### Docker

Aplikasi Next.js dapat diterapkan menggunakan kontainer Docker pada berbagai penyedia layanan. Penerapan juga dapat menggunakan pengelola kontainer seperti Kubernetes atau layanan cloud yang mendukung Docker. Metode ini mendukung seluruh fitur Next.js.

Docker cocok untuk lingkungan produksi. Sementara itu, pengguna Mac dan Windows disarankan menggunakan npm run dev secara lokal selama pengembangan karena dapat memberikan performa lebih baik.

### Ekspor Statis

Next.js dapat membangun aplikasi menjadi situs statis atau Single Page Application (SPA). Hasil ekspor dapat dihosting pada server web yang mampu menyajikan file HTML, CSS, dan JavaScript, seperti AWS S3, Nginx, dan Apache.

Metode ini memiliki keterbatasan karena tidak mendukung fitur Next.js yang membutuhkan server.

### Adaptor

Adaptor memungkinkan aplikasi Next.js dijalankan pada berbagai platform dengan menyesuaikan kemampuan infrastruktur yang tersedia. Melalui Deployment Adapter API, platform dapat mengatur proses pembangunan dan penerapan aplikasi sesuai kebutuhannya.

Adaptor terverifikasi merupakan proyek open source yang telah menjalani pengujian kompatibilitas Next.js dan dikelola melalui organisasi Next.js di GitHub. Selain itu, terdapat platform lain yang menyediakan integrasi Next.js secara mandiri, tetapi belum melalui proses verifikasi dari tim Next.js.

## Attributes

| Komponen/Properti      | Fungsi                                                                                                                 |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Node.js                | Lingkungan server untuk menjalankan aplikasi Next.js.                                                                  |
| `package.json`         | File yang memuat skrip untuk menjalankan proses pengembangan, pembangunan, dan penerapan aplikasi.                     |
| `dev`                  | Skrip untuk menjalankan aplikasi dalam mode pengembangan menggunakan `next dev`.                                       |
| `build`                | Skrip untuk membangun aplikasi menggunakan `next build`.                                                               |
| `start`                | Skrip untuk menjalankan server produksi menggunakan `next start`.                                                      |
| Docker                 | Platform kontainer untuk menerapkan aplikasi Next.js.                                                                  |
| Kubernetes             | Pengelola kontainer yang dapat digunakan dalam penerapan aplikasi Next.js.                                             |
| `output: "standalone"` | Konfigurasi untuk menghasilkan image Docker yang lebih kecil dan berisi file runtime serta dependensi yang diperlukan. |
| `output: "export"`     | Konfigurasi untuk menghasilkan aplikasi dalam bentuk situs statis.                                                     |
| Deployment Adapter API | API yang memungkinkan platform menyesuaikan proses pembangunan dan penerapan aplikasi Next.js.                         |
| Adaptor terverifikasi  | Adaptor yang telah menjalani pengujian kompatibilitas Next.js.                                                         |

## Example

###  code snipet 1 (Konfigurasi Skrip pada package.json)

Contoh berikut menunjukkan skrip yang diperlukan untuk menjalankan aplikasi Next.js menggunakan server Node.js.

{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}

###  code snipet 2 (Menjalankan Proses Build)

npm run build

Perintah ini digunakan untuk membangun aplikasi Next.js sebelum dijalankan pada server produksi.

###  code snipet 3 (Menjalankan Server Node.js)

npm run start

Perintah ini digunakan untuk menjalankan aplikasi yang telah dibangun menggunakan server Node.js.

###  code snipet 4 (Menjalankan Mode Pengembangan)

npm run dev

Perintah ini digunakan untuk menjalankan aplikasi dalam lingkungan pengembangan lokal.

###  code snipet 5 (Konfigurasi Ekspor Statis)

const nextConfig = {
  output: "export",
}

module.exports = nextConfig


Konfigurasi ini menggunakan output: "export" untuk menghasilkan aplikasi dalam bentuk situs statis.

## Security and Privacy

Proxy dapat digunakan untuk melakukan pemeriksaan awal (optimistic checks), seperti pengalihan berdasarkan hak akses pengguna. Namun, fitur ini tidak disarankan untuk mengelola sesi secara menyeluruh maupun menangani proses otorisasi. Untuk kebutuhan tersebut, proses pengolahan data sebaiknya ditempatkan pada bagian aplikasi yang mendukungnya, seperti Server Component atau Route Handler.

## Technical Summary

Next.js menyediakan empat metode penerapan aplikasi, yaitu server Node.js, Docker, ekspor statis, dan adaptor. Server Node.js dan Docker mendukung seluruh fitur Next.js, sedangkan ekspor statis memiliki keterbatasan pada fitur yang membutuhkan server. Adaptor memungkinkan platform menyesuaikan proses pembangunan dan penerapan aplikasi berdasarkan kemampuan infrastrukturnya.

## Spesifications

| Aspek                       | Spesifikasi                                             |
| --------------------------- | ------------------------------------------------------- |
| Fitur                       | Deployment                                              |
| Metode penerapan            | Server Node.js, Docker, ekspor statis, dan adaptor      |
| Server Node.js              | Mendukung seluruh fitur Next.js                         |
| Persyaratan Node.js         | Mendukung skrip `build` dan `start` pada `package.json` |
| Perintah pembangunan        | `npm run build`                                         |
| Perintah menjalankan server | `npm run start`                                         |
| Kontainer                   | Docker                                                  |
| Pengelola kontainer         | Kubernetes                                              |
| Konfigurasi Docker          | `output: "standalone"` atau `output: "export"`          |
| Ekspor statis               | Menghasilkan file HTML, CSS, dan JavaScript             |
| Contoh hosting statis       | AWS S3, Nginx, dan Apache                               |
| Adaptor                     | Menggunakan Deployment Adapter API                      |
| Adaptor terverifikasi       | Vercel dan Bun                                          |

## Compatibility

Penerapan aplikasi Next.js dapat dilakukan pada berbagai lingkungan, bergantung pada dukungan fitur masing-masing metode. Server Node.js dan Docker mendukung seluruh fitur Next.js, sedangkan ekspor statis hanya mendukung fitur yang tidak membutuhkan server. Adaptor memungkinkan aplikasi disesuaikan dengan kemampuan platform yang digunakan.

Adaptor terverifikasi telah menjalani pengujian kompatibilitas Next.js, sedangkan integrasi mandiri dari platform lain belum melalui proses verifikasi tersebut. Karena itu, dukungan fitur dan tingkat kompatibilitasnya dapat berbeda pada setiap platform.

## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
