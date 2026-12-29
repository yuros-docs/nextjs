---
date: 2026-12-24T09:00:00+07:00
title: Deploying
group: Next.js
sorts: 6
terms: "programing"
owner: Nabila Aulia
description: Deploying merupakan proses menerapkan aplikasi Next.js ke lingkungan produksi melalui server Node.js, Docker, ekspor statis, atau adaptor yang menyesuaikan kebutuhan platform.
---

## General

### Server Node.js

Aplikasi Next.js dapat diterapkan pada penyedia layanan yang mendukung Node.js. Metode ini memerlukan skrip `build` dan `start` di dalam `package.json`. Setelah aplikasi dibangun menggunakan `npm run build`, server produksi dapat dijalankan dengan `npm run start`. Penerapan melalui server Node.js mendukung seluruh fitur Next.js.

### Docker

Aplikasi Next.js dapat diterapkan menggunakan kontainer Docker pada berbagai penyedia layanan yang mendukung Docker. Penerapan juga dapat menggunakan pengelola kontainer seperti Kubernetes atau layanan cloud. Metode ini mendukung seluruh fitur Next.js.

Docker cocok digunakan untuk lingkungan produksi. Sementara itu, pengguna Mac dan Windows disarankan menjalankan `npm run dev` secara lokal selama pengembangan karena dapat memberikan performa yang lebih baik.

Next.js menyediakan konfigurasi `output: "standalone"` untuk menghasilkan keluaran mandiri yang berisi file runtime dan dependensi yang diperlukan.

### Ekspor Statis

Next.js dapat menghasilkan situs statis atau Single Page Application (SPA). Hasil ekspor dapat dihosting pada server web yang mampu menyajikan file HTML, CSS, dan JavaScript, seperti AWS S3, Nginx, dan Apache.

Metode ini memiliki keterbatasan karena tidak mendukung fitur Next.js yang membutuhkan server saat aplikasi dijalankan.

### Adaptor

Adaptor memungkinkan aplikasi Next.js dijalankan pada berbagai platform dengan menyesuaikan kemampuan infrastruktur yang tersedia. Melalui Deployment Adapter API, platform dapat menyesuaikan proses pembangunan dan penerapan aplikasi.

Adaptor terverifikasi merupakan proyek open source yang telah menjalani pengujian kompatibilitas Next.js dan dikelola melalui organisasi Next.js di GitHub. Selain itu, terdapat platform lain yang menyediakan integrasi Next.js secara mandiri, tetapi belum melalui proses verifikasi dari tim Next.js.

## Attributes

| Komponen/Properti      | Fungsi |
| ---------------------- | ------ |
| Node.js                | Lingkungan server untuk menjalankan aplikasi Next.js. |
| `package.json`         | File yang memuat skrip untuk menjalankan proses pengembangan, pembangunan, dan penerapan aplikasi. |
| `dev`                  | Skrip untuk menjalankan aplikasi dalam mode pengembangan menggunakan `next dev`. |
| `build`                | Skrip untuk membangun aplikasi menggunakan `next build`. |
| `start`                | Skrip untuk menjalankan server produksi menggunakan `next start`. |
| Docker                 | Platform kontainer untuk menerapkan aplikasi Next.js. |
| Kubernetes             | Pengelola kontainer yang dapat digunakan dalam penerapan aplikasi Next.js. |
| `output: "standalone"` | Konfigurasi untuk menghasilkan keluaran mandiri yang berisi file runtime dan dependensi yang diperlukan. |
| `output: "export"`     | Konfigurasi untuk menghasilkan aplikasi dalam bentuk situs statis. |
| Deployment Adapter API | API yang memungkinkan platform menyesuaikan proses pembangunan dan penerapan aplikasi Next.js. |
| Adaptor terverifikasi  | Adaptor yang telah menjalani pengujian kompatibilitas Next.js. |

## Example

### Code Snippet 1 (Konfigurasi Skrip pada package.json)

Contoh berikut menunjukkan skrip yang diperlukan untuk menjalankan aplikasi perpustakaan digital menggunakan server Node.js.

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

### Code Snippet 2 (Menjalankan Proses Build)

Perintah berikut digunakan untuk membangun aplikasi perpustakaan digital sebelum dijalankan pada server produksi.

```bash
npm run build
```

### Code Snippet 3 (Menjalankan Server Node.js)

Setelah proses build selesai, perintah berikut digunakan untuk menjalankan aplikasi pada server produksi.

```bash
npm run start
```

### Code Snippet 4 (Menjalankan Mode Pengembangan)

Perintah berikut digunakan untuk menjalankan aplikasi perpustakaan digital dalam lingkungan pengembangan lokal.

```bash
npm run dev
```

### Code Snippet 5 (Konfigurasi Ekspor Statis)

Contoh berikut menunjukkan konfigurasi untuk menghasilkan aplikasi perpustakaan digital dalam bentuk situs statis.

```js
const nextConfig = {
  output: "export",
};

module.exports = nextConfig;
```

## Security and Privacy

Proxy dapat digunakan untuk melakukan pemeriksaan awal (optimistic checks), seperti pengalihan berdasarkan hak akses pengguna. Namun, fitur ini tidak disarankan untuk mengelola sesi secara menyeluruh maupun menangani proses otorisasi. Untuk kebutuhan tersebut, proses pengolahan data sebaiknya ditempatkan pada bagian aplikasi yang mendukungnya, seperti Server Component atau Route Handler.

## Technical Summary

Next.js menyediakan empat metode penerapan aplikasi, yaitu server Node.js, Docker, ekspor statis, dan adaptor. Server Node.js dan Docker mendukung seluruh fitur Next.js, sedangkan ekspor statis hanya mendukung fitur yang tidak membutuhkan server. Adaptor memungkinkan platform menyesuaikan proses pembangunan dan penerapan aplikasi berdasarkan kemampuan infrastrukturnya.

## Specifications

| Aspek | Spesifikasi |
| ----- | ----------- |
| Fitur | Deployment |
| Metode penerapan | Server Node.js, Docker, ekspor statis, dan adaptor |
| Server Node.js | Mendukung seluruh fitur Next.js |
| Persyaratan skrip | `build` dan `start` pada `package.json` |
| Perintah pembangunan | `npm run build` |
| Perintah menjalankan server | `npm run start` |
| Kontainer | Docker |
| Pengelola kontainer | Kubernetes |
| Konfigurasi Docker | `output: "standalone"` |
| Ekspor statis | Menghasilkan file HTML, CSS, dan JavaScript |
| Konfigurasi ekspor statis | `output: "export"` |
| Contoh hosting statis | AWS S3, Nginx, dan Apache |
| Adaptor | Menggunakan Deployment Adapter API |
| Adaptor terverifikasi | Menjalani pengujian kompatibilitas Next.js |

## Compatibility

| Metode Penerapan | Dukungan Fitur |
| ---------------- | -------------- |
| Server Node.js | Mendukung seluruh fitur Next.js. |
| Docker | Mendukung seluruh fitur Next.js. |
| Ekspor statis | Terbatas pada fitur yang tidak membutuhkan server. |
| Adaptor | Bergantung pada kemampuan dan dukungan platform. |

Adaptor terverifikasi telah menjalani pengujian kompatibilitas Next.js. Sementara itu, integrasi mandiri dari platform lain belum tentu melalui proses verifikasi tersebut sehingga dukungan fiturnya dapat berbeda.

## Reference

Vercel. (2026, August 6). *Deploying*. Next.js. https://nextjs.org/docs/app/getting-started/deploying
