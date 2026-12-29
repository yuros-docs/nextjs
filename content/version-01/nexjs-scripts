---
date: 2026-12-28 12:00:00 +0700
title: Scripts
group: Guides
sorts: 2
terms: next.js
owner: Muhammad Hapiz
description: Panduan memuat dan mengoptimalkan skrip pihak ketiga serta skrip sebaris di Next.js App Router menggunakan komponen next/script.
---

## General

Dokumentasi ini menerangkan cara memuat dan mengoptimalkan skrip pihak ketiga maupun skrip sebaris (*inline*) di dalam aplikasi Next.js App Router melalui komponen bawaan `next/script`. Materi ini ditujukan bagi pengembang web yang perlu menyisipkan analitik, widget eksternal, atau logika tambahan tanpa mengorbankan kecepatan muat halaman dan responsivitas antarmuka.

Topik yang dicakup meliputi penempatan skrip pada tingkat *layout* tertentu maupun *root layout* untuk seluruh aplikasi, pengaturan waktu eksekusi melalui properti `strategy`, penulisan skrip sebaris dengan atribut `id`, penanganan *event* setelah skrip dimuat atau gagal, serta penerusan atribut DOM tambahan. Panduan ini juga menyinggung eksperimen pemindahan skrip ke *web worker* menggunakan Partytown beserta batasannya di App Router.

Ada tiga gagasan utama yang perlu dipahami sejak awal. Pertama, deduplikasi otomatis di tingkat rute: saat `Script` dipasang di *layout* atau *root layout*, Next.js menjaga agar skrip hanya diunduh dan dijalankan sekali ketika pengguna berpindah antarhalaman di cakupan yang sama. Kedua, kontrol urutan pemuatan lewat `strategy`, mulai dari sebelum hidrasi (`beforeInteractive`), setelah hidrasi awal (`afterInteractive`), hingga saat peramban senggang (`lazyOnload`). Ketiga, pemisahan tanggung jawab antara Server Component dan Client Component, karena *event handler* seperti `onLoad` hanya aktif pada komponen klien yang menuliskan `'use client'`.

Cara paling aman untuk mempelajari materi ini adalah membatasi skrip hanya pada rute yang benar-benar membutuhkannya, bukan langsung menaruhnya di *root layout*. Setelah memahami perbedaan `beforeInteractive`, `afterInteractive`, dan `lazyOnload`, coba tambahkan skrip sebaris ber-`id` lalu uji *callback* `onLoad` di dalam komponen `'use client'`.

## Attribute

- **Kategori Panduan:** Optimasi Pemuatan Skrip pada Next.js App Router.
- **Modul Utama:** `next/script` (`<Script />`).
- **Strategi Pemuatan:** `beforeInteractive`, `afterInteractive` (bawaan), `lazyOnload`, dan `worker` (eksperimental).
- **Event Handler (Client Component):** `onLoad`, `onReady`, dan `onError`.
- **Pembaruan Terakhir Sumber:** 5 Oktober 2026 (berdasarkan dokumentasi resmi Next.js v16.5.3).

## Example

### code snipet 1: Skrip pada Layout Rute Tertentu

```tsx
// app/dashboard/layout.tsx
import Script from 'next/script'

export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <>
      <section>{children}</section>
      <Script src="[https://example.com/script.js](https://example.com/script.js)"/>
    </>
  )
}
```

### code snipet 2: Skrip Global pada Root Layout

```tsx
// app/layout.tsx
import Script from 'next/script'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>{children}</body>
      <Script src="[https://example.com/script.js](https://example.com/script.js)"/>
    </html>
  )
}
```

### code snipet 3: Skrip Sebaris dengan Atribut `id`

```tsx
// app/example-banner.tsx
import Script from 'next/script'

export default function BannerScript() {
  return (
    <Script id="show-banner">
      {`document.getElementById('banner').classList.remove('hidden')`}
    </Script>
  )
}
```

### code snipet 4: Menjalankan Kode Tambahan lewat `onLoad` di Client Component

