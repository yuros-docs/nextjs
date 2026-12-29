---
date: 2026-12-28 12:00:00 +0700
title: Streaming
group: Guides
sorts: 8
terms: next.js
owner: Muhammad Hapiz
description: Panduan pengiriman respons bertahap (streaming) di Next.js App Router menggunakan Suspense dan loading.js agar UI tampil lebih awal.
---

## General

Dokumentasi ini menerangkan mekanisme *streaming* di Next.js App Router, yakni pengiriman bagian respons secara bertahap memakai *chunked transfer encoding* agar peramban dapat mulai menampilkan antarmuka sebelum seluruh proses di server rampung. Materi ini ditujukan bagi pengembang aplikasi web yang menggabungkan kerangka statis cepat dengan data dinamis yang lebih lambat, seperti analitik, riwayat pesanan, atau rekomendasi.

Pembahasan meliputi perbedaan *streaming* terhadap SSR tradisional, kerja sama *HTML stream* dan *component payload* saat kunjungan awal maupun navigasi klien, konsep *static shell*, *streaming* tingkat halaman lewat `loading.js`, *streaming* granular dengan `<Suspense>` bersaudara atau bersarang, pemilihan *fallback*, serta penundaan akses data dinamis (`params`, `searchParams`, `cookies()`, `headers()`) ke komponen yang benar-benar membutuhkannya.

Tiga gagasan utama menjadi landasan materi ini. Pertama, *static shell*: bagian layout, navigasi, dan *fallback* `<Suspense>` dikirim terlebih dahulu sehingga pengguna langsung melihat struktur halaman. Kedua, isolasi batas `<Suspense>`: tiap batas bekerja mandiri sehingga kueri yang lambat tidak menahan bagian lain yang sudah siap. Ketiga, jalur ganda pengiriman: kunjungan langsung memadukan potongan HTML dengan skrip penukar DOM dan *payload* komponen, sedangkan navigasi klien cukup mengambil *component payload* (`rsc: 1`).

Cara efektif mempelajarinya adalah memulai dari berkas `loading.tsx` pada satu rute, lalu memecah bagian halaman yang lambat ke batas `<Suspense>` terpisah. Setelah itu, uji skenario jaringan lambat di DevTools untuk mengamati *layout shift*, *fallback* kosong, dan efek penundaan `await` pada *layout*.

## Attribute

- **Kategori Panduan:** Performa *Rendering* dan Pengiriman Bertahap pada Next.js App Router.
- **Berkas Konvensi:** `loading.js` / `loading.tsx` (membungkus konten `page.js` di dalam *layout*).
- **Primitif React:** `<Suspense>` (mendukung batas paralel maupun bersarang).
- **Mekanisme Jaringan:** *Chunked transfer encoding* untuk HTML awal; header `rsc: 1` pada navigasi klien.
- **Pembaruan Terakhir Sumber:** Tercatat pada dokumentasi resmi Next.js v16.5.3 (tanggal pembaruan spesifik bagian bawah halaman tidak terbaca pada ringkasan `[PERLU CEK]`).

## Example

### code snipet 1: Streaming Tingkat Halaman dengan `loading.tsx`

```tsx
// app/dashboard/loading.tsx
export default function Loading() {
  return (
    <div className="animate-pulse">
      <div className="h-8 w-48 bg-gray-200 rounded mb-4" />
      <div className="h-4 w-full bg-gray-200 rounded mb-2" />
      <div className="h-4 w-full bg-gray-200 rounded mb-2" />
      <div className="h-4 w-2/3 bg-gray-200 rounded" />
    </div>
  )
}
```

### code snipet 2: Streaming Paralel dengan Batas `<Suspense>` Bersaudara

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'
import { Revenue } from './revenue'
import { RecentOrders } from './recent-orders'
import { Recommendations } from './recommendations'

export default function Dashboard() {
  return (
    <div>
      <h1>Dashboard</h1>
      <div className="grid grid-cols-2 gap-4">
        <Suspense fallback={<p>Loading revenue...</p>}>
          <Revenue/>
        </Suspense>
        <Suspense fallback={<p>Loading orders...</p>}>
          <RecentOrders/>
        </Suspense>
      </div>
      <Suspense fallback={<p>Loading recommendations...</p>}>
        <Recommendations/>
      </Suspense>
    </div>
  )
}
```

### code snipet 3: Batas `<Suspense>` Bersarang untuk Pengungkapan Bertahap

```tsx
// app/product/[id]/page.tsx
import { Suspense } from 'react'
import { ProductDetails } from './product-details'
import { Reviews } from './reviews'

