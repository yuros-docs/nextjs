---
date: 2026-12-28T09:00:00+07:00
title: "CLI"
group: "Next.js"
sorts: 10
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Perintah terminal Next.js"
---

## General
CLI (Command Line Interface) adalah perintah yang diketik di terminal untuk membuat, menjalankan, dan membangun aplikasi Next.js.

## Attribute
- `next dev`: mode pengembangan.
- `next build`: membuat versi produksi. `next start`: menjalankannya.
- `next info`: info sistem. `next upgrade`: memperbarui versi.
- `next telemetry`: mengatur pengiriman data anonim.
- `-p`: memilih port.

## Example

###  code snipet 1

Membuat proyek baru:

```bash
npx create-next-app@latest aplikasi-saya
```

###  code snipet 2

Menjalankan mode pengembangan di port 4000:

```bash
npx next dev -p 4000
```

###  code snipet 3

Build lalu jalankan produksi:

```bash
npx next build
npx next start
```

###  code snipet 4

Melihat informasi sistem:

```bash
npx next info
```

###  code snipet 5

Mematikan telemetry:

```bash
npx next telemetry disable
```

## Security and Privacy

- Jangan membuka server `next dev` ke internet publik.
- Periksa hasil `next info` sebelum membagikannya.
- Telemetry bersifat anonim dan bisa dimatikan.

## Technical Summary
Turbopack dipakai secara default; opsi `--webpack` memakai Webpack. `next start` memerlukan `next build` terlebih dahulu.

## Spesifications

Format: `npx next [perintah] [opsi]`. Port default 3000.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| npm / pnpm / yarn / bun | Didukung |
| Node.js | 20.9+ |
| Windows, macOS, Linux | Didukung |
| Next.js 16 | `next lint` sudah dihapus, pakai ESLint CLI |

## Reference

- Vercel. (n.d.). *next CLI*. Next.js. https://nextjs.org/docs/app/api-reference/cli/next
