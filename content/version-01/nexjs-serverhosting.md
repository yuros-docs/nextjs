---
date: 2026-12-28 12:00:00 +0700
title: Server Actions
group: Guides
sorts: 4
terms: next.js
owner: Muhammad Hapiz
description: Panduan penggunaan Server Actions di Next.js App Router untuk mutasi data, pengiriman data dan UI dalam satu respons, serta pengamanan titik masuk server.
---

## General

Dokumentasi ini menguraikan cara kerja *Server Actions* di dalam Next.js App Router sebagai implementasi *React Server Function* yang dipicu melalui mekanisme aksi React, seperti `<form action>`, `<button formAction>`, atau transisi di sisi klien. Materi ini ditujukan bagi pengembang aplikasi web yang ingin menulis mutasi data secara langsung ke server tanpa perlu merancang *endpoint* API terpisah hanya untuk mengubah basis data.

Pembahasan berfokus pada aspek spesifik Next.js: antrean pengiriman berurutan dari klien, penyatuan nilai kembali dan hasil *re-render* UI dalam satu respons *Flight stream*, pemilihan strategi pembaruan *cache* (`updateTag`, `revalidateTag`, `revalidatePath`, `refresh`, dan `redirect`), batas keamanan *framework* maupun aplikasi, konfigurasi `experimental.serverActions`, serta risiko rotasi ID saat *deployment*.

Tiga konsep utama menentukan pola penggunaan materi ini. Pertama, *sequential dispatch* di sisi klien: panggilan *Server Action* dari satu klien dieksekusi satu per satu agar pohon server yang di-*render* ulang tetap selaras dengan hasil mutasi. Kedua, respons tunggal berisi data dan UI: ketika aksi memicu invalidasi langsung, perubahan kuki, atau *redirect*, klien menerima nilai balik sekaligus *RSC Payload* baru tanpa permintaan lanjutan. Ketiga, perlakuan terhadap setiap aksi sebagai pintu masuk tak tepercaya karena pada akhirnya ia tetap berupa permintaan `POST` yang dapat dipanggil di luar antarmuka.

Cara paling praktis untuk mempelajarinya adalah membuat satu fungsi berdirektif `'use server'` yang melakukan mutasi sederhana, lalu membandingkan efek `revalidatePath` dengan `revalidateTag` berprofil *stale-while-revalidate*. Setelah itu, latih pemeriksaan sesi dan kepemilikan data di dalam aksi sebelum menguji konfigurasi batas ukuran *body* maupun *allowed origins*.

## Attribute

- **Kategori Panduan:** Mutasi Data, Keamanan, dan Sinkronisasi UI pada Next.js App Router.
- **Direktif Utama:** `'use server'` (stabil dan aktif secara bawaan sejak Next.js 14).
- **API Pembaruan Cache / Navigasi:** `updateTag`, `revalidateTag`, `revalidatePath`, `refresh`, dan `redirect`.
- **Konfigurasi Framework:** `experimental.serverActions` (`allowedOrigins`, `bodySizeLimit`).
- **Pembaruan Terakhir Sumber:** 11 November 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Membuat Post dan Merevalidasi Rute dalam Satu Roundtrip

```ts
// app/posts/actions.ts
'use server'

import { revalidatePath } from 'next/cache'
import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

export async function createPost(formData: FormData) {
  const session = await auth()
  if (!session?.user) throw new Error('Unauthorized')

  await db.post.create({
    data: {
      title: String(formData.get('title')),
      authorId: session.user.id,
    },
  })

  revalidatePath('/posts')
}
```

### code snipet 2: Pemeriksaan Otorisasi Sebelum Menghapus Data

```ts
// app/posts/actions.ts
'use server'

import { auth } from '@/lib/auth'

export async function deletePost(postId: string) {
  const session = await auth()
  if (!session?.user) throw new Error('Unauthorized')
  if (!(await canDelete(session.user, postId))) throw new Error('Forbidden')

  await db.post.delete({ where: { id: postId } })
}
```

### code snipet 3: Perbandingan Pola Tidak Aman vs Aman pada Mutasi Item

```ts
// app/items/actions.ts
'use server'

import { auth } from '@/lib/auth'
import { db } from '@/lib/db'

// Unsafe: no auth, no ownership check. The whole item, including its id, comes
// from the client, so anyone who can POST here can mark any item complete.
export async function completeItemUnsafe(item: Item) {
  await db.item.update({
    where: { id: item.id },
    data: { completed: true },
  })
}

// Safe: take only the change, derive identity from the session, look up by ownership.
export async function completeItem(itemId: string) {
  const session = await auth()
  if (!session?.user) return

  const item = await db.item.findFirst({
    where: { id: itemId, ownerId: session.user.id },
  })
  if (!item) return

  await db.item.update({
    where: { id: item.id },
    data: { completed: true },
  })
}
```