export async function generateStaticParams() {
  const products = await getTopProducts()
  return products.map((product) => ({ id: product.id }))
}

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params
  return (
    <div>
      <h1>Product</h1>
      <Suspense fallback={<p>Loading product details...</p>}>
        <ProductDetails id="{id}"/>
        <Suspense fallback={<p>Loading reviews...</p>}>
          <Reviews productId="{id}"/>
        </Suspense>
      </Suspense>
    </div>
  )
}
```

### code snipet 4: Mendorong Akses Cookie ke Bawah Agar Layout Tetap Statis

```tsx
// app/dashboard/layout.tsx
import { Suspense } from 'react'
import { Nav } from './nav'
import { UserMenu } from './user-menu'
import { cookies } from 'next/headers'

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  const cookieStore = cookies() // Start the work, but don't await
  return (
    <div>
      <Nav>
        <Suspense fallback={<p>Loading user...</p>}>
          <UserMenu cookiePromise="{cookieStore}"/>
        </Suspense>
      </Nav>
      {children}
    </div>
  )
}
```

### code snipet 5: Menunda `params` atau `searchParams` ke Komponen Turunan

```tsx
// app/shop/[category]/page.tsx
import { Suspense } from 'react'
import { ProductGrid } from './product-grid'

export default function CategoryPage({
  params,
}: {
  params: Promise<{ category: string }>
}) {
  return (
    <Suspense fallback={<p>Loading catalog...</p>}>
      <ProductGrid paramsPromise="{params}"/>
    </Suspense>
  )
}
```

## Security and Privacy

Pada *streaming* HTML, potongan konten dinamis—termasuk data personalisasi yang bergantung pada kuki atau sesi—dikirimkan seiring penyelesaian *render* di server. Pastikan batas `<Suspense>` yang memuat data sensitif tidak membocorkan informasi antar-pengguna melalui *cache* bersama, serta sediakan *fallback* yang sesuai agar peramban tidak menampilkan ruang kosong tak terduga atau *layout shift* yang mengganggu keterbacaan.

## Technical Summary

Renderer server React memecah keluaran HTML menjadi *chunk* yang selaras dengan batas `<Suspense>`, sehingga peramban menukar *fallback* DOM melalui skrip sebaris segera setelah data siap tanpa menunggu seluruh bundel JavaScript selesai dihidrasi. Pada navigasi klien, pembaruan dilakukan via *component payload* (`rsc: 1`) tanpa mengirim ulang HTML. Untuk menjaga *static shell* tetap ter-prerender, hindari melakukan `await` pada `params`, `searchParams`, `cookies()`, atau `headers()` di puncak *layout* maupun halaman; kirimkan *promise*-nya ke komponen anak. Pada kunjungan langsung, React membatasi kemunculan hasil *boundary* paling sering sekali tiap 300 ms agar bagian yang selesai berdekatan muncul bersamaan.

## Specifications

| Komponen / Pola | Cakupan Streaming | Perilaku Fallback & Render | Catatan Penting |
| :--- | :--- | :--- | :--- |
| `loading.js` | Tingkat halaman (`page.js`) | Otomatis dibungkus `<Suspense>` di dalam `layout.js` | Cocok bila seluruh halaman menunggu data awal. |
| `<Suspense>` bersaudara | Paralel per bagian | Tiap batas selesai secara mandiri | Tidak saling memblokir antar-kueri. |
| `<Suspense>` bersarang | Berlapis / bertahap | Batas luar terbuka dulu sebelum batas dalam | Membentuk *progressive reveal*. |
| `fallback={null}` | Tanpa indikator visual | Menjaga ruang kosong; berisiko *layout shift* | Gunakan hanya untuk tugas nonvisual atau ruang yang sudah dipesan. |
| `rsc: 1` | Navigasi klien | Mengambil *component payload* saja | Tanpa transfer HTML penuh; konten statis tidak mengulang *fallback*. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`). |
| Arsitektur Routing | Bawaan pada App Router tanpa konfigurasi tambahan. |
| Cache Components | Mendukung *prerendering* *static shell* pada waktu *build* untuk disajikan dari *edge*. |
| Infrastruktur Proxy | Membutuhkan dukungan *chunked transfer encoding* / HTTP/2 *streaming* tanpa *buffering* berlebih. |
| Bahasa Pemrograman | Didukung pada TypeScript (`.tsx`) dan JavaScript (`.jsx`). |

## Reference

Vercel. (2026). *Guides: Streaming*. Next.js Documentation. https://nextjs.org/docs/app/guides/streaming
