---
date: 2026-12-28 15:00:00 +0700
title: Incremental Static Regeneration (ISR)
group: next.js
sorts: 1
terms: programing
owner: Artanti Widiastuti
description: Memperbarui halaman statis tanpa build ulang seluruh situs
---

# ISR (Incremental Static Regeneration)
### General
ISR dapat membuat halaman statis diperbarui tanpa perlu membangun ulang seluruh situs. Pengunjung menerima halaman langsung dari cache, sementara versi baru dibuat di latar belakang.Prosesnya sebagai berikut: 
selama tahap pembangunan (build phase), halaman-halaman dibuat terlebih dahulu (pre-generated) dan disimpan di cache. Setelah interval revalidasi berlalu, pengunjung berikutnya tetap menerima versi yang ada di cache (versi lama), sementara versi baru dibuat di latar belakang. Pengunjung selanjutnya kemudian akan melihat konten yang telah diperbarui.Selain pembaruan berbasis waktu, cache dapat divalidasi ulang secara manual—baik untuk jalur halaman tertentu (`revalidatePath`) maupun melalui tag data (`revalidateTag`). Jika proses pembuatan ulang (regeneration) gagal, versi terakhir yang berhasil dibuat akan tetap digunakan.


### Atribute 
**revalidate**: selang waktu (detik) sebelum halaman boleh dibuat ulang

**generateStaticParams**: daftar halaman yang dibuat saat build

**revalidatePath**: membatalkan cache berdasarkan alamat

**revalidateTag**: membatalkan cache berdasarkan label data

### Example
**Code snipet 1**

Halaman dinamis dengan ISR (app/blog/[id]/page.tsx)
```tsx
export const revalidate = 60
export async function generateStaticParams() {
  const posts = await getPosts()
  return posts.map((post) => ({ id: String(post.id)}))
}

```

**Code snipet 2**

pembaruan berkala (app/blog/page.tsx)

```tsx

import { getPosts } from '@/lib/posts'
import { refreshPath, refreshTag } from '../actions'

export const revalidate = 3600

export default async function Page() {
  const posts = await getPosts()
  return (
    <main>
      <h1>Blog Posts</h1>
      <p>Dibuat pada: {new Date().toLocaleTimeString('id-ID')}</p>
      <form action={refreshPath}><button>Tes revalidatePath</button></form>
      <form action={refreshTag}><button>Tes revalidateTag</button></form>
      <ul>
        {posts.map((post) => <li key={post.id}>{post.title}</li>)}
      </ul>
    </main>
  )
}
```

**Code snipet 3**

Revalidate berdasarkan alamat (app/actions.ts)

```tsx
'use server'
import { revalidatePath } from 'next/cache'

export async function refreshPath() {
  revalidatePath('/blog')
}
```
**Code snipet 4**

Revalidate berdasarkan tag (app/actions.ts dan lib/posts.ts)

```tsx
export type Post = { id: number | string; title: string; content?: string }

const contoh: Post[] = [
  { id: 1, title: 'Post contoh 1', content: 'Dipakai kalau API tidak bisa diakses.' },
  { id: 2, title: 'Post contoh 2', content: 'Data cadangan.' },
]

export async function getPosts(): Promise<Post[]> {
  try {
    const res = await fetch('https://api.vercel.app/blog', { next: { tags: ['posts'] } })
    if (!res.ok) return contoh
    return await res.json()
  } catch {
    return contoh
  }
}

// app/actions.ts
import { revalidateTag } from 'next/cache'

export async function refreshTag() {
  revalidateTag('posts','max')
}
```

**Code snipet 5**

Log fetch untuk memeriksa cache (next.config.ts)

```tsx
logging: { fetches: { fullUrl: true } },

```

### Security and Privacy
halaman yang di-cache dapat dilihat oleh siapa saja, halaman tersebut tidak boleh memuat informasi pribadi apa pun. Dalam penerapan di dunia nyata, proses validasi ulang juga harus dibatasi hanya untuk pengguna yang berwenang.

### Technical Summary


Selama halaman baru belum siap,yang ditampilkan tetap versi lama.Jika pembaruan gagal,hasil terakhir yang berhasil masih dipakai

### Spesifications
Next.js 16.5.3 (versi yang dipakai)

App Router

Node.js 20.9 atau lebih baru

Runtime Node.js; cacheComponents tidak aktif

### Compability

| Lingkungan | Dukungan |
| --- | --- |
| Server Node.js | Ya |
| Docker | Ya |
| Static export | Tidak |



### Reference
- Vercel. (2026, October 14). *How to implement Incremental Static Regeneration (ISR)*. Next.js. https://nextjs.org/docs/app/guides/incremental-static-regeneration


