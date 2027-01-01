---
date: 2026-12-28T09:00:00+07:00
title: "building"
group: "Next.js"
sorts: 5
terms: "programming"
owner: Syaqira Putri Hardianti
description: "Apa yang terjadi saat build berikutnya dijalankan, dan bagaimana cara menafsirkan hasilnya."
---

## General

Apa yang terjadi saat `next build` dijalankan dan cara membaca hasilnya.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Perintah | `next build` |
| Bundler | Turbopack (atau webpack) |
| Keluaran | Folder `.next/` |

Tahapan build:

1. **Setup**: memuat `.env`, memvalidasi `next.config`, membuat build ID.
2. **Route discovery**: memindai `app/` dan `pages/`.
3. **Compilation**: membundel kode, transpile TypeScript/JSX, *tree-shaking*, optimasi CSS dan font.
4. **Static analysis**: memilah route prerender atau on-demand.
5. **Prerendering**: menghasilkan HTML dan RSC payload.
6. **Output**: menulis hasil dan mencetak tabel route.

Simbol tabel route: `○` Static, `●` SSG (tanpa Cache Components), `◐` Partial Prerender (dengan Cache Components), `ƒ` Dynamic.

## Example

### code snippet 1

**Menjalankan build dan debugging**

```bash filename="terminal.sh"
npm run build

# stack trace lebih detail (jangan dipakai untuk deploy)
next build --debug-prerender

# hanya route tertentu
next build --debug-build-paths="app/products/[id]/page.tsx"
```

### code snippet 2

**Fallback streaming**

```tsx filename="app/products/[id]/loading.tsx"
export default function Loading() {
  return <div>Memuat...</div>
}
```

### code snippet 3

**Prerender halaman produk yang sudah diketahui**

```tsx filename="app/products/[id]/page.tsx"
export async function generateStaticParams() {
  const res = await fetch('https://api.example.com/products')
  const products = await res.json()
  return products.slice(0, 12).map((product) => ({ id: product.id }))
}

export default async function Page(props: PageProps<'/products/[id]'>) {
  const { id } = await props.params
  const res = await fetch(`https://api.example.com/products/${id}`)
  const product = await res.json()
  return <div>{product.name}</div>
}
```

### code snippet 4

**Meng-cache data produk**

```ts filename="app/products/[id]/get-product.ts"
export async function getProduct(id: string) {
  'use cache'
  const res = await fetch(`https://api.example.com/products/${id}`)
  return res.json()
}
```

### code snipet 5

**Mengizinkan route yang memblokir**

```tsx filename="app/blocking-product/[id]/page.tsx"
import { notFound } from 'next/navigation'

export const instant = false

export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  const res = await fetch(`https://api.example.com/products/${id}`)
  if (!res.ok) notFound()
  const product = await res.json()
  return <div>{product.name}</div>
}
```

## Security and Privacy

- Build produksi secara bawaan meminifikasi kode server dan tidak menyertakan source map server.
- Jangan deploy hasil `--debug-prerender`.

## Technical Summary

- Error prerender punya tiga solusi: **stream** (`<Suspense>`/`loading.js`), **cache** (`use cache`), atau **block** (`instant = false`).
- TypeScript diperiksa kecuali `typescript.ignoreBuildErrors` aktif.
- `next build` bisa berjalan bersamaan dengan `next dev`.
- `generateStaticParams` pada Cache Components harus mengembalikan minimal satu param.

## Specifications

- Profil cache `default`: revalidasi 15 menit; `expireTime` bawaan 1 tahun.
- `output: 'standalone'` untuk self-hosting; `output: 'export'` untuk situs statis.

## Compatibility

| Mode | Simbol yang muncul |
| --- | --- |
| Tanpa Cache Components | `○` `●` `ƒ` |
| Dengan Cache Components | `○` `◐` `ƒ` |

## Reference

- Vercel. (n.d.). *Building your application*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/building
