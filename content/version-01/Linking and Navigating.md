---
date: 2026-12-24T09:00:00+07:00
title: "Penautan dan Navigasi"
group: "Next.js"
sorts: 1
terms: "programing"
owner: Ika Rahmawati
description: "Berisi penjelasan tentang Penautan dan Navigasi next js"
---

## General
Navigasi di Next.js
Secara default, Next.js merender rute di sisi server. Akibatnya, klien sering kali perlu menunggu respons server sebelum rute baru dapat ditampilkan. Agar navigasi tetap cepat dan responsif, Next.js menyediakan fitur bawaan berupa prefetching, streaming, dan transisi sisi klien. Panduan ini menjelaskan cara kerja navigasi di Next.js serta cara mengoptimalkannya untuk rute dinamis dan jaringan yang lambat.

## Attribute
Cara Kerja Navigasi
Cara kerja navigasi di Next.js akan lebih mudah dipahami dengan mengenal konsep berikut:

Rendering Server
Di Next.js, Layout dan Page secara default merupakan React Server Component. Pada navigasi awal maupun selanjutnya, Server Component Payload dibuat di server sebelum dikirim ke klien.
Berdasarkan waktu terjadinya, rendering server dibagi menjadi dua:
1. Pra-rendering, yaitu rendering yang dilakukan saat build atau saat validasi ulang, dengan hasil yang disimpan di cache.
2. Rendering dinamis, yaitu rendering yang dilakukan ketika ada permintaan dari klien.
Kelemahan rendering di server adalah klien harus menunggu respons sebelum rute baru dapat ditampilkan. Next.js mengatasi penundaan ini dengan melakukan prefetching pada rute yang kemungkinan akan dikunjungi serta menerapkan transisi sisi klien.

Prefetching
Prefetching adalah proses memuat rute di latar belakang sebelum rute tersebut dibuka. Proses ini membuat perpindahan antar rute terasa instan karena data halaman berikutnya sudah tersedia di sisi klien ketika tautan diklik.
Next.js secara otomatis melakukan prefetching pada rute yang terhubung melalui komponen <Link> ketika tautannya masuk ke area pandang (viewport). Banyaknya bagian rute yang diambil bergantung pada jenis rute:
1. Rute statis: seluruh rute diambil terlebih dahulu.
2. Rute dinamis: prefetching dilewati, atau rute diambil sebagian jika terdapat loading.tsx.
Cara ini mencegah server melakukan pekerjaan yang tidak perlu untuk rute yang mungkin tidak pernah dikunjungi. Namun, waktu tunggu respons server dapat menimbulkan kesan bahwa aplikasi tidak merespons.

Streaming
Streaming memungkinkan server mengirim bagian-bagian rute dinamis ke klien segera setelah siap, tanpa menunggu seluruh rute selesai dirender. Dengan demikian, sebagian halaman sudah dapat dilihat meskipun bagian lainnya masih dimuat. Penjelasan lebih mendalam tersedia di panduan Streaming.
Pada rute dinamis, layout bersama dan kerangka loading dapat di-prefetch terlebih dahulu. Streaming digunakan dengan membuat file loading.tsx di folder rute. Next.js akan secara otomatis membungkus konten page.tsx dalam batas <Suspense>. UI fallback yang sudah di-prefetch ditampilkan selama rute dimuat, lalu diganti dengan konten sebenarnya setelah siap.
Manfaat loading.tsx:
• Navigasi berlangsung seketika disertai umpan balik visual.
• Layout bersama tetap interaktif dan navigasi dapat diinterupsi.
• Core Web Vitals meningkat, yaitu TTFB, FCP, dan TTI.
Untuk meningkatkan pengalaman navigasi lebih lanjut, Next.js juga melakukan transisi sisi klien melalui komponen <Link>.