### code snipet 4: Konfigurasi `allowedOrigins` dan `bodySizeLimit`

```js
// next.config.js
/** @type {import('next').NextConfig} */
module.exports = {
  experimental: {
    serverActions: {
      allowedOrigins: ['my-proxy.com', '*.my-proxy.com'],
      bodySizeLimit: '2mb',
    },
  },
}
```

### code snipet 5: Menjalankan Aksi via Form dan Memicu Transisi Klien

```tsx
// app/posts/new-post-form.tsx
'use client'

import { useTransition } from 'react'
import { createPost } from './actions'

export function NewPostForm() {
  const [isPending, startTransition] = useTransition()

  return (
    <form
      action={(formData) => {
        startTransition(async () => {
          await createPost(formData)
        })
      }}
    >
      <input name="title" required />
      <button type="submit" disabled={isPending}>
        Simpan
      </button>
    </form>
  )
}
```

## Security and Privacy

Di waktu *build*, kompiler mengganti implementasi *Server Action* pada *bundle* klien menjadi referensi terenkripsi dan *dispatcher* `POST`, sementara fungsi yang tidak terpakai dihapus (*dead code elimination*). Next.js memeriksa kecocokan `Origin` terhadap `Host` atau `X-Forwarded-Host` (CSRF), membatasi ukuran *body* standar 1 MB, serta mengenkripsi variabel *closure* (yang perlu diselaraskan lewat `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` pada *multi-instance*). Perlindungan bawaan ini bukan pengganti autentikasi, otorisasi kepemilikan baris, validasi input, maupun pembatasan bentuk nilai kembalian agar *record* mentah basis data tidak bocor.

## Technical Summary

*Server Action* dieksekusi sebagai permintaan `POST` ke rute pemanggil dan diproses secara paralel di sisi server tanpa antrean global, namun *dispatcher* klien mengirimkannya secara berurutan per klien—sehingga `Promise.all` di sisi klien tidak memparalelkan aksi. Panggilan `updateTag`, `revalidatePath`, `revalidateTag` dengan kedaluwarsa `0`, `refresh`, mutasi `cookies()`, atau `redirect` menyertakan *RSC Payload* baru dalam respons yang sama; sebaliknya `revalidateTag` berprofil *stale-while-revalidate* menjadwalkan pembaruan latar belakang tanpa *re-render* langsung. Karena ID aksi dapat berubah saat *deployment* baru (termasuk rotasi berkala maksimal tiap 14 hari), aplikasi perlu menyiapkan penanganan kegagalan `"Failed to find Server Action"`.

## Specifications

| Parameter / Properti | Nilai / Perilaku Resmi | Keterangan Teknis |
| :--- | :--- | :--- |
| `'use server'` | Direktif fungsi/modul | Menandai *Server Function* agar implementasinya tetap di server dan dipanggil via `POST`. |
| `bodySizeLimit` | Standar `1MB` (dapat diubah) | Membatasi ukuran *payload* permintaan *Server Action* di `experimental.serverActions`. |
| `allowedOrigins` | Daftar domain / *wildcard* | Mengizinkan asal permintaan valid saat berada di balik *proxy* atau CDN. |
| `updateTag` | Kedaluwarsa langsung | Khusus *Server Actions*; memaksa pembacaan segar termasuk *re-render* pada respons yang sama. |
| `revalidatePath` / `refresh` | Invalidasi jalur / refetch RSC | Menyertakan *RSC Payload* terbaru di respons aksi tanpa melempar eksepsi seperti `redirect`. |
| `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` | Kunci stabil lintas instans | Mencegah kegagalan dekripsi *closure* dan ID aksi pada *deployment* multi-server. |
## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 11 November 2026). |
| Status Fitur | *Server Actions* stabil sejak Next.js 14; opsi `experimental.serverActions` masih berstatus eksperimental. |
| Model Eksekusi | Kompatibel dengan App Router dan *React Server Functions* (`<form action>`, `startTransition`). |
| Multi-Instance / Self-Hosting | Memerlukan `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` konsisten serta *rolling deployment* untuk meredam *version skew*. |
| Bahasa Pemrograman | Didukung pada TypeScript (`.ts`/`.tsx`) dan JavaScript (`.js`/`.jsx`). |

## Reference

Vercel. (2026, November 11). *Guides: Server Actions and Mutations*. Next.js Documentation. https://nextjs.org/docs/app/guides/server-actions
