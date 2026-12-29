---
date: 2026-12-24T09:00:00+07:00
title: Analytics
group: Next.js
sorts: 11
terms: "programing"
owner: Nabila Aulia
description: Dokumentasi pengukuran kinerja, Web Vitals, instrumentasi klien, pelacakan kesalahan, dan integrasi analitik pada Next.js
---

## General

Next.js menyediakan fitur bawaan untuk mengukur dan melaporkan metrik kinerja aplikasi melalui hook `useReportWebVitals`. Fitur ini memungkinkan pengembang mengatur sendiri proses pelaporan metrik yang diperoleh dari pengalaman pengguna.

Selain itu, Vercel menyediakan layanan analitik terkelola yang dapat mengumpulkan dan menampilkan metrik kinerja secara otomatis. Untuk pemantauan lebih mendalam, Next.js juga mendukung instrumentasi klien yang dapat digunakan untuk mengatur analitik global, melacak kesalahan, dan memantau kinerja aplikasi sebelum kode frontend mulai dijalankan.

## Attributes

| Komponen/Properti | Fungsi |
|---|---|
| `instrumentation-client.js` / `instrumentation-client.ts` | File khusus untuk menjalankan instrumentasi klien sebelum kode frontend aplikasi dieksekusi. |
| `useReportWebVitals` | Hook untuk mengukur dan melaporkan metrik Web Vitals. |
| `'use client'` | Direktif untuk menandai file sebagai Client Component. |
| `WebVitals` | Komponen yang digunakan untuk menjalankan hook `useReportWebVitals`. |
| `metric` | Objek yang berisi informasi hasil pengukuran metrik. |
| `metric.name` | Properti untuk mengetahui nama metrik yang sedang dilaporkan. |
| `metric.value` | Properti yang berisi nilai hasil pengukuran metrik. |
| `metric.id` | Identitas unik untuk setiap pemuatan halaman. |
| `navigator.sendBeacon()` | API untuk mengirimkan data analitik ke endpoint tanpa mengganggu proses navigasi halaman. |
| `fetch()` | API untuk mengirimkan data analitik melalui permintaan HTTP. |
| `JSON.stringify()` | Mengubah objek metrik menjadi format JSON. |
| `window.addEventListener()` | Mendaftarkan pendengar untuk menangani kejadian tertentu pada jendela browser. |
| `window.gtag()` | Fungsi Google Analytics untuk mengirimkan data metrik sebagai peristiwa (*event*). |
| `console.log()` | Menampilkan informasi metrik atau pesan pada konsol browser. |

## Example

### Code Snippet 1 (Mengatur Instrumentasi Klien)

Buat file `instrumentation-client.ts` di direktori utama aplikasi untuk mengatur analitik dan pelacakan kesalahan pada website perpustakaan sebelum kode frontend dijalankan.

```js
// Initialize monitoring for the library website
console.log('Library monitoring is active')

// Set up global error tracking
window.addEventListener('error', (libraryError) => {
  // Send errors to the tracking service
  sendLibraryError(libraryError.error)
})
```

`sendLibraryError` merupakan fungsi ilustrasi yang perlu disesuaikan dengan layanan pelacakan kesalahan yang digunakan.

### Code Snippet 2 (Membuat Komponen Pemantauan Kinerja)

Buat komponen `LibraryMonitor` sebagai Client Component untuk memantau hasil pengukuran kinerja website perpustakaan menggunakan hook `useReportWebVitals`.

```tsx
'use client'

import { useReportWebVitals } from 'next/web-vitals'

export function LibraryMonitor() {
  useReportWebVitals((libraryMetric) => {
    console.log('Library website performance:', libraryMetric)
  })
}
```

### Code Snippet 3 (Memasang Komponen Pemantauan pada Layout Utama)

Pasang komponen `LibraryMonitor` pada root layout agar pemantauan kinerja dapat dijalankan pada seluruh halaman website perpustakaan.

```tsx
import { LibraryMonitor } from './_components/library-monitor'

export default function LibraryLayout({ children: libraryContent }) {
  return (
    <html>
      <body>
        <LibraryMonitor />
        {libraryContent}
      </body>
    </html>
  )
}
```

### Code Snippet 4 (Mengelola Hasil Pengukuran Kinerja)

Kelompokkan hasil pengukuran website perpustakaan berdasarkan nama metrik, seperti FCP, LCP, dan CLS, agar setiap jenis pengukuran dapat ditangani secara berbeda.

```tsx
'use client'

import { useReportWebVitals } from 'next/web-vitals'

export function LibraryMonitor() {
  useReportWebVitals((libraryMetric) => {
    switch (libraryMetric.name) {
      case 'FCP': {
        // Process first content rendering
        break
      }
      case 'LCP': {
        // Process largest content rendering
        break
      }
      case 'CLS': {
        // Process layout stability
        break
      }
      // ...
    }
  })
}
```