Transisi Sisi Klien
Secara tradisional, navigasi ke halaman yang dirender server akan memuat ulang seluruh halaman. Hal ini menghapus state, mengembalikan posisi scroll ke awal, dan menghambat interaktivitas.
Next.js menghindarinya dengan transisi sisi klien menggunakan komponen <Link>. Halaman tidak dimuat ulang, tetapi kontennya diperbarui secara dinamis dengan cara:
1. Mempertahankan semua layout dan UI bersama.
2. Mengganti halaman saat ini dengan tampilan loading yang sudah di-prefetch, atau dengan halaman baru jika sudah tersedia.
Transisi ini membuat aplikasi yang dirender di server terasa seperti aplikasi yang dirender di klien. Jika dipadukan dengan prefetching dan streaming, perpindahan halaman dapat berlangsung cepat, bahkan untuk rute dinamis.
Next.js juga menangani scroll ke bagian atas halaman selama transisi sisi klien. Jika konten tertutup header fixed atau sticky setelah navigasi, masalah tersebut dapat diperbaiki dengan CSS scroll-padding-top.

Penyebab Transisi Lambat
Meskipun sudah dioptimalkan, transisi masih dapat terasa lambat dalam kondisi tertentu. Berikut penyebab umum beserta solusinya.
1. Rute Dinamis tanpa loading.tsx
Pada rute dinamis, klien harus menunggu respons server sebelum hasilnya ditampilkan, sehingga aplikasi dapat terkesan tidak merespons. Penambahan loading.tsx disarankan untuk mengaktifkan prefetching sebagian, memicu navigasi seketika, dan menampilkan UI loading selama rute dirender.
2. Segmen Dinamis tanpa generateStaticParams
Jika segmen dinamis sebenarnya dapat di-pra-render tetapi tidak memiliki generateStaticParams, rute akan dirender secara dinamis saat ada permintaan. Agar rute dibuat secara statis saat build, generateStaticParams perlu ditambahkan.

Jaringan Lambat
Pada jaringan yang lambat atau tidak stabil, prefetching mungkin belum selesai ketika tautan diklik. Hal ini dapat terjadi pada rute statis maupun dinamis. Akibatnya, fallback loading.js mungkin tidak langsung muncul karena belum di-prefetch. Untuk meningkatkan kesan responsif, hook useLinkStatus dapat digunakan untuk menampilkan umpan balik selama transisi berlangsung. Petunjuk tersebut dapat ditunda dengan delay animasi (misalnya 100ms) dan dibuat tidak terlihat pada awalnya (misalnya opacity: 0). Dengan demikian, indikator loading hanya muncul jika navigasi berlangsung lebih lama dari delay tersebut.

Menonaktifkan Prefetching
Prefetching dapat dinonaktifkan dengan mengatur prop prefetch menjadi false pada komponen <Link>. Pengaturan ini berguna untuk menghemat sumber daya saat merender daftar tautan yang panjang, misalnya tabel infinite scroll. Namun, ada konsekuensinya:
1. Rute statis baru diambil ketika tautan diklik.
2. Rute dinamis harus dirender di server terlebih dahulu sebelum dapat diakses klien.
Untuk menghemat sumber daya tanpa menonaktifkan prefetching sepenuhnya, prefetching dapat dilakukan hanya saat kursor diarahkan ke tautan (hover). Dengan cara ini, hanya rute yang kemungkinan besar akan dikunjungi yang diambil, bukan semua tautan di area pandang.

Hidrasi Belum Selesai
<Link> adalah Client Component sehingga harus dihidrasi sebelum dapat melakukan prefetching. Pada kunjungan awal, bundle JavaScript yang besar dapat menunda hidrasi sehingga prefetching tidak segera dimulai.
React mengatasi hal ini dengan Selective Hydration. Optimasi lebih lanjut dapat dilakukan dengan:
1. Menggunakan plugin @next/bundle-analyzer untuk menemukan dependensi besar, lalu menghapusnya agar ukuran bundle berkurang.
2. Memindahkan logika dari klien ke server jika memungkinkan. Panduannya tersedia di dokumentasi Server dan Client Components.

