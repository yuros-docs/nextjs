---
date: 2026-12-28T09:00:00+07:00
title: "CDN Caching"
group: "Next.js"
sorts: 7
terms: "programming"
owner: Syaqira Putri Hardianti
description: "Cara kerja cache CDN dengan Next.js: apa yang sudah berjalan, tantangan variasi cache, dan arah ke pathname-based cache keying."
---

## General

Cara kerja cache CDN dengan Next.js: apa yang sudah berjalan, tantangan variasi cache, dan arah ke *pathname-based cache keying*.

## Attribute

| Atribut | Nilai |
| --- | --- |
| Mekanisme | Header `Cache-Control`, header `Vary`, parameter `_rsc` |
| Cakupan | Halaman statis, ISR, dinamis, aset statis |

## Example

> Halaman sumber tidak memuat blok kode. Contoh di bawah adalah ilustrasi penyusun berdasarkan nilai dan aturan di dokumentasi.

### code snippet 1

**Header halaman statis**

```http filename="static-page.http"
Cache-Control: s-maxage=31536000
```

### code snippet 2

**Header halaman ISR**

```http filename="isr-page.http"
Cache-Control: s-maxage={revalidate}, stale-while-revalidate={expire - revalidate}
```

### code snippet 3

**Header halaman dinamis**

```http filename="dynamic-page.http"
Cache-Control: private, no-cache, no-store, max-age=0, must-revalidate
```

### code snippet 4

**Header aset `/_next/static/`**

```http filename="static-asset.http"
Cache-Control: public, max-age=31536000, immutable
```

### code snippet 5

**Revalidasi lalu purge CDN**

```ts filename="app/actions.ts"
'use server'
import { revalidateTag } from 'next/cache'
import { purgeCdn } from '@/lib/cdn' // fungsi buatan sendiri sesuai API CDN Anda

export async function publishPost(slug: string) {
  revalidateTag('posts', 'max') // cache server Next.js
  await purgeCdn([`/posts/${slug}`]) // sertakan juga varian RSC
}
```

## Security and Privacy

- Jalankan `proxy.js` **sebelum** cache CDN agar tetap menjadi penentu auth, redirect, dan rewrite. Bila berada di belakang CDN, lewati cache untuk route yang bergantung padanya.
- Halaman dinamis dikirim dengan `private, no-store`.

## Technical Summary

- `revalidateTag()`/`revalidatePath()` tidak menghapus salinan di CDN; perlu purge terpisah.
- Header `rsc` wajib diteruskan; parameter `_rsc` wajib masuk cache key.
- `next-router-state-tree`, `next-router-segment-prefetch`, `next-url` boleh dihilangkan dalam kasus tertentu dengan konsekuensi (payload lebih besar, atau interception route tidak berjalan).
- Request RSC dengan `_rsc` yang salah dibalas redirect 307.

## Specifications

- Header yang membuat respons bervariasi: `rsc`, `next-router-state-tree`, `next-router-prefetch`, `next-router-segment-prefetch`, `next-url`.
- Arah pengembangan (masih dirancang): `/my/page.rsc` dan `/my/page.segments/....segment.rsc`.
- `assetPrefix` untuk menyajikan aset dari domain CDN.

## Compatibility

| Kemampuan CDN | Hasil |
| --- | --- |
| Menghormati `s-maxage` dan `stale-while-revalidate` | Halaman statis/ISR bisa di-cache di edge |
| Tidak mendukung `Vary` | Tetap aman berkat `_rsc` |
| Membuang query string | Harus dikonfigurasi agar `_rsc` dipertahankan |

## Reference

- Vercel. (n.d.). *Using a CDN with Next.js*. Next.js. Diakses 27 Desember 2026, dari https://nextjs.org/docs/app/guides/cdn-caching
