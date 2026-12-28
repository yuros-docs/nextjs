---
 
date: 2026-12-28
title: "Optimizing prefetching"
group: "Paket 6"
sorts: 8
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan optimasi prefetching di Next.js memakai Cache Components dan Partial Prefetching, mencakup prefetch={true}, data session, prefetch(), navigation(), dan testing instant()."
 
---
 
## General
 
Ketika fitur Cache Components dan Partial Prefetching aktif, pemuatan rute di App Router dibagi jadi beberapa tahap: komponen `<Link>` biasa akan menyiapkan App Shell (termasuk UI sesi bila membaca `cookies()` atau `headers()`), sedangkan `<Link prefetch={true}>` atau `router.prefetch(href, { kind: 'full' })` mengambil data parameter URL (`searchParams`/`params`) yang bisa di-cache, lalu sisanya dirender saat navigasi terjadi.
 
Gunakan `prefetch={true}` secara bijak, karena setiap link yang muncul di layar berpotensi memicu request ke server. Untuk data sesi pengguna, pisahkan pembacaan cookie di luar scope `'use cache'` atau manfaatkan `'use cache: private'`. Sementara itu, helper `prefetch()` dan `navigation()` berguna untuk menunda task berat ke tahap navigasi, dan helper `instant()` di Playwright mempermudah kita menguji apakah UI instan sudah tampil sebelum navigasi tuntas.
 
## Attribute
 
* **Fitur utama:** Cache Components (`cacheComponents: true`) serta Partial Prefetching (`partialPrefetching: true` atau opsi `prefetch = 'partial'`).
* **Skill pendukung:** `next-partial-prefetching-optimizer` (`npx skills add vercel/next.js --skill next-partial-prefetching-optimizer`).
* **Catatan penting:** Saat cache masih kosong (cold cache), server tetap melakukan komputasi di kunjungan pertama. Set nilai `stale` minimal 5 menit pada `'use cache'` agar router di client bisa menggunakan kembali hasil prefetch.
 
## Example
 
1. Mengaktifkan Cache Components dan Partial Prefetching (`next.config.ts`):
 
```ts
import type { NextConfig } from 'next'
 
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
}
 
export default nextConfig
```
 
2. Link dengan `prefetch={true}` (`app/page.tsx`):
 
```tsx
import Link from 'next/link'
 
export default function Home() {
  return (
	<nav>
  	<Link href="/search?q=react" prefetch={true}>
    	React
  	</Link>
  	<Link href="/search?q=next" prefetch={true}>
    	Next.js
  	</Link>
	</nav>
  )
}
```
 
3. `'use cache: private'` untuk data sesi (`app/dashboard/user-nav.tsx`):
 
```tsx
import { cookies } from 'next/headers'
 
async function UserNav() {
  const user = await getUser()
  return <nav>{user.name}</nav>
}
 
async function getUser() {
  'use cache: private'
  const session = (await cookies()).get('session')?.value
  return db.users.findBySession(session)
}
```
 
4. Menunda kerja hingga navigasi (`app/inbox/[threadId]/thread.tsx`):
 
```tsx
import { navigation } from 'next/cache'
import { getLatestMessage } from '@/lib/mail'
 
async function LatestMessage({ threadId }: { threadId: string }) {
  await navigation()
  const message = await getLatestMessage(threadId)
  return <p>{message.body}</p>
}
```
 
## Security and Privacy
 
Data hasil `'use cache: private'` hanya tersimpan khusus untuk sesi browser pengguna tersebut dan tidak akan bocor ke shared cache. Tetap pertahankan validasi hak akses di data layer maupun Server Action.
 
## Technical Summary
 
Teknik optimasi prefetching memilah proses loading halaman menjadi pemuatan App Shell, prefetch data URL (`prefetch={true}`), dan render penuh saat navigasi, didukung fungsi `prefetch()` dan `navigation()` untuk mengendalikan beban server secara efisien.
 
## Specifications
 
* File konfigurasi & kode: `next.config.ts`, `app/page.tsx`, `app/dashboard/user-nav.tsx`, `app/inbox/[threadId]/thread.tsx`, serta `e2e/product-navigation.test.ts`.
* API & opsi: `cacheComponents`, `partialPrefetching`, `prefetch`, `router.prefetch`, `'use cache: private'`, `prefetch()`, `navigation()`, dan `instant()`.
* Testing framework: `@next/playwright` (`instant()`).
 
## Compatibility
 
| Komponen / Pola | Cakupan / Perilaku | Catatan |
| --- | --- | --- |
| `<Link>` default | Memuat App Shell | Beban request terbatas pada jumlah rute yang ada |
| `<Link prefetch={true}>` | App Shell + data URL ter-cache | Beban request mengikuti jumlah link di viewport; gunakan hover prefetch bila daftar item sangat panjang |
| `prefetch()` & `navigation()` | Runtime rendering | Tidak mengubah rute yang sepenuhnya statis; hindari pemanggilan di luar boundary `<Suspense>` |
 
## Reference
 
Vercel. (2026, December 1). Optimizing prefetching. Next.js Documentation. https://nextjs.org/docs/app/guides/optimizing-prefetching
 
---