Contoh
Native History API
Next.js memungkinkan penggunaan metode bawaan window.history.pushState dan window.history.replaceState untuk memperbarui history stack browser tanpa memuat ulang halaman.
Pemanggilan pushState dan replaceState terintegrasi dengan router Next.js, sehingga komponen yang menggunakan usePathname atau useSearchParams ikut diperbarui saat URL berubah. Jika URL hanya dibutuhkan di dalam event handler, URL sebaiknya dibaca dari window.location di dalam handler tersebut, bukan dengan memanggil usePathname atau useSearchParams. Kedua hook tersebut memengaruhi prerendering.

## Example

### code snipet 1
**code 1 : Prefetching Kinokuniya**
```tsx
import Link from 'next/link'

export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="id">
      <body>
        <nav>
          {/* Prefetched when the link is hovered or enters the viewport */}
          <Link href="/shop">Books</Link>
          {/* No prefetching */}
          <a href="/contact">Contact</a>
        </nav>
        {children}
      </body>
    </html>
  )
}
```

### code snipet 2
**code 2 : Streaming Kinokuniya**
```tsx
export default function Loading() {
  // UI sementara yang tampil saat halaman buku sedang dimuat.
  return <BookLoadingKinokuniya />
}
```

### code snipet 3
**code 3 : Kinokuniya (Jaringan Lambat)**
```tsx
'use client'

import { useLinkStatus } from 'next/link'

export default function BookLoadingIndicator() {
  const { pending } = useLinkStatus()
  return (
    <span aria-hidden className={`book-hint ${pending ? 'is-pending' : ''}`} />
  )
}
```

### code snipet 4
**code 4 : Sorting Buku Kinokuniya**
```tsx
'use client'

export default function SortBooks() {
  function updateSorting(sortOrder: string) {
    const params = new URLSearchParams(window.location.search)
    params.set('sort', sortOrder)
    window.history.pushState(null, '', `?${params.toString()}`)
  }

  return (
    <>
      <button onClick={() => updateSorting('asc')}>Urutkan Buku A-Z</button>
      <button onClick={() => updateSorting('desc')}>Urutkan Buku Z-A</button>
    </>
  )
}
```

### code snipet 5
**code 5 : Mengganti Lokal Aplikasi Kinokuniya**
```tsx
'use client'

export function LocaleSwitcher() {
  function switchLocale(locale: string) {
    // contoh: '/id/shop' atau '/en/shop'
    const newPath = `/${locale}${window.location.pathname}`
    window.history.replaceState(null, '', newPath)
  }

  return (
    <>
      <button onClick={() => switchLocale('id')}>Indonesia</button>
      <button onClick={() => switchLocale('en')}>English</button>
    </>
  )
}
```

## Security and Privacy
Tidak ada pembahasan khusus tentang keamanan dan privasi pada materi ini.

## Technical Summary
Next.js merender rute di server secara default. Navigasi dipercepat dengan prefetching, streaming, dan transisi sisi klien. Transisi masih bisa terasa lambat jika rute dinamis tidak memiliki loading.tsx, segmen dinamis tidak memiliki generateStaticParams, jaringan lambat, atau hidrasi belum selesai.

## Spesifications
- Framework: Next.js
- Komponen: <Link>, <Suspense>
- Hook: useLinkStatus, usePathname, useSearchParams
- File dan fungsi: loading.tsx, generateStaticParams
- API browser: window.history.pushState, window.history.replaceState
- Plugin: @next/bundle-analyzer

## Compability
Tidak ada pembahasan khusus pada materi ini.

## Reference
- Vercel. (2026, December 4). Linking and Navigating. Next.js. https://nextjs.org/docs/app/getting-started/linking-and-navigating
