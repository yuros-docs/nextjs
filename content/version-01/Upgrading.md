---
date: 2026-12-24T09:00:00+07:00
title: Upgrading
group: Next.js
sorts: 7
terms: "programing"
owner: Nabila Aulia
description: Upgrading merupakan proses memperbarui Next.js ke versi terbaru atau versi Canary melalui perintah upgrade maupun instalasi paket.
---

## General

Upgrading merupakan proses memperbarui Next.js ke versi terbaru atau versi pengembangan Canary. Proses pembaruan dapat dilakukan melalui perintah upgrade, bantuan agen pengkodean, atau instalasi paket secara manual.

Pada Next.js versi 16.1.0 ke atas, pembaruan dapat dilakukan menggunakan perintah `next upgrade`. Untuk versi sebelum 16.1.0, pengguna dapat menggunakan paket `@next/codemod` sebagai alternatif.

Jika ingin melakukan pembaruan secara manual, pengguna perlu menginstal paket Next.js, React, React DOM, dan ESLint Config Next.js menggunakan package manager yang digunakan dalam proyek.

Next.js juga menyediakan versi Canary yang berisi fitur pengembangan terbaru. Sebelum beralih ke versi ini, pastikan aplikasi sudah menggunakan versi Next.js terbaru dan berjalan dengan baik.

Beberapa fitur autentikasi yang tersedia pada versi Canary meliputi `forbidden`, `unauthorized`, `forbidden.js`, `unauthorized.js`, dan `authInterrupts`. Fitur-fitur tersebut masih bersifat eksperimental dan dapat mengalami perubahan.

## Attributes

| Komponen/Properti | Fungsi |
| ----------------- | ------ |
| `upgrade` | Perintah untuk memperbarui aplikasi Next.js ke versi terbaru. |
| `@next/codemod` | Paket yang digunakan untuk proses upgrade pada Next.js versi sebelum 16.1.0. |
| `--agent=latest` | Opsi untuk meminta agen pengkodean melakukan dan memverifikasi proses upgrade. |
| `next@latest` | Paket Next.js versi terbaru. |
| `react@latest` | Paket React versi terbaru. |
| `react-dom@latest` | Paket React DOM versi terbaru. |
| `eslint-config-next@latest` | Paket konfigurasi ESLint untuk Next.js versi terbaru. |
| `next@canary` | Paket Next.js versi Canary. |
| `forbidden` | Fungsi untuk menampilkan tampilan ketika pengguna tidak memiliki izin mengakses suatu halaman. |
| `unauthorized` | Fungsi untuk menangani kondisi ketika pengguna belum terautentikasi. |
| `forbidden.js` | File konvensi untuk menyesuaikan tampilan ketika akses ditolak. |
| `unauthorized.js` | File konvensi untuk menyesuaikan tampilan ketika pengguna belum terautentikasi. |
| `authInterrupts` | Opsi konfigurasi eksperimental untuk mengaktifkan API `forbidden` dan `unauthorized`. |

## Example

### Code Snippet 1 (Upgrade menggunakan perintah Next.js)

Gunakan perintah upgrade untuk memperbarui aplikasi Next.js ke versi terbaru melalui terminal proyek.

```bash
npx next upgrade
```

### Code Snippet 2 (Upgrade menggunakan agen pengkodean)

Gunakan agen pengkodean untuk membantu proses pembaruan dan memverifikasi hasil upgrade aplikasi Next.js.

```bash
npx next@canary upgrade --agent=latest
```

### Code Snippet 3 (Upgrade manual menggunakan pnpm)

Perbarui Next.js beserta paket pendukungnya secara manual menggunakan pnpm.

```bash
pnpm i next@latest react@latest react-dom@latest eslint-config-next@latest
```

### Code Snippet 4 (Upgrade manual menggunakan npm)

Perbarui Next.js beserta paket pendukungnya secara manual menggunakan npm.

```bash
npm i next@latest react@latest react-dom@latest eslint-config-next@latest
```

### Code Snippet 5 (Upgrade manual menggunakan Yarn)

Perbarui Next.js beserta paket pendukungnya secara manual menggunakan Yarn.

```bash
yarn add next@latest react@latest react-dom@latest eslint-config-next@latest
```

### Code Snippet 6 (Upgrade manual menggunakan Bun)

Perbarui Next.js beserta paket pendukungnya secara manual menggunakan Bun.

```bash
bun add next@latest react@latest react-dom@latest eslint-config-next@latest
```

### Code Snippet 7 (Upgrade menggunakan Codemod)

Gunakan paket Codemod sebagai alternatif untuk memperbarui aplikasi pada Next.js versi sebelum 16.1.0.

```bash
npx @next/codemod@canary upgrade latest
```

## Technical Summary

Next.js menyediakan beberapa metode untuk memperbarui aplikasi ke versi terbaru maupun versi Canary. Pembaruan dapat dilakukan melalui perintah `next upgrade`, paket `@next/codemod`, bantuan agen pengkodean, atau instalasi manual menggunakan package manager.

Versi Canary menyediakan fitur pengembangan terbaru, termasuk fitur autentikasi seperti `forbidden`, `unauthorized`, `forbidden.js`, `unauthorized.js`, dan `authInterrupts` yang masih bersifat eksperimental.

## Specifications

| Aspek | Spesifikasi |
|---|---|
| Fitur | Upgrading |
| Perintah upgrade | `next upgrade` |
| Versi minimal untuk perintah upgrade | Next.js 16.1.0 |
| Alternatif versi sebelumnya | `npx @next/codemod@canary upgrade latest` |
| Upgrade dengan agen | `npx next@canary upgrade --agent=latest` |
| Paket yang diperbarui secara manual | Next.js, React, React DOM, dan ESLint Config Next.js |
| Versi terbaru | `latest` |
| Versi pengembangan | `canary` |
| Package manager | pnpm, npm, Yarn, dan Bun |
| Fitur Canary | `forbidden`, `unauthorized`, `forbidden.js`, `unauthorized.js`, dan `authInterrupts` |

## Compatibility

| Aspek | Keterangan |
|---|---|
| Perintah upgrade | Tersedia mulai Next.js versi 16.1.0. |
| Versi sebelum 16.1.0 | Menggunakan paket `@next/codemod` untuk proses upgrade. |
| Instalasi manual | Dapat dilakukan menggunakan pnpm, npm, Yarn, atau Bun. |
| Versi Canary | Sebaiknya dipasang setelah aplikasi menggunakan versi terbaru dan berjalan dengan baik. |
| Fitur autentikasi Canary | Masih bersifat eksperimental dan dapat mengalami perubahan. |

## Reference

Vercel. (2026, October 6). *Upgrading*. Next.js. https://nextjs.org/docs/app/getting-started/upgrading
