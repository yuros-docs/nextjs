---
date: 2026-12-28 12:00:00 +0700
title: Sass
group: Guides
sorts: 1
terms: next.js
owner: Muhammad Hapiz
description: Panduan mengintegrasikan dan mengonfigurasi preprocessor CSS Sass pada proyek Next.js App Router menggunakan ekstensi .scss maupun .sass.
---

## General

Dokumentasi ini membahas cara memasang dan penggunaan Sass di dalam ekosistem Next.js App Router. Materi ini bertujuan untuk pengembang aplikasi web yang sudah dikenal dengan dasar-dasar CSS dan komponen React, kemudian ingin mengelola lembar gaya berskala menengah hingga besar secara lebih terstruktur menggunakan fitur *preprocessor* tanpa perlu merakit konfigurasi *bundler* dari nol.

Topik yang dibahas berfokus pada integrasi bawaan Next.js terhadap dua varian sintaksis Sass, yaitu SCSS dan *Indented Syntax*, beserta penerapannya pada tingkat komponen melalui CSS Modules. Selain langkah instalasi paket, panduan ini juga menjabarkan pengaturan lanjutan lewat berkas `next.config` untuk menyisipkan data tambahan atau mengganti mesin kompilasi Sass, serta teknik mengekspor variabel dari berkas gaya agar dapat dibaca langsung di dalam komponen JavaScript atau TypeScript.

Terdapat tiga konsep utama yang menjadi fondasi materi ini. Pertama, pemilihan ekstensi berkas: `.scss` memakai sintaksis SCSS yang merupakan perluasan langsung dari CSS standar sehingga kurung kurawal dan titik koma tetap digunakan, sedangkan `.sass` memakai *Indented Syntax* yang mengandalkan lekukan baris tanpa kurung kurawal. Kedua, isolasi gaya tingkat komponen lewat pola penamaan `.module.scss` atau `.module.sass` agar nama kelas tidak saling bertabrakan antarhalaman. Ketiga, interoperabilitas variabel melalui blok `:export` pada CSS Module, yang menjembatani nilai warna atau ukuran dari lembar gaya ke logika antarmuka React.

Cara terbaik mempelajari materi ini adalah memulainya dari sintaksis `.scss` karena bentuknya paling dekat dengan CSS biasa, lalu menguji pemasangan paket `sass` di proyek percobaan App Router. Setelah berkas gaya sederhana berhasil dimuat, pengembang dapat berlatih memisahkan aturan tampilan ke dalam CSS Module dan mencoba mengekspor satu atau dua variabel ke halaman `app/page.js` sebelum menyentuh pengaturan `sassOptions` di berkas konfigurasi utama.

## Attribute

- **Kategori Panduan:** Styling dan Konfigurasi CSS pada Next.js App Router.
- **Paket Prasyarat:** Membutuhkan pemasangan paket `sass` (atau `sass-embedded` apabila konfigurasi `implementation` diubah) sebagai *devDependency* sebelum berkas dikompilasi.
- **Ekstensi Berkas yang Didukung:** `.scss`, `.sass`, `.module.scss`, dan `.module.sass`.
- **Berkas Konfigurasi:** `next.config.ts` atau `next.config.js` melalui properti `sassOptions`.
- **Pembaruan Terakhir Sumber:** 28 September 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Instalasi Paket Sass

```bash
pnpm add -D sass
```

### code snipet 2: Menyisipkan Variabel Global melalui `sassOptions`

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  sassOptions: {
    additionalData: `$var: red;`,
  },
}

export default nextConfig
```

### code snipet 3: Mengubah Implementasi Compiler ke `sass-embedded`

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  sassOptions: {
    implementation: 'sass-embedded',
  },
}

export default nextConfig
```

### code snipet 4: Mengekspor Variabel Sass dari CSS Module

```scss
// app/variables.module.scss
$primary-color: #64ff00;

:export {
  primaryColor: $primary-color;
}
```

