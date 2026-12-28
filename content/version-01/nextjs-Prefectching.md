---
date: 2026-12-28T09:00:00+07:00
title: "Prefetching"
group: "nextjs"
sorts: 2
terms: "programing"
owner: Ahlaa Umniyyati
description: "Penjelasan mengenai cara kerja, pengaturan, dan penerapan prefetching pada Next.js untuk mempercepat navigasi antar-rute."
---

## General

Prefetching merupakan proses mengambil sumber daya halaman lebih awal sebelum pengguna berpindah ke rute tersebut. Fitur ini membuat perpindahan antar-rute terasa lebih cepat karena aset yang dibutuhkan sudah tersedia di cache browser ketika pengguna membuka tautan.

Next.js secara otomatis membagi aplikasi menjadi beberapa bagian JavaScript berdasarkan rute. Dengan demikian, aplikasi tidak perlu memuat seluruh kode sejak awal, melainkan hanya kode yang dibutuhkan oleh rute saat ini. Sumber daya untuk rute lain dapat dimuat di latar belakang.

Ketika pengguna berpindah halaman, Next.js melakukan transisi di sisi klien sehingga tidak terjadi pemuatan ulang halaman secara penuh. Secara bawaan, Next.js melakukan prefetch berdasarkan elemen `<Link>` yang digunakan dalam aplikasi. Prefetching otomatis hanya berjalan di lingkungan produksi.

Jika Partial Prefetching diaktifkan, perilaku bawaan berubah: Next.js melakukan prefetch terhadap App Shell setiap rute, bukan seluruh halaman.

## Attribute

Karakteristik dan mekanisme utama prefetching pada Next.js meliputi:

1. **Automatic Prefetching:** Next.js secara otomatis mengambil rute ketika elemen `<Link>` memasuki viewport pada lingkungan produksi.
2. **Prefetching Rute Statis dan Dinamis:** Tanpa Cache Components, rute statis di-prefetch secara penuh. Rute dinamis tidak di-prefetch, kecuali jika memiliki batas `loading.js`.
3. **Client Cache:** Payload React Server Components (RSC) yang telah di-prefetch disimpan di memori berdasarkan segmen rute. Saat berpindah ke rute yang masih memiliki layout induk yang sama, Next.js dapat menggunakan kembali layout tersebut dan hanya mengambil bagian halaman yang berubah.
4. **Prefetch Scheduling:** Next.js mengatur antrean prefetching berdasarkan prioritas:
   - Tautan yang sedang terlihat di viewport.
   - Tautan yang menunjukkan kemungkinan akan dipilih pengguna, misalnya melalui hover atau sentuhan.
   - Tautan yang lebih baru menggantikan tautan yang lebih lama.
   - Tautan yang sudah keluar dari viewport akan dihapus dari antrean.
5. **Partial Prefetching:** Jika diaktifkan melalui konfigurasi `partialPrefetching` dan menggunakan Cache Components, Next.js melakukan prefetch App Shell per rute. Bagian data yang belum di-cache akan dialirkan setelah navigasi melalui batas `<Suspense>`.
6. **Manual Prefetching:** Pengembang dapat memanggil `router.prefetch()` dari hook `useRouter` untuk mengambil rute secara manual.
7. **Hover-Triggered Prefetch:** Prefetching dapat ditunda sampai pengguna mengarahkan kursor ke tautan.
8. **Disabled Prefetch:** Prefetching dapat dinonaktifkan pada tautan tertentu dengan menetapkan `prefetch={false}`.

Tanpa Cache Components, perbedaan prefetching rute statis dan dinamis adalah sebagai berikut:

| Konteks | Halaman statis | Halaman dinamis |
|---|---|---|
| Prefetch | Ya, seluruh rute | Tidak, kecuali memiliki batas `loading.js` |
| Client Cache TTL | 5 menit secara default (`staleTimes.static`) | Tidak aktif secara default, kecuali diaktifkan (`staleTimes.dynamic`) |
| Permintaan ke server saat klik | Tidak diperlukan jika data sudah di-prefetch | Diperlukan; hasilnya dialirkan setelah shell |

Pada navigasi awal, browser mengambil HTML, JavaScript, dan payload React Server Components (RSC). Pada navigasi berikutnya, browser mengambil payload RSC untuk Server Components dan bundel JavaScript untuk Client Components.

## Example
### Code Snippet 1 - Prefetch Otomatis pada Menu Katalog

Contoh ini digunakan pada menu navigasi katalog. Ketika tautan menuju katalog masuk ke viewport, Next.js dapat melakukan prefetch secara otomatis pada lingkungan produksi.

```tsx
import Link from 'next/link'

export default function CatalogNavLink() {
  return <Link href="/catalog">Lihat Katalog</Link>
}
```
### Code Snippet 2 - Prefetch Manual pada Kartu Layanan

