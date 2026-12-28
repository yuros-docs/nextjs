---
date: 2026-12-28T09:00:00+07:00
title: "Functions"
group: "Next.js"
sorts: 8
terms: "programing"
owner: "Hairunisa Aulia Daulay"
description: "Fungsi dan hook bawaan Next.js"
---

## General
Next.js menyediakan fungsi dan hook untuk membaca request, berpindah halaman, mengatur cache, dan menangani kondisi tertentu.

## Attribute
- `cookies()`, `headers()`: membaca data request (pakai `await`).
- `redirect()`: mengalihkan halaman. `notFound()`: menampilkan 404.
- `useRouter()`, `usePathname()`: hook navigasi di client.
- `revalidatePath()`: memperbarui cache suatu halaman.

## Example

###  code snipet 1

Membaca cookie:

```jsx
import { cookies } from 'next/headers'

export default async function Page() {
  const store = await cookies()
  return <p>Tema: {store.get('tema')?.value ?? 'terang'}</p>
}
```

###  code snipet 2

Mengalihkan jika belum login:

```jsx
import { cookies } from 'next/headers'
import { redirect } from 'next/navigation'

export default async function Dashboard() {
  const store = await cookies()
  if (!store.has('session')) redirect('/login')
  return <h1>Dashboard</h1>
}
```

###  code snipet 3

Menampilkan 404:

```jsx
import { notFound } from 'next/navigation'

export default async function Produk({ params }) {
  const { id } = await params
  if (id !== '1') notFound()
  return <h1>Produk 1</h1>
}
```

###  code snipet 4

Navigasi dengan hook:

```jsx
'use client'
import { useRouter, usePathname } from 'next/navigation'

export default function Tombol() {
  const router = useRouter()
  const path = usePathname()
  return <button onClick={() => router.push('/')}>Dari {path} ke Beranda</button>
}
```

###  code snipet 5

Memperbarui cache setelah data berubah:

```js
'use server'
import { revalidatePath } from 'next/cache'

export async function tambahPost(formData) {
  // simpan data ke database di sini
  revalidatePath('/blog')
}
```

## Security and Privacy

- Keberadaan cookie saja belum membuktikan pengguna sah; verifikasi sesinya di server.
- Gunakan cookie `httpOnly` dan `secure` untuk sesi.

## Technical Summary
Hook (`use...`) hanya untuk Client Component. `cookies()` dan `headers()` hanya untuk sisi server.

## Spesifications

Diimpor dari `next/headers`, `next/navigation`, dan `next/cache`.

## Compability

| Teknologi | Kompatibilitas |
|---|---|
| Server Component | cookies, headers, redirect, notFound |
| Client Component | useRouter, usePathname |
| Server Function | revalidatePath, redirect |
| Next.js 16 | API request wajib `await` |

## Reference

- Vercel. (n.d.). *Functions*. Next.js. https://nextjs.org/docs/app/api-reference/functions