### code snipet 5: Mengimpor Variabel Sass ke Halaman App Router

```js
// app/page.js
// maps to root `/` URL
import variables from './variables.module.scss'

export default function Page() {
  return <h1 style={{ color: variables.primaryColor }}>Hello, Next.js!</h1>
}
```

## Security and Privacy

Penggunaan Sass di Next.js berjalan sepenuhnya pada tahap kompilasi (*build time* atau server pengembangan) untuk mengubah kode sumber `.scss` maupun `.sass` menjadi berkas CSS statis, sehingga tidak ada kode *preprocessor* mentah atau jalur sistem berkas server yang diekspos ke peramban pengguna. Meski demikian, nilai yang ditulis di dalam blok `:export` pada berkas `.module.scss` akan dibundel ke dalam JavaScript sisi klien; oleh karena itu, jangan pernah menyimpan token rahasia, kunci API, atau data sensitif di dalam variabel Sass yang diekspor ke komponen.

## Technical Summary

Next.js menyediakan dukungan kompilasi Sass secara bawaan segera setelah paket `sass` terpasang di lingkungan proyek, tanpa memerlukan penambahan *loader* Webpack atau pengaturan *pipeline* manual. Pengembang dapat membedakan sintaksis penulisan cukup dari akhiran nama berkas (`.scss` untuk SCSS dan `.sass` untuk *Indented Syntax*), serta mengaktifkan pelingkupan lokal otomatis dengan menambahkan `.module` sebelum ekstensi. Seluruh penyesuaian perilaku kompilator dipusatkan pada objek `sassOptions` di dalam `next.config.ts` atau `next.config.js`, termasuk penyuntikan potongan kode awal lewat `additionalData` dan pergantian *engine* ke `sass-embedded` lewat `implementation`. Selain itu, mekanisme `:export` memungkinkan variabel Sass diakses sebagai objek properti di dalam berkas JavaScript maupun TypeScript.

## Specifications

| Parameter / Properti | Nilai / Perilaku Resmi | Keterangan Teknis |
| :--- | :--- | :--- |
| `sass` (paket NPM) | Wajib dipasang (`-D sass`) | Implementasi *compiler* default yang digunakan oleh Next.js. |
| Ekstensi `.scss` | Sintaksis SCSS | *Superset* dari CSS standar; direkomendasikan sebagai titik awal. |
| Ekstensi `.sass` | *Indented Syntax* ("Sass") | Menggunakan indentasi baris sebagai pengganti kurung kurawal dan titik koma. |
| Ekstensi `.module.scss` / `.module.sass` | CSS Modules | Mengisolasi gaya pada tingkat komponen dan mendukung blok `:export`. |
| `sassOptions.additionalData` | String (contoh: `` `$var: red;` ``) | Menyisipkan deklarasi atau variabel Sass secara otomatis sebelum kompilasi berkas. |
| `sassOptions.implementation` | String (contoh: `'sass-embedded'`) | Menentukan pustaka implementasi Sass yang dipakai untuk mengompilasi gaya. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 28 September 2026). |
| Arsitektur Routing | Mendukung direktori `app/` (App Router), seperti pemetaan `app/page.js` ke rute `/`. |
| Bahasa Pemrograman | Kompatibel dengan berkas konfigurasi dan komponen berbasis TypeScript (`.ts`, `.tsx`) maupun JavaScript (`.js`, `.jsx`). |
| Manajer Paket | Dapat dipasang menggunakan `pnpm`, `npm`, `yarn`, maupun `bun` (contoh resmi memakai `pnpm add -D sass`). |
| Compiler Alternatif | Mendukung pergantian mesin kompilasi ke `sass-embedded` melalui properti `sassOptions.implementation`. |

## Reference

Vercel. (2026, September 28). *Guides: Sass*. Next.js Documentation. https://nextjs.org/docs/app/guides/sass
