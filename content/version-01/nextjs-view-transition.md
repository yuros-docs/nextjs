---
date: 2026-12-28T09:00:00+07:00
title: "View Transitions"
group: "Next.js"
sorts: 4
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Animasi perpindahan antarhalaman di Next.js"
---

## General
View transitions adalah animasi halus saat tampilan berubah, misalnya ketika pindah halaman. React menyediakan komponen `<ViewTransition>` yang memakai View Transitions API milik browser. Pada Next.js terbaru (App Router, React 19.3) tidak perlu konfigurasi tambahan.

## Attribute
- `name`: menyamakan elemen di dua halaman agar bisa "berubah bentuk".
- `enter` / `exit`: class animasi saat muncul/hilang.
- `default="none"`: tidak beranimasi pada transisi lain.
- `addTransitionType`: menandai jenis transisi (misalnya maju/mundur).

## Example

###  code snipet 1

Transisi dasar:

```jsx
import { ViewTransition } from 'react'

export default function Page() {
  return (
    <ViewTransition>
      <h1>Halaman Utama</h1>
    </ViewTransition>
  )
}
```

###  code snipet 2

Elemen yang sama di halaman daftar:

```jsx
import { ViewTransition } from 'react'
import Link from 'next/link'

export default function Daftar() {
  return (
    <Link href="/foto/1">
      <ViewTransition name="foto-1">
        <img src="/foto1.jpg" alt="Foto 1" width={150} />
      </ViewTransition>
    </Link>
  )
}
```

###  code snipet 3

Elemen yang sama di halaman detail (`app/foto/1/page.js`):

```jsx
import { ViewTransition } from 'react'

export default function Detail() {
  return (
    <ViewTransition name="foto-1">
      <img src="/foto1.jpg" alt="Foto 1" width={600} />
    </ViewTransition>
  )
}
```

###  code snipet 4

Animasi setelah data selesai dimuat (`DataProfil` adalah komponen milikmu):

```jsx
import { Suspense, ViewTransition } from 'react'
import DataProfil from './data-profil'

export default function Page() {
  return (
    <Suspense fallback={<p>Memuat...</p>}>
      <ViewTransition enter="muncul" default="none">
        <DataProfil />
      </ViewTransition>
    </Suspense>
  )
}
```

###  code snipet 5

CSS animasinya (`app/globals.css`):

```css
::view-transition-new(.muncul) {
  animation: fadeIn 400ms ease;
}
@keyframes fadeIn {
  from { opacity: 0; }
}
```

## Security and Privacy

- Tidak mengakses data pribadi.
- Hormati pengguna yang mematikan animasi lewat `prefers-reduced-motion`.

## Technical Summary
Navigasi dengan `<Link>` dan `router.push()` sudah dianggap *transition*, sehingga animasi aktif otomatis. `setState` biasa tidak memicunya.

## Spesifications

`<ViewTransition>` tersedia di React 19.3.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Next.js App Router | Didukung tanpa konfigurasi (versi terbaru) |
| Chromium | 125+ |
| Safari / Firefox | Versi terbaru |
| Browser lama | Aplikasi tetap jalan tanpa animasi |

## Reference

- Vercel. (n.d.). *Designing view transitions*. Next.js. https://nextjs.org/docs/app/guides/view-transitions
