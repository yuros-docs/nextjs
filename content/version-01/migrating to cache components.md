---
 
date: 2026-12-28
title: "Migrating to Cache Components"
group: "Paket 6"
sorts: 3
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan adopsi Cache Components di Next.js 16: mengganti route segment config lama, validasi instant navigation, serta implementasi direktif 'use cache', cacheLife, dan Suspense."
 
---
 
## General
 
Saat fitur Cache Components aktif di Next.js 16, konfigurasi segment rute lama seperti `dynamic`, `revalidate`, dan `fetchCache` digantikan oleh model deklaratif baru: direktif `'use cache'`, `cacheLife()`, `cacheTag()`, dan boundary `<Suspense>`. Proses migrasi dibantu oleh validasi instant navigation saat development, yang langsung memberi peringatan lewat error atau insight di dev overlay bila ada pemanggilan data yang menghambat render instan.
 
Adopsi bisa dijalankan lewat skill CLI `next-cache-components-adoption` (mode Incremental atau Direct) atau secara manual: aktifkan `cacheComponents: true` di `next.config.ts`, gunakan `export const instant = false` atau codemod khusus bila ingin menunda rute tertentu, rapikan IO sinkron (`new Date()`, `Math.random()`, `crypto.randomUUID()`), lalu pisahkan pembacaan data runtime ke dalam `<Suspense>`.
 
## Attribute
 
* **Target framework:** Next.js 16+ (menggantikan opsi lama `experimental.dynamicIO` dan `experimental.useCache`).
* **Flag & direktif utama:** `cacheComponents: true`, `export const instant = false`, `ensureStatic` (mulai 16.4+), `'use cache'`, `'use cache: private'`, `cacheLife()`, `cacheTag()`, `updateTag()`, dan `revalidateTag()`.
* **Catatan penting:** Opsi `instant = false` tidak menyelesaikan error IO sinkron saat prerender. Insight performa juga tidak dikirim via HTTP response, melainkan muncul di dev overlay, log server, atau MCP `get_errors`.
 
## Example
 
1. Mengaktifkan Cache Components (`next.config.ts`):
 
```ts
import type { NextConfig } from 'next'
 
const nextConfig: NextConfig = {
  cacheComponents: true,
}
 
export default nextConfig
```
 
2. Migrasi `revalidate` ke `'use cache'` dan `cacheLife` (`app/page.tsx`):
 
```tsx
import { cacheLife } from 'next/cache'
 
export default async function Page() {
  'use cache'
  cacheLife('hours')
  return <div>...</div>
}
```
 
3. Membungkus data runtime dengan `<Suspense>` (`app/page.tsx`):
 
```tsx
import { cookies } from 'next/headers'
import { Suspense } from 'react'
 
export default function Page() {
  return (
	<Suspense fallback={<p>Loading...</p>}>
  	<Dashboard />
	</Suspense>
  )
}
 
async function Dashboard() {
  const theme = (await cookies()).get('theme')?.value
  return <div>{theme}</div>
}
```
 
4. Revalidasi langsung di Server Action (`app/actions.ts`):
 
```ts
'use server'
 
import { updateTag } from 'next/cache'
 
export async function createPost(formData: FormData) {
  updateTag('posts')
}
```
 
## Security and Privacy
 
Pastikan data privat atau data sensitif berbasis sesi tidak ikut tersimpan di shared cache (gunakan `'use cache: private'` bila memang perlu). Tetap jalankan verifikasi otorisasi di data layer atau Server Action, karena sekadar melakukan redirect di layout tidak cukup menjamin keamanan data.
 
## Technical Summary
 
Model Cache Components menggeser pola caching dari yang tadinya implisit per rute menjadi opt-in eksplisit lewat `'use cache'`. Dengan memisahkan shell statis dari data dinamis via boundary `<Suspense>`, UI aplikasi dapat dimuat instan sementara state tetap terjaga melalui `<Activity>` saat navigasi.
 
## Specifications
 
* File utama: `next.config.ts`, `app/layout.tsx`, `app/page.tsx`, `app/actions.ts`, dan `app/api/**/route.ts`.
* API & direktif: `cacheComponents`, `instant`, `ensureStatic`, `'use cache'`, `'use cache: private'`, `cacheLife`, `cacheTag`, `updateTag`, `revalidateTag`, dan `connection`.
* CLI / Codemod: `npx skills add vercel/next.js --skill next-cache-components-adoption` dan `npx @next/codemod@canary cache-components-instant-false ./app`.
 
## Compatibility
 
| Fitur / Config lama | Status di Cache Components | Catatan migrasi |
| --- | --- | --- |
| `dynamic`, `revalidate`, `fetchCache` | Digantikan sepenuhnya | Hapus export lama; gunakan `'use cache'`, `cacheLife()`, dan `<Suspense>` |
| `dynamicParams` & `runtime = 'edge'` | Tidak lagi didukung | Hapus export terkait; fungsi `generateStaticParams` wajib me-return minimal 1 param |
| `experimental_ppr` | Dihapus | Sudah terintegrasi di `cacheComponents: true`; pemakaian `unstable_cache` tetap berjalan |
 
## Reference
 
Vercel. (2026, December 3). Migrating to Cache Components. Next.js Documentation. https://nextjs.org/docs/app/guides/migrating-to-cache-components
 
---
