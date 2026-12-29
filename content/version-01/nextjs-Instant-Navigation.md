---
date : "2026-12-28T17:26:31+07:00"
title: "Instant Navigation Next.js"
group: nextjs
sorts: 2
terms: "framework"
owner: "Artanti Widiastuti"
description: "Panduan membuat perpindahan halaman di Next.js ketika menggunakan Cache Components, Suspense, dan Partial Prefetching"
---

## General

Perpindahan halaman dikatakan **instan** apabila browser dapat langsung merender halaman tujuan begitu pengguna mengeklik tautan. Elemen statis, data dari cache, dan tampilan sementara (*fallback*) akan disajikan lebih dulu, sementara bagian lainnya dikirim secara bertahap (*streaming*) dari server.

Konsep ini berlaku dalam kondisi cache sudah terisi. Jika cache masih kosong, pengguna pada kunjungan pertama mungkin tetap perlu menunggu.

Terdapat dua skenario kunjungan yang dapat menghasilkan tampilan awal berbeda:

| Skenario | Mekanisme |
| --- | --- |
| Akses langsung (*page load*) | Seluruh hierarki komponen dirender mulai dari root. Pengguna akan menerima *static shell* dalam format HTML. |
| Navigasi sisi klien | Pembaruan render hanya terjadi di bawah layout yang sama. Komponen `<Suspense>` yang berada di atas layout tersebut tidak akan memberikan efek. |

Oleh sebab itu, pastikan penempatan `<Suspense>` dan konfigurasi cache berada **di bawah** layout yang digunakan bersama.

Tahapan kerja yang dianjurkan:

1. Nyalakan fitur `cacheComponents` dan `partialPrefetching`.
2. Jalankan halaman pada mode *development* dan periksa peringatan validasi yang muncul.
3. Atasi peringatan tersebut memakai cache (`"use cache"`) atau *streaming* (`<Suspense>`).
4. Evaluasi tampilan *loading* melalui Next.js DevTools.
5. Pastikan konsistensi hasil dengan pengujian *end-to-end*.

## Attribute

| Atribut | Kegunaan |
| --- | --- |
| `cacheComponents` | Menyalakan arsitektur Cache Components. |
| `partialPrefetching` | Membuat `<Link>` yang tampak di layar melakukan *prefetch* pada *App Shell* halaman tujuan. |
| `"use cache"` | Menyimpan keluaran fungsi asinkron agar dapat disertakan ke dalam *static shell*. |
| `"use cache: remote"` | Penyimpanan cache yang bertahan lintas *instance*, ideal untuk lingkungan *serverless*. |
| `"use cache: private"` | Penyimpanan cache khusus di browser untuk data `cookies()` atau `headers()`, tidak disertakan ke *static shell*. |
| `cacheLife` | Menentukan durasi masa aktif cache. |
| `cacheTag` dan `updateTag` | Memberi label pada cache serta memperbaruinya ketika terjadi perubahan data. |
| `<Suspense>` | Merender tampilan *fallback* selagi menunggu data selesai dimuat. |
| `<Link prefetch={true}>` | Turut melakukan *prefetch* data spesifik milik URL terkait (`params`, `searchParams`). |
| `instant = false` | Mengecualikan halaman atau layout tertentu dari proses validasi. |
| `validationLevel` | Mengatur tingkat peringatan: `'warning'` (default) atau `'manual-warning'`. |
| `instant()` | Fungsi pembantu dari `@next/playwright` untuk memvalidasi tampilan instan. |

## Example

Cuplikan di bawah ini hanya menampilkan bagian esensial (kode pendukung dan impor dihilangkan), menggunakan ilustrasi kasus toko berskala kecil.

### code snipet 1

Mengaktifkan fitur pada berkas `next.config.ts`.

```ts
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
}
```

### code snipet 2

Melakukan cache data untuk menyimpan informasi produk.

```ts
async function getProduct(slug: string) {
  'use cache'
  cacheLife('hours')
  cacheTag(`product-${slug}`)
  return findProduct(slug)
}
```

### code snipet 3

*Streaming* memakai Suspense agar tampilan *fallback* muncul lebih awal sambil menunggu data stok tersedia.

```tsx
<Suspense fallback={<p>Mengecek stok...</p>}>
  <Stock params={params} />
</Suspense>
```

### code snipet 4

*Prefetch* pada komponen Link untuk ikut mengambil data URL tujuan lebih awal.

```tsx
<Link href="/store/hats" prefetch={true}>
  Topi
</Link>
```

### code snipet 5

Pengujian tampilan instan menggunakan Playwright.

```ts
await instant(page, async () => {
  await page.getByRole('link', { name: 'Topi' }).click()
  await expect(page.getByText('Mengecek stok...')).toBeVisible()
})
```


## Security and Privacy

- Hindari menyimpan data pribadi pengguna pada `"use cache"` standar tanpa memahami kunci cache-nya, sebab hasilnya berpotensi diakses bersama.
- Gunakan `"use cache: private"` bagi fungsi yang mengakses `cookies()` atau `headers()`.
- Pastikan pemeriksaan otorisasi serta validasi input selalu diterapkan di dalam Server Action.
- Hindari menyisipkan informasi sensitif ke dalam komponen *fallback*.

## Technical Summary

- **Push down:** Pindahkan proses pengambilan data ke komponen anak yang telah dibungkus dengan `<Suspense>`.
- **Cache:** Padukan direktif `"use cache"` bersama `cacheLife`.
- **Prefetch per link:** Terapkan `prefetch={true}` apabila konten terkait bergantung pada URL.
- Keberhasilan validasi menandakan navigasi sudah instan, tetapi tidak menjamin kualitas visual *loading*-nya. Usahakan menampilkan konten asli sebanyak mungkin.
- Apabila masih ragu menentukan durasi cache, biarkan data tetap segar di balik `<Suspense>`.
- Halaman dengan `"use client"` akan terasa instan pada navigasi klien, namun *hook* seperti `useSearchParams()` tetap memerlukan `<Suspense>`.

## Spesifications

| Item | Detail |
| --- | --- |
| Framework | Next.js App Router |
| Prasyarat utama | `cacheComponents: true` dan `partialPrefetching: true` |
| Validasi | Berjalan otomatis pada mode *development* |
| Alat inspeksi | Navigation Inspector (Next.js DevTools) serta panel Suspense di React DevTools |
| Pengujian | Playwright bersama `@next/playwright` |
| Pembaruan sumber | 2 Desember 2026 |

## Compability

| Teknologi | Dukungan |
| --- | --- |
| App Router | Didukung penuh (fokus utama panduan) |
| Server Components | Didukung |
| Client Components | Didukung (dengan penyesuaian `<Suspense>`) |
| Serverless | Cache memori dari `"use cache"` tidak bertahan lintas *instance*; gunakan `"use cache: remote"` sebagai alternatif |
| Playwright | Didukung melalui `@next/playwright` |

## Reference

- Vercel. (2026). *Ensuring instant navigations*.Retrieved December 28,2026,from https://nextjs.org/docs/app/guides/instant-navigation
