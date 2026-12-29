---
date: 2026-12-28 12:00:00 +0700
title: Server and Client Boundary
group: Guides
sorts: 5
terms: next.js
owner: Muhammad Hapiz
description: Panduan memahami batas modul Server Components dan Client Components di Next.js App Router, termasuk serialisasi props, rendering, dan komposisi pohon.
---

## General

Dokumentasi ini menjelaskan batas antara *Server Components* dan *Client Components* pada arsitektur *React Server Components* (RSC) di Next.js App Router. Materi ini ditujukan bagi pengembang React dan Next.js yang ingin menentukan lokasi eksekusi kode komponen, menjaga ukuran *bundle* peramban tetap ramping, serta menyusun komposisi antarmuka tanpa salah menarik garis pemisah modul.

Pembahasan mencakup pembagian *server module graph* dan *client module graph*, lingkungan *rendering* untuk kunjungan langsung maupun navigasi klien, implikasi SEO, cara data masuk ke pohon komponen, pengelolaan *state* dan interaktivitas, aturan melintasi batas lewat impor dan *props*, perbedaan *owner* serta *parent*, hingga jebakan *compound components* saat melintasi batas.

Tiga konsep inti membantu menguasai materi ini. Pertama, pemisahan kode versus *rendering*: *Server Component* tidak pernah mengirim kodenya ke peramban, sedangkan *Client Component* tetap dapat di-*render* ke HTML di server lalu dihidrasi di peramban. Kedua, dua jalur penyebrangan batas: kode menyeberang lewat impor (menarik dependensi ke *bundle* klien), sementara data menyeberang lewat *props* yang harus terserialisasi. Ketiga, komposisi *children* sebagai elemen React terserialisasi memungkinkan *Server Component* tampil di dalam *Client Component* tanpa menyeret kode server ke grafik modul klien.

Cara paling efektif mempelajarinya adalah memantau log pada terminal dan konsol peramban saat membuka komponen berdirektif `'use client'`, lalu mempraktikkan pola *wrapper* atau penyisipan `children` sebelum memindahkan logika *state* ke komponen daun (*leaf*) yang paling kecil.

## Attribute

- **Kategori Panduan:** Arsitektur Komponen dan Batas Modul pada Next.js App Router.
- **Direktif Utama:** `'use client'` (ditempatkan di baris paling atas berkas sebelum impor).
- **Mekanisme Pertukaran Data:** *RSC Payload* (referensi komponen klien dan *props* terserialisasi).
- **Peran Relasi Pohon:** *Owner* (pemilik JSX sumber) dan *parent* (wadah langsung di pohon hasil *render*).
- **Pembaruan Terakhir Sumber:** 5 Oktober 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Log Rendering Client Component di Server dan Peramban

```tsx
// app/hello.tsx
'use client'

export default function Hello() {
  console.log('Hello rendered') // on a direct visit: server, then browser
  return <p>Hello</p>
}
```

### code snipet 2: Pengambilan Data di Server Component saat Render

```tsx
// app/page.tsx
import { PostList } from '@/app/ui/post-list'
import { getPosts } from '@/lib/data'

export default async function Page() {
  const posts = await getPosts() // runs on the server, during render
  return <PostList posts="{posts}"/>
}
```

### code snipet 3: Menyisipkan Server Component ke Dalam Client Component via `children`

```tsx
// app/page.tsx
import { Cart } from '@/app/ui/cart'
import { Modal } from '@/app/ui/modal'

// Page and Cart are Server Components. Modal is a Client Component
export default function Page() {
  return (
    <Modal title={<div>Your cart</div>}>
      <Cart/>
    </Modal>
  )
}
```

### code snipet 4: Implementasi Modal Klien dengan State Lokal

```tsx
// app/ui/modal.tsx
'use client'

import { useState, type ReactNode } from 'react'

export function Modal({
  title,
  children,
}: {
  title: ReactNode
  children: ReactNode
}) {
  const [open, setOpen] = useState(true)
  if (!open) return null

  return (
    <div role="dialog">
      <header>
        {title}
        <button onClick={() => setOpen(false)}>Close</button>
      </header>
      {children}
    </div>
  )
}
```

### code snipet 5: Mengalirkan Promise dari Server Component ke Klien dengan `use`

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'
import { getStats } from '@/lib/data'
import { StatsPanel } from '@/app/ui/stats-panel'

export default function Page() {
  const statsPromise = getStats()
  return (
    <Suspense fallback={<p>Memuat statistik...</p>}>
      <StatsPanel statsPromise="{statsPromise}"/>
    </Suspense>
  )
}
```

## Security and Privacy

Karena *Server Component* dapat membaca basis data, sistem berkas, layanan internal, maupun rahasia server secara langsung, *props* yang dikirim ke *Client Component* harus disaring secara sadar agar tidak membocorkan data sensitif melalui serialisasi *RSC Payload*. Fungsi biasa atau *event handler* (seperti `onClick`) tidak dapat melintasi batas sebagai *props*, sedangkan *Server Function* berdirektif `'use server'` hanya melintas sebagai referensi. Selain itu, memodifikasi simpul DOM *Server Component* secara langsung di klien berisiko membuat DOM tidak sinkron dengan pohon React.

## Technical Summary

RSC membagi pohon komponen menjadi grafik modul server dan klien; modul yang dipakai keduanya dikompilasi terpisah sesuai lingkungan. Saat *render*, server menghasilkan *RSC Payload* yang memuat referensi komponen klien dan *props* terserialisasi. *Server Component* berjalan hanya di server (mendukung SSG, ISR, atau SSR untuk HTML awal), sedangkan *Client Component* berjalan di server (pada kunjungan langsung) sekaligus di peramban (saat hidrasi dan navigasi klien). Pola *compound component* berbasis properti statis (seperti `Menu.Item`) gagal melintasi batas antar-grafik dan memicu galat `"Element type is invalid"`; solusinya memakai ekspor bernama (*named exports*).

## Specifications

| Parameter / Aspek | Perilaku di Server | Perilaku di Peramban | Keterangan Batas |
| :--- | :--- | :--- | :--- |
| Server Component | Ya | Tidak | Kode tidak dikirim ke *bundle* klien; dapat mengakses rahasia & basis data. |
| Client Component | Ya (saat *render* HTML awal) | Ya (hidrasi & *re-render*) | Ditandai `'use client'` di puncak berkas sebelum impor. |
| Impor lintas batas | Grafik modul server | Grafik modul klien | Apa pun yang diimpor komponen klien ikut masuk *bundle* klien. |
| *Props* lintas batas | Serialisasi *RSC Payload* | Menerima hasil serialisasi | Fungsi biasa ditolak; *Server Function* melintas sebagai referensi. |
| *Promise* tertunda | Dimulai di server | Dibaca lewat `use()` + `Suspense` | Menghindari *fetch* ulang setelah *mount* bila data tidak bergantung *state* klien. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 5 Oktober 2026). |
| Arsitektur Routing | Dirancang untuk App Router dan *React Server Components* (`app/`). |
| Kompatibilitas Pustaka | Komponen pihak ketiga yang memakai *state* cukup dibungkus *wrapper* `'use client'` di titik masuk. |
| TypeScript Plugin | Mengizinkan *prop* fungsi pada komponen klien bila bernama `action` atau berakhiran `Action`. |
| Bahasa Pemrograman | Didukung pada TypeScript (`.tsx`) dan JavaScript (`.jsx`). |

## Reference

Vercel. (2026, October 5). *Guides: The Server and Client Boundary*. Next.js Documentation. https://nextjs.org/docs/app/guides/server-and-client-boundary
