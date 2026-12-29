---
date: 2026-12-29T02:00:00+07:00
title: Cara menggunakan Markdown dan MDX di Next.js
group: "nextjs"
sorts: 11
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan mengatur MDX dan merender konten markdown di aplikasi Next.js"
---

## General

**Markdown** bahasa markup ringan buat mengubah teks biasa jadi HTML. Sementara **MDX** adalah pengembangannya yang mengizinkan penulisan JSX, jadi kita bisa langsung menyisipkan komponen React di tengah-tengah tulisan.

Next.js sendiri bisa membaca file MDX yang disimpan lokal maupun yang ditarik dari server lain. Khusus file lokal, kita butuh paket `@next/mdx`.

```bash
npm install @next/mdx @mdx-js/loader @mdx-js/react @types/mdx
```

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| `createMDX` | Menghubungkan konfigurasi MDX ke dalam Next.js. |
| `pageExtensions` | Membuat file berformat `.md` dan `.mdx` ikut dikenali sebagai halaman. |
| `mdx-components.tsx` | Tempat mendefinisikan komponen global untuk MDX (wajib ada di App Router). |
| `remarkPlugins`, `rehypePlugins` | Plugin tambahan buat memproses markdown serta HTML. |
| `export const metadata` | Menyimpan informasi tambahan langsung di dalam file MDX. |
| `generateStaticParams` | Meng-generate halaman statis untuk masing-masing konten. |

## Example

### code snipet 1

Pengaturan pada `next.config.mjs`. Nama plugin perlu ditulis sebagai string supaya tetap jalan di Turbopack.

```js
const withMDX = createMDX({ options: { remarkPlugins: ['remark-gfm'] } })
export default withMDX({ pageExtensions: ['js', 'jsx', 'md', 'mdx', 'ts', 'tsx'] })
```

Jangan lupa jalankan `npm install remark-gfm`.

### code snipet 2

Mengatur tampilan global di file `mdx-components.tsx`.

```tsx
const components: MDXComponents = {
  h1: ({ children }) => <h1 style={{ color: 'teal' }}>{children}</h1>,
}
```

### code snipet 3

Memanggil file MDX ke dalam sebuah halaman.

```tsx
import Welcome from '@/content/welcome.mdx'

export default function Page() {
  return <Welcome/>
}
```

### code snipet 4

Rute dinamis—pastikan nilai `slug` dicek dulu sebelum di-import.

```tsx
if (!slugs.includes(slug)) notFound()
const { default: Post } = await import(`@/content/${slug}.mdx`)
return <Post/>
```

### code snipet 5

Mengambil metadata dari dalam file MDX.

```tsx
// content/welcome.mdx
export const metadata = { author: 'Artanti' }

// app/page.tsx
import Welcome, { metadata } from '@/content/welcome.mdx'
```

Kalau memakai TypeScript, tambahkan berkas `mdx.d.ts` biar `metadata` bisa terbaca:

```ts
declare module '*.mdx' {
  import type { MDXProps } from 'mdx/types'
  import type { JSX } from 'react'
  export default function MDXContent(props: MDXProps): JSX.Element
  export const metadata: { author: string }
}
```

## Security and Privacy

- Karena MDX bisa mengeksekusi kode JavaScript, hindari merender MDX yang asalnya dari sumber tidak jelas.
- Kalau mengonversi markdown buatan pengguna menjadi HTML, saring dulu memakai `rehype-sanitize`.
- Selalu cocokkan `slug` dengan daftar yang memang diizinkan sebelum proses import dijalankan.

## Technical Summary

- Paket `@next/mdx` belum mendukung *frontmatter* secara default. Sebagai gantinya, kita bisa pakai `export`, `remark-frontmatter`, atau `gray-matter`.
- Styling lokal tetap bisa dikirim lewat prop `components`, dan otomatis bakal menimpa gaya global.
- Saat memakai Turbopack, plugin yang opsinya berbentuk fungsi belum bisa berjalan.
- Compiler MDX berbasis Rust (`mdxRs`) statusnya masih eksperimental.

## Spesifications

| Item | Detail |
| --- | --- |
| Framework | Next.js |
| Paket utama | `@next/mdx` |
| Ekstensi | `.mdx` (bawaan), sedangkan `.md` butuh konfigurasi tambahan |
| Diuji dengan | Next.js 16.5.3 |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| App Router | Didukung, wajib menyediakan `mdx-components` |
| Pages Router | Didukung |
| Server Components | Didukung |
| Turbopack | Didukung, dengan nama plugin ditulis berupa string |
| Tailwind CSS | Bisa dipadukan dengan plugin `@tailwindcss/typography` |

## Reference

- Vercel. (2026). *How to use markdown and MDX in Next.js*. Retrieved December 29,2026,from https://nextjs.org/docs/app/guides/mdx
