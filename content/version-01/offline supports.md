---
 
date: 2026-12-28
title: "Offline Supports"
group: "Paket 6"
sorts: 6
terms: "programing"
owner: "Safira Shafa Kamalia"
description: "Penanganan koneksi terputus di Next.js dengan experimental.useOffline, hook useOffline, fallback Suspense, dan retry otomatis pada Server Action."
 
---
 
## General
 
Saat koneksi internet mendadak drop ketika pengguna melakukan soft navigation, fetch RSC, prefetch, atau menjalankan Server Action, aplikasi tanpa fallback khusus umumnya langsung crash dan melempar error di sisi client. Dengan mengaktifkan `experimental.useOffline`, request yang sempat gagal akan ditahan dalam status pending dan otomatis dicoba lagi begitu jaringan kembali online.
 
Sembari menunggu koneksi tersambung lagi, UI tetap menampilkan indikator loading yang mulus, misalnya boundary `<Suspense>` atau transition state pada Server Action. Hook `useOffline()` dari package `next/offline` membantu menampilkan status jaringan secara akurat tanpa terpatok pada `navigator.onLine`. Sedangkan untuk pemanggilan `fetch()` langsung di client atau via React Query/SWR, mekanisme retry tetap mengikuti setting library masing-masing.
 
## Attribute
 
* **Status fitur:** Eksperimental (`experimental.useOffline` dan hook `next/offline`).
* **Kombinasi ideal:** Cache Components (`cacheComponents: true`) dan Partial Prefetching (`partialPrefetching: true`), atau fallback route-level via `loading.tsx`.
* **Catatan penting:** Mekanisme ini fokus pada soft navigation ke rute yang sudah di-prefetch dan Server Action di halaman aktif. Full reload saat offline tetap membutuhkan service worker (PWA). Nilai awal `useOffline()` saat SSR atau hidrasi pertama kali bernilai `false`.
 
## Example
 
 
## Security and Privacy
 
Request yang tertahan saat offline akan langsung dieksekusi di server setelah jaringan pulih. Pastikan autentikasi, otorisasi, dan validasi input tetap diverifikasi ketat di sisi server.
 
## Technical Summary
 
Fitur `experimental.useOffline` memastikan pengalaman pengguna tetap mulus dengan menahan request RSC, prefetch, dan Server Action yang terputus lalu me-retry otomatis saat koneksi stabil, didukung hook `useOffline()` untuk menampilkan status koneksi secara real-time di UI.
 
## Specifications
 
* File konfigurasi & komponen: `next.config.ts`, `app/layout.tsx`, `app/offline-banner.tsx`, `app/dashboard/connectivity-fallback.tsx`, `app/ping/actions.ts`, serta `app/ping/ping-form.tsx`.
* API & opsi: `experimental.useOffline`, `cacheComponents`, `partialPrefetching`, `useOffline` (`next/offline`), `useTransition`, dan `loading.tsx`.
* Pengujian build production: `next build && next start`.
 
## Compatibility
 
| Aspek / Mekanisme | Perilaku saat *offline* | Catatan |
| --- | --- | --- |
| Soft navigation & Server Action | Request ditahan & dicoba ulang otomatis | Wajib mengaktifkan `experimental.useOffline` |
| Direct `fetch()` / React Query / SWR | Mengikuti konfigurasi retry library terkait | Tidak dikontrol langsung oleh opsi `useOffline` |
| Full page reload | Gagal jika tidak ada service worker | Terapkan setup PWA jika ingin mendukung offline penuh |
 
## Reference
 
Vercel. (2026, October 13). Handling connectivity drops. Next.js Documentation.
https://nextjs.org/docs/app/guides/handling-connectivity-drops
 
---
