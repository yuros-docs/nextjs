---
date: 2026-12-28T09:00:00+07:00
title: "Authentication with Cache Components"
group: "Next.js"
sorts: 1
terms: "programming"
owner: Syaqira Putri Hardianti
description: "How to read user sessions, display an authenticated UI without slowing down the page, and cache session-derived data when Cache Components is enabled."
---

## General

Cara membaca sesi pengguna, menampilkan UI terautentikasi tanpa memperlambat halaman, dan meng-cache data turunan sesi ketika Cache Components aktif.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Framework | Next.js (App Router) |
| Fitur utama | `cacheComponents`, `use cache`, `use cache: private`, `<Suspense>` |
| Pustaka contoh | `iron-session` (pola yang sama berlaku untuk pustaka lain) |
| Prasyarat | Memahami Caching; sesi sudah dibuat saat login |

## Example

Pembacaan sesi terjadi saat request, sehingga tidak bisa masuk ke *static shell*. UI terautentikasi dialirkan (*streaming*) di balik `<Suspense>`.

### code snippet 1

**Aktifkan Cache Components**

```ts filename="next.config.ts"
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,
}

export default nextConfig
```

### code snippet 2

**Membaca pengguna saat ini**

```ts filename="lib/auth.ts"
import 'server-only'
import { redirect } from 'next/navigation'
import { getSession } from './session'
import { findUserById } from './data'

export async function getCurrentUser() {
  'use cache: private' // hasil hanya disimpan di browser

  const { userId } = await getSession()
  if (!userId) redirect('/login')

  const user = await findUserById(userId)
  if (!user) redirect('/login')

  return { id: user.id, name: user.name } // hanya kolom yang dibutuhkan
}
```

### code snippet 3

**Tampilkan pengguna tanpa memblokir halaman**

```tsx filename="app/page.tsx"
import { Suspense } from 'react'
import { getCurrentUser } from '@/lib/auth'

export default function Page() {
  return (
    <main>
      <Suspense fallback={<p>Memuat dashboard…</p>}>
        <Dashboard />
      </Suspense>
    </main>
  )
}

async function Dashboard() {
  const user = await getCurrentUser()
  return <h1>Selamat datang, {user.name}</h1>
}
```

### code snippet 4

**Cache data turunan sesi**

```ts filename="lib/data.ts"
import 'server-only'
import { cacheLife, cacheTag } from 'next/cache'
import { getCurrentUser } from './auth'

export async function getNotes() {
  const user = await getCurrentUser()
  return getNotesByUserId(user.id)
}

// Sengaja tidak di-export agar pemanggil tidak bisa meminta data pengguna lain
async function getNotesByUserId(userId: string) {
  'use cache'
  cacheTag(`notes:${userId}`)
  cacheLife('minutes')

  return db.query.notes.findMany({
    where: (notes, { eq }) => eq(notes.userId, userId),
  })
}
```

### code snippet 5

**Perbarui data lewat Server Action**

```ts filename="app/actions.ts"
'use server'
import { redirect } from 'next/navigation'
import { updateTag } from 'next/cache'
import { getSession } from '@/lib/session'
import { saveNote } from '@/lib/data'

export async function addNote(formData: FormData) {
  const { userId } = await getSession() // otorisasi ulang di server
  if (!userId) redirect('/login')

  const note = String(formData.get('note') ?? '').trim()
  if (note) {
    await saveNote(userId, note)
    updateTag(`notes:${userId}`)
  }
}
```

## Security and Privacy

- Kunci dan tag cache disimpan sebagai **teks biasa**. Jangan masukkan token, kata sandi, atau email mentah; gunakan ID yang stabil.
- Jangan percaya klien untuk otorisasi. Verifikasi sesi di setiap Server Action dan Route Handler.
- Kirim ke klien hanya data yang diperlukan; `taintUniqueValue` dapat mencegah field sensitif bocor.

## Technical Summary

- Membaca `cookies()` di luar `<Suspense>` menyebabkan error saat build.
- `use cache` biasa tidak boleh memanggil `cookies()`/`headers()`; baca di luar lalu kirim nilainya sebagai argumen, atau pakai `use cache: private`.
- Gunakan `updateTag` setelah mutasi agar data langsung segar.
- Jaga `stale` minimal 30 detik agar tetap bisa di-*prefetch*.

## Specifications

- `use cache: private`: disimpan di browser saja, profil `default` (`stale` 5 menit).
- `use cache`: disimpan di memori server (*best effort*).
- `use cache: remote`: penyimpanan bersama antar-instance.

## Compatibility

| Teknologi | Dukungan |
| --- | --- |
| Cache Components | Wajib aktif (diperkenalkan di Next.js 16) |
| App Router | Ya |
| Pustaka sesi/autentikasi | Bebas (contoh: iron-session) |

## Reference

- Vercel. (n.d.). *How to implement authentication with Cache Components*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/authentication-with-cache-components
