---
date: 2026-12-28T09:00:00+07:00
title: "File-system Conventions"
group: "Next.js"
sorts: 7
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Aturan nama file dan folder di Next.js"
---

## General
Di App Router, struktur folder menentukan alamat halaman, dan nama file tertentu memiliki fungsi khusus.

## Attribute
- `page.js`: isi halaman. `layout.js`: kerangka bersama.
- `loading.js`: tampilan saat memuat. `error.js`: tampilan error.
- `not-found.js`: halaman 404. `route.js`: endpoint API.
- `[id]`: rute dinamis. `(grup)`: pengelompokan tanpa memengaruhi URL.
- `proxy.js`: kode yang jalan sebelum request selesai.

## Example

###  code snipet 1

Halaman `/tentang` (`app/tentang/page.js`):

```jsx
export default function Tentang() {
  return <h1>Tentang</h1>
}
```

###  code snipet 2

Rute dinamis (`app/blog/[slug]/page.js`):

```jsx
export default async function Post({ params }) {
  const { slug } = await params
  return <h1>{slug}</h1>
}
```

###  code snipet 3

Loading (`app/blog/loading.js`):

```jsx
export default function Loading() {
  return <p>Memuat...</p>
}
```

###  code snipet 4

Penanganan error (`app/blog/error.js`):

```jsx
'use client'

export default function Error({ reset }) {
  return <button onClick={() => reset()}>Coba lagi</button>
}
```

###  code snipet 5

API sederhana (`app/api/halo/route.js`):

```js
export async function GET() {
  return Response.json({ pesan: 'Halo' })
}
```

## Security and Privacy

- `route.js` dapat diakses publik, jadi periksa otorisasi.
- Isi folder `public` bisa diakses siapa saja.
- Jangan unggah `.env.local` ke Git.

## Technical Summary
Rute dibuat otomatis dari folder. Folder baru bisa dibuka lewat URL jika berisi `page.js` atau `route.js`.

## Spesifications

Ekstensi yang umum: `.js`, `.jsx`, `.ts`, `.tsx`.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| App Router | Folder `app` |
| Pages Router | Folder `pages`, aturannya berbeda |
| TypeScript | Didukung |
| Next.js 16 | `middleware` menjadi `proxy` |

## Reference

- Vercel. (n.d.). *File-system conventions*. Next.js. https://nextjs.org/docs/app/api-reference/file-conventions
- Vercel. (2026, August 4). *proxy.js*. Next.js. https://nextjs.org/docs/app/api-reference/file-conventions/proxy
