
---
date: 2026-12-24T09:00:00+07:00
title: Analitycs
group: Next,js
sorts: 11
terms: "programing"
owner: Nabila Aulia
description: Web Vitals, Performance Monitoring, Client Instrumentation, Analytics
---

## General

Next.js menyediakan fitur bawaan untuk mengukur dan melaporkan metrik kinerja aplikasi melalui hook useReportWebVitals. Fitur ini memungkinkan pengembang mengatur sendiri proses pelaporan metrik yang diperoleh dari pengalaman pengguna.

Selain itu, Vercel menyediakan layanan analitik terkelola yang dapat mengumpulkan dan menampilkan metrik kinerja secara otomatis. Untuk pemantauan lebih mendalam, Next.js juga mendukung instrumentasi klien yang dapat digunakan untuk mengatur analitik global, melacak kesalahan, dan memantau kinerja aplikasi sebelum kode frontend mulai dijalankan.

## Attribute

| Komponen/Properti                                         | Fungsi                                                                                       |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `instrumentation-client.js` / `instrumentation-client.ts` | File khusus untuk menjalankan instrumentasi klien sebelum kode frontend aplikasi dieksekusi. |
| `useReportWebVitals`                                      | Hook untuk mengukur dan melaporkan metrik Web Vitals.                                        |
| `'use client'`                                            | Direktif untuk menandai file sebagai Client Component.                                       |
| `WebVitals`                                               | Komponen yang digunakan untuk menjalankan hook `useReportWebVitals`.                         |
| `metric`                                                  | Objek yang berisi informasi hasil pengukuran metrik.                                         |
| `metric.name`                                             | Properti untuk mengetahui nama metrik yang sedang dilaporkan.                                |
| `metric.value`                                            | Properti yang berisi nilai hasil pengukuran metrik.                                          |
| `metric.id`                                               | Identitas unik untuk setiap pemuatan halaman.                                                |
| `navigator.sendBeacon()`                                  | API untuk mengirimkan data analitik ke endpoint tanpa mengganggu proses navigasi halaman.    |
| `fetch()`                                                 | API untuk mengirimkan data analitik melalui permintaan HTTP.                                 |
| `JSON.stringify()`                                        | Mengubah objek metrik menjadi format JSON.                                                   |
| `window.addEventListener()`                               | Mendaftarkan pendengar untuk menangani kejadian tertentu pada jendela browser.               |
| `window.gtag()`                                           | Fungsi Google Analytics untuk mengirimkan data metrik sebagai peristiwa (*event*).           |
| `console.log()`                                           | Menampilkan informasi metrik atau pesan pada konsol browser.                                 |

## Example

###  code snipet 1 (Mengatur Instrumentasi Klien)

Buat file instrumentation-client.ts di direktori utama aplikasi untuk mengatur analitik dan pelacakan kesalahan sebelum kode frontend dijalankan.

// Initialize monitoring for the library website
console.log('Library monitoring is active')

// Set up global error tracking
window.addEventListener('error', (libraryError) => {
  // Send errors to the tracking service
  sendLibraryError(libraryError.error)
})

###  code snipet 2 (Membuat Komponen Pemantauan Kinerja)

Buat komponen SiteMonitor sebagai Client Component karena hook useReportWebVitals hanya dapat digunakan pada komponen tersebut.
'use client'

import { useReportWebVitals } from 'next/web-vitals'

export function LibraryMonitor() {
  useReportWebVitals((libraryMetric) => {
    console.log('Library website performance:', libraryMetric)
  })
}

###  code snipet 3 (Memasang Komponen Pemantauan pada Layout Utama)

Komponen LibraryMonitor dipasang pada root layout agar pemantauan kinerja dapat berjalan di seluruh halaman website perpustakaan.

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

###  code snipet 4 (Mengelola Hasil Pengukuran Kinerja)

Hasil pengukuran website perpustakaan dikelompokkan berdasarkan nama metrik, seperti FCP dan LCP, agar setiap jenis pengukuran dapat ditangani secara berbeda.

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

###  code snipet 5 (Mengirim Data Kinerja Website ke Server Analitik)

Data pengukuran kinerja website perpustakaan dikirim ke endpoint analitik menggunakan navigator.sendBeacon(). Jika tidak tersedia, pengiriman dilakukan menggunakan fetch().
a
useReportWebVitals((libraryMetric) => {
  const metricReport = JSON.stringify(libraryMetric)
  const libraryEndpoint = 'https://example.com/library-analytics'

  if (navigator.sendBeacon) {
    navigator.sendBeacon(libraryEndpoint, metricReport)
  } else {a
    fetch(libraryEndpoint, {
      body: metricReport,
      method: 'POST',
      keepalive: true,
    })
  }
})

## Security and Privacy

Pada instrumentasi klien, Next.js memungkinkan pengembang menambahkan pelacakan kesalahan secara global melalui window.addEventListener('error', ...). Dengan cara ini, kejadian kesalahan pada browser dapat diteruskan ke layanan pelacakan kesalahan.

Hasil pengukuran Web Vitals juga dapat dikirimkan ke endpoint eksternal atau Google Analytics untuk keperluan analisis kinerja aplikasi.

Hal yang perlu diperhatikan:
- Pastikan endpoint tujuan dapat menerima data metrik yang dikirimkan aplikasi.
- Gunakan navigator.sendBeacon() jika tersedia, dengan fetch() sebagai alternatif pengiriman data.
- Pastikan Google Analytics telah diinisialisasi sebelum menggunakan window.gtag().

## Technical Summary

Penambahan analitik pada aplikasi Next.js dapat dilakukan menggunakan hook useReportWebVitals untuk mengukur dan melaporkan metrik kinerja berdasarkan pengalaman pengguna. Pengembang dapat membuat komponen WebVitals sebagai Client Component, kemudian memasangnya pada root layout agar pengukuran berjalan pada aplikasi.

Selain itu, Next.js menyediakan instrumentasi klien melalui file instrumentation-client.js atau instrumentation-client.ts untuk mengatur analitik global dan pelacakan kesalahan. Hasil pengukuran dapat ditampilkan melalui konsol, dikirim ke endpoint eksternal menggunakan navigator.sendBeacon() atau fetch(), maupun diteruskan ke Google Analytics untuk dianalisis lebih lanjut.


## Spesifications

| Spesifikasi                  | Keterangan                                                   |
| ---------------------------- | ------------------------------------------------------------ |
| Fitur analitik               | `useReportWebVitals`                                         |
| File instrumentasi           | `instrumentation-client.js` atau `instrumentation-client.ts` |
| Jenis komponen               | Client Component                                             |
| Direktif klien               | `'use client'`                                               |
| Lokasi komponen Web Vitals   | Root layout melalui impor komponen                           |
| Metrik yang diukur           | TTFB, FCP, LCP, CLS, dan INP                                 |
| Properti identifikasi metrik | `metric.name`, `metric.value`, dan `metric.id`               |
| Pengiriman data eksternal    | `navigator.sendBeacon()` atau `fetch()`                      |
| Metode pengiriman alternatif | `POST` melalui `fetch()`                                     |
| Integrasi analitik eksternal | Google Analytics melalui `window.gtag()`                     |
| Format data pengiriman       | JSON melalui `JSON.stringify()`                              |
| Pelacakan kesalahan          | `window.addEventListener('error', ...)`                      |

## Compability
-

## Reference

Vercel. (2025, May 2). Getting started. Next.js. https://nextjs.org/docs/app/getting-started
