---
date: 2026-12-28T09:00:00+07:00
title: "Upgrading"
group: "Next.js"
sorts: 2
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Cara memperbarui Next.js ke versi terbaru"
---

## General
Upgrading adalah memperbarui versi Next.js pada proyek agar mendapat fitur baru, perbaikan bug, dan tambalan keamanan. Sejak versi 16.1 tersedia perintah `next upgrade`. Untuk versi lebih lama dipakai *codemod*, yaitu alat yang mengubah kode secara otomatis.

## Attribute
- `next upgrade`: upgrade ke versi terbaru.
- `@next/codemod`: menyesuaikan kode lama dengan aturan baru.
- `next@canary`: versi uji coba, belum stabil.
- Perubahan penting di versi 16: Turbopack jadi default, `middleware` berganti nama menjadi `proxy`, dan API seperti `cookies()` serta `params` wajib memakai `await`.

## Example

###  code snipet 1

Upgrade di Next.js 16.1 ke atas:

```bash
npx next upgrade
```

###  code snipet 2

Upgrade dari versi lama dengan codemod:

```bash
npx @next/codemod@canary upgrade latest
```

###  code snipet 3

Upgrade manual:

```bash
npm install next@latest react@latest react-dom@latest eslint-config-next@latest
```

###  code snipet 4

Perubahan `params` menjadi asynchronous:

```jsx
// app/produk/[id]/page.js
export default async function Page({ params }) {
  const { id } = await params
  return <h1>Produk {id}</h1>
}
```

###  code snipet 5

Perubahan `middleware.js` menjadi `proxy.js`:

```js
// proxy.js
import { NextResponse } from 'next/server'

export function proxy(request) {
  return NextResponse.next()
}
```

## Security and Privacy

- Versi terbaru biasanya membawa perbaikan celah keamanan.
- Simpan kode di Git sebelum upgrade supaya bisa dikembalikan.
- Jangan memakai canary untuk aplikasi produksi.

## Technical Summary
Urutan aman: commit kode, jalankan upgrade, jalankan `npm run build`, lalu uji aplikasi.

## Spesifications

Next.js 16 membutuhkan Node.js 20.9 atau lebih baru dan TypeScript 5.1 atau lebih baru.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Node.js | 20.9+ |
| TypeScript | 5.1+ |
| Chrome / Edge / Firefox | 111+ |
| Safari | 16.4+ |

## Reference

- Vercel. (2026, October 6). *Upgrading*. Next.js. https://nextjs.org/docs/app/getting-started/upgrading
- Vercel. (n.d.). *How to upgrade to version 16*. Next.js. https://nextjs.org/docs/app/guides/upgrading/version-16
