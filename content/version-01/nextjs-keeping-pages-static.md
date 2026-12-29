---
date : "2026-12-28T23:46:00+07:00"
title: "Menjaga Halaman Tetap Statis di Next.js"
group: "nextjs"
sorts: 7
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan menjaga sebagian maupun seluruh halaman agar tetap statis lewat pengaturan ensureStatic"
---

## General

Lewat fitur **Cache Components**, sebuah rute di Next.js bisa memadukan tampilan yang sudah dirender sejak awal, data dari cache, serta konten personal per pengunjung yang baru dibuat saat ada request masuk.

Kalau ada bagian tertentu—atau bahkan seluruh halaman—yang memang tidak seharusnya dirender ulang di server tiap kali diminta, kita bisa memakai `ensureStatic`. Langkah ini membantu performa situs dan biaya server jadi jauh lebih mudah diprediksi.

Pada dasarnya, konten **statis** tidak bergantung pada data request sehingga aman disiapkan lebih dulu dan dipakai berkali-kali.

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| `ensureStatic = 'shell'` | Memastikan App Shell (yang dimuat lewat `<Link>` standar) tetap statis. |
| `ensureStatic = 'prefetch'` | Menjaga App Shell sekaligus *prefetch* per tautan (`prefetch={true}`) agar tetap statis. |
| `ensureStatic = 'navigation'` | Mewajibkan seluruh rute bersifat statis, termasuk respons saat pengunjung pindah halaman. |
| `generateStaticParams` | Mengatur daftar parameter yang ikut dirender ketika *build*. Wajib dipakai untuk `'navigation'` di rute dinamis. |
| `'use cache'` | Menyimpan hasil query supaya bisa langsung masuk ke keluaran statis. |
| `<Suspense>` | Menampilkan *fallback* statis selagi menunggu konten dinamis muncul. |

## Example
### code snipet 1

Mengaktifkan fitur di dalam berkas `next.config.ts`.

```ts
const nextConfig: NextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
}
```

### code snipet 2

Membuat App Shell statis pada layout toko, sedangkan isi keranjang menyusul kemudian.

```tsx
export const ensureStatic = 'shell'

<Suspense fallback={<button>Keranjang (0)</button>}>
  <Cart />
</Suspense>
```

### code snipet 3

Menyimpan data produk ke dalam cache.

```ts
export async function getProduct(slug: string) {
  'use cache'
  return { name: `Produk ${slug}` }
}
```

### code snipet 4

Melakukan *prefetch* halaman produk tanpa memicu render saat ada request.

```tsx
export const ensureStatic = 'prefetch'

<Link href="/store/products/kopi" prefetch={true}>Kopi</Link>
```

Pengaturan `ensureStatic` ditaruh di halaman produk, sementara komponen `<Link>` berada di halaman katalog.

### code snipet 5

Membuat halaman panduan yang sepenuhnya statis.

```tsx
export const ensureStatic = 'navigation'

export function generateStaticParams() {
  return [{ id: 'kopi' }]
}
```

## Security and Privacy


- Hindari menaruh data pribadi pengguna di keluaran statis atau `'use cache'` standar karena hasilnya bisa diakses bersama.
- Data khusus per pengunjung—contohnya isi keranjang dari cookie—sebaiknya selalu diletakkan di balik `<Suspense>`.
- Perlu diingat, halaman statis bukanlah pengganti pengecekan hak akses.

## Technical Summary

- Aturan `ensureStatic` berlaku menyeluruh untuk satu rute, termasuk layout di atasnya.
- Saat memakai `'navigation'`, keberadaan data tanpa cache atau pemanggilan `cookies()` bakal membuat proses *build* gagal.
- Apabila ada ID yang belum terdaftar, request pertama akan menunggu sebentar hingga halaman statisnya selesai dibuat, lalu hasilnya langsung disimpan.
- Kalau hanya ingin menunda satu bagian tertentu saja, kita bisa memanfaatkan `prefetch()` dan `navigation()`.
- Untuk melacak sumber error dengan cepat, jalankan `next dev` atau `next build --debug-prerender`.

## Spesifications

| Item | Detail |
| --- | --- |
| Framework | Next.js App Router |
| Prasyarat | `cacheComponents` dan `partialPrefetching` |
| Lokasi `ensureStatic` | `layout.tsx` atau `page.tsx` |
| Diuji dengan | Next.js 16.5.3 |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| Cache Components | Wajib |
| Partial Prefetching | Dipakai untuk tahapan *shell*, *prefetch*, dan navigasi |
| `dynamic = 'force-static'` | Pendekatan lama sebelum ada Cache Components, kini digantikan metode ini |

## Reference

- Vercel.(2026). *Keeping pages static*. Retrieved December 28,2026,from https://nextjs.org/docs/app/guides/keeping-pages-static
