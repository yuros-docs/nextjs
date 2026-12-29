---
date: 2026-12-28 12:00:00 +0700
title: Tailwind CSS v3
group: Guides
sorts: 9
terms: next.js
owner: Muhammad Hapiz
description: Panduan memasang dan mengonfigurasi Tailwind CSS v3 pada proyek Next.js App Router beserta PostCSS, direktif global, dan kelas utilitas.
---

## General

Dokumentasi ini memandu pemasangan serta konfigurasi Tailwind CSS versi 3 di dalam aplikasi Next.js App Router. Materi ini ditujukan bagi pengembang web yang ingin menyusun antarmuka berbasis kelas utilitas (*utility-first*) tanpa menulis berkas CSS terpisah untuk setiap komponen, khususnya pada proyek lama atau sistem desain yang masih mempertahankan seri v3.

Pembahasan mencakup instalasi paket `tailwindcss@^3` beserta dependensi *peer*-nya, pembangkitan berkas konfigurasi `tailwind.config.js` dan `postcss.config.js`, pemetaan jalur *template* pada properti `content`, penyisipan direktif `@tailwind` pada lembar gaya global, pengimporan berkas CSS di *root layout*, serta pemakaian kelas utilitas di halaman.

Tiga konsep inti menopang materi ini. Pertama, pemindaian *template* lewat `content`: Tailwind memeriksa berkas di direktori `app`, `pages`, dan `components` agar gaya yang dihasilkan sesuai kelas yang benar-benar dipakai. Kedua, lapisan direktif `@tailwind base`, `@tailwind components`, dan `@tailwind utilities` yang menyusun urutan aturan dasar, komponen, dan utilitas di dalam berkas CSS global. Ketiga, integrasi PostCSS dan Turbopack, yang memungkinkan pemrosesan gaya berjalan mulus di alur pengembangan modern.

Cara paling praktis mempelajarinya adalah menjalankan perintah instalasi dan inisialisasi pada proyek uji, lalu memastikan `./globals.css` sudah dimuat di `app/layout.tsx` sebelum menguji kelas utilitas sederhana pada `app/page.tsx`. Jika memulai proyek baru tanpa kewajiban v3, tinjau juga panduan setup Tailwind CSS versi terbaru.

## Attribute

- **Kategori Panduan:** *Styling* dan Konfigurasi PostCSS pada Next.js App Router.
- **Paket Prasyarat:** `tailwindcss@^3`, `postcss`, dan `autoprefixer` (sebagai *devDependency*).
- **Berkas Konfigurasi:** `tailwind.config.js` dan `postcss.config.js` (dibuat lewat `npx tailwindcss init -p`).
- **Direktif CSS Global:** `@tailwind base;`, `@tailwind components;`, dan `@tailwind utilities;`.
- **Pembaruan Terakhir Sumber:** 6 Agustus 2025 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Instalasi Tailwind CSS v3 dan Inisialisasi Konfigurasi

```bash
pnpm add -D tailwindcss@^3 postcss autoprefixer
npx tailwindcss init -p
```

### code snipet 2: Konfigurasi Jalur Template di `tailwind.config.js`

```js
// tailwind.config.js
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    './app/**/*.{js,ts,jsx,tsx,mdx}',
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

### code snipet 3: Menambahkan Direktif Tailwind ke `app/globals.css`

```css
/* app/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

### code snipet 4: Mengimpor CSS Global di Root Layout

```tsx
// app/layout.tsx
import './globals.css'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  )
}
```

### code snipet 5: Menggunakan Kelas Utilitas di Halaman App Router

```tsx
// app/page.tsx
export default function Page() {
  return <h1 className="text-3xl font-bold underline">Hello, Next.js!</h1>
}
```

## Security and Privacy

Konfigurasi Tailwind CSS v3 diproses saat kompilasi aset dan tidak memuat data rahasia server ke peramban. Meski begitu, pastikan pola *glob* pada properti `content` tidak mengarah ke direktori yang tidak relevan agar proses *build* tetap terukur, serta hindari penyisipan nama kelas dinamis yang berasal dari input pengguna tak terpercaya ke dalam atribut DOM.

## Technical Summary

Next.js mengintegrasikan Tailwind CSS v3 melalui *pipeline* PostCSS (`postcss.config.js` dengan `autoprefixer`) dan memindai berkas sumber sesuai array `content` di `tailwind.config.js`. Pengembang menyatukan lapisan `@tailwind base`, `@tailwind components`, dan `@tailwind utilities` pada berkas CSS global lalu mengimpornya di `app/layout.tsx` agar seluruh rute mewarisinya. Sejak Next.js 13.1, dukungan Tailwind CSS dan PostCSS juga tersedia bersama Turbopack.

## Specifications

| Parameter / Berkas | Nilai / Konfigurasi Resmi | Fungsi Teknis |
| :--- | :--- | :--- |
| `tailwindcss@^3` | Paket *devDependency* | Menyediakan mesin utilitas CSS versi 3. |
| `postcss` & `autoprefixer` | Paket *devDependency* | Memproses transformasi CSS dan prefiks peramban. |
| `npx tailwindcss init -p` | Perintah CLI | Menghasilkan `tailwind.config.js` dan `postcss.config.js`. |
| `content` | Array *glob* (`app`, `pages`, `components`) | Menentukan berkas sumber yang dipindai untuk kelas utilitas. |
| `app/globals.css` | Direktif `@tailwind` | Memuat lapisan `base`, `components`, dan `utilities`. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 6 Agustus 2025). |
| Versi Tailwind CSS | Khusus seri v3 (`tailwindcss@^3`); dokumentasi menyarankan merujuk ke panduan setup terbaru untuk Tailwind 4. |
| Bundler / Dev Server | Didukung bersama PostCSS dan Turbopack (sejak Next.js 13.1). |
| Arsitektur Routing | Kompatibel dengan App Router (`app/layout.tsx`, `app/page.tsx`) maupun direktori `pages` dan `components`. |
| Bahasa Pemrograman | Mendukung berkas `.js`, `.ts`, `.jsx`, `.tsx`, dan `.mdx`. |

## Reference

Vercel. (2025, August 6). *Guides: How to install Tailwind CSS v3 in your Next.js application*. Next.js Documentation. https://nextjs.org/docs/app/guides/tailwind-v3-css
