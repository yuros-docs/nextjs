---
date: 2026-12-29T09:00:00+07:00
title: "Redirecting"
group: "nextjs"
sorts: 8
terms: "programing"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai cara menangani pengalihan (redirect) pada Next.js."
---

## General

Redirect adalah pengalihan pengguna dari satu URL ke URL lain. Next.js menyediakan beberapa cara, yang dipilih berdasarkan kapan dan di mana pengalihan perlu terjadi.

## Attribute

| API | Tujuan | Di mana | Kode status |
| --- | --- | --- | --- |
| `redirect` | Mengarahkan setelah mutasi atau peristiwa | Server Component, Server Function, Route Handler | 307 (sementara) atau 303 (Server Action) |
| `permanentRedirect` | Mengarahkan secara permanen setelah URL kanonik berubah | Server Component, Server Function, Route Handler | 308 (permanen) |
| `useRouter` | Navigasi sisi klien | Event handler di Client Component | Tidak ada |
| `redirects` di `next.config.js` | Mengalihkan permintaan berdasarkan jalur | `next.config.js` | 307 atau 308 |
| `NextResponse.redirect` | Mengalihkan berdasarkan kondisi | Proxy | Apa pun |

## Example

### Code Snippet 1 – Unggahan Baru pada Forum Fotografi

Setelah anggota membuat unggahan, daftar unggahan diperbarui dan anggota diarahkan ke halaman unggahan tersebut.

```ts
'use server'

import { redirect } from 'next/navigation'
import { revalidatePath } from 'next/cache'

export async function createPost(id: string) {
  try {
    // Call database
  } catch (error) {
    // Handle errors
  }

  revalidatePath('/posts') // Update cached posts
  redirect(`/post/${id}`) // Navigate to the new post page
}
```

### Code Snippet 2 – Ganti Nama Pengguna pada Situs Portofolio Desainer

Ketika desainer mengganti nama pengguna, alamat profilnya berubah secara permanen.

```ts
'use server'

import { permanentRedirect } from 'next/navigation'
import { revalidateTag } from 'next/cache'

export async function updateUsername(username: string, formData: FormData) {
  try {
    // Call database
  } catch (error) {
    // Handle errors
  }

  revalidateTag('username', 'max') // Update all references to the username
  permanentRedirect(`/profile/${username}`) // Navigate to the new user profile
}
```

### Code Snippet 3 – Tombol Dasbor pada Aplikasi Parkir

Petugas parkir menekan tombol untuk membuka dasbor.

```tsx
'use client'

import { useRouter } from 'next/navigation'

export default function Page() {
  const router = useRouter()

  return (
    <button type="button" onClick={() => router.push('/dashboard')}>
      Dashboard
    </button>
  )
}
```

### Code Snippet 4 – Perubahan Struktur URL Situs Sekolah

Sekolah memindahkan halaman blog ke halaman berita. Tautan lama tetap berfungsi.

```ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  async redirects() {
    return [
      // Basic redirect
      {
        source: '/about',
        destination: '/',
        permanent: true,
      },
      // Wildcard path matching
      {
        source: '/blog/:slug',
        destination: '/news/:slug',
        permanent: true,
      },
    ]
  },
}

export default nextConfig
```

### Code Snippet 5 – Perlindungan Dasbor Pengelola Kos

Pengunjung yang belum masuk diarahkan ke halaman login sebelum dapat membuka dasbor.

```ts
import { NextResponse, NextRequest } from 'next/server'
import { authenticate } from 'auth-provider'

export function proxy(request: NextRequest) {
  const isAuthenticated = authenticate(request)

  // If the user is authenticated, continue as normal
  if (isAuthenticated) {
    return NextResponse.next()
  }

  // Redirect to login page if not authenticated
  return NextResponse.redirect(new URL('/login', request.url))
}

export const config = {
  matcher: '/dashboard/:path*',
}
```

## Security and Privacy

Bagian ini merupakan catatan tambahan di luar materi.

1. Jangan mengambil tujuan redirect langsung dari input pengguna tanpa validasi, karena dapat menimbulkan open redirect.
2. Pemeriksaan di Proxy tidak cukup. Verifikasi autentikasi dan otorisasi juga di Server Action atau lapisan akses data.

## Technical Summary

1. `redirect` melempar error, sehingga dipanggil di luar blok `try`.
2. `redirect` tidak dipanggil di event handler. Gunakan `useRouter`.
3. `redirects` di `next.config.js` berjalan sebelum Proxy, dan Proxy berjalan sebelum rendering.
4. Untuk lebih dari 1.000 pengalihan, gunakan Proxy dengan redirect map di basis data atau file JSON.
5. Bloom filter dapat memeriksa keberadaan pengalihan secara efisien, lalu Route Handler memastikan datanya.

## Spesifications

| Komponen | Fungsi |
| --- | --- |
| `next/navigation` | `redirect`, `permanentRedirect`, `useRouter` |
| `next/server` | `NextRequest`, `NextResponse` |
| `next.config.js` | Daftar pengalihan yang sudah diketahui |
| Proxy | Pengalihan berdasarkan kondisi atau dalam skala besar |

## Compability

| Konteks | Keterangan |
| --- | --- |
| Server Action dengan JavaScript | Navigasi sisi klien |
| Server Action tanpa JavaScript | Kode 303 |
| Vercel | Batas 1.024 pengalihan pada `redirects` |
| URL eksternal | Didukung oleh `redirect` dan `permanentRedirect` |

## Reference

Vercel. (n.d.). *Redirecting*. Next.js Documentation. [https://nextjs.org/docs/app/guides/redirecting](https://nextjs.org/docs/app/guides/redirecting)