Contoh ini menggunakan `useRouter` untuk melakukan prefetch secara manual ketika pengguna mengarahkan kursor ke kartu layanan. Opsi `{ kind: 'full' }` meminta prefetch tahap per-tautan secara penuh.

```tsx
'use client'

import { useRouter } from 'next/navigation'
import Link from 'next/link'

export function ServiceCard() {
  const router = useRouter()

  return (
    <div onMouseEnter={() => router.prefetch('/services', { kind: 'full' })}>
      {/* elemen informasi layanan lainnya */}
      <Link href="/services">Lihat Layanan</Link>
    </div>
  )
}
```
Dengan Partial Prefetching, App Shell untuk suatu rute dapat digunakan bersama oleh beberapa tautan menuju rute yang sama. Data yang belum di-cache akan dimuat setelah navigasi. Data URL seperti `searchParams` dan `params` juga dapat diselesaikan pada saat prefetch menggunakan `prefetch={true}`.
### Code Snippet - Prefetch Berdasarkan Hover pada Detail Kursus

Contoh ini menunda prefetching tautan detail kursus sampai pengguna mengarahkan kursor ke tautan tersebut. Sebelum ada interaksi, prefetch dinonaktifkan. Setelah pengguna menunjukkan minat, pengaturan prefetch kembali ke nilai bawaan.

```tsx
'use client'

import Link from 'next/link'
import { useState } from 'react'

export function HoverCourseLink({
  href,
  children,
}: {
  href: string
  children: React.ReactNode
}) {
  const [active, setActive] = useState(false)

  return (
    <Link
      href={href}
      prefetch={active ? null : false}
      onMouseEnter={() => setActive(true)}
    >
      {children}
    </Link>
  )
}
```

Jika Partial Prefetching diaktifkan, pola nilai `prefetch` dapat menggunakan `prefetch={active ? true : 'auto'}`. Jika rute menunda konten dengan `navigation()`, nilai `'navigation'` dapat digunakan untuk ikut memuat konten tersebut setelah pengguna menunjukkan minat.
### Code Snippet 4 - Prefetch Manual pada Artikel Pusat Bantuan

Contoh ini membuat komponen tautan artikel yang melakukan prefetch ketika komponen dimuat. Opsi `onInvalidate` digunakan untuk meminta prefetch kembali ketika Next.js mendeteksi bahwa data yang tersimpan mungkin sudah tidak berlaku.

```tsx
'use client'

import { useRouter } from 'next/navigation'
import { useEffect } from 'react'

function HelpArticlePrefetchLink({
  href,
  children,
}: {
  href: string
  children: React.ReactNode
}) {
  const router = useRouter()

  useEffect(() => {
    let cancelled = false
    const poll = () => {
      if (!cancelled) router.prefetch(href, { onInvalidate: poll })
    }
    poll()
    return () => {
      cancelled = true
    }
  }, [href, router])

  return (
    <a
      href={href}
      onClick={(event) => {
        event.preventDefault()
        router.push(href)
      }}
    >
      {children}
    </a>
  )
}
```
### Code Snippet 5 - Menonaktifkan Prefetch pada Daftar Laporan

Contoh ini membuat komponen tautan khusus yang menonaktifkan prefetch. Penerapannya dapat digunakan pada daftar laporan yang besar ketika prefetch otomatis berpotensi menggunakan sumber daya yang tidak diperlukan.

```tsx
'use client'

import Link, { LinkProps } from 'next/link'

function NoPrefetchReportLink({
  prefetch,
  ...rest
}: LinkProps & { children: React.ReactNode }) {
  return <Link {...rest} prefetch={false} />
}
```

## Security and Privacy

Prefetching perlu diperhatikan agar proses yang tidak seharusnya berjalan sebelum pengguna membuka halaman tidak terpicu lebih awal.

1. **Efek Samping saat Prefetching:** Jika layout atau halaman menjalankan proses tambahan, seperti mencatat aktivitas pengunjung untuk analitik, proses tersebut dapat berjalan ketika rute di-prefetch, bukan ketika pengguna benar-benar membuka halaman. Untuk menghindarinya, proses tambahan dapat dipindahkan ke `useEffect` atau Server Action yang dipicu dari Client Component.
2. **Route Handler:** Komponen `<Link>` menganggap nilai `href` sebagai halaman. Jika alamat tersebut mengarah ke Route Handler, proses prefetch dapat menjalankan handler meskipun pengguna belum mengeklik tautan. Untuk Route Handler, unduhan file, dan URL yang bukan halaman, gunakan elemen `<a>` biasa. Untuk tindakan seperti logout, gunakan permintaan `POST`.
3. **Pengelolaan Cache:** Ketika membuat strategi prefetch khusus, pengembang perlu memperhatikan pemeliharaan prefetching dan invalidasi cache agar data yang digunakan tetap sesuai.
4. **Data Permintaan pada Partial Prefetching:** Jika konten yang di-prefetch membaca data permintaan seperti cookies, setiap prefetch tersebut merupakan proses rendering server untuk satu pengguna dan satu tautan.