### Code Snippet 5 (Mengirim Data Kinerja Website ke Server Analitik)

Kirim data pengukuran kinerja website perpustakaan ke endpoint analitik menggunakan `navigator.sendBeacon()`. Jika API tersebut tidak tersedia, gunakan `fetch()` sebagai alternatif.

```js
useReportWebVitals((libraryMetric) => {
  const metricReport = JSON.stringify(libraryMetric)
  const libraryEndpoint = 'https://example.com/library-analytics'

  if (navigator.sendBeacon) {
    navigator.sendBeacon(libraryEndpoint, metricReport)
  } else {
    fetch(libraryEndpoint, {
      body: metricReport,
      method: 'POST',
      keepalive: true,
    })
  }
})
```

### Code Snippet 6 (Mengirim Metrik Website ke Google Analytics)

Gunakan `window.gtag()` untuk mengirimkan hasil pengukuran Web Vitals website perpustakaan sebagai peristiwa (*event*) ke Google Analytics. Properti `id` digunakan untuk membedakan setiap pemuatan halaman.

```js
useReportWebVitals((libraryMetric) => {
  window.gtag('event', libraryMetric.name, {
    value: Math.round(
      libraryMetric.name === 'CLS'
        ? libraryMetric.value * 1000
        : libraryMetric.value
    ),
    event_label: libraryMetric.id,
    non_interaction: true,
  })
})
```
## Security and Privacy

- **Pelacakan Kesalahan:** Instrumentasi klien dapat digunakan untuk memantau kesalahan aplikasi. Data kesalahan yang dikirim ke layanan pemantauan perlu diperhatikan agar tidak memuat informasi sensitif.
- **Pengiriman Data Analitik:** Hasil pengukuran Web Vitals dapat dikirim ke endpoint eksternal menggunakan `navigator.sendBeacon()` atau `fetch()`. Pastikan endpoint yang digunakan merupakan tujuan pengiriman data yang tepercaya.
- **Integrasi Layanan Eksternal:** Penggunaan layanan seperti Google Analytics perlu memperhatikan data metrik yang dikirim, termasuk `metric.id` dan informasi hasil pengukuran lainnya.
- 
## Technical Summary

Penambahan analitik pada aplikasi Next.js dapat dilakukan menggunakan hook `useReportWebVitals` untuk mengukur dan melaporkan metrik kinerja berdasarkan pengalaman pengguna. Pengembang dapat membuat komponen pemantauan sebagai Client Component, kemudian memasangnya pada root layout agar pengukuran berjalan pada aplikasi.

Selain itu, Next.js menyediakan instrumentasi klien melalui file `instrumentation-client.js` atau `instrumentation-client.ts` untuk mengatur analitik global dan pelacakan kesalahan. Hasil pengukuran dapat ditampilkan melalui konsol, dikirim ke endpoint eksternal menggunakan `navigator.sendBeacon()` atau `fetch()`, maupun diteruskan ke Google Analytics untuk dianalisis lebih lanjut.

## Specifications

| Spesifikasi | Keterangan |
|---|---|
| Fitur analitik | `useReportWebVitals` |
| File instrumentasi | `instrumentation-client.js` atau `instrumentation-client.ts` |
| Jenis komponen | Client Component |
| Direktif klien | `'use client'` |
| Lokasi komponen Web Vitals | Root layout melalui impor komponen |
| Metrik yang diukur | TTFB, FCP, LCP, CLS, dan INP |
| Properti identifikasi metrik | `metric.name`, `metric.value`, dan `metric.id` |
| Pengiriman data eksternal | `navigator.sendBeacon()` atau `fetch()` |
| Metode pengiriman alternatif | `POST` melalui `fetch()` |
| Integrasi analitik eksternal | Google Analytics melalui `window.gtag()` |
| Format data pengiriman | JSON melalui `JSON.stringify()` |
| Pelacakan kesalahan | `window.addEventListener('error', ...)` |

## Compatibility

| Aspek | Keterangan |
|---|---|
| Kompatibilitas versi Next.js | Tidak disebutkan secara spesifik dalam dokumentasi sumber. |
| Kompatibilitas browser | Tidak disebutkan secara spesifik dalam dokumentasi sumber. |
| Persyaratan Client Component | Hook `useReportWebVitals` harus digunakan dalam Client Component. |
| Penempatan file instrumentasi | File `instrumentation-client.js` atau `instrumentation-client.ts` ditempatkan di direktori utama aplikasi. |

## Reference

Vercel. (2026, October 5). *How to add analytics to your Next.js application*. Next.js. https://nextjs.org/docs/app/guides/analytics
