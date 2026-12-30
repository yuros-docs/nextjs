---
 
date: 2026-12-28
title: "Migrating"
group: "Paket 6"
sorts: 2
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Panduan transisi migrasi di Next.js: mulai dari Pages Router ke App Router, CRA, Vite, hingga migrasi webpack ke Turbopack."
 
---
 
## General
 
Bagian ini merangkum empat opsi alur migrasi utama di Next.js agar proses transisi codebase bisa dieksekusi secara bertahap dan minim risiko:
 
* **Pages Router ke App Router:** Pindahkan halaman bertahap ke folder `app/`, manfaatkan Server Components, nested layout, `next/navigation`, lalu gantikan fungsi lama seperti `getServerSideProps`, `getStaticProps`, dan `getStaticPaths`.
* **Create React App (CRA) ke Next.js:** Jalankan dulu sebagai SPA murni (`output: 'export'`) memakai catch-all route `[[...slug]]` dan `<ClientOnly />`, baru kemudian adopsi fitur-fitur server sesuai kebutuhan.
* **Vite ke Next.js:** Langkahnya mirip dengan CRA: sesuaikan `tsconfig.json`, integrasikan `index.html` ke dalam `app/layout.tsx`, ganti prefix `VITE_` menjadi `NEXT_PUBLIC_`, lalu kelola asset loading di `next.config.mjs`.
* **webpack ke Turbopack:** Khusus Next.js 16+, petakan alias dan loader ke `turbopack.resolveAlias` serta `turbopack.rules`, alihkan `DefinePlugin` ke `compiler.define`, lalu uji kestabilan runtime sebelum membersihkan config lama.
 
## Attribute
 
* **Target framework:** Next.js (App Router dan Pages Router; beberapa konfigurasi Turbopack memerlukan versi 16.x).
* **Pendekatan:** Migrasi bertahap (incremental), kecuali saat beralih bundler yang butuh pengujian menyeluruh.
* **Catatan penting:** Direktori `pages/` dan `app/` bisa jalan berdampingan, tetapi navigasi antar kedua router akan memicu hard navigation. Selain itu, hook `useRouter` dari `next/navigation` hanya bisa dipakai di Client Component.
 
## Example
 
1. Root Layout & Metadata (`app/layout.tsx`):
 
```tsx
import type { Metadata } from 'next'
 
export const metadata: Metadata = {
  title: 'Home',
  description: 'Welcome to Next.js',
}
 
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
	<html lang="en">
  	<body>{children}</body>
	</html>
  )
}
```
 
2. Data fetching & dynamic params (`app/posts/[id]/page.js`):
 
```js
export async function generateStaticParams() {
  return [{ id: '1' }, { id: '2' }]
}
 
export default async function Post({ params }) {
  const { id } = await params
  const res = await fetch(`https://.../posts/${id}`, { next: { revalidate: 60 } })
  const post = await res.json()
  return <div>{post.title}</div>
}
```
 
3. Mode SPA saat migrasi CRA/Vite (`next.config.ts`):
 
```ts
import type { NextConfig } from 'next'
 
const nextConfig: NextConfig = {
  output: 'export',
  distDir: 'build',
}
 
export default nextConfig
```
 
4. Alias, loader, dan konstanta di Turbopack (`next.config.js`):
 
```js
module.exports = {
  compiler: {
	define: {
  	__APP_VERSION__: '1.4.0',
	},
  },
  turbopack: {
	resolveAlias: {
  	'app-title': './src/format-title.js',
	},
  },
}
```
 
## Security and Privacy
 
Pastikan secret, API token, dan logika validasi otorisasi tidak bocor ke Client Component atau prefix `NEXT_PUBLIC_*`. Selain itu, cegah jangan sampai source map privat ikut terekspos di asset publik.
 
## Technical Summary
 
Strategi migrasi yang aman berfokus pada membuat aplikasi tetap running terlebih dahulu sebelum melakukan perombakan arsitektur besar-besaran, baik itu saat pindah router, transisi dari SPA (CRA/Vite), maupun ketika beralih bundler ke Turbopack.
 
## Specifications
 
* File utama: `app/layout.tsx`, `app/page.tsx`, `next.config.ts` / `next.config.mjs`, serta `tsconfig.json`.
* API & opsi: `Metadata`, `generateStaticParams`, `dynamicParams`, `useRouter`, `output: 'export'`, `turbopack.resolveAlias`, `turbopack.rules`, dan `compiler.define`.
* Perintah umum: `pnpm add next@latest`, `next dev`, dan `next build`.
 
## Compatibility
 
| Jalur migrasi | Kompatibilitas utama | Hal yang perlu diperiksa |
| --- | --- | --- |
| Pages -> App Router | Next.js 13.4+ (Node 18.17+) | Penyesuaian `getLayout`, `next/head`, dan hook `next/navigation` |
| CRA / Vite -> Next.js | Static export / App Router | Penyesuaian `NEXT_PUBLIC_*`, import asset gambar `.src`, dan `ssr: false` |
| webpack -> Turbopack | Next.js 16+ | Cek loader non-serializable, penggantian `DefinePlugin`, dan penanganan service worker |
 
## Reference
 
Vercel. (2026, December 15). Migrating. Next.js Documentation. https://nextjs.org/docs/app/guides/migrating
 
---