## Technical Summary

Prefetching bekerja dengan mengambil sumber daya rute sebelum pengguna berpindah ke rute tersebut. Prosesnya dapat diringkas sebagai berikut:

1. Next.js mendeteksi elemen `<Link>` yang masuk ke viewport pada lingkungan produksi.
2. Sistem menjadwalkan pekerjaan prefetch berdasarkan visibilitas tautan dan kemungkinan interaksi pengguna.
3. Sumber daya rute diambil sesuai jenis rute dan konfigurasi yang digunakan.
4. Payload RSC yang telah diambil disimpan dalam cache klien berdasarkan segmen rute.
5. Ketika pengguna memilih tautan, Next.js menggunakan data yang tersedia untuk melakukan transisi di sisi klien.

Pada rute statis, Next.js dapat melakukan prefetch seluruh rute. Pada rute dinamis, prefetch tidak dilakukan secara default kecuali terdapat batas `loading.js`. Jika Partial Prefetching aktif, Next.js melakukan prefetch App Shell per rute dan mengalirkan data yang belum di-cache setelah navigasi.

Pengembang dapat mengatur perilaku tersebut melalui `router.prefetch()`, properti `prefetch` pada `<Link>`, atau komponen tautan khusus. Prefetch juga dapat dinonaktifkan untuk mengurangi penggunaan sumber daya.

## Spesifications

| Komponen | Spesifikasi atau fungsi |
|---|---|
| Framework | Next.js |
| Komponen tautan | `<Link>` dari `next/link` |
| Hook navigasi | `useRouter` dari `next/navigation` |
| Fungsi prefetch manual | `router.prefetch()` |
| Perilaku otomatis | Berjalan saat `<Link>` memasuki viewport pada lingkungan produksi |
| Jenis rute | Rute statis dan dinamis |
| Payload navigasi | HTML, JavaScript, dan payload React Server Components (RSC) pada navigasi awal; payload RSC dan bundel JS Client Components pada navigasi berikutnya |
| Penyimpanan cache klien | Memori, dengan kunci berdasarkan segmen rute |
| TTL cache statis | 5 menit secara default (`staleTimes.static`) |
| TTL cache dinamis | Tidak aktif secara default, kecuali diaktifkan (`staleTimes.dynamic`) |
| Properti pengaturan | `prefetch={false}`, `prefetch={null}`, `prefetch={true}`, dan nilai yang dijelaskan untuk Partial Prefetching |
| Partial Prefetching | Menggunakan konfigurasi `partialPrefetching` dan memerlukan Cache Components |
| Invalidasi | `updateTag`, `revalidatePath`, dan `revalidateTag` dengan kedaluwarsa langsung dapat menghapus rute yang telah di-prefetch |
| Konfigurasi eksperimental | `useOffline` dapat melanjutkan prefetch yang tertunda melalui antrean ketika konektivitas pulih |

## Compability

| Konteks atau teknologi | Perilaku prefetching | Keterangan kompatibilitas |
|---|---|---|
| Lingkungan produksi | Prefetch otomatis dijalankan untuk `<Link>` yang memasuki viewport. | Prefetch otomatis Next.js aktif di produksi. |
| Lingkungan pengembangan | Prefetch otomatis tidak berjalan. | Pengujian perilaku prefetch otomatis perlu dilakukan di lingkungan produksi. |
| Rute statis tanpa Cache Components | Seluruh rute dapat di-prefetch. | Cache klien memiliki TTL default 5 menit melalui `staleTimes.static`. |
| Rute dinamis tanpa Cache Components | Tidak di-prefetch, kecuali memiliki batas `loading.js`. | TTL dinamis tidak aktif secara default, kecuali diaktifkan. |
| Partial Prefetching | App Shell di-prefetch per rute; data yang belum di-cache dialirkan setelah navigasi. | Memerlukan Cache Components dan konfigurasi `partialPrefetching`. |
| React Server Components | Payload RSC disimpan pada cache klien berdasarkan segmen rute. | Digunakan untuk mendukung navigasi berikutnya dan penggunaan kembali layout induk. |
| Route Handler dan unduhan | Tidak disarankan menggunakan `<Link>` untuk alamat yang bukan halaman. | Gunakan elemen `<a>` biasa; gunakan `POST` untuk tindakan seperti logout. |
| Koneksi yang terputus | Prefetch yang tertunda dapat dilanjutkan ketika konektivitas pulih. | Memerlukan konfigurasi eksperimental `useOffline`. |

## Reference

Vercel. (n.d.). *Prefetching*. Next.js Documentation. https://nextjs.org/docs/app/guides/prefetching
