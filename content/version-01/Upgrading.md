
---
date: 2026-12-24T09:00:00+07:00
title: Upgrading
group: Next.js
sorts: 7
terms: framework
owner: Nabila Aulia
description: Upgrade merupakan proses memperbarui Next.js ke versi terbaru atau versi Canary menggunakan perintah maupun instalasi paket.
---

## General

Pembaruan Next.js dapat dilakukan dengan beberapa metode, bergantung pada versi yang digunakan dan cara pembaruan yang dipilih.

Pada Next.js versi 16.1.0 ke atas, pembaruan dapat dilakukan menggunakan perintah upgrade. Untuk versi sebelumnya, tersedia alternatif menggunakan paket @next/codemod.

Selain menggunakan perintah tersebut, pengguna dapat memperbarui Next.js secara manual dengan menginstal paket versi terbaru, meliputi Next.js, React, React DOM, dan ESLint Config Next.js.

Next.js juga menyediakan versi Canary yang berisi fitur pengembangan terbaru. Sebelum menggunakannya, pastikan aplikasi sudah diperbarui ke versi terbaru dan seluruh fiturnya berjalan dengan baik.

Salah satu fitur yang tersedia pada versi Canary adalah fitur autentikasi, yang mencakup forbidden, unauthorized, forbidden.js, unauthorized.js, dan authInterrupts.

## Attribute

| Komponen/Properti           | Fungsi                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------- |
| `upgrade`                   | Perintah untuk memperbarui Next.js ke versi terbaru.                                  |
| `@next/codemod`             | Paket terpisah yang digunakan untuk proses upgrade pada Next.js sebelum versi 16.1.0. |
| `--agent=latest`            | Opsi untuk meminta agen pengkodean melakukan dan memverifikasi proses upgrade.        |
| `next@latest`               | Paket Next.js versi terbaru.                                                          |
| `react@latest`              | Paket React versi terbaru.                                                            |
| `react-dom@latest`          | Paket React DOM versi terbaru.                                                        |
| `eslint-config-next@latest` | Paket konfigurasi ESLint untuk Next.js versi terbaru.                                 |
| `next@canary`               | Paket Next.js versi Canary.                                                           |
| `forbidden`                 | Fitur autentikasi yang tersedia pada versi Canary.                                    |
| `unauthorized`              | Fitur autentikasi yang tersedia pada versi Canary.                                    |
| `forbidden.js`              | File konvensi yang tersedia pada fitur autentikasi versi Canary.                      |
| `unauthorized.js`           | File konvensi yang tersedia pada fitur autentikasi versi Canary.                      |
| `authInterrupts`            | Fitur autentikasi yang tersedia pada versi Canary.                                    |

## Example

###  code snipet 1 (Upgrade menggunakan agen pengkodean)

```bash
npx next@canary upgrade --agent=latest
```

###  code snipet 2 (Upgrade manual menggunakan pnpm)

```bash
pnpm i next@latest react@latest react-dom@latest eslint-config-next@latest
```
###  code snipet 3 (Upgrade manual menggunakan npm)

```bash
npm i next@latest react@latest react-dom@latest eslint-config-next@latest
```
###  code snipet 4 (Upgrade manual menggunakan Yarn)

```bash
yarn add next@latest react@latest react-dom@latest eslint-config-next@latest
```
###  code snipet 5 (Upgrade manual menggunakan Bun)

```bash
bun add next@latest react@latest react-dom@latest eslint-config-next@latest
```
## Security and Privacy
Pembaruan Next.js ke versi terbaru memastikan aplikasi mendapatkan perbaikan kerentanan keamanan terkini pada paket next, react, react-dom, dan eslint-config-next. Selain itu, pada versi Canary tersedia fitur autentikasi baru (forbidden, unauthorized, forbidden.js, unauthorized.js, dan authInterrupts) yang membantu melindungi rute serta membatasi akses pengguna yang tidak memiliki izin.

## Technical Summary

Next.js menyediakan mekanisme upgrade untuk memperbarui aplikasi ke versi terbaru maupun versi Canary. Proses pembaruan dapat dilakukan melalui perintah upgrade, paket @next/codemod, agen pengkodean, atau instalasi manual menggunakan package manager. Versi Canary juga menyediakan sejumlah fitur autentikasi yang dapat digunakan sebagai bagian dari pengembangan Next.js.


## Spesifications

| Aspek                                | Spesifikasi                                                                |
| ------------------------------------ | -------------------------------------------------------------------------- |
| Fitur                                | Upgrade                                                                    |
| Perintah upgrade                     | `upgrade`                                                                  |
| Versi minimal untuk perintah upgrade | Next.js 16.1.0                                                             |
| Alternatif versi sebelumnya          | `npx @next/codemod@canary upgrade latest`                                  |
| Upgrade dengan agen                  | `npx next@canary upgrade --agent=latest`                                   |
| Paket yang diperbarui secara manual  | Next.js, React, React DOM, dan ESLint Config Next.js                       |
| Versi terbaru                        | `latest`                                                                   |
| Versi pengembangan                   | `canary`                                                                   |
| Package manager                      | pnpm, npm, Yarn, dan Bun                                                   |
| Fitur Canary                         | forbidden, unauthorized, forbidden.js, unauthorized.js, dan authInterrupts |

## Compability

| Aspek | Keterangan |
|---|---|
| **Ketersediaan Perintah Upgrade** | Perintah `upgrade` tersedia mulai **Next.js versi 16.1.0**. |
| **Versi Sebelumnya** | Pembaruan dilakukan menggunakan paket **`@next/codemod`**. |
| **Dukungan Package Manager** | Proses upgrade dapat dilakukan menggunakan **pnpm**, **npm**, **Yarn**, atau **Bun**. |
| **Penggunaan Versi Canary** | Next.js perlu diperbarui ke **versi terbaru** terlebih dahulu dan dipastikan seluruh fiturnya berjalan dengan baik. |

## Reference

Vercel. (2025). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