```tsx
// app/page.tsx
'use client'

import Script from 'next/script'

export default function Page() {
  return (
    <>
      <Script onLoad="{()" src="[https://example.com/script.js](https://example.com/script.js)"> {
          console.log('Script has loaded')
        }}
      />
    </>
  )
}
```

### code snipet 5: Meneruskan Atribut DOM Tambahan seperti `nonce` dan `data-*`

```tsx
// app/page.tsx
import Script from 'next/script'

export default function Page() {
  return (
    <>
      <Script data-test="script" id="example-script" nonce="XUENAJFW" src="[https://example.com/script.js](https://example.com/script.js)"/>
    </>
  )
}
```

## Security and Privacy

Skrip pihak ketiga yang dimuat lewat `next/script` berjalan di konteks peramban pengguna, sehingga berpotensi memengaruhi keamanan sesi dan privasi data pengunjung apabila sumbernya tidak tepercaya. Untuk skrip sebaris, hindari penyisipan data sensitif atau input pengguna mentah, serta selalu sertakan `id` agar pelacakan dan optimasi berjalan konsisten. Atribut keamanan seperti `nonce` dapat diteruskan langsung ke elemen `<script>` akhir guna mendukung kebijakan CSP, sementara penggunaan `dangerouslySetInnerHTML` perlu diperlakukan hati-hati karena mengeksekusi HTML mentah.

## Technical Summary

Komponen `Script` dari `next/script` membungkus pengiriman skrip eksternal maupun sebaris agar terintegrasi dengan siklus hidup navigasi Next.js. Penempatannya di *layout* atau *root layout* memastikan pengambilan skrip tidak berulang saat berpindah rute turunan. Pengembang dapat mengatur prioritas eksekusi melalui properti `strategy`—dengan `afterInteractive` sebagai nilai bawaan—sementara atribut DOM non-khusus seperti `nonce` dan `data-*` diteruskan otomatis ke tag `<script>` hasil keluaran. Untuk memantau status eksekusi (`onLoad`, `onReady`, `onError`), berkas harus ditandai sebagai Client Component (`'use client'`). Adapun strategi `worker` berbasis Partytown masih berstatus eksperimental dan belum bekerja dengan App Router.

## Specifications

| Parameter / Properti | Nilai / Perilaku Resmi | Keterangan Teknis |
| :--- | :--- | :--- |
| `src` | URL skrip eksternal | Mengambil berkas skrip pihak ketiga dan melakukan deduplikasi antar-navigasi. |
| `strategy` | `beforeInteractive` \| `afterInteractive` \| `lazyOnload` \| `worker` | Menentukan kapan skrip dimuat relatif terhadap hidrasi dan waktu senggang peramban. |
| `id` | String unik | Wajib untuk skrip sebaris agar Next.js dapat melacak dan mengoptimalkannya. |
| `onLoad` / `onReady` / `onError` | Fungsi *callback* | Hanya aktif di dalam Client Component (`'use client'`). |
| `nonce` / `data-*` | Atribut DOM tambahan | Diteruskan otomatis ke elemen `<script>` hasil optimasi. |
| `experimental.nextScriptWorkers` | Flag konfigurasi | Dipakai untuk mengaktifkan eksperimen `worker` (Partytown); belum stabil untuk App Router. |

## Compability

| Aspek | Keterangan |
| :--- | :--- |
| Versi Dokumentasi Next.js | Tercatat pada dokumentasi App Router terbaru (`v16.5.3`, diperbarui 5 Oktober 2026). |
| Arsitektur Routing | Mendukung App Router (`app/layout.tsx`, `app/page.tsx`); strategi `worker` belum bekerja dengan App Router. |
| Model Komponen React | Komponen `Script` dapat dipakai di *layout*/halaman, namun *event handler* memerlukan `'use client'`. |
| Ekosistem Web Worker | Memerlukan paket Partytown (`@qwik.dev/partytown`) pada konfigurasi eksperimental; ada *trade-off* yang perlu dikaji. |
| Bahasa Pemrograman | Didukung penuh pada TypeScript (`.tsx`) dan JavaScript (`.jsx`). |

## Reference

Vercel. (2026, October 5). *Guides: Scripts*. Next.js Documentation. https://nextjs.org/docs/app/guides/scripts
